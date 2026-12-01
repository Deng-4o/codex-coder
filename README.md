<p align="center">
  <img src="assets/logo.png" alt="Codex Coder Logo" width="128" height="128" />
</p>

<p align="center">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a>
</p>

# Codex Coder

An **Antigravity** plugin that turns Antigravity into your orchestrator, planner, and verifier while automatically delegating **coding tasks only** to your local **OpenAI Codex CLI** (`codex exec` / `resume` / `review`).

## Features

- **Strict Division of Labor**:
  - **Codex CLI handles coding tasks**: Deep codebase analysis, bug investigation, feature implementation, refactoring, automated tests, and code reviews (`codex exec review`).
  - **Antigravity handles everything else**: Conversation, requirement clarification, planning, documentation, web search, browser tasks, system operations, plus lightweight `git diff` & test verification.
  - Antigravity never directly edits project source code files while this plugin is enabled.
- **Zero-Popup Defaults**:
  - **Model**: Inherits `~/.codex/config.toml` by default; overrides with `-m` or `-p` only when you explicitly ask.
  - **Reasoning Effort (`model_reasoning_effort`)**: Selected automatically by task complexity (`medium` / `high` / `xhigh`), with any explicit request in chat always taking precedence.
- **Tiered Safety & Confirmation**:
  - Read-only analysis & reviews run with `-s read-only`.
  - Clear small/medium edits run with `-s workspace-write`.
  - Large refactors or ambiguous requests pause for a brief plan approval before writing.
  - Strictly forbids `--dangerously-bypass-approvals-and-sandbox`.
- **Per-Task Session Continuity & Auto-Fix Loop**:
  - Reuses the active Codex `session_id` via `codex exec resume` for follow-ups and fixes within the same task; opens a fresh session for new unrelated tasks.
  - Verifies `git diff` and tests after edits, automatically retrying up to 2 rounds on failures before reporting back concisely.
- **Live One-Click Toggle**: Turn the entire routing rule and skill on or off anytime from Antigravity's Customizations UI without restarting.

## Prerequisites

- [OpenAI Codex CLI](https://github.com/openai/codex) installed locally (`codex-cli >= 0.172.0` recommended) and authenticated (`codex login`).
- Default model configured in `~/.codex/config.toml` (optional, used automatically unless overridden in chat).

## Installation

### Option 1: Antigravity CLI (Recommended)

```bash
agy plugin install https://github.com/Deng-4o/codex-coder
```

### Option 2: Manual Git Clone

```bash
git clone https://github.com/Deng-4o/codex-coder.git ~/.gemini/config/plugins/codex-coder
```

Antigravity automatically discovers global plugins under `~/.gemini/config/plugins/`. The plugin loads automatically and takes effect from your next turn.

### Option 3: Install Only the `codex-exec` Skill (Other Agent Tools)

```bash
npx skills add Deng-4o/codex-coder --skill codex-exec
```

## Usage & Overrides

Just chat with Antigravity normally:

- **Non-coding tasks** (e.g., *"帮我润色这段邮件"*, *"查一下这个库的文档"*) → Handled directly by Antigravity.
- **Coding tasks** (e.g., *"分析 auth 模块的竞态问题"*, *"重构支付模块并补齐单元测试"*) → Automatically routed to `codex exec`, then verified and summarized by Antigravity.
- **Override model or reasoning effort inline**:
  - *"用 `xhigh` 推理帮我重构这个状态机"*
  - *"用 `gpt-5.4` 帮我审查当前未提交改动"*

## Repository Structure

```text
codex-coder/
├── plugin.json              # Antigravity plugin manifest
├── README.md                # Documentation (English)
├── README.zh-CN.md          # Documentation (简体中文)
├── LICENSE                  # MIT License
├── assets/
│   └── logo.png             # 512x512 transparent plugin icon
├── rules/
│   └── AGENTS.md            # Always-on routing rule (scoped to plugin enablement)
└── skills/
    └── codex-exec/
        └── SKILL.md         # Codex CLI 0.172.0+ execution runbook
```

## License

[MIT](LICENSE)
