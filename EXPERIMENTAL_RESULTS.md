# Experimental Results — Single `seed=42` Tutorial Runs (`celldisect==0.1.7`)

This document reports the frozen empirical results produced on Linux (`NVIDIA GeForce GTX 1080 Ti`, PyTorch `2.1.2+cu121`, `celldisect==0.1.7` / commit `a86f9f3`). All metrics are **descriptive outputs of a single training seed and single split**; post-hoc statistical analyses are **exploratory**, not confirmatory.

**Status labels:** `PASSED` / `FAILED` / `UNVERIFIED` / `BLOCKED` / `CONDITIONAL GO`.

---

## 1. Datasets, Configuration, and Evaluation Scope

### Norman K562 CRISPRa (Primary Experiment — Notebooks 02 & 03)
- **Dataset:** GEARS-preprocessed Norman (2019) K562 **CRISPRa** (`norman/perturb_processed.h5ad`, `91,205` cells × `5,045` genes; note `obs['cell_type']` is mislabeled `"A549"` upstream across all `91,205` cells). After merging `47` `ctrl+GENE`/`GENE+ctrl` single labels and removing `4` perturbations lacking GenePT embeddings (`RHOXF2BB`, `KIAA1804`, `RHOXF2BB+ZBTB25`, `RHOXF2BB+SET`): **`90,231` cells**, **`233` perturbations** incl. `ctrl` (`103` single, `129` combo).
- **Embeddings:** GenePT (`ada_text`, `1,536` dims, `93,800` genes; `0` zero-norm and `0` exact duplicate embeddings among the `37` eval genes, but mean off-diagonal cosine **`0.8426`**, max `FOXA1`/`FOXA3 = 0.9879`). Combinations receive summed single-gene embeddings.
- **Configuration (`configs/experiment.yaml`, unchanged from official tutorial):** `n_layers=2`, `n_hidden=128`, `n_latent_shared=32`, `n_latent_attribute=32`, `dropout_rate=0.1`, `weighted_classifier=False`, `batch_size=256`, `recon_weight=20`, `cf_weight=0.8`, `beta=0.003`, `clf_weight=0.05`, `adv_clf_weight=0.014`, `adv_period=5`, `n_cf=1`, `kappa_optimizer2=False`, `n_epochs_pretrain_ae=0`, `lr=0.003`, `weight_decay=5e-5`, `ensemble_method_cf=True`, `n_epochs_kl_warmup=10`, `early_stopping_patience=6`, `max_epochs=1000`.
- **Execution:** `scvi.settings.seed=42`, `split_seed=42`, `predict_perturbations(..., seed=0, n_samples_from_source=500)`. Early stop at **epoch `570`** (`4,579.95 s`, `8.03 s/epoch`; `114` `opt1` updates, `113` with adversarial term, `456` frozen-VAE epochs, `570` `opt2` updates; LR halved on final epoch `570`).
- **Source:** `results/tables/runs/full/notebook02_data_summary.json`, `results/tables/runs/full/notebook02_train_info.json`, and `split_gene_exposure_summary.json` *(remediated export on unmerged `d932d0e`, not yet on `main` `6cb7262`)*.

### Evaluation Split Structure — Perturbation-Label Holdout, NOT Gene-Disjoint
*Source: `split_gene_exposure_matrix.csv` and `split_gene_exposure_summary.json` (generated read-only from Norman split labels in unmerged local remediation commit `d932d0e`, not yet on `main` `6cb7262`).*

- **Train set:** `86,623` cells, `223` perturbations incl. `ctrl` (`98` single, `124` combo; `19` training combos lack one atomic single).
- **Evaluated perturbations (`n=30`):** `5` unseen single, `5` unseen combo, `8` seen single, `12` seen combo (`20` seen sampled from `222` training perturbations with `np.random.seed(42)`).
- **Gene overlap across train/holdout (`11` holdout genes appear in training):**
  - **Unseen singles (`n=5`):** **`3/5`** appear inside training combinations (`PTPN12` in `12` train combos, `FOXL2` in `6`, `C19orf26` in `1`; mean `pearson_delta` **`+0.2274`**). Only **`2/5`** are truly gene-unseen (**`FOXO4`**, **`ARRDC3`**; mean `pearson_delta` **`-0.1310`**).
  - **Unseen combos (`n=5`):** `3/5` have **`2/2` singles in train** (`MAP2K6+IKZF3`, `FEV+ISL2`, `LHX1+ELMSAN1`); `2/5` have **`1/2` singles in train** with the other gene in `6` train combos (`FOXA3+FOXL2`, `FOXA1+FOXL2`). **`0/5` unseen combinations are double-gene-unseen.**
  - **Seen combo fallback:** `PTPN12+UBASH3A` contains held-out `PTPN12`, leaving **`14` pure-train-component combos** and **`3` `B3`-fallback combos** total.
- **Shared-gene dependence graph (`notebook03_stats_power_and_min_p.csv`, unmerged `d932d0e`):**
  - `30` evaluated perturbations form **`20` connected components** (`13` size-1, `4` size-2, `3` size-3).
  - `17` evaluated combos form **`12` connected components**.
  - `5` unseen combos form **`4` connected components** (`FOXA3+FOXL2` and `FOXA1+FOXL2` share `FOXL2`), fixing the exact untied two-sided minimum achievable component-level p-value at **`0.125`** (at `n=5`: `0.0625`).

### Metric Definitions and Known Metric Traps
All metrics use official `perturbation_metrics` (cross-checked in `tests/test_metrics.py`), applied to `log1p` of raw counts (**no library-size normalization**). Higher is better for correlations/cosines; lower is better for `mse`. Gaps are `model - baseline`.

- **`pearson_mean` is non-discriminative:** Every method including `B0` (no change) scores **`0.973–0.994`** because baseline expression dominates.
- **`top20_de_pearson` is baseline-inflated:** `B0` scores **`0.9235`** on unseen singles.
- **Oracle top-20 DE selection:** Top-20 genes are selected by `|true delta|`, inflating combo `top20_de_cosine` by **`+0.4422`** relative to full-gene cosine (`0.8311` vs. `0.3889`).
- **Scale insensitivity:** `pearson_delta` and `top20_de_cosine` are invariant to multiplying predicted deltas by any positive scalar.

---

## 2. Main Model and Baseline Group Means (`n=30`)

*Source: `results/tables/runs/full/notebook03_method_comparison.csv` and `notebook02_metrics_by_split_model.csv`.*

| Method | Group (`n`) | `pearson_mean` | `pearson_delta` | `mse` (↓) | `top20_de_pearson` | `top20_de_cosine` |
|---|---|---:|---:|---:|---:|---:|
| **`CellDISECT`** | seen combo (`12`) | `0.9843` | `0.4995` | `0.01072` | `0.9571` | `0.8495` |
| **`CellDISECT`** | seen single (`8`) | `0.9917` | `0.2917` | `0.00453` | `0.9549` | `0.5426` |
| **`CellDISECT`** | unseen combo (`5`) | `0.9834` | `0.3155` | `0.01234` | `0.9219` | `0.7890` |
| **`CellDISECT`** | unseen single (`5`) | `0.9898` | `0.0840` | `0.00648` | `0.9735` | `0.4437` |
| **`B0_control`** (no change) | seen combo (`12`) / single (`8`) | `0.9728` / `0.9932` | `NaN` | `0.01151` / `0.00296` | `0.6424` / `0.8305` | `0.0000` |
| **`B0_control`** (no change) | unseen combo (`5`) / single (`5`) | `0.9784` / `0.9944` | `NaN` | `0.01064` / `0.00295` | `0.7807` / `0.9235` | `0.0000` |
| **`B1_mean_delta`** | seen combo (`12`) / single (`8`) | `0.9818` / `0.9929` | `0.7600` / `0.4014` | `0.00587` / `0.00373` | `0.7548` / `0.8403` | `0.8207` / `0.3830` |
| **`B1_mean_delta`** | unseen combo (`5`) / single (`5`) | `0.9866` / `0.9962` | `0.7821` / `0.7705` | `0.00485` / `0.00143` | `0.8440` / `0.9520` | `0.7922` / `0.8384` |
| **`B2_random_delta` (`mean_of_5`)** | seen combo (`12`) / single (`8`) | `0.9685` / `0.9839` | `0.4997` / `0.2778` | `0.01066` / `0.00670` | `0.7145` / `0.8008` | `0.5474` / `0.2622` |
| **`B2_random_delta` (`mean_of_5`)** | unseen combo (`5`) / single (`5`) | `0.9716` / `0.9883` | `0.4035` / `0.4805` | `0.01165` / `0.00440` | `0.8385` / `0.8572` | `0.4782` / `0.4738` |
| **`B3_additive`** (combos only) | seen (`12`) / unseen (`5`) | `0.9938` / `0.9954` | `0.9212` / `0.9327` | `0.00206` / `0.00158` | `0.9483` / `0.9893` | `0.9625` / `0.9826` |

- **Seen vs. unseen model averages:** `pearson_delta` `0.4164` (`n=20`) vs. `0.1998` (`n=10`); `top20_de_cosine` `0.7267` vs. `0.6164`.
- **Negative `pearson_delta` perturbations (`5/30`):** `STIL` (`-0.2229`, `cos20 = -0.7249`), `ARRDC3` (`-0.1762`), `BCORL1` (`-0.1006`), `FOXO4` (`-0.0858`), `FOXF1` (`-0.0116`).
- **Effect-size ratios (`pred_delta_l2 / true_delta_l2`, `notebook03_summary.json`):** `CellDISECT` single-gene predictions are inflated (`1.269` seen, `1.290` unseen) while combos are slightly shrunk (`0.932` seen, `0.786` unseen); `B1` shrinks combos (`0.580` seen, `0.552` unseen).
- **`B1` alignment confounding (`n=13` singles):** `B1` averages `0.7705` on unseen singles vs. `0.4014` on seen singles, correlating negatively with model `pearson_delta` (**`r = -0.6621`**; `KLF1` model `0.7860` vs. `B1` `-0.0894`; `MAP2K3` model `0.5082` vs. `B1` `-0.6464`).

---

## 3. Combo Direction Diagnosis and `B3_additive` Comparison

*Sources: `combo_direction_diagnosis_summary.json` (on `main` `6cb7262`, frozen Linux inference run `c02ff74`; `0.00960293` max `|Δpd|` vs. NB03 due to unseeded `rsample()`, `control_profile_max_abs_diff = 0.0`), plus `combo_direction_rel_err_audit.csv`, `b3_fallback_manifest.csv`, and `baseline_clipping_sensitivity_summary.json` (unmerged local remediation commit `d932d0e`, not yet on `main`).*

- **Direction similarity (`17` combos):** Full-gene cosine averages **`0.3889`** (`CellDISECT`; `seen 0.4461`, `unseen 0.2516`) vs. **`0.9255`** (`B3`; `seen 0.9219`, `unseen 0.9341`). Top-20 gene overlap averages **`4.71/20`** (`CellDISECT`) vs. **`13.35/20`** (`B3`).
- **Pairwise similarity across the `17` combo delta vectors:** mean pairwise cosine is **`0.6421`** (`CellDISECT`) vs. **`0.5924`** (`B3`) vs. **`0.5835`** (true) — model predictions are more similar to each other than the observed combinations are.
- **Win counts vs. `B3` (exact denominators):**
  - All `17` combos (`12` components): `pearson_delta` **`0/17`** (mean gap `-0.4792`), `mse` **`0/17`** (`+0.00927`), `top20_de_cosine` **`1/17`** (`-0.1367`). The sole win is fallback pair **`PTPN12+UBASH3A`** (`0.9295` vs. `0.8260`).
  - Pure-train-component combos excluding `3` fallbacks (`n=14`): **`0/14`**, **`0/14`**, **`0/14`**.
- **Relative L2 error vs. magnitude ratio (metric correction):** Legacy column `relnorm_model_vs_model_add` mean **`0.4424`** (`cos = 0.9376`) is the **relative L2 error** `||d_model - d_model_add|| / ||d_model_add||`, **not** the magnitude ratio. Law-of-cosines roots average `0.6744` and `1.2009`; the unique magnitude ratio `||d_model|| / ||d_model_add||` is **`BLOCKED`** without `model_add_l2` / `model.pt`. Mean `model_l2 / B3_l2` is `0.8813`.
- **Mandatory `B3` fairness qualifiers:** (1) **Information asymmetry** — `B3` uses observed training single-gene deltas, whereas unseen predictions rely on GenePT embeddings; (2) **`3/17` mean-single fallbacks** (`FOXA1+FOXL2`, `FOXA3+FOXL2`, `PTPN12+UBASH3A`); (3) **Negative `pred_log` values** occur on all `17/17` `B3` rows (`336–493` genes, min `-0.4111`, `0` underflows; non-negative clipping shifts `|Δpd| ≤ 0.001352`, `|Δmse| ≤ 7.19e-5`, `|Δcos20| ≤ 0.002845`). `B1` and `B2` have `0` negative `pred_log` rows.

---

## 4. Win Counts and Post-Hoc Exploratory Statistical Analyses

*Sources: remediated v2.1.0 outputs from unmerged local commit `d932d0e` (`scripts/stats_uncertainty.py` v2.1.0, `seed=0`, `10,000` resamples/permutations; note `main` `6cb7262` still stores the earlier v1 stats tables without the `71→65` deduplication or component Holm/BH columns): `notebook03_stats_win_counts.csv` (`win_counts_11`), `notebook03_stats_model_vs_baseline_gaps.csv` (`65` unique tests — `6` duplicate `B3` `seen`/`unseen` aliases removed from `71`), `notebook03_stats_model_vs_b3_gaps.csv` (`9` sensitivity subset), `notebook03_stats_bootstrap_sensitivity.csv`, and `notebook03_stats_provenance.json`. All p-values are **two-sided exploratory post-hoc descriptors**, not confirmatory tests.*

### Overall win counts (`win_counts_11`, `m=11`; `B0 pearson_delta` undefined)

| Baseline | Metric | Wins / `n` | Sign `p` (Holm-11 / BH-11) | Pert. Wilcoxon `p` (Holm-11 / BH-11) | Comp. Wilcoxon `p` (Holm-11 / BH-11) |
|---|---|---:|---|---|---|
| `B0_control` | `top20_de_cosine` | `28/30` | `8.68e-7` (`9.55e-6` / `9.55e-6`) | `1.30e-7` (`1.43e-6` / `1.43e-6`) | `1.91e-5` (`2.10e-4` / `2.10e-4`) |
| `B0_control` | `mse` (↓) | `9/30` | `0.0428` (`0.1711` / `0.0588`) | `0.0549` (`0.2197` / `0.0755`) | `0.0240` (`0.1198` / `0.0376`) |
| `B1_mean_delta` | `pearson_delta` | `6/30` | `0.00143` (`0.00859` / `0.00262`) | `3.80e-4` (`0.00228` / `6.97e-4`) | `0.00271` (`0.0190` / `0.00597`) |
| `B1_mean_delta` | `top20_de_cosine` | `16/30` | `0.8555` (`1.0` / `0.8555`) | `0.9193` (`1.0` / `0.9193`) | `0.8408` (`1.0` / `0.8408`) |
| `B1_mean_delta` | `mse` (↓) | `4/30` | `5.95e-5` (`4.76e-4` / `1.64e-4`) | `3.05e-5` (`2.44e-4` / `8.39e-5`) | `2.61e-4` (`0.00261` / `0.00134`) |
| `B2` (`mean_of_5`) | `pearson_delta` | `13/30` | `0.5847` (`1.0` / `0.6431`) | `0.3387` (`1.0` / `0.4140`) | `0.2943` (`0.8828` / `0.3596`) |
| **`B2` (`mean_of_5`)** | **`top20_de_cosine`** | **`22/30`** | **`0.0161` (`0.0806` / `0.0253`)** | **`0.00761` (`0.0381` / `0.0120`)** | **`0.1054` (`0.4216` / `0.1449`)** |
| `B2` (`mean_of_5`) | `mse` (↓) | `13/30` | `0.5847` (`1.0` / `0.6431`) | `0.7766` (`1.0` / `0.8542`) | `0.7841` (`1.0` / `0.8408`) |
| `B3_additive` | `pearson_delta` | `0/17` | `1.53e-5` (`1.53e-4` / `5.59e-5`) | `1.53e-5` (`1.53e-4` / `5.59e-5`) | `4.88e-4` (`0.00439` / `0.00134`) |
| `B3_additive` | `top20_de_cosine` | `1/17` | `2.75e-4` (`0.00192` / `6.04e-4`) | `2.90e-4` (`0.00203` / `6.38e-4`) | `0.00488` (`0.0293` / `0.00895`) |
| `B3_additive` | `mse` (↓) | `0/17` | `1.53e-5` (`1.53e-4` / `5.59e-5`) | `1.53e-5` (`1.53e-4` / `5.59e-5`) | `4.88e-4` (`0.00439` / `0.00134`) |

- **Omnibus `gaps_65` summary (`m=65` unique hypotheses):** Perturbation-level `< 0.05`: **`23`** raw → **`10`** (Holm-65) / **`20`** (BH-65). Component-level `< 0.05`: **`22`** raw → **`5`** (Holm-65) / **`14`** (BH-65). In sensitivity subset `model_vs_b3_combo_gaps_9`, component `seen_combo top20_de_cosine` (`0.0273`) shifts to Holm-9 **`0.1094`** (BH-9 `0.0410`); all `unseen_combo` tests hit the `n_components=4` exact floor **`0.125`**.

### Mixed `B2_random_delta` evidence & single-draw vs. averaged-draw distinction
*Sources: `notebook03_stats_b2_per_draw.csv`, `b2_draw_manifest_summary.json`, and `notebook03_stats_bootstrap_sensitivity.csv` (unmerged local remediation commit `d932d0e`, not yet on `main` `6cb7262`).*

The `B2` `top20_de_cosine` comparison (`mean_gap = +0.2424` perturbation-weighted; `+0.2053` component-equal-weighted) is **genuinely mixed — neither uniformly failing nor robustly superior**:

- **Tests/intervals favoring `CellDISECT` (`< 0.05` or excluding `0`):** Perturbation-level Wilcoxon raw `p = 0.00761`, **Holm-11 `0.0381`**, **BH-11 `0.0120`**, **BH-65 `0.0247`**; sign test raw `0.0161`, **BH-11 `0.0253`**; percentile bootstrap 95% CI **`[+0.0176, +0.4426]`** (`seed=0`).
- **Tests/intervals NOT reaching significance or crossing `0`:** Sign test **Holm-11 `0.0806`**; Wilcoxon **Holm-65 `0.3502`**; component-level Wilcoxon (`20` components) raw **`0.1054`**, **Holm-11 `0.4216`**, **BH-11 `0.1449`**, Holm-65 `1.0`, BH-65 `0.2390`; **BCa 95% CIs cross `0` on all 3 seeds** (`seed=0`: `[-0.0005, +0.4296]`, `seed=1`: `[-0.0042, +0.4297]`, `seed=42`: `[-0.0162, +0.4316]`); **cluster bootstrap** crosses `0` (`[-0.0195, +0.4577]`); **component-equal bootstrap** crosses `0` (`[-0.0438, +0.4414]`).
- **Single-draw vs. 5-draw averaging (`150` draws; `0` self-draws; `5/30` perts have a duplicate draw):**

| Metric | Individual draws (`draw_0..4` wins / `30`) | Single-draw mean (SD) | `mean_of_5` wins / `30` | Draws surviving Holm-15 / BH-15 |
|---|---|---:|---:|---:|
| `top20_de_cosine` | `20, 17, 18, 19, 21` (`draw_0` `p=0.0427`, `draw_4` `p=0.0234`) | **`19.0`** (`1.58`) | **`22`** | **`0/5`** |
| `pearson_delta` | `14, 9, 13, 13, 11` | `12.0` (`2.00`) | `13` | `0/5` |
| `mse` (↓) | `14, 10, 13, 13, 11` | `12.2` (`1.64`) | `13` | `0/5` |

Averaging five random draws inflates `top20_de_cosine` wins by **`+3.0` perturbations** over a typical single random draw.

---

## 5. Control-Cell Gene-Dispersion Observations (Descriptive Only)

*Sources: `combo_diagnosis_gene_followup.csv` and `combo_diagnosis_gene_followup_metadata.json` (generated by `scripts/gene_followup.py` v2.1.0 in unmerged local remediation commit `d932d0e`, not yet on `main` `6cb7262`, which retains the earlier `A.X`-based CSV; `7,353` raw control cells from `layers["counts"]`; control library sizes `373–10,750`, median `3,274`, `28.82×`, CV `0.3214`).*

- **Raw-count CV is strongly confounded by mean expression and sequencing depth:** Genome-wide `Spearman(mean, CV)` = **`-0.9903`** (raw counts) and **`-0.9819`** (linear size-factor-normalized `sfnorm`). `log1p` compression shifts legacy `A.X` counts below `cv < 0.5` (`13/25` in `A.X` vs. `7/25` `sfnorm` vs. `3/25` raw); **no arbitrary `cv < 0.5` cutoff classifies housekeeping genes**.
- **Representative top-25 error genes:**

| Gene | Error Role (17 combos) | `mean_raw` | `cv_raw` | `pois_cv_raw` | `fano_raw` | `fano_sf` | `nb_phi_sfnorm` | `R²` (raw lib size) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| **`TIMP4`** | FP `13` | `0.00068` | `38.34` | `38.35` | **`0.9995`** | `1.13` | `176.6` *(noisy low mean)* | `0.0%` |
| `RP11-102M11.2` | FP `17` | `0.0170` | `25.29` | `7.67` | `10.87` | `7.20` | `450.3` | `0.1%` |
| **`HIST1H4C`** | wrong-sign `8` (true top-20 `14`) | `50.96` | `0.998` | `0.140` | `50.77` | `37.62` | **`0.788`** | `22.9%` |
| **`YBX1`** | other (top-25 SSE) | `70.52` | `0.365` | `0.119` | `9.41` | `4.10` | **`0.045`** | **`62.4%`** |
| `PTMA` | other (top-25 SSE) | `46.39` | `0.468` | `0.147` | `10.16` | `4.60` | `0.080` | **`55.5%`** |
| `HIST1H1C` | FP `2` (true top-20 `2`) | `11.86` | `1.056` | `0.290` | `13.23` | `9.59` | `0.770` | `17.2%` |

- `HIST1H4C` exhibits **`17.70×`** higher size-factor-normalized NB overdispersion than `YBX1` (`0.7881` vs. `0.0445`) at comparable high expression. **These are descriptive statistics of unperturbed control cells only — they do not establish biological causation or explain why the model predicted the wrong sign.**

---

## 6. Kang PBMC — Adapted One-Split Execution Check (Notebook 01)

*Sources: `results/tables/runs/full/notebook01_kang_metrics.csv`, `notebook01_train_info.json`.*

- Early stop at epoch **`390`** (`865.11 s`; `78` `opt1` updates, `77` with adv, `312` frozen, `390` `opt2`; `weighted_classifier=True`).

| Method | Gene Set (`n`) | `pearson` | `delta_pearson` |
|---|---|---:|---:|
| `CellDISECT` | all genes (`5,000`) | `0.9286` | `0.8268` |
| `CellDISECT` | top-20 DE by `|true delta|` (`20`) | `0.7904` | `0.8934` |
| `B0_control_no_change` | all genes (`5,000`) | `0.7539` | — |
| `B0_control_no_change` | top-20 DE by `|true delta|` (`20`) | `-0.2106` | — |

- **Qualification (`CONDITIONAL GO` as execution check only):** Unlike Megas et al. (2025) (8 cell-type splits, Scanpy Wilcoxon `|logFC|` top-20 DEGs, Pearson/Delta Pearson/EMD, `Biolord`/`scDisInFact`), NB01 executes **1 split** (`CD14 Mono`), trains **from scratch**, selects DEGs by `|true delta|`, omits EMD, and evaluates **`B0` only**. Raw `kang_normalized_hvg.h5ad` and `model.pt` are absent locally (`BLOCKED`).
