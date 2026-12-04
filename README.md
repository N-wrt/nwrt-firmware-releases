# Nwrt 固件下载

正式固件和配套网页资源包按机型发布。请在发布说明中核对路由器型号，再下载对应版本。[查看所有版本](https://github.com/N-wrt/nwrt-firmware-releases/releases)

## Link NN6000

按机身标注的硬件版本选择固件。两个版本各自提供恢复镜像、首次安装镜像和升级镜像。

| 硬件版本 | 板型 | 固件下载 |
| --- | --- | --- |
| NN6000 V1 | `link,nn6000-v1` | [V1 发布列表](https://github.com/N-wrt/nwrt-firmware-releases/releases?q=%22NN6000+V1%22) |
| NN6000 V2 | `link,nn6000-v2` | [V2 发布列表](https://github.com/N-wrt/nwrt-firmware-releases/releases?q=%22NN6000+V2%22) |

原厂引导可通过串口和 TFTP 启动同版的 `initramfs-fit-uImage.itb`，再进入 LuCI 上传 `sysupgrade.bin`。`factory.bin` 适用于支持该格式且内核区为 6 MiB 的 eMMC 引导。已运行 Nwrt 的设备可在线升级，也可在 LuCI 中上传同版 `sysupgrade.bin`。

默认 LAN 地址为 `192.168.50.1`。兑换激活码时选择 `LINK-NN6000`。[激活码兑换](https://license.nwrt.bid/account/)

## 京东云 AX6600 雅典娜

雅典娜的板型为 `jdcloud,athena`。已运行 Nwrt 的设备可在线升级，手动升级请选择 `sysupgrade.bin`。首次安装请按雅典娜的首刷流程使用 `factory.bin`。[雅典娜固件下载](https://github.com/N-wrt/nwrt-firmware-releases/releases?q=AX6600)

兑换激活码时选择 **JDCloud AX6600 雅典娜**（`JDC-AX6600`）。[激活码兑换](https://license.nwrt.bid/account/?product_family=JDC-AX6600)

## 京东云 AX1800 Pro

从 `2026.11.28.2` 起，每版提供两种镜像。首次安装 Nwrt 时，按适用于 AX1800 Pro 的首刷流程使用 `factory.bin`。已运行 Nwrt 的设备可在线升级，手动升级时选择 `sysupgrade.bin`。[AX1800 Pro 发布列表](https://github.com/N-wrt/nwrt-firmware-releases/releases?q=%22AX1800+Pro%22)

在 **高级设置 → 系统设置** 中进入升级页面，点击 **检查更新**。请按当前已安装的版本选择菜单。

| 已安装版本 | 升级入口 |
| --- | --- |
| 2026.11.28.1 起 | 维护 → 在线升级 |
| 2026.11.27.2、2026.11.27.3 | 固件维护 → 在线更新 |

点击 **在线升级** 并确认后，路由器会自行下载、校验、刷写并重启。若旧版页面只有下载链接，可在 **本地升级** 中上传文件名以 `sysupgrade.bin` 结尾的镜像。

配套网页资源包可通过在线升级页面中的资源包管理入口安装。

## 更新目录

稳定版目录按设备板型列出固件，各机型可以独立更新。京东云 AX1800 Pro 的板型为 `jdcloud,ax1800-pro`。目录中尚无条目的机型，表示尚未发布正式版本。

- [稳定版更新目录](https://raw.githubusercontent.com/N-wrt/nwrt-firmware-releases/main/update-index.json)
- [目录签名](https://raw.githubusercontent.com/N-wrt/nwrt-firmware-releases/main/update-index.json.sig)
- [usign 验签公钥](./update.pub)
