# Get Engagers (inbound)

People who engaged with this creator's posts, ranked by warmth (`times_seen` desc, recency).

## Endpoint

`GET /v1/creators/:id/engagers`

## Authentication

Required. `X-API-Key`. Your team must hold an audience subscription for the creator
(created by an inbound [scan](./request-scan) or [subscribe](./subscribe)); otherwise
`404` with a hint. Partner keys allowed.

## Query parameters

| Param | Type | Notes |
| --- | --- | --- |
| `page` | int | default 1 |
| `limit` | int | default 50, max 100 |
| `action_type` | `reaction` \| `comment` | filter |
| `since` | unix seconds | only people who **engaged** after this moment, using `last_activity_at` below |

## Response

```json
{
  "success": true,
  "data": [{
    "id": "uuid", "name": "Jane Doe", "headline": "…", "company": "…",
    "linkedin_url": "…", "linkedin_username": "janedoe", "profile_photo": "…",
    "enriched": false,
    "engagements": 5, "reactions": 3, "comments": 2, "times_seen": 8,
    "first_seen_at": "2026-07-30T…", "last_seen_at": "2026-07-31T…",
    "last_engaged_at": "2026-07-29T…",
    "last_activity_at": "2026-07-29T…",
    "last_activity_at_exact": true
  }],
  "meta": { "page": 1, "limit": 50, "total": 158 }
}
```

## Which date to show

Four timestamps ship per engager, and only two of them describe the person.

| Field | Meaning |
| --- | --- |
| `last_activity_at` | **Use this one.** When they last engaged, as precisely as we can tell. |
| `last_activity_at_exact` | `true` — the value above is the real engagement moment. `false` — it is a lower bound, see below. |
| `last_engaged_at` | The exact moment, or `null` when we have none. |
| `first_seen_at` / `last_seen_at` | When **our scan** first and last saw the edge. Not the person's activity. Useful for debugging coverage, misleading in a UI. |

**Why a lower bound exists.** LinkedIn's post-reactions listing carries no timestamp
— only who reacted and with what. Comments do carry one. So a reaction found by an
inbound scan has no exact date, and `last_activity_at` falls back to the date of the
post itself: a reaction cannot predate the post it sits on.

The graph is shared between directions, so [`/engaged`](./get-engaged) is not exempt
either: an edge discovered by an inbound post scan appears in the outbound view of
the person who made it, still undated. Only the outbound person-scan path supplies
exact reaction timestamps.

`last_activity_at_exact` is `true` only when an exact timestamp is strictly newer
than every lower bound for that person. A tie counts as inexact.
