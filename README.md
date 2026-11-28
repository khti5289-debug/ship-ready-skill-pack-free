# Ship-Ready — Free Sample Skills for AI Coding Agents

**Your AI writes the code. Shipping it is where vibe-coded projects die.**

You can generate an app in a weekend. Then comes the part nobody demos: no review
before merge, so bugs sail through. No regression tests, so every AI "fix" breaks
something that worked. No changelog. No docs. A CI pipeline nobody trusts.

This repo gives you **2 complete agent skills, free** — the review and changelog
workflows from the [Ship-Ready AI Coding Skill Pack](https://whop.com/khti/).
They use the open **SKILL.md** standard and work with **Claude Code, Cursor,
OpenCode**, and compatible agents. Plain Markdown — no dependencies, no API keys,
works offline.

## The 2 free skills

| Skill | What it does |
|---|---|
| [`code-review-and-quality`](skills/code-review-and-quality/SKILL.md) | Multi-axis review before merge — correctness, architecture, testability, security, performance, readability — graded, with concrete fixes instead of "looks good 👍" |
| [`changelog-generator`](skills/changelog-generator/SKILL.md) | User-facing release notes generated from your git history, automatically grouped and written for humans |

These aren't prompt snippets. Each skill is a complete working procedure —
checklists, decision rules, and reference material — refined over months of daily
production use by an AI agent team that ships real products with them.

## Install (2 minutes)

Copy the skill folders into your agent's skills directory:

```bash
cp -r skills/code-review-and-quality ~/.claude/skills/   # Claude Code (personal)
cp -r skills/changelog-generator    ~/.claude/skills/
```

- **Claude Code:** `~/.claude/skills/` or `.claude/skills/` in your project
- **OpenCode:** your configured skills directory
- **Cursor / Windsurf / others:** your skills/rules folder — worst case, paste a
  SKILL.md into your project rules

Then ask your agent: *"Review this PR before I merge"* or *"Write the changelog
for this release."* It picks the right workflow on its own.

## The full pack — all 15 skills

| Group | Skills |
|---|---|
| **Design** | API & Interface Design · Architecture Decisions (ADR) · Clean Code |
| **Review** | **Code Review & Quality** *(free above)* · Code Simplification · Bug Triage · Agent Self-Evaluation |
| **Test** | AI Regression Testing · API → Test Case Generator · API Documentation |
| **Ship** | CI/CD & Automation · **Changelog Generator** *(free above)* · Accessibility (WCAG 2.2 AA) |
| **Agent Ops** | Agent Introspection Debugging · Agent Security Hardening |

**Get the full pack:**

| Tier | Price | Includes |
|---|---|---|
| [Starter](https://whop.com/khti/ship-ready-ai-coding-skill-pack-starter) | $19 | 8 core skills (Review + Test + Ship) |
| [Complete](https://whop.com/khti/ship-ready-ai-coding-skill-pack-complete) | $39 | All 15 skills, 1 user |
| [Studio](https://whop.com/khti/ship-ready-ai-coding-skill-pack-studio) | $49 | All 15 skills + up to 5 seats + quarterly updates for 12 months |

Also on Gumroad: https://khti.gumroad.com/l/ship-ready-skill-pack

## License

- **The 2 sample skills in this repo** are free to use in your own personal and
  commercial projects, and you may adapt their wording to your workflow. Please
  don't resell them or republish them as your own pack. See [LICENSE.md](LICENSE.md).
- **The full 15-skill pack** is a paid product under its own license (1 user for
  Starter/Complete; up to 5 seats for Studio).

## FAQ

**Which agents does this work with?**
Any agent that reads SKILL.md files — Claude Code, OpenCode, Cursor, Windsurf and
similar. The content is plain Markdown.

**Do I need API keys or subscriptions?**
No. The skills are documents, not software. They work with whatever agent/model
you already use.

**I'm not a "real" developer — is this for me?**
It's made for you. The skills exist so the *agent* follows professional process
(review, tests, changelog) even if you've never run those processes yourself.

© 2026 khti
