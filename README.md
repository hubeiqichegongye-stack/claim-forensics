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

## 不装 skill 也能用 / No-install usage

不想安装的话，把下面这段复制发给你的 AI 助手（豆包、Kimi、ChatGPT、Claude 等都可以），再把要核查的文章或主张发给它，它会照着九步执行：

> 请用「信息甄别九步法」帮我核查下面这篇文章/主张，一步都不要跳：1. 拆主张：把核心主张拆成可验证的小主张，标出情绪词和绝对化表述；2. 溯源头：找到最早出处，判断是亲历、转述还是拼凑；3. 分信源：官方/财报/平台真实交易价为一级，媒体报道为二级，自媒体说法为三级，每条结论标注信源等级；4. 查需求格局：这件事的真实需求、竞争格局和已有玩家；5. 算账：把收入、成本、价格逐项算清，和市场真实价格对比；6. 查获客、信任、交付、合规：文章没说的硬骨头在哪；7. 找反方：主动找失败案例和反对证据；8. 落到我身上：结合我的情况（城市、英语、资金、时间）判断适不适合我；9. 下结论：给每条主张打分（成立/部分成立/夸大/不成立/无法验证），说明哪些没查到、不要编造。

If you don't want to install the skill, copy the prompt above to any AI assistant together with the article or claim you want checked.
