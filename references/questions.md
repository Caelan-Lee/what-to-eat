# Question Bank

Default material for asking. **A question is only worth asking if it changes the recommendation.**

Ask in the user's own language. The English and Chinese option sets below are equivalent.

## Rhythm

- 2–4 questions per turn. Use multi-select for "pick all that apply".
- Round one covers only: setting + goal + hard constraints (allergies / time / budget). Without these three, the answer cannot be executed.
- Round two covers what changes the candidate list: staple, taste, format, what they ate recently.
- Hard stop after two rounds.

## Round one: how, who, and what goal

**Q1 Are you eating out or ordering in?** (forced two-way, then a sub-choice — never merge these)

Eat out (dine in):
- Walk-in restaurant, eat there
- Canteen / food court / mall dining floor
- Convenience store or deli, eaten on the spot

Takeout (delivered):
- Delivered to home
- Delivered to the office
- Delivered to a hotel / temporary address

Neither:
- Cooking at home (full kitchen)
- Home, but only a microwave / electric pot
- No proper meal, just need something to top up

**Q2 How many people?** (single choice — always ask)
- Just me
- Two of us
- 3–5 people
- 6 or more

This decides portion size, whether to order a set meal or shared dishes, whether delivery minimums are reachable, and whether the place needs a reservation.

**Q3 What should this meal do for you?** (single choice)
- Fat loss (watching weight)
- Muscle gain (post-training protein)
- Stay healthy, eat reasonably
- Explore — want something I haven't tried
- Just want to enjoy it, no rules today

**Q4 Anything you can't eat?** (multi-select + free text)
- None
- Allergy (peanut / tree nut / seafood / dairy / egg / gluten / other)
- Can't do spicy
- No offal / fatty meat / cilantro / scallion and garlic
- Vegetarian (lacto-ovo / vegan)
- Religious or medical restriction

**Q5 Hard constraints** (only ask what's missing)
- Time: 15 min / 30 min / 1 hour / no rush
- Budget: per person under 20 / 20–50 / 50–100 / unlimited (local currency); for groups, also whether it's one bill
- Kitchen available (home cooking only)

### The location question

Ask only when the answer involves going somewhere or ordering delivery, and only when the host cannot already tell you.

> 你在哪个片区？地标、地铁站或商场名就行。

Do not ask for a street address. Do not ask if a map tool, geolocation, or the profile already answers it. Full procedure in `nearby.md`.

### The dine-in check for delivery

When the user chooses delivery, you may ask one optional question:

> 介意纯外卖店吗？我默认优先推荐有堂食的店。

Default assumption if unanswered: prefer dine-in restaurants. Never silently hand back a delivery-only kitchen as if it were equivalent.

## Round two: taste and format

**Staple**: rice / noodles (soup or dry) / rice noodles / steamed buns / whole grains / bread or sandwich / no staple / anything

**Taste** (multi-select): sour / sweet / salty-savory / spicy / numbing / sauce-glazed / mild / rich broth
**Spice level**: none / mild / medium / extra hot

**Format**: soupy / stir-fried / grilled / steamed / cold dish / hotpot / salad / wrap or sandwich / stew

**Context**: just trained / exhausted today / no appetite / upset stomach / feeling "heaty" / cold day, want something hot / hot day, want something cold / ate too much last night

**Deduplication**: "What did you eat in the last three days?" or "What was your last meal?"

**Dine-in only**: how far are you willing to walk or travel, and do you need a table for the group
**Delivery only**: is there a dish or cuisine you'd avoid because it doesn't travel well

## When not to ask

- The first message already states how, how many, and what goal → skip to round two or straight to the recommendation.
- The user says "whatever", "you decide", "stop asking", "just tell me" → stop asking. Assume maintenance + nearby + medium taste + one person, deliver, and note what they could add.
- The profile file (see `profile.md`) already answers it → confirm in one clause ("still cutting, right?") instead of re-asking.
- The answer cannot change any candidate → don't ask.

## Anti-patterns

- Ten questions at once.
- All open-ended, no options offered.
- Demanding precise gram counts the user almost certainly doesn't know.
- Re-confirming restrictions they already stated.
- Long formal pleasantries that slow everything down.
- **A vague "where are you eating?" option list** that lumps dine-in and delivery together, then answering as though only one existed.
- **Forgetting to ask how many people**, then recommending a single set meal to a table of five.
- **Asking for a full address** when a landmark would do.
- **Skipping location entirely** while confidently naming a restaurant.

## If your environment has a structured question tool

Claude's `ask_user_question`-style tool, ChatGPT's form widgets, or any UI picker: use it, one screen per round, with options pre-filled from this file.

## If it does not

Write the questions as a numbered list of at most four, and add: "Reply 1/2/3, or just say 'you pick'." Never silently guess when a one-line question would fix it.

## If your environment has no location access

Ask for the area in one line, then follow the fallback ladder in `nearby.md` — venue type + distance range, or dish + sourcing hint. Never fill the gap with an invented restaurant.

---

## 中文要点

- 每轮 2–4 个问题，两轮封顶。
- **第一轮必问三件事**：怎么吃（**线下去吃**还是**点外卖**，二选一必须说清）、几个人、目标与忌口。
- 涉及堂食或外卖时先定位：优先用宿主的地图/定位能力或档案里的常驻片区，否则问一句"你在哪个片区？地标/地铁站/商场名就行"，**不要**要详细地址。
- 外卖默认优先有堂食的店，除非用户说无所谓或客观条件不允许；用了纯外卖店要**明确标注**。
- 第二轮只问会改变候选的：主食、口味、形态、最近吃过什么。
- 用户说"随便""你定"就停止提问直接给方案。
- 没有结构化提问工具时，写成编号清单，并允许用户回"你定"。
- 没有任何定位能力时，给"菜品 + 店型 + 距离范围"，**绝不编造店名**。
