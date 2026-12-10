# Adrian Luke Labasan

Computer Science student in Ilocos Norte, Philippines. I build software for local
institutions — public high schools, a college CTF programme — and for people who ask me for
it, including a commissioned accessibility app for special-needs learners. Everything below
is checkable in a commit history.

## Timeline

- **2022, grade 11** — QR attendance for my class in Python, then ported to C++ with CMake,
  jansson and OpenXLSX ([`qrar`](https://github.com/lukexodus/qrar),
  [`qrar-cpp`](https://github.com/lukexodus/qrar-cpp)).
- **2022** — *Hanapsalita*, a hand-coded Tagalog word finder in PHP. It ranked at the top of
  Google for its use case, then became redundant when LLMs made lookup free.
- **2023** — attendance, grades and inventory portals deployed at two public high schools
  (CBNHS Poblacion, General Artemio Ricarte SHS). Hand-coded, before I used agents.
- **2025** — Hack4Gov regional CTF, 1st runner-up.
- **2026** — Hack4Gov regional champion, national qualifier; founded my college's training
  programme.
- **2026** — [`batac-dms`](https://github.com/lukexodus/batac-dms), document workflow for a
  city legislature. OJT team work: we built the initial system, another team continued it.

## Work that reached real users

| Work | What it is |
| --- | --- |
| School portals | Express + MongoDB + React, 71 endpoints across attendance, grades, inventory and sections. Deployed at two high schools; now being hardened (below). |
| [`ccis-ctfd`](https://github.com/lukexodus/ccis-ctfd) | CTFd deployment behind Hack4Gov training events: challenge authoring, scoring, event ops. |
| [`batac-dms`](https://github.com/lukexodus/batac-dms) | Numbering, routing, deadlines and audit history for a legislature. TypeScript modular monolith on PostgreSQL. **Team project (OJT)** — initial system only. |

## In progress

Nothing here is finished.

- **Hardening the school portals.** They hold real student data and I wrote them with no
  tests, no CI and secrets in the repo. Adding characterization tests over all 71 endpoints,
  an authorization matrix with a route-coverage gate, migrations, and a deploy path a school
  IT coordinator can run. A leaked JWT signing key I found there is fixed, with a
  [postmortem](https://github.com/lukexodus/pob-students-portal/blob/main/SECURITY-postmortem-2026-12.md)
  and a regression test.
- **`cueline`** — Rust runtime for small-venue live production: op-log replication with
  resume, a monotonic cue clock, a fuzzed wire protocol, one binary a volunteer can open.
- **`assay`** — evaluation harness for small CPU models: constructed ground truth, bootstrap
  intervals, byte-reproducible ledgers.

## Academic work

Coursework, kept public as a reference. Not maintained, not production.

- [`dcrlm`](https://github.com/lukexodus/dcrlm) — Lamport clocks, a lock server, a naming
  server, and tests for each.
- [`minicalc`](https://github.com/lukexodus/minicalc) — lexer, precedence-aware
  recursive-descent parser, checked-arithmetic AST evaluator.
- [`ccis-heat-load-backup-sim`](https://github.com/lukexodus/ccis-heat-load-backup-sim) —
  time-stepped model of a building's power demand under heat, used to size solar and battery
  backup.
- [`inabel-pattern-identifier`](https://github.com/lukexodus/inabel-pattern-identifier) —
  Prolog expert system identifying 22 Ilocano weaving patterns.

## Private tooling

[`loom`](https://github.com/lukexodus/loom) is my daily driver; the source is private, the
design is not: four layers with dependencies enforced by `import-linter`, `Capabilities`
records instead of per-provider branches, one pipeline SDK feeding several products, offline
tests. Happy to walk through it.

## Assessment

TOPCIT — **600 / 1000**, Level 3 (Competent, 400–649).

## Tools

Python (FastAPI, Pydantic, pytest) · TypeScript (React, Svelte, Node) · Rust · C/C++ (CMake,
OpenCV) · Prolog · PostgreSQL, MongoDB, SQLite · Docker · Linux

## Notes

- Academic work is separated on purpose: coursework shows fundamentals, client work shows
  shipping.
- Roles are stated per item. Where I was one of several people, it says so.
- [`loom-outputs`](https://github.com/lukexodus/loom-outputs) — public mirror of study
  material the pipeline generated.
