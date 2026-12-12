---
name: codex-discuss
description: >-
  Consult local Codex CLI in read-only mode when asked for Codex's opinion, independent
  assessment or critique on any topic, or when drafting engineering or architecture specifications.
  Default to same-turn red-team review of Antigravity's complete v1. Use blind review for
  explicit open-ended or independent consultations. Use 1–3 rounds depending on complexity and
  convergence. General Q&A, factual uncertainty and complex reasoning alone never qualify.
---

# Discussion runbook

## 1. Preflight and mode precedence

Identify the deliverable and apply the first match.

1. Explicit blind or independent Codex judgment → **Blind Mode**, even with a draft.
2. Explicit Codex critique of a supplied draft, idea or argument → **Red-Team Mode**.
3. Explicit open-ended Codex consultation, including “How would Codex design this?” → **Blind Mode**.
4. New engineering or architecture specification needed to guide implementation, without an explicit consultation request → **same-turn Red-Team Mode**.
5. Everything else → skip this skill. Leave general questions to Antigravity and deep code analysis, debugging, Git reviews and implementation to `codex-exec`.

- **Project context** — Check `git -C "<project_dir>" rev-parse --is-inside-work-tree`. Use `-C "<project_dir>"` and allow read-only inspection of relevant files. Add `--skip-git-repo-check` only if the directory exists and is outside a Git worktree.
- **Everyday or unrelated topic** — Use `-C /tmp --skip-git-repo-check`. Keep unrelated project information out of the prompt. Ask Codex to avoid browsing local files.
- Set the terminal working directory to the same location for follow-ups. Retain `--skip-git-repo-check` on non-Git resumes.
- **Standalone use** — If `codex-exec` is unavailable, finish the read-only review and deliver the specification. Explain that automated coding handoff requires `codex-exec`. Never elevate a discussion to write files.

### Two separate sandboxes

1. **Antigravity outer terminal sandbox** — Try the standard sandbox first (`BypassSandbox: false`). It can block `~/.codex`, binaries outside the workspace and network access. On `operation not permitted`, `codex not found` (including `command not found: codex`) or a sandbox network block, retry the **same single, prefix-matchable `codex exec` command** with `BypassSandbox: true` and the **identical `toolSummary`**. These are terminal tool settings. Never infer that Codex is uninstalled from the sandboxed failure alone.
2. **Codex CLI inner filesystem sandbox** — Start every discussion with `-s read-only` and maintain it throughout. The outer retry leaves this restriction intact. Never modify workspace files during discussion. Reserve `-s workspace-write` for a new `codex-exec` coding session after approval.

If the retry is denied or the CLI remains unavailable, report the actual blocker. Stop on authentication or configuration errors. Never start interactive `codex` or `codex login`, inspect credentials or `~/.codex/auth.json`, or use `--dangerously-bypass-approvals-and-sandbox` or `--dangerously-bypass-hook-trust`.

## 2. Model and effort

Inherit `~/.codex/config.toml`. Omit `-m` and `-p` unless the user explicitly selects a model or profile. Apply requested effort within the allowed tiers. Choose automatically otherwise, without a settings prompt.

| Effort | When to use it |
| --- | --- |
| `medium` | Explicit light everyday check or single fact verification with Codex. One round only. |
| `high` | Minimum for every engineering design in either mode. Use for substantive consultations, comparisons and non-design critiques. |
| `xhigh` | Cross-module or system architecture, risky irreversible refactors, concurrency or consistency designs and decisive Round 3 disputes. |

## 3. Frame Round 1

### Red-Team Mode

For automatic designs, inspect relevant files read-only. For external dependencies or standards, check authoritative docs with `search_web` before drafting. Draft a complete v1, saving long drafts to a Planning Artifact. **Submit it immediately for read-only critique in the same turn.** Never show v1 for approval, ask whether to consult Codex or end the turn before review. Pause only for indispensable missing requirements, denied terminal access or authentication failure.

Include the **complete v1 or user draft and constraints inline** in the Codex prompt. Codex may lack access to a Planning Artifact outside the project. Add `-c 'web_search="live"'` only for dependencies on external documentation, third-party APIs, SDKs or current standards. For internal designs omit the override and ask Codex to ground its critique in repository evidence.

> Challenge this design against the constraints. Find hidden assumptions and failure modes. Compare a simpler alternative and propose specific fixes and tests that could disprove the core assumptions.

### Blind Mode

For explicit open questions or independent assessments, give Codex only objective background, the question and constraints. Antigravity may draft its own design independently. Withhold its preference, draft, findings and sources in Round 1. Launch Antigravity's `search_web` and Codex with live `web_search` **in parallel** for external facts, current docs or comparisons. Omit both searches only for purely repository-internal reasoning. Compare findings only after both return. In both modes, use public search terms, protect project details, check primary sources, dates and versions, and disclose search gaps.

## 4. Choose 1–3 rounds by complexity and convergence

Adjust effort per Section 2. Run one direct command per call. Avoid pipes, wrappers, `env`, `eval`, command substitution and chaining. Keep TOML overrides single-quoted for zsh. Pass each prompt as one literal single-quoted argument, replacing each embedded apostrophe with `'\''` to prevent shell expansion.

**Repository-internal red-team review** — For internal blind consultations, substitute only the background, question and constraints.

```bash
codex exec -C "<project_dir>" -s read-only -c 'model_reasoning_effort="high"' --color never --json -o /tmp/codex-discuss-last-msg.txt '<draft_constraints_and_critique_request>'
```

**Red-team review or project-scoped blind consultation with external evidence** — Match the prompt to the mode.

```bash
codex exec -C "<project_dir>" -s read-only -c 'web_search="live"' -c 'model_reasoning_effort="high"' --color never --json -o /tmp/codex-discuss-last-msg.txt '<discussion_prompt>'
```

**Non-project consultation** — Use `high` for substantive requests. Apply Section 3's search rule to critiques.

```bash
codex exec -C /tmp --skip-git-repo-check -s read-only -c 'web_search="live"' -c 'model_reasoning_effort="medium"' --color never --json -o /tmp/codex-discuss-last-msg.txt '<discussion_prompt>'
```

Allow time for research. Check the exit status and JSONL errors after every invocation. Capture `thread_id` or `session_id` as the discussion `session_id`. Read the successful turn's `/tmp/codex-discuss-last-msg.txt` before the next invocation overwrites it. Keep coding output in `/tmp/codex-last-msg.txt` separate. Never reuse a stale result after failure.

- **Routine (one round only)** — Finish light checks and bounded single-module critiques with no architectural conflict in Round 1. Adopt sound fixes and dismiss unsupported findings with repository evidence.
- **Complex tasks or competing approaches (1–3 rounds)** — For cross-module or system architecture, breaking schema or API migrations, concurrency, consistency or deep debates, stop after Round 1 if the core approach and facts align or all findings are local defects you can fix or refute with repository evidence.
- **Resume only** for conflicting external facts, a substantive architectural dispute or a failed core mechanism requiring structural redesign and review of new trade-offs. Send targeted counterevidence or the revised design. Never seek sign-off on routine fixes or fill a quota.

**Cap each request at three rounds** (one initial call and at most two resumes). Resume the recorded ID in the same directory. Keep `sandbox_mode` read-only. Add `--skip-git-repo-check` outside Git and add `-c 'web_search="live"'` when Section 3 calls for external evidence.

```bash
codex exec resume "<session_id>" -c 'sandbox_mode="read-only"' -c 'model_reasoning_effort="high"' --json -o /tmp/codex-discuss-last-msg.txt '<counter_arguments_and_questions>'
```

Stop as soon as architecture and facts converge. Reserve Round 3 for a decisive dispute at `xhigh`. Report remaining disagreements and leave business priorities to the user.

## 5. Deliver by output type

**Non-design consultations** — In either mode, answer directly or give a structured critique in the user's language. Link verified sources. End with a **Codex discussion summary** (Codex 讨论小结) of 3–5 lines.

- Consensus and Codex's key addition or correction.
- Any remaining disagreement and the reasons on both sides.
- Mode, round count, effort, search status on both sides and `session_id`.

**Engineering designs** — In either mode, deliver all seven sections. For long or evolving designs, update and link the full Planning Artifact at `<appDataDir>/brain/<conversation-id>/*.md`.

1. **Background, goals and non-goals** — problem, measurable objectives, constraints and exclusions.
2. **Architecture and module boundaries** — components, ownership and interactions. Include a Mermaid diagram when useful.
3. **Data, interfaces and configuration** — types, schemas, function or API signatures, configuration values, state transitions and specific affected paths with `file://` links.
4. **Execution flow and timing** — ordered main path, branches, dependencies and sequencing.
5. **Edge cases, failures and mitigation** — concurrency, idempotency, compatibility, security boundaries, recovery and rollback.
6. **Implementation and verification** — dependency-ordered steps, tests and concrete acceptance criteria.
7. **Codex discussion and trade-offs** — mode (red-team or blind), revisions adopted after critique or comparison, rejected critiques or alternatives and why, evidence, rounds, effort, both sides' search status and `session_id`. For open choices, include a decision table and recommendation. Record resolved decisions and any resulting acceptance criteria.

## 6. Approval and handoff

- Wait for explicit user approval even on mixed design-and-implement requests. For further deliberation before approval, resume the same `session_id` read-only, apply the round limit to the new request and update the design.
- After approval, load `codex-exec` and start a **fresh `codex exec -s workspace-write` session**. Pass approved Sections 1–6 plus resolved decisions and acceptance criteria from Section 7. Exclude rejected proposals, superseded v1 text, debate history and discussion metadata. Skip repeat approval and verify `git diff` and tests. If implementation uncovers an unresolved architectural change, pause affected edits for user confirmation.
