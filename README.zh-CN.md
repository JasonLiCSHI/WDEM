<div align="center">

<p><a href="./README.md">English</a> · <strong>简体中文</strong></p>

# WDEM

### 用一份 Profile 搭好 Windows 开发环境

先查看哪些工具已满足版本要求，再按依赖顺序安装或配置尚未达标的工具。支持图形界面和命令行。

[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows11&logoColor=white)](https://www.microsoft.com/windows)
[![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![WPF](https://img.shields.io/badge/UI-WPF-0C54C2)](https://learn.microsoft.com/dotnet/desktop/wpf/)
[![CI](https://github.com/JasonLiCSHI/WDEM/actions/workflows/ci.yml/badge.svg)](https://github.com/JasonLiCSHI/WDEM/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/JasonLiCSHI/WDEM?display_name=tag&sort=semver)](https://github.com/JasonLiCSHI/WDEM/releases/latest)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

<p>
  <a href="https://github.com/JasonLiCSHI/WDEM/releases/latest"><strong>下载 Windows x64 安装包</strong></a>
  · <a href="#快速开始">试用 C# 示例</a>
  · <a href="./docs/ARCHITECTURE.md">阅读架构文档</a>
</p>

</div>

---

> 安装程序是命令式的，环境应该是声明式的。

![WDEM Task 工作台，展示必须任务、工作流步骤、合规状态、操作按钮、进度与结构化日志](docs/assets/wdem-dashboard.png)

## 快速开始

已发布的 [C# 开发者 Profile](profiles/csharp-developer.json) 会检测 Visual Studio Professional 2026 和 JetBrains ReSharper。可以先查看缺少哪些工具，无需立即安装。

### GUI

1. [下载](https://github.com/JasonLiCSHI/WDEM/releases/latest)并运行 Windows x64 安装包，无需另外安装 .NET 运行时。
2. 从开始菜单以管理员身份启动 WDEM。先审阅 Profile，再确认信任，WDEM 才会运行检测命令。
3. 查看哪些工具已满足要求、哪些还需安装或更新。只有主动启动工作流，WDEM 才会开始安装或更新工具。

界面语言与安装时的选择一致，支持英语和简体中文。

### CLI

如果安装时已将 `wdem.exe` 加入 PATH，请以管理员身份打开新的 PowerShell 窗口。确认信任前请先审阅 Profile。

```powershell
# 列出可用 Profile
wdem profiles

# 检查已安装版本，不执行安装
wdem inspect --profile csharp-developer

# 准备好后执行必选任务
wdem apply --profile csharp-developer

# 执行 ReSharper 任务及其依赖任务
wdem apply --profile csharp-developer --task resharper

# 审阅 Profile 后非交互执行，失败时重试一次
wdem apply --profile csharp-developer --yes --retries 1 --trust-profile
```

使用 `Ctrl+C` 安全取消。用户取消不会触发自动重试，已经满足版本要求的 Task 也不会重复安装。

如果 WDEM 帮你节省了配置时间，欢迎点个 Star，让更多人发现它。

## 不再盯着安装程序发呆

搭建开发环境不该依赖一份注定过期的安装清单，也不该把每个软件都硬编码进管理器。

在 WDEM 眼里，Visual Studio、ReSharper、Git、.NET SDK，以及未来加入的任何工具，都只是普通 Task，而不是特殊分支。Profile 声明工作站需要什么，Domain 规则计算依赖，Application 协调执行，Windows Runtime 安全执行命令。增加软件、调整版本、添加安装后配置，通常只需要修改 Profile。

| 传统安装脚本 | WDEM |
|---|---|
| 命令与编排紧密耦合 | Profile 与执行引擎分离 |
| 本地环境是否合规并不清楚 | 启动时自动 Detect 并验证版本 |
| 人工维护安装顺序 | 依赖组成经过验证的 DAG |
| 取消可能遗留进程并继续执行 | 停止整个进程树并阻断不安全的下游 Task |
| GUI 和 CLI 各写一套业务规则 | 两端共享相同 Application 用例、状态与报告 |

## 它如何工作

一句话版本：**Profile → Tasks → DAG → Workflow → 一台说得清楚的工作站。**

```mermaid
flowchart LR
    S["发版时确定的<br/>HTTPS Profile Source"] --> C["经过验证的<br/>Last-known-good 缓存"]
    S --> P["Profile 解析<br/>与内容信任"]
    C -. 离线回退 .-> P
    P --> G["选中的 Tasks<br/>与 DAG"]
    G --> W["Task 状态机<br/>Entry · Residence · Exit"]
    W --> R["Windows Runtime"]
    W --> O["快照 · 进度<br/>JSONL 日志 · 报告"]
    O --> CLI["CLI"]
    O --> GUI["WPF GUI"]
```

Task 状态机是执行事实的唯一来源。Runtime 进入一个状态后，依次执行该状态的 Entry、Residence 和 Exit Activities，再由 Activity 结果选择下一条转换。每个 Runtime 状态都会映射为稳定的 Task 状态并发布不可变快照。GUI 只响应 Task 状态以及 `CanStart`、`CanCancel`、`CanSelect` 能力，不解释、更不会复制 Workflow 规则。

```text
Pending → Ready → Detecting → RunningPre → Applying → RunningPost → Verifying
                            ↘ Satisfied                         ↘ Succeeded
Running → Cancelling → Cancelled       dependency failure → Blocked
```

## 值得学习的纯 DDD 项目

WDEM 的核心刻意采用纯领域驱动设计，并在外围建立清晰的 Clean Architecture 边界。模型直接使用产品语言——Profile、Task、依赖、Plan、Activity、Workflow、合规状态与执行结果——同时完全不了解 WPF、HTTP、JSON、PowerShell 或 Autofac。

- MVP 刻意只划分一个 **Environment Convergence（环境收敛）** 限界上下文；各类适配器不会被误称为领域上下文。
- `EnvironmentProfile` 是该上下文的聚合根，负责保证完整且不可变的 Task 依赖图内部一致并且无环。
- `Wdem.Domain` 负责值对象、不变量、版本策略、DAG 规划、Workflow 定义和状态转换，不依赖任何项目或第三方包。
- 不可变的 Task 生命周期领域事件描述已经发生的 Workflow 事实；Application 在进程内分发，Infrastructure 负责记录，同时保证诊断失败不会改变 Task 结果。
- `Wdem.Application` 将 Inspect、Plan、Apply 表达为用例，并定义执行、持久化、信任与报告端口。
- Infrastructure 与 Windows 是适配器；WPF 和 CLI 是同一套用例的响应式客户端，而不是业务规则的第二份实现。
- Autofac 只存在于组合根 `Wdem.Bootstrapper`；领域对象从不主动解析服务。
- 架构测试把依赖方向、框架隔离和 .NET 版本约束变成可执行规则。

因此，这个仓库不仅是一个环境安装工具，也是一个紧凑的 DDD、端口与适配器、状态机、不可变规划和确定性并发学习项目。建议先阅读[架构指南](docs/ARCHITECTURE.md)，再阅读[测试策略](docs/TESTING.md)。

## 核心能力

- **声明式 Profile** — 定义 Task 元数据、必选/可选、依赖、来源、版本要求和阶段命令。
- **依赖感知的 Task DAG** — 展开依赖闭包、拒绝环、并发运行独立 Task，并只在全部前置任务成功后启动下游。
- **可组合生命周期** — Schema v1 编译为 `Detect → Pre → Apply → Post → Verify`；Schema v2 可声明带 Entry、Residence、Exit Activities 的有界状态图。
- **版本感知** — 支持精确版本、通配符、最低版本和版本范围；低于最低版本时明确标记为必须升级。
- **响应式操作能力** — 单独或整体启动、取消 Task；所有可用操作都由 Application 根据 Workflow 状态投影。
- **安全取消** — 终止完整活动进程树、阻止新 Activity 启动，并阻断依赖已取消 Task 的下游任务。
- **远程优先 Profile** — 每次发版在代码中固定一个 HTTPS Source；网络失败时回退到经过验证的 last-known-good 缓存。
- **显式信任** — 远程和缓存 Profile 必须按当前内容哈希获得用户批准，才能通过 Detect 或 Apply 执行命令。
- **统一执行模型** — WPF 与 CLI 共享 `Wdem.Application`、`Wdem.Domain`、Windows 适配器、进度事件和最终报告。
- **完整可追踪日志** — 每个 Session 都有独立 JSONL 日志，记录计划、阶段、stdout、stderr 和结果。

## Profile 就是产品定义

下面这个 Task 同时声明了最低版本、来源、检测策略、安装命令，以及安装前后的配置。命令由可执行文件和参数数组组成；WDEM 从不拼接 Shell 命令字符串。

```json
{
  "schemaVersion": 1,
  "id": "csharp-developer",
  "version": "1.0.0",
  "displayName": "C# Developer",
  "description": "A focused C# workstation profile",
  "tasks": {
    "git": {
      "displayName": "Git",
      "description": "Version control client",
      "required": true,
      "dependsOn": [],
      "version": ">= 2.50",
      "preferredVersion": "2.52.0",
      "source": "Git.Git",
      "detect": {
        "displayName": "Detect Git version",
        "executable": "git",
        "arguments": ["--version"],
        "versionPattern": "git version (?<version>\\d+(?:\\.\\d+)+)",
        "missingExitCodes": [3]
      },
      "pre": [
        {
          "displayName": "Prepare configuration",
          "executable": "powershell",
          "arguments": ["-NoProfile", "-File", "prepare-git.ps1"]
        }
      ],
      "apply": {
        "displayName": "Install Git with WinGet",
        "executable": "winget",
        "arguments": ["install", "--id", "{source}", "--exact", "--silent"]
      },
      "post": [
        {
          "displayName": "Apply team defaults",
          "executable": "powershell",
          "arguments": ["-NoProfile", "-File", "configure-git.ps1"]
        }
      ]
    }
  }
}
```

`source` 可以表示 WinGet 包、URL、文件路径或企业源。参数中可以使用 `{source}`、`{preferredVersion}`，以及指向已安装运行时资源根目录的 `{appDirectory}` 占位符。对于标准生命周期，Schema v1 依然是最简洁的选择。

当 Task 需要分支、恢复或非标准生命周期时，Schema v2 可以声明组合状态流：

```json
{
  "schemaVersion": 2,
  "id": "custom-workflow",
  "version": "1.0.0",
  "displayName": "Custom workflow",
  "tasks": {
    "tool": {
      "displayName": "Tool",
      "required": true,
      "detect": { "executable": "tool", "arguments": ["--version"] },
      "apply": { "executable": "tool-installer", "arguments": ["install"] },
      "workflow": {
        "initialState": "configure",
        "maxTransitions": 20,
        "states": [
          {
            "id": "configure",
            "taskState": "Running",
            "entry": [
              { "id": "prepare", "phase": "prepare", "executable": "tool", "arguments": ["prepare"] }
            ],
            "residence": [
              { "id": "configure", "phase": "configure", "executable": "tool", "arguments": ["configure"] }
            ],
            "exit": [
              { "id": "cleanup", "phase": "cleanup", "executable": "tool", "arguments": ["cleanup"] }
            ],
            "transitions": [
              { "target": "done", "condition": "activitiesSucceeded" },
              { "target": "failed", "condition": "activitiesFailed" }
            ]
          },
          { "id": "done", "taskState": "Succeeded", "outcome": "Succeeded" },
          { "id": "failed", "taskState": "Failed", "outcome": "Failed" }
        ]
      }
    }
  }
}
```

声明式转换支持 `always`、`activitiesSucceeded`、`activitiesFailed`、`taskSatisfied` 和 `taskNotSatisfied`。代码扩展可以继承 `WorkflowActivity` 并使用自定义转换谓词。`ITaskWorkflowProvider` 选择或构建状态图，`ITaskRuntime` 继续充当执行适配器。状态图会在执行前验证，并受 `maxTransitions` 限制。

完整约束请参阅 [MVP 需求](docs/MVP_REQUIREMENTS.md)，模块边界与状态模型请参阅[架构指南](docs/ARCHITECTURE.md)。

## 安装

WDEM 以 Windows x64 自包含安装程序发布，目标电脑无需安装 .NET SDK 或 .NET Desktop Runtime。

从 [GitHub 最新 Release](https://github.com/JasonLiCSHI/WDEM/releases/latest)下载安装程序及 SHA-256 校验文件。

```text
WDEM-<version>-win-x64-setup.exe
```

安装程序支持英文和简体中文，可选创建桌面快捷方式并将 `wdem.exe` 加入用户 PATH。共享 Task 脚本及其版本化设置会与 GUI、CLI 一同安装，同时在 Windows“已安装的应用”中注册标准卸载项。默认安装位置：

```text
%LOCALAPPDATA%\Programs\WDEM
```

环境 Task 会安装和配置计算机级软件，因此 WDEM 必须以管理员权限运行。请右键单击 GUI 并选择**以管理员身份运行**，或者先打开管理员权限的命令提示符、PowerShell 或 Windows Terminal，再运行 `wdem.exe`。GUI 和 CLI 在非管理员进程中都不会加载或执行 Task。

### 构建安装程序

安装 .NET 10 SDK 和 Inno Setup 6，然后运行：

```powershell
pwsh .\build\Build-Installer.ps1 -Version 0.1.2
```

产物及其 SHA-256 校验文件会写入 `artifacts/installer/`。`script/` 和 `settings/` 会作为运行时资源打包；安装程序永远不会捆绑 `profiles/`。

维护者可以通过推送 `v0.1.2` 这样的语义版本标签发布新版本。GitHub Actions 会测试解决方案、构建发布产物，并将安装程序和校验文件附加到对应 GitHub Release。

## 安全与恢复

| 关注点 | MVP 保证 |
|---|---|
| Profile 传输 | Source 与重定向必须使用 HTTPS；单个文档默认限制为 1 MiB |
| 命令信任 | 新 Profile 内容以及任何哈希变化都必须获得显式批准 |
| 进程调用 | 参数通过 `ProcessStartInfo.ArgumentList` 传递 |
| 取消 | Task 先进入 `Cancelling`，仅在进程树退出后变为 `Cancelled` |
| 下游安全 | 失败或取消会阻断依赖项，但不影响无关 Task |
| 恢复 | GUI 可以重试失败计划，CLI 支持 `--retries N`；每次重试都从 Detect 开始 |
| 缓存完整性 | 只有完整解析并验证成功的远程内容才能原子更新缓存 |
| 诊断 | JSONL 日志包含结构化的 `user_action` 操作记录，默认保存到 `%LOCALAPPDATA%\Wdem\logs`，失败时回退到 `%TEMP%\Wdem\logs` |

## Source 与缓存模型

GUI 和 CLI 不提供 Source 编辑。每个 Release 在代码中选择一个 HTTPS Profile Source。当前默认约定是：

```text
https://raw.githubusercontent.com/JasonLiCSHI/WDEM/main/profiles/
```

仓库中的 [`profiles/`](profiles/) 是该远程 Source 发布的内容，不会打进安装包。发布前必须把 `index.json` 及其引用的 Profiles 部署到目标分支。如果远程内容尚未发布并且不存在有效缓存，WDEM 不会执行任何 Profile 命令。

### 替换 Profile Source

WDEM 刻意将 Source 作为发版决策，而不是用户设置。若要发布使用其他 HTTPS 主机或 GitHub 仓库的版本：

1. 发布一个包含 `index.json` 以及该索引引用的所有 `<profile-id>.json` 的目录；每个文件都必须能够通过直接的 HTTPS `GET` 请求访问。
2. 在 [`WdemUserSettingsStore.cs`](src/Wdem.Infrastructure/Configuration/WdemUserSettingsStore.cs) 中，把 `OfficialSourceUrl` 改为该目录的 URL。切换 Source 的管理方时，应将 `OfficialSourceId` 改为一个新的、稳定的标识符；如有需要，也应更新 `WDEM Official` 显示名称。
3. 确认 `<base-url>/index.json` 可以访问，然后在发布新安装包前运行 `dotnet test Wdem.slnx` 和 `dotnet build Wdem.slnx`。

Base URL 可以指向 Git 分支、Tag 或 Release 路径，末尾是否带 `/` 均可，WDEM 会自动规范化。持续交付 Profile 时建议使用受保护分支；需要让 Profile 与软件版本严格绑定时建议使用不可变 Tag。缓存按 Source ID 隔离；信任同时绑定 Source ID 与 Profile 内容哈希，因此来自新 Source 的 Profile 或命令内容发生变化的 Profile，都必须先由用户明确授权，Detect 或 Apply 才能执行命令。

```text
%LOCALAPPDATA%\Wdem\cache\profiles    last-known-good 缓存
%LOCALAPPDATA%\Wdem\settings.json     内容哈希信任记录
%LOCALAPPDATA%\Wdem\logs              JSONL Session 日志
```

## 路线图：Terraform 的严谨，Dev Box 的体验

WDEM 的目标是成为 Windows 环境收敛引擎：像 Terraform 一样可预览、可复现，像 Microsoft Dev Box 一样易于使用和集中分发。这个类比用于指导产品模型；WDEM 仍然以本地 Windows 为中心，Visual Studio、ReSharper 等软件始终只是普通声明式 Task，而不是专用 Provider。

| 里程碑 | 结果 | 计划能力 |
|---|---|---|
| **0.1.2 · 执行基础** | 安全、可观测且具备合规判断的本地 Workflow | 可信远程 Profile、必选/可选 Task、依赖感知的并行 DAG、可组合 Task 状态机、不可变的 `NoOp`/`Install`/`Upgrade`/`Blocked` Plan、进程内生命周期领域事件、经确认的进程树安全取消、CLI/WPF 一致行为和 JSONL 审计日志 |
| **0.2 · 完整 Plan 生命周期** | 让每次变更都可审阅、可传递 | 增加 `Reconfigure` 与移除策略、JSON Plan 导出、更丰富的 GUI 差异确认，以及 Apply 时再次校验 Profile 内容指纹 |
| **0.3 · State 与恢复** | 中断后可继续，但绝不把缓存当成机器真相 | 原子保存 Desired/Observed State、执行 Journal、State 锁、重启/重启系统后续跑、只读漂移检测，以及每次 Plan/Apply 前重新 Detect |
| **0.4 · 可复现 Profile** | 无需复制粘贴即可组合环境 | 类型化输入、经过验证的输出与 Task 引用、modules/includes、组织层与用户层、带哈希的来源/版本锁文件，以及明确的 Schema 迁移 |
| **0.5 · 可扩展 Runtime** | 无需向 Domain/Application 添加产品特例即可增加安装机制 | 通用 Executable、MSI/MSIX、Archive/Download、WinGet Adapter；超时、重试/退避、需要重启结果、并发限制和独占资源锁 |
| **0.6 · 团队 Catalog** | 将 Dev Box 的自助模式带到共享 Windows 环境 | Git-backed 签名 Catalog、批准发布者、组织策略、无界面镜像/VM 配置、合规导出，以及通过适配器实现的可选 Azure Dev Box 集成 |
| **1.0 · 可信契约** | 面向个人和企业的稳定基础 | Profile/Package 信任链、安装包代码签名、SBOM、Credential Manager/Key Vault Secret 引用、审计保证和明确的 Schema 兼容策略 |

近期顺序是有意设计的：**Plan → 执行 Journal 与恢复 → Profile 组合与锁 → Runtime Adapter → 组织 Catalog**。Marketplace、任意远程插件、完整事务回滚、中央设备控制面和跨平台支持，要等这些基础足够可靠后再考虑。

## MVP 边界

当前版本刻意保持小而可靠。依赖感知的 DAG 调度器会并发运行彼此独立的 Task，同时严格保持依赖顺序和单个 Task 内的 Activity 顺序。当前暂不包含自动 UAC 提权、回滚或卸载、重启后续跑、Profile 市场、带身份认证的私有 Source，以及跨平台支持。这些能力未来可以沿现有 Profile、Graph、Workflow 和 Runtime 扩展点演进，无需把产品专用逻辑放进 Domain 或 Application。

## 开发

```powershell
dotnet build Wdem.slnx
dotnet test Wdem.slnx
dotnet format Wdem.slnx --verify-no-changes --no-restore
dotnet run --project src/Wdem.App/Wdem.App.csproj
dotnet run --project src/Wdem.Cli/Wdem.Cli.csproj -- profiles
```

| 项目 | 职责 |
|---|---|
| `Wdem.Domain` | Profile/Task 不变量、版本规则、不可变 Plan 与 Workflow 决策 |
| `Wdem.Application` | 检查、规划和执行用例，Runtime 端口、快照、能力与报告 |
| `Wdem.Infrastructure` | Profile JSON、远程/缓存、信任持久化与 JSONL 日志适配器 |
| `Wdem.Bootstrapper` | Autofac 组合根，通过强类型 Session 边界提供依赖 |
| `Wdem.Windows` | Windows 进程执行、输出转发、进程树取消与管理员权限检查 |
| `Wdem.Cli` | 命令行交互、计划确认、重试和终端展示 |
| `Wdem.App` | 本地化 WPF 工作台、Task 详情和响应式状态投影 |

### 内置 Agent Skill

WDEM 将贡献规范作为 [Agent Skill](.agents/skills/wdem-development/SKILL.md) 随仓库提供，让编码 Agent 在修改代码前直接理解架构，不必在每次会话中重新推断规则。

| Agent | 自动发现入口 |
|---|---|
| Codex | [`.agents/skills/wdem-development`](.agents/skills/wdem-development/SKILL.md) |
| Claude Code | [`.claude/skills/wdem-development`](.claude/skills/wdem-development/SKILL.md) |
| GitHub Copilot | [`.github/skills/wdem-development`](.github/skills/wdem-development/SKILL.md) |

该 Skill 覆盖分层职责、Profile 与 Workflow 语义、安全终止进程树、管理员权限、安装器诊断、验证、打包和发布纪律。所有发现入口最终指向 `.agents/skills/` 中的唯一规范正文，保证不同 Agent 获得一致指导。[评估用例](.agents/skills/wdem-development/evals/evals.json)则覆盖安装器故障恢复、声明式 Task 扩展和响应式 UI 状态联动。

贡献前请阅读 [AGENTS.md](AGENTS.md)，了解产品边界和验证要求。
[测试策略](docs/TESTING.md)定义了测试金字塔、Given-When-Then 命名、受约束的抽象 Fixture、Setup/Teardown 责任，以及确定性边界测试规范。

## 许可证

WDEM 采用 [Apache License 2.0](LICENSE) 开源许可证。
版权所有 © 2026 Jason Li。
