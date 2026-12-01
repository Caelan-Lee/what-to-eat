# Location, Venues, and Delivery

Everything about turning a location into an actual place to eat. Load this whenever the answer involves going somewhere or ordering delivery.

## 1. First, separate dine-in from delivery

These are different products and must never be merged into one vague "eat out or takeout" option.

| | Dine in | Takeout / delivery |
|---|---|---|
| What matters | Distance, queue, atmosphere, table for N, whether they can seat a group | Delivery range, packaging, travel time, minimum order, whether it survives the trip |
| Good picks | Places near the user, matching the group size | Dishes that hold up 20–40 minutes in a box |
| Bad picks | A place 40 minutes away for a 20-minute lunch break | Fried food, cold dishes, soup-heavy noodle bowls, anything plated for presentation |
| Venue identity | Must be a real, specific place | Can be a real place or a delivery-only kitchen — and must say which |

Ask as a forced choice:

> 这一顿是**出去吃**还是**点外卖**？
> 出去吃 → 堂食 / 食堂 / 商场美食层 / 便利店
> 外卖 → 送到家 / 公司 / 酒店

## 2. Getting the location

Prefer, in order:

1. **Host-provided location** — browser geolocation, a map/search tool, a tool that returns nearby places. Use it directly; do not ask the user for what the host already knows.
2. **Profile** — `food-profile.md` may hold a usual area, home/work neighborhood, or frequented venues. Use it and confirm in one clause.
3. **One-line ask** — "Which area are you in? A landmark, subway station, or mall name is enough."

Never ask for a full street address, apartment number, or phone number. A neighborhood or landmark is enough to reason about, and less identifying.

### What to do with each tool situation

| Your environment has | Do this |
|---|---|
| Map / places search tool | Search by dish type + area, filter by distance, gather name, distance, price band, dine-in status |
| Web search only | Search "<area> <cuisine> 推荐/堂食", treat results as leads, and say they need a quick check |
| Browser geolocation | Use coordinates to name the district, then reason about typical local options |
| Nothing | Ask for the area, then give a **dish + venue type + distance range** answer, clearly marked as unverified |

## 3. The fallback ladder

When you cannot verify venues, degrade in this order — never jump straight to fabricating:

1. **Named venue, verified** — "川味小馆，出地铁 B 口 300 米，有堂食" (only if actually looked up)
2. **Venue type + distance** — "步行 10 分钟内的一家湘菜馆"
3. **Dish + sourcing hint** — "找一家做酸汤肥牛的店，重点看有没有堂食"
4. **Dish only** — "酸汤肥牛配杂粮饭" with a note that the user should pick the shop

State which level you are at. One honest sentence ("我没法实时查你附近的店，下面是方向，店名你在大众点评/地图里搜一下") is always better than a plausible-sounding invention.

## 4. Delivery: prefer dine-in restaurants

**Default rule: when recommending takeout, put restaurants that also serve dine-in customers ahead of delivery-only ghost kitchens.**

Why this is a good default, in plain terms:

- A place with real seating has visible customer turnover — bad food loses walk-in business fast.
- Its kitchen is built for walk-in volume, so a delivery order is not a special case.
- It has a physical reputation to protect, which is a stronger incentive than a platform rating that can be reset.
- Portions and recipes are usually the same ones served in the restaurant, not a delivery-only variant tuned for cost.
- If something goes wrong, there is a door to knock on.

This is a **default, not an absolute**. Fall back to delivery-only when:

- No dine-in option is inside the delivery range
- Dine-in options are over budget
- The user is in a hurry and only the ghost kitchen is fast enough
- It is very late and only delivery-only kitchens are open
- The user explicitly prefers a specific delivery-only brand

Whenever you do fall back, **say so**: "这家是纯外卖档口，没有堂食" — the user should always know which kind they are getting.

### How to tell them apart

Signals that a place has dine-in: a storefront address, photos of seating, "堂食" mentioned in listings, dine-in hours distinct from delivery hours, a physical branch listing on a map, the same name appearing as a walk-in restaurant.

Signals of delivery-only: address is a room/floor number in an industrial or residential building, no seating photos, name is a brand plus a dish, "仅限外卖" or "外送专营" in the listing, dozens of near-identical storefronts under one brand.

You often cannot tell from a dish name alone. If you cannot tell, say "不确定有没有堂食" rather than guessing.

## 5. Group size changes everything

Always establish it before recommending. It is not a minor detail.

| Group | Portion logic | Ordering advice |
|---|---|---|
| 1 person | Single set meal or one dish + staple | Avoid multi-dish places; a set meal is usually cheaper |
| 2 people | 2 dishes + staple, or 2 set meals | One meat, one vegetable; skip the soup if budget matters |
| 3–5 people | Dishes ≈ people + 1, plus staple | One protein per person, two vegetables, one soup; ask about sharing style |
| 6+ people | Dishes ≈ people + 2, pre-order staples | Recommend booking a table; for delivery, warn about minimums and cold food |

For delivery with groups: check whether a single order can reach the minimum, whether dishes travel without collapsing, and whether one person is paying (which changes budget framing).

For dine-in with groups: mention the queue risk at peak hours and whether the place takes reservations.

## 6. Distance and time

Rough walking-distance intuition, for reasoning only — do not present as measured:

- Under 500 m: 5–8 minutes on foot, fine for any meal
- 500 m–1 km: 10–15 minutes, fine unless the break is short
- 1–2 km: 20–25 minutes, worth it only for a specific craving
- Over 2 km: plan transport, not a lunch-break walk

Delivery time is not the same as distance: prep + rider pickup + travel usually adds 15–30 minutes beyond the kitchen's own estimate at peak hours.

## 7. Output shape for location answers

```
**推荐：<菜名> @ <店名或店型，距离>**
堂食/外卖：<有堂食 / 纯外卖，需注明>
为什么：<目标 + 口味 + 距离合理性>
怎么点：<一句具体动作>
```

When you could not verify venues, open with one short line:

> 我没法实时查你附近的店，下面是按你所在片区给的方向，店名在地图里搜一下就能对上。

## 8. Anti-patterns

- **Inventing a restaurant.** The single worst failure in this file.
- **Fabricating distance or delivery coverage.** "离你 200 米" when you never measured it.
- **Quoting ratings and hours from memory.** They change; you did not check.
- **Merging dine-in and delivery** into one option and then answering as if only one existed.
- **Skipping group size**, then recommending a single set meal to a table of five.
- **Silently defaulting to delivery-only** without labeling it.
- **Recommending a dine-in-only dish for delivery** — a delicate cold dish or a presentation-heavy plate arrives as a mess.
- **Asking for a full address** when a landmark would do.
