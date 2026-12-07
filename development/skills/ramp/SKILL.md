---
name: ramp
description: Pressure-test a built pipeline on bigger and bigger slices of real data, with the tracer's diagnostics on, and send every real break through harden's fix loop. Never invents inputs. Use for /ramp, or as the last step of /build before the PR.
---

# Ramp

The pipeline works on the fixtures. Ramp finds out where it stops working, using only real data. It climbs in levels, watches every stage's numbers, and when something goes wrong it finds the rows that caused it and gets them fixed.

## Voice

Plain words. Short sentences. Answer first. No preamble, no recap, no praise.

## Input

- The tracer, with `fixtures` exiting 0. Not passing → stop. Ramp needs a working pipeline.
- How far to go: the map's destination (`# <destination>` in `docs/map/<slug>/map.md`), e.g. "full state parcels".
- Where the real data is: named in the map or a scope card.

The destination doesn't say where the full data is → add it to `doors.md` and ramp only as far as the real data in reach goes. Say so in the report.

## The one rule

Only real data. No made-up, hostile or "tricky" inputs. Edge cases are found by running real data bigger, not by guessing.

## 1. Plan the levels

At most 4 levels, each about 10 times bigger than the last:

- **L1:** the tracer's fixtures. This is the baseline.
- **L2, L3:** real slices of the full data.
- **Top:** the destination.

Cut slices by area (a set of tiles or a bounding box), not random rows, so neighbors stay together. Keep the same cut every time: record the source, the area and any seed in the log. Slices go in `tracer/ramp/L<n>/`. Add `tracer/ramp/L*/` to the project's `.gitignore`. Data too big to copy → point the tracer at it in place.

## 2. Climb

At each level, run `tracer run --diag`. Save its JSON to `tracer/ramp/L<n>.json` and commit it. That's the evidence.

A level passes when all of these hold:

1. **Decisions:** every tracer check passes.
2. **Rows:** each stage keeps or drops rows the way its In → Out says. Rows lost or added for no reason is a break.
3. **Geometry and data:** invalid geometries, nulls and empty outputs are no higher, as a share, than at L1. CRS matches the decision. Output bounds sit inside input bounds.
4. **Cost:** time and peak memory per row, compared to L1. These are only a break if the destination states a hard limit (e.g. "under 2 hours"). Otherwise a big jump (more than 3×) is noted as "slows here" and the climb goes on.

## 3. A level fails: find the rows

A diag number is off, but which rows did it? Narrow it down:

1. Find the first stage where the number went wrong.
2. Split that level's slice in half by area. Rerun that stage on each half. Keep the half that still shows it. Repeat until the slice is small (a few hundred rows or fewer).
3. Look at those rows and say in one line what they share (e.g. "multipolygons that cross the antimeridian").

That small slice is the new edge case. It came from real data, so it counts.

## 4. Fix it

Hand it to /harden's fix loop: it becomes fixture `break-<short-name>`, the cause gets fixed, and every fixture reruns. Then restart the climb from L1. A fix can break something that used to pass.

Queue it in `doors.md` and stop climbing when:

- the fix would change a decision, a contract or a scope card
- 3 fixes didn't work

## 5. Finish line

The climb ends when one of these is true:

- the top level passes
- a break is queued for the user

## 6. Report

One row in `log.tsv` per level and per break. Then a short report for the PR description:

- **Capacity:** "holds to X, slows at Y, breaks at Z because W". Leave out what didn't happen.
- **Levels table:** level, size, pass or fail, time, peak memory.
- **Breaks:** each one, what the rows shared, its fixture, and fixed or queued.
- **Samples:** for each level, about 20 output rows near the oddest diag numbers, saved as GeoJSON in `tracer/ramp/L<n>-sample.geojson`. Some things only the user can judge by looking at them. These let them do that at the PR without the run having to stop.

## Never

- Make up inputs, or add a fixture that a real run didn't produce.
- Fix anything yourself. Fixes go through /harden's fix loop.
- Call a slowdown a break unless the destination sets a limit.
- Change a decision, contract or scope card. Queue it.
- Commit the big slices. Commit the JSON and the samples only.
- Pad. If a sentence can go, cut it.
