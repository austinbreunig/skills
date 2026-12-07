---
name: harden
description: Clear the BONES markers in one built part so its shortcuts don't reach production, and fix real breaks the tracer finds. Never guesses at edge cases. Use for /harden, after /bones, or as a step in /build.
---

# Harden

Bones left shortcuts on purpose and marked each one. Harden replaces them with the real thing, proves it with the tracer, and fixes what really breaks. Nothing more.

## Voice

Plain words. Short sentences. Answer first. No preamble, no recap, no praise.

## Input

- One part at bones: its scope card at `docs/scope/<slug>/scope.md` and its `# BONES:` markers in the code.
- The repo's tracer (`tracer/tracer.py`). No tracer → run /tracer first.

## The one rule

Only harden against what is real: a decision (scope card, map Decided line), the real data, or a real run that broke. Never against a case you imagined. No "what if the file is empty" unless an empty file really showed up.

## 1. List the markers

Find every `# BONES:` marker in this part. That list is the whole job.

## 2. Clear each marker

For each one, test first like /bones: one test, it fails, then the least code that makes it pass.

- **Hardcoded value:** take it from the decision or the input it stands for.
- **Skipped error handling:** check outside data where it comes in (files, APIs, user input), and only for what a decision names (e.g. the CRS, required columns). Code inside the part trusts its own inputs.
- **Test data:** point at the real input the scope card names.

Then delete the marker.

Can't clear it without a choice only the user can make? Leave it as `# BONES(open): ...`, add it to `docs/map/<slug>/doors.md`, and go on.

## 3. Run the tracer

Run `fixtures` with `--diag`, then `run --diag` on the largest real input in the repo. Read the diag numbers stage by stage. A number that breaks a decision (wrong CRS, lost rows, invalid geometries where the map says none) is a break, even if the run passed.

## 4. Fix loop

For each real break:

1. **Reproduce.** Cut the smallest real input that shows it. Save it as fixture `break-<short-name>`. Run it. It fails.
2. **Find the cause.** Follow the bad value back to the code that made it. Fix that, not the symptom.
3. **Fix and rerun every fixture.** All must pass.
4. Add one row to the decision log (format in /build).

Stop and queue it in `doors.md` instead when:

- the fix would change a decision, a contract or the scope card
- 3 tries didn't fix it

## 5. Done

Done when no `# BONES:` markers are left (only `BONES(open)` ones that are queued) and `fixtures` exits 0. Commit with a one-line message. Report in 3 lines or less: markers cleared, breaks fixed, items queued.

## Never

- Add a test, check or fixture for a case no real run hit.
- Add error handling inside the part's own code.
- Change a decision, contract or scope card. Queue it.
- Add a dependency the project doesn't already have.
- Delete a `break-` fixture.
- Pad. If a sentence can go, cut it.
