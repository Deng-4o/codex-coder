<p align="center">
  <img src="assets/logo.png" alt="Codex Coder Logo" width="128" height="128" />
</p>

<p align="center">
  <a href="README.md">English</a> | <strong>简体中文</strong>
</p>

# Codex Coder

一个 **Antigravity** 插件，让 Antigravity 专注于编排、规划与结果验收，同时自动将**编程类任务**委派给本地的 **OpenAI Codex CLI**（`codex exec` / `resume` / `review`）。

## 核心特性

- **严格的分工边界**：
  - **Codex CLI 负责编程任务**：深度代码库分析、Bug 根因排查、功能实现、代码重构、自动化测试以及代码审查（`codex exec review`）。
  - **Antigravity 负责其他一切**：日常对话、需求澄清、高层规划、文档撰写、网络搜索、浏览器操作、系统环境操作，以及轻量级的 `git diff` 与测试验收。
  - 启用本插件期间，Antigravity 不会直接编辑项目源代码文件。
- **零弹窗默认配置**：
  - **模型选择**：默认沿用 `~/.codex/config.toml` 中的配置；仅在你明确指定时才通过 `-m` 或 `-p` 覆盖。
  - **推理强度（`model_reasoning_effort`）**：根据任务复杂度自动选择（`medium` / `high` / `xhigh`），对话中明确提出的要求始终优先。
- **分级安全与确认机制**：
  - 只读分析与代码审查使用 `-s read-only`。
  - 明确的中小型改动使用 `-s workspace-write`。
  - 大规模重构或需求存在歧义时，先简短展示方案并征得确认后再写入。
  - 严禁使用 `--dangerously-bypass-approvals-and-sandbox`。
- **按任务维持会话连续性与自动修复循环**：
  - 同一任务内的追问与修复会通过 `codex exec resume` 复用当前 Codex `session_id`；开启不相关的新任务时则创建全新会话。
  - 修改完成后自动核验 `git diff` 与测试结果，失败时最多自动重试 2 轮，再简明汇报结果。
- **一键热切换**：可随时在 Antigravity 的 Customizations 界面中一键开启或关闭整套路由规则与技能，无需重启。

## 前置条件

- 已在本地安装 [OpenAI Codex CLI](https://github.com/openai/codex)（推荐 `codex-cli >= 0.172.0`）并完成认证（`codex login`）。
- 在 `~/.codex/config.toml` 中配置默认模型（可选；除非在对话中覆盖，否则会自动使用）。

## 安装方式

### 方式一：通过 Antigravity CLI 安装（推荐）

```bash
agy plugin install https://github.com/Deng-4o/codex-coder
```

### 方式二：手动 Git 克隆

```bash
git clone https://github.com/Deng-4o/codex-coder.git ~/.gemini/config/plugins/codex-coder
```

Antigravity 会自动发现 `~/.gemini/config/plugins/` 下的全局插件，自动加载并在下一轮对话生效。

### 方式三：仅安装 `codex-exec` 技能（适用于其他 Agent 工具）

```bash
npx skills add Deng-4o/codex-coder --skill codex-exec
```

## 使用与参数覆盖

像平时一样直接与 Antigravity 对话即可：

- **非编程任务**（例如：*“帮我润色这段邮件”*、*“查一下这个库的文档”*）→ 由 Antigravity 直接处理。
- **编程任务**（例如：*“分析 auth 模块的竞态问题”*、*“重构支付模块并补齐单元测试”*）→ 自动路由至 `codex exec` 执行，完成后由 Antigravity 核验并总结。
- **在对话中临时覆盖模型或推理强度**：
  - *“用 `xhigh` 推理帮我重构这个状态机”*
  - *“用 `gpt-5.4` 帮我审查当前未提交改动”*

## 仓库结构

```text
codex-coder/
├── plugin.json              # Antigravity 插件清单
├── README.md                # 英文文档
├── README.zh-CN.md          # 中文文档
├── LICENSE                  # MIT 许可证
├── assets/
│   └── logo.png             # 512x512 透明背景插件图标
├── rules/
│   └── AGENTS.md            # 常驻路由规则（随插件启停生效）
└── skills/
    └── codex-exec/
        └── SKILL.md         # Codex CLI 0.172.0+ 执行手册
```

## 许可证

[MIT](LICENSE)
