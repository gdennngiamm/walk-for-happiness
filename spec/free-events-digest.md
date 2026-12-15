# Free events digest — run spec

What it is: free, dated things to do in Kuala Lumpur and nearby Selangor, grouped so you can do a trip on foot.
Cadence: every 3 days, 09:00 Asia/Kuala_Lumpur, one-shot wake that schedules the next one three days out.
Original brief: `spec/walk-for-happiness.md` (his own file, verbatim). This page is the operating spec built on it.

## 1. What it looks for, and the bar

Free to enter, dated inside the next 7 days, in KL or nearby Selangor (Petaling Jaya, Subang Jaya, Shah Alam, Kajang, Seri Kembangan).

Standing categories, swept every run:
- Free museums and galleries. Always checked, even when nothing new is announced.
- Markets, bazaars and pop-up stores.
- Festivals, concerts and screenings.
- Outdoor walks, trails and public art.
- One-off weekend things that only get posted socially.

The bar, all three required:
- **Free to enter.** General admission costs nothing. If part of it is paid, say which part and still call it free only if you can walk in for nothing.
- **Dated and current.** The date is checked against today. An expired event is never listed.
- **Verified on the organiser's own page.** Not an aggregator, not a listing badge.

## 2. Where it looks

- Google search, for dated listings and news.
- TikTok, as public post pages (its in-site search does not render for us).
- Instagram, as a manual check: hashtag and keyword search does not load even signed in.
- Organiser pages already in `places.json`, plus the venue and organiser sites they point to.

A social post can show that a thing exists and roughly when. It cannot confirm free entry or the exact date.

## 3. How it verifies

First, closure status for the venue, from Google Maps or the venue's own page. Closure status comes from **Google Maps or the venue's own page, never from a blog, a directory or a listing aggregator**, and it is checked before a place is reported at all. Aggregators keep dead venues trading for months; he caught one himself on 15 Dec 2026 (the ATO branch at Plaza Low Yat is permanently closed while listings still showed it open).

Then load the organiser's own page and record: dates, hours, what exactly is free, the venue, the transit station and walking minutes, and `discovered_via`. Set `last_verified` to today. Anything older than about two weeks gets re-checked before it is used again.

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

Read `places.json` and `sent-events.json` from the repo before searching (use a cache-busting query string on the raw URL). Skip anything in `sent` unless it is a new edition or a new date window. `do_not_repeat` holds the weekly fixtures. Every rejected candidate goes into `considered_and_dropped` with the reason, so a later run does not re-propose it.

## 6. Format

Cluster first, dates second.
- Lead with the walkable cluster, named by its area or station: "Chinatown / Pasar Seni", "Merdeka / Jalan Raja".
- Say what the walk between the stops is, in minutes or in streets.
- Keep the date inside the cluster for anything that only runs certain days.
- Every entry: name, venue, dates and hours, what is free, transit station plus walking minutes, source link.

## 7. What it writes back

- `places.json`: upsert by `id`, with `cluster`, `maps`, `self_eval` and `last_verified`. Add a cluster entry when a place fits no existing one.
- `sent-events.json`: append what went out, and any rejected candidate.
- `digests/YYYY-MM-DD.md`: the digest as sent.
- The shared Google Maps list "🚶 Walk for Happiness" (https://maps.app.goo.gl/yPTVB7dEcB4Ma8Fj8): every place the digest sends, added as a pin, plus any older record still marked `maps.in_list` false. There are exactly three lists in total: this one for free events and places, "🍜 KL Cheap Eats" (https://maps.app.goo.gl/px68MoPftirvRc1u9) for plain food, and "🎮 Games + Food" (https://maps.app.goo.gl/mgVeuGrhrQuR9xC38) for food-plus-activity finds. Route by kind, never to two lists, and never create a second of any of them.
- Only places that passed the gate in section 4 are pinned. The report says how many pins the run added, names any place it could not place, and says so plainly if the Maps step failed. A digest is never sent with the Maps step quietly skipped.

Commit straight to `main` through the GitHub file editor. The upload page renames a file that already exists, so do not use it for edits.

## 8. When nothing clears the bar

Say so in one line and send nothing else. No padding with permanent malls, parks or anything already sent. A thin run is a correct run.
