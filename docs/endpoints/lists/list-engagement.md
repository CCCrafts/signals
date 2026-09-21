# List Engagement (batch)

Every engagement edge that touches **any member of a list**, in one keyset-paged
stream. This is the batch replacement for calling
[`/v1/creators/:id/engagers`](../engagement-layer/get-engagers) and
[`/v1/creators/:id/engaged`](../engagement-layer/get-engaged) once per person: a
396-person engagement map drops from roughly 1,600 requests to 10–20.

Each row already carries the counterpart's profile card (name, headline, company,
photo), so the follow-up `GET /v1/creators/:id` per person is not needed either.

## Endpoint

`GET /v1/lists/:id/engagement`

## Authentication

Required. `X-API-Key`. You must own the list or have it shared with you — the same
gate as [`GET /v1/lists/:id`](./get-list).

Partner service-account keys are not rejected here the way `/v1/engagements`
rejects them: this is team-owned graph data, not per-user. Mind the reach, though
— the list gate above is user-scoped like every other `/v1/lists/:id` route, so a
service-account key only reaches lists its own user owns or has been shared.
`/v1/audience/*` has no list gate at all, which is why that precedent covers the
key type and not the reach.

## Query parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `direction` | `inbound` \| `outbound` \| `both` | `both` | Which side of the graph to return. |
| `since` | unix seconds | — | Only edges whose **activity** is at or after this moment. See [Filtering by `since`](#filtering-by-since). |
| `action_type` | `reaction` \| `comment` | — | Same filter and vocabulary as the per-creator routes. |
| `limit` | number | 100 | Rows per page, 1–500. |
| `cursor` | string | — | Opaque cursor from `meta.next_cursor`. |

Every parameter **fails fast with `400`** rather than being quietly coerced.
`since` in milliseconds is out of range, and dropping the filter silently would
hand back the list's entire graph instead of an empty page — so it is an error,
by name. The same goes for `limit=0`, `limit=9999`, `action_type=likes`, and for
`page` / `offset`, which belong to the offset-paged list routes and would
otherwise loop a client on page 1 forever.

### Directions

| Direction | The edge | The member is | The counterpart is |
|---|---|---|---|
| `inbound` | someone engaged with a **member's** post | the post's author | the engager |
| `outbound` | a **member** engaged with someone's post | the engager | the post's author |

An edge between two people who are *both* in the list satisfies both definitions
and is returned **twice**, once from each perspective, with the same `edge_id`.
Deduplicate on `edge_id` if you want the undirected graph.

## Response

```json
{
  "success": true,
  "data": [
    {
      "edge_id": "2fbd357e-f4b8-48bd-911e-58556b8a13f3",
      "direction": "outbound",
      "member": {
        "id": "b1ab720c-8f1b-4e13-9ee7-6e4ae0b8026d",
        "name": "Molly Biwer",
        "linkedin_url": "https://www.linkedin.com/in/molly-biwer"
      },
      "counterpart": {
        "id": "e488995f-312d-4218-b496-7d7f01531650",
        "name": "Serge Bulaev",
        "headline": "Helping Enterprise Teams Build Trust with Target Accounts…",
        "company": "Creative Content Crafts Inc",
        "linkedin_url": "https://linkedin.com/in/sbulaev",
        "profile_photo": "https://api.signals.actor/media/avatar/e488995f-…_profile.jpg"
      },
      "action_type": "reaction",
      "reaction_type": "LIKE",
      "post": {
        "post_id": "e488995f-…_7501642808064221185",
        "post_url": "https://www.linkedin.com/posts/sbulaev_…-activity-7501642808064221185-FYNG",
        "posted_at": "1788531019",
        "is_shadow": true
      },
      "engaged_at": null,
      "last_activity_at": "2026-09-04T14:10:19.000Z",
      "last_activity_at_exact": false
    }
  ],
  "meta": {
    "list_id": "1f669e26-c256-4e2c-8a93-9bf8a1f05254",
    "direction": "both",
    "since": null,
    "action_type": null,
    "limit": 100,
    "count": 100,
    "has_more": true,
    "next_cursor": "eyJsIjoiMWY2NjllMjYt…"
  }
}
```

`meta.count` is `data.length` — rows on **this** page, not a running total. There
is no `meta.total`: counting a list that spans tens of thousands of edges would
cost more on every page than the page itself. Page until `has_more` is `false`.

`post.posted_at` is unix seconds, string-encoded (it is a 64-bit column), matching
every other posts payload in the API.

`post.is_shadow` marks a lightweight `posts` row that exists only because someone
engaged with a post whose author we have never scraped. 144,547 of 166,808 edges
sit on one, so they are **not** filtered out — most of the outbound graph is made
of them. `/v1/creators/:id/engaged` returns the same flag.

### The counterpart card

`id`, `name`, `headline`, `company`, `linkedin_url`, `profile_photo` — enough to
draw a node, which is the point of shipping it inline. It does **not** carry
`linkedin_username` or `enriched`; a client that needs those still calls
`GET /v1/creators/:id` for that one person.

`company` is the catalog company's name when the creator is linked to one, and the
denormalized `creators.company` string otherwise — so it can differ from the raw
`company` that `/v1/creators/:id/engagers` returns for the same person.

## Which date to display

Three date fields ship per edge, and they answer different questions.

| Field | Meaning |
|---|---|
| `last_activity_at` | **Use this one.** When the engagement happened, as precisely as we can tell. Null only when the edge is undatable from both sides. |
| `last_activity_at_exact` | `true` — `last_activity_at` is the real moment. `false` — it is a **lower bound**. |
| `engaged_at` | The exact moment, or `null` when we do not have one. |

**Why `engaged_at` can be null.** LinkedIn's post-reactions listing returns who
reacted and with what, and no timestamp at all. Comments do carry one, and so does
the outbound profile-reactions endpoint. So a reaction discovered by an *inbound*
post scan has no exact date, and `last_activity_at` falls back to the date of the
post itself — a true lower bound, because a reaction cannot predate the post it
sits on. About 7% of edges are in this state.

The example above is an `outbound` row with `engaged_at: null`, which reads as a
contradiction next to that paragraph — it is not. The graph is shared between the
two directions: an edge discovered by an inbound post scan shows up in the
outbound view of the person who made it, still undated. Only the outbound
person-scan path supplies exact reaction timestamps.

`first_seen_at` / `last_seen_at` are deliberately **not** in this payload. They are
our scan times, not the person's activity, and reading them as activity is the bug
CCC-890 fixed: a bulk rescan stamps every row the same day, so "engaged in the last
7 days" answered with 209 people when 8 had actually engaged.

## Filtering by `since`

`since` filters on **activity** — `engaged_at` when we have it, the post's date
otherwise. It never looks at scan time.

An edge with no activity date from either side is genuinely unknown and is excluded
by `since`, the same way it is on `/v1/creators/:id/engagers`.

```bash
# everything that happened in the last 30 days, both directions
curl "https://api.signals.actor/v1/lists/{id}/engagement?since=$(( $(date +%s) - 30*86400 ))" \
  -H "X-API-Key: $KEY"
```

## Pagination

Keyset, not offset. Order is `last activity` descending, then edge id, then
direction — all three are needed, because many undated reactions share a timestamp
and an edge between two members appears once per direction under the same id.

```bash
# page 1
curl "https://api.signals.actor/v1/lists/{id}/engagement?limit=500" -H "X-API-Key: $KEY"
# page 2 — feed meta.next_cursor straight back
curl "https://api.signals.actor/v1/lists/{id}/engagement?limit=500&cursor=$CURSOR" -H "X-API-Key: $KEY"
```

Keep `direction`, `since` and `action_type` identical across the pages of one walk.
A cursor records the query it was minted for and a mismatch is rejected with `400`
rather than silently answering a different question. Cursors are opaque — do not
construct or edit them. `limit` may change between pages.

Two caveats worth knowing before you treat a walk as an export:

- An edge with **no** activity date from either side still needs a deterministic
  position, so it is ordered by our scan time. That value is not in the payload, so
  where a `last_activity_at: null` row sits is not reproducible client-side. No
  such edge exists in the data today.
- The ordering key is **mutable**, so a walk is not a snapshot. A rescan that fills
  in `engaged_at` on a previously undated edge moves it to an older position,
  behind a cursor that has already gone past — that edge is missed. Newly collected
  edges land at the top, above the cursor, and are missed too. Re-run the export
  rather than treating one walk as complete-as-of-now.

## Team scoping

- An **admin** key skips every predicate below, exactly as it does on the sibling
  routes.
- A member is only returned if the creator belongs to your team, exactly as
  [`GET /v1/lists/:id`](./get-list) filters its members.
- **Inbound** edges additionally require a live audience subscription for that
  member — the same gate as
  [`GET /v1/creators/:id/engagers`](../engagement-layer/get-engagers). The edge
  graph is shared across teams, so without this you would be reading engagement
  another team paid to collect. Members with no subscription simply contribute no
  inbound rows.
- **Outbound** edges require only that the member is in your team. That is the
  member-visibility half of what
  [`GET /v1/creators/:id/engaged`](../engagement-layer/get-engaged) accepts — that
  route also takes an audience subscription in place of team ownership, which in
  practice implies team ownership anyway, so this is a strict subset of it.

## Errors

| Code | Error |
|---|---|
| 400 | `direction must be 'inbound', 'outbound' or 'both'` |
| 400 | `action_type must be 'reaction' or 'comment'` |
| 400 | since must be unix SECONDS, between 1 and 4102444799 (milliseconds are out of range) |
| 400 | `limit must be an integer between 1 and 500` |
| 400 | This endpoint is cursor-paged: pass `cursor` from meta.next_cursor. `page` and `offset` are not supported. |
| 400 | `Malformed cursor` / `Cursor belongs to a different list` / `Cursor was issued for a different direction` / `... a different since` / `... a different action_type` |
| 401 | Missing or invalid API key |
| 404 | `List not found or access denied` |

A list with no members, or none visible to you, is an empty `data` with
`has_more: false` — not a 404.

## Performance

Measured on production before release, against the largest real lists — 15,869
members, and a list spanning 34,843 edges: **70–180 ms per page**, flat from the
first page to the last, since keyset pagination makes depth free. A full
37,777-edge export at `limit=200` took 189 requests and 23 s end to end; a
deal-sized 666-member list took 11 requests and 2.6 s.

## Notes

- Edges are the *cached* graph. This endpoint never triggers a scan and is free;
  use [`POST /v1/creators/:id/engagement/scan`](../engagement-layer/request-scan) to
  collect more.
