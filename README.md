# claim-forensics / 信息甄别与主张核查

A portable Agent Skill that teaches any AI agent to verify, debunk and
score claims in articles, viral posts, business opportunities, product
pitches and money-making schemes, then turn the findings into a
decision, a low-cost validation experiment, or a publishable analysis.

一个可移植的 Agent Skill：让任何 AI agent 学会核查文章、爆款帖、
赚钱机会和产品宣传里的主张，逐条打分，并落到决策、最小验证实验
或可发布稿。

Born from a real investigation on 2026-12-31, where a viral post
claiming "the most profitable and stable overseas business for ordinary
young people in the next ten years" was traced to an earlier
same-source text, priced against live marketplace listings, and scored
claim by claim. Verdict: direction real, industry old, prices
inflated, barriers stated backwards.

## Install

A skill is just this folder. Put it where your agent looks for skills:

| Agent | Personal install | Project install |
|-------|------------------|-----------------|
| Claude Code | `~/.claude/skills/claim-forensics/` | `.claude/skills/claim-forensics/` |
| Codex | `~/.agents/skills/claim-forensics/` | `.agents/skills/claim-forensics/` |
| Cursor | `~/.agents/skills/` or `~/.cursor/skills/` | `.agents/skills/` or `.cursor/skills/` |
| Gemini CLI | `~/.agents/skills/` or `~/.gemini/skills/` | `.agents/skills/` or `.gemini/skills/` |
| Muse | `~/.agents/skills/` or `~/.copilot/skills/` | `.agents/skills/` |
| OpenClaw and other Agent Skills compatible agents | your agent's skills directory | project skills directory |

Example:

```bash
mkdir -p ~/.agents/skills
cp -R claim-forensics ~/.agents/skills/
mkdir -p ~/.claude/skills
cp -R claim-forensics ~/.claude/skills/
```

For claude.ai, upload the zip of this folder (the folder itself, with
`SKILL.md` inside it, folder name matching the `name` field).

No skills support in your agent? Paste the body of `SKILL.md` into the
system prompt or project instructions. It is self-contained.

## Use

Just hand your agent a link, screenshot or claim and ask:

- "这个说法是真的吗？帮我核查一下"
- "Is this business opportunity real or a scam? Investigate with sources"
- "拆一下这篇文章，逐条打分"
- "能不能做？落到我身上（我在深圳，英文四级）给个判断和验证实验"

The description in `SKILL.md` is written so compatible agents trigger
this skill automatically for such requests. You can also invoke it by
name where your agent supports that, for example `/claim-forensics`.

## Contents

- `SKILL.md` — the method: nine steps from claim decomposition to
  verdict, red and green flags, depth tiers.
- `references/scoring-rubric.md` — 0 to 10 scoring and confidence labels.
- `references/search-playbook.md` — query patterns for provenance,
  market prices, job-post evidence and counter-cases.
- `assets/report-template.md` — fill-in report structure.

## License

MIT. Use it, share it, improve it. Attribution appreciated, not required.
