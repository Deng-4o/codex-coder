---
name: codex-exec
description: >-
  Delegate code analysis, refactoring, implementation, bug fixing, test writing,
  and code review to local OpenAI Codex CLI (codex exec / resume / review).
  Use for all coding tasks when the codex-coder plugin is active; do not use for
  non-coding tasks.
---

# Codex CLI Execution Runbook (`codex-cli 0.172.0+`)

## 1. Preflight & Task Classification
1. Confirm the target working directory (`<project_dir>`) and whether it is a Git repository (`git -C <project_dir> rev-parse --is-inside-work-tree`).
2. Classify the coding task into one of three tiers:
   - **Read-only analysis / review**: Codebase explanation, root-cause tracing, architecture review, PR/diff review.
     - Sandbox: `-s read-only` (or `codex exec review` for Git diff reviews).
     - Confirmation: Run directly without interrupting the user.
   - **Clear small/medium edit**: Unambiguous bug fix, targeted feature addition, localized refactor, or adding tests.
     - Sandbox: `-s workspace-write`.
     - Confirmation: Run directly; verify via `git diff` and tests afterward.
   - **Large refactor / architectural change / ambiguous requirement**: Multi-module restructure, schema/API breaking change, or underspecified request.
     - Confirmation: Present a concise plan to the user and get explicit approval **before** running Codex in `workspace-write` mode.

## 2. Model & Reasoning Effort Policy (Zero-Popup Default)
- **Model**: Always inherit `~/.codex/config.toml` defaults (do **not** pass `-m` or `-p`) unless the user explicitly asks to switch models or profiles. If explicitly requested, pass `-m <model>` or `-p <profile>`.
- **Reasoning Effort (`model_reasoning_effort`)**: Do **not** pop up to ask. Automatically select via `-c model_reasoning_effort="<tier>"` based on task complexity (always overridden if the user explicitly specifies a tier):
  - `medium`: Lightweight code lookups, targeted small edits, simple test tweaks.
  - `high`: Standard feature implementation, bug diagnosis, code review, moderate refactoring.
  - `xhigh`: Large multi-module refactors, architectural redesigns, deep or elusive debugging.
- Always state the reasoning effort (and any overridden model) in your final summary so the choice stays transparent.

## 3. Command Invocation Rules
Keep command shapes clean and prefix-matchable (invoke `codex exec ...` directly without shell pipes, `env`, `eval`, or `$(...)` command substitution):

- **Read-only analysis**:
  ```bash
  codex exec -C <project_dir> -s read-only -c model_reasoning_effort="<tier>" --color never --json -o /tmp/codex-last-msg.txt "<task_prompt>"
  ```
- **Code modification / refactoring**:
  ```bash
  codex exec -C <project_dir> -s workspace-write -c model_reasoning_effort="<tier>" --color never --json -o /tmp/codex-last-msg.txt "<task_prompt>"
  ```
- **Code review (uncommitted / branch / commit)**:
  ```bash
  codex exec review --uncommitted -c model_reasoning_effort="high" --json -o /tmp/codex-last-msg.txt "<optional_focus>"
  ```
- **Non-Git directory**: Add `--skip-git-repo-check` only when the target directory is confirmed not inside a Git repo.
- **Timeouts & Output**: Use a generous timeout / background wait for complex tasks. Parse the JSONL stdout to capture the session/thread ID (`thread_id` / `session_id`) and check for error events or non-zero exit codes; read `/tmp/codex-last-msg.txt` for the clean final message.

### Safety Guardrails
- **NEVER** pass `--dangerously-bypass-approvals-and-sandbox` or `--dangerously-bypass-hook-trust`.
- **NEVER** start interactive `codex` or `codex login`.
- **NEVER** inspect, print, or request API keys, auth tokens, or `~/.codex/auth.json`.
- If `codex` is missing or reports unauthenticated/config errors, stop and report the exact issue to the user.

## 4. Crafting High-Quality Prompts for Codex
Before calling Codex, Antigravity may do lightweight reads of key files or `git status` to write a crisp, self-contained prompt that specifies:
1. Exact goal and acceptance criteria.
2. Relevant file paths, constraints, and out-of-scope boundaries.
3. For edit tasks: ask Codex to run the relevant tests/lint/build checks and summarize what it changed and verified.

## 5. Multi-Turn Session Continuity (`resume`)
- Record the `session_id` returned by `codex exec --json` for the active coding task.
- For follow-ups, minor adjustments, or test-fix retries **within the same coding task**, resume the same session:
  ```bash
  codex exec resume <session_id> -c model_reasoning_effort="<tier>" --json -o /tmp/codex-last-msg.txt "<follow_up_prompt>"
  ```
- **Read-only to write transition**: `codex exec resume` does not take `-s`. If the prior session was `read-only` and the task now requires writing files, pass `-c sandbox_mode="workspace-write"` on `resume` (or, if Codex rejects sandbox escalation, start a fresh `codex exec -s workspace-write` carrying the distilled analysis).
- When switching to an **unrelated new coding task**, start a fresh `codex exec` session to avoid context pollution.

## 6. Verification & Auto-Fix Loop (Edit / Refactor Tasks)
After Codex finishes modifying files:
1. Run `git -C <project_dir> status --short` and `git -C <project_dir> diff --stat` (plus targeted `git diff` inspection on key changes).
2. Confirm relevant tests/typechecks/builds passed (either verified from Codex's output or re-run directly when needed).
3. If tests fail, build breaks, or obvious omissions remain:
   - Automatically invoke `codex exec resume <session_id>` with the concrete failure output and fix instructions.
   - Allow **at most 2 automatic fix rounds**. If still failing after 2 rounds, stop immediately and report the exact blocker and diff state to the user.

## 7. Reporting Format
Keep responses concise and free of raw JSONL noise. Always include:
- **改动/分析摘要** (what changed or was found)
- **涉及文件** (with clickable `file://` links)
- **验证结果** (tests/build/diff check status)
- **执行参数** (`session_id`, reasoning effort tier, and model if overridden)
