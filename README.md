# Claude Skills

A collection of Claude Code skills and ECC rules for AI-assisted development.

## Skills

| Skill | Description |
|-------|-------------|
| [`ui-ux-pro-max`](./skills/ui-ux-pro-max/SKILL.md) | Comprehensive UI/UX quality system — design direction, polish, design systems, motion, and accessibility (WCAG 2.2 AA). |

## Rules

ECC rules are included under `rules/`:

- `rules/common/` — Language-agnostic development standards (code review, patterns, git workflow, security, testing, performance).
- `rules/web/` — Web-specific design quality, anti-template policy, and frontend patterns.

### Manual Install (ECC-style)

```bash
mkdir -p ~/.claude/rules/ecc
cp -R rules/common ~/.claude/rules/ecc/
cp -R rules/web ~/.claude/rules/ecc/
```

## Usage

To use a skill in Claude Code, reference it by name in your prompt or configure it in your `.claude/settings.json`.
