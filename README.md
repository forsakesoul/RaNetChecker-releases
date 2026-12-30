# RaNetChecker

检查一个网站能不能连上，连不上时停在哪一步。输入网址，应用会依次做域名解析、逐个地址连接、校验证书、读取响应头，再给出结论。

## 下载

**Mac（macOS 12 及以上，Apple 芯片和 Intel 通用）**：到 [Releases](../../releases) 下载最新的 DMG，打开后把 RaNetChecker 拖进“应用程序”。安装包有 Developer ID 签名，并通过了 Apple 公证。

**iPhone、iPad（iOS / iPadOS 15 及以上）**：先安装 Apple 的 TestFlight，再打开[测试邀请](https://testflight.apple.com/join/Pp1Ekg9Q)。1.0.0 正在等 Apple 审核，通过后才能安装。

想核对下载是否完整，把 DMG 和 `SHA256SUMS.txt` 放在同一个文件夹，在终端运行：

```bash
shasum -a 256 -c SHA256SUMS.txt
```

## 功能

- 可选 HTTP/2 自动、强制 HTTP/1.1、强制 HTTP/2
- 可选系统 DNS 或 6 个公共 DNS，可选 IPv4 或 IPv6，可改 User-Agent
- 一个域名有多个地址时逐个检测，证书有问题的地址单独标出
- 显示本机公网 IP
- 三套界面：原生、线路、天色，随时切换
- 完整日志可以复制和分享

## 隐私

没有广告、统计和崩溃上报，检测日志只留在你的设备上。每次检测会访问你输入的网站、你选的 DNS，以及查询公网 IP 的第三方服务，详见[隐私说明](PRIVACY.md)。

## 其他

这个仓库只提供安装包，不包含源代码。用到的开源组件和许可见 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)。遇到问题请提 [Issue](../../issues)，贴日志前先删掉不想公开的网址和 IP。
