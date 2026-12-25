# deploy/

本目录存放 root 收尾阶段自动安装的物料。**第三方模块包不随本仓库分发**，
`install_managers.sh` 会在本地缺包时从各自官方 Release 下载到本目录。

| 文件 | 来源 | 许可 |
|---|---|---|
| `KernelSU-manager.apk` | [tiann/KernelSU](https://github.com/tiann/KernelSU) v3.3.0 | GPL-3.0 |
| `ZygiskNext.zip`（不随仓库分发） | [Dr-TSNG/ZygiskNext](https://github.com/Dr-TSNG/ZygiskNext) v1.5.3 | 自 v4-0.9.2 起保留全部权利，禁止修改 / 再分发 / 提取 |
| `LSPosed-zygisk.zip`（不随仓库分发） | [LSPosed/LSPosed](https://github.com/LSPosed/LSPosed) v2.2.3 | v2.x 为官方签名预编译分发；GPL-3.0 仅适用于归档的 v1.9.2 及更早源码 |

## 手动准备（无网络时）

从官方 Release 页下载后放入本目录：

- ZygiskNext v1.5.3：
  https://github.com/Dr-TSNG/ZygiskNext/releases/download/v1.5.3/Zygisk-Next-1.5.3-880-22a1bf5-release.zip
  → 保存为 `deploy/ZygiskNext.zip`
- LSPosed v2.2.3：
  https://github.com/LSPosed/LSPosed/releases/download/v2.2.3/LSPosed-v2.2.3-7982-release.zip
  → 保存为 `deploy/LSPosed-zygisk.zip`

版权归各自作者所有，本仓库不主张对这些第三方组件的任何权利，也不再分发其二进制。
