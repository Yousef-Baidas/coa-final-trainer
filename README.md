# CE201 · COA Final Trainer

A single-file, mobile-friendly study app for the **CE201 Computer Architecture & Organization** final
(Patterson & Hennessy, *Computer Organization & Design*, 5th ed — MIPS).

**Live:** https://yousef-baidas.github.io/coa-final-trainer/

## Modes
- **Learn** — tap-to-expand explanations for Ch1–Ch4 (number representation, MIPS ISA incl. functions/stack,
  ALU & IEEE-754, single-cycle datapath, pipelining & hazards).
- **Practice** — ~20 procedural generators producing *endless, correct-by-construction* drills
  (binary/hex, two's complement, sign extension, R/I-type encoding, branch targets, IEEE-754 encode/decode,
  pipeline cycle counts, hazard identification), with streak tracking.
- **Quiz** — pick chapters / length / source, auto-graded for typed-input & MCQ, reveal-and-self-grade for
  open code & pipeline questions, scored results. Includes a curated bank of 213 verified questions.

## Notes
- One self-contained `index.html` — no build step, no dependencies, works fully offline once loaded.
- Fonts load from Google Fonts when online and fall back to a monospace stack offline.

Built as exam prep; not affiliated with the course. Lecture slides are **not** included (copyright).
