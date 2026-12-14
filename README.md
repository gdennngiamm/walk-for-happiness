# Walk for Happiness

Free, dated things to do in Kuala Lumpur and nearby Selangor, built around walking 10,000 steps a day and getting out: exploring, trying new food.

The point is not a long list. It is a short list you can act on, where every entry has been checked against the organiser's own page and carries the date it was checked.

## What is in here

| Path | What it is |
| --- | --- |
| `spec/walk-for-happiness.md` | The spec for the digest, as given, verbatim. |
| `places.json` | Every venue and event that has been verified. The digest reads this and appends to it. |
| `sent-events.json` | What has already been sent, so a run never repeats itself. |
| `digests/` | Each digest as it went out, one file per date. |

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

## The Google Maps list

New places do not only live in digests. After a place clears the verification bar it also goes into the shared Google Maps list on his account, so the collection accumulates and can be opened on a phone.

- `maps.in_list` says whether it is in yet; `maps.list_name` records which list; `maps.added_on` records the date.
- A run adds every record still marked `false`, not just the ones it found that day, so anything missed gets caught up.
- If the list is not there or cannot be reached, the run says so in its report. It never skips the step quietly.
- The Maps list is a copy of the places here, never the other way round: `places.json` stays the record of what was verified.

## How a new run adds to this

1. Find candidates by searching Google, TikTok and Instagram for the current month and year, plus the organiser pages already in `places.json`.
2. Check `sent-events.json` and skip anything already sent, unless it is a genuinely new edition or a new date window.
3. Verify each candidate against the organiser's own page. Then upsert by `id`: add the new record, or update `dates`, `hours`, `free_detail`, `source_url`, `discovered_via` and `last_verified` on an existing one.
4. Write the digest, grouped by date, with transit and walking minutes on every entry.
5. Add every new place to the shared Google Maps list and set its `maps` fields.
6. Append what went out to `sent-events.json`, save the digest text under `digests/`, and commit to `main`.
