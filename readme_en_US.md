# Adversarial Verification Skill (OpenClaw)

[简体中文](README.md)

An **adversarial verification** skill for general-purpose agents—especially weaker models—that tries to *break* completed work before you report success, reducing skipped checks, hallucinated results, shallow execution, and context drift.

## What this is

- [`SKILL.md`](SKILL.md) in this directory is the skill body (YAML frontmatter + Markdown instructions).
- Prefer OpenClaw **`sessions_spawn`** to run an isolated verifier sub-session (fresh context; optional stronger model). If unavailable, fall back to **structured self-verification** (checklists + evidence format).
- Covers code, writing, research, OS/terminal, browser, API/tool calls, plus adversarial probes, a rationalization blocklist, and the `VERDICT: PASS|FAIL|PARTIAL` convention.

## Install and load

Place this skill directory under one of the paths OpenClaw scans for skills (typical precedence, highest first):

- Per-agent workspace `skills/`
- `~/.openclaw/skills/` (shared)
- Or add directories via `skills.load.extraDirs`

Then restart the gateway or start a new session with `/new`, and confirm with `openclaw skills list`. See [OpenClaw: Creating Skills](https://docs.openclaw.ai/tools/creating-skills).

## How to use

- The host selects this skill using the `description` field in `SKILL.md` when the situation matches; users can also trigger it by asking to “verify” or “check my work”.
- For Mode A/B, domain strategies, and evidence format, follow [`SKILL.md`](SKILL.md).

## License and maintenance

MIT
