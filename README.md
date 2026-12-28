# CellDISECT Baseline Audit

> Independent technical and scientific evaluation of the released [CellDISECT](https://github.com/Lotfollahi-lab/CellDISECT) (`celldisect==0.1.7`) implementation and its official tutorial workflows. This repository documents what the published preprint proposes, what the examined released implementation actually executes, where specification and code agree or diverge, what the available experiments and statistical analyses show, and which questions remain conditional, unverified, or blocked. **It is not an official CellDISECT repository, not a full reproduction of the original preprint, and not a validation or refutation of the theoretical CellDISECT method.**

Reference preprint: **Megas et al. (2025)**, *"Integrating multi-covariate disentanglement with counterfactual analysis on synthetic data enables cell type discovery and counterfactual predictions,"* bioRxiv [`10.1101/2025.06.03.657578v1`](https://doi.org/10.1101/2025.06.03.657578) (posted `2025-06-06`; Europe PMC [`PPR1032227`](https://europepmc.org/article/PPR/PPR1032227); `CC BY-NC-ND 4.0`; **preprint — not peer reviewed**).

**Audit closure status:** **`CONDITIONAL GO`** — scientific audit closed on existing evidence; consolidated for public documentation. *(Final bounded review was conducted within the same AI-assisted session lineage as the reconciliation; external cross-model review by GPT-6.3 Astra Extra High has **not** been executed and is not claimed.)*

![Combo direction similarity: CellDISECT vs additive baseline](reports/fig_combo_direction.png)

*Full-gene cosine similarity between predicted and observed perturbation-delta vectors across the 17 evaluated gene pairs (single `seed=42` tutorial run; `1` = identical direction). **Caveats:** plots group means without confidence-interval whiskers; `3/17` combinations (`FOXA1+FOXL2`, `FOXA3+FOXL2`, `PTPN12+UBASH3A`) use `B3` mean-single fallback; the split is a perturbation-label holdout (`0/5` double-gene-unseen combinations); and `B3` uses observed training single-gene deltas (information asymmetry).*

---

## Documentation Guide

| Document | Purpose |
|---|---|
| [`SCIENTIFIC_FINDINGS.md`](SCIENTIFIC_FINDINGS.md) | Methodological background, Supplementary Note 1 inconsistencies, implementation divergences (`UP-A`–`UP-G2`), `reconst_loss_x_cf` & `kl_z_shared` analysis, `px_cf.mu` vs. `.mean`, `adv_period=5` lineage, and finding-by-finding evidentiary limits |
| [`EXPERIMENTAL_RESULTS.md`](EXPERIMENTAL_RESULTS.md) | Frozen Norman (`seed=42`) results, split-exposure structure, `B0`–`B3` comparisons, mixed `B2` statistical evidence, `B1` confounding, gene-dispersion analysis, and adapted Kang/NB01 qualification |
| [`REPRODUCIBILITY_AND_PROVENANCE.md`](REPRODUCIBILITY_AND_PROVENANCE.md) | Preprint and supplement hashes, `celldisect==0.1.7` (`a86f9f3`) LF-normalized SHA-256 verification, version lineage, data/checkpoint availability, environment caveats, and evidence-to-claim index |
| [`LIMITATIONS.md`](LIMITATIONS.md) | Current methodological, statistical, data, and provenance limitations (separated from recommended unexecuted future work), plus the seven-dimensional closure summary |

Supporting historical records remain preserved under `docs/`, `reports/`, and `results/tables/runs/full/` (note: the `v2.1.0` wrapper-remediation artifacts, `PROVENANCE.md`, and `--check`-enabled scripts reside in unmerged local remediation commit `d932d0e`, not yet on `main` `6cb7262`).

---

## Scientific Scope

### What CellDISECT proposes vs. what was evaluated

- **Preprint method (June 2025):** Megas et al. (2025) propose a Mixture-of-Experts conditional VAE with $C+1$ encoders/decoders, covariate alignment classifiers, $C^2$ adversarial classifiers, and synthetic counterfactual semi-autoencoding, benchmarked on **Eraslan**, **Kang** (8 cell-type splits), **Haber** (16 splits), and **Suo** (fetal immune atlas).
- **Post-preprint workflow evaluated here (`celldisect==0.1.7`, November 2026):** Perturbation prediction with GenePT embeddings (`predict_perturbation()`) was added in **`celldisect==0.1.6` (`2026-03-25`, 9+ months post-preprint)**. Zero occurrences of Norman, GenePT, or perturbation-combination prediction appear in the 45-page preprint, 8-page Supplementary Note 1, 15-page Supplementary Figures PDF, or the 261-item `stathismegas/CellDISECT_reproducibility` repository tree.
- **Experiments executed once on Linux (`NVIDIA GeForce GTX 1080 Ti`):**
  - **Notebook 02 (Norman K562 CRISPRa + GenePT):** Official perturbation tutorial configuration (`seed=42`, single covariate `perturbation` → `zs_num=1`, `weighted_classifier=False`, early stop at epoch `570`).
  - **Notebook 03 (Independent evaluation):** Four simple baselines (`B0`–`B3`), combo-direction diagnosis, raw-count and size-factor-normalized gene-dispersion follow-up, and post-hoc exploratory uncertainty analysis (`scripts/stats_uncertainty.py` v2.1.0).
  - **Notebook 01 (Kang PBMC):** Single-split, adapted execution check (`CD14 Mono` ctrl → stimulated, trained from scratch, `|delta_true|` top-20 DEGs, no EMD, `B0` only) — **not** a reproduction of the preprint's 8-split Kang benchmark.

---

## Principal Findings

1. **Preprint/supplement internal inconsistencies (`FAILED`):** The official Supplementary Note 1 (`PPR1032227`, 8 pp.) contradicts itself on the $z_0$ KL summation (`i=0..C` with factor $1/(C+1)$ in Propositions 1–2 vs. `i=1..C` with factor $1/C$ in Eq. 28) and counterfactual loss wording ("mean square error" in §1.4.1 p. 5 vs. negative log-likelihood in Eq. 28 p. 7). Two internal references (*Appendix Note X*, p. 6; *Appendix A / Corollary 1*, p. 7) are absent from the published 8-page supplement (`BLOCKED`).
2. **Confirmed specification-to-code divergences in `celldisect==0.1.7` (`FAILED`):**
   - **Pairing (`_module.py:1100-1117`):** Uses within-cluster shuffling when `'cluster'` is present (matching main PDF p. 23), but unconstrained mini-batch shuffling otherwise (departing from the same-cell-type / ≤ 1-differing-covariate rule).
   - **Counterfactual loss (`_module.py:1146-1151,1163`):** `ensemble_method_cf=True` averages `exp(log_prob)` across concatenated `(decoder, valid_cell)` entries before `-log(...)` (Jensen lower bound vs. average per-cell NLL; no `logsumexp`; single-entry `float32` `log_prob <= -104` underflows to `0` and drops its gradient, yielding `+inf` loss if all valid entries for a gene underflow together). `ensemble_method_cf=False` uses `.sum(-1)` instead of `.mean(-1)`.
   - **ZINB readout (`_model.py:1293` vs. `_module.py:963,968`):** `predict_perturbation()` returns the NB component rate `px_cf.mu` rather than the ZINB expectation `px_cf.mean = (1 - pi) * mu`.
   - **Optimization schedule (`trainingplan.py:391-410`):** `adv_period = 5` is absent from the main PDF and Supplementary Note 1; it traces to ancestor `FairVI` (`346e73b`, `2023-06-01`), which alternated `opt1`/`opt2`, whereas `CellDISECT` drops the guard on `opt2` (`opt2` updates every epoch; `opt1` updates on `114/570` NB02 and `78/390` NB01 epochs).
   - **Post-preprint `kl_z_shared` (`9ec45ee`, `2026-11-02`):** Adds a fixed $\mathcal{N}(0,I)$ KL term for `z_0` (structural weight `1/2 = 50.0%` in single-covariate Norman; **median realized training share `39.1%`**, range `37.2%–48.9%`, across 570 NB02 epochs).
   - **Inference reproducibility (`_model.py:1219`):** `predict_perturbation(..., seed=0)` seeds Python `random` only, not PyTorch RNG, and does not call `.eval()`; `Encoder.forward()` calls `dist.rsample()` even in `.eval()`.
   - **Single-covariate bypass (`_module.py:811-815`, `aa40d61`):** Intentional `zs_num == 1` path routes Norman counterfactuals solely through `Encoder 0 / Decoder 0`.
3. **Key empirical results on the single `seed=42` Norman run (`CONDITIONAL GO` — descriptive):**
   - Full-gene cosine across 17 gene pairs: **`0.3889`** (`CellDISECT`) vs. **`0.9255`** (`B3_additive`); mean pairwise combo cosine **`0.6421`** (model) vs. **`0.5924`** (`B3`) vs. **`0.5835`** (true).
   - Model vs. `B3_additive`: **`0/17`** (`pearson_delta`), **`0/17`** (`mse`), **`1/17`** (`top20_de_cosine`, solely on fallback pair `PTPN12+UBASH3A`); **`0/14`** on pure-train-component pairs. `B3` has direct access to observed training single-gene deltas (information asymmetry).
   - Model vs. own additive single-gene prediction: **`0.4424`** is **relative L2 error** (`||d_model - d_model_add|| / ||d_model_add||`), **not** the magnitude ratio (`BLOCKED` without `model.pt`).
   - Model vs. `B2_random_delta` (`top20_de_cosine`, `22/30` after averaging 5 draws): **mixed evidence** — perturbation-level Wilcoxon passes Holm-11 (`p = 0.0381`) and BH-11 (`p = 0.0120`), while sign test fails Holm-11 (`p = 0.0806`), Wilcoxon fails Holm-65 (`p = 0.3502`), component-level Wilcoxon is non-significant (`p = 0.1054`, Holm-11 `0.4216`), BCa/cluster/component-equal 95% CIs cross `0`, and single draws average **`19.0/30`** (`0/15` surviving Holm-15/BH-15).
   - Split exposure: **perturbation-label holdout (not gene-disjoint)** — `3/5` unseen singles appear in training combos (`2/5` truly gene-unseen), and **`0/5` unseen combos are double-gene-unseen** (`4` connected components, exact untied `min_p = 0.125`).
   - Gene dispersion (`7,353` control cells): raw-count CV is strongly mean-coupled (`Spearman = -0.9903`); `TIMP4` (`CV_raw = 38.34`) has `fano_raw = 0.9995` (Poisson sampling noise); `HIST1H4C` remains strongly overdispersed after size-factor normalization (`nb_phi_sfnorm = 0.788` vs. `YBX1` `0.045`, `17.70×`), which is descriptive only and does not establish biological causation.

**Causal boundary:** Because the trained `model.pt` checkpoints are absent from this workspace and controlled single-factor retraining ablations have not been run, **no causal claim is made** linking any upstream implementation discrepancy to the observed Norman performance deficit.

---

## Seven-Dimensional Audit Status Summary

| Dimension | Status |
|---|---|
| Supplementary-material integrity | **`PASSED`** *(main Europe PMC bundle)* / **`BLOCKED`** *(omitted internal appendices)* |
| Mathematical consistency | **`FAILED`** *(internal supplement contradictions + CF loss defects)* |
| Paper-to-code consistency | **`FAILED`** *(material divergences documented above)* |
| Version attribution | **`CONDITIONAL GO`** *(era bounded; single preprint commit SHA `UNVERIFIED`)* |
| Experimental interpretation | **`CONDITIONAL GO`** *(descriptive only; `B3` asymmetry & `0/5` double-unseen)* |
| Statistical defensibility | **`CONDITIONAL GO`** *(post-hoc exploratory; mixed `B2` evidence; single seed/split)* |
| Public documentation / consolidation | **`CONDITIONAL GO`** *(pending owner approval before any commit/push)* |

---

## Reproducibility Status & Quick Start

| Status | Summary |
|---|---|
| **`PASSED`** | In unmerged local remediation commit `d932d0e` (not yet on `main` `6cb7262`): `stats_uncertainty.py` v2.1.0 (`65` unique gaps, pert + component Holm/BH, BCa/cluster/comp-equal CIs), `gene_followup.py` v2.1.0 (`layers/counts` + `sfnorm` dispersion), and `build_notebooks.py --check` (`0` drift). Verified across both: `7/7` `celldisect==0.1.7` LF-normalized SHA-256 match to `a86f9f3`, Norman & GenePT SHA-256 verification (`4/4` tracked checksums; `norman/go.csv` inside archive is unlisted). Live GitHub `main` (`6cb7262`): `BSD-3-Clause` SPDX detected and CI run `51379343458` green (`2026-12-28`). |
| **`CONDITIONAL GO`** | `src/data_inspection.py` (`17/17` split checks recorded); data-free unit/remediation tests (`27 passed, 6 skipped` in the `d932d0e` environment; Norman-data tests skip transparently when raw data are absent). |
| **`UNVERIFIED`** | Clean-environment Linux `scripts/setup_linux.sh` run; exact preprint-era upstream commit SHA/lockfile; causal effects of `adv_period=5`, `reconst_loss_x_cf`, and `kl_z_shared`. |
| **`BLOCKED`** | Full-run `checkpoints/full/*/model.pt` (absent locally; blocks unique `||d_model||/||d_model_add||`, `px_cf.mean` rescore, and GPU inference reruns); `data/kang_normalized_hvg.h5ad` (absent locally); *Appendix Note X* & *Appendix A / Corollary 1*; Harvard Dataverse Norman license (`HTTP 403`). |

```bash
git clone https://github.com/Kebabist/celldisect-baseline-audit.git
cd celldisect-baseline-audit
bash scripts/setup_linux.sh          # Windows (Git Bash): bash scripts/setup_windows.sh
source "$(conda info --base)/etc/profile.d/conda.sh" && conda activate celldisect
python tools/verify_env.py
python src/download_data.py --data-dir data     # verifies pinned SHA-256 before extraction
python src/data_inspection.py --data-dir data   # expected: all 17 tutorial checks match
python -m pytest tests -v -rs                   # data-free tests always run; Norman tests skip if absent
```

Raw datasets (~3.3 GB), checkpoints (~0.9 GB each), pickles, and licensed preprint/supplement PDFs are **not** committed to this repository (see [`REPRODUCIBILITY_AND_PROVENANCE.md`](REPRODUCIBILITY_AND_PROVENANCE.md) and [`LICENSE_NOTES.md`](LICENSE_NOTES.md)).

---

## Repository Layout

```
.github/workflows/  tests.yml (CPU PyTorch CI, pinned Action SHAs)
configs/            experiment.yaml
data/               CHECKSUMS.md (raw datasets excluded via .gitignore)
docs/               Detailed protocol, statistics, model notes, historical 2026-12-23 records
notebooks/          01_basic_counterfactual_tutorial.ipynb    Kang PBMC (adapted 1-split check)
                    02_perturbation_prediction_tutorial.ipynb Norman CRISPRa (tutorial config)
                    03_independent_analysis.ipynb             baselines, error analysis, effect size
reports/            fig_combo_direction.png + historical technical/audit reports
results/            tables/data_inspection.json, tables/environment_verify.json,
                    tables/runs/full/* (v1 tables on main; v2.1.0 tables in unmerged d932d0e),
                    11 PNGs under figures/runs/full/
scripts/            build_notebooks.py, stats_uncertainty.py, diagnose_combo_direction.py,
                    gene_followup.py, setup scripts
src/                download_data.py, data_prep.py, data_inspection.py, evaluation.py, visualization.py
tests/              test_data_integrity.py, test_metrics.py
tools/              verify_env.py
```

---

## Citation and License

- **Preprint cited (not peer reviewed; `CC BY-NC-ND 4.0`):** Megas, S., Amani, A., Rose, A., Dufva, O., Shamsaie, K., Asadollahzadeh, H., Polanski, K., Haniffa, M., Teichmann, S. A., & Lotfollahi, M. (2025). *Integrating multi-covariate disentanglement with counterfactual analysis on synthetic data enables cell type discovery and counterfactual predictions.* bioRxiv. https://doi.org/10.1101/2025.06.03.657578 (v1 posted `2025-06-06`).
- **Upstream software:** `Lotfollahi-lab/CellDISECT` (`celldisect==0.1.7`, BSD 3-Clause).
- **This repository:** BSD 3-Clause ([`LICENSE`](LICENSE)); third-party notices and dataset licensing limits are in [`NOTICE`](NOTICE), [`LICENSE_NOTES.md`](LICENSE_NOTES.md), [`CITATION.cff`](CITATION.cff), and [`CITATION.md`](CITATION.md).

*This repository is an independent implementation-level evaluation and is not affiliated with, endorsed by, or maintained by the CellDISECT authors.*
