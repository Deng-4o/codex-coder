<p align="center">
  <img src="assets/logo.png" alt="Codex Coder Logo" width="128" height="128" />
</p>

<p align="center">
  <a href="README.md">English</a> | <strong>简体中文</strong>
</p>

# Codex Coder v2.0.0

Codex Coder 将 **Antigravity** 与本地 **OpenAI Codex CLI** 配合使用。Antigravity 处理日常问题、起草工程方案。Codex 在你确认方案前审阅草案，并负责编码、测试和代码审查。你也可以就任何话题请 Codex 独立判断或挑刺。

## 三路任务分流

[常驻路由规则](rules/AGENTS.md) 会根据请求中各项工作的目标分别分流。

| 处理方式 | 适用场景 | 示例 |
| --- | --- | --- |
| Antigravity 独立处理 | 日常讨论、技术问答、事实核查、文档查阅、无需制定实施方案的库或架构比较、局部代码讲解、写作、翻译、总结、需求访谈、浏览器与 macOS 操作 | “比较一下轮询和 Webhook 对离线客户端的适用性。” |
| [`codex-discuss`](skills/codex-discuss/SKILL.md) | 制定工程或架构方案时，Antigravity 起草 v1，Codex 在同一轮以只读方式做红队评审。任何话题都可明确请 Codex 盲评开放问题，或对已有草案或观点挑刺。 | “设计一套迁移到 Webhook 的方案，包含回滚步骤和验收测试。” |
| [`codex-exec`](skills/codex-exec/SKILL.md) | 深入分析代码、定位缺陷、开发功能、重构、修改影响行为的配置与规则、编写自动化测试、审查 Git 变更、落实已确认的方案 | “追踪 Webhook 重复投递的原因，修复重试逻辑并补上回归测试。” |

文件由谁修改取决于用途。Antigravity 可直接创建和编辑 `AGENTS.md` 文件、会话规划文档（Planning Artifact，位于 `<appDataDir>/brain/<conversation-id>/*.md`）和纯说明性文档，除非你或任务说明明确要求将这些修改委派给 `codex-exec`。项目源码、自动化测试、数据模式、工程与插件配置、其他智能体规则和技能定义均交给 `codex-exec` 修改，除非你明确要求某次修改绕过 Codex。Antigravity 会在汇报前核对 `git diff` 和测试结果。

## 安装

请先在本地安装 [OpenAI Codex CLI](https://github.com/openai/codex)（推荐 `codex-cli >= 0.172.0`）并完成认证。如需登录，请自行运行 `codex login`。使用完整插件时，请安装 Antigravity，再从以下两种方式中任选一种。

### 通过 Antigravity CLI 安装（推荐）

```bash
agy plugin install https://github.com/Deng-4o/codex-coder
```

### 手动安装

目标目录为空时，可将仓库克隆到全局插件目录。

```bash
git clone https://github.com/Deng-4o/codex-coder.git ~/.gemini/config/plugins/codex-coder
```

在 Antigravity 的 **Customizations** 中可随时启用或停用 Codex Coder。运行 `agy plugin list --json`，检查插件版本是否为 `2.0.0`，以及两项技能和 `AGENTS.md` 是否均已加载。

### 单独安装技能

如果其他智能体工具支持该安装方式，准备好 Node.js 和 `npx` 后，按需运行其中一条或两条命令。

```bash
npx skills add Deng-4o/codex-coder --skill codex-exec
npx skills add Deng-4o/codex-coder --skill codex-discuss
```

单独安装只会提供所选技能的执行手册。自动三路分流依赖插件的常驻规则。完整讨论流程还会使用 Antigravity 的 `search_web` 和规划文档功能。若需将设计方案交给 Codex 落地，请同时安装两项技能。

## 从提出需求到确认方案

1. **先起草，按需盲评** — Antigravity 先查阅仓库，必要时查证外部权威文档，再起草 v1，并在同一轮直接将完整草案交给 Codex 挑刺。日常讨论由 Antigravity 独立处理。如果你明确请 Codex 回答开放问题，它会在首轮独立判断，看不到 Antigravity 的结论。你也可以指定盲评，或请 Codex 对草案做红队评审。
2. **按需查证** — 评审依赖外部 SDK 或规范的草案时，Codex 启用 `-c 'web_search="live"'`。盲评时，Antigravity 的 `search_web` 与 Codex 的实时检索并行运行。纯仓库内部推演时，双方跳过检索，省略实时搜索参数。
3. **聚焦分歧** — 讨论始终使用 `-s read-only`，项目内使用 `-C "<project_dir>"`，无关话题使用 `-C /tmp`。简单核查和常规单模块评审只做一轮。复杂讨论仅在事实有冲突、架构路线有分歧或重新设计核心机制后仍需权衡时继续。达成共识即停止，最多三轮。
4. **审阅结果** — 非设计类咨询以 3–5 行讨论小结收尾。完整的工程规格分为七节，记录评审或独立比对后采纳的修改、放弃的选项和待定取舍。长方案写入规划文档。
5. **确认实施** — 即使你同时要求设计和实施，也会等你明确确认方案后再编码。插件会开启**全新的 `codex exec -s workspace-write` 会话**，传入定稿的第 1–6 节、已确定的决策和验收标准，无需重复确认计划。

## 编码与验收

- 只读分析与 `codex exec review` 可直接执行。Codex 使用 `-s workspace-write` 处理要求明确的修改。需求有缺口时，Antigravity 会先澄清。需要制定新方案时，先请你确认方案。
- Antigravity 核查变更差异、新文件和相关测试，必要时复用编码会话，最多自动修复两轮。若原方案不再成立，相关修改会暂停，等你确认。无关任务另开会话。
- 默认模型与配置来自 `~/.codex/config.toml`，可在对话中指定模型（`-m`）或配置档（`-p`）。推理强度按任务自动选择。`medium` 用于快速核对和小改动，`high` 用于常规工程任务和方案设计，`xhigh` 用于系统级改造或重大分歧。设计方案只使用 `high` 或 `xhigh`。例如“用 `xhigh` 分析这个并发缺陷”。
- 编码中如需查阅最新 SDK 或 API 文档，可启用 `-c 'web_search="live"'`。讨论与编码分别使用 `/tmp/codex-discuss-last-msg.txt` 和 `/tmp/codex-last-msg.txt` 保存结果。

### 终端找不到 Codex 时

Antigravity 先尝试标准终端沙箱。若外层沙箱限制访问 `~/.codex`、工作区外的可执行文件或网络，技能会保持 `toolSummary` 完全一致，设置 `BypassSandbox: true`，重试同一条直接调用命令。Codex 自身的文件系统沙箱仍然生效。两项技能均禁止使用 `--dangerously-bypass-approvals-and-sandbox`。

## 仓库结构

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

## 许可证

[MIT](LICENSE)
