---
name: codex-exec
description: >-
  Delegate deep repository analysis, call tracing, debugging, implementation, refactoring,
  behavior-defining configuration, automated tests and Git reviews to local Codex CLI.
  Implement approved designs in a fresh session. Route new engineering specifications and
  explicit Codex consultations to codex-discuss. Leave brief explanations and factual Q&A to the host agent.
---

# Codex CLI execution runbook (`codex-cli 0.172.0+`)

## 1. Preflight and task classification

For project work, confirm the directory with `git -C "<project_dir>" rev-parse --is-inside-work-tree` and note existing changes.

| Task | Action |
| --- | --- |
| Lightweight explanation or single-file fact lookup | Antigravity handles it directly without `codex-exec`. |
| Deep cross-module analysis, call tracing, bug diagnosis or Git review | Start read-only without confirmation. Use `codex exec review` for Git changes. |
| Clearly specified engineering edit, bug fix, localized or mechanical refactor, behavior-defining configuration or automated tests | Start `-s workspace-write` directly, then verify `git diff` and tests. |
| Ambiguous requirements or missing scope | Clarify material gaps with the user, then classify again. |
| New engineering or architecture specification needed, including major restructures or breaking schema or API changes | Route to `codex-discuss` for Antigravity's v1 and same-turn Codex red-team review. Get explicit approval before writing. If the skill is missing, say so and require a complete approved specification. |
| Approved `codex-discuss` specification | Skip repeat plan approval. Start a **fresh `codex exec -s workspace-write` session** with approved Sections 1–6 and resolved decisions, then verify `git diff` and tests. |

Unless the user explicitly requests a Codex bypass for a specific edit, delegate all changes to project source, automated tests, schemas, engineering or plugin configuration, agent rules (except `AGENTS.md`) and skill definitions to Codex. Antigravity may directly create and edit `AGENTS.md` files unless the user or task explicitly delegates those edits to `codex-exec`. Verify `git diff` and test results yourself before reporting.

## 2. Model and reasoning effort

Inherit `~/.codex/config.toml` by default. Only pass `-m <model>` or `-p <profile>` when explicitly requested. Honor an explicit effort override. Otherwise choose `model_reasoning_effort` by complexity without prompting.

- `medium` for small targeted edits and simple test changes.
- `high` for standard features, bug diagnosis, reviews and moderate refactoring.
- `xhigh` for major multi-module changes, implementing architectural redesigns or elusive bugs.

Report the effort and any model or profile override in the final summary.

## 3. Command invocation

### Two separate sandboxes

- **Antigravity outer terminal sandbox** — First try the standard sandbox (`BypassSandbox: false`). Restrictions on `~/.codex`, binaries outside the workspace and network access can cause `operation not permitted`, `codex not found` (including `command not found: codex`) or blocked connections. On these sandbox failures retry the **same single, prefix-matchable `codex exec` command** with `BypassSandbox: true` and the **identical `toolSummary`**. Set these on the terminal tool. A sandboxed lookup failure alone does not mean Codex is uninstalled.
- **Codex CLI inner filesystem sandbox** — Use `-s read-only` for analysis and review, `-s workspace-write` for authorized edits. Keep that policy unchanged on the outer retry. Terminal bypass grants no additional permission to edit project files.

### Templates

Use one direct `codex exec` invocation per tool call. Avoid pipes, `env`, `eval`, shell wrappers, chained commands and command substitution (`$(...)`). Replace placeholders with safely quoted arguments. Single-quote each string-valued TOML override, including its inner double quotes, for zsh. If coding or debugging depends on current external SDK or third-party API documentation, optionally add `-c 'web_search="live"'` and ask Codex to consult the official documentation.

**Read-only analysis**

```bash
codex exec -C "<project_dir>" -s read-only -c 'model_reasoning_effort="high"' --color never --json -o /tmp/codex-last-msg.txt "<task_prompt>"
```

**Implementation, refactoring or tests**

```bash
codex exec -C "<project_dir>" -s workspace-write -c 'model_reasoning_effort="high"' --color never --json -o /tmp/codex-last-msg.txt "<task_prompt>"
```

**Git review** — Run from the repository. Choose one target, replacing `--uncommitted` with `--base <branch>` or `--commit <sha>` as appropriate. Use a standalone prompt for a custom review.

```bash
codex exec review --uncommitted -c 'sandbox_mode="read-only"' -c 'model_reasoning_effort="high"' --json -o /tmp/codex-last-msg.txt
```

For confirmed non-Git directories add `--skip-git-repo-check` to the initial command and any resume. Use file comparisons there instead of Git review.

Allow a generous timeout or wait in the background. Check exit status and JSONL error events, and capture `thread_id` or `session_id` as the coding `session_id`. Read `/tmp/codex-last-msg.txt` after each success, before another invocation replaces it. Never treat a stale file as success.

### Guardrails

- Never pass `--dangerously-bypass-approvals-and-sandbox` or `--dangerously-bypass-hook-trust`.
- Never start interactive `codex` or `codex login`. Never inspect, print or request API keys, tokens or `~/.codex/auth.json`.
- If the outer retry is denied or the CLI remains unavailable, report the actual blocker. Stop on authentication or configuration errors and report the specific problem without secrets. Never take over the edits as a workaround.

## 4. Prepare a self-contained prompt

Antigravity may inspect key files and Git status to identify the exact goal, paths, constraints, exclusions and acceptance criteria. Preserve unrelated user changes. Ask Codex to run relevant tests, lint, type checks or builds for edits and summarize the changes, results and outstanding issues.

## 5. Session continuity and approved designs

- **Approved design** — Start a fresh `codex exec -s workspace-write` in the project. Pass approved Sections 1–6 and acceptance tests, plus resolved decisions and acceptance criteria from Section 7. Omit superseded v1 drafts, rejected options, debate history and discussion metadata. Never resume a discussion for coding or repeat plan approval. Record the new coding ID and verify the diff and tests under Section 6.
- **Same coding task** — For follow-ups, minor adjustments or test fixes, resume the recorded coding ID from the project directory. `codex exec resume` has no `-s` option. Keep read-only follow-ups at `-c 'sandbox_mode="read-only"'`. Start fresh for authorized edits after analysis or for unrelated work. Resume an existing write session as shown below.

```bash
codex exec resume "<session_id>" -c 'sandbox_mode="workspace-write"' -c 'model_reasoning_effort="high"' --json -o /tmp/codex-last-msg.txt "<follow_up_prompt>"
```

## 6. Verification and automatic fixes

1. Run `git -C "<project_dir>" status --short` and `git -C "<project_dir>" diff --stat`. Inspect `git diff`, staged changes and new files against the starting state. Check scope and acceptance criteria.
2. Confirm relevant tests, type checks and builds from actual output. Rerun checks as needed and identify anything unverified.
3. If implementation or repair exposes an unresolved architectural issue that invalidates the design, stop affected edits and ask the user to confirm the revised design. For other failures or omissions, resume the coding session with concrete failure output and repair instructions. Recheck changes and tests after each fix. Allow **at most two automatic fix rounds**. If still blocked, stop and report the exact failure and remaining diff.

## 7. Report

Summarize the work under four headings and omit raw JSONL.

- **改动/分析摘要** — changes or findings.
- **涉及文件** — affected files with clickable `file://` links.
- **验证结果** — diff review, tests and build results, including any gaps.
- **执行参数** — coding `session_id`, reasoning effort and any model or profile override.
