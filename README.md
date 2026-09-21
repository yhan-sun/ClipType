<div align="center">

<img src="assets/branding/cliptype-primary.svg" width="112" alt="ClipType" />

# ClipType

**把剪贴板里的文字，安全地输入到当前窗口。**

本地运行 · 隐私优先 · 原生输入 · Windows / macOS · Rust

[简体中文](README.md) · [English](README.en.md)

[下载](https://github.com/yhan-sun/ClipType/releases) · [快速开始](#快速开始) · [输入模式](#输入模式) · [安全与隐私](#安全与隐私) · [开发文档](docs/README.md)

[![Release](https://img.shields.io/github/v/release/yhan-sun/ClipType?include_prereleases&label=release)](https://github.com/yhan-sun/ClipType/releases)
[![CI](https://img.shields.io/github/actions/workflow/status/yhan-sun/ClipType/ci.yml?branch=main&label=CI)](https://github.com/yhan-sun/ClipType/actions/workflows/ci.yml)
[![Rust](https://img.shields.io/badge/Rust-1.98-orange?logo=rust)](rust-toolchain.toml)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#许可证)

</div>

---

## ClipType 是什么

ClipType 是一个本地运行的剪贴板输入工具。

复制一段文字，切换到目标窗口，然后触发 ClipType。它会读取**当前剪贴板**，通过受控的原生键盘输入或普通粘贴，把内容送到你触发时所在的目标位置。

它适合这些场景：

- 目标应用不方便直接粘贴，需要模拟键盘输入；
- 希望控制输入速度、抖动或逐字符输入；
- 输入代码时，希望配合编辑器自动缩进、括号补全；
- 不希望安装带云同步、剪贴板历史或遥测的重型工具；
- 希望输入过程有明确的目标校验、取消机制和安全边界。

ClipType **不是**剪贴板管理器、键盘记录器、宏工具、远程控制软件，也不会尝试绕过系统权限边界。

> [!IMPORTANT]
> 当前公开预发布版本为 **v0.2.0-beta.9**。  
> Windows x86_64 是主要 Beta 平台；macOS Apple Silicon arm64 当前仍属于 Testing Preview。

## 一眼看懂

| 能力 | ClipType 的做法 |
| --- | --- |
| **显式触发** | 只有用户主动触发后才读取当前剪贴板并开始输入 |
| **目标保护** | 触发时记录目标证据，真正输入前再次验证，目标变化则停止 |
| **Unicode 输入** | 支持 ASCII、中文、Emoji、组合字符、换行与 Tab 等文本 |
| **多种模式** | Keyboard / Clipboard / Code / Auto |
| **可控速度** | 支持真实 chars/s、有限抖动和可选纠错式错字模拟 |
| **独立取消** | 输入过程中可以通过独立快捷键停止剩余动作 |
| **隐私优先** | 不保存剪贴板历史，不上传文本，不记录窗口标题和输入内容 |
| **失败保守** | 原生输入出现 partial / unknown progress 时不会盲目重试 |
| **本地运行** | 单个普通用户进程，不自动提权，不跨越完整性/权限边界 |
| **可验证发布** | Release 提供 SHA-256、构建信息、依赖清单与来源证明 |

## 快速开始

### Windows

推荐环境：**Windows 11 x64**。

1. 打开 [GitHub Releases](https://github.com/yhan-sun/ClipType/releases)。
2. 下载最新 `ClipType-*-windows-x86_64.zip`。
3. 解压后运行 `install.ps1` 进行当前用户安装；也可以直接使用便携版可执行文件。
4. 启动 ClipType，配置 Trigger / Cancel 快捷键和输入模式。
5. 复制文本 → 聚焦目标窗口 → 按下 Trigger。

安装默认不需要管理员权限。

> Windows 10 22H2 x64 属于 best-effort API-compatible 平台。  
> Windows ARM64、32 位 Windows、Server Core、服务会话和非交互会话当前不在发布范围内。

### macOS

当前提供 **Apple Silicon arm64 Testing Preview**：

- ZIP / DMG；
- ad-hoc 签名；
- 尚未提供 Developer ID / notarization；
- 不包含 Intel、Rosetta 或 Universal 2 支持承诺。

macOS 需要 Accessibility 权限才能执行系统级输入。请以对应 Release 的说明和 [兼容性文档](docs/COMPATIBILITY.md) 为准。

## 怎么用

ClipType 的基本流程很简单：

```text
复制文本
   ↓
聚焦目标应用
   ↓
按下 Trigger
   ↓
锁定目标 + 读取当前剪贴板
   ↓
选择并冻结本次输入计划
   ↓
再次验证目标 / 修饰键 / 权限 / 剪贴板版本
   ↓
受控输入
   ↓
完成或安全停止
```

一次只允许一个活动输入会话。

如果输入尚未结束时再次触发，ClipType 会返回 Busy，而不是排队创建第二个输入任务。

## 输入模式

### Keyboard

逐个语义动作发送原生键盘输入。

适合希望获得“像键盘一样输入”的场景：

- Unicode 文本；
- 中文、Emoji、组合字符；
- 换行和 Tab；
- 精确 chars/s；
- bounded jitter；
- 可选 corrected typo。

每个动作之间都可以进行取消、目标和修饰键检查。

### Clipboard

使用**用户当前已经存在的剪贴板**执行一次普通 Paste。

ClipType 会：

1. 读取内容无关的剪贴板 revision；
2. 输入前确认 revision 没有发生变化；
3. 只发送一次普通粘贴快捷键。

ClipType **不会**：

- 临时覆盖剪贴板；
- 清空剪贴板；
- 保存并恢复剪贴板；
- 建立剪贴板历史。

### Code

专门面向代码和结构化文本的 Keyboard-only 模式。

它会尽量配合编辑器本身的：

- 自动缩进；
- `()` / `{}` / `[]` 自动配对；
- `""` / `''` 自动配对；
- 已生成闭合符号的光标跨越。

Code 模式不会读取编辑器内容、DOM、选区或光标附近文本，也不会退回 Clipboard 模式。

它本质上仍然是一个**输入计划**，不是编辑器自动化。

### Auto

根据：

- 文本是否包含非 ASCII；
- payload 大小；
- 当前平台可验证能力；

在一次会话开始前选择一个后端，并在本次会话期间保持不变。

对于中文、Emoji、组合字符或混合 Unicode，如果 guarded paste 可用，Auto 会优先使用 Clipboard 路径；否则可以选择已验证的 Unicode Keyboard 路径。

显式选择的 Keyboard / Clipboard / Code **不会静默 fallback**。

## 输入体验

ClipType 不只有 Slow / Normal / Fast 三档，而是使用真实的字符速率：

```text
characters per second
```

同时支持：

- 有界 jitter；
- 可选的相邻键错字概率；
- `错误字符 → Backspace → 正确字符` 的纠错模拟；
- 对非 ASCII、导航动作等不安全场景禁用伪造错字。

这些功能只改变输入节奏，不会降低目标验证、取消、权限和失败处理的安全要求。

## 安全与隐私

ClipType 的设计原则是：**文本可以敏感，但程序不应该把它变成持久数据。**

### ClipType 不做什么

- 不保存剪贴板历史；
- 不持续监听并持久化剪贴板明文；
- 不上传剪贴板或输入内容；
- 不记录窗口标题；
- 不读取目标输入框内容；
- 不记录输入文本的前缀、后缀、哈希、指纹或样本；
- 不自动提权；
- 不尝试绕过 Windows Integrity / macOS Accessibility 等系统边界；
- 不在 partial / unknown progress 后盲目重试。

### 目标保护

目标窗口在读取剪贴板之前就会被记录。

真正执行输入前，ClipType 会重新检查目标证据。如果目标发生变化、消失，或证据退化到无法安全确认，就停止后续输入。

ClipType 不会在输入途中自动“跟随”新焦点。

### 修饰键保护

ClipType 会观察用户真实按住的 Ctrl / Alt / Shift / Win / Command 等修饰键。

它不会主动释放用户正在按住的物理按键。

### 有界执行

剪贴板读取、修饰键等待、原生输入批次、取消检查、线程退出和 shutdown 都有明确边界，避免输入任务无限等待或无限重试。

> [!WARNING]
> 剪贴板可能包含密码、密钥、命令或其他敏感内容。  
> 在终端、管理工具或其他具有副作用的目标中触发前，请自行确认文本内容。

更多细节见 [Security & Privacy](docs/SECURITY_PRIVACY.md)。

## 平台状态

| 平台 | 状态 | 说明 |
| --- | --- | --- |
| Windows 11 x64 | **Beta / 推荐** | 主要客户端平台 |
| Windows 10 22H2 x64 | Best effort | API 兼容，但需注意系统生命周期与安全更新 |
| Windows Server 2022 / 2025 | CI reference | 用于机制与构建验证，不等于所有物理桌面场景认证 |
| macOS Apple Silicon arm64 | **Testing Preview** | Flutter + AppKit + Rust；ad-hoc 签名，未 notarize |
| Windows ARM64 | 未发布 | 当前不在 Release 范围 |
| 32-bit Windows | 未支持 | 当前不在 Release 范围 |
| Intel / Universal 2 macOS | 未承诺 | 当前 Preview 仅 arm64 |
| Linux | 未支持 | 当前没有产品发布 |

完整边界见 [Compatibility](docs/COMPATIBILITY.md)。

## Windows 产品体验

Windows 版本提供：

- 原生系统托盘图标与菜单；
- 全局 Trigger 和独立 Cancel 快捷键；
- Keyboard / Clipboard / Code / Auto 模式；
- 精确 chars/s；
- jitter；
- corrected typo probability；
- 快捷键冲突检测和事务式替换；
- 开机启动；
- 当前用户级配置；
- 配置备份恢复；
- 无管理员权限的当前用户安装/卸载；
- 不包含用户文本的状态和诊断信息。

配置说明见 [Configuration](docs/CONFIGURATION.md)。

## macOS Apple Silicon Preview

macOS 当前采用：

```text
Flutter UI
   ↓
Swift / AppKit Shell
   ↓
Fixed C ABI
   ↓
Rust Coordinator
   ↓
cliptype-core / platform / macOS adapters
```

Flutter 负责设置界面；Swift/AppKit 负责：

- 菜单栏；
- Settings 窗口生命周期；
- Accessibility；
- 全局快捷键；
- Startup；
- macOS 应用生命周期。

Rust 仍然负责：

- 配置验证；
- session reservation；
- backend selection；
- target / modifier / revision safety；
- pacing；
- cancellation；
- outcome classification。

UI 层不会直接读取剪贴板或自行实现输入策略。

## 架构

ClipType 使用 Ports & Adapters 风格，把策略、平台契约、运行时协调和原生实现分开。

```text
                    cliptype-core
                    /          \
                   ↓            ↓
          cliptype-platform    policy
                   ↓
              cliptype-app
             /            \
            ↓              ↓
 cliptype-windows     cliptype-macos
       ↓                    ↓
 Windows App         Swift/AppKit + Flutter
```

核心约束：

- `cliptype-core` 不依赖平台 API；
- 平台 Adapter 不决定产品策略；
- UI 不直接实现输入策略；
- 每个平台通过统一的 native-neutral contract 接入；
- 发布流程负责可复现产物、来源身份和签名/证明。

这使 Windows 与 macOS 可以共享核心安全语义，而不强行共享所有平台实现。

详细设计见 [Architecture](docs/ARCHITECTURE.md)。

## 仓库结构

```text
apps/
├── cliptype/                  Windows 产品入口与受控测试 Harness
└── cliptype-flutter/          macOS Apple Silicon Flutter 前端

crates/
├── cliptype-core/             平台无关策略、状态、限制、配置、输入计划
├── cliptype-platform/         native-neutral ports 与结果契约
├── cliptype-app/              Coordinator、会话与持久化设置边界
├── cliptype-windows/          Win32 clipboard / target / input / tray / hotkey
├── cliptype-macos/            macOS clipboard / target / input / permission / hotkey
├── cliptype-flutter-bridge/   Flutter / Swift 到 Rust 的固定 C ABI
└── cliptype-ui/               Windows presentation dependency

docs/                         架构、安全、兼容性、测试、ADR 与发布文档
packaging/                    安装与打包
release/                      Release 版本信息
qa/                           QA / evidence
scripts/                      CI、验证和发布脚本
```

## 开发

### 环境

- Rust `1.98.0`，由 `rust-toolchain.toml` 固定；
- Windows：原生 Adapter、产品测试和打包；
- macOS Apple Silicon：macOS 产品验证；
- Flutter：版本以仓库 CI / 项目配置为准；
- PowerShell：Windows 打包脚本。

### Native-neutral 检查

```bash
cargo fmt --all -- --check

cargo check --locked --all-targets \
  -p cliptype-core \
  -p cliptype-platform \
  -p cliptype-app

cargo test --locked \
  -p cliptype-core \
  -p cliptype-platform \
  -p cliptype-app

cargo clippy --locked --all-targets \
  -p cliptype-core \
  -p cliptype-platform \
  -p cliptype-app \
  -- -D warnings
```

### Windows Workspace

```bash
cargo check --workspace --all-targets --locked
cargo test --workspace --locked
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo build --release --locked -p cliptype
```

部分 Controlled E2E 会临时把**生成的测试 fixture**放入当前剪贴板，因此必须显式 opt-in；CI 已在隔离任务中处理这些条件。

## 测试与质量门禁

ClipType 不把“CI 绿了”等同于“所有真实应用都兼容”。

仓库分别验证：

- Rust fmt / check / test / Clippy；
- Native-neutral policy；
- Windows workspace；
- Windows controlled E2E；
- Windows 2022 / 2025 compatibility；
- Windows package install / run / uninstall；
- backend benchmark；
- macOS Apple Silicon build / install / launch smoke；
- ASan / UBSan native contract；
- exact-source SHA；
- privacy sentinel；
- Release artifact checksum；
- Sigstore / GitHub provenance。

真实物理机器和具体应用的行为，会与 Hosted CI 证据分开记录。

详见 [Testing](docs/TESTING.md)。

## Release 与来源验证

Windows Release 资产通常包括：

```text
ClipType-*-windows-x86_64.exe
ClipType-*-windows-x86_64.zip
BUILD-INFO.txt
DEPENDENCIES.json
SHA256SUMS.txt
*.sigstore.json
```

macOS Preview 通常包括：

```text
ClipType-*-macos-arm64-UNSIGNED.dmg
ClipType-*-macos-arm64-UNSIGNED.zip
BUILD-INFO-macos.txt
SHA256SUMS-macos.txt
README-macOS-TESTING-PREVIEW.txt
```

Windows 资产使用 GitHub Actions + Sigstore keyless provenance。当前 Windows Beta **没有 Authenticode trusted publisher 签名**，因此 SmartScreen 可能仍然出现信誉提示。

macOS Preview 当前为 ad-hoc signed，尚未 notarize。

验证和发布模型见 [Release Process](docs/RELEASE.md)。

## 文档

如果你准备开发、审计或贡献 ClipType，建议从这里开始：

- [文档索引](docs/README.md)
- [产品定义](docs/PRODUCT.md)
- [架构](docs/ARCHITECTURE.md)
- [输入引擎](docs/INJECTION_ENGINE.md)
- [安全与隐私](docs/SECURITY_PRIVACY.md)
- [兼容性](docs/COMPATIBILITY.md)
- [测试与证据](docs/TESTING.md)
- [Release 流程](docs/RELEASE.md)
- [Roadmap](docs/ROADMAP.md)
- [ADR](docs/adr/README.md)

## 贡献

欢迎提交 Issue 和 Pull Request。

涉及平台输入、安全边界、隐私、快捷键、配置迁移或 Release 的变更，请先阅读：

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [AGENTS.md](AGENTS.md)
- [SECURITY.md](SECURITY.md)

ClipType 对这些区域采用保守策略：如果平台无法提供足够证据，优先停止，而不是猜测成功。

## 许可证

ClipType 采用双许可证：

- Apache License 2.0
- MIT License

你可以任选其一使用。

详见 [`LICENSE-APACHE`](LICENSE-APACHE) 与 [`LICENSE-MIT`](LICENSE-MIT)。

---

<div align="center">

**ClipType — Clipboard text in. Controlled native input out.**

[Releases](https://github.com/yhan-sun/ClipType/releases) · [Issues](https://github.com/yhan-sun/ClipType/issues) · [Documentation](docs/README.md)

</div>
