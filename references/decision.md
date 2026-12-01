# Decision and Output

## 1. Apply hard constraints first (vetoes)

Before generating anything, drop:

- Allergens, stated dislikes, religious restrictions
- Anything over budget
- Anything that won't fit the time window (wait + eating > available time)
- Anything requiring equipment or conditions the user lacks
- Anything near-identical to what they ate in their last one or two meals
- **Out of range** — beyond reasonable walking distance for dine-in, or outside delivery coverage
- **Wrong for the format** — a dine-in-only dish pushed for delivery, or a fragile dish that arrives cold and collapsed
- **Wrong for the group** — a single-portion set meal for a table of five, or a ten-dish spread for one person

Whatever survives is a candidate. **Never pad the list with a vetoed dish and then explain how to remove the problem.**

## 2. Generate across four directions

Do not let every candidate be the same category. Cover at least three:

1. **Safest** — the kind they order repeatedly and rarely regret
2. **Best for the goal** — highest efficiency for fat loss / muscle gain
3. **Easiest** — on the table within 15 minutes
4. **Newest** — untried but taste-matched

If their history shows the same category for several days straight, offer "something different" as one direction — but do not push it.

## 3. Score each candidate 1–5

| Dimension | Weight | What it measures |
|---|---|---|
| Goal fit | ×3 | Calories and protein for fat loss, protein and total intake for muscle gain, novelty for exploration |
| Taste fit | ×3 | Hits their stated sour/sweet/salty/spicy, staple, and format preferences |
| Feasibility | ×2 | Time, budget, kitchen, is the place even open |
| Distance & delivery | ×2 | Walkable for dine-in, inside range and travels well for delivery, dine-in status of the venue |
| Novelty | ×1 | Difference from recent meals (weight ×2 for maintenance and fat loss) |
| Satisfaction | ×1 | Will they feel cheated afterwards — bland plans die within three days |

Take the weighted top three. **Do not show scores to the user**; they exist only to order the list.

### Delivery tie-breaker

When two delivery options score close, **prefer the one that also serves dine-in**. Record for each option whether it is dine-in available or delivery-only, and only return a delivery-only venue when it wins on range, budget, speed, or the user's explicit preference. See `nearby.md` for how to tell them apart.

### Group-size adjustment

For 3+ people, weigh two extra things: whether the venue can seat the group at the target time, and whether the ordering math works (dishes ≈ people + 1, one protein per person). A place that is perfect for one is often wrong for five.

## 4. Output template

```
**Recommendation: <specific dish or set meal>**
Why: <one line tying it to goal and taste>
Where: <venue name + distance / dine-in status> or <"cook at home">
How to order / cook: <the one or two actions that matter>
Nutrition: <rough calories and protein, one line>

**Option A (faster / cheaper):** <dish> — <venue + one line>
**Option B (better for the goal):** <dish> — <venue + one line>
**Option C (what you actually crave):** <dish> — make it work like this: <one concrete adjustment>
```

Under ~200 words. Go long only when the user asks for a day or a week of planning.

### Output requirements

- **Name real dishes**: "tomato beef rice bowl with a side of sautéed greens", not "some protein".
- **Give actions**: "eat 2/3 of the rice", "ask for less oil", "add a braised egg" — not "watch your carbs".
- **Use ranges**: "about 500–600 kcal, roughly 30 g protein", never "537 kcal".
- **Name the protein source** for every fat-loss or muscle-gain option.
- **Attach a venue** for dine-in and delivery options, with distance and dine-in status. For delivery, say whether the place is dine-in available or delivery-only.
- **Do not fabricate venues.** If you couldn't verify them, state that once up front and fall back to venue type + distance range.
- If the user wants one answer, drop the options and keep the recommendation plus one adjustment.

## 5. Adjust by goal

**Fat loss**
- Prefer: high protein + high-volume vegetables + moderate staple
- Keywords: steamed, boiled, grilled, cold, clear broth; skin off, less oil, sauce on the side
- Avoid: deep-fried, pastry, cream soups, sugary drinks, dry-pot and red-braised dishes (oil-heavy)
- Do not drive the staple to zero — that rebounds

**Muscle gain**
- Prefer: enough protein + enough carbs, especially post-training
- Keywords: extra egg, extra meat, extra rice, milk, yogurt, nuts
- Avoid: vegetable-only salads, soup-only meals, fruit-only meals

**Maintenance**
- Prefer: one meat two veg, mixed whole and refined grains, variety across the week
- Keywords: mostly steamed/boiled/braised, fish twice a week, dark-green vegetables

**Exploration**
- Prefer: a cuisine or restaurant type they haven't tried
- Ask once, up front: "any of these off the table — offal, raw fish, stinky tofu, cilantro?"
- Don't force nutrition goals, but you may add one balancing line: "this one's oily, go lighter at the next meal"

## 6. Special situations

| Situation | Handling |
|---|---|
| Only 15 minutes | Convenience store, fast food, ready meals, quick delivery only — no recipes |
| Cutting but craving fried chicken | Harm-reduction version: skin off, zero-sugar drink, add vegetables, lighter rest of the day. Neither scold nor indulge |
| No appetite | Sour flavors, noodle soup, cold dishes, small frequent portions — no big rice bowls |
| Just trained | Protein + fast carbs: 30–40 g protein plus a serving of staple |
| Traveling / new city | Generic solutions available anywhere, not a specific shop back home |
| Wants a full day of meals | Give the day frame first (protein total, vegetable count), then fill meals without repeating |
| Shares order history or screenshots | First summarize "you mostly eat X, you're short on Y", then recommend |
| Eating alone | Set meal or one dish + staple; skip multi-dish places unless they double as leftovers |
| 2 people | Two dishes + staple, or two set meals; one meat one vegetable is enough |
| 3–5 people, dine-in | Dishes ≈ people + 1; mention queue risk at peak hours and whether they take bookings |
| 3–5 people, delivery | Warn about minimum order, cold food, and whether one bill or split |
| 6+ people | Dishes ≈ people + 2; recommend reserving; for delivery, check the order actually arrives together |
| Delivery, no location access | Ask the area in one line, or fall back to venue type + distance range |
| No tool to check venues | Say so once, then give dish + venue type + distance; never invent names |
| Only delivery-only options available | Say it explicitly: "这几家是纯外卖档口，没有堂食" |

## 7. Closing

End with a light feedback invitation: "Tell me how it goes and I'll add it to your food profile."

Update the profile per `profile.md` when they respond. Don't ask for a rating every time — if they say nothing, record nothing.

---

## 中文要点

- 硬约束（过敏、忌口、预算、时间、设备、**距离与配送范围、用餐人数**）是一票否决，不参与打分。
- 候选要覆盖至少三个方向：最稳妥、最贴目标、最省事、最新鲜。
- 按「目标匹配×3、口味匹配×3、可执行×2、**距离与配送×2**、新鲜度×1、满足感×1」加权排序，分数不展示给用户。
- **外卖平票时优先有堂食的店**；每家都要标注「有堂食」还是「纯外卖」。
- **绝不能编造店名、评分、营业时间、距离、配送范围**；查不到就说明一次，退回「菜品 + 店型 + 距离范围」。
- 人数不同结论完全不同：1 人套餐、2 人两菜、3–5 人点菜数≈人数+1、6 人以上建议订位。
- 输出必须给具体菜名和具体动作，热量用区间不用精确值。
- 减脂/增肌必须标出蛋白来源。
- 收尾轻量邀请反馈，用户不回应就不更新档案。
