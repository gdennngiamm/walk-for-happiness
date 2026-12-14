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

## `places.json`

One record per verified place or event. Fields:

| Field | Meaning |
| --- | --- |
| `id` | Stable slug. Upsert on this; never make a second record for the same thing. |
| `name` | What it is called. |
| `kind` | `event`, `market`, `exhibition`, `screening`, `walk`, `festival`. |
| `area` | Neighbourhood and city or state. |
| `venue` | Building and address line as the organiser gives it. |
| `free` | `true` only when general admission costs nothing. |
| `free_detail` | What exactly is free, and what is not. If part of it costs money, say which part. |
| `dates` | `start`, `end` (ISO dates), plus `recurrence` for something that repeats. |
| `hours` | Opening or session times, and any closed days. |
| `transit` | `station`, `lines`, `walk_minutes`, `note`. Every entry has one. |
| `source_url` | The organiser's own page, not an aggregator. |
| `last_verified` | The date the source was last loaded and the details confirmed. |
| `first_sent` | The date it first went into a digest, or `null`. |
| `tags` | Free-form, for filtering later. |

### Rules

- Only record what was checked against the organiser's own page. Aggregators and social listings are for finding candidates, never for confirming them.
- `last_verified` is what keeps the file honest. Re-check anything older than about two weeks before it goes in a digest, so a stale entry reads as stale rather than wrong.
- Free means free to enter. Anything paid inside gets named in `free_detail`.
- No permanent malls or parks unless they are hosting a specific dated event or installation.
- Dates are checked against the run date, so an expired event is never presented as upcoming.

## `sent-events.json`

`sent` holds one row per place that has gone out, with the date it went out. `do_not_repeat` holds things that should not come back at all, with the reason: weekly fixtures, and one-off events that have ended.

## How a new run adds to this

1. Find candidates by searching the current month and year, plus the organiser pages already in `places.json`.
2. Check `sent-events.json` and skip anything already sent, unless it is a genuinely new edition or a new date window.
3. Verify each candidate against the organiser's own page. Then upsert by `id`: add the new record, or update `dates`, `hours`, `free_detail`, `source_url` and `last_verified` on an existing one.
4. Write the digest, grouped by date, with transit and walking minutes on every entry.
5. Append what went out to `sent-events.json`, save the digest text under `digests/`, and commit to `main`.
