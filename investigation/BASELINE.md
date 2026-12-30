# Baseline — ROOT Reference Guide (pinned core subset) (faithful)

- Upstream repository: https://github.com/root-project/root
- Pinned commit: `5a24534344ecfc010308504c07caa97495aa58d6`
- Upstream technology: Doxygen XML + upstream ROOT-filtered docs (filtered comments already present in .cxx), Nift templates
- Licence/rights: ROOT is LGPL-2.1-or-later; third-party notices upstream. Subset sources fetched pinned, not redistributed.
- Source model: Doxygen XML retained semantic extraction -> normalised API JSON contexts -> Nift HTML/search/sitemap. Subset: 11 core modules (464 headers + 385 .cxx sources), 1961 compounds, 24,069 members, 12,811 documented member probes, 1970 pages.
- Corpus counts: 1961 compounds (589 classes, 97 structs/unions etc), 24,069 members/signatures, 12,811 docs, 1970 pages.
- Nift version: v4.24.0 (certified release; binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`)

## Reproduction boundary

Generation/verification commands are listed in the repository README. Upstream source is acquired at the pinned commit and never modified. Outputs, generated contexts and local toolchains are gitignored. Where upstream generators are retained (Doxygen XML for C++, MkDocs baseline for CMS comparison), their role and measured cost are documented in the campaign report.

## Verification evidence

0 API issues: 1961/1961 pages, 24069/24069 members & signatures, 12811/12811 doc matches, 5583 anchors, 40768 links (before agent chrome trim); negative controls 4/4 detected.

## Benchmark evidence (local workstation; not Linode-certified)

Local workstation: Doxygen XML 7.039 s + publication/extraction 4.438 s = 11.477 s cold complete for this subset (1963 XML files, 75.5 MB); publication-only cold 4.438 s (extract 2.64 s, API build 0.468 s, Nift build 1.004 s); settled no-change 0.272 s (0 pages); single compound edit 0.307 s (3 pages); shared template edit 1.289 s (1961 compounds). Full upstream ROOT (all modules, CUDA/ROOT runtime, plots, examples, notebooks) was not built; campaign measured the reproducible equivalent boundary for the pinned subset.
