# Food digest — run spec

What it is: cheap food worth going out of your way for, in Kuala Lumpur and nearby Selangor, with a lean towards the exotic, the undiscovered, hawker stalls and food trucks.
Cadence: weekly, Saturdays 09:00 Asia/Kuala_Lumpur, 60-minute window.

His brief, 15 Dec 2026: "find food that matches these kind of vibes please, good ratings 4.3+ and is cheap, and like for the specific food it is, it is like cheaper than average that you think. I don't mind unique food and exotic food, I kinda want this list to add exotic food, but also like undiscovered food. I guess tiktok usually shows cheap food deals, the foods with food trucks or undiscovered ones etc."

## 1. What it looks for, and the bar

Food places in KL or nearby Selangor that are cheap **for what they are**, with a preference for:
- Exotic and unusual cuisines, the ones you cannot get on every street.
- Undiscovered and new places, hawker stalls, food trucks, market stalls.
- Deals that surface on TikTok before anywhere else.

The bar, all three required:

1. **Rating 4.3 or better on Google**, with enough reviews to mean something. Record the rating, the review count and the date checked.
2. **Cheap for its kind, not cheap overall.** Compare against the typical price of the same dish or the same cuisine in KL, not against a flat ringgit number.
   - A RM12 bowl of something that normally costs RM25 is a hit.
   - A RM6 plate of something that normally costs RM5 is not.
   - The record must name the comparator: the dish, its price here, the price elsewhere or the typical band, and where both numbers came from.
3. **Reachable and open.** Transit station plus walking minutes, and the listing must not be marked permanently closed.

## 2. Where it looks

- TikTok, explicitly: public post pages for cheap-food and food-truck accounts (an RM10-a-meal KL account, market and food-truck posts). Its in-site search does not render for us, so go through search results and public post pages.
- Google search and Google Maps, for the cuisine sweep and for ratings.
- Delivery listings (foodpanda, Grab) for current menu prices, and the place's own menu page or socials where they exist.
- Hawker centres, food-truck parks and night markets, which rarely have their own site.

## 3. How it verifies

- Rating and review count from the place's Google Maps listing, on the day.
- Closure status from the same listing. A place marked permanently closed is dropped however good the review was.
- Price from a current source: the venue's own menu, or its delivery listing. Google's crowd-reported price range ("RM 1–20 per person, reported by 12 people") is usable when no menu price exists, but it is labelled as crowd-reported, not as a menu price.
- The comparator price from a second place of the same cuisine or the same dish, fetched in the same run.
- `last_verified` on every record.

## 4. Dedupe and the record of what was sent

Read `cheap-food.json` from the repo before searching. Skip anything in `sent`. Rejected candidates go into `considered_and_dropped` with the reason: rating below 4.3, closed, price not cheap for its kind, or price unverifiable.

## 5. Format

Cluster first, same as the other two digests: name the pocket by area or station and say what the walk between stops is. Each entry: name, cuisine and the dish to order, the price and what it is being compared against, rating with review count, transit plus walking minutes, and the source link. Say which entries are the off-pattern ones.

## 6. What it writes back

- `cheap-food.json`: upsert by `id` with `cuisine`, `dish`, `price_now`, `comparator`, `rating`, `reviews`, `cluster`, `transit`, `source_url`, `discovered_via`, `last_verified`; append to `sent` and `considered_and_dropped`.
- `digests/food-YYYY-MM-DD.md`: the digest as sent.
- The shared Google Maps list "🚶 Walk for Happiness": the places worth going to. If it is unreachable, say so.

Commit straight to `main` through the GitHub file editor.

## 7. When nothing clears the bar

Say so plainly, name what failed and why, and give the count of candidates checked. A run that verifies ten places and passes one is a good run, and the report says exactly that.
