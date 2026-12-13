---
name: sparql-live-data
description: Use when a screen queries a public SPARQL endpoint or any third-party API live. Covers timeouts, partial failure, caching, rate limits and keeping the offline snapshot authoritative.
---

# Live SPARQL and third-party data

A live query is a feature that can fail at any second. The offline snapshot is the product; live
data is an enhancement.

## Rules

1. The bundled snapshot is the default path. Live mode is opt-in and visibly labelled.
2. Every live call has a timeout, a cancel and a fallback to the snapshot.
3. A partial result is reported as partial, never rendered as complete.
4. Cache responses with a TTL; never fire a query per keystroke.
5. The endpoint is untrusted input: validate shape, cap size, sanitise before render.
6. Rate limits and 429s are handled with backoff and a user-visible message.

## Procedure

1. Separate the data source behind one interface: `getItems({ source })`.
2. Implement `snapshot`, `curated` and `live` as three providers of the same shape.
3. Add `AbortController` with a timeout; on failure return the snapshot and set a banner flag.
4. Deduplicate and cap results; drop entries without the required fields rather than rendering
   blanks.
5. Cache by query key with a TTL, and keep the cache out of the critical render path.
6. Test: endpoint timeout, 500, 429, empty result, malformed item, very large result.
7. Document the query and the licence/attribution requirement of the source.

## Checklist

- [ ] Snapshot remains the default and works offline
- [ ] Timeout, abort and fallback implemented
- [ ] Partial results labelled
- [ ] Caching with TTL, no per-keystroke queries
- [ ] Untrusted response validated and capped
- [ ] Failure modes covered by tests
- [ ] Attribution shown where the licence requires it

## Failure modes

- A live-only screen that shows an empty page when the endpoint is down.
- Rendering raw response text into the DOM.
- Retrying a 429 in a tight loop.
- Snapshot and live shapes drifting so half the UI breaks in one mode.
