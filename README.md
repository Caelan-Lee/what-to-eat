# what-to-eat

A portable agent skill that answers the most repeated question of the day: **what should I eat next?**

It asks whether you're eating out or ordering delivery, how many people are eating, and where you are, then combines that with your goal, taste, restrictions, past orders, and a lightweight food profile to return somewhere you can actually go — or a dish you can actually order — plus two or three alternatives. For delivery it prefers restaurants that also serve dine-in.

Works with Claude Code, ChatGPT / Codex, Gemini CLI, Cursor, DeepSeek Harness, and any other skill-aware agent.

## Why this is portable

- **One format, many platforms.** A `SKILL.md` with YAML frontmatter and a `references/` folder — the Anthropic Agent Skills layout, which Claude Code, Claude.ai, OpenAI Codex/ChatGPT, Gemini CLI, Cursor, and most skill-aware agents can read.
- **No tool dependencies.** The instructions never assume a specific function name. If the host has a structured question widget it is used; otherwise the skill falls back to a numbered list in plain text. Location works the same way: a map tool if present, a one-line question if not, a clearly-labelled dish-and-venue-type answer if neither.
- **No proprietary state.** The user profile is a plain Markdown file, readable and editable everywhere.
- **Bilingual.** English body with Chinese quick-reference blocks, so the same download works for both audiences.
- **Progressive disclosure.** The main file carries the workflow; the five reference files load only when relevant.

## Install

Pick whichever matches your host.

**Claude Code / agents that scan `.claude/skills`**

```bash
git clone https://github.com/Caelan-Lee/what-to-eat.git ~/.claude/skills/what-to-eat
```

**DeepSeek Harness**

```bash
git clone https://github.com/Caelan-Lee/what-to-eat.git ~/.dsh/skills/what-to-eat
```

**OpenAI Codex / AGENTS.md-style hosts**

```bash
git clone https://github.com/Caelan-Lee/what-to-eat.git ~/.agents/skills/what-to-eat
```

**ChatGPT, Claude.ai, Gemini (project or custom GPT)**

Download the repository, then upload `SKILL.md` and the five files in `references/` as project knowledge or attachment. If the host accepts a single file only, upload `SKILL.md` alone — it repeats the essentials inline.

**Anywhere else**

Clone the repo, point the agent at the folder, and tell it: "Read SKILL.md before answering questions about what to eat."

## Update

```bash
cd ~/.claude/skills/what-to-eat && git pull
```

Replace the path with whichever location you installed to.

## Layout

```
what-to-eat/
├── SKILL.md                  # entry point: rules, workflow, output template
├── README.md                 # this file
├── LICENSE                   # MIT
└── references/
    ├── questions.md          # question bank, forced dine-in/delivery split, group size, degraded mode
    ├── nearby.md             # location handling, venue picking, dine-in-vs-delivery-only rules
    ├── nutrition.md          # portion and macro tables, goal logic, boundaries
    ├── decision.md           # hard constraints, scoring, output format
    └── profile.md            # food-profile schema, write rules, privacy
```

## What a session looks like

> **User:** 下一顿吃什么？
>
> **Agent:** 出去吃还是点外卖？几个人？想减脂、增肌、维持，还是就想吃点好的？
>
> **User:** 外卖，两个人，减脂，但今天特别想吃辣的。我在软件园这边。
>
> **Agent:**
> **推荐：酸汤肥牛配杂粮饭（少油版）— 黔香小馆（有堂食，软件园店约 800 米，可配送）**
> 为什么：酸辣口满足 craving，肥牛给足蛋白，杂粮饭顶饱。
> 怎么点：备注少油、汤汁分装，米饭吃 2/3；两人份再加一个凉拌木耳。
> 营养：人均约 550 kcal，蛋白 30 g 左右。
>
> **备选 A（更快）：** 麻辣烫（清汤 + 牛肉 + 豆制品 + 绿叶菜）— 楼下商场店，15 分钟自取
> **备选 B（更贴目标）：** 香辣鸡胸沙拉 + 水煮蛋 ×2 — 轻食店，有堂食
> **备选 C（更想吃）：** 麻辣香锅 — 想吃得爽就这样补救：选清油、多要菜少要丸，当天不再吃油炸

## Design notes

- **Dine-in and delivery are never merged.** They produce different answers — a specific nearby table versus a dish that survives a 30-minute ride — so the first question forces the split.
- **Group size is mandatory.** Portion math, set-meal-versus-shared-dishes, delivery minimums, and whether to book a table all depend on it.
- **Delivery prefers dine-in restaurants.** A venue with real seating has visible turnover, a kitchen built for volume, and a reputation to protect. Delivery-only kitchens are an explicit fallback, always labelled.
- **Never invent a venue.** Restaurant names, ratings, hours, distance, and delivery coverage are facts you either looked up or don't have. The fallback ladder degrades to venue type + distance range, then dish + sourcing hint.
- **Two-round question cap.** Skill catalogs are full of advice that interrogates the user; this one is built around getting to an answer.
- **Hard constraints are vetoes, not scores.** Allergies, dislikes, distance, and delivery range never get traded off against a better macronutrient profile.
- **Satisfaction is a scored dimension.** Nutritionally perfect plans the user abandons in three days score badly on purpose.
- **Ranges, not decimals.** False precision ("537 kcal") is treated as an anti-pattern.
- **Health boundaries are explicit.** No therapeutic diets for pregnancy, diabetes, kidney disease, acute gout, eating disorders, or minors.

## Privacy

`food-profile.md` is written into the user's own working directory and is listed in `.gitignore`, so it never lands in a repository. It stores a neighborhood or landmark at most — never a street address.

## License

MIT. Fork it, translate it, adapt it to your own cuisine.
