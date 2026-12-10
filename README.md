# Adrian Luke Labasan

Software engineering student in Ilocos Norte, Philippines. I build software for local
institutions — public high schools, a city legislature — and I write interpreters,
distributed locks and physics simulations so the fundamentals stay honest.

Most of what follows is verifiable by clicking a commit history. That is deliberate.

## Timeline

- **2022, grade 11** — QR attendance for my own class in Python; the following year a C++
  port with CMake, jansson and OpenXLSX ([`qrar`](https://github.com/lukexodus/qrar),
  [`qrar-cpp`](https://github.com/lukexodus/qrar-cpp)).
- **2022** — *Hanapsalita*, a hand-coded Tagalog word finder in PHP. It ranked at the top of
  Google for its use case, then became redundant when LLMs made lookup free. The first time
  a product of mine lost its moat — and the reason I now build things with a measurement
  story rather than a content story.
- **2023** — attendance, grades and inventory portals deployed at two public high schools
  (CBNHS Poblacion and General Artemio Ricarte SHS). Hand-coded, before I used agents for
  anything.
- **2025** — Hack4Gov regional CTF, 1st runner-up.
- **2026** — Hack4Gov regional champion, national qualifier. Founded my college's Hack4Gov
  training programme and ran its competitions.
- **2026** — document management and workflow for a city legislature
  ([`batac-dms`](https://github.com/lukexodus/batac-dms)): began as OJT work with my team
  during my internship; a later team continued it, so I describe my part as the initial
  system, not the finished one.

## Work that reached real users

| Work | What it is |
| --- | --- |
| [`batac-dms`](https://github.com/lukexodus/batac-dms) | Document numbering, routing, deadlines and audit history for a city legislature. TypeScript modular monolith on PostgreSQL. **Team project (OJT):** I built the initial system with my team; another team continued it. |
| [`ccis-ctfd`](https://github.com/lukexodus/ccis-ctfd) | CTFd deployment used to run Hack4Gov training events: challenge authoring, scoring, event operations. |
| School portals | Express + MongoDB + React, 71 endpoints across attendance, grades, inventory and sections. Deployed at two high schools; source is public, currently being hardened and documented (below). |

## Status: in progress

No claims here yet — these are works in progress, not finished projects.

1. **Hardening the school portals.** They hold real student data at two schools and were
   written by me with no tests, no CI and secrets in the repo. Adding characterization
   tests over all 71 endpoints, an authorization matrix with a route-coverage gate,
   migrations to replace eight ad-hoc scripts, and a deploy path a school IT coordinator
   can run unaided. Also: a postmortem for the leaked JWT signing key I found and fixed.
2. **`cueline`** — a local-first show-control runtime in Rust for small-venue live
   production: op-log replication with resume, a monotonic cue clock, a fuzzed wire
   protocol, and a single binary a volunteer can double-click.
3. **`assay`** — an evaluation harness for structured extraction with small CPU models:
   constructed ground truth, bootstrap confidence intervals, and byte-reproducible
   ledgers, because most published model comparisons cannot be re-run.

## Academic work

Coursework, kept public because the code is a useful reference. Labelled honestly: not
maintained, not production software.

- [`dcrlm`](https://github.com/lukexodus/dcrlm) — distributed mutual exclusion with Lamport
  logical clocks, a lock server, a naming server, and tests for the clock, framing and
  naming paths. Standard library only.
- [`minicalc`](https://github.com/lukexodus/minicalc) — interpreter for a small arithmetic
  language: hand-written lexer, precedence-aware recursive-descent parser, checked 32-bit
  AST evaluator, caret diagnostics.
- [`ccis-heat-load-backup-sim`](https://github.com/lukexodus/ccis-heat-load-backup-sim) —
  physics-based, time-stepped model of a building's electricity demand under extreme heat,
  used to size solar and battery backup. Reproducible scenarios, pytest, Ruff.
- [`inabel-pattern-identifier`](https://github.com/lukexodus/inabel-pattern-identifier) —
  expert system identifying 22 traditional Ilocano weaving patterns, with a Prolog rule
  engine behind a Flask interface.

## Private tooling

[`loom`](https://github.com/lukexodus/loom) is my daily driver and its source is private;
the design is what is interesting. Four layers with dependencies enforced by
`import-linter` contracts, proxies and `Capabilities` records instead of per-provider
`if` branches, one pipeline SDK feeding several products, and an offline test suite
across every layer. I am happy to walk through it in an interview.

## Assessment

TOPCIT (Test of Practical Competency in IT) — **600 / 1000**, Level 3 (Competent), the band
described as addressing technical and business problems at university-graduate level. Most
recent sitting.

## Tools I reach for

Python (FastAPI, Pydantic, pytest, Ruff, pyright) · TypeScript (React, Svelte 5, Node) ·
Rust · C and C++ (CMake, OpenCV) · Prolog · PostgreSQL, MongoDB, SQLite · Docker · Linux

## Notes

- The academic section is separated on purpose: coursework answers "did they learn the
  fundamentals", client work answers "can they ship to people who depend on it".
- Roles are stated per item. `batac-dms` was OJT team work continued by another team; the
  school portals were solo commissioned work. Where I was one of several people, the line
  says so.
- [`loom-outputs`](https://github.com/lukexodus/loom-outputs) is a public mirror of study
  material generated by the pipeline — readable without any setup.
