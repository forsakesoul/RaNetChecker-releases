<div align="center">

# RaNetChecker

[![版本](https://img.shields.io/github/v/release/forsakesoul/RaNetChecker-releases?label=%E7%89%88%E6%9C%AC)](https://github.com/forsakesoul/RaNetChecker-releases/releases/latest)

**检查一个网站能不能连上，连不上时停在哪一步。**

支持 Mac、Windows、Linux、iPhone 和 iPad

[下载](https://github.com/forsakesoul/RaNetChecker-releases/releases/latest) · [安装](#安装) · [快速上手](#快速上手) · [隐私](#隐私)

</div>

<img src="docs/media/overview.png" alt="线路界面：从本机经域名解析到两个网站地址，再到网站返回，结论是可以正常访问" width="100%">

## 特性

<table>
<tr>
<td width="42%" valign="middle">

### 先给结论

直接写明“可以正常访问”“证书已过期”“域名不存在”，不用自己从日志里找原因。

</td>
<td width="58%">

<img src="docs/media/conclusion.png" alt="原生界面：结论是证书已过期，下面列出地址、域名解析和证书的结果" width="100%">

</td>
</tr>
<tr>
<td width="42%" valign="middle">

### 每个地址单独检测

一个域名有多个地址时，逐个连接、逐个校验证书。哪一个有问题、停在哪一步，在线路上单独标出来。

</td>
<td width="58%">

<img src="docs/media/addresses.png" alt="线路界面：两个地址中一个正常返回，另一个因证书过期停下" width="100%">

</td>
</tr>
<tr>
<td width="42%" valign="middle">

### 三套界面

原生、线路、天色，随时切换，检测途中也能换。下次打开还是你选的那一套。

</td>
<td width="58%">

<img src="docs/media/styles.png" alt="同一个检测结果在原生、线路、天色三套界面里的样子" width="100%">

</td>
</tr>
<tr>
<td width="42%" valign="middle">

### 完整日志

每一步的时间、结果和网站返回的响应头都在日志里，可以一键复制。Mac 和 iPhone 版还能直接分享。

</td>
<td width="58%">

<img src="docs/media/log.png" alt="完整日志窗口：带时间的检测步骤和响应头，左下角有复制全部" width="100%">

</td>
</tr>
</table>

### 其他能力

- **协议**：HTTP/2 自动、强制 HTTP/1.1、强制 HTTP/2
- **DNS**：系统 DNS、6 个公共 DNS 中的一个，或自己填一个 IPv4 或 IPv6 地址（iPhone、iPad 从 1.0.1 起支持）
- **地址**：IPv4 或 IPv6，也可以直接输入局域网地址
- **User-Agent**：常见浏览器预设，或自己填写
- **公网 IP**：显示本机的 IPv4 和 IPv6 公网地址

## 支持范围

| 系统 | 要求 | 状态 |
|---|---|---|
| Mac | macOS 12 及以上，Apple 芯片和 Intel 通用 | 已通过 Apple 公证 |
| Windows | Windows 10 及以上，x64 和 ARM64 | 没有代码签名 |
| Linux | Debian 12、Ubuntu 22.04、Fedora 36、RHEL 9 及以上，x64 和 ARM64 | 需要 GTK 3 和 WebKitGTK 4.1 |
| iPhone、iPad | iOS / iPadOS 15 及以上 | TestFlight 测试，1.0.0 可安装，1.0.1 等 TestFlight 审核 |

- 只读取响应头，不跟随跳转，不代表网页内容能完整加载。
- Windows 和 Linux 版通过了自动测试，但没有在真实电脑上逐项试用；ARM64 版只编译和核对过，没有运行过。
- 还没有在 macOS 12 和 iOS 15 实机上测试过。

## 安装

到 [Releases](https://github.com/forsakesoul/RaNetChecker-releases/releases/latest) 下载对应的文件：

| 系统 | 选哪个文件 | 怎么装 |
|---|---|---|
| Mac | `.dmg` | 打开后把 RaNetChecker 拖进“应用程序” |
| Windows | `-amd64.exe`，ARM 处理器选 `-arm64.exe` | 双击安装，不需要管理员权限 |
| Debian、Ubuntu | `_amd64.deb`，ARM 选 `_arm64.deb` | `sudo apt install ./文件名` |
| Fedora、RHEL | `.x86_64.rpm`，ARM 选 `.aarch64.rpm` | `sudo dnf install ./文件名` |
| 其他 Linux | `-linux-amd64.tar.gz`，ARM 选 `-linux-arm64.tar.gz` | 解压后运行 `ranetchecker` |
| iPhone、iPad | [TestFlight 邀请](https://testflight.apple.com/join/Pp1Ekg9Q) | 先安装 Apple 的 TestFlight，打开链接即可安装 1.0.0；1.0.1 已提交 TestFlight 审核，通过后在 TestFlight 里更新 |

Windows 提示“未知发布者”、缺少 WebView2，或者想核对下载是否完整，见[安装说明](docs/install.md)。

## 快速上手

1. 打开 RaNetChecker，输入网址，例如 `https://www.example.com`。不写 `https://` 时按 `http://` 检测。
2. 点“开始检测”。应用会依次解析域名、连接每个地址、校验证书、读取响应头。
3. 看最上面的结论。想看细节，打开“响应头和完整日志”。

> [!WARNING]
> 日志里会有你输入的网址、解析到的地址和你的公网 IP。发给别人之前，先删掉不想公开的内容。

## 隐私

没有广告、统计和崩溃上报，检测日志只留在你的设备上。每次检测会访问你输入的网站、你选的 DNS，以及查询公网 IP 的第三方服务，详见[隐私说明](PRIVACY.md)。

## 文档

| 文档 | 内容 |
|---|---|
| [安装说明](docs/install.md) | 各系统的安装细节、常见提示和校验方法 |
| [隐私说明](PRIVACY.md) | 一次检测会连接谁，哪些数据留在本机 |
| 第三方许可 | [Mac、iPhone、iPad](THIRD-PARTY-NOTICES.txt)，[Windows、Linux](THIRD-PARTY-NOTICES-desktop.txt) |

## 反馈

遇到问题请提 [Issue](https://github.com/forsakesoul/RaNetChecker-releases/issues)，写明系统版本和操作步骤。

这个仓库只提供安装包，不包含源代码。
