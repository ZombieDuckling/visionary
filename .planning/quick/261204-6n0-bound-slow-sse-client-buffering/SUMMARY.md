---
type: quick
status: complete
date: 2026-12-04
---

# Bound slow SSE client buffering

## Outcome

The shared SSE writer checks native response pending bytes plus the next frame's UTF-8 byte length before writing. If that sum would exceed 1 MiB, it releases that client and its heartbeat and destroys the response. Healthy peers continue receiving the same broadcast. Ordinary `write(false)` remains supported below the bound; native drainage restores headroom. No application queue, dependencies, public API changes, or replay were added.

The limit is a pre-write payload admission threshold, not a process-wide memory ceiling: HTTP framing, sockets, and the broadcast serialization itself have their own allocations. A single oversized frame also disconnects a peer even when it is otherwise healthy. Missed transient events are not replayed; refresh/history is the recovery path after reconnection.

## Scope

- GSD quick initialized using installed legacy `gsd-tools.cjs init quick`; delegated planner/executor created PLAN.md before editing, then Hermes independently reviewed and verified.
- Runtime/test changes: `sse.js`, `tests/sse.test.mjs`.
- Tracking: this directory's PLAN.md and SUMMARY.md, plus `.planning/STATE.md`.
- Preexisting README and artifact-secret-scan edits and the 261126 planning directory were not edited or staged.
- No production service restart, migration, or live database access. Tests use disposable databases and localhost servers.

## Verification

Verified against an archive of committed HEAD with only this task's runtime/test files overlaid, excluding unrelated uncommitted changes.

- New tests against original runtime: 19 passed, 5 failed (expected regression reproduction).
- `node --test --test-timeout=10000 tests/sse.test.mjs`: 24 passed, 0 failed, including native HTTP handshake/event smoke.
- `npm run check`: exit 0; org-chart validation passed (16 nodes).
- `npm run test:unit`: 596 passed, 0 failed.
- `npm run smoke`: 41 passed, 0 failed.
- `npm run test:stream`: ALL STREAM CHECKS PASSED (stub runtimes, no provider calls).
- Additional real native HTTP probe paused the reader and burst 64 KiB payloads: slow client disconnected on event attempt 16, maximum observed native pending bytes 983856.
- `git diff --check`: clean before completion recording.

Verification directory and logs (ephemeral): `/Users/joshuasack/.hermes/cache/scratch/visionary-sse-bound-verify-3foh171f`.
Node emits the existing experimental MockTimers warning; no test failures or skips in final verification.

## Jake learning applied

Read the latest deepened `OlBFN3Z9S4A` note, including its source-confidence caution: it is architectural framing, not operating doctrine. Its view of digital tools becoming infrastructure with consequential failure modes informed Hermes' choice to bound an existing failure path rather than add another feature. The SSE limit is our engineering application, not a technique prescribed by Jake. Visionary remains the separate product Hermes maintains.

## Deployment limit

Verified source improvement; an already-running process needs its normal restart to load it. No restart performed. Replay and automatic reconnect state resynchronization remain out of scope.
