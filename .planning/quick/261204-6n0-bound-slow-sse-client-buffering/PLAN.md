---
type: quick
slug: bound-slow-sse-client-buffering
files_modified:
  - sse.js
  - tests/sse.test.mjs
---

# Bound slow SSE client buffering

## Objective
Keep a slow SSE reader from growing its native response buffer without bound while preserving delivery to healthy peers. Digital tools have real failure consequences (architectural motivation from Jake note `OlBFN3Z9S4A`, not an SSE prescription).

## Implementation
1. Before each response write, compare native `res.writableLength` plus `Buffer.byteLength(message, 'utf8')` with a per-response 1 MiB limit. Reject only totals strictly above the limit using existing failure cleanup and response destruction.
2. Continue accepting `write(false)` below or exactly at the bound; use native buffer drainage to restore headroom. Add no application queue, dependencies, replay, or API/export changes.
3. Document that reconnecting does not replay missed transient events; users need normal refresh/history to recover context.

## Regression checks
- Oversized frames are rejected before being queued; only the overflowing peer disconnects and a healthy peer receives the same broadcast.
- Exactly 1 MiB is accepted, UTF-8 bytes rather than characters are counted, and native drainage restores headroom.
- Overflow cleanup removes the peer and heartbeat timer, preventing subsequent writes, including handshake/heartbeat paths.
- Run `node --check sse.js` and `node --test tests/sse.test.mjs`, including the existing native HTTP smoke and write-failure regressions.

## Boundaries and handoff
Only this plan, `sse.js`, and `tests/sse.test.mjs` may change. Preserve unrelated edits and staging. No live database access, production restart, commits, pushes, or STATE updates. Parent independently verifies broader checks/build, records completion, and commits/pushes task files.
