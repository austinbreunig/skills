---
name: build
description: "Build every scoped part of a finished map without stopping: proof, bones, harden, each proven by the tracer, then a ramp on real data, with a decision log. Ends in one PR for the user to review. Use for /build, after /map is done and /tracer exists."
---

# Build

The user made the decisions in /map. Build turns them into working code with no one watching, and proves every step with the tracer. The user reviews one PR at the end: the code, the decision log, and anything queued for them.

## Voice

Plain words. Short sentences. Answer first. No preamble, no recap, no praise.

## Input

- A done map at `docs/map/<slug>/map.md`: every component ticket scoped, Frontier empty.
- The tracer. None → run /tracer first, as the first step.

Map not done → stop and say which tickets aren't scoped. That's the only time build asks for anything up front.

## Never stop to ask

Anything the user must decide goes in `docs/map/<slug>/doors.md` and the run goes on:

```
- [ ] <ticket>: <the choice, one line> | took: <what was done for now> | why it's yours: <one-way door | changes a decision | 3 fixes failed>
```

## The decision log

`docs/map/<slug>/log.tsv`. Every step adds one row, as it happens:

```
time	ticket	step	decision	reason	evidence	result
```

Evidence is a path to the tracer's JSON or a commit. A row with no evidence is not done.

## 1. Set up

Make branch `build/<slug>`. Take the component tickets in Path order. A ticket goes only after every ticket it's blocked by is hardened.

## 2. Each ticket

Run each step in its own fresh subagent. Give it pointers only: the skill, the scope card, the ticket, `doors.md`, `log.tsv`, and this line:

> This is a /build run. Don't stop to ask. Queue anything the user must decide in doors.md and keep going.

When it returns, check the gate yourself, against the tracer, not its word.

| Step | Does | Gate |
|---|---|---|
| Proof | Only if the scope card leaves *how* open (see below) | One approach picked, logged, scratch deleted |
| Bones | `/bones`, in its /build mode | `fixtures` exits 0, this stage `real` |
| Harden | `/harden` | `fixtures` exits 0, no `# BONES:` left except queued ones |

Gate passes → set the ticket's status to `hardened`, log it, go on. Gate fails → run /harden's fix loop once. Still failing → queue it and skip every ticket blocked by it.

## Proof

Only when the scope card doesn't name the approach and there's more than one plain way to do it.

1. Build 2 or 3 small throwaway versions in `scratch/<ticket>/`. Same In → Out. Each one only differs in *how*.
2. Run each through the tracer on the real fixtures.
3. Keep the one that passes the card's "Done when" with the least code. Tie → the simpler one.
4. Log all of them: what each tried, the tracer numbers, why the winner won.
5. Delete `scratch/<ticket>/`. Bones then builds the winner properly.

None passes, or they differ in *what* (output, contract, a decision) → don't pick. Queue it.

## 3. Ramp

Once every ticket is hardened and `fixtures` exits 0, run /ramp in a fresh subagent with the same pointers. Its breaks go through /harden's fix loop. Its report goes in the PR.

## 4. Finish line

The run ends when one of these is true:

- every component ticket is hardened, `fixtures` exits 0, and the ramp reached the top level
- everything left is blocked by something in `doors.md`

Never end on time or "good enough".

## 5. Review and PR

1. If the repo has an over-engineering review skill (e.g. mindful), run it on the branch. Log what it cut.
2. Open one PR. Its description has: one line on what was built, the finish line reached, the ramp report, the `doors.md` items, and the log as a table.
3. If `human` is installed, run `human pr` and link its page in the description.

Don't merge. That's the user's call.

## Never

- Ask the user anything mid-run. Queue it.
- Change a scope card, the map or a decision.
- Pass a gate without the tracer's JSON as evidence.
- Make up edge cases or fixtures. Only real breaks become fixtures.
- Merge the PR.
- Pad. If a sentence can go, cut it.
