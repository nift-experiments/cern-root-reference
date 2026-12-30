# HANDOVER — ROOT Reference Guide (pinned core subset) (faithful)

## Status: verified migration complete for declared scope

- Pinned upstream: https://github.com/root-project/root @ `5a24534344ecfc010308504c07caa97495aa58d6`.
- Nift: certified v4.24.0, binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`, no core modifications.
- Verification: 0 API issues: 1961/1961 pages, 24069/24069 members & signatures, 12811/12811 doc matches, 5583 anchors, 40768 links (before agent chrome trim); negative controls 4/4 detected.
- Performance (local host, NOT Linode-certified): Local workstation: Doxygen XML 7.039 s + publication/extraction 4.438 s = 11.477 s cold complete for this subset (1963 XML files, 75.5 MB); publication-only cold 4.438 s (extract 2.64 s, API build 0.468 s, Nift build 1.004 s); settled no-change 0.272 s (0 pages); single compound edit 0.307 s (3 pages); shared template edit 1.289 s (1961 compounds). Full upstream ROOT (all modules, CUDA/ROOT runtime, plots, examples, notebooks) was not built; campaign measured the reproducible equivalent boundary for the pinned subset.
- Evidence files: `verification/` (committed reports) and campaign `evidence/provenance.json`, `evidence/benchmarks_*.json`, `evidence/incremental_tests.json`.

## Entry points

- Preparation/publication scripts are under `scripts/` (see README reproduce commands).
- `mode.json` distinguishes faithful vs agent-optimised repository.
- `source/upstream.json` records pinned revision and scope.

## Current limitations / handover notes

- All published timings in this campaign are local exploratory measurements. No Linode instance was provisioned; estimated Linode expenditure for this campaign is US$0.00. A future round should repeat the benchmark matrix on a Linode per campaign protocol.
- Generated output and upstream source can be recreated from the pinned revision; large outputs are gitignored.
- See `investigation/KNOWN-DIVERGENCES.md` for explicit scope boundaries and divergences.
- Do not modify Nift core; report any core issue with a minimal reproduction separately.
