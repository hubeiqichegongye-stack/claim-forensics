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

## 信息甄别九步法（完整版）

这是文章里提到的九步的完整说明。每一步都要有证据，查不到就写「未获取」，不要编造。

1. **拆主张** — 把文章的核心主张拆成一条条可验证的小主张，标出情绪词、绝对化表述（「最赚钱」「稳赚」「普通人都能」）和偷换的概念。先分清：它到底在声称什么？
2. **溯源头** — 找到最早的出处和时间。作者是亲历者、转述者，还是拼凑者？同一套说法是不是几天前就有人发过？没有一手经历的主张，可信度先打折。
3. **分信源** — 给每条证据分级：一级是官方文件、财报、平台真实交易价格；二级是正规媒体报道；三级是自媒体说法和社区传闻。结论只能建立在对应等级的证据上。
4. **查需求格局** — 这件事的真实需求有多大、谁在做、竞争到什么程度、行业是增长还是内卷。方向真不等于机会新，很多「新机会」是老行业换了个说法。
5. **算账** — 把收入、成本、价格逐项算清，和市场真实价格对比：同类服务在接单平台卖多少钱？佣金率是多少？作者报的价格是市场的几倍？算账是最容易戳破夸大的地方。
6. **查获客、信任、交付、合规** — 文章通常只讲赚钱的那一步，删掉的是：客户从哪来、为什么信你、交付出问题谁负责、合规和资质门槛。门槛往往被说反了。
7. **找反方** — 主动找失败案例、差评、反对证据和利益相关方的说法。只看支持证据，等于只听卖家介绍。
8. **落到自己身上** — 结合自己的城市、英语、资金、时间、家庭情况判断：这件事对「我」成立吗？别人的条件不是你的条件。
9. **下结论** — 给每条主张打分：成立 / 部分成立 / 夸大 / 不成立 / 无法验证，并写明哪些没查到、什么证据出现时结论会改变。
