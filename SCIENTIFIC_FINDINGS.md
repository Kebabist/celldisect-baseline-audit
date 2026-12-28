# Scientific Findings — CellDISECT Specification vs. `celldisect==0.1.7`

This document consolidates the mathematical, supplementary-material, implementation-level, and version-lineage findings from the closed CellDISECT audit. Every claim separates **direct observations**, **mathematical properties**, **hypotheses**, and **unestablished causal effects**.

**Status labels:** `PASSED` / `FAILED` / `UNVERIFIED` / `BLOCKED` / `CONDITIONAL GO`.

---

## 1. Methodological and Mathematical Background

The reference preprint (**Megas et al., 2025**, bioRxiv [`10.1101/2025.06.03.657578v1`](https://doi.org/10.1101/2025.06.03.657578), posted `2025-06-06`, Europe PMC [`PPR1032227`](https://europepmc.org/article/PPR/PPR1032227), `CC BY-NC-ND 4.0`, **not peer reviewed**) and its official 8-page **Supplementary Note 1** propose modeling observed RNA count vector $x \in \mathbb{R}^G$ conditioned on $C$ covariates $s = (s_1,\dots,s_C)$ using:

- $C+1$ encoders $q_{\phi_i}(z_i \mid s, x)$ for background latent $z_0$ and covariate-specific latents $z_1,\dots,z_C$.
- $C+1$ decoders $p_{\lambda_i}(x \mid z_i, s_{-i})$ (Decoder `0` takes $(z_0, s)$; Decoder $k \neq 0$ takes $(z_k, s_{-k})$), defaulting to a Zero-Inflated Negative Binomial (`ZINB`) likelihood.
- Prior encoders $p_{\chi_i}(z_i \mid s_i)$ (count inconsistent between text sections; see Section 2).
- $C$ alignment classifiers predicting $s_i$ from $z_i$ and $C^2$ adversarial classifiers predicting $s_i$ from $z_j$ ($j \in \{0,\dots,C\},\, j \neq i$).
- Counterfactual semi-autoencoding over synthetic counterfactual pairs $(c, c')$ during training.

**Primary evidence note:** Preprint and supplement PDFs are `CC BY-NC-ND 4.0` and are **not** bundled in this repository; short technical descriptions and exact page/equation citations are provided below (hashes in [`REPRODUCIBILITY_AND_PROVENANCE.md`](REPRODUCIBILITY_AND_PROVENANCE.md)).

---

## 2. Internal Inconsistencies in the Preprint and Supplementary Note 1

*Evidence source: Megas et al. (2025) main PDF (45 pp., pp. 21–24) and official Supplementary Note 1 PDF (`EMS206282-supplement-Supplementary_Note_1.pdf`, 8 pp., Eqs. 1–29).*

| ID | Finding | Exact Citation | Technical Explanation | Scientific Significance | Status | What Cannot Be Inferred |
|---|---|---|---|---|---|---|
| **SUP-1** | `z_0` KL inclusion contradiction | Supp. Note 1 p. 1 Eq. (1), p. 2 Eq. (10), p. 3 Eq. (13) vs. p. 7 §2.5 Eq. (28) | Propositions 1 and 2 sum KL over $i = 0 \dots C$ with factor $1/(C+1)$ (using undefined $s_0$ in Fig. 2), whereas Eq. (28) sums KL over $i = 1 \dots C$ with factor $1/C$ (omitting $z_0$). | Code divergence on `kl_z_shared` (pre-`0.1.7` vs. `0.1.7`) cannot be attributed purely to coding error; the written specification itself contains two conflicting KL sums. | **`FAILED`** | Which formulation was mathematically intended as the canonical training objective. |
| **SUP-2** | Counterfactual penalty contradiction (MSE vs. NLL) | Supp. Note 1 p. 5 §1.4.1 vs. p. 7 Eq. (28) and main PDF p. 22 | §1.4.1 prose specifies penalizing counterfactual predictions with *"mean square error from the counterfactual pair"*, whereas Eq. (28) and main PDF p. 22 specify negative log-likelihood $-\log \hat{p}(x' \mid x, s', s)$. | Ambiguity between distribution-based NLL and point-estimate MSE in the theoretical description. | **`FAILED`** | Whether early prototypes used MSE before switching to NLL. |
| **SUP-3** | Prior-encoder count and notation shifts | Main PDF pp. 21–22; Supp. Note 1 pp. 2–6 | Main p. 22 cites `n` prior encoders $\psi_0,\dots,\psi_n$; Supp. Note 1 p. 2 cites $C+1$ prior encoders; p. 6 cites $n$ encoders $\psi_1,\dots,\psi_n$. Proposition numbering shifts (`Identifiability` is Prop. 2 in main PDF, Prop. 3 in Supp. Note 1). Supp. Note 1 p. 4 references nonexistent *"proposition 4"*; p. 3 misattributes the $z_0$ non-erasure claim to Prop. 3; p. 4 Proof Eq. (15) subtracts a single $f(I)$ rather than $\sum_i f(I_i)$; p. 6 defines library size $l$ per gene rather than per cell. | Confirms editorial/typographical inconsistencies inside the non-peer-reviewed preprint and supplement. | **`FAILED`** | That minor proof typos invalidate the underlying CellDISECT modeling idea. |
| **SUP-4** | Two omitted internal appendices | Supp. Note 1 p. 6 (*"Appendix Note X"*), p. 7 (*"Appendix A (see Corollary 1)"*) | Neither referenced appendix appears in the 8-page Supplementary Note 1 PDF or elsewhere in the official Europe PMC `PPR1032227` ZIP bundle. | Prevents auditing the cited derivations for the prior encoder and final loss corollary. Not reconstructed. | **`BLOCKED`** | Contents or validity of the omitted proofs. |

---

## 3. Implementation-Level Findings in `celldisect==0.1.7` (`a86f9f3`)

*Evidence source: Installed `celldisect==0.1.7` matched LF-normalized `7/7` against `Lotfollahi-lab/CellDISECT` commit `a86f9f3fc64e6aeeef294db919cefe3bfc3f85dd`; deterministic CPU probe output (`upstream_behavior_audit_evidence.json`) and full upstream matrix (`reports/upstream_behavior_audit.md`) are recorded in unmerged local remediation commit `d932d0e` (not yet on `main` `6cb7262`).*

### 3.1 Counterfactual pairing (`_module.py:1098-1124`)

- **Finding:** When `'cluster'` is present in `tensors`, pairing permutes within each cluster (`:1100-1114`), matching main PDF p. 23. When `'cluster'` is absent, pairing executes unconstrained mini-batch `random.shuffle(idx_shuffled)` (`:1115-1117`) and masks decoder $i$ post-hoc to rows where covariate $i$ is unchanged (`cf_difference[:, i]`, `:1134-1147`), keeping all cells for Decoder `0`.
- **Scientific significance:** Departs from the main PDF p. 22 and Supp. Note 1 §1.4.1 p. 5 specification of pre-training pairs drawn from the same cell type differing in at most one covariate.
- **Status:** **`FAILED`** (vs. paper pairing rule when `'cluster'` is absent).
- **What cannot be inferred:** Magnitude of any accuracy change caused by unconstrained batch shuffling on Norman without controlled retraining.

### 3.2 Counterfactual reconstruction loss `reconst_loss_x_cf` (`_module.py:1146-1151,1163`)

- **Finding:** Under `ensemble_method_cf=True` (used in NB01 and NB02), `px_.log_prob(x_cf[cf_difference[:, i]])` returns per-(cell, gene) tensors of shape `[B_i, G]` (`ZINB` `batch_shape=[]`, `event_shape=[]`). The code computes:
  $$\text{loss}_{\mathrm{cf}} = \frac{1}{G}\sum_{g=1}^{G} \left[-\log\left(\frac{1}{M}\sum_{m=1}^{M}\exp(\log p_{m,g})\right)\right]$$
  where $M = \sum_i B_i$ spans concatenated valid `(decoder, cell)` entries (for `zs_num == 1`, $M = B$ cells from Decoder `0` alone). Under `ensemble_method_cf=False` (`:1163`), it computes `-torch.mean(px_.log_prob(x_cf).sum(-1))` (summing rather than averaging over genes).
- **Mathematical properties & numerical stability (verified on CPU; recorded in `upstream_behavior_audit_evidence.json` `h4_reconst_loss_x_cf` on unmerged `d932d0e`):**
  - **Jensen's inequality:** Because $-\log(\cdot)$ is strictly convex, $-\log\left(\frac{1}{M}\sum_m p_{m,g}\right) \le \frac{1}{M}\sum_m(-\log p_{m,g})$, with equality **if and only if** all $M$ valid probabilities for gene $g$ are identical. On a skewed synthetic batch (`255 × -20`, `1 × -0.1`), true mean NLL is **`19.9223`** vs. upstream log-mean-exp **`5.6452`** (gap `14.2771`).
  - **`float32` underflow:** `exp(-103.9) = 1.401e-45`, while `exp(-104.0) = 0.0`. A **single** entry with `log_prob <= -104` underflows to `0.0` and silently zeroes its contribution and gradient; `-log(mean_probs)` becomes **`+inf`** specifically when **all** $M$ valid `(decoder, cell)` entries for at least one gene $g$ underflow to `0.0` simultaneously.
  - **Branch scale mismatch:** On a 12-gene synthetic input, `ensemble_method_cf=True` gives `3.4424` (mean over genes) vs. `ensemble_method_cf=False` giving `43.3460` (sum over genes).
- **Status:** **`FAILED`** (methodological departure from per-cell NLL, numerical instability, and branch-reduction inconsistency).
- **What cannot be inferred:** Whether replacing this loss with `logsumexp` per-cell NLL improves Norman prediction metrics (requires controlled retraining).

### 3.3 Counterfactual prediction output: `px_cf.mu` vs. `px_cf.mean` (`_model.py:1293` vs. `_module.py:963,968,974`)

- **Finding:** Under default `gene_likelihood="zinb"`, the ZINB unconditional expected count is $\mathbb{E}[X_g] = (1 - \pi_g)\mu_g$ (`px.mean`), whereas `px.mu` $= \mu_g$ is the conditional Negative Binomial component rate given non-dropout. `sub_forward_cf_avg` (`_module.py:963,968`) collects `px.mean`, then averages across cells and decoders via `torch.mean(torch.cat(xs), dim=0)` into shape `[G]` (`:974`). `predict_perturbation()` (`_model.py:1286-1295`, also `:586`, `:1058`) discards `x_avg` to preserve per-cell predictions and averages **`px_cf.mu`** instead of `px_cf.mean`.
- **Mathematical ratio (verified CPU probe, `h3_zinb_mu_vs_mean`):** For `nb`, `mu == mean`. For `zinb`, $\mu / \text{mean} = 1 / (1 - \pi)$: `1.1353×` (`zi_logit = -2`), `2.0000×` (`0`), `8.3891×` (`+2`), and `149.4137×` (`+5`).
- **Scientific significance:** Internally inconsistent with `sub_forward_cf_avg` and with the expected count under ZINB; mathematically capable of inflating predicted counts for zero-inflated genes.
- **Status:** **`FAILED`** (API/expectation mismatch); **`BLOCKED`** (causal impact on Norman metrics without `checkpoints/full/notebook02_norman/model.pt`).
- **What cannot be inferred:** That `px_cf.mu` caused the observed sparse-gene false positives or lag behind `B3` in the frozen Norman run.

### 3.4 Adversarial update schedule `adv_period = 5` (`trainingplan.py:391-410`) and `FairVI` lineage

- **Finding:** Neither the main PDF (p. 23) nor Supplementary Note 1 mentions `adv_period` or skipping `opt1.step()`. The library API default (`_model.py:778`) is `adv_period = 1`, while tutorials (`configs/experiment.yaml:31`) and the author benchmark parameter file (`reproduce_benchmarks/parameters/celldisect_params.py`, prior Tier 2 inspection) set `adv_period = 5`.
- **Historical lineage (`git show 4813e6a`, `346e73b`, `2023-06-01`):** `adv_period` originated in ancestor `scfair/trainingplan.py` (`FairVITrainingPlan`) as an alternating `1 : (adv_period - 1)` schedule: `opt1` updated when `current_epoch % adv_period == 0` and `opt2` updated when `current_epoch % adv_period != 0`. In `celldisect==0.1.7` (`trainingplan.py:391-410`), the guard around `opt2` is absent, separating three behaviors:
  1. Adversarial loss subtracted from VAE loss only when `current_epoch % adv_period == 0` **and** `kappa > 0` (`113/570` NB02 epochs, `77/390` NB01 epochs; `kl_weight(0)=0.0` under `n_epochs_kl_warmup=10`).
  2. Adversarial classifier optimizer (`opt2`) updates **every epoch** (`570/570` NB02, `390/390` NB01; note `ce_loss_mean` at `:403-412` would be unbound if `opt2 is None` on frozen epochs).
  3. Main VAE optimizer (`opt1`) updates **only when `current_epoch % adv_period == 0`** (`114/570` NB02, `78/390` NB01; `456` and `312` frozen-VAE epochs, directly corroborated by frozen `z_0_train = 30.9` / `z_1_train = 35.0` across 1-indexed `Epoch 2..5` jumping to `20.1` / `21.0` at `Epoch 6` in `notebooks/02_perturbation_prediction_tutorial.ipynb`). Both runs triggered first LR halving (`0.003 → 0.0015`) on their final epoch (0 reduced-LR epochs executed).
- **Status:** **`FAILED`** (undocumented vs. preprint/supplement; diverges from API default `1` and from `FairVI` `opt2` gating); **`UNVERIFIED`** (whether keeping `opt2` active on `5/5` epochs while freezing `opt1` on `4/5` epochs was intentional).
- **What cannot be inferred:** That `adv_period = 5` caused the Norman accuracy deficit (requires controlled ablation).

### 3.5 Post-preprint `kl_z_shared` and `available_attrs` (`9ec45ee`, `2026-11-02`)

- **Finding:** Commit `9ec45ee` (17 months post-preprint, released in `celldisect==0.1.7`) made two changes:
  1. **Added `kl_z_shared` against a fixed $\mathcal{N}(0,I)$ prior** (`_module.py:1172-1182`), changing `kl_loss` from `sum(kl_z_list) / len(kl_z_list)` (which matched Supp. Note 1 Eq. 28, `i=1..C`) to `(kl_z_shared + sum(kl_z_list)) / (1 + len(kl_z_list))` (moving toward Prop. 1's `i=0..C`, but with a fixed standard-normal prior instead of learned $p_{\chi_0}(z_0 \mid s_0)$).
  2. **Fixed adversarial classifier indexing** (`trainingplan.py:338-340`): `available_attrs = [k for k in range(self.zs_num) if k != i]`, replacing `z = zs[j-1]` (which wrongly fed $z_i$ to its own adversarial classifier when $C \ge 2$).
- **Structural weight vs. realized KL magnitude share** *(parsed directly from executed notebook progress-bar logs)*:
  - **NB02 Norman (`C=1`, `570` epochs):** `kl_z_shared` carries a **`50.0%` (`1/2`) structural weighting coefficient**, while its **realized training share** `z_0_train / (z_0_train + z_1_train)` had **median `39.1%` (range `37.2%–48.9%`; final epoch `570`: `40.1%` train, `43.9%` val)**. Because `zs_num == 1`, `available_attrs` has zero effect (loop executes only `(i=0, j=0)`).
  - **NB01 Kang (`C=2`, `390` epochs):** structural weight **`33.3%` (`1/3`)**; realized train share **median `17.2%` (range `15.1%–20.0%`; final epoch `390`: `18.7%` train, `24.1%` val)**. Both `kl_z_shared` and `available_attrs` are active.
- **Status:** **`CONDITIONAL GO`** (documented post-preprint modification contributing directly to `0.1.7` runs); **`UNVERIFIED`** (quantitative performance delta relative to `0.1.6`).
- **What cannot be inferred:** That `kl_z_shared` equals 50% of *realized* Norman KL magnitude, or that adding it improved or degraded Norman generalization.

### 3.6 Additional verified upstream behaviors (`UP-D`, `UP-E`, `UP-F`, `UP-G1`, `UP-G2`)

| ID | Behavior & Location | Scientific Significance | Status |
|---|---|---|---|
| **UP-D** | `zs_num == 1` (`_module.py:811-815`, commit `aa40d61`, `2025-11-09`): `sub_forward_cf` returns `None`, so Norman uses `Encoder 0 / Decoder 0` only. | Norman tests a single-expert adversarial CVAE path, **not** multi-covariate MoE counterfactual disentanglement. | **`PASSED`** *(intentional design verified)* |
| **UP-E** | Unseeded `dist.rsample()` & missing `.eval()` in `predict_perturbation()` (`_model.py:1219`; `scvi/nn/_base_components.py:290`). | Nominal `seed=0` seeds Python `random` only. Tiny CPU model gave `pred_max_abs_diff = 5.2363`, `pearson_delta_diff = 0.2812` unseeded (`0.0` torch-seeded). Accounts for the `0.00960293` Norman residual (`control_profile_max_abs_diff == 0.0`). | **`FAILED`** *(reproducibility defect)* |
| **UP-F** | Module-global `device='cuda'` (`_module.py:25,830,1176`). | Crashes `zs_num=2` CPU inference on CUDA-capable hosts (`RuntimeError`). Does not affect Norman (`zs_num=1`). | **`FAILED`** *(device-handling defect)* |
| **UP-G1** | `weighted_classifier=True` (`_model.py:165-170`) uses full `self.adata.obs[covar]`. | Mild label-frequency leakage from `valid`/`ood` splits (affects Kang NB01, not Norman NB02 where `weighted_classifier=False`). | **`FAILED`** *(split-leakage risk; Kang impact `BLOCKED`)* |
| **UP-G2** | `drop_last=3` (`_model.py:846`), `shuffle=True` on val/test (`data.py:54,65`), global `warnings.simplefilter('ignore')` (`__init__.py:3`), `model.save()` pickling 0.88 GB GenePT dict. | Operational, reproducibility, and memory hazards (caused Windows `MemoryError` on checkpoint save). | **`CONDITIONAL GO`** *(cataloged quirks)* |

---

## 4. Summary of Version and Lineage Findings

The June 2025 preprint **cannot** be attributed to a single exact commit hash or lockfile (`stathismegas/CellDISECT_reproducibility` contains no lockfile or pinned SHA). API naming cues (`new_cf_method` vs. `ensemble_method_cf`) bound the preprint era between pre-`0.1.0` (`dis2p`) and `0.1.3`/`0.1.4` (`0605d5c`/`a46ccc4`, which differ by 1 docstring line inside `celldisect/`), and **definitively exclude**:

- `celldisect==0.1.5` (`aa40d61`/`5b4c511`, `2025-11`): single-covariate `return None`, cell generation, gene importance.
- `celldisect==0.1.6` (`26c441d`/`56347a7`, `2026-03`): first `predict_perturbation()`, GenePT support, Norman tutorial.
- `celldisect==0.1.7` (`9ec45ee`/`a86f9f3`, `2026-11`): `kl_z_shared` and `available_attrs` fix (audited here).

Full timeline and SHA-256 hashes: [`REPRODUCIBILITY_AND_PROVENANCE.md`](REPRODUCIBILITY_AND_PROVENANCE.md).

---

## 5. How to Interpret These Findings

1. **Implementation bugs do not establish failure of the theoretical method.** All empirical scores in [`EXPERIMENTAL_RESULTS.md`](EXPERIMENTAL_RESULTS.md) measure the **released `celldisect==0.1.7` tutorial workflow**, not the theoretical CellDISECT architecture under the preprint's intended specification.
2. **Mathematical plausibility is not demonstrated causation.** Without `checkpoints/full/notebook02_norman/model.pt` and controlled single-factor training ablations, the effects of `px_cf.mu`, `adv_period=5`, `reconst_loss_x_cf`, and `kl_z_shared` on Norman metrics remain **unestablished**.
3. **Independent technical value:** Even without claiming paper reproduction, this audit documents concrete, reproducible numerical/API defects (`float32` underflow, Jensen gap, `px_cf.mu` vs. `.mean`, unseeded `rsample()`, `opt1`/`opt2` `adv_period` shift, `device='cuda'` crash) and separates preprint-era code from post-preprint additions.
