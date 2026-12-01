# Food Profile

A lightweight, portable memory of the user's long-term preferences. It is what makes the second conversation faster than the first.

## Where it lives

Default: `food-profile.md` in the working directory (or in a folder the user names). Plain Markdown on purpose — readable by any agent, any model, any editor. Never a proprietary format.

If the user shares order history, delivery screenshots, or diet logs, distill the conclusions into this file.

If the working directory is not writable, keep the profile inline in the conversation and say so: "I'll only remember this for this chat."

## Read

Check for the file before asking questions. If it exists, read it and carry over confirmed goals, restrictions, taste, and history instead of re-asking.

If a field may have changed (goal, city, weight), confirm in one clause rather than re-interviewing.

## Template

```markdown
# Food Profile

Last updated: YYYY-MM-DD

## Basics
- Age range:
- Height / weight (optional):
- City / usual area (neighborhood or landmark, not a street address):
- Schedule and usual meal times:

## Dining mode
- Usually dine in or delivery:
- Usual area for delivery: home / office / other
- Willing walking or travel distance:
- Group size habit: alone / usually 2 / usually a group
- Accepts delivery-only kitchens: yes / no / only when in a hurry

## Goal
- Current goal: fat loss / muscle gain / maintenance / exploration
- Goal history:
- Reason for restrictions (health / religion / taste):

## Restrictions and allergies
- Allergies:
- Avoids:
- Vegetarian / religious limits:

## Taste
- Staple:
- Taste: sour / sweet / salty / spicy (level) / mild
- Preferred formats: soup / stir-fry / grilled / steamed / cold
- Loves: <specific dishes>
- Dislikes: <specific dishes>

## Context
- Usually takeout or home cooking:
- Kitchen and equipment:
- Budget range:
- Usual restaurant types:

## Places
| Venue | Area | Dine-in? | Liked / not | Last visited |
|---|---|---|---|---|
| | | | | |

## History and feedback
| Date | Ate | Where | Feedback | Conclusion |
|---|---|---|---|---|
| 2026-01-01 | Tomato beef rice bowl | Delivery, X Kitchen | Tasty but too oily | Order a less-oily version next time |

## Inferred (to confirm)
-
```

## Write rules

1. **Only record what the user stated or confirmed.** Anything you inferred goes under "Inferred (to confirm)".
2. **Append over overwrite.** Goal and restriction changes are recorded as dated entries, preserving the timeline.
3. **History is a table.** One line per meal; don't rewrite the whole table.
4. **No sensitive medical detail.** No diagnoses, medications, or lab values — only actionable conclusions like "doctor advised limiting sugar".
5. **No weight numbers** unless the user explicitly asks to track them.
6. Update "Last updated" on every write.
7. Past ~100 lines, compress entries older than three months into single-line conclusions and delete the rest.
8. **Location stays coarse.** Record a neighborhood, landmark, or mall — never a street address, building number, or apartment. The Places table stores venue names the user actually mentioned or confirmed, not ones you looked up and guessed about.

## Privacy

- The profile stays in the user's own directory. Do not upload it, do not paste it into third-party services.
- If the user says "don't record this", stop writing immediately and confirm.
- If the user asks to delete it, delete the file after verifying the exact path.

## Relationship to questions

Anything in the profile is not asked again. Anything possibly stale gets a one-clause confirmation, not a fresh interview.

---

## 中文要点

- 档案默认放在工作目录的 `food-profile.md`，纯 Markdown，任何模型都能读。
- 只写用户说过或确认过的事实，推断另起一节标注。
- 追加而非覆盖，历史用表格一行一次。
- 不写具体诊断、用药、检查数值；体重数字需用户明确要求才记。
- **位置只记到片区/地标/商场，绝不记街道门牌和具体住址。**
- **记住常去店与就餐人数习惯**，下次可直接跳过相应提问。
- 用户说"别记"立即停止，要求删除则确认路径后删除。
