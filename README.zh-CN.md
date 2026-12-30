# My Vibe Infra

> **面向通用编程实践、代码质量、文档编排与系统测试的 AI 基础设施套件**
>
> **中文文档** | [English Documentation](README.md)

[![Base Infrastructure](https://img.shields.io/badge/vibe--infra-base-blue)](https://github.com/seho-dev/vibe-infra)
[![Role](https://img.shields.io/badge/role-provider-orange)](#)
[![Release](https://github.com/seho-dev/my-vibe-infra/actions/workflows/release.yml/badge.svg)](https://github.com/seho-dev/my-vibe-infra/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 概述

`my-vibe-infra` 是遵循 [vibe-infra](https://github.com/seho-dev/vibe-infra) 规范的 **AI 基础设施提供者仓库**（`role: "provider"`）。该仓库面向现代软件研发场景，沉淀并分发可直接驱动 AI 编程助手（Claude Code、OpenCode、Antigravity、Cursor 等）的工程能力资产，包含领域技能（Skills）、快捷指令（Commands）、专业子智能体（Agents）与实战测试/文档模板（Prompts）。

```mermaid
flowchart TD
    subgraph Provider ["My Vibe Infra (提供者仓库)"]
        Skills["工程技能 Skills<br/>• best-practices (通用编程基线)<br/>• pragmatic-interaction-design (前端 GUI 交互设计)<br/>• refactor (重构防线)"]
        Commands["快捷指令 Commands<br/>• /code-review (严格评审)<br/>• /change-report (产品验收)<br/>• /session-insights (会话复盘)<br/>• /gen-agents-md (上下文生成)"]
        Agents["专属智能体 Agents<br/>• code-review (只读代码评审)<br/>• doc (技术写作专家)<br/>• test (前端测试专家)"]
        Prompts["关联 Prompt 模板库<br/>• 单测/集成测试脚手架<br/>• Mock 隔离边界规则<br/>• 评审清单 Checklist"]
    end

    subgraph Base ["Base Infra 上游基线"]
        VibeBase["seho-dev/vibe-infra<br/>(通用安装协议与 vibe-add/sync/remove)"]
    end

    subgraph Consumers ["下游业务工程 (Consumers)"]
        EngApp1["Web 应用工程"]
        EngApp2["小程序 / 移动端应用"]
        EngApp3["后端 / 全栈 Monorepo"]
    end

    VibeBase -->|"通用生命周期协议"| Consumers
    Provider -->|"按需选择能力 + Tagged README"| Consumers
```

---

## 核心特性

### 1. 领域技能集（`skills/`）

在编写代码、架构重构与代码评审时自动或按需加载的深度工程规范约束：

| 技能名称 | 定位说明 | 核心模块与规则 |
| :--- | :--- | :--- |
| **`best-practices`** | 语言无关的编程与代码质量基线，附带按场景适用的前端规则。 | • **复杂度需要依据**：为实际需求、明确契约或可信故障场景增加防御与抽象，不为假想的稳健性堆代码。<br/>• **信任边界校验**：在相应边界校验外部输入，内部遵守已建立的契约，避免重复判断或将非法数据静默兜底。<br/>• **直接表达与错误归属**：为理解与职责抽取逻辑，在能够恢复、转换或报告错误的位置处理失败。<br/>• **前端专项规则**：组件、状态、CSS 与性能规则仅在相关场景下适用。 |
| **`pragmatic-interaction-design`** | 面向前端 GUI 的务实交互与视觉设计规范（去 AI Slop），优先尊重项目既有品牌与设计 Token。 | • **核心优先级与交互架构**：能解决问题 > 易于使用 > 好看美观；浅层导航、用合理布局简化步骤、跨页面布局与交互统一、完整交互态覆盖，仅对不可逆操作二次确认。<br/>• **文案、数据与多语言**：地道本地化、去冗余解释、统一非催促动词、清晰数据格式与输入校验，按最长文案语言设计布局且不截断 UI 控件文案。<br/>• **克制视觉红线**：单页至多 1 个主强调色与 4 种字号、满足 WCAG AA 对比度、默认扁平不嵌套卡片、遵守同心圆角。<br/>• **评审与打磨流**：内置代码库 UX/UI Review 模式与卡点 3 方案突破工作流。 |
| **`refactor`** | 安全重构防护网。在迁移公共接口、改动状态流或调整模块切面时加载。 | • **锁定行为先于重构**：结构变更前必须补齐关键回归测试，严禁仅凭编译通过就大动结构。<br/>• **策略配置与运行时分离**：声明式配置严禁持有运行时实例或命令句柄。<br/>• **声明式优先于命令式**：同层级优先通过参数与响应式状态流转，避免黑盒抽象。<br/>• **彻底删除而非隐藏**：废弃逻辑彻底清理，严禁通过 Feature Flag 长期藏污纳垢。 |

---

### 2. 快捷指令（`commands/`）

标准化的工程流交互指令，消除重复 Prompt 编写成本：

| 指令 | 目标受众 | 核心职责 |
| :--- | :--- | :--- |
| **`/code-review`** | 研发人员 / Tech Lead | **严格、证据驱动的代码评审**。汲取 Linus Torvalds 的工程直觉，以正确性、回归风险、架构贴合度与长期可维护性为最高优先级，摒弃无意义的形式主义与表面文字挑刺。 |
| **`/change-report`** | 产品经理 / QA 质检人员 | **面向非技术受众的变更验收报告**。自动分析工作区 Diff，将代码变更“翻译”为无技术黑话的业务影响范围、用户可感知行为变化与明确的测试关注点。 |
| **`/session-insights`** | 研发团队 / 组织效能 | **跨工作树（Worktree）会话历史扫描与复盘**。分析研发历史中的认知摩擦、反复修改的痛点模块与常见失误，生成只读洞察报告，不修改任何业务文件。 |
| **`/gen-agents-md`** | AI Agent / 模块负责人 | **模块级局部上下文生成器**。根据组件或模块描述，生成轻量化的目录级 `AGENTS.md`，避免全局 Prompt 膨胀的同时确保局部规范生效。 |

---

### 3. 专属子智能体（`agents/`）

内置具备独立上下文与针对性系统指令的专用智能体配置：

- **`code-review`（只读代码评审专家）**：
  - **职责**：在实现与验证后主动调用，独立核验需求完整性、架构调用流、代码质量、结构健康与风险匹配的最小验证，替代主 Agent 重复自审。
  - **核心准则**：
    - **只读且证据驱动**：严禁修改代码或安装依赖，不采信主 Agent 的“已完成”结论。
    - **架构与依赖图**：沿端到端链路追踪并按需输出评审范围内的 Mermaid `flowchart` 架构依赖图。
    - **按需加载**：联动 `best-practices`、`refactor`、`pragmatic-interaction-design`、可选 `deslop-please` 结构检查与 `prompts/agents/code-review/references/`。
- **`doc`（技术写作专家）**：
  - **职责**：编写用户反馈报告、评审反馈总结、系统技术文档与模块知识库。
  - **核心准则**：规范英文输出、最多 3 级标题、表格严谨对齐、完全去修饰词（No fluff writing）。
- **`test`（前端精准测试工程师）**：
  - **职责**：针对前端业务模块、纯函数、组件交互与跨模块协同生成完备的自动化测试。
  - **核心准则**：
    - **极简且具表达力**：写能守护核心业务契约的最小化测试用例。
    - **测试行为而非实现细节**：严禁断言纯视觉样式、DOM 嵌套层级或静态文案。
    - **只 Mock 外部边界**：仅隔离网络请求、时间、随机数与第三方重量级 SDK，严禁 Mock 正在被测的内部逻辑单元。
    - **零代码污染**：严禁为了测试便利而在业务代码中暴露冗余状态或逃生接口。

---

### 4. 配套模板库（`prompts/`）

与对应 Agent、Command 自动绑定的实战模板与规范（安装或卸载对应能力时自动随同增删）：

- `prompts/agents/code-review/`：代码质量判定边界、可选 `deslop-please` 结构映射与评审报告契约。
- `prompts/agents/test/`：组件测试、逻辑测试、工具函数测试与集成测试的标准模板与示例（TypeScript），以及 Mock 边界规则与评审 Checklist。
- `prompts/agents/doc/`：反馈报告与评审报告标准模板及通用文档规范。
- `prompts/commands/gen-agents-md/`：`AGENTS.md` 生成规范与结构模板。

---

## 目录结构

```text
my-vibe-infra/
├── .github/
│   └── workflows/
│       └── release.yml                 # 基于 Semantic Release 的自动化发版流
├── .opencode/                          # 本地宿主 Base 工具链（不对外导出）
│   ├── commands/
│   │   ├── vibe-add.md                 # /vibe-add 指令实现
│   │   ├── vibe-remove.md              # /vibe-remove 指令实现
│   │   └── vibe-sync.md                # /vibe-sync 指令实现
│   └── prompts/
│       └── shared-concepts.md          # vibe-infra 核心规范公理
├── agents/                             # 对外导出的专属子智能体定义
│   ├── code-review.md                  # 只读代码评审专家
│   ├── doc.md                          # 技术写作专家
│   └── test.md                         # 前端精准测试工程师
├── commands/                           # 对外导出的快捷指令
│   ├── change-report.md                # 产品/QA 变更验收报告
│   ├── code-review.md                  # 严格代码评审
│   ├── gen-agents-md.md                # 模块 AGENTS.md 生成器
│   └── session-insights.md             # 跨 Worktree 会话洞察
├── prompts/                            # 对外导出的配套模板与规范
│   ├── agents/                         # 绑定至 agents/code-review.md、doc.md 与 test.md
│   └── commands/                       # 绑定至 commands/gen-agents-md.md
├── skills/                             # 对外导出的领域工程技能
│   ├── best-practices/                 # 通用编程基线与前端专项规则
│   ├── pragmatic-interaction-design/   # 前端 GUI 交互与视觉设计规范（去 AI Slop）
│   └── refactor/                       # 重构安全防线
├── vibe.json                           # Provider 规范清单（声明导出资产）
└── vibe.lock                           # 依赖上游 Base 的语义锁
```

---

## 接入与消费指南

### 方式一：已接入 `vibe-infra` 的工程（`/vibe-add`）

直接在 AI 编程助手中执行：

```bash
/vibe-add https://github.com/seho-dev/my-vibe-infra
```

### 方式二：全新工程一键接入（无需预先安装 Base）

即使当前项目从未接入过 `vibe-infra`，只需向 Claude Code、OpenCode、Cursor、Antigravity 或 Codex 发送一行提示词：

```markdown
请严格按照 https://github.com/seho-dev/vibe-infra/blob/main/lifecycle/install.md 将 https://github.com/seho-dev/my-vibe-infra 安装到当前工程。
```

`vibe-infra` 通用协议将自动完成完整闭环：
1. 若工程尚未安装 `base`（`seho-dev/vibe-infra`），自动优先补全 Base 生命周期指令；
2. 对目标仓库资产进行供应链安全审查，并读取本仓库对应 Tag 的 `README.md` 与资产 frontmatter 描述；
3. 展示带描述与技术栈推荐的 Skills / Commands / Agents 清单，交由你按需选择（配套 `prompts/` 自动随同增删）；
4. 平铺融合至本地宿主目录，只读探测 README 推荐的配套工具（如 `codegraph`），更新 `vibe.json` 与 `vibe.lock`，并在报告中附上对应 Tag 的 `README.md` 链接。

### 方式三：声明式清单配置（`vibe.json`）

在消费端工程根目录的 `vibe.json` 中声明（可按需附加 `includes` 或 `excludes`）：

```json
{
  "$schema": "https://raw.githubusercontent.com/seho-dev/vibe-infra/main/schema.json",
  "role": "consumer",
  "infrastructures": {
    "base": {
      "url": "https://github.com/seho-dev/vibe-infra",
      "version": "latest"
    },
    "seho-vibe-infra": {
      "url": "https://github.com/seho-dev/my-vibe-infra",
      "version": "latest"
    }
  }
}
```

随后执行 `/vibe-sync` 同步资产（完整阅读 Release Notes，并在上游新增能力时交由你选择）。

---

### 推荐外挂代码检索工具（`codegraph`）

为配合本套基建中的高精度代码评审（`/code-review`）、重构防线（`skills/refactor`）与全局架构分析，推荐为当前工程或全局安装并配置 **`codegraph`** 代码知识图谱与精确检索工具：

| 维度 | 说明 | 对应命令 / 配置 |
| :--- | :--- | :--- |
| **工具定位** | 专为代码库设计的代码知识图谱与精确符号检索工具，提供 AST 级跨文件调用链（`callers` / `callees`）、变更影响面分析（`impact`）及任务上下文构建。 | 官方包：`@colbymchenry/codegraph` |
| **全局安装** | 安装 CLI 二进制命令行工具 | `npm install -g @colbymchenry/codegraph`<br/>（或 `pnpm add -g @colbymchenry/codegraph`） |
| **工程初始化** | 在下游业务工程根目录生成图谱索引 | `codegraph init` |
| **宿主 MCP 接入** | 一键自动注册为 AI 宿主（Claude Code、Cursor、OpenCode、Codex CLI 等）的 MCP 工具 | `codegraph install -y` |

---

## 提供者维护与开发

作为规范提供者仓库（`role: "provider"`），本仓库在根目录平铺维护对外导出的资产（`agents/`、`commands/`、`prompts/`、`skills/`），而上游 Base Infra 的生命周期命令干净地存放在本地宿主目录（`.opencode/`）中。

### 同步上游 Base Infra 更新

当基础规范库 `seho-dev/vibe-infra` 发布新版本时，在当前仓库执行：

```bash
/vibe-sync
```

Agent 会完整阅读升级区间内的全部 Release Notes、执行供应链安全审查，并更新本地宿主目录中的 Base 指令，不会污染根目录对外导出的资产。

### 自动化发版流程

仓库配置了基于 GitHub Actions 的 [semantic-release](https://github.com/semantic-release/semantic-release) 自动化发版流程（见 `.github/workflows/release.yml`）。向 `main` 分支推送以 `release` / `Release` 开头的提交，或手动触发 `workflow_dispatch`（支持 `dry_run: true` 预览）即可自动计算版本号、生成 Release Notes 并发布 GitHub Release，为下游 `/vibe-sync` 升级提供完整上下文。

---

## 规范公理与协议

本仓库遵循 [seho-dev/vibe-infra](https://github.com/seho-dev/vibe-infra)（[shared-concepts.md](https://github.com/seho-dev/vibe-infra/blob/main/prompts/shared-concepts.md)）定义的规范：
- **Base 优先与零冗余样板**：通用安装与生命周期逻辑由 `vibe-infra` 统一承载；本仓库直接通过 `README.md` 与 frontmatter 描述驱动能力选择与配套工具推荐，无需维护重复的生命周期提示文件。
- **交互式按需选择**：每个 Skill、Command、Agent 均携带 frontmatter `description`，方便下游按技术栈按需引入。
- **扁平语义融合与本地优先**：零嵌套目录污染，消费端本地定制始终高于上游默认规则。
- **供应链安全前置**：接入资产与升级 Diff 均强制前置安全审查。

---

## 开源协议

MIT © [seho](https://github.com/seho-dev)
