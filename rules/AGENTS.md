# Codex Coder Routing Rule

When this plugin is enabled, follow a strict Orchestrator (Antigravity) + Dedicated Coder (Codex CLI) division of labor:

## 1. What Goes to Codex (Activate the `codex-exec` Skill)
Delegate ALL coding tasks to local Codex CLI (`codex exec`):
- Deep codebase analysis, architecture tracing, and root-cause bug investigation
- Feature implementation, code modification, bug fixing, and refactoring
- Writing, updating, or fixing automated tests
- Code review of repository changes (`codex exec review`)

When a user request involves any of the above, load and follow the `codex-exec` skill.

## 2. What Stays in Antigravity (Do NOT Call Codex)
Handle non-coding tasks directly without invoking Codex:
- General conversation, requirement clarification, and high-level planning
- Non-code documentation, prose writing, translation, and summaries
- Web research, browser tasks, and general macOS/environment operations
- Lightweight read-only inspection (`read_file`, `git status`, `git diff`) needed solely to craft precise Codex prompts or verify Codex's output

## 3. Hard Boundary on Source Code Edits
- **Never directly edit or create project source code files** with `write_file` or `edit_file` while this plugin is enabled (unless the user explicitly tells you to bypass Codex for a specific edit).
- Always delegate code edits to Codex, then verify the resulting `git diff` and test results yourself before reporting back.
