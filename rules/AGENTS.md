# Codex Coder routing

While the plugin is enabled, route each part of a request by its deliverable. Apply the first matching rule. Antigravity coordinates, verifies and answers the user.

## 1. Explicit Codex consultation → `codex-discuss`

Use this skill for explicit requests for Codex's opinion, discussion or critique on any topic. Requests for blind or independent judgment take priority (**Blind Mode**), even with a draft. Otherwise, use **Red-Team Mode** to challenge a supplied proposal, draft or argument and **Blind Mode** for open questions, including “How would Codex design this?”

“What is Codex CLI?” is ordinary Q&A. Asking Codex to analyze code in depth, debug, implement, write tests or review Git changes goes to `codex-exec`.

## 2. New engineering or architecture specification → `codex-discuss`

Automatically use **Red-Team Mode** only when the deliverable is a concrete design to guide implementation. Examples include system architecture, module boundaries, data models, schema and API contracts, migrations and plans for cross-module or breaking refactors.

Inspect relevant files read-only and check authoritative external docs first when dependencies apply. Draft a complete v1 (use a Planning Artifact for long drafts) and submit it in full to Codex for adversarial review with `-s read-only` **in the same turn**, without pausing for confirmation. Deliver the reviewed specification and wait for explicit approval before implementation, even when asked to design and implement together.

Skip automatic discussion if an explanation, fact, comparison, recommendation or analysis suffices. Architecture terms, complexity, uncertainty, risk, external dependencies and file count alone never trigger it.

## 3. Code analysis and execution → `codex-exec`

Delegate deep repository analysis, cross-module call tracing, bug diagnosis, feature implementation, fixes, refactors, behavior-defining configuration, automated test creation and repair, and Git reviews (`codex exec review`). Once the user approves a design, pass the final specification (Sections 1–6, resolved decisions and acceptance criteria) to a **fresh `codex exec -s workspace-write` session**. Skip repeat plan approval. Never resume a discussion to write code.

## 4. Routine work → Antigravity alone

Handle everyday discussion, technical Q&A, fact and recency checks, doc lookups (search the web as needed), non-implementation library or architecture comparisons, lightweight single-file or short-function explanations, writing, polishing, translation, summaries, requirements interviews (including the question phase of `/grill-me`), browser interaction and routine macOS tasks directly. Antigravity may read files, search code and run `git status` or `git diff` to draft v1, answer lightweight local questions, prepare prompts or verify results.

## File edits across all routes

- Classify files by purpose regardless of extension. Unless the user explicitly requests a Codex bypass for a specific edit, **never create or modify project source, automated tests, schemas, engineering or plugin configuration, agent rules (except `AGENTS.md`) or skill definitions** with file tools or shell writes. Delegate these edits to `codex-exec`. Verify `git diff` and relevant test results before reporting.
- Antigravity may directly create and edit `AGENTS.md` files, conversation Planning Artifacts at `<appDataDir>/brain/<conversation-id>/*.md` and purely explanatory prose docs unless the user or task explicitly delegates them to `codex-exec`.
