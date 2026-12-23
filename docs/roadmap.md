# ClearView — roadmap

**Status:** current, 2026-12-23. Dependency-ordered phases from corpus clean-up through public launch.
**Author:** Gemini (Neon), 2026-12-11; revised by Claude for the move, 2026-12-23 · **Gate:** the owner (Scotty)
**Read first:** `docs/northstar.md` (invariants 1–6), then `docs/architecture.md` (shape and rulings R1–R8).

---

## 1. How this document works

Phases are **dependency-ordered, not calendar-ordered.** A phase is complete only when every line of its exit gate passes with measured output. Phase numbers are never renumbered or reused.

## 2. Critical path at a glance

```
P0 Corpus hygiene and companion craft essay       (complete)
  └──► P1 Static site, chapbook and recording kit (built; owner's phone sign-off not recorded)
         └──► P2 Polish and booklet               (built; owner's ratification not recorded)
                └──► P3 Human audio and publishing (published; audio waits on owner question 2)
```

## 3. Phases and exit gates

### P0 — Corpus hygiene and applied craft

**Goal:** Keep `ClearView_v4_0.md` and `WordsOfJesus` free of retracted v3.3 echoes, add *What Corruption Costs a Craft*, and establish the non-destructive enrichment contract.
**Depends on:** nothing.

**Exit gate**
- The v3.3 convergence note is archived in `WordsOfJesus/docs/history/` with a superseded banner.
- `WhatCorruptionCostsACraft_v1_0.md` is drafted under `[E]`/`[I]`/`[S]` labels with a steelman section.
- `WordsOfJesus/tools/enrich.py validate` exits `0` with 329/329 parity and complete `spoken_text`.

### P1 — Interactive reading experience, chapbook and recording kit

**Goal:** Build the zero-dependency, fail-closed static site, continuous read and listen mode, print chapbook and narration kit.
**Depends on:** P0.

**Exit gate**
- `python3 site/build.py` exits `0` and its output is deterministic (invariants 1, 2, 5, 6).
- `node --check site/src/app.js` exits `0`.
- `python3 -m pytest -q site/tests` passes.
- The owner has inspected the live site on a phone: both themes, Verify Drawer, Honesty Filter, Continuous Listen, print preview.

### P2 — Polish, ClearView booklet and remaining verification

**Goal:** Close findings from the phone inspection, add the print-ready ClearView booklet, and promote high-priority Luke and John passages in `WordsOfJesus` from `draft` to `verified`.
**Depends on:** P1.

**Exit gate**
- `dist/clearview-booklet.html` is generated deterministically and covered by tests.
- All phone findings from P1 are resolved and re-checked.
- The three steering documents are ratified by the owner.

### P3 — Human audio narration and public deployment

**Goal:** Record and wire real human narration through `site/src/audio-manifest.json`, and publish `site/dist/`.
**Depends on:** P2 and owner questions 2 and 3 (`docs/architecture.md` §6).

**Exit gate**
- At least one full act, or a flagship set of passages, is recorded in a human voice, validated by the build, and plays in mobile and desktop browsers.
- The site is published with no third-party trackers or cookies (invariant 4).
- The public `manifest.json` matches the build from `main`.

## 4. Reconciliation — plan versus built

| Phase | Built | Still owed for the exit gate |
|---|---|---|
| **P0** | All three gate lines | — |
| **P1** | Site, exporters, six surfaces, build, UI and browser tests | Owner's sign-off on a phone |
| **P2** | Booklet, search, deep links, bookmarks, offline install, corrections register | Owner's sign-off and ratification |
| **P3** | Audio hook and recording kit; publishing workflow with checks on both domains | Human audio; first publish from this repository, so the live edition matches `main` |

## 5. Amendments

| Date | Section | Change | Rationale |
|---|---|---|---|
| 2026-12-23 | all | Moved from GalacticChristianity with the site; reconciliation updated to what is on `main`. | The build and refinement pull requests there had merged and the site was live, which the earlier table did not show. |
| 2026-12-11 | §4 | Updated P1 and P2 reconciliation. | Kept in step with the build. |
| 2026-12-11 | — | Initial roadmap authored. | Sequenced P0–P3 with checkable exit gates. |

Earlier versions of this document are in the GalacticChristianity repository's history.
