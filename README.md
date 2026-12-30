# My Vibe Infra

> **Curated AI Infrastructure Provider for Programming Practices, Code Quality, Documentation, and Testing**
>
> [中文文档](README.zh-CN.md) | **English Documentation**

[![Base Infrastructure](https://img.shields.io/badge/vibe--infra-base-blue)](https://github.com/seho-dev/vibe-infra)
[![Role](https://img.shields.io/badge/role-provider-orange)](#)
[![Release](https://github.com/seho-dev/my-vibe-infra/actions/workflows/release.yml/badge.svg)](https://github.com/seho-dev/my-vibe-infra/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Overview

`my-vibe-infra` is a compliant [vibe-infra](https://github.com/seho-dev/vibe-infra) **Infrastructure Provider Repository** (`role: "provider"`). It distributes production-grade, agent-native engineering capabilities—including specialized Subagents, Slash Commands, Domain Skills, and Battle-Tested Prompts—designed to align AI programming assistants (Claude Code, OpenCode, Antigravity, Cursor, etc.) with real-world engineering standards.

```mermaid
flowchart TD
    subgraph Provider ["My Vibe Infra (Provider)"]
        Skills["Skills<br/>• best-practices (Programming Baseline)<br/>• pragmatic-interaction-design (Frontend GUI)<br/>• refactor"]
        Commands["Commands<br/>• /code-review<br/>• /change-report<br/>• /session-insights<br/>• /gen-agents-md"]
        Agents["Specialized Agents<br/>• code-review (Read-Only Review)<br/>• doc (Tech Writing)<br/>• test (Frontend Testing)"]
        Prompts["Bound Prompts & Templates<br/>• Scaffolds, Checklists<br/>• Mock Boundaries"]
    end

    subgraph Base ["Base Infra Upstream"]
        VibeBase["seho-dev/vibe-infra<br/>(Universal install, vibe-add, vibe-sync, vibe-remove)"]
    end

    subgraph Consumers ["Downstream Workspaces (Consumers)"]
        EngApp1["Web Applications"]
        EngApp2["Mobile / Mini-Programs"]
        EngApp3["Backend / Fullstack Monorepos"]
    end

    VibeBase -->|"Universal Lifecycle Protocol"| Consumers
    Provider -->|"Selective Capabilities + Tagged README"| Consumers
```

---

## Features

### 1. Domain Skills (`skills/`)

Skills provide deep contextual guardrails loaded dynamically during coding, restructuring, and review:

| Skill | Description | Key Modules & Rules |
| :--- | :--- | :--- |
| **`best-practices`** | Language-independent programming and code quality baseline, with scoped frontend rules. | • **Justified Complexity**: Add defenses and abstractions for actual requirements, contracts, or credible failure modes—not hypothetical robustness.<br/>• **Trust Boundaries**: Validate external input at the relevant boundary; honor established internal contracts without repeated checks or silent fallback on invalid data.<br/>• **Direct Logic & Error Ownership**: Extract for real clarity or responsibility; handle errors where recovery, translation, or reporting belongs.<br/>• **Frontend Extensions**: Apply component, state, CSS, and performance rules only where relevant. |
| **`pragmatic-interaction-design`** | Frontend GUI interaction and visual design guardrails (Anti-AI-Slop), respecting local brand tokens. | • **Priority & Flows**: Solves the problem > Easy to use > Visually refined; shallow hierarchy, layout-driven flow simplification, cross-page structural consistency, complete UI states, and confirmations only for irreversible actions.<br/>• **Copy, Data & i18n**: Idiomatic localization, zero redundant copy, consistent non-pushy verbs, accurate formatting/validation, and resilient layouts for the longest language without truncating UI chrome.<br/>• **Visual Restraint**: Max 1 primary accent and 4 font sizes per view, WCAG AA contrast, flat surfaces without nested cards, and concentric border radii.<br/>• **Review & Polish**: Structured codebase UX/UI review mode and 3-option unblocking workflow for visual iteration. |
| **`refactor`** | Guardrails for safe structural refactoring, migrations, and seam restructuring. | • **Behavior Lock**: Lock behavior with regression tests before moving code.<br/>• **Policy vs. Runtime**: Keep configuration declarative; avoid runtime capability leaks.<br/>• **Declarative Over Imperative**: Prefer top-down data flow; avoid speculative abstractions.<br/>• **Delete Before Toggle**: Eliminate dead paths instead of masking them behind feature flags. |

---

### 2. Slash Commands (`commands/`)

Executable agent prompts enabling standardized engineering workflows:

| Command | Target Audience | Core Focus |
| :--- | :--- | :--- |
| **`/code-review`** | Developers & Tech Leads | **Strict, evidence-driven code review** inspired by Linus Torvalds' engineering philosophy. Prioritizes correctness, regression risk, abstraction fit, and pragmatic complexity over trivial cosmetics. |
| **`/change-report`** | Product Managers & QA | **Zero-jargon change acceptance report**. Translates technical workspace diffs into business-facing impact summaries and concrete verification paths. |
| **`/session-insights`** | Developers & Team Leads | **Multi-worktree session history scanner**. Aggregates session histories across git worktrees to identify cognitive friction, repetitive queries, and optimization opportunities without modifying files. |
| **`/gen-agents-md`** | AI Agents & Projects | **Directory-level `AGENTS.md` generator**. Analyzes modules and generates localized context files to guide AI agents with directory-specific rules while avoiding global context bloat. |

---

### 3. Specialized Subagents (`agents/`)

Custom AI personas configured with specialized system prompts, tool permissions, and scoped responsibilities:

- **`code-review` (Read-Only Code Review Specialist)**:
  - **Scope**: Independently verifies requirement completeness, architecture flow, code quality, structural health, and risk-matched verification in place of main-agent self-review.
  - **Principles**:
    - **Read-Only & Evidence-Driven**: Never modifies files, installs dependencies, or trusts a prior "done" conclusion without reading code and running checks.
    - **Architecture & Dependencies**: Traces end-to-end flows beyond the diff and includes a scoped Mermaid `flowchart` dependency diagram when modules, services, or state flows change.
    - **On-Demand Depth**: Pairs with `best-practices`, `refactor`, `pragmatic-interaction-design`, optional `deslop-please` structural checks, and `prompts/agents/code-review/references/`.
- **`doc` (Documentation Specialist)**:
  - **Scope**: Handles technical documentation, architecture overviews, user feedback reports, and review feedback reports.
  - **Principles**: Concise English, max 3 heading levels, strict table alignment, zero fluff writing.
- **`test` (Frontend Testing Specialist)**:
  - **Scope**: Authors unit, logic, component, and integration tests for frontend web applications.
  - **Principles**:
    - **Minimal & Expressive**: Smallest tests that protect real business contracts.
    - **Test Behavior, Not Implementation**: No cosmetic assertions (CSS classes, DOM depth, static copy).
    - **Mock Boundaries, Not Collaborators**: Mocks network, timers, and external SDKs; never mocks internal logic or component state under test.
    - **No Code Pollution**: Forbids altering production code merely to facilitate testing.

---

### 4. Supporting Prompts & Scaffolding (`prompts/`)

Structured templates and normative references automatically bound to their parent agents and commands (co-selected and co-removed automatically):

- `prompts/agents/code-review/`: Code quality proof boundaries, optional `deslop-please` structural mapping, and review report contract.
- `prompts/agents/test/`: Ready-to-use test templates (`component-test-template.ts`, `logic-test-template.ts`, `util-test-template.ts`, `integration-test-template.ts`), examples, mock boundary rules, and review checklists.
- `prompts/agents/doc/`: Templates for feedback reports, review reports, and technical documentation rules.
- `prompts/commands/gen-agents-md/`: Templates and formatting specifications for generating directory-level `AGENTS.md`.

---

## Repository Structure

```text
my-vibe-infra/
├── .github/
│   └── workflows/
│       └── release.yml                 # Semantic Release automated publishing workflow
├── .opencode/                          # Local host harness Base tooling (not exported)
│   ├── commands/
│   │   ├── vibe-add.md                 # /vibe-add implementation
│   │   ├── vibe-remove.md              # /vibe-remove implementation
│   │   └── vibe-sync.md                # /vibe-sync implementation
│   └── prompts/
│       └── shared-concepts.md          # vibe-infra core normative axioms
├── agents/                             # Exported specialized Agent definitions
│   ├── code-review.md                  # Read-only code review specialist
│   ├── doc.md                          # Technical documentation specialist
│   └── test.md                         # Frontend testing specialist
├── commands/                           # Exported slash command definitions
│   ├── change-report.md                # Change acceptance report for PM/QA
│   ├── code-review.md                  # Linus-style strict code review
│   ├── gen-agents-md.md                # Directory-level AGENTS.md generator
│   └── session-insights.md             # Multi-worktree session analysis
├── prompts/                            # Exported supporting references & templates
│   ├── agents/                         # Bound to agents/code-review.md, doc.md, and test.md
│   └── commands/                       # Bound to commands/gen-agents-md.md
├── skills/                             # Exported domain knowledge skills
│   ├── best-practices/                 # General programming baseline and frontend extensions
│   ├── pragmatic-interaction-design/   # Frontend GUI interaction & visual design guardrails
│   └── refactor/                       # Structural refactoring guardrails
├── vibe.json                           # Provider manifest declaring exported assets
└── vibe.lock                           # Semantic lockfile tracking upstream Base Infra
```

---

## How to Consume

### Method 1: Already Using `vibe-infra` (`/vibe-add`)

If your workspace already has [vibe-infra](https://github.com/seho-dev/vibe-infra) initialized, simply run:

```bash
/vibe-add https://github.com/seho-dev/my-vibe-infra
```

### Method 2: Fresh Project (One-Line AI Prompt)

Even if your project has never used `vibe-infra` before, send this single prompt to Claude Code, OpenCode, Cursor, Antigravity, or Codex:

```markdown
Follow https://github.com/seho-dev/vibe-infra/blob/main/lifecycle/install.md to install https://github.com/seho-dev/my-vibe-infra into this project.
```

The universal `vibe-infra` protocol automatically:
1. Bootstraps Base Infra (`seho-dev/vibe-infra`) first if not yet installed;
2. Audits incoming assets and reads this repository's tagged `README.md` & frontmatter descriptions;
3. Presents selectable Skills, Commands, and Agents with stack-fit recommendations so you can choose what to install (automatically binding supporting `prompts/`);
4. Performs flat semantic fusion into your host harness directory, checks recommended companion tooling (`codegraph`, read-only), updates `vibe.json` & `vibe.lock`, and links back to the tagged `README.md` in the report.

### Method 3: Declarative Configuration (`vibe.json`)

Declare the dependency (with optional `includes` or `excludes`) in your consumer project's `vibe.json`:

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

Then run `/vibe-sync` to synchronize (including reading Release Notes and choosing any newly added capabilities).

---

### Recommended Code Search & Graph Tooling (`codegraph`)

To unlock AST-level call graph topology and symbol navigation during architecture analysis, refactoring (`skills/refactor`), and strict code reviews (`/code-review`), we recommend configuring **`codegraph`**:

| Scope | Description | Command / Config |
| :--- | :--- | :--- |
| **Tool Overview** | Code intelligence and knowledge graph for codebases. Provides cross-file call chains (`callers` / `callees`), impact analysis (`impact`), and task-oriented context building. | Package: `@colbymchenry/codegraph` |
| **Global Install** | Install the CLI binary | `npm install -g @colbymchenry/codegraph`<br/>(or `pnpm add -g @colbymchenry/codegraph`) |
| **Project Init** | Initialize codebase graph index at the consumer project root | `codegraph init` |
| **MCP Integration** | Automatically registers MCP server with supported agents (Claude Code, Cursor, OpenCode, Codex CLI, etc.) | `codegraph install -y` |

---

## Provider Maintenance & Development

As a Provider repository (`role: "provider"`), exported assets (`agents/`, `commands/`, `prompts/`, `skills/`) live flatly at repository root, while Base Infra lifecycle commands live cleanly in the local host harness directory (`.opencode/`).

### Synchronizing Upstream Base Infra

To upgrade the local `vibe-infra` Base tooling when `seho-dev/vibe-infra` publishes a new release:

```bash
/vibe-sync
```

The agent reads the complete Release Notes across upgraded tags, audits diffs, and updates the local harness commands without touching exported root assets.

### Automated Releases

Releases are managed using [semantic-release](https://github.com/semantic-release/semantic-release) via GitHub Actions (`.github/workflows/release.yml`), triggered by pushing a commit to `main` starting with `release` / `Release` or running `workflow_dispatch` manually (with optional `dry_run: true`). Clear release notes automatically power downstream `/vibe-sync` upgrades.

---

## Normative Reference

This repository adheres to [seho-dev/vibe-infra](https://github.com/seho-dev/vibe-infra) ([shared-concepts.md](https://github.com/seho-dev/vibe-infra/blob/main/prompts/shared-concepts.md)):
- **Base-First & Zero Boilerplate**: Universal installation and lifecycle rules stay in `vibe-infra`; `README.md` and frontmatter descriptions naturally drive capability selection and companion tool recommendations with no duplicated lifecycle prompt files.
- **Interactive Capability Selection**: Every skill, command, and agent carries frontmatter `description` metadata so consumers only install what fits their project.
- **Flat Semantic Fusion & Local Precedence**: Zero directory nesting; consumer customizations strictly override upstream defaults.
- **Supply Chain Audit**: Incoming assets and upgrade diffs undergo mandatory security review before action.

---

## License

MIT © [seho](https://github.com/seho-dev)
