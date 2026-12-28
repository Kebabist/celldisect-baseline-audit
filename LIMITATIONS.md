# Limitations and Future Work

This document separates **current limitations** of the completed CellDISECT audit from **recommended future work** (unexecuted). Older detailed notes are preserved in [`docs/limitations.md`](docs/limitations.md).

**Status labels:** `PASSED` / `FAILED` / `UNVERIFIED` / `BLOCKED` / `CONDITIONAL GO`.

---

## Part A — Current Limitations

### 1. Experimental design and generalization limits
- **Single training seed and single split (`CONDITIONAL GO`):** Both Norman (NB02, early stop epoch `570`) and Kang (NB01, epoch `390`) ran once on one GPU (`GTX 1080 Ti`). Training-seed variance and split variance are **zero-replicated (unmeasured)**. GPU kernels are non-deterministic across hardware/driver builds.
- **Perturbation-label holdout, not gene-disjoint (`CONDITIONAL GO`):** On the `seed=42` Norman split, `3/5` "unseen" singles appear in training combos (`PTPN12`: `12`, `FOXL2`: `6`, `C19orf26`: `1`), leaving only **`2/5` truly gene-unseen singles** (`FOXO4`, `ARRDC3`). **`0/5` unseen combinations are double-gene-unseen** (`3/5` have `2/2` singles in train; `2/5` have `1/2`). Results cannot support claims of zero-shot generalization to unseen gene combinations.
- **Single cell line, modality, and covariate (`CONDITIONAL GO`):** Norman evaluates K562 **CRISPRa (gain-of-function)** perturbations with a single covariate (`perturbation`, triggering `zs_num == 1` bypass in `celldisect==0.1.7`); GEARS also mislabels `obs['cell_type']` as `"A549"`. Findings do not transfer automatically to other modalities, cell types, or multi-covariate settings.
- **Small evaluation subsets and shared-gene dependence:** Unseen groups have `n=5` (`4` connected components for unseen combos, exact untied `min_p = 0.125`); `30` eval perturbations form `20` components (`17` combos form `12`). Only `20/222` training perturbations are evaluated as "seen."
- **Kang NB01 scope:** Adapted single-split execution check (`CD14 Mono`, trained from scratch, `|delta_true|` top-20 DEGs, no EMD, `B0` only) — **not** a reproduction of the preprint's 8-split Kang benchmark.

### 2. Baseline and metric limits
- **Baseline information asymmetry (`B3_additive`):** `B3` accesses observed training single-gene deltas, unlike GenePT-based unseen predictions; it uses mean-single fallback on `3/17` combos and has negative `pred_log` on `336–493` genes across all `17/17` rows (clipping `|Δpd| ≤ 0.001352`). No learned linear baseline (e.g., GenePT Ridge) was included in the frozen run.
- **`B1` alignment confounding:** Across `13` single-gene perturbations, `B1` scores `0.7705` on unseen singles vs. `0.4014` on seen singles (`r(B1_pd, model_pd) = -0.6621`).
- **Metric traps:** `pearson_mean` (`0.973–0.994`) and `top20_de_pearson` (`B0 = 0.9235` unseen singles) are baseline-inflated; `pearson_delta`/`top20_de_cosine` ignore effect scale; oracle top-20 DEGs inflate combo cosine by `+0.4422`; and `perturbation_metrics` applies `log1p` directly to raw counts without library-size normalization.
- **GenePT embedding anisotropy:** Mean off-diagonal cosine among the `37` evaluated genes is `0.8426` (max `FOXA1`/`FOXA3 = 0.9879`); unseen combos receive additive embeddings.
- **Gene-dispersion interpretation:** Control-cell `fano_sf` and `nb_phi_sfnorm` are descriptive observational statistics; they do **not** prove biological mechanisms or explain model failure modes. Raw-count CV (`Spearman(mean, CV) = -0.9903`) is heavily confounded by mean expression and sequencing depth.

### 3. Statistical uncertainty limits
- **Post-hoc exploratory status (`CONDITIONAL GO`):** The pre-run protocol planned descriptive reporting; `scripts/stats_uncertainty.py` v2.1.0 was added post-hoc. CIs/p-values quantify perturbation-set variation on one fixed `seed=42` split and single run only.
- **Mixed `B2_random_delta` evidence:** On `top20_de_cosine` (`22/30` after 5-draw averaging vs. `19.0/30` single-draw mean), perturbation-level Wilcoxon passes Holm-11 (`0.0381`) and BH-11 (`0.0120`), but sign Holm-11 (`0.0806`), Wilcoxon Holm-65 (`0.3502`), component Wilcoxon (`0.1054`, Holm-11 `0.4216`), BCa/cluster/component-equal 95% CIs (all crossing `0`), and per-draw multiplicity (`0/15` surviving Holm-15/BH-15) do not confirm robust superiority.
- **Unseeded latent sampling:** `predict_perturbation(..., seed=0)` does not seed PyTorch RNG (`dist.rsample()` active in `.eval()`), producing the `0.0096` inference residual between NB03 and `diagnose_combo_direction.py`.

### 4. Missing evidence, provenance, and causal limits
- **Missing trained checkpoints (`BLOCKED`):** `checkpoints/full/{notebook02_norman,notebook01_kang}/model.pt` are absent locally, blocking `model_add_l2` (unique `||d_model||/||d_model_add||`), causal rescoring of `px_cf.mean` vs. `px_cf.mu`, and empirical `rsample()` variance measurement.
- **Missing Kang raw file (`BLOCKED`):** `data/kang_normalized_hvg.h5ad` is absent locally, blocking checksum/split audit and `UP-G1` (`weighted_classifier=True`) impact quantification.
- **Omitted supplementary appendices (`BLOCKED`):** *Appendix Note X* (Supp. Note 1 p. 6) and *Appendix A / Corollary 1* (p. 7) are absent from the official Europe PMC `PPR1032227` ZIP bundle.
- **Unverified preprint-era code state (`UNVERIFIED`):** No lockfile or exact commit SHA is pinned in `stathismegas/CellDISECT_reproducibility`; the preprint era is bounded (`pre-0.1.0` to `0.1.3`/`0.1.4`) rather than tied to one commit.
- **Absence of controlled ablations (`UNVERIFIED`):** No single-factor retraining ablation isolates `adv_period=5`, `reconst_loss_x_cf` (`logsumexp` vs. `mean(cat(exp))`), unconstrained pairing, or `kl_z_shared` (`0.1.7` vs. `0.1.6`). **No causal effect on Norman metrics is established.**
- **Dataset licensing & external install (`BLOCKED` / `UNVERIFIED`):** Norman Harvard Dataverse license returned `HTTP 403` (`BLOCKED`); Kang Google Drive has no stated license; clean Linux `scripts/setup_linux.sh` install is `UNVERIFIED`.
- **Review independence disclosure:** Final bounded closure review was performed within the same AI-assisted session lineage as the forensic reconciliation; **no external cross-model review (GPT-6.3 Astra Extra High) has been executed or is claimed.**
- **Public-release hygiene (active owner-only items on already-public repo):** Cached `refs/pull/1/head` (`edb77ea...`, closed PR #1) remains live on GitHub and includes `25` pre-rewrite commits; `3` reachable commits (`5981ba8`, `9c3f5d1`, `c02ff74`) carry a non-email 16-character author/committer string; and the ImgBot GitHub App installation requires manual owner review. See [`docs/GITHUB_PUBLIC_RELEASE_CHECKLIST.md`](docs/GITHUB_PUBLIC_RELEASE_CHECKLIST.md). *(Repository visibility is already `public` and was not changed.)*

---

## Part B — Recommended Future Work *(Unexecuted)*

These items are **not** required to interpret the completed audit accurately, and none have been executed:

1. **Priority A — Read-only artifact recovery (Linux host):** Confirm presence, size, and SHA-256 of `checkpoints/full/*/model.pt`, `data/kang_normalized_hvg.h5ad`, and original environment logs before considering retraining.
2. **Priority B — Inference-only Norman rescore *(contingent on `model.pt`)*:** Measure unique `||d_model||/||d_model_add||`, `dist.rsample()` variance vs. deterministic `qz.loc`, and paired `px_cf.mean` vs. `px_cf.mu` predictions with fixed weights and identical control cells.
3. **Priority C — Zero-CellDISECT-training baselines (CPU):** Compare frozen `0.1.7` predictions against regularized linear `GenePT → Δexpression` (Ridge, train-only CV), type-stratified `B1`, non-negative-clipped `B3`, and mean-centered / non-oracle metrics on the same `seed=42` split (still a label holdout).
4. **Priority D — Controlled multi-seed training ablations *(requires explicit compute approval)*:** Single-factor arms with matched seeds testing (a) `adv_period` `opt1` gating, (b) `reconst_loss_x_cf` `logsumexp` per-cell NLL, (c) truly gene-disjoint splits with double-gene-unseen combinations, and (d) multi-covariate Kang `zs_num=2` across multiple splits after addressing `UP-F`/`UP-G1`.
5. **External review / licensing:** Optional independent cross-model review (e.g., GPT-6.3 Astra Extra High) and manual browser verification of Norman Dataverse license terms.

---

## Part C — Seven-Dimensional Audit Closure Summary

| # | Dimension | Status |
|---:|---|---|
| 1 | Supplementary-material integrity | **`PASSED`** *(main bundle)* / **`BLOCKED`** *(*Appendix Note X*, *Appendix A / Corollary 1*)* |
| 2 | Mathematical consistency | **`FAILED`** *(internal supplement contradictions + CF loss defects)* |
| 3 | Paper-to-code consistency | **`FAILED`** *(pairing, CF loss, `px_cf.mu`, `adv_period=5`, `kl_z_shared`, Kang scope)* |
| 4 | Version attribution | **`CONDITIONAL GO`** *(era bounded; single preprint SHA `UNVERIFIED`)* |
| 5 | Experimental interpretation | **`CONDITIONAL GO`** *(descriptive only; `B3` asymmetry & `0/5` double-unseen)* |
| 6 | Statistical defensibility | **`CONDITIONAL GO`** *(exploratory post-hoc; mixed `B2`; single seed/split)* |
| 7 | Public documentation readiness | **`CONDITIONAL GO`** *(pending final owner approval before commit/push)* |

*Reopening triggers:* recovery of Linux `model.pt` contradicting frozen tables or altering causal conclusions; author release of *Appendix Note X*, *Appendix A / Corollary 1*, or an exact preprint lockfile/SHA; a peer-reviewed v2 of Megas et al. (2025); or discovery of a concrete numerical error in `results/tables/runs/full/`.
