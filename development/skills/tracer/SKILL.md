---
name: tracer
description: "Build the tracer for a mapped pipeline: one command agents run to drive the whole pipeline end to end on real sample data and get a JSON pass or fail. Wraps the project's own CLI if it has one. Use for /tracer, after /map and before any algorithm work."
---

# Tracer

Build the lever every later step stands on: one command that runs the whole pipeline on real sample data and says, in JSON, whether it worked. Bones, harden and ramp call it to prove their work. No human has to check.

The tracer proves the pipeline runs and keeps its decisions. It does not hunt for edge cases. Edge cases come only from real runs that broke.

## Voice

Plain words. Short sentences. Answer first. No preamble, no recap, no praise.

## Input

- A charted map at `docs/map/<slug>/map.md` (or the tracker's `map` issue): its **Path**, each ticket's **In → Out**, and its **Decided** lines.
- At least one **real sample input** in the repo or named by the user.

No map → run /map first. No sample input → stop and ask for one (see **Never block**).

## Never block

This runs unattended. Don't stop to ask unless the run truly can't go on. Only two things stop it:

- no real sample input
- an In → Out you can't turn into a check (it's vague)

Anything else you'd want to ask goes in `tracer/OPEN.md`, one line each, and you keep going on the plain choice. The user sees it at PR review.

## 1. Look for an existing CLI

Check, in order: `pyproject.toml` scripts, `setup.cfg` entry points, a `__main__.py`, a `Makefile`, the README.

- **Found one:** the tracer is a thin wrapper. `run` calls the project's CLI as a subprocess. Never edit the project's CLI. Add only what it lacks: `doctor`, `check`, `--diag`, JSON output. If the CLI can't write per-stage outputs, `--diag` covers final outputs only. Say so in `OPEN.md`.
- **None:** build the pipeline's entry point in the tracer itself. One stage per Path step. A step with no code yet is a **stub**: it returns output in the right shape (from its In → Out) and is marked `stub`.

## 2. Build the commands

One file to start: `tracer/tracer.py`. Standard library for the wrapper. Use the project's own geo libraries for checks. No new dependency.

| Command | What it does |
|---|---|
| `doctor` | Checks the environment, libraries and sample inputs are ready |
| `run <input> <out>` | Runs the whole pipeline. `--diag` records stats for each stage |
| `check <out>` | Runs every check on an output folder |
| `fixtures` | Lists the fixtures and runs `run` + `check` on all of them |

CLI rules:

- **JSON to stdout**, always. Logs go to stderr.
- **Exit codes:** 0 pass, 1 a check failed, 2 setup problem.
- **Errors say what to do next.** "No input at data/sample.gpkg. Add one or pass --input." Not "FileNotFoundError".
- **`--dry-run`** on anything that deletes or overwrites.
- **Good `--help`** on every command, with one example.

`--diag` records, for each stage: row count, null count, invalid geometry count, CRS, bounds, time taken and peak memory. It observes. It never changes data. /ramp reads these numbers to find where real data goes wrong.

Output shape:

```json
{"ok": false,
 "stages": [{"name": "load", "status": "real", "rows": 812, "ms": 140, "diag": {}}],
 "checks": [{"name": "output CRS", "ok": false, "want": "EPSG:5070", "got": "EPSG:4326", "source": "map Decided: output in EPSG:5070"}],
 "next": "Stage reproject returned EPSG:4326. Map says EPSG:5070."}
```

## 3. Write the checks

Every check must point at its **source**: a map Decided line, a ticket's In → Out, or a scope card's Done when. A check without a source doesn't get written.

Three kinds:

1. **Runs:** every stage finishes and passes its output to the next.
2. **Shape:** each stage's output matches its In → Out (columns, geometry type, CRS, format).
3. **Golden:** output matches a known-good expected output. Only if the user supplied one. Never invent expected values.

## 4. Fixtures

`tracer/fixtures/<name>/` holds `input.*` and, if there is one, `expected.*`.

- Start with the real sample input only. One fixture is enough.
- **Never make up hostile or edge-case inputs.** No guessing what might break.
- New fixtures come only from a real break: an input that made a real run fail. It is named `break-<short-name>` and stays forever. That's for whoever fixes the break, not for this skill.

## 5. Test the tracer

Test first, like /bones:

1. `doctor` passes on this machine.
2. `fixtures` runs end to end and returns JSON with `ok: true` (stubs allowed).
3. `check` returns `ok: false` and a useful `next` when you hand it a copy of the output with one decided property broken (e.g. the CRS). This tests the checker, not the pipeline.

Tests live in `tracer/test_tracer.py`.

## 6. Leave a note for agents

Write `.claude/skills/trace-<project>/SKILL.md`, at most 20 lines, for an agent that has never seen this repo:

- what the tracer proves
- the four commands, one line each, plus `--help`
- "Done means `fixtures` exits 0. Paste its JSON as evidence."
- "A real break → add it as a `break-<name>` fixture before fixing."

## 7. Ship

All tests pass → commit with a one-line message. Report in 5 lines or less: wrapper or built, stages (real vs stub), checks and their sources, fixtures, open lines in `OPEN.md`.

## Never

- Make up edge cases, hostile inputs or expected values.
- Write a check with no source.
- Edit the project's existing CLI.
- Build algorithm logic. Stubs only, in the right shape.
- Add a dependency the project doesn't already have.
- Stop to ask about anything that can go in `OPEN.md`.
- Pad. If a sentence can go, cut it.
