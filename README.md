# Personnel PLM 桌面版

[下载最新版本](https://github.com/yunianshu/wenxu-dev-tool-releases/releases/latest) · [查看历史版本](https://github.com/yunianshu/wenxu-dev-tool-releases/releases)

在版本页的 **Assets** 中选择适合自己系统的安装包。

| 系统 | 文件 |
| --- | --- |
| Windows x64 | `_x64-setup.exe` |
| macOS 12.1 及以上 · Intel 处理器 | `_x64.dmg` |
| macOS 12.1 及以上 · Apple 芯片 | `_aarch64.dmg` |
| Linux x64 | `.deb` 或 `.AppImage`（如提供） |

Mac 用户可在苹果菜单的「关于本机」里查看处理器或芯片。自 1.4.201 起提供两种架构的安装包，`.app.tar.gz` 仅供应用内更新使用。

## 在 Mac 上安装和首次打开

1. 打开 DMG，将 Personnel PLM 拖入「应用程序」文件夹，再从「应用程序」启动。
2. 自 1.4.202 起，安装窗口内有中文图示和「安装说明.txt」。本版未经过 Apple 公证。如果提示无法验证开发者，请先核对来源。仅在信任此应用后，按系统版本确认打开。

- [macOS 12.1 至 14](https://support.apple.com/zh-cn/guide/mac-help/mh40616/12.0/mac/12.0) 可按住 Control 键点按应用，选「打开」，再点「打开」。
- [macOS 15 及以上](https://support.apple.com/zh-cn/guide/mac-help/mh40616/15.0/mac/15.0) 请先尝试打开，再到「系统设置」→「隐私与安全性」，在「安全性」下找到 Personnel PLM，点「仍要打开」并按提示确认。

若系统提示应用已损坏或含有恶意软件，请停止安装。无需关闭系统安全防护。

## 从旧版升级

1.4.199 及更早版本使用旧的更新地址。请先退出应用，下载并安装一次最新版。若旧版在 Mac 上无法启动，请用上表对应的 DMG 把应用替换到「应用程序」文件夹。使用 AppImage 时请替换旧文件。

新版可以在应用内点击侧栏底部的版本号，再选择「检查更新」。自动更新会校验更新包签名，无需登录 GitHub。Linux 的应用内更新适用于 AppImage，使用 deb 的用户请下载新版 deb 安装。

本仓库用于分发安装包和更新清单。GitHub 自动生成的 Source code 压缩包仅包含本仓库的说明文件。
