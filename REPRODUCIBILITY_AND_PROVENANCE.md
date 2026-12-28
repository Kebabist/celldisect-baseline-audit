# Reproducibility and Provenance

This document records source identities, SHA-256 checksums, upstream version lineage, data/checkpoint availability, environment caveats, and an evidence-to-claim index for `Kebabist/celldisect-baseline-audit`.

**Status labels:** `PASSED` / `FAILED` / `UNVERIFIED` / `BLOCKED` / `CONDITIONAL GO`.

---

## 1. Preprint and Official Supplementary Provenance

- **Preprint:** Megas, S., Amani, A., Rose, A., Dufva, O., Shamsaie, K., Asadollahzadeh, H., Polanski, K., Haniffa, M., Teichmann, S. A., & Lotfollahi, M. (2025). *Integrating multi-covariate disentanglement with counterfactual analysis on synthetic data enables cell type discovery and counterfactual predictions.* bioRxiv DOI [`10.1101/2025.06.03.657578`](https://doi.org/10.1101/2025.06.03.657578) (`v1`, posted `2025-06-06`; Europe PMC ID [`PPR1032227`](https://europepmc.org/article/PPR/PPR1032227); OpenAlex `W4411111057`; Semantic Scholar `CorpusId 279255456`; `CC BY-NC-ND 4.0`; **not peer reviewed**; no v2 or journal publication found via bioRxiv/Crossref/OpenAlex APIs on `2026-12-27`).
- **Official supplement retrieval:** Recovered on `2026-12-27T12:56:31Z` via the official Europe PMC REST API endpoint `https://www.ebi.ac.uk/europepmc/webservices/rest/PPR1032227/supplementaryFiles` (`HTTP 200 OK`, `application/zip`). **None of these `CC BY-NC-ND 4.0` PDFs, raw archives, or figures are committed to this repository.**

| External Document *(not committed)* | Pages | Size (B) | Verified SHA-256 | Status |
|---|---:|---:|---|---|
| Main preprint PDF (`10.1101/2025.06.03.657578v1.full.pdf`) | `45` | `8,130,300` | `b830bc764f317447c1b6135e15ec7ec0d5e69e68afbafc545fb3f05aabe9fd29` | **`PASSED`** |
| Europe PMC supplement ZIP (`PPR1032227`) | — | `3,708,066` | `f7e32ef412d37f4469e5de870caba1c77a6bd7e881fdcc0240db485639d7da75` | **`PASSED`** |
| `EMS206282-supplement-Supplementary_Note_1.pdf` | `8` | `247,675` | `e38e13eb5fe329d7eb6947a00418f786ac33688c846a53ecef166d0371d837dc` | **`PASSED`** *(omits cited appendices below)* |
| `EMS206282-supplement-Supplementary_Figures.pdf` | `15` | `2,084,391` | `ea837a43f57acc60c4861ee926f6741163f94be993b857de7a03ffb73e31e054` | **`PASSED`** |
| *Appendix Note X* (cited Supp. Note 1 p. 6) | — | — | Absent from official bundle | **`BLOCKED`** |
| *Appendix A / Corollary 1* (cited Supp. Note 1 p. 7) | — | — | Absent from official bundle | **`BLOCKED`** |

---

## 2. Upstream Package Attribution & Line-Ending Reconciliation

- **Audited package:** `celldisect==0.1.7` (PyPI upload `2026-11-02T22:29:48.823811Z`; repository `https://github.com/Lotfollahi-lab/CellDISECT`, BSD 3-Clause).
- **Pinned upstream commit:** `a86f9f3fc64e6aeeef294db919cefe3bfc3f85dd` (`main`).
- **CRLF-vs.-LF nuance (important for cross-platform verification):** Raw installed wheel SHA-256s use `LF` line endings and match `upstream_behavior_audit_evidence.json` (recorded in unmerged local remediation commit `d932d0e`, not yet on `main` `6cb7262`) **`7/7`**. A Windows Git clone checked out with `CRLF` yields different raw hashes, but **after `LF` normalization all `7/7` files match `a86f9f3` byte-for-byte**.

| Module | Installed `LF` SHA-256 (matches `upstream_behavior_audit_evidence.json` & `LF`-normalized `a86f9f3`) |
|---|---|
| `__init__.py` | `0c863dc9f2cd9ba64d93095e015ad8888254e51ade9a0e4d1fd855221401c1b2` |
| `_model.py` | `ad35c79570a1d6bfc9ef3efe4c6c40c6bc8733c5a9bca6328099427246114309` |
| `_module.py` | `33295e385f019739d5f4feb87c8a149e0b8f50e73176bbe4993aa0b0b6f8cbe5` |
| `data.py` | `b47128b706012552510940dd440f822a408745a459690cea211755b9139b66aa` |
| `trainingplan.py` | `a8aff6c872bc03b2baa02fa8489bbe443c022c3ad97bef07bdda4b504cc8b465` |
| `tuner_base.py` | `b8c11672b2367095bdf295dfdcc8af6681821322d37a445d4dcf4269106a955a` |
| `utils.py` | `be1d9913269e6ad10bea87ea506b50bb29634eac86c539eb9f4b6a88bcd4fb8d` |

---

## 3. Preprint vs. Post-Preprint Code Lineage

| Date | Commit / Release | Key Change | Era vs. `2025-06-06` Preprint |
|---|---|---|---|
| `2023-06-01` | `4813e6a`, `346e73b` | Added `adv_period` in ancestor `scfair/` (`FairVI`) with alternating `opt1`/`opt2` schedule | Pre-rename ancestor |
| `2024-11-20` | `3075586dd848ceff4514b5ae7bcf9af72840bc12` | Renamed `dis2p → celldisect` (`adv_period`, `reconst_loss_x_cf`, `px.mean` in `sub_forward_cf_avg`, `new_cf_method` already present) | Pre-preprint era |
| `2024-11-22` | `0.1.0` PyPI / `32bf519` | Renamed `new_cf_method → ensemble_method_cf` | Pre-preprint era boundary |
| `2025-02-09` to `2025-03-16` | `0.1.1`, `0.1.2`, `0.1.3` (`0605d5c`), `0.2.0b1` (`8dda7cb`) | Packaging/sparse fixes; separate `beta-colab` branch | Pre-preprint releases |
| **`2025-06-06`** | **`10.1101/2025.06.03.657578v1`** | **Preprint + Supp. Note 1 posted** (Eraslan, Kang 8-split, Haber 16-split, Suo) | **Reference manuscript** |
| `2025-06-10` | `0.1.4` (`a46ccc4`, PyPI `15:35:25Z`) | 1-line docstring change vs. `0.1.3` inside `celldisect/` (`trainingplan.py:175`) + metadata | +4 days (functionally `0.1.3`) |
| `2025-11-09` / `2025-11-23` | `aa40d61`, `5b4c511` (`0.1.5`) | `zs_num == 1` returns `None`, cell generation, gene importance | **Post-preprint (+5 mo)** |
| `2026-03-19` / `2026-03-25` | `26c441d`, `56347a7` (`0.1.6`) | First `def predict_perturbation()`, GenePT support, perturbation tutorial | **Post-preprint (+9.5 mo)** |
| `2026-11-02` | `9ec45ee`, `a86f9f3` (`0.1.7`) | `kl_z_shared` ($\mathcal{N}(0,I)$) + `available_attrs` fix; version bump | **Post-preprint (+17 mo; audited here)** |

- **Author reproducibility repo (`https://github.com/stathismegas/CellDISECT_reproducibility`, HEAD `3a37ba26`, `2026-01-15`):** `261` tree items inspected via GitHub REST API; **`0` hits** for `norman`, `genept`, or `pert`. Contains no lockfile or pinned `celldisect` commit SHA, so **no single exact commit hash can be proven to have generated the June 2025 preprint tables (`UNVERIFIED`)**. Prior inspection noted `reproduce_benchmarks/*` calls `new_cf_method` while `addtions_1/` calls `ensemble_method_cf`, bounding the era between pre-`0.1.0` and `0.1.3`/`0.1.4` and excluding `0.1.5`–`0.1.7`.

---

## 4. Data, Checkpoint, and Environment Availability

Raw data (~3.3 GB), checkpoints (~0.9 GB each), and pickles are **never committed** (`.gitignore`).

| Artifact | Source & Identifier | Size (B) | SHA-256 (`data/CHECKSUMS.md`) | License Status | Local Verification Status |
|---|---|---:|---|---|---|
| `norman/perturb_processed.h5ad` | Harvard Dataverse DOI `10.7910/DVN/Q2ZV3E`, file `6154020` | `2,228,610,012` | `23ffb0fac6a847ff927cf7509d80d85052bfefbfb97610786a2dafaaefa0b6a0` | **Not verified** (`HTTP 403`) | **`PASSED`** (SHA-256 + `src/download_data.py` pinned check) |
| `GenePT_gene_embedding_ada_text.pickle` | Zenodo record `10833191` | `460,797,248` | `fd297510ddd3040744033fde0b0f2cf15a40ac8b2fd2fb02f10667295e55c862` | **`CC BY 4.0`** (verified) | **`PASSED`** (SHA-256 verified before `pickle.load()`) |
| `kang_normalized_hvg.h5ad` | Google Drive file `1z8gGKQ6oDoi2blCU2IVihKA38h5fORRp` | `544,912,376` | `f04d4d31cc5ff56588e34cb305cdf52b3eddaad273192857a95dd7f5bea1c437` *(observed on Linux; no official manifest)* | No stated license | **`BLOCKED`** (absent locally; `gdown 7.0.0` fails on `fuzzy`) |
| `norman/go.csv` *(sidecar in zip)* | Inside Norman Dataverse archive | `19,700,177` | `e0cdc85330b468c0b99fa4929f18c411124bca60a88153566ad1dd858d73a806` | Same as Norman (`403`) | Unlisted in `data/CHECKSUMS.md` |
| `checkpoints/full/notebook02_norman/model.pt` | Linux GTX 1080 Ti full run | ~0.9 GB | Not committed | Project derived output | **`BLOCKED`** (absent locally) |
| `checkpoints/full/notebook01_kang/model.pt` | Linux GTX 1080 Ti full run | ~0.9 GB | Not committed | Project derived output | **`BLOCKED`** (absent locally) |

### Environment & reproduction limits
- **Pinned stack (`requirements-lock.txt`, `261` lines = `8` comments/blank + `253` pins):** Python `3.10.22`, `torch==2.1.2+cu121`, `celldisect==0.1.7`, `scvi-tools==0.20.3`, `anndata==0.10.8`, `scanpy==1.11.5`, `numpy==1.26.4`, `jax==0.4.23` (CPU), `setuptools<81` (`pkg_resources`), `typing_extensions<4.6`.
- **Known drifts/quirks:** `psutil` (`7.2.2` vs. `5.9.8`) and `setproctitle` (`1.3.8` vs. `1.2.2`) differ between Windows and Linux lockfile; `model.save()` pickles the ~`0.88 GB` GenePT dict (raised `MemoryError` on 16 GB Windows laptop; use `CELLDISECT_SAVE_MODEL=0`); clean Linux `scripts/setup_linux.sh` install is **`UNVERIFIED`**.
- **Live GitHub status (`2026-12-28`):** `Kebabist/celldisect-baseline-audit` is `public` (`default_branch: main` at `6cb7262`), GitHub SPDX detection reports **`BSD-3-Clause`**, and `main` CI run `51379343458` completed with `success`.
- **Verification commands & branch split note:** On `main` (`6cb7262`), `scripts/export_split_and_upstream_evidence.py` is absent and `build_notebooks.py`, `gene_followup.py`, and `stats_uncertainty.py` do **not** implement `--check` flags. Those four `--check` gates (`build_notebooks.py --check`, `gene_followup.py --check`, `stats_uncertainty.py --check`, `export_split_and_upstream_evidence.py --check`) and `provenance/initial_state_2026-12-27.json` reside in unmerged local remediation commit `d932d0e` (`27 passed, 6 skipped` in that worktree). Full notebook reruns are documented in [`docs/reproducibility.md`](docs/reproducibility.md).

---

## 5. Evidence-to-Claim Index

| Claim Area | Primary Artifact (`main` `6cb7262` vs. unmerged `d932d0e`) | External Source / Reference |
|---|---|---|
| Preprint scope & Supp. Note 1 inconsistencies | [`SCIENTIFIC_FINDINGS.md`](SCIENTIFIC_FINDINGS.md) §2; `reports/paper_to_code_correspondence.md` *(on unmerged `d932d0e`)* | `10.1101/2025.06.03.657578v1` pp. 17, 20–24; Europe PMC `PPR1032227` Supp. Note 1 pp. 1–8 & Supp. Figs. pp. 1–15 |
| Upstream `0.1.7` behaviors (`UP-A`–`UP-G2`) | `results/tables/runs/full/upstream_behavior_audit_evidence.json` & `reports/upstream_behavior_audit.md` *(on unmerged `d932d0e`)* | `Lotfollahi-lab/CellDISECT` `a86f9f3`, `9ec45ee`, `aa40d61`, `26c441d`, `346e73b` |
| `kl_z_shared` structural weight vs. realized share | `notebooks/02_perturbation_prediction_tutorial.ipynb` cell 7; `notebooks/01_basic_counterfactual_tutorial.ipynb` cell 9 | `Lotfollahi-lab/CellDISECT` `9ec45ee` (`_module.py:1172-1182`) |
| Norman split, exposure & components | [`results/tables/data_inspection.json`](results/tables/data_inspection.json) *(`main`)*; `split_gene_exposure_matrix.csv` & `split_gene_exposure_summary.json` *(on unmerged `d932d0e`)* | Norman (2019), DOI `10.1126/science.aax4438` |
| Frozen Norman metrics, `B0`–`B3`, `B1` confounding | [`results/tables/runs/full/notebook03_method_comparison.csv`](results/tables/runs/full/notebook03_method_comparison.csv); `notebook03_summary.json`; `notebook03_failure_analysis.csv`; `notebook03_effect_size.csv` *(`main`)* | Frozen Linux GTX 1080 Ti run |
| Combo direction, `0.4424` rel L2 error, `B3` fallbacks | `combo_direction_diagnosis_summary.json` *(`main`)*; `combo_direction_rel_err_audit.csv`, `b3_fallback_manifest.csv`, `baseline_clipping_sensitivity_summary.json` *(on unmerged `d932d0e`)* | Frozen Linux inference run `c02ff74` |
| Post-hoc stats, `71→65` dedup, mixed `B2` draws | v1 tables on `main`; remediated v2.1.0 tables (`notebook03_stats_win_counts.csv`, `notebook03_stats_model_vs_baseline_gaps.csv`, `notebook03_stats_b2_per_draw.csv`, `notebook03_stats_bootstrap_sensitivity.csv`, `notebook03_stats_provenance.json`) *(on unmerged `d932d0e`)* | `scripts/stats_uncertainty.py` v2.1.0 (`d932d0e`) |
| Gene-level dispersion (`raw`, `sfnorm`, legacy `A.X`) | v1 CSV on `main`; remediated v2.1.0 `combo_diagnosis_gene_followup.csv` & `combo_diagnosis_gene_followup_metadata.json` *(on unmerged `d932d0e`)* | `scripts/gene_followup.py` v2.1.0 (`d932d0e`) |
| Kang NB01 adapted execution check | `notebook01_kang_metrics.csv`; `notebook01_train_info.json` *(`main`)* | Kang (2018), DOI `10.1038/nbt.4042` |
| Frozen historical baseline & `2026-12-23` records | `docs/REMEDIATION_REPORT.md`; `docs/INDEPENDENT_VERIFICATION_REPORT.md`; `docs/GITHUB_PUBLIC_RELEASE_CHECKLIST.md` *(`main`)*; `results/tables/runs/full/PROVENANCE.md` *(on unmerged `d932d0e`)* | Base commit `6cb7262` |
