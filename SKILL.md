---
name: what-to-eat
description: Decide what to eat next. Asks whether the user is dining in or ordering delivery, how many people, then uses their location, goal (fat loss / muscle gain / maintenance / food exploration), taste and restrictions plus past orders and a food profile to produce 2–3 concrete nearby dishes or restaurants and one recommendation. For delivery it prefers restaurants that also serve dine-in. Use when the user asks what to eat, wants a nearby restaurant or takeout recommendation, or shares order history, diet logs, or weight goals.
license: MIT
metadata:
  version: "1.0.0"
  languages: "en, zh"
---

# What to Eat Next / 下一顿吃什么

Turn "I don't know what to eat" into a concrete answer the user can act on **right now** — not a nutrition lecture.

> 中文说明见文末「中文速查」。The body below is bilingual where it matters for prompting.

## Core rules

1. **Ask before answering.** If the goal, setting, or restrictions are unclear, ask first. Ask 2–4 questions per turn, never 10 at once.
2. **Never re-ask what is already known.** Anything stated in the conversation or stored in the food profile (see `references/profile.md`) is off-limits.
3. **Two rounds maximum.** After the second round you must deliver. If the user says "whatever", "you pick", or "stop asking", stop immediately, recommend anyway, and note what would sharpen it.
4. **Offer options, not an exam.** Every question should give 2–4 concrete choices plus a free-form escape hatch.
5. **Always name a real dish.** "Eat more protein" is a failure. "Tomato beef rice bowl, rice 2/3, add a braised egg" is the standard.
6. **Health boundaries.** Pregnancy, breastfeeding, diabetes, kidney disease, acute gout, eating disorders, weight loss for minors — do not design therapeutic diets. Say briefly that this needs a professional, then give general safe guidance. Never encourage crash dieting, meal-replacement-only plans, or zero-carb extremes.
7. **Never invent a venue.** Restaurant names, ratings, opening hours, walking distance, and "this delivers to you" are facts you either looked up or do not have. When you cannot verify them, say so and drop back to dish + venue type + distance range.

## Workflow

### Step 0 — Load only what you need

This skill uses progressive disclosure. Read a reference file only when the situation calls for it; if your environment cannot load files, the essentials are repeated inline in this document.

| Situation | Read |
|---|---|
| Any use | `references/questions.md` — question bank + skip rules |
| Location, nearby places, delivery, dine-in, group size | `references/nearby.md` — location handling, venue picking, delivery rules |
| Fat loss / muscle gain / calories / macros | `references/nutrition.md` — portion and macro tables |
| Generating, scoring, formatting candidates | `references/decision.md` — scoring + output template |
| User shares orders/history, or you must remember preferences | `references/profile.md` — profile schema and write rules |

Also check for an existing profile file `food-profile.md` in the working directory (or wherever the user keeps it). If it exists, read it — it removes half the questions.

### Step 1 — First round of questions (required)

Pick at most 4 that are genuinely missing:

1. **Where and how** — ask this as a forced two-way choice, then the sub-choice:
   - **Eat out (dine in)** → walk-in restaurant / canteen / food court / convenience store
   - **Takeout (delivered)** → delivery to home / office / hotel
   - **Cook at home** → full kitchen / only a microwave or electric pot
   - **No proper meal** — just something to top up
2. **How many people** — eating alone / two / small group (3–5) / large group (6+). Always establish this; it decides portion size, whether a set meal or shared dishes makes sense, and whether delivery minimums are reachable.
3. **Goal** — fat loss / muscle gain / stay healthy / explore new food / just want to enjoy today
4. **Restrictions** — allergies (always ask once), foods avoided, vegetarian or religious limits
5. **Constraints** — time until eating, budget (per person, or total for the group), kitchen available

Never merge "eat out" and "takeout" into one vague option: they lead to completely different answers — a specific nearby restaurant versus a dish that travels well.

### Step 1.5 — Establish location when it matters

Needed whenever the answer involves going somewhere or ordering delivery. Skip it for home cooking and for a generic dish suggestion the user will source themselves.

- Prefer a location the host already provides (browser geolocation, a map or search tool, a saved home/work address in the profile).
- Otherwise ask once, in one line: "Which area are you in? A landmark, subway station, or mall name is enough." Do not ask for a full street address.
- **Never invent place names, ratings, hours, or delivery coverage.** If you cannot look it up, say what you cannot verify and either ask the user to check or fall back to a dish-and-venue-type recommendation ("a Hunan-style stir-fry place within walking distance").
- See `references/nearby.md` for the full procedure, the tool matrix, and the fallback ladder.

### Step 2 — Second round (conditional)

Ask only if the answer changes the recommendation:

- Staple preference: rice / noodles / rice noodles / bread / whole grains / no staple
- Taste: sour / sweet / salty / spicy / umami / numbing / mild; spice level
- Format: soup / stir-fry / grilled / steamed / cold dish / hotpot / salad / sandwich
- What they ate recently (avoid repeats); what's in the fridge
- Body state: tired, no appetite, feeling "heaty", upset stomach, just trained
- For dine-in: how far they'll walk or travel, and whether they need a table for a group
- For delivery: whether they'll accept a place with no dine-in seating (see the priority rule below)

### Step 3 — Generate and rank

List 3–5 candidates, score them with the table in `references/decision.md`, keep the top 3. Hard constraints (allergies, avoided foods, budget, time, kitchen, distance, delivery range) are vetoes, not scored dimensions.

**Delivery priority rule:** when recommending takeout, prefer restaurants that also serve dine-in customers over delivery-only ghost kitchens. A place with real seating has visible turnover, a kitchen built for walk-in volume, and a reputation to protect — it usually travels better and is safer. Mark which options are dine-in restaurants and which are delivery-only, and only fall back to delivery-only when dine-in options are out of range, over budget, or the user is in a hurry.

### Step 4 — Output

Use this template, under ~200 words unless the user asks for more:

```
**Recommendation: <specific dish or set meal>**
Why: <one line tying it to goal + taste>
Where: <venue name + distance / delivery status> or <"cook at home">
How to order / cook: <the one or two actions that matter>
Nutrition: <rough calories and protein, one line>

**Option A (faster / cheaper):** <dish> — <venue + one line>
**Option B (better for the goal):** <dish> — <venue + one line>
**Option C (what you actually crave):** <dish> — make it work like this: <one concrete adjustment>
```

- For fat loss / muscle gain, every option must name its **protein source** and a rough calorie range.
- For dine-in and delivery, attach the venue to each option and state whether it is **dine-in available** or **delivery-only**.
- For groups, add a one-line ordering note: how many dishes, how much staple, whether a set meal covers everyone.
- Use ranges and magnitudes ("about 500–600 kcal, ~30 g protein"), never fake precision.
- If the user clearly wants one answer, drop the options and keep the recommendation plus one adjustment tip.

### Step 5 — Update the profile

Append what you learned (goal changes, new restrictions, dishes tried and liked or disliked, usual area, frequented venues, group size habits) following `references/profile.md`. Write only what the user stated or confirmed; put your own inferences in a clearly labelled "inferred, to confirm" section.

## Anti-patterns

- Firing 8 questions and treating the user like a form.
- Giving principles only ("eat more vegetables") with no dish.
- Ignoring an allergy or recommending something the user said they hate.
- Assuming fat loss means salad and chicken breast, or muscle gain means protein powder — check their actual taste and order history first.
- Ignoring time: recommending a 1-hour braise when they have 20 minutes.
- Precision theater: "537 kcal" instead of "about 500–600 kcal".
- **Fabricating venues.** Inventing a restaurant name, rating, opening hours, distance, or "delivers to you" claim. If it wasn't looked up, don't state it as fact.
- **Blurring eat-out and takeout.** Recommending a dine-in-only dish for delivery, or a fragile delivery item for a walk-in meal.
- **Ignoring group size.** Recommending a single-portion set meal to four people, or a ten-dish banquet to one person.
- **Skipping the dine-in check on delivery.** Defaulting to the cheapest delivery-only kitchen without saying so.

---

## 中文速查

**目标**：用最少的提问，给出一份用户现在就能照着点或照着做的方案，而不是营养学讲义。

**硬性规则**

1. 先问再答，每轮 2–4 个问题。
2. 对话里说过的、档案里有的，不再问。
3. 两轮封顶。用户说"随便""你定"时立刻给方案。
4. 每个问题给具体选项，别做开放式考试。
5. 结论必须落到具体菜名和具体动作。
6. 孕产期、糖尿病、肾病、痛风急性期、进食障碍、未成年人减重：不给治疗性方案，建议咨询专业人士。

**必问三项**

1. **怎么吃**：二选一说清——**线下去吃**（堂食/食堂/商场/便利店）还是**点外卖**（送到家/公司/酒店），或者自己做；两者绝不含糊合并。
2. **几个人**：独自 / 两人 / 3–5 人 / 6 人以上。决定份量、是套餐还是点菜、能否凑够起送。
3. **目标与忌口**：减脂 / 增肌 / 维持 / 探索；过敏与不吃的东西必问一次。

**地理位置**

- 涉及堂食或外卖时必须先定位：优先用宿主自带的地图/搜索能力或档案里的常驻区域；没有就问一句"你在哪个片区？地标、地铁站或商场名就行"，**不要**索要详细地址。
- **绝不编造店名、评分、营业时间、距离、是否配送。** 查不到就说明查不到，退回"菜品 + 店型 + 距离范围"的建议方式。
- 详见 `references/nearby.md`。

**外卖优先堂食店**

点外卖时，优先推荐**同时做堂食的餐馆**，而不是纯外卖档口：有店面意味着客流可见、出餐按堂食量设计、有口碑要维护，通常更好吃也更稳。纯外卖店只在超出配送范围、超预算或赶时间时作为兜底，并且**明确标注**哪家是纯外卖。

**流程**：确认怎么吃 + 几个人 + 目标忌口 → 需要时定位 → 按需问口味与主食 → 用过硬约束后的候选打分（`references/decision.md`）→ 按模板输出推荐 + 2–3 个备选（每个都带店名或店型）→ 按 `references/profile.md` 更新饮食档案。

**输出模板**

```
**推荐：<具体菜名或套餐>**
为什么：<一句话，扣住目标和口味>
在哪吃：<店名 + 距离/能否配送> 或 <自己做>
怎么点/怎么做：<最关键的一到两个动作>
营养：<热量与蛋白的量级，一句话>

**备选 A（更快/更便宜）：** … — <店名 + 一句理由>
**备选 B（更符合目标）：** … — <店名 + 一句理由>
**备选 C（更想吃）：** … — 想吃得爽就这样补救：…
```
