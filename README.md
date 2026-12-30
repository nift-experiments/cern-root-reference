# ROOT Reference Guide (pinned core subset) — Nift migration (faithful)

**Operation Hadron Banana · unofficial Nift Labs experiment · certified Nift v4.24.0**  
_Nift binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`; no Nift core changes._  
Not affiliated with, authorised by, sponsored by or endorsed by CERN or the upstream project.

## Pinned inputs and licences

- Upstream: https://github.com/root-project/root @ `5a24534344ecfc010308504c07caa97495aa58d6`
- Stack: Doxygen XML + upstream ROOT-filtered docs (filtered comments already present in .cxx), Nift templates
- Rights: ROOT is LGPL-2.1-or-later; third-party notices upstream. Subset sources fetched pinned, not redistributed.
- See `ATTRIBUTION.md`, `source/upstream.json`, `investigation/BASELINE.md` and `LICENSE`.

## Architecture

Doxygen XML retained semantic extraction -> normalised API JSON contexts -> Nift HTML/search/sitemap. Subset: 11 core modules (464 headers + 385 .cxx sources), 1961 compounds, 24,069 members, 12,811 documented member probes, 1970 pages.

- Routes/corpus: 1961 compounds (589 classes, 97 structs/unions etc), 24,069 members/signatures, 12,811 docs, 1970 pages.
- Verification: 0 API issues: 1961/1961 pages, 24069/24069 members & signatures, 12811/12811 doc matches, 5583 anchors, 40768 links (before agent chrome trim); negative controls 4/4 detected.
- Performance (faithful, local workstation, **not Linode-certified**): Local workstation: Doxygen XML 7.039 s + publication/extraction 4.438 s = 11.477 s cold complete for this subset (1963 XML files, 75.5 MB); publication-only cold 4.438 s (extract 2.64 s, API build 0.468 s, Nift build 1.004 s); settled no-change 0.272 s (0 pages); single compound edit 0.307 s (3 pages); shared template edit 1.289 s (1961 compounds). Full upstream ROOT (all modules, CUDA/ROOT runtime, plots, examples, notebooks) was not built; campaign measured the reproducible equivalent boundary for the pinned subset.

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

- Benchmarks were measured on a local Linux workstation, not a dedicated Linode; they are exploratory comparisons, not statistically certified Linode publication results. See campaign `evidence/provenance.json` and `HANDOVER.md`.
- This is an experimental migration of the stated scope, not a claim of complete upstream replacement (see `investigation/KNOWN-DIVERGENCES.md`).
- No official CERN endorsement or production deployment is implied.

## Licence

Experiment tooling/templates Apache-2.0. Upstream content and scientific data remain under upstream terms/notices.
