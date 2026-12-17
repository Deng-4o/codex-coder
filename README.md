<p align="center">
  <img src="assets/logo.png" alt="Codex Coder Logo" width="128" height="128" />
</p>

<p align="center">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a>
</p>

# Codex Coder v2.0.0

Codex Coder pairs **Antigravity** with your local **OpenAI Codex CLI**. Antigravity handles everyday questions and drafts engineering designs. Codex reviews those drafts before you approve them and handles coding, tests and code reviews. You can also ask Codex for an independent opinion or critique on any topic.

## How requests are routed

The [routing rule](rules/AGENTS.md) chooses a path for each part of a request.

| Route | When it runs | Try asking |
| --- | --- | --- |
| Antigravity alone | Everyday discussion, technical Q&A, fact and doc lookups, library and architecture comparisons without a design brief, short explanations of local code, writing, translation, summaries, requirements interviews, browser and macOS tasks | “Compare polling and webhooks for an offline client.” |
| [`codex-discuss`](skills/codex-discuss/SKILL.md) | For engineering and architecture specs, Codex gives Antigravity's v1 a read-only red-team review in the same turn. On any topic, ask Codex for a blind assessment of an open question or a critique of a draft or idea. | “Design a migration to webhooks with rollback steps and acceptance tests.” |
| [`codex-exec`](skills/codex-exec/SKILL.md) | Deep code analysis, bug diagnosis, implementation, refactoring, behavior-defining configuration and rules, automated tests, Git reviews and approved designs | “Trace duplicate webhook deliveries, fix the retry logic and add a regression test.” |

File purpose determines who edits it. Antigravity can directly create and edit `AGENTS.md` files, Planning Artifacts at `<appDataDir>/brain/<conversation-id>/*.md` and purely explanatory docs unless those edits are explicitly delegated to `codex-exec`. It sends project source, automated tests, schemas, engineering and plugin configuration, other agent rules and skill definitions to `codex-exec` unless you explicitly request a bypass for a specific edit. It checks `git diff` and test results before reporting.

## Installation

Install and authenticate [OpenAI Codex CLI](https://github.com/openai/codex) locally (`codex-cli >= 0.172.0` recommended). Run `codex login` yourself if needed. For the full plugin, install Antigravity and choose one method below.

### Antigravity CLI (recommended)

```bash
agy plugin install https://github.com/Deng-4o/codex-coder
```

### Manual installation

Clone into the global plugins directory if the destination is empty.

```bash
git clone https://github.com/Deng-4o/codex-coder.git ~/.gemini/config/plugins/codex-coder
```

Enable or disable Codex Coder in Antigravity's **Customizations**. Check `agy plugin list --json` for version `2.0.0`, both skills and `AGENTS.md`.

### Standalone skills

With Node.js and `npx` available, run either or both commands in a compatible agent tool.

```bash
npx skills add Deng-4o/codex-coder --skill codex-exec
npx skills add Deng-4o/codex-coder --skill codex-discuss
```

Standalone installation supplies the selected runbooks. Automatic three-way routing requires the plugin rule. The full discussion workflow uses Antigravity's `search_web` and Planning Artifacts. Install both skills for the design-to-code handoff.

## From a question to an approved design

1. **Draft first or request a blind assessment** — Antigravity inspects the repository, checks authoritative external docs when needed and drafts v1. In the same turn it sends the complete draft straight to Codex for adversarial review. Everyday discussions stay with Antigravity unless you ask for Codex's view. Codex assesses open questions independently, without seeing Antigravity's conclusions. You can also request a blind assessment or ask Codex to challenge your draft.
2. **Check evidence** — For external SDKs or standards, Codex reviews the draft with `-c 'web_search="live"'`. Blind consultations run Antigravity's `search_web` and Codex's live search in parallel. Purely internal reasoning skips both searches and the live override.
3. **Resolve differences** — Discussions use `-s read-only` with `-C "<project_dir>"` for project work or `-C /tmp` for unrelated topics. Light checks and straightforward single-module critiques take one round. Complex discussions resume only for disputed facts, competing architectures or unresolved trade-offs after a core redesign. Stop at agreement or three rounds total.
4. **Review the result** — Non-design consultations end with a 3–5 line summary. Engineering designs include a seven-section specification recording revisions from the critique or independent comparison, rejected options and open trade-offs. Long designs go into a Planning Artifact.
5. **Approve to implement** — Even if you ask for design and implementation together, coding waits for your explicit approval. A **fresh `codex exec -s workspace-write` session** receives final Sections 1–6, resolved decisions and acceptance criteria. No repeat plan approval is needed.

## Coding and verification

- Read-only analysis and `codex exec review` run directly. Codex uses `-s workspace-write` for clearly specified edits. Antigravity clarifies missing requirements first and seeks approval for new designs.
- Antigravity checks the diff, new files and relevant tests. It resumes the coding session for up to two automatic repair rounds. If the design no longer holds, affected edits pause for your confirmation. Unrelated tasks start fresh sessions.
- The default model and profile come from `~/.codex/config.toml`. Request a model (`-m`) or profile (`-p`) in chat to override them. Effort is automatic. `medium` covers quick checks and small edits, `high` covers standard work and design proposals, and `xhigh` covers system-level changes or deep disagreement. Designs always use `high` or `xhigh`. Try “Use `xhigh` to analyze this concurrency bug.”
- For current SDK or API documentation, coding can also enable `-c 'web_search="live"'`. Discussion and coding results use separate files, `/tmp/codex-discuss-last-msg.txt` and `/tmp/codex-last-msg.txt`.

### If the terminal cannot find Codex

Antigravity tries its standard terminal sandbox first. If access to `~/.codex`, external binaries or the network is blocked, the skill retries the same direct command with `BypassSandbox: true` and an identical `toolSummary`. Codex's own filesystem sandbox stays in force. Neither skill uses `--dangerously-bypass-approvals-and-sandbox`.

## Repository structure

```text
codex-coder/
├── plugin.json
├── README.md
├── README.zh-CN.md
├── LICENSE
├── assets/
│   └── logo.png
├── rules/
│   └── AGENTS.md
└── skills/
    ├── codex-discuss/
    │   └── SKILL.md
    └── codex-exec/
        └── SKILL.md
```

## License

[MIT](LICENSE)
