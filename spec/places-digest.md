# Places digest — run spec

What it is: cheap places to eat and hang out in Kuala Lumpur and nearby Selangor, in the mould of his own list, with about a third deliberately off-pattern.
Cadence: weekly, Tuesdays 09:00 Asia/Kuala_Lumpur, 60-minute window.

## 1. What it looks for, and the bar

Somewhere to be that costs little: malls worth wandering, free museums and galleries, cultural buildings, markets, parks with something happening, cheap places to sit and eat. In KL or nearby Selangor.

Standing category: **food plus an activity, value for money**, in two labelled kinds. **Food first** is the model and ranks first: you spend on food and the entertainment comes with that spend (ATO Gaming Cafe in TTDI, RM20 minimum spend per head buys an hour of console; Boards & Brews, one drink minimum and the games are free; a yakiniku buffet with live music and magic around the tables). **Activity first** ranks lower: you pay an hourly or per-head activity rate and food is on sale or discounted (a carnival games bar with a ticketed session and 10% off the food, a board game cafe with a table fee and a kitchen). His words, 15 Dec 2026: "where you pay for food and then get other types of entertainment for free or something". Not a gaming category: karaoke rooms that serve food, pool halls with a kitchen, bowling, arcades, sim racing, mini golf, laser tag, escape rooms, board game libraries with real food. Consoles are one variant, not the default, and every digest carries at least one entry that is not gaming at all. The bar here is value rather than raw cheapness: what you get for the price, and how long it fills. The price end is set by Double Crit Cyber Cafe, which he picked out himself on 15 Dec 2026 ("the double crit one is very good"): PC from RM6 an hour, PS5 RM15, Switch 2 RM10, 4.9 from 82 reviews. An entry asking RM20 or more per head per hour has to justify itself against that rate in the entry itself, naming what the extra money buys, and it never leads on price.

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

## 4. The self-evaluation gate

His design, 15 Dec 2026: "after you get all the places then you self evaluate it based on what you know about me then if okay then only add to the Google Maps list, and also tell me".

The order is fixed and never reordered: gather, verify, **evaluate here**, then pin. Nothing reaches a Maps list, and nothing goes into the digest, before it passes this step.

Judge every candidate against `taste-profile.json`, in his terms rather than the venue's:

1. **In the mould, or the deliberate 30%?** Say which, and why. About 70% in his mould, about 30% deliberately off it.
2. **Cheap for its kind?** The comparator, named, with both numbers and the date they were read.
3. **Reachable from where he actually is?** Transit station, walking minutes, and whether it sits in a cluster he can do on one trip.
4. **Would he be glad he went?** One line, in his terms. If it cannot be said in one line, the candidate is not ready.
5. **Is there a reason he would not?** Crowds, a queue that makes it not worth the trip, a part of town he does not go to, a place that only works with a group, food he does not eat. A real reason either fails the candidate or travels with it as a caveat in the entry's own line.

The verdict is `pass` or `fail`, with the reason, recorded on the record itself: `self_eval.verdict`, `self_eval.reason`, `self_eval.mould` (`in_mould` or `off_pattern`), `self_eval.checked_on`. A failed candidate goes to `considered_and_dropped` with the same fields, so a later run does not propose it again and he can see what was turned down if he disagrees.

**Per-hour pricing, and it decides, not the label.** Every candidate where you pay for the activity, food discounted or not, is converted to a price per hour for a realistic visit (about two hours, not the longest session the venue allows) and held against Double Crit's own rates: PC RM6, Switch 2 RM10, PS5 RM15 an hour. Over RM15 an hour it fails, unless the entry names exactly what the extra money buys and it is the thing he asked for. A tier label never substitutes for this sum: activity first does not excuse RM17 an hour, and food first does not make a RM40 ticket cheap. This rule exists because a digest went out on 15 Dec 2026 with an activity-first place at RM35 for about two hours, roughly RM17 an hour, labelled correctly and priced badly.

A candidate is not rescued by being interesting. A fail means no pin and no entry.

The report that ends a run is not the digest. He asked on 15 Dec 2026 for less output: "don't output this often here, just quietly do the automation please". So a run writes the digest to `digests/` and pins what passed, and says nothing to him by default.

Surface one short line, and only when one of these is true:
- a place that clearly beats the per-hour yardstick in one of his usual pockets (Bukit Bintang, KL Sentral);
- a correction to something already on a list, or already sent to him;
- a closure that would send him somewhere dead.

Everything else stays in the repo. If nothing meets that bar, report nothing at all. Never send the full digest text anywhere again unless he asks for it.

## 5. Dedupe and the record of what was sent

Read `cheap-places.json` from the repo before searching. Skip anything in `sent`. Seeds are never re-suggested. Rejected candidates go into `considered_and_dropped` with the reason.

## 6. Format

Cluster first, dates second, same as the events digest: name the cluster by area or station, say what the walk between stops is, then the entries. Each entry: name, what it is, what it costs, transit and walking minutes, and the source link. Mark the off-pattern ones.

## 7. What it writes back

- `cheap-places.json`: upsert by `id`, with `cluster`, price, transit, `self_eval` and `last_verified`; append to `sent` and `considered_and_dropped`, carrying `self_eval` on the rejected ones too.
- `digests/places-YYYY-MM-DD.md`: the digest as sent.
- The Maps pins, across exactly three lists: **"🚶 Walk for Happiness"** (https://maps.app.goo.gl/yPTVB7dEcB4Ma8Fj8) for free events and places; **"🍜 KL Cheap Eats"** (https://maps.app.goo.gl/px68MoPftirvRc1u9) for plain food; and **"🎮 Games + Food"** (https://maps.app.goo.gl/mgVeuGrhrQuR9xC38) for every value-category entry, which he asked for himself on 15 Dec 2026 ("save these as games + food list please"), verified live on 15 Dec 2026 with 7 places on it. Every place the digest sends becomes a pin, plus any older record still marked `maps.in_list` false. Never create a second list of any kind.
- Only places that passed the gate in section 4 are pinned. The report says how many pins the run added, names any place it could not place, and says so plainly if the Maps step failed. A digest is never sent with the Maps step quietly skipped.

Commit straight to `main` through the GitHub file editor.

## 8. When nothing clears the bar

One line saying so, and what was rejected. No filler.
