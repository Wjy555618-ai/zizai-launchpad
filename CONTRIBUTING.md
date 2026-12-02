# 参与贡献

先用 [README](README.md) 的步骤构建项目。提交缺陷或功能建议时，请使用 [Issue 表单](https://github.com/Wjy555618-ai/zizai-launchpad/issues/new/choose)。安全问题请走 [私密报告入口](SECURITY.md)。

## 工程入口

| 路径 | 职责 |
| --- | --- |
| `自在启动台.xcodeproj` | 共享构建、单元测试和界面测试方案 |
| `Sources/` | 应用界面、目录扫描、启动台状态与持久化 |
| `Resources/` | 图标、应用元数据、隐私清单和沙盒权限 |
| `Tests/XCTest/` | 原生单元与集成测试 |
| `Tests/XCUITests/` | 使用真实界面控件和指针输入的端到端测试 |
| `Tests/`、`scripts/` | 行为、渲染、性能、兼容性与发布审计 |

修改前先看[架构](ARCHITECTURE.md)与[当前产品基线](CURRENT_PRODUCT_BASELINE.md)。把布局计算放在几何模块，把可撤销操作交给现有 Store 事务。修改持久状态时，复核旧布局迁移以及分组、别名和显隐状态的保留。权限变更应对应明确的用户动作，并同步更新说明和验证。

## 按改动选择验证

文档与仓库组织可运行这些检查：

```sh
python3 scripts/verify_documentation.py
python3 scripts/verify_product_truth.py
./scripts/audit_public_repo.sh
```

修改应用代码时，先运行相关测试，再运行共享方案和代码风格检查：

```sh
xcodebuild test \
  -project "自在启动台.xcodeproj" \
  -scheme "自在启动台" \
  -destination "platform=macOS,arch=$(uname -m)"
xcrun swift-format lint --strict --recursive Sources Tests
```

涉及交互时，在获准执行 UI Automation 的 Mac 上运行 `./scripts/run_ui_tests.sh`。涉及界面呈现时，检查深浅色、降低动态效果、降低透明度和紧凑窗口。发布候选的完整验证入口是 `./scripts/verify_release.sh`。

## 提交 Pull Request

1. 从 `main` 创建分支，说明用户问题、改动范围和验证结果。
2. 写明对界面、持久数据、兼容性和权限的实际影响。说明需要在真实 Mac 上复验的部分。
3. 确认 [Quality 工作流](.github/workflows/quality.yml)的四项检查通过，再由维护者合入。托管 CI 编译 XCUITest，真实执行的结果来自交互式 Mac。

发布者操作与分发条件见[发布准备](RELEASE_READINESS.md)。
