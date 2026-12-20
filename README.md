# FreeBSD MT7925（PCIe 实验补丁）

在 FreeBSD 16.0-CURRENT/amd64 上启用 MediaTek MT7925（`14c3:7925`）。这里保存的是相对指定 FreeBSD 版本的补丁，不包含完整源码、固件或无线网络配置。部分补丁仍在评审中，不是官方支持声明。

完整源码：[4nnalesa/freebsd-src 的 mt7925 分支](https://github.com/4nnalesa/freebsd-src/tree/mt7925)。该分支已含三组基础补丁及单独的 [amd64 DMA32 实验提交](https://github.com/4nnalesa/freebsd-src/commit/769e6369ef64f0ed461f3d2247cc9872328434d1)，不要在该分支重复应用补丁。若只需驱动和 LinuxKPI 改动、不想改变全系统内存分配策略，可使用其父提交 [9af7781f8675](https://github.com/4nnalesa/freebsd-src/commit/9af7781f86757a403ce9c326c5b1ba212209243e)。

## 先检查显卡模块：不要混用 LinuxKPI ABI

本补丁集通过 D58498 启用了 `PAGE_IS_LKPI_PAGE`。旧内核把 Linux `struct page` 当作 FreeBSD `struct vm_page`；这里的 `struct page` 首字段则是指向 `vm_page` 的指针。旧版 `amdgpu.ko` 可能仍能加载，但会从错误的地址读取物理页信息。**只替换内核和无线模块，继续使用 `/boot/modules` 中按旧布局编译的 DRM 模块，可能导致启动崩溃。**

- 在干净目录里用同一份 `SYSDIR`、`SRCTOP` 和 `KERNBUILDDIR` 重编 `drm-kmod`，将 `amdgpu.ko`、`drm.ko`、`ttm.ko` 和 `dmabuf.ko` 放在测试内核的私有模块目录，保留该内核自己的 `linuxkpi_video.ko`。对该目录的**绝对路径**运行 `kldxref`。不要覆盖正常启动环境的 `/boot/modules`。
- 首次在单用户模式下只测试 Wi-Fi，先确认 `kern.bootfile`、`kern.module_path` 和 `kldstat`，避免通过 `kld_list` 或 `devmatch` 自动加载旧的显卡模块。确认启动过程正常前勿设置为默认内核。
- 实测一次混用时，AMDGPU 报 `Failed to DMA MAP the dummy page`；随后 ZFS `arc_read_done()` 访问无效回调指针，此时无线模块尚未加载。尚不能据此认定内存破坏的来源。重编四个 DRM 模块后，先在 QEMU 中验证模块加载，再在同一台宿主机上确认 AMDGPU 初始化和 MT7925 联网成功。

## 复现

在仓库根目录用 `/bin/sh` 执行。需要本地 `/usr/src` 包含指定提交；没有该提交时先从 FreeBSD 官方仓库获取。用独立 worktree 和对象目录，不在运行中的系统上安装内核。

```sh
set -eu
repo=$PWD
base=a4d7550177677ad6ca6b3213656e9efd2b616c39
work=$(mktemp -d /var/tmp/mt7925.XXXXXXXX)
git -C /usr/src worktree add --detach "$work/src" "$base"
cd "$work/src"
for p in "$repo"/patches/*.patch; do
    git apply --index --whitespace=error "$p"
done
git diff --cached --check
test "$(git write-tree)" = 40e23f91b94a98944ff71ec01ed4e93ebc6898f6

# 测试配置：GENERIC 去掉 std.debug，保留 KDB 和调试符号。
awk '$1 == "include" && $2 == "\"std.debug\"" {next}
     $1 == "ident" {sub(/GENERIC/, "GENERIC-NOSTDDEBUG")} {print}' \
    sys/amd64/conf/GENERIC > sys/amd64/conf/GENERIC-NOSTDDEBUG
export MAKEOBJDIRPREFIX="$work/obj"
mkdir -p "$MAKEOBJDIRPREFIX" "$work/stage/boot"
make -j$(sysctl -n hw.ncpu) buildkernel KERNCONF=GENERIC-NOSTDDEBUG
make installkernel KERNCONF=GENERIC-NOSTDDEBUG DESTDIR="$work/stage" -DNO_ROOT
printf 'Kernel and modules: %s/stage/boot/kernel\n' "$work"
```

在测试机中使用同一次构建的内核和模块。补丁涉及 LinuxKPI 和 net80211 数据结构，不要单独把 `.ko` 混装到其他内核。安装与 MT7925 匹配的固件后，在根文件系统可用时运行 `kldload if_mt7925`，用 `sysctl net.wlan.devices` 查设备名。

## 固件已读到，但出现 `Failed to send patch`

如果日志中已有 `successfully loaded firmware image` 和补丁的 `HW/SW Version`，说明文件已被读取，报错发生在向设备发送补丁时。对内存超过 4 GiB 的机器，可先在启动菜单选好测试内核，进入 loader 提示符做一次性测试：

```text
set compat.linuxkpi.skb.mem_limit=1
boot
```

此参数限制 LinuxKPI 的 SKB 数据缓冲区使用低 4 GiB 物理地址，不限制整机内存。它是启动参数，不支持启动后用 `sysctl` 改写。验证有效后可在 `/boot/loader.conf.local` 中加 `compat.linuxkpi.skb.mem_limit="1"`；它会影响其他使用 LinuxKPI SKB 的驱动。

```sh
sysctl kern.bootfile compat.linuxkpi.skb.mem_limit compat.linuxkpi.lkpi_pci_nseg1_fail net.wlan.devices
dmesg | grep -Ei 'mt7925|mt76|_bus_dmamap_load_phys'
```

MT7925 PCIe 使用 32 位 DMA，4096 字节的固件块加 64 字节预留区会跨页。测试内核在 8 GiB 双内存域 QEMU 中用 `mt76_mcu_msg_alloc()` 和 `dma_map_single()` 做映射测试：默认设置时 64 次中 32 次分配在 4 GiB 以上，32 次映射失败；设为 `1` 后 64 次全部成功。该实验不包含真实网卡传输，不能代替宿主机验证。`lkpi_pci_nseg1_fail` 是全局累计值，不只统计此网卡。

## 补丁来源与范围

1. `01-dumbbell-linuxkpi.patch`：合入 [dumbbell 的 drm-related-linuxkpi-changes](https://github.com/dumbbell/freebsd-src/commit/886a1217d0ce92a70811449ac99164e5b39d9c07) 后相对 [FreeBSD main](https://github.com/freebsd/freebsd-src/commit/a4d7550177677ad6ca6b3213656e9efd2b616c39) 的差异。不需要再次合并该分支。
2. `02-freebsd-reviews.patch`：下列 FreeBSD review 的集成结果。D62551、D62552、D62553 已在基线中。
   - bz：[D58320](https://reviews.freebsd.org/D58320)、[D58498](https://reviews.freebsd.org/D58498)、[D62330](https://reviews.freebsd.org/D62330)（LinuxKPI page）；[D58499](https://reviews.freebsd.org/D58499)（接入构建，保留 MT7925 等子模块，不采用原稿只启用 MT7921 的限制）。
   - siri_racha.ca：[D61985](https://reviews.freebsd.org/D61985)、[D61986](https://reviews.freebsd.org/D61986)（IDR）。ashafer：[D60874](https://reviews.freebsd.org/D60874)（STA 添加顺序）。
   - marc_bowtie.nl：[D62658](https://reviews.freebsd.org/D62658)、[D62660](https://reviews.freebsd.org/D62660)、[D62662](https://reviews.freebsd.org/D62662)、[D62663](https://reviews.freebsd.org/D62663)、[D62664](https://reviews.freebsd.org/D62664)（硬件扫描、BSS 切换、扫描缓存和关联失败通知）。
   - kevans：[D62753](https://reviews.freebsd.org/D62753)（取消延迟任务）。
3. `03-mt7925-wcid.patch`：移植 Linux [0fff5b5e2786](https://github.com/torvalds/linux/commit/0fff5b5e2786a4fed7c67087bbaa44ff4a2e200d)（Sean Wang）和 [20b126920a25](https://github.com/torvalds/linux/commit/20b126920a259df4d7dcae19fcfe2c57a74d6b2e)（Jiajia Liu）的初始化修复。本地修正完整 STA 拆除时的重复清理：内嵌 WCID 由 `__mt76_sta_remove()` 释放，其他链路和单独删除链路仍由驱动处理。不再依赖 [D55393](https://reviews.freebsd.org/D55393) 的全局 IDR 临时保护。

## 2026-12-20 测试

- bhyve，2 vCPU、3 GiB，PCIe 真卡直通，`wifi-firmware-mt76-kmod-mt7925-20260410`。测试内核源码提交 `9af7781f8675`，以下为虚拟机直通测试结果。
- 能加载两份固件、注册 `mt79250`、创建 `wlan0`。修复前能连接，但断开时 `idr_remove` 和 `idr_get_next` 触发了临时保护。
- 修复后：5 GHz 信道 157，802.11ac，WPA2-PSK/CCMP；收到 DHCPACK。首次连接和两次断开重连后，网关 ping 分别为 10/10、5/5、5/5。最后销毁接口并正常关机，未见 IDR 报错或 panic。
- 宿主机原生启动（64 GiB）：`kernel.mt7925-test` 使用同一内核、匹配的四个 DRM 模块和 `compat.linuxkpi.skb.mem_limit=1`。AMDGPU 初始化成功，MT7925 加载两份固件，默认路由走 `wlan0`，`lkpi_pci_nseg1_fail=0`。5 GHz、802.11ac、80 MHz、WPA2，网关 ping（1400 字节和默认负载）合计 40/40。未测实际吞吐量。
- 仅验证短时单链路连接。未验证 Wi-Fi 7/MLO、休眠恢复、长时间负载或其他硬件。补丁沿用对应上游文件的许可。

## 下载慢时检查接收聚合

本机 `compat.linuxkpi.80211.hw_crypto=0` 时，`ifconfig -v wlan0` 显示 `ampdutx -ampdurx`，`wlanstat -i wlan0` 中 `ADDBA requests rejected 'cuz A-MPDU rx is disabled` 持续增加。此版本 `linux_80211.c` 在关闭硬件加密且设备声明 A-MPDU 卸载时会禁用接收聚合。显示的发送速率不代表下载吞吐量。

可在本地 loader 提示符一次性设置 `set compat.linuxkpi.80211.hw_crypto=1`，保留 `skb.mem_limit=1` 并启动匹配的测试内核。本机重启后可以联网，`ifconfig` 显示 `ampdu`，不再持续拒绝接收聚合，但仍有吞吐量低和桌面卡顿的问题。如关联或传输失败，重启恢复原设置。最好用同一局域网有线服务器的 `iperf3 -c <server> -R` 对照。

## PCIe 节能与 DMA32 实验

MT7925 PCIe 驱动自带 ASPM 开关。可在 loader 提示符一次性执行 `set compat.linuxkpi.mt7925_pci_disable_aspm=1`，在设备初始化前关闭该链路的 ASPM。用 `pciconf -lc` 检查 MT7925 的实际链路状态。此设置可能增加空闲功耗，并非所有机器都需要。

本机保留驱动默认的 Runtime PM 和 Deep Sleep。禁止 Deep Sleep 只会请求固件 `KeepFullPwr 1`，并不保证吞吐量提高。已移除用于单独切换这两项的实验补丁；不需要额外的 PM 开关。

- `experiments/dma32-list.patch` 不属于三组基础补丁。它把 amd64 建立独立 DMA32 空闲队列所需的 4 GiB 以上物理内存门槛从 64 GiB 降到 4 GiB。**影响整机物理内存分配策略，并非限制总内存或只影响 MT7925。** 用 `sysctl vm.phys_free` 检查实际队列。
- 原版分配策略下，下载时采样到 MT76 RX 的 `linux_alloc_pages`、TX 的 `contigmalloc` 都进入连续页查找；Wayland 合成器在 `linux_file_close` 等待 RCU。独立测试窗口有超过 500 ms 的呈现间隔，屏幕扫描计数仍为 180 Hz。其他接口同一镜像的短测未复现该卡顿，线路不同，不是局域网吞吐对照。
- QEMU 8 GiB 单内存域、人工制造 2048 个高地址单页空洞，512 次 DMA32 页分配/释放共耗时 2406 → 340 µs；SKB 测试 14184 → 14369 µs。仅是一次微基准，不代表真实无线性能。两套内核均通过 ZFS、七个 drm-kmod 模块以及 `if_mt7925` 的加载测试，没有直通 GPU 或网卡。

### 真机结果与复现源码分支

A（默认策略）和 B（独立 DMA32 队列）在 HT 连接上的完整 12 MiB 下载分别为 30.88–35.41 和 35.71 Mbps，均无超过 25 ms 的呈现间隔。B 另一次测试在断线重连及换频期间超时，不纳入速率对比。

随后在 5 GHz、信道 157（5785 MHz）、802.11ac、80 MHz 下复测。三组均启用 `compat.linuxkpi.skb.mem_limit=1` 和 `compat.linuxkpi.80211.hw_crypto=1`，从同一公网镜像并行下载 4 × 3 MiB，统计含连接建立时间的总速率。网关 ping 包含下载结束后的时间，帧间隔来自 Wayland 测试窗口，不是显示器扫描周期。

| 组别 | 物理空闲队列数 | 下载 | 网关应答 | 最长呈现间隔 | 超过 25 ms |
|---|---:|---:|---:|---:|---:|
| B：独立 DMA32 队列，默认电源管理 | 3 | 37.72 Mbps | 134/134 | 17.57 ms | 0 |
| C：默认分配策略，关闭 Runtime PM、Deep Sleep 和 PCIe ASPM | 2 | 78.28 Mbps | 133/134 | 17.56 ms | 0 |
| D：独立 DMA32 队列，仅关闭 PCIe ASPM | 3 | 94.55 Mbps | 134/134 | 17.62 ms | 0 |

以上真机数据来自保留实验开关的构建；B、D 均未禁用 Runtime PM 或 Deep Sleep，C 仅作历史对照。公网短测不能证明关闭 Deep Sleep 导致降速，也不是局域网速率上限。移除实验开关后，使用匹配的 DMA32 内核和原始电源管理逻辑的驱动，在 QEMU 中验证了模块加载及 ASPM 参数读取，尚未对该组合重新进行真机吞吐测试。

要从补丁仓库复现 `mt7925` 分支的源码树，在上面“复现”步骤通过 `40e23f…` 树校验后、生成内核配置前执行：

```sh
git apply --index --whitespace=error "$repo/experiments/dma32-list.patch"
test "$(git write-tree)" = 73ec93cf3cc24aa62a4c24cbe06f9bd2fe6f5139
```
