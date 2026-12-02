<div align="center">
  <img src="Resources/Assets.xcassets/AppIcon.appiconset/icon_128x128.png" alt="" width="96" height="96">
  <h1>Zizai Launchpad</h1>
  <p>Organize, find, and open Mac apps your way.</p>
</div>

<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="https://github.com/Wjy555618-ai/zizai-launchpad/releases">Releases</a> ·
  <a href="https://wjy555618-ai.github.io/zizai-launchpad/">Support</a> ·
  <a href="CONTRIBUTING.md">Contributing</a>
</p>

<p align="center">
  <a href="https://github.com/Wjy555618-ai/zizai-launchpad/actions/workflows/quality.yml?query=branch%3Amain"><img src="https://github.com/Wjy555618-ai/zizai-launchpad/actions/workflows/quality.yml/badge.svg?branch=main" alt="Quality workflow for main"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

**macOS 13+** · Apple silicon and Intel · Simplified Chinese interface

**1.0.0 is in preparation.** Until the first installer is available, developers can [build from source](#build-from-source).

![The grouped app view in Zizai Launchpad](AppStore/Screenshots/zh-Hans/01-groups.jpg)

[Spatial canvas](AppStore/Screenshots/zh-Hans/02-space.jpg) · [All apps](AppStore/Screenshots/zh-Hans/03-all-apps.jpg) · [Multi-instance search](AppStore/Screenshots/zh-Hans/04-search.jpg)

## Features

- **Groups and a spatial canvas.** Arrange apps around your work. Drag to reorder or move across groups, and zoom or undo changes on the canvas.
- **Search and aliases.** Find apps by name, purpose, group, or custom alias. Search distinguishes separately installed copies of the same app.
- **Local app management.** Hide apps from the launcher. Move eligible third-party app bundles to the system Trash after granting macOS permissions and confirming the action.
- **Offline by design.** Your layout and preferences stay on your Mac. The app includes no analytics or tracking SDKs.

## Build from source

Install full Xcode. GitHub Actions verifies Xcode 26.2 and 26.6. No third-party dependencies are required.

```sh
git clone https://github.com/Wjy555618-ai/zizai-launchpad.git
cd zizai-launchpad
./scripts/build.sh
open ".artifacts.noindex/自在启动台.app"
```

The script builds a Universal 2 app and matching dSYM with local ad-hoc signing. For Debug, open `自在启动台.xcodeproj` and run the shared `自在启动台` scheme.

## Engineering and maintenance

The app uses Swift, SwiftUI, and AppKit. Scanning and persistence run in the background. Layout storage supports atomic writes, schema migration, and backup recovery. In the sandbox, read access for scanning and write access for app removal are granted separately.

| If you are looking for | Start here |
| --- | --- |
| Architecture and product behavior | [Architecture](ARCHITECTURE.md) · [Product baseline](CURRENT_PRODUCT_BASELINE.md) |
| Development and testing | [Contributing](CONTRIBUTING.md) · [Quality workflow](.github/workflows/quality.yml) |
| Changes and release process | [Changelog](CHANGELOG.md) · [Release readiness](RELEASE_READINESS.md) |
| Help and bug reports | [Support](SUPPORT.md) · [Open an issue](https://github.com/Wjy555618-ai/zizai-launchpad/issues/new/choose) |
| Data and security | [Privacy policy](PRIVACY_POLICY_ZH.md) · [Security policy](SECURITY.md) |

GitHub CI builds the app, runs the deterministic native regression suite and behavior audits, and compiles the UI tests. On an interactive Mac, `./scripts/verify_release.sh` also executes the full end-to-end suite. See the [quality report](QUALITY_REPORT.md) for the evidence each environment produces.

Source code is available under the [MIT License](LICENSE).
