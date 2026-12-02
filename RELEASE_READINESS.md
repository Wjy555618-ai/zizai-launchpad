# 发布准备状态

本文件是 `1.0.0 (1)` 唯一的发布操作入口，但不手工复制会过期的测试数字。产品基线见 [CURRENT_PRODUCT_BASELINE.md](CURRENT_PRODUCT_BASELINE.md)，质量判定方法见 [QUALITY_REPORT.md](QUALITY_REPORT.md)。

## 代码与产品门槛

发布前必须从当前源码重新执行：

```sh
./scripts/verify_release.sh
./scripts/verify_unsigned_archive.sh
```

`verify_release.sh` 会真实运行 XCTest 和 XCUITest，不以编译代替执行，并在同一总门槛中执行公开仓库候选审计；全部成功后才生成与当前源码指纹绑定的 `.artifacts.noindex/quality-evidence.json`。`verify_unsigned_archive.sh` 负责独立的未签名 Archive 结构检查；任意一条命令失败就停止发布。

精简的 App Store 接力包不携带 GitHub 文档和公开仓库审计脚本，因此不直接执行源码仓库总门槛；它由源码仓库中的 `verify_app_store_handoff.sh` 在干净解压目录内按接力包边界独立复验。

## GitHub 版本发布

[公开仓库](https://github.com/Wjy555618-ai/zizai-launchpad)使用受保护的 `main`。合并前需要 Xcode 26.2 和 26.6 的 core 与 runtime 四项检查。托管 CI 完整编译 XCUITest，真实运行由同一提交在交互式 macOS 上完成。

1. 选择已合并且 Quality 全绿的准确提交。在交互式 Mac 上完成本页的发布验证，保留源码指纹、测试证据与未签名 Archive 审计结果。
2. 核对 `MARKETING_VERSION`、构建号和 `CHANGELOG.md`。为首发冻结对应变更，并在该提交创建签名版本标签 `v1.0.0`。
3. 在 [GitHub Releases](https://github.com/Wjy555618-ai/zizai-launchpad/releases) 新建草稿。写清版本、兼容性、获取方式、主要变化和已知限制。验证通过后附上同一版本的证据链接与适用的资产校验和。
4. 核对草稿绑定的标签与资产。源码归档随标签生成。Mac App Store 发布后给出真实商店链接。如另行选择 GitHub 二进制分发，需先完成独立的 Developer ID 签名、公证和安装验证，再上传对应资产。
5. 发布后从公开页面检查版本、标签、发布说明与安装入口，验证附件校验值。若发现问题，按新版本修复并记录变更，保留已发布标签的可追溯性。

## Mac App Store

发布 Archive 使用 `./scripts/archive_app_store.sh`。当前工程已配置产品 Bundle ID 与签名 Team。发布机需要可用的 Apple Distribution 证书、描述文件和 App Store Connect 权限。提交前完成产品信息、截图、隐私与上架范围配置，使用正式签名产物执行 Validate App 并核对上传处理状态。

本地构建产物使用临时签名。App Store 上传包由商店分发链路处理。

## 专项环境证据

自动化通过后仍需留存真实 macOS 13、Intel Mac、VoiceOver、多显示器、睡眠唤醒和长时间运行记录。这些是发布风险证据，不得从 Universal 2 编译或模型测试中推断。

正式签名产物还必须逐项完成两条由系统状态参与的人工验收链路：

1. 在设置中选择额外应用目录，确认扫描结果；完全退出并重启，确认 app-scoped 只读扫描书签恢复；移除授权后确认该目录不再参与后续扫描。另用可恢复的第三方测试应用验证首次管理授权、运行中拦截、确认后移入废纸篓、访达恢复和设置内移除管理授权。
2. 开启登录启动并完成系统批准，注销或重启后确认应用以 accessory 身份静默准备且不抢焦点；用户主动打开后窗口立即出现；关闭登录启动后确认系统注册已移除。

仓库内测试验证授权生命周期、失败恢复与登录项事务语义，但没有正式身份和真实系统批准时，不得把模型或 ad-hoc 结果写成上述系统集成路径已经通过。

## 对外状态

- GitHub Actions 报告托管检查结果，交互式 Mac 的执行结果由当前源码对应的质量证据记录。
- GitHub 版本以实际发布的签名标签和 Release 为准。Mac App Store 可用性以公开商店页面为准。
