# HANDOVER — ROOT Reference Guide (pinned core subset) (faithful)

## Status: verified migration complete for declared scope

- Pinned upstream: https://github.com/root-project/root @ `5a24534344ecfc010308504c07caa97495aa58d6`.
- Nift: certified v4.24.0, binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`, no core modifications.
- Verification: Round 2 base: 0 issues (1,926/1,926 compounds, 1,935 API pages, 0 rebuilt no-change); expanded scope: 2,999/2,999 pages, 33,717/33,717 members and signatures verified, one known broken TOC anchor classTLatex.html#L15; negative controls 4/4 with clean recheck.
- Performance (Linode Round 2 raw samples; no 95% CI): Round 2 Linode (raw samples, no 95% CI): base Doxygen 1.9.8 XML 10.03 s (1,928 files, 76.3 MB); publication-only cold 9.55-9.83 s; settled no-change 0.245 s (0 pages); edit 0.626-0.643 s (3 pages); template edit 2.90-2.97 s (1,926 pages). Expanded: Doxygen XML 15.70 s (3,001 files, 112 MB), extract+prepare 10.22 s, Nift build 3.76 s = 13.98 s, 45 MB public. No C++ compilation/plots/notebooks.
- Evidence files: `verification/` (committed reports) and campaign `evidence/provenance.json`, `evidence/benchmarks_*.json`, `evidence/incremental_tests.json`.

## Entry points

- Preparation/publication scripts are under `scripts/` (see README reproduce commands).
- `mode.json` distinguishes faithful vs agent-optimised repository.
- `source/upstream.json` records pinned revision and scope.

## Current limitations / handover notes

- Round 2 timings are raw samples on one temporary Linode g6-dedicated-4 (no 95% confidence certification); Round 1 local measurements are retained in campaign evidence. The Linode was deleted and cleanup verified; see campaign PROGRESS/HANDOVER for exact cost. A future round can add ABBA repetitions and confidence intervals.
- Generated output and upstream source can be recreated from the pinned revision; large outputs are gitignored.
- See `investigation/KNOWN-DIVERGENCES.md` for explicit scope boundaries and divergences.
- Do not modify Nift core; report any core issue with a minimal reproduction separately.

## Round 3
See `ROUND3.md` and `verification/` for Round 3 exact-reconciliation, zero-defect verification and Linode raw-sample results. Live report: https://lab.nift.dev/sites/cern/.
