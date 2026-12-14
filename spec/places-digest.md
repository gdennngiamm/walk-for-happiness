# Places digest — run spec

What it is: cheap places to eat and hang out in Kuala Lumpur and nearby Selangor, in the mould of his own list, with about a third deliberately off-pattern.
Cadence: weekly, Tuesdays 09:00 Asia/Kuala_Lumpur, 60-minute window.

## 1. What it looks for, and the bar

Somewhere to be that costs little: malls worth wandering, free museums and galleries, cultural buildings, markets, parks with something happening, cheap places to sit and eat. In KL or nearby Selangor.

Standing category: **food plus an activity, value for money**, leaning non-console: board game cafes, tabletop and card games, karaoke with food, bowling, darts, arcades with a kitchen, the kind of place where one spend covers eating and doing. Consoles are one variant, not the default. Seeded on 15 Dec 2026 with ATO Gaming Cafe in TTDI (RM20 minimum spend per person buys an hour of console gaming alongside the food). The bar here is value rather than raw cheapness: what you get for the price, food plus activity, and how long it fills.

The bar:
- **Cheap to be there.** Free entry, or the cheapest thing that gets you in the door named explicitly.
- **Reachable.** Transit station and walking minutes in every entry, as in the events digest.
- **Open.** Not marked permanently or temporarily closed on its Google listing, checked on the day.
- **Not a seed, not a chain.** The five seeds in `taste-profile.json` are the yardstick, never the suggestion.

The mix rule, in his words: "don't be afraid to mix it up like 30%". About 70% in his mould, about 30% deliberately off it: a different kind of place, a different pocket of the city, or something he has never asked for. The off-pattern entries still have to pass the price and transit bar, and the digest says which ones they are and why they are worth the detour.

## 2. Where it looks

Google search and Google Maps, TikTok as public post pages, Instagram as a manual check, plus the organisers' and venues' own pages.

## 3. How it verifies

Closure status first: open the Google Maps listing and read `business_status` before anything else. A place marked permanently or temporarily closed is dropped, whatever else it has going for it.

Closure status comes from **Google Maps or the venue's own page, never from a blog, a directory or a listing aggregator**, and it is checked before a place is reported at all. Aggregators keep dead venues trading for months; he caught one himself on 15 Dec 2026 (the ATO branch at Plaza Low Yat is permanently closed while listings still showed it open).

Two sources per place where possible: the place's own page or its Google Maps listing for existence, hours, closure status and rating, and a price source for the cost (the venue's own menu, or its delivery listing on foodpanda or Grab). Record the date checked.

## 4. Dedupe and the record of what was sent

Read `cheap-places.json` from the repo before searching. Skip anything in `sent`. Seeds are never re-suggested. Rejected candidates go into `considered_and_dropped` with the reason.

## 5. Format

Cluster first, dates second, same as the events digest: name the cluster by area or station, say what the walk between stops is, then the entries. Each entry: name, what it is, what it costs, transit and walking minutes, and the source link. Mark the off-pattern ones.

## 6. What it writes back

- `cheap-places.json`: upsert by `id`, with `cluster`, price, transit and `last_verified`; append to `sent` and `considered_and_dropped`.
- `digests/places-YYYY-MM-DD.md`: the digest as sent.
- The shared Google Maps list "🚶 Walk for Happiness" (https://maps.app.goo.gl/yPTVB7dEcB4Ma8Fj8): every place the digest sends, added as a pin, plus any older record still marked `maps.in_list` false. Never create a second list.
- The report says how many pins the run added, names any place it could not place, and says so plainly if the Maps step failed. A digest is never sent with the Maps step quietly skipped.

Commit straight to `main` through the GitHub file editor.

## 7. When nothing clears the bar

One line saying so, and what was rejected. No filler.
