# Baseline — ROOT Reference Guide (pinned core subset) (faithful)

- Upstream repository: https://github.com/root-project/root
- Pinned commit: `5a24534344ecfc010308504c07caa97495aa58d6`
- Upstream technology: Doxygen XML + upstream ROOT-filtered docs (filtered comments already present in .cxx), Nift templates
- Licence/rights: ROOT is LGPL-2.1-or-later; third-party notices upstream. Subset sources fetched pinned, not redistributed.
- Source model: Doxygen XML retained semantic extraction -> normalised API JSON contexts -> Nift HTML/search/sitemap. Subset: 11 core modules (464 headers + 385 .cxx sources), 1961 compounds, 24,069 members, 12,811 documented member probes, 1970 pages.
- Corpus counts: Base 11-module subset: 1,926 compounds / 1,935 API pages with Doxygen 1.9.8 (Round 1 Doxygen 1.15 count 1,961 retained in archive). Expanded 20-module scope: 2,999 compounds, 33,717 members, 3,008 pages.
- Nift version: v4.24.0 (certified release; binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`)

## Reproduction boundary

Generation/verification commands are listed in the repository README. Upstream source is acquired at the pinned commit and never modified. Outputs, generated contexts and local toolchains are gitignored. Where upstream generators are retained (Doxygen XML for C++, MkDocs baseline for CMS comparison), their role and measured cost are documented in the campaign report.

## Verification evidence

Round 2 base: 0 issues (1,926/1,926 compounds, 1,935 API pages, 0 rebuilt no-change); expanded scope: 2,999/2,999 pages, 33,717/33,717 members and signatures verified, one known broken TOC anchor classTLatex.html#L15; negative controls 4/4 with clean recheck.

## Benchmark evidence (temporary Linode Round 2 raw samples; R1 local in archive)

Round 2 Linode (raw samples, no 95% CI): base Doxygen 1.9.8 XML 10.03 s (1,928 files, 76.3 MB); publication-only cold 9.55-9.83 s; settled no-change 0.245 s (0 pages); edit 0.626-0.643 s (3 pages); template edit 2.90-2.97 s (1,926 pages). Expanded: Doxygen XML 15.70 s (3,001 files, 112 MB), extract+prepare 10.22 s, Nift build 3.76 s = 13.98 s, 45 MB public. No C++ compilation/plots/notebooks.
