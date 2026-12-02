<div align="center">

# VIPFucker

### 面向已适配 Android 应用的 LSPosed 模块

[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://www.android.com/) [![LSPosed](https://img.shields.io/badge/LSPosed-API%20102-blue)](https://github.com/LSPosed/LSPosed) [![Download](https://img.shields.io/badge/APK-Releases-orange)](https://github.com/qianqi32/vipfucker/releases)

**[下载安装包](https://github.com/qianqi32/vipfucker/releases) · [问题反馈](https://github.com/qianqi32/vipfucker/issues/new/choose) · [Telegram 频道](https://t.me/VIPFuckerApp)**

</div>

---

VIPFucker 为已适配的应用加载对应规则，并在模块界面展示应用安装情况、推荐版本和 LSPosed 作用域状态。

## ✨ 主要功能

| 功能 | 说明 |
| --- | --- |
| **应用适配** | 按目标应用加载对应规则；实际效果以目标应用版本及设备环境为准 |
| **状态查看** | 集中查看已适配应用、安装版本和作用域状态 |
| **作用域申请** | 在模块界面发起申请，并通过 LSPosed 通知确认授权 |
| **云端规则** | 联网获取并缓存目标应用规则 |
| **外观与语言** | 支持 Material 3、MIUIX、COUI 界面风格与主题设置，支持外观配置导入和导出 |
| **手势交互** | 支持横移返回和页面切换，可选择原生、跨轴拦截或 iOS 风格的页面切换模式 |
| **检查更新** | 在应用内检查正式版更新 |

## 📱 已适配应用

v0.0.9 的云端目录目前包含 370 个目标包，其中 304 个在 APK 本地目录中，另外 66 个需要联网同步目录并获取规则；同名应用的不同包名分别计数。[查看已适配应用与推荐版本](SUPPORTED_APPS.md)。列表不代表所有版本或功能均已在设备上验证。

## 🚀 安装与使用

**安装条件：**Android 8.0（API 26）或更新版本、支持模块 API 102 的 LSPosed 环境，以及所需的目标应用。

1. 从 [v0.0.9 Release](https://github.com/qianqi32/vipfucker/releases/tag/v0.0.9) 下载并安装 APK。
2. 在 LSPosed 中启用 VIPFucker。
3. 联网打开模块，同步应用目录后为需要使用的目标应用申请作用域，并在 LSPosed 通知中确认。
4. 重启目标应用进程，再检查对应功能；部分规则只在应用启动时生效。

首次获取对应规则需要网络。云端目录会缓存约 6 小时；若暂未显示云端目标，请联网等待缓存过期后重新打开模块。没有桌面入口的应用可能受 Android 包可见性限制。旧版云规则已停止提供，请使用 0.0.9。

更新模块时应使用相同签名的安装包。不同签名无法直接覆盖安装；如果设备上装过版本编号更高的开发包，也无法直接降级覆盖。

## ❓ 常见问题

**显示“未运行”？** 确认已在 LSPosed 中启用模块，然后重新打开 VIPFucker。

**应用在列表中，却没有生效？** 检查作用域是否已经授权、目标应用版本是否符合推荐版本，首次获取规则时确认网络可用，再重启目标应用。显示在列表中不代表作用域已获授权。

**更新模块后仍未生效？** 重启目标应用进程。切换界面并不能让所有规则即时重新加载。

## 问题反馈

遇到故障或希望适配新的应用，请在 [Issues](https://github.com/qianqi32/vipfucker/issues/new/choose) 中选择“问题反馈”或“适配请求”。反馈前请先搜索已有问题，并提供目标应用版本与必要的复现信息。Issues 是公开页面；上传截图或日志前请遮盖账号、令牌等私人信息，不要上传安装包。

## ⚠️ 使用须知

- 模块会影响目标应用的运行行为，系统、框架或目标应用更新后可能失效或引发异常。使用前请自行备份重要数据。
- 使用前请确认已取得必要授权，并遵守目标应用的用户协议及适用的法律法规。
- 安装包以本仓库 Releases 附件为准，请勿从不明来源获取。项目动态见 [Telegram 频道](https://t.me/VIPFuckerApp)。

---

<div align="center">

如果这个项目对你有帮助，欢迎点一个 ⭐ Star。

</div>
