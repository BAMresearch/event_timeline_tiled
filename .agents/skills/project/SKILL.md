---
name: project
description: "What is specific to event_timeline_tiled: where to start, its commands and checks, the read-only and layout boundaries, the Grafana rules, contracts and fixtures, versioning before v1.0, its place in Brian's Scattered Brain, and the gotchas. Read it with the `guidelines` skill before the first change; where it says more than the shared skills, it wins."
---

# event_timeline_tiled

This skill belongs to this repository; the baseline sync never changes
it. Keep it short and current: rewrite what is out of date.

## Start here

- Status: prototype.
- Current state and plan: `docs/design/plan.md` (its status line and
  steps); decisions in `docs/design/decisions.md`.
- Architecture: `docs/technical/architecture.md`.
- Contracts: the processing-run contract `docs/design/processing-runs.md`,
  presets `docs/design/presets.md`, endpoints `docs/technical/endpoints.md`.

## Commands and checks

- Set up: `uv sync --locked --group dev --group test --extra testing`
- Focused tests: `uv run --locked pytest tests/PATH -q`
- Full checks, before reporting work as done or opening a pull request:
  - `uv run --locked ruff check .`
  - `uv run --locked ruff format --check .`
  - `uv run --locked mypy src`
  - `uv run --locked pytest` (about a minute; starts a throwaway
    PostgreSQL with `docker` or `podman`)
  - `uv run --locked mkdocs build --strict`
  - the dashboards: after editing `grafana/generator/`, run
    `uv run --locked python grafana/generator` and commit the JSON; a test
    fails if they differ.
- Architecture check:
  `sh .agents/skills/documentation/check-architecture.sh 20 docs/technical/architecture.md`
- When a claim depends on a Tiled, Bluesky, event-model, Grafana or
  Infinity version, check it against that version's source or
  documentation and say which version you checked.

## Boundaries

- **Read-only in operation:** the adapter and dashboards never write to
  Tiled, never start acquisition or processing, and never control a queue.
  Queue status is read only through the adapter's read-only wrapper around
  `bluesky-queueserver-api`; do not call the API directly or widen the
  wrapper. Tests and the demo stack write only to disposable catalogues
  they create themselves.
- **One module knows the Bluesky-in-Tiled layout** (run container,
  start/stop metadata, streams, columns) and the catalogue-specific query
  choices (PostgreSQL JSONB containment versus SQLite fallbacks): `layout.py`.
  Other code goes through it. Never use `Contains` for UID membership: it
  is substring matching. Never fetch runs one by one where a paged search
  returns their metadata.
- **Run state is defined in one place** (`run_state.py`): recorded status
  (from the stop document), inferred activity (last event, possibly
  stalled) and source health are kept apart and never conflated. An open
  run is never reported as running.
- **Instrument-agnostic:** instrument-specific choices (views, streams,
  fields, stall thresholds) live only in the view table (`views.py`). The
  timeline, clips and endpoints never test for an instrument name;
  instruments without an entry get the generic fallback view.
- **Grafana stays declarative:** dashboards and provisioning are JSON/YAML
  in `grafana/`, and every panel query goes to the adapter with Infinity's
  backend parser. Filtering, grouping, lane and sub-lane allocation and
  reshaping belong in the adapter, with tests. The only permitted dashboard
  transformation is "Partition by values" on the adapter's final `lane`
  column. Dashboards test view kinds, never instrument names. Direct
  Infinity-to-Tiled experiments are throwaway and stay outside the
  repository.
- Pin Grafana and every plugin version; install plugins at image build
  time. No anonymous Grafana access.
- How runs are written (start-document keys, `TiledWriter` set-up) belongs
  in the instrument repositories; how processing runs are produced belongs
  in MoDaCor and MoDaCor-examples. Fixes to dependencies go upstream. This
  repository documents what it expects and tolerates runs that lack it.
- Credentials: the Tiled credentials and Grafana secrets come from the
  environment or key files, never reach the browser, and Grafana's HTML
  sanitising is never disabled globally.
- Use `attrs` classes with validators for configuration and data
  containers, not `dataclasses`.
- **Contracts:** presets, the view table and the adapter endpoints. Do not
  change the meaning of an existing key or field; add one or version it,
  keep older files loading, and update the contract documentation and
  `docs/technical/migrations.md` with the change.

## Tests and fixtures

- Acquisition fixtures: runs written by a real `RunEngine` with `ophyd.sim`
  devices through `TiledWriter`. Processing fixtures: valid `event_model`
  documents written through `TiledWriter` per the processing-run contract.
  No hand-made imitation Tiled trees.
- Search behaviour is tested on PostgreSQL as well as SQLite; the
  PostgreSQL tests are required.

## Hardware

No hardware access. The demo stack's queue driver controls only the demo's
own disposable RE Manager, never an instrument's.

## Git

- Push to branches other than `main`; the maintainer merges.
- Until v1.0, incompatible contract changes are released as minor
  versions. Never write `type!:` or `BREAKING CHANGE:` in commit messages;
  document the change in `docs/technical/migrations.md` instead.

## Knowledge

- Project bundle: not yet created.
- In Brian's Scattered Brain: `bundle/programming/event-timeline-tiled.md`
  (describes commit d16f233 of 2026-11-28).

## Gotchas

One line each: what goes wrong, and what to do instead.

- Grafana's `${__from}`/`${__to}` are milliseconds; Infinity queries pass
  times with `${__timeFrom:date:seconds}` / `${__timeTo:date:seconds}`.
  Only `/clips/frame` uses milliseconds (Grafana time fields).
