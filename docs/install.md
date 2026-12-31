# 安装说明

安装包都在 [Releases](https://github.com/forsakesoul/RaNetChecker-releases/releases/latest)。选哪个文件见[首页](../README.md#安装)。

## Mac

需要 macOS 12 及以上，Apple 芯片和 Intel 通用。打开 DMG，把 RaNetChecker 拖进“应用程序”。安装包有 Developer ID 签名，并通过了 Apple 公证。

## Windows

需要 Windows 10 及以上。双击安装程序即可，应用只装给当前用户，不需要管理员权限。

**提示“Windows 已保护你的电脑”或“未知发布者”**：安装包没有代码签名。先按下面的方法核对校验值，确认一致后点“更多信息”，再点“仍要运行”。

**提示缺少 WebView2**：界面由微软的 WebView2 组件绘制，多数电脑已自带。没有时，安装程序会问你要不要打开[微软的下载页](https://developer.microsoft.com/microsoft-edge/webview2/)，装好后再打开 RaNetChecker。

## Linux

需要 GTK 3 和 WebKitGTK 4.1，也就是 Debian 12、Ubuntu 22.04、Fedora 36、RHEL 9 或更新的系统。

Debian、Ubuntu，在下载目录运行：

```bash
sudo apt install ./ranetchecker_1.0.1_amd64.deb
```

Fedora、RHEL：

```bash
sudo dnf install ./ranetchecker-1.0.1-1.x86_64.rpm
```

用 deb 或 rpm 安装时，缺的组件会自动装上。用 tar.gz 时要自己先装好：

```bash
mkdir ranetchecker && tar -xzf ranetchecker-1.0.1-linux-amd64.tar.gz -C ranetchecker
./ranetchecker/ranetchecker
```

ARM64 电脑把文件名里的 `amd64` 换成 `arm64`，`x86_64` 换成 `aarch64`。

选“系统 DNS”时，`.local` 这类局域网域名的结果可能和系统自带的不同。

## iPhone 和 iPad

需要 iOS / iPadOS 15 及以上。先从 App Store 安装 Apple 的 TestFlight，再打开[测试邀请](https://testflight.apple.com/join/Pp1Ekg9Q)。打开链接即可安装 1.0.0；1.0.1（含自定义 DNS）已提交 TestFlight 审核，通过后在 TestFlight 里更新。

## 核对下载是否完整

从同一个版本下载 `SHA256SUMS.txt`，和安装包放在同一个文件夹。

Mac 或 Linux，在终端运行，显示 `OK` 就是完整的：

```bash
shasum -a 256 --ignore-missing -c SHA256SUMS.txt
```

Windows，在 PowerShell 里运行，再和 `SHA256SUMS.txt` 里同名文件那一行对比：

```powershell
Get-FileHash .\ranetchecker-setup-1.0.1-amd64.exe
```
