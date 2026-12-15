# Walk for Happiness

Free, dated things to do in Kuala Lumpur and nearby Selangor, built around walking 10,000 steps a day and getting out: exploring, trying new food.

The point is not a long list. It is a short list you can act on, where every entry has been checked against the organiser's own page and carries the date it was checked.

## What is in here

| Path | What it is |
| --- | --- |
| `spec/walk-for-happiness.md` | His original brief for the free events digest, as given, verbatim. |
| `spec/free-events-digest.md` | Run spec for the free events digest. |
| `spec/places-digest.md` | Run spec for the places digest. |
| `spec/food-digest.md` | Run spec for the food digest. |
| `places.json` | Every venue and event that has been verified. The digest reads this and appends to it. |
| `sent-events.json` | What has already been sent, so a run never repeats itself. |
| `digests/` | Each digest as it went out, one file per date. |
| `taste-profile.json` | The seed places from his own Google Maps list, the pattern they describe, and the 70/30 mix rule. The reference for judging whether a place is in his mould or deliberately off it. |
| `cheap-places.json` | The places digest's dataset: cheap places to eat and hang out, verified, with price, transit and cluster. |
| `cheap-food.json` | The food digest's dataset: cheap-for-its-kind food, with the rating, the price and the comparator for every record. |

## The places digest

A second, separate digest, running weekly on Tuesdays. Where the events digest answers "what is on", this one answers "where can I go and hang out without spending much".

- Cheap places to eat and hang out in KL and nearby Selangor, not only free events.
- **Price in every entry**: the cheapest thing that gets you in the door, and what a normal visit costs.
- **Transit in every entry**, same as the events digest, plus the walk.
- **Grouped by walkable cluster**, same rule as the events digest.
- **About 70% in his mould, about 30% deliberately off it.** His words: "don't be afraid to mix it up like 30%". The off-pattern third is a different kind of place, a different pocket of the city, or something he has never asked for. It still has to be cheap and reachable, and the digest says which entries are the off-pattern ones and why.
- Verified against the place's own page or its Google Maps listing, with the date checked. No chain he can find in any mall, presented as a find.

Records live in `cheap-places.json`, which carries `places`, `clusters`, `sent`, `do_not_repeat` and `considered_and_dropped`, mirroring the events dataset.

## The food digest

A third digest, weekly on Saturdays. Cheap food worth going out of your way for, leaning exotic, undiscovered, hawker and food-truck. Full rules in `spec/food-digest.md`.

The bar, and the thing that quietly rots if it is not written down: **rating 4.3 or better, and cheap for what it is rather than cheap overall**. A RM12 bowl of something that normally costs RM25 is a hit; a RM6 plate of something that normally costs RM5 is not. Every record in `cheap-food.json` names its comparator, so a later run cannot drift into meaning "cheap" as a flat ringgit number.

TikTok is an explicit discovery route here, not an optional extra: cheap deals, food trucks and undiscovered stalls show up there before anywhere else.

Two standing categories. **Underrepresented cuisines** is the first: the kitchens KL has only a handful of (Uyghur, Afghan, Sudanese, Ethiopian, Burmese, Georgian, Uzbek, Iranian, Nepali, Sri Lankan, Bangladeshi, West African, Levantine, Central Asian, Latin beyond Mexican, regional Chinese that is not Cantonese), swept every run, with the same bar as everything else. It exists because he reacted to the Mero Nepal find with "find like these but for other cuisine please".

The food digest also sources from **KL Foodie** and **Eat Drink KL** (first to break new places), **Xiaohongshu** (cheap eats weeks before the English blogs, strongest for the exotic end), **Google Maps sorted by newest with a 4.3 filter** (places nobody has written up), and **foodpanda or Grab** for current prices. Instagram stays a manual check because its search does not load.

The second standing category is **food plus an activity, value for money**, in two labelled kinds. **Food first** is the model and ranks first: you spend on food and the entertainment comes with that spend, the way ATO Gaming Cafe in TTDI gives an hour of console for RM20 of food per head, or Boards & Brews gives free games for a one-drink minimum. **Activity first** ranks lower: you pay an hourly or per-head activity rate and food is on sale or discounted, like a carnival games bar with a ticketed session and 10% off the food. His words, 15 Dec 2026: "where you pay for food and then get other types of entertainment for free or something". Not a gaming category, consoles are one variant, and every digest carries at least one entry that is not gaming at all. The bar there is value rather than raw cheapness: what you get for the price, and how long it fills. The price end is set by Double Crit Cyber Cafe, which he picked out himself on 15 Dec 2026 ("the double crit one is very good"): PC from RM6 an hour, PS5 RM15, Switch 2 RM10, 4.9 from 82 reviews. An entry asking RM20 or more per head per hour has to justify itself against that rate in its own line, naming what the extra money buys, and it never leads on price.

Prices: a current menu or delivery price is the first choice. When none exists, a dated price from a recent TikTok, review or photographed menu board is allowed, provided the record names the source and the date, and the digest says which prices were confirmed today and which are dated. Closure status is checked before anything else in every run.

## The taste profile

`taste-profile.json` holds the five places from his own Google Maps list, read on 15 Dec 2026, plus what they add up to: free to walk into, lots to look at, indoors when it rains, central and on transit. Three malls, a free museum and a free cultural building, all in the Bukit Bintang / Imbi pocket.

Two uses:
- Judge a candidate: does it share those signals, or is it the deliberate 30%?
- Never re-suggest a seed. The seeds are the yardstick, not the answer.

## Where a run looks

Every run sources from three places, not just organiser listings:

- **Google** - general web search, for dated listings and news about what is on.
- **TikTok** - public posts, for pop-ups and one-off weekend things that never get a listing page.
- **Instagram** - public posts and stories, for the same reason.

A social post can tell you that a thing exists and roughly when. It cannot confirm free entry or the exact date. Those still come from the organiser's own page or listing, and that page is what `source_url` records. `discovered_via` records how the run found the thing in the first place.

Instagram and TikTok are often readable as public pages without a session. When a post needs a logged-in session, the run says so in its report rather than skipping the source without a word.

## Standing categories

He named free museums and galleries specifically (15 Dec 2026), so these are sweep categories, not accidents. Every run looks for all of them:

- **Free museums and galleries** - permanent collections, previews, and free-admission exhibitions. Always worth a check even when nothing new is announced.
- Markets, bazaars and pop-up stores.
- Festivals, concerts and screenings.
- Outdoor walks, trails and public art.
- One-off weekend things that only get posted socially.

## `places.json`

One record per verified place or event. Fields:

| Field | Meaning |
| --- | --- |
| `id` | Stable slug. Upsert on this; never make a second record for the same thing. |
| `name` | What it is called. |
| `kind` | `event`, `market`, `exhibition`, `screening`, `walk`, `festival`. |
| `cluster` | The walkable area it belongs to, keyed to an entry in `clusters`. |
| `area` | Neighbourhood and city or state. |
| `venue` | Building and address line as the organiser gives it. |
| `free` | `true` only when general admission costs nothing. |
| `free_detail` | What exactly is free, and what is not. If part of it costs money, say which part. |
| `dates` | `start`, `end` (ISO dates), plus `recurrence` for something that repeats. |
| `hours` | Opening or session times, and any closed days. |
| `transit` | `station`, `lines`, `walk_minutes`, `note`. Every entry has one. |
| `source_url` | The organiser's own page: the page the facts were verified against. |
| `discovered_via` | How the run found it: `google`, `tiktok`, `instagram`, `organiser`, `other`. |
| `self_eval` | `verdict` (`pass` or `fail`), `reason`, `mould` (`in_mould` or `off_pattern`), `checked_on`. The run's own judgement against his taste profile, written before anything is pinned. |
| `maps` | `in_list`, `list_name`, `added_on`. Whether the place is in the shared Google Maps list yet, so a run can catch up on anything missed. |
| `last_verified` | The date the source was last loaded and the details confirmed. |
| `first_sent` | The date it first went into a digest, or `null`. |
| `tags` | Free-form, for filtering later. |

### `clusters`

`clusters` maps a cluster id to `label`, `station`, `lines` and `walk_note`. Each place names its cluster, so the digest reads the grouping instead of working it out again. Two places belong in the same cluster when you would do them on one trip without moving the car.

### Rules

- Only record what was checked against the organiser's own page. Google, TikTok, Instagram and other listings are for finding candidates, never for confirming them.
- `last_verified` is what keeps the file honest. Re-check anything older than about two weeks before it goes in a digest, so a stale entry reads as stale rather than wrong.
- Free means free to enter. Anything paid inside gets named in `free_detail`.
- No permanent malls or parks unless they are hosting a specific dated event or installation.
- Dates are checked against the run date, so an expired event is never presented as upcoming.

## `sent-events.json`

`sent` holds one row per place that has gone out, with the date it went out. `do_not_repeat` holds things that should not come back at all, with the reason: weekly fixtures, and one-off events that have ended. `considered_and_dropped` holds candidates a run rejected and why, so a later run does not propose them again.

## How a digest is grouped

Area first, dates second. This is how he asked for it on 15 Dec 2026: "I like how you clumped events together and like walkable ones in the same area, keep that up."

- Lead with the cluster, named by its area or its station: Chinatown / Pasar Seni, Merdeka / Jalan Raja, Bukit Bintang / LaLaport.
- Say what the walk between the stops actually is, in minutes or in streets.
- Inside a cluster, keep the dates. Something that only runs on Saturday is labelled Saturday.
- A place that stands alone gets its own cluster line with its station rather than being forced into a cluster it does not belong to.
- Group by cluster in `places.json` too: add the new cluster to `clusters` when a place does not fit an existing one.

## The self-evaluation gate

His design, 15 Dec 2026, for all three digests: "after you get all the places then you self evaluate it based on what you know about me then if okay then only add to the Google Maps list, and also tell me". And then: "save this to all automation in that GitHub please".

The order never changes: gather, verify, judge, pin, report. A candidate that fails the judgement is not pinned and does not go out, however interesting it is.

The five questions, answered against `taste-profile.json` and written down on the record:

1. In the mould, or the deliberate 30%? Say which, and why.
2. Cheap for its kind? The comparator, named, with both numbers and the date read.
3. Reachable from where he actually is? Station, walking minutes, and whether it joins a cluster he can do in one trip.
4. Would he be glad he went? One line, in his terms. If it cannot be said in one line, it is not ready.
5. Is there a reason he would not? Crowds, a queue that makes the trip not worth it, a part of town he does not go to, a place that only works with a group, food he does not eat. A real reason either fails the candidate or travels with it as a caveat in its own line.

**Per-hour pricing decides, not the label.** Anything where you pay for the activity, food discounted or not, is converted to a price per hour for a realistic visit, about two hours, and held against Double Crit's own rates: PC RM6, Switch 2 RM10, PS5 RM15 an hour. Over RM15 an hour it fails unless the entry names exactly what the extra money buys. Being labelled activity first is not a price check; the sum is. This came from a digest that went out on 15 Dec 2026 with an activity-first place at RM35 for about two hours, roughly RM17 an hour, labelled right and priced badly.

Every verdict is recorded, pass and fail alike, with the reason and the date. Fails go into `considered_and_dropped` so a later run does not propose them again and he can see what was turned down if he disagrees.

The report that ends a run is not the digest. He asked on 15 Dec 2026 for less output: "don't output this often here, just quietly do the automation please". So a run writes the digest to `digests/` and pins what passed, and says nothing to him by default.

Surface one short line, and only when one of these is true:
- a place that clearly beats the per-hour yardstick in one of his usual pockets (Bukit Bintang, KL Sentral);
- a correction to something already on a list, or already sent to him;
- a closure that would send him somewhere dead.

Everything else stays in the repo. If nothing meets that bar, report nothing at all. Never send the full digest text anywhere again unless he asks for it.

## The Google Maps list

New places do not only live in digests. After a place clears the verification bar and passes the self-evaluation gate, it goes into the matching Google Maps list on his account, so the collection accumulates and can be opened on a phone.

- There are exactly three lists, each with its own job. Never create a second of any of them.
  - **"🚶 Walk for Happiness"** on gdennngiamm@gmail.com: https://maps.app.goo.gl/yPTVB7dEcB4Ma8Fj8. Free events and places.
  - **"🍜 KL Cheap Eats"**: https://maps.app.goo.gl/px68MoPftirvRc1u9. Plain food finds.
  - **"🎮 Games + Food"**: https://maps.app.goo.gl/mgVeuGrhrQuR9xC38. Every value-category find goes here, food first and activity first alike, not to Cheap Eats. He asked for it himself on 15 Dec 2026: "save these as games + food list please". Verified live on 15 Dec 2026 with 7 places on it, Double Crit among them.
- Routing is by kind: an event or a place you go to be in goes to the walk list, a place you go to eat goes to Cheap Eats, a place where spending on food buys an activity (or the other way round) goes to the games-and-food list. A find never goes to two lists.
- Every place a digest sends must end up as a pin, not just the new ones: a run also adds any older record still marked `maps.in_list` false.
- The run records how many pins it added to which list, and names any place it could not place. A failed Maps step is written into the digest record and surfaced as a correction, never quietly skipped.

- `maps.in_list` says whether it is in yet; `maps.list_name` records which list; `maps.added_on` records the date.
- A run adds every record still marked `false`, not just the ones it found that day, so anything missed gets caught up.
- If a list is not there or cannot be reached, the run records it and surfaces it as a correction. It never skips the step quietly.
- The Maps list is a copy of the places here, never the other way round: `places.json` stays the record of what was verified.

## How a new run adds to this

1. Find candidates by searching Google, TikTok and Instagram for the current month and year, plus the organiser pages already in `places.json`.
2. Check `sent-events.json` and skip anything already sent, unless it is a genuinely new edition or a new date window.
3. Verify each candidate against the organiser's own page. Then upsert by `id`: add the new record, or update `dates`, `hours`, `free_detail`, `source_url`, `discovered_via` and `last_verified` on an existing one.
4. Judge every candidate against the taste profile, in the five questions above, and record the verdict and reason on the record. Fails stop here.
5. Write the digest, grouped by date, with transit and walking minutes on every entry.
6. Add every place that passed to its Maps list and set its `maps` fields.
7. Append what went out to `sent-events.json`, save the digest text under `digests/`, and commit to `main`.
8. Stay quiet. Write the digest to `digests/` and the verdicts to the JSON, and say nothing to him unless something clears the bar in the Delivery section.
