# 未形设计 · WeShape

未形设计，让想法逐渐成形。这里发布 macOS 与 Windows 桌面版，应用源码单独保存在私有仓库。

[在线体验](https://design.43-135-178-253.sslip.io) · [下载页面](https://design.43-135-178-253.sslip.io/download) · [最新版本](https://github.com/lijinhai255/miaoma-design-ai-releases/releases/latest)

在 [Releases](https://github.com/lijinhai255/miaoma-design-ai-releases/releases) 选择适合设备的安装包：

| 系统 | 文件 |
| --- | --- |
| macOS · Apple 芯片 | `weshape-design-1.0.1-mac-arm64.zip` |
| macOS · Intel 芯片 | `weshape-design-1.0.1-mac-x64.zip` |
| Windows · x64 | `weshape-design-1.0.1-win-x64.zip` |

解压后运行应用。此版本未进行 Apple Developer / Windows 代码签名或公证；macOS 与 Windows 的安全提示应根据系统提示自行确认。请不要全局关闭系统安全防护。

桌面 AI 生成功能沿用本机 Codex CLI 配置；浏览器演示版通过服务端 AI 网关提供生成能力。下载页会分别说明两种使用方式。

每次发布附 `SHA256SUMS` 校验文件。macOS 可运行 `shasum -a 256 安装包.zip`，Windows PowerShell 可运行 `Get-FileHash 安装包.zip -Algorithm SHA256`，与校验文件中的值核对。

Windows 安装包由跨平台构建工具生成；首次发布未在 Windows 真机上完成启动验收。具体已验证范围见各版本说明。
