# Adrian Luke Labasan

Computer Science student at the College of Computing and Information Sciences, Mariano
Marcos State University. I build software for local institutions — public high schools, a
city legislature, my college's CTF programme — and for people who ask me for it, including a
commissioned accessibility app for special-needs learners.

## Timeline

- **2022, grade 11** — my research project: QR attendance for my class, in Python and later in
  C and C++ (academic work below).
- **2022** — *Hanapsalita*, a hand-coded Tagalog word finder in PHP. It ranked at the top of
  Google for its use case, then became redundant when LLMs made lookup free. The source is
  public, and so is the postmortem of a database password I had committed to it.
- **2022, grade 12** — attendance, grades and inventory portal, hand-coded before I used
  agents: written for CBNHS Poblacion, put into service at General Artemio Ricarte SHS. The
  repositories were published the following year.
- **2023, first year of college** — 1st place, college-wide web development competition.
- **2024, second year** — 3rd place, college coding competition.
- **2025** — Hack4Gov regional CTF, 1st runner-up.
- **2026** — Hack4Gov regional champion, national qualifier; founded CCIS's Hack4Gov training
  programme.
- **2026** — [`batac-dms`](https://github.com/lukexodus/batac-dms), document workflow for a
  city legislature. OJT team work: we built the initial system, another team continued it.

## Work that reached real users

| Work | What it is |
| --- | --- |
| [*Hanapsalita*](https://github.com/lukexodus/hanapsalita.com) | Tagalog word finder, hand-coded in PHP (2022). At its peak it averaged around **10,000 users a month**. Retired: LLMs made lookup free. Source published, with the postmortem of a credential that was committed to it. |
| School portals | Express + MongoDB + React, 71 endpoints across attendance, grades, inventory and sections. In service at GARSH; no longer running. |
| *fun*, commissioned | Desktop app for a special education classroom: short focus, movement and calming activities chosen per student from a sensory profile, with records kept locally. Commissioned by a student teacher, who now owns the code — so it is not public. Used in special education. |
| [`ccis-ctfd`](https://github.com/lukexodus/ccis-ctfd) | CTFd deployment behind Hack4Gov training events: challenge authoring, scoring, event ops. |
| [`batac-dms`](https://github.com/lukexodus/batac-dms) | Numbering, routing, deadlines and audit history for a legislature. TypeScript modular monolith on PostgreSQL. **Team project (OJT)** — initial system only. |

## Academic work

Coursework, kept public as a reference. Not maintained, not production. Third-year items
together, then fourth.

- [`qrar`](https://github.com/lukexodus/qrar) and
  [`qrar-cpp`](https://github.com/lukexodus/qrar-cpp) — a QR code attendance recorder in
  Python, syncing to Google Sheets with email notifications, then rewritten in C and C++ with
  CMake, jansson and OpenXLSX. *Practical Research, grade 11.*
- [`codemight`](https://github.com/daawaan4x/codemight) — a coding-education platform in
  Next.js, built by a three-person team. My own fork is an unmodified mirror, so the link goes
  to the shared repository. *Web Development & Programming, second year.*
- [`dcrlm`](https://github.com/lukexodus/dcrlm) — Lamport clocks, a lock server, a naming
  server, and tests for each. *Computer Networking, third year.*
- [`bureaucratic-dead-end-detector`](https://github.com/lukexodus/bureaucratic-dead-end-detector)
  ([live](https://lukexodus.github.io/bureaucratic-dead-end-detector/)) —
  Philippine benefit requirements as a dependency graph (92 nodes, 129 edges, 11 goals), with a
  cycle check and fixed-point reachability showing which documents you can actually reach.
  *Automata Theory, third year.*
- [`bhw-allocation`](https://github.com/lukexodus/bhw-allocation)
  ([live](https://lukexodus.github.io/bhw-allocation/)) — integer-programming model allocating
  Barangay Health Workers across Batac City's 43 barangays under the RA 7883 staffing ratios.
  *Operations Research, third year.*
- [`chenda`](https://github.com/lukexodus/chenda) — marketplace for perishable goods that ranks
  listings by a proximity-freshness score. TypeScript, PostgreSQL, containerised. *Software
  Engineering, third year.*
- [`inabel-pattern-identifier`](https://github.com/lukexodus/inabel-pattern-identifier) — Prolog
  expert system identifying 22 Ilocano weaving patterns. *Artificial Intelligence, third year.*
- [`minicalc`](https://github.com/lukexodus/minicalc) — lexer, precedence-aware recursive-descent
  parser, checked-arithmetic AST evaluator. *Programming Languages, fourth year.*
- [`ccis-heat-load-backup-sim`](https://github.com/lukexodus/ccis-heat-load-backup-sim) —
  time-stepped model of a building's power demand under heat, used to size solar and battery
  backup. *Modelling and Simulation, fourth year.*

## Assessment

TOPCIT (Test of Practical Competency in IT), sat 10 December 2025 — **600 / 1000**,
Level 3 (Competent, 400–649), 48 of 65 items correct.

The same report puts that in context: the all-examinee average is **233.6** and the top-10%
benchmark is **568.5**. Strongest areas were software engineering (83% against a 22% cohort
average) and technical communication and project management (93% against 35%).

## Tools

Python (FastAPI, Pydantic, pytest) · TypeScript (React, Next.js, Svelte, Node) · Rust ·
C/C++ (CMake, OpenCV) · Prolog · PostgreSQL, MongoDB, SQLite · Docker · Linux

## Notes

- Academic work is separated on purpose: coursework shows fundamentals, client work shows
  shipping.
- Roles are stated per item. Where I was one of several people, it says so.
- [`loom-outputs`](https://github.com/lukexodus/loom-outputs) — public mirror of study
  material the pipeline generated.
