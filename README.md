# Adversarial Verification Skill（OpenClaw）

[English](readme_en_US.md)

面向通用 Agent（尤其是小模型）的**对抗式验证**技能：在汇报完成前尽量「拆穿」自己的工作，降低漏验、幻觉汇报、浅层执行与上下文漂移。

## 这是什么

- 本目录下的 [`SKILL.md`](SKILL.md) 为技能正文（YAML frontmatter + Markdown 指令）。
- 优先通过 OpenClaw 的 **`sessions_spawn`** 拉起独立验证子会话（隔离上下文、可换更强模型）；若不可用则退化为**结构化自验证**（清单 + 证据格式）。
- 覆盖代码、写作、研究、OS/终端、浏览器、API/工具调用等场景，并包含对抗探针、理性化黑名单与 `VERDICT: PASS|FAIL|PARTIAL` 约定。

## 安装与加载

将本技能目录放到 OpenClaw 会扫描的 skills 路径之一（优先级从高到低常见为）：

- 每 Agent 工作区下的 `skills/`
- `~/.openclaw/skills/`（全局共享）
- 或通过配置 `skills.load.extraDirs` 指定额外目录

放置后重启网关或在新会话中执行 `/new`，并用 `openclaw skills list` 确认已加载。详见 [OpenClaw：Creating Skills](https://docs.openclaw.ai/tools/creating-skills)。

## 使用方式

- 由宿主根据 `SKILL.md` 中 `description` 字段在合适场景下选用本技能；也可在用户明确要求「验证 / 检查工作」时触发。
- 具体流程、Mode A/B、域策略与证据格式均以 [`SKILL.md`](SKILL.md) 为准。

## 许可与维护

MIT
