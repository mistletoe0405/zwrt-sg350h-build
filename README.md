# zwrt-sg350h-build

STAR **SG350H**（ZTE ZX279133，zxboot-ubi 单 FIT 槽 + 共享 UBI）的 ZWRT 固件云编译仓库。

G7615 V1（ZX279132，Syzygy 双 UBI）已迁至独立仓库：**mistletoe0405/zwrt-G7615V1-build**。

## 产物命名

```
ZWRT-R<yy.mm.dd>_SG350H-squashfs-sysupgrade.bin
```

界面「固件版本」显示 `ZWRT R<yy.mm.dd>`（源码 `include/version.mk` 的 `VERSION_NUMBER` 由 workflow 注入，`VERSION_DIST` 默认已是 ZWRT）。

## 底座与内容

- 底座：`fxfall/ZWRT` @ `a73ee058fc781bc52e2872eb00ca7b637c405c75`（2026-12-23 14:34）。
  回退已验证基线改 `44bd6145ddebf6e445fcff20ab23efc170bd88e0`；跟最新填 `next`。
- 内容：设备默认包 + **ZMesh** + **Tailscale**（`luci-app-tailscale-community`，构建时补 `tailscale.zh-cn.lmo` 让面板中文生效）。
- 不含：prism / zte-iptv / zte-audit / fwupdate / lumen；不含 12-24 的 NPU/CCI 超频提交。

## 触发

- Actions 页面手动 **Run workflow**；
- 或推送改动到 `configs/`、`.github/workflows/build-zwrt-sg350h.yml`、`trigger.txt`。

## 刷机

- 单 FIT kernel + 共享 UBI，刷前备份 `env` / `kernel` / `ubi`，全程不断电；
- Tailscale 首次需在「VPN - Tailscale」启用守护进程并登录；
- ZMesh 在「网络 - ZMesh」。
