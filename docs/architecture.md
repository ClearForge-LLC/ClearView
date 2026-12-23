# ClearView — architecture

**Status:** current, 2026-12-23. Describes the document and the zero-dependency static site, chapbook, booklet and recording kit built from it under `site/`.
**Author:** Gemini (Neon), 2026-12-11; revised by Claude for the move, 2026-12-23 · **Gate:** the owner (Scotty)
**Read first:** `docs/northstar.md`, which defines invariants 1–6. Sequencing and exit gates live in `docs/roadmap.md`.

---

## 1. How to use this document

This document owns the shape of the repository, measured ground truth, rulings with their reasons, cross-repo seams, and open questions. Invariants are defined in `docs/northstar.md` §4 and cited here by number only.

**Divergence rule:** any architectural deviation is recorded as a dated row in §7. Undocumented drift is a defect.

## 2. Ground truth — measured, not assumed

Measured 2026-12-23 with Python 3.13 and Node 22, against GalacticChristianity `488f13b` and WordsOfJesus `a858eb2`:

| Fact | Measured result |
|---|---|
| Passage and enrichment parity | 329/329 bound 1:1; `122` verified, `207` draft |
| Clean `spoken_text` coverage | 329/329 |
| Linked material | `12` misunderstandings, `105` OT echoes, `5` reading paths |
| ClearView parsed structure | `19` labelled sections, `9` §21 retractions, `11` glossary terms |
| Build output | `22` files, byte-identical to the edition committed in GalacticChristianity at `488f13b` |
| Build and integrity tests | `38` passed |
| UI rendering test | passed |
| Human audio recordings | none yet; browser speech preview active |
| Publishing | Cloudflare Pages direct upload to `clearview.clearforge.dev` and `woj.clearforge.dev`, always both together (R8). By hand; the automatic route is off (`site/DEPLOYMENT.md`) |

The browser regression test needs Google Chrome and runs in CI.

## 3. Shape — inputs and static build pipeline

```
  ClearView (this repo)        GalacticChristianity (pinned)     WordsOfJesus (pinned)
  ├── ClearView_v4_0.md        └── docs/                         ├── data/passages.jsonl
  └── site/src/                    ├── WhatCorruptionCosts*.md   ├── data/enrichments.jsonl
      ├── audio-manifest.json      └── GalacticChristianity_     ├── data/ot_sources.json
      └── corrections.json             v1_0.md ([S])             ├── docs/one-thing.md
              │                              │                   └── docs/notes/misunderstandings-*.md
              └──────────────────────────────┼──────────────────────────────┘
                                             ▼
                      site/build.py  (Python 3 stdlib, fail-closed)
                      ├── validates 1:1 UUID/ref parity and spoken_text
                      ├── enforces [E]/[I]/[S] labels, §20 links, 9 retractions
                      ├── validates audio-manifest.json UUIDs and act keys
                      └── stamps ?v= hashes and the network-first sw.js
                                             │
                                             ▼
                      site/dist/  (deterministic, zero-tracking static bundle)
                      ├── index.html, styles.css, app.js, print.js, sw.js, icons, _headers
                      ├── data/site-data.json, data/audio-manifest.json
                      ├── chapbook.html, clearview-booklet.html, recording-kit/*
                      └── manifest.json  (SHA-256 of every input and output)
```

### Surfaces in `site/src/app.js`

1. **Heard vs. Page (`#front-door`):** misquoted sayings and ClearView §20 teachings, with zoom-out cards.
2. **One Thing (`#one-thing`):** guided entry essay and the King and His Kingdom reading path.
3. **The Voice (`#voice`):** Continuous Read / Listen, and Study Cards with the 3-Layer Verify Drawer.
4. **ClearView v4.0 (`#clearview`):** `[E]` / `[I]` / `[S]` / `Steelman` filters, glossary popovers, linked passages.
5. **Craft & Horizon (`#craft`):** the companion essays beside *Galactic Christianity*, badged `[S]` (invariant 3).
6. **Retractions (`#retractions`):** the §21 retractions, the corrections register and live input hashes (invariants 2 and 6).

## 4. Architectural rulings in force

| ID | Ruling | Rationale | Invariants |
|---|---|---|---|
| R1 | Zero-dependency Python 3 stdlib for the build and export scripts | Removes third-party build supply-chain drift; builds stay deterministic and fast. | 5, 6 |
| R2 | Vanilla HTML5, CSS3 and ES Modules for `site/src/` (no framework, bundler or analytics) | Fast load, zero tracking, native print and audio APIs. | 4, 6 |
| R3 | Cross-repo read-only contract: `site/build.py` reads `../GalacticChristianity` and `../WordsOfJesus` and never writes to them. CI checks both out at fixed commits. | Each source stays sovereign; a change there reaches the site only through a reviewed pin. | 5 |
| R4 | Dual-backend audio controller driven by `site/src/audio-manifest.json` | Readers can listen now through browser speech; human narration drops in with no code change. | 4, 5 |
| R5 | `ClearLens` stays out of `site/build.py` and `site/src/` | Preserves the boundary between exegesis and speculative ML geometry. | 3 |
| R6 | `site/dist/` is generated build output, never hand-edited | Prevents divergence between source and published HTML. | 5, 6 |
| R7 | The site and the ClearView document share this repository; the document is read from the repository root, with no copy elsewhere | One master copy cannot drift from itself. | 5 |
| R8 | `clearview.clearforge.dev` and `woj.clearforge.dev` are one release: same commit, published together, rolled back together, moved together | They are two views of one build. The Words of Jesus page links to every passage on ClearView, so changing one alone can break or contradict the other. | 5, 6 |

## 5. Seams and boundaries

| Seam | Kind | Enforcement | Invariant |
|---|---|---|---|
| `WordsOfJesus/data/` → `site/build.py` | Read-only data contract | 1:1 UUID and reference check; refuses missing `spoken_text` on chapbook and kit export | 5 |
| `GalacticChristianity/docs/` → `site/build.py` | Read-only text contract | Fails closed on a missing or empty essay | 5 |
| `ClearView_v4_0.md` → `site/build.py` | Epistemic contract | Fails closed if any §1–§19 heading lacks a label, any §20 link breaks, or §21 has fewer than 9 retractions | 1, 2 |
| `src/audio-manifest.json` → `site/build.py` | Asset contract | Fails closed on unknown act keys or passage UUIDs | 5 |
| `site/dist/` → public reader | Trust boundary | No external scripts, fonts or trackers; SHA-256 `manifest.json` shown in the UI | 4, 6 |

## 6. Open questions

Numbers are kept from the first version.

| # | Question | Decider | State |
|---|---|---|---|
| 1 | Public domain name and hosting | Owner | Settled: Cloudflare Pages, `clearview.clearforge.dev` and `woj.clearforge.dev` |
| 2 | Who records the human narration | Owner | Open; blocks the P3 audio milestone |
| 3 | Whether `site/dist/` should be built in CI and no longer committed | Owner | Open; committed for now, and CI proves it matches the sources |
| 4 | Whether the site stays in GalacticChristianity | Owner | Settled 2026-12-23: it moved here |
| 5 | License for the document and the code | Owner | Code: settled 2026-12-23, Apache License 2.0. Writing: open; all rights reserved for now |

## 7. Amendments

| Date | Section | Change | Rationale |
|---|---|---|---|
| 2026-12-23 | §6 | The code and tooling are licensed under Apache 2.0. The license text sits in `LICENSES/`, not at the repository root, so GitHub does not label the papers as open source. | The owner's decision; the writing quotes modern Bible versions whose terms have to be settled first. |
| 2026-12-23 | §2, §4 | Added R8: the two public addresses are one release. Publishing row updated after the first publish from this repository. | The owner's ruling: the two sites come from the same source and stay together. |
| 2026-12-23 | §3 | The manifest and booklet now name the document, the audio manifest and the corrections register as `ClearView/`. | Follows the row below; reaches the live sites with the next edition. |
| 2026-12-23 | all | Moved from GalacticChristianity with the site. Added R7, extended R3 to the essays, re-measured §2, settled questions 1 and 4, added question 5. | The repository name now matches the site, and the site no longer lives inside one of its own sources. |
| 2026-12-23 | §3 | The published manifest and booklet still name the document, the audio manifest and the corrections register with their old `GalacticChristianity/` prefix. | Kept so the move changes no published byte. Renamed since; see above. |
| 2026-12-11 | §2, §3, §6 | Added the ClearView booklet, network-first `sw.js`, installable PWA, global search, deep links and bookmarks. | Completed P2 deliverables. |
| 2026-12-11 | — | Initial architecture authored. | Recorded ground truth, rulings R1–R6, seams and open questions. |

Earlier versions of this document are in the GalacticChristianity repository's history.

## 8. Security posture

The public site is a static bundle with no accounts, no database, no server-side execution, and no third-party scripts, fonts or analytics (invariant 4). The build uses only the Python standard library, HTML from source data is escaped, and every input and output is recorded by SHA-256 in `dist/manifest.json` (invariant 6). A Content Security Policy ships in `_headers`. Publishing credentials live only in the protected deployment environment; pull request checks never see them.
