# ZWRT SG350H 纯净版云编译（GitHub Actions）

面向 `github.com/fxfall/ZWRT`（`next` 分支，ImmortalWrt 25.12 + Linux 7.3.x 基线），目标机型 **STAR SG350H（ZTE ZX279133，aarch64 Cortex-A53，512MB RAM / 256MB NAND）**。

**纯净版**：不改 `feeds.conf`、不追加任何第三方插件源，固件内容 = ZWRT 该机型的官方默认包；只多了“在 GitHub 上一键触发 + 产物自动进 Artifacts / Release”这一层。

## 仓库结构

```
.github/workflows/build-zwrt-sg350h.yml   # 手动触发的云编译流水线（含自动发 Release）
configs/zwrt-sg350h.defconfig             # .config 种子（只选设备）
```

## 关键事实（已按源码核对）

| 项目 | 值 / 来源 |
|---|---|
| 目标平台 | `zte` / 子目标 `zx279133`（`target/linux/zte/zx279133/target.mk`） |
| 设备 profile | `star_sg350h`（`image/pon-onus.mk`，DTS `zx279133-star-sg350h`） |
| 配置符号 | `CONFIG_TARGET_zte_zx279133_DEVICE_star_sg350h=y` |
| 镜像类型 | `zte-xgpon-onu-zxboot-ubi`：`kernel1` 纯 FIT 槽 + 共享 UBI，产物走 `sysupgrade-tar` |
| feeds | 保持仓库原样：packages=immortalwrt/packages、luci=fxfall/luci、routing、telephony，均 `^commit` 钉死 |
| 默认已含 | `kmod-zte-npu`、`kmod-zte-fnoffload`、`kmod-npu-tun`、`zte-core`、`zte-pon-tools`、`npu-qos`、`luci-app-zte-pon/sqm`、firewall4、dnsmasq-full 等 |

## 使用方法

1. **Actions → Build ZWRT - STAR SG350H (stock) → Run workflow**，参数保持默认：
   - `zwrt_repo` = `fxfall/ZWRT`，`zwrt_ref` = `next`
   - `jobs` = `4`（标准 runner 4 核 / 16G）
2. 首次约 1–2 小时（工具链全量编译）；`dl` 目录有缓存后二次构建明显变快。
3. 构建完成，下载 Artifacts `ZWRT-SG350H-stock-<run号>`，内含：
   - `...sysupgrade.bin` —— 唯一交付的正式刷机包
   - `SHA256SUMS.txt`、`config-sg350h.txt`（本次实际 .config，便于复现）
4. 同时 **Releases** 页会自动生成一条 Release，tag 形如
   `sg350h-<日期>-<ZWRT commit前7位>-r<run号>`，附件即上述固件与校验文件，可直接分享下载链接。

> Release 用的是 Actions 内置 `GITHUB_TOKEN`，workflow 已声明 `permissions: contents: write`；
> 若仓库策略把 workflow 权限设为「只读」，这一步会报 403，去 Settings → Actions → General →
> Workflow permissions 改为 “Read and write permissions” 即可。

## 本地 / 云主机等效命令

```bash
git clone -b next --depth 1 https://github.com/fxfall/ZWRT.git && cd ZWRT
cp ../configs/zwrt-sg350h.defconfig .config
./scripts/feeds update -a && ./scripts/feeds install -a
make defconfig
make download -j8
make -j$(nproc) V=s
```

（`make defconfig` 会自动展开该机型默认包，所以不需要手写全量 `.config`。）

## 为什么编译目录里会有两个文件

SG350H 属于 `zte-xgpon-onu-zxboot-ubi`：

- `*sysupgrade.bin` —— 正式固件（sysupgrade-tar），**刷这个**；
- `*initramfs*.itb` —— 内存引导的临时系统，重启即消失，只用于救砖 / 首次验证。

本流水线默认只把 `sysupgrade.bin` 放进 Artifacts 与 Release，所以下载包里只有一个固件文件。

## 必须知道的限制

- **磁盘**：Actions 默认约 14G 可用，workflow 已清理预装 SDK；纯净版比带插件宽松，但失败仍先看 `No space left on device`。
- **并发**：16G 内存机器 `jobs=4` 最稳；报 `internal compiler error` 或进程被杀时降到 2（或 `-j1` 单线程重试）。
- **网络**：feeds 与源码包都在境外，偶尔 `feeds update` 超时，直接重跑 workflow 即可（已用 `--depth 1` 与 dl 缓存）。
- **刷机风险**：SG350H 走免拆、`kernel1` FIT 槽 + `sysupgrade`。务必先备份 `env`、`kernel`、`ubi` 分区，全程不断电；本流水线只负责“编出来”，不负责“刷进去”。
- **Release 失败不影响固件**：Release 步骤在 Artifacts 之后，即使 403 或 tag 冲突，固件也已在 Artifacts 里可下载。

## 常见改法

- **换机型**（F7005MV3、G7615 等）：把 `CONFIG_TARGET_zte_zx279133_DEVICE_star_sg350h=y` 换成对应设备符号，设备列表见 `target/linux/zte/image/pon-onus.mk` 的 `TARGET_DEVICES`。
- **要完全可复现**：把 `zwrt_ref` 改成具体 commit（`<sha>`），并在 README 记录。
- **加插件**：往 `feeds.conf` 追加源 + 在 defconfig 里加 `CONFIG_PACKAGE_xxx=y`，其余流程不变。
- **要 initramfs 救砖镜像**：把「汇总固件」步骤里的 `find ... -name '*sysupgrade.bin'` 换成 `-name '*sysupgrade.bin' -o -name '*.itb'`，Release 附件也加回 `zwrt/out/*.itb`。
