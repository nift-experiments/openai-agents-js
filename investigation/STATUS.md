# Migration status

Status: **certification campaign complete** (2026-12-24). Repository `openai-agents-js` builds cleanly, verifies with 0 issues, and has final certification evidence under `evidence/certification/`.

- Final commit: recorded by campaign.
- Warm full median (10): 5.83 s / warm RSS 48.5 MiB; cold 46.91 s; no-change 1.46 s; guide edit 3.25 s; translation edit 3.13 s.
- Verification: 0 issues; routes 5,153; link occurrences 175,960 (local internal 60,905; missing targets 0, missing anchors 0).
- Semantics: see `investigation/CERTIFICATION.md`; Python object-level missing/extra symbols 0 and semantic differences 0 after documented normalization; TS page-level differences are reviewed/classified; residual anchor exceptions and presentation differences are disclosed in `KNOWN-DIVERGENCES.md`.
- Differential/recovery: True; agent task suite: True.
- Documentation and reports: README, CERTIFICATION.md, KNOWN-DIVERGENCES.md, CI-PILOT.md, MAINTENANCE-SECURITY.md, lab report.
- No OpenAI contact/issues/PRs. Temporary certification Linodes deleted.
