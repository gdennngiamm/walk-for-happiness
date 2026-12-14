# Food digest — run spec

What it is: cheap food worth going out of your way for, in Kuala Lumpur and nearby Selangor, with a lean towards the exotic, the undiscovered, hawker stalls and food trucks.
Cadence: weekly, Saturdays 09:00 Asia/Kuala_Lumpur, 60-minute window.

His brief, 15 Dec 2026: "find food that matches these kind of vibes please, good ratings 4.3+ and is cheap, and like for the specific food it is, it is like cheaper than average that you think. I don't mind unique food and exotic food, I kinda want this list to add exotic food, but also like undiscovered food. I guess tiktok usually shows cheap food deals, the foods with food trucks or undiscovered ones etc."

## 1. What it looks for, and the bar

Food places in KL or nearby Selangor that are cheap **for what they are**, with a preference for:
- Exotic and unusual cuisines, the ones you cannot get on every street.
- Undiscovered and new places, hawker stalls, food trucks, market stalls.
- Deals that surface on TikTok before anywhere else.
- **Underrepresented cuisines.** The kitchens KL has only a handful of: Uyghur, Afghan, Sudanese, Ethiopian, Burmese, Georgian, Uzbek, Iranian, Nepali, Sri Lankan, Bangladeshi, West African, Levantine, Central Asian, Latin American beyond Mexican, and regional Chinese that is not Cantonese. A cuisine counts as underrepresented when KL has only a few places serving it, so the run keeps hunting new ones rather than settling into the same names it has already found. This sweep exists because he reacted to the Mero Nepal find with "find like these but for other cuisine please" (15 Dec 2026), so it is a standing category, not a lucky hit. Same bar as everything else: 4.3 or better, cheap for what it is against a named comparator, open, and worth the trip.
- **Food plus an activity, value for money.** His category, seeded on 15 Dec 2026 with ATO Gaming Cafe in TTDI: "you get a lot of value for your money, you get food and also gaming or like an activity", then narrowed the same night with "any more like this but not ps5 please". **Non-console first:** board game cafes, tabletop and card games, karaoke with food, bowling, darts, arcades with a kitchen, and anything else where one spend covers eating and doing. Consoles are one variant, not the default. The bar is value rather than raw cheapness: one spend buys both, and the record says what you get for the price and how long it fills. The rating bar still applies.

The bar, all three required:

1. **Rating 4.3 or better on Google**, with enough reviews to mean something. Record the rating, the review count and the date checked.
2. **Cheap for its kind, not cheap overall.** Compare against the typical price of the same dish or the same cuisine in KL, not against a flat ringgit number.
   - A RM12 bowl of something that normally costs RM25 is a hit.
   - A RM6 plate of something that normally costs RM5 is not.
   - The record must name the comparator: the dish, its price here, the price elsewhere or the typical band, and where both numbers came from.
3. **Reachable and open.** Transit station plus walking minutes, and the listing must not be marked permanently closed.

## 2. Where it looks

- **TikTok**, explicitly: public post pages for cheap-food and food-truck accounts (an RM10-a-meal KL account, market and food-truck posts). Its in-site search does not render for us, so go through search results and public post pages.
- **KL Foodie and Eat Drink KL**: the two that tend to break new places first. Use them to find a place early, then verify it.
- **Xiaohongshu**: surfaces cheap eats weeks before the English blogs do, and is the strongest signal for the exotic and undiscovered end. Best route into the underrepresented cuisines.
- **Google Maps itself**, sorted by newest with a 4.3 filter: catches places nobody has written up yet, and gives the rating and closure status in the same view.
- **foodpanda and Grab listings**: the current-price source when a place delivers.
- Google search, for the cuisine sweep and for anything the above do not cover.
- Hawker centres, food-truck parks and night markets, which rarely have their own site.
- **Instagram stays a manual check**, not an automated one: its search does not load for us even signed in.

## 3. How it verifies

Order matters. Do these in this order.

1. **Closure status first, and only from Google Maps or the venue's own page.** Before rating, before price, before anything else: open the place's Google Maps listing and read `business_status`. A place marked permanently or temporarily closed is dropped however good the review was. Never take closure status from a blog, a directory or a listing aggregator: they keep dead venues trading for months, and he caught exactly that on 15 Dec 2026, when the ATO branch at Plaza Low Yat was permanently closed while aggregator listings still showed it open. Three of the best-fitting candidates in the first run were permanently closed, so this is the check that saves the most wasted work.
2. **Rating and review count** from the same listing, on the day.
3. **Price**, first choice: the venue's own menu, or its delivery listing on foodpanda or Grab, read today.
4. **Price, dated second-best, allowed as a standing rule rather than a fallback.** When no current menu price exists, a price from a recent TikTok post, a review, or a photographed menu board is acceptable, but only when the record names the source and the date of that source. This is what keeps hawker stalls, night-market stalls and food trucks, the places he actually asked for, from being excluded for being unverifiable.
5. **Say which is which.** Every entry in the digest says whether its price was confirmed today or is a dated price, and names the source when it is dated. Google's crowd-reported range ("RM 1–20 per person, reported by 12 people") is labelled as crowd-reported.
6. **The comparator** price, from a second place of the same cuisine or the same dish, fetched in the same run. This requirement does not relax: it is what stops cheap drifting into cheap overall.
7. `last_verified` on every record.

## 4. Dedupe and the record of what was sent

Read `cheap-food.json` from the repo before searching. Skip anything in `sent`.

- Rejected candidates go into `considered_and_dropped` with the reason: rating below 4.3, closed, or price not cheap for its kind.
- Candidates that clear the rating but lack a price go into `held`, not into `considered_and_dropped`. They are re-checked by the next run under the dated-price rule, and only dropped once a price is found and fails, or two runs fail to price them.

## 5. Format

Cluster first, same as the other two digests: name the pocket by area or station and say what the walk between stops is. Each entry: name, cuisine and the dish to order, the price and what it is being compared against, rating with review count, transit plus walking minutes, and the source link. Say which entries are the off-pattern ones.

## 6. What it writes back

- `cheap-food.json`: upsert by `id` with `cuisine`, `dish`, `price_now`, `comparator`, `rating`, `reviews`, `cluster`, `transit`, `source_url`, `discovered_via`, `last_verified`; append to `sent` and `considered_and_dropped`.
- `digests/food-YYYY-MM-DD.md`: the digest as sent.
- The **food** Maps list, **"🍜 KL Cheap Eats"** (https://maps.app.goo.gl/px68MoPftirvRc1u9), separate from the walk list. Every food place the digest sends becomes a pin there, plus any older record still marked `maps.in_list` false. Never put food finds into the walk list, and never create a second list of either kind.
- The report says how many pins the run added to which list, names any place it could not place, and says so plainly if the Maps step failed. A digest is never sent with the Maps step quietly skipped.

Commit straight to `main` through the GitHub file editor.

## 7. When nothing clears the bar

Say so plainly, name what failed and why, and give the count of candidates checked. A run that verifies ten places and passes one is a good run, and the report says exactly that.
