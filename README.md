# gtrash for TerraMaster TOS

在终端运行 gtrash，将文件移入当前用户的回收站，之后可搜索和恢复。上游开发者为 umlx5h，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-gtrash/releases)

```sh
gtrash put ./old-report.txt
gtrash find old-report.txt
```

请将示例文件名换成要移入回收站的文件。运行 `gtrash restore` 可在终端界面选择要恢复的项目。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包提供上游许可。 [官方 Release](https://github.com/umlx5h/gtrash/releases/tag/v0.0.6) · [对应版本源码](https://github.com/umlx5h/gtrash/tree/v0.0.6) · [源码归档](https://github.com/umlx5h/gtrash/archive/refs/tags/v0.0.6.tar.gz)
