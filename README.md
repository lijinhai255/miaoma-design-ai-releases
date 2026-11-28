# AI 设计工具 · 桌面客户端下载

这里仅发布桌面安装包与版本说明，应用源码单独保存在私有仓库。

在 [Releases](https://github.com/lijinhai255/miaoma-design-ai-releases/releases) 选择适合设备的安装包：

| 系统 | 文件 |
| --- | --- |
| macOS · Apple 芯片 | `miaoma-design-ai-1.0.0-mac-arm64.zip` |
| macOS · Intel 芯片 | `miaoma-design-ai-1.0.0-mac-x64.zip` |
| Windows · x64 | `miaoma-design-ai-1.0.0-win-x64.zip` |

解压后运行应用。此版本未进行 Apple Developer / Windows 代码签名或公证；macOS 与 Windows 的安全提示应根据系统提示自行确认。请不要全局关闭系统安全防护。

桌面 AI 生成功能沿用本机 Codex CLI 配置；浏览器演示版通过服务端 AI 网关提供生成能力。下载页会分别说明两种使用方式。

每次发布附 `SHA256SUMS` 校验文件。macOS 可运行 `shasum -a 256 安装包.zip`，Windows PowerShell 可运行 `Get-FileHash 安装包.zip -Algorithm SHA256`，与校验文件中的值核对。

Windows 安装包由跨平台构建工具生成；首次发布未在 Windows 真机上完成启动验收。具体已验证范围见各版本说明。
