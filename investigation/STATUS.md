# STATUS.md — openai-agents-js

## Phases

| Phase | Status | Evidence |
|---|---|---|
| 1 Baseline frozen | done | `investigation/BASELINE.md`, `baseline/routes.txt`, `evidence/baseline/` |
| 2 Parity contract + verification | done | `investigation/PARITY-CONTRACT.md`, `scripts/verify.py`, `investigation/verification-report.json` |
| 3 Nift structure + compatibility | done | `scripts/prepare.py`, `scripts/build.py`, `.nift/config.json` |
| 4 Shared shells/templates/assets | done | `templates/page.html`, `public/assets/`, `assets-src/` (agents) |
| 5 Authored content preserved | done | `upstream/`; no source rewrites |
| 6 Functional/source parity | done | component adapter/TypeDoc (TS) or Griffe/Markdown/Mermaid/annotations/source links (Python) |
| 7 Route/content/structure/browser verification | done | `scripts/verify.py` (0 issues), Playwright/axe/Lighthouse evidence |
| 8 Incremental correctness + repeats | done | `scripts/benchmark.py`, `evidence/benchmarks/nift-v420.json` |
| 9 Optimisation/parity campaign | done | `investigation/OPTIMISATION.md`, `evidence/benchmarks/round2-suite.json` |
| 10 Reports/publication | done | README, lab report, investigation documents, evidence, committed |

## Current state — round two

- Exact routes: 5,153 HTML pages; verification passed with 0 issues, 0 axe-core violations on sampled browser pages, 0 console errors/overflow.
- Cold clean: 36.96 s / 930.9 MiB max RSS; warm full median 3.22 s / 35.2 MiB; no-change median 0.57 s (three repeats each). Upstream warm median 211.97 s / 3140 MiB.
- Incremental medians: guide 1.51 s, translation 1.38 s, template 3.29 s, CSS 3.53 s, navigation 1.74 s, API docstring 5.92 s, signature 5.71 s, add public export 6.31 s.
- Dev loop: `scripts/dev.py` starts 0.80 s, edit-to-DOM 1.84 s median (full-page live reload, not HMR). nginx wrk home 56517 req/s vs upstream 10499; Lighthouse home/guide 100/100/100/100/100/100/100/100.
- Relocated cross-machine no-op: 1.60 s, 0 changed HTML; res recommended mode `hash` committed.
- Known divergences and limitations: `investigation/KNOWN-DIVERGENCES.md`.
