<div align="center">
  <img src="Resources/Assets.xcassets/AppIcon.appiconset/icon_128x128.png" alt="" width="96" height="96">
  <h1>自在启动台</h1>
  <p>在 Mac 上按自己的方式整理、查找和打开应用。</p>
</div>

<p align="center">
  <a href="README_EN.md">English</a> ·
  <a href="https://github.com/Wjy555618-ai/zizai-launchpad/releases">版本发布</a> ·
  <a href="https://wjy555618-ai.github.io/zizai-launchpad/">获取帮助</a> ·
  <a href="CONTRIBUTING.md">参与开发</a>
</p>

<p align="center">
  <a href="https://github.com/Wjy555618-ai/zizai-launchpad/actions/workflows/quality.yml?query=branch%3Amain"><img src="https://github.com/Wjy555618-ai/zizai-launchpad/actions/workflows/quality.yml/badge.svg?branch=main" alt="main 分支 Quality 工作流"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT 许可证"></a>
</p>

**macOS 13+** · Apple 芯片与 Intel · 简体中文为主

当前为 **1.0.0 候选版**。正式安装包发布后可在 Releases 获取，目前可[从源码运行](#从源码运行)。

![自在启动台的分组视图](AppStore/Screenshots/zh-Hans/01-groups.jpg)

[空间视图](AppStore/Screenshots/zh-Hans/02-space.jpg) · [全部应用](AppStore/Screenshots/zh-Hans/03-all-apps.jpg) · [多实例搜索](AppStore/Screenshots/zh-Hans/04-search.jpg)

## 主要功能

- **分组与自由空间。** 按工作场景整理应用，拖动换序或跨组移动。空间视图支持自由摆放、缩放和撤销。
- **搜索与别名。** 按名称、用途、分组或自定义别名查找应用。同一个应用存在多个安装副本时，可以区分并分别打开。
- **本地应用管理。** 可在启动台里隐藏应用。经过 macOS 授权和明确确认，也可以把符合条件的第三方应用移到系统废纸篓。
- **离线使用。** 布局和偏好保存在本机。应用不包含分析或追踪 SDK。

## 从源码运行

需要完整 Xcode。GitHub Actions 使用 Xcode 26.2 和 26.6 验证，无需安装第三方依赖。

```sh
git clone https://github.com/Wjy555618-ai/zizai-launchpad.git
cd zizai-launchpad
./scripts/build.sh
open ".artifacts.noindex/自在启动台.app"
```

构建脚本生成 Universal 2 应用和匹配的 dSYM，使用本地临时签名。也可以打开 `自在启动台.xcodeproj`，选择共享方案 `自在启动台`，运行 Debug 版。

## 工程与维护

项目使用 Swift、SwiftUI 与 AppKit。应用扫描和布局写入在后台执行，布局支持原子写入、版本迁移与备份恢复。沙盒中的应用扫描与移除授权分别管理。

| 你想了解 | 从这里开始 |
| --- | --- |
| 工程结构与状态模型 | [架构](ARCHITECTURE.md) · [产品行为基线](CURRENT_PRODUCT_BASELINE.md) |
| 首次贡献和本地测试 | [贡献指南](CONTRIBUTING.md) · [Quality 工作流](.github/workflows/quality.yml) |
| 版本变化与发布流程 | [变更记录](CHANGELOG.md) · [发布准备](RELEASE_READINESS.md) |
| 使用帮助与问题反馈 | [支持](SUPPORT.md) · [提交 Issue](https://github.com/Wjy555618-ai/zizai-launchpad/issues/new/choose) |
| 数据与安全 | [隐私政策](PRIVACY_POLICY_ZH.md) · [安全政策](SECURITY.md) |

GitHub CI 运行构建、完整 XCTest 回归套件和行为审计，并编译界面测试。交互式 macOS 上的 `./scripts/verify_release.sh` 另行运行完整独立 XCUITest 套件。[质量证据说明](QUALITY_REPORT.md)

源码采用 [MIT License](LICENSE)。
