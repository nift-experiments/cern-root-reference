# ROOT Reference Guide (pinned core subset) — Nift migration (faithful)

**Operation Hadron Banana · unofficial Nift Labs experiment · primary Nift v4.25.0; v4.24.0 compatibility retained**  
_Nift binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`; no Nift core changes._  
Not affiliated with, authorised by, sponsored by or endorsed by CERN or the upstream project.

## Pinned inputs and licences

- Upstream: https://github.com/root-project/root @ `5a24534344ecfc010308504c07caa97495aa58d6`
- Stack: Doxygen XML + upstream ROOT-filtered docs (filtered comments already present in .cxx), Nift templates
- Rights: ROOT is LGPL-2.1-or-later; third-party notices upstream. Subset sources fetched pinned, not redistributed.
- See `ATTRIBUTION.md`, `source/upstream.json`, `investigation/BASELINE.md` and `LICENSE`.

## Architecture

Doxygen XML retained semantic extraction -> normalised API JSON contexts -> Nift HTML/search/sitemap. Subset: 11 core modules (464 headers + 385 .cxx sources), 1961 compounds, 24,069 members, 12,811 documented member probes, 1970 pages.

- Routes/corpus: Base 11-module subset: 1,926 compounds / 1,935 API pages with Doxygen 1.9.8 (Round 1 Doxygen 1.15 count 1,961 retained in archive). Expanded 20-module scope: 2,999 compounds, 33,717 members, 3,008 pages.
- Verification: Round 2 base: 0 issues (1,926/1,926 compounds, 1,935 API pages, 0 rebuilt no-change); expanded scope: 2,999/2,999 pages, 33,717/33,717 members and signatures verified, one known broken TOC anchor classTLatex.html#L15; negative controls 4/4 with clean recheck.
- Performance (faithful, Round 2 Linode raw samples; no 95% CI; local Round 1 archive in campaign evidence): Round 2 Linode (raw samples, no 95% CI): base Doxygen 1.9.8 XML 10.03 s (1,928 files, 76.3 MB); publication-only cold 9.55-9.83 s; settled no-change 0.245 s (0 pages); edit 0.626-0.643 s (3 pages); template edit 2.90-2.97 s (1,926 pages). Expanded: Doxygen XML 15.70 s (3,001 files, 112 MB), extract+prepare 10.22 s, Nift build 3.76 s = 13.98 s, 45 MB public. No C++ compilation/plots/notebooks.

## Reproduce

```sh
pip install -r requirements.txt   # Python-Markdown/pymdownx/PyYAML/bs4/lxml as needed
# Doxygen XML (requires portable 1.15.0 + libs)
python3 scripts/build_doxygen_xml.py --source-root <pinned-root-checkout> --out work/dox --doxygen <doxygen>
python3 scripts/prepare.py --xml work/dox/xml --all --force
python3 scripts/prepare.py
python3 scripts/verify_api.py --xml work/dox/xml --output public --prefix reference --report verification/verify-api.json --fixture-dir state/verify-fixtures
```

Generated contexts and output trees are gitignored. Upstream source is fetched at the pinned revision; see `investigation/BASELINE.md`.

## Known limitations

- Round 2 benchmarks were measured on a temporary Linode g6-dedicated-4 as raw samples without 95% CI; Round 1 local measurements are archived. See campaign `evidence/round2/` and `HANDOVER.md`. Expanded ROOT Reference has one known TOC anchor; Open Data batch maintenance differs on 2-3 of 31,671 routes for batches >=10. No generated output is committed.
- This is an experimental migration of the stated scope, not a claim of complete upstream replacement (see `investigation/KNOWN-DIVERGENCES.md`).
- No official CERN endorsement or production deployment is implied.

## Licence

Experiment tooling/templates Apache-2.0. Upstream content and scientific data remain under upstream terms/notices.

## Round 3
See `ROUND3.md` and `verification/` for Round 3 exact-reconciliation, zero-defect verification and Linode raw-sample results. Live report: https://lab.nift.dev/sites/cern/.


## Round 5

See [ROUND5.md](ROUND5.md) for Round 5 performance, exact 1–25,000 operation certification, task runner and browser results.

## Round 5.1

See [ROUND5.1.md](ROUND5.1.md) for the Round 5.1 performance, task-graph and verification changes.

## Round 6

See [ROUND6.md](ROUND6.md) for the Round 6 optimisation, adaptive maintenance and certification work.
