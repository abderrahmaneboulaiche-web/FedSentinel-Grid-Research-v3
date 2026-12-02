# FedSentinel-Grid Research v3 (`FULL_MODE` Executed)

[![Open Executed Notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/abderrahmaneboulaiche-web/FedSentinel-Grid-Research-v3/blob/main/FedSentinel_Grid_Research_v3_executed.ipynb)

Unified Centralized & Federated electricity-consumption anomaly detection, theft classification, self-supervised representation learning, multi-scale context modeling, contamination-robust training, hyperspherical OOD gating, lightweight edge scoring, multi-client drift monitoring, and 3-layer explainable RCA across **SGCC**, **UCI ElectricityLoadDiagrams20112014**, and **London Smart Meter**.

Executed end-to-end in **`FULL_MODE`** on **NVIDIA L4 (24 GB VRAM)** with **676 completed runs** (625 base v2 benchmark runs + 51 v3 extension blocks covering E0–E10), **98 notebook cells (49 code cells)**, **25 / 25 mathematical unit tests passed** (14 federated + 11 extension), and **0 runtime errors**.

---

## What's New in Research v3 (Extensions E0–E10)

All base v2 upgrades (4-channel `MambaClassifier`, 27-feature SGCC `handcrafted`, exact $O(\log L)$ Hillis-Steele parallel SSM scan verified to `max_abs_err=9.54e-07`, GPU-staged centralized & GPU-resident federated SGD, TF32 Tensor Cores, calibrated FL learning rates, and `GaussianLatentEBM`/`LatentNCEEBM` stability fixes) are preserved alongside **10 new research extensions**:

| Ext | Module | Core Architecture / Method | Key `FULL_MODE` Finding |
|---|---|---|---|
| **E0b** | Federated & Statistical Primitives | Exact Fed K-Means, Fed k-NN merge, Fed LogSumExp, Fed Mahalanobis, DriftMonitor, RetrainPolicy, Granger + Bonferroni | **11 / 11 unit tests passed** (`unit_tests_extension.json`) |
| **E1** | Self-Supervised Pretraining (`TimeMAELite`) | Masked temporal patch encoder (`60,196` params) + frozen kNN / Mahalanobis / IForest + cross-dataset transfer | Frozen `TimeMAELite` reaches **0.6766 PR-AUC (UCI)**, **0.5898 (London)**, **0.3542 (SGCC)**, and strong zero-shot transfer (`SGCC→London_d: 0.4657`, `UCI→London: 0.5029`) |
| **E2** | Multi-Scale Context (`CrossScaleAE`) | Cross-scale fine↔coarse Transformer AE (`scales ∈ {(1,), (1,2), (1,2,4)}`, `ctx ∈ {48, 96, 192}`) with active scale-1 bottleneck | `ctx1_scales1` hits **0.6134 PR-AUC on London** (`long24 AP=0.6362`) and **0.3848 on SGCC**; federated `+MultiScale` gains **+11.5 pts PR-AUC** on London (`0.4063` vs `0.2909`) |
| **E3** | Contamination-Robust Learning (`StableAuxAE`) | Disentangled stable/aux latents (`51,656` params) + trimmed loss under `0% / 5% / 10%` training contamination | Beats `TransformerAE` by **+7–8 pts PR-AUC on SGCC** (`0.3746` vs `0.3008` at 5% contamination; `0.3737` vs `0.2919` at 7.9% natural theft) |
| **E4** | Hyperspherical OOD Detection (`HyperOOD`) | Dual-branch Time + FFT Frequency hyperspherical encoder (`18,561` params) with kNN / Mahalanobis scoring | `London → UCI`: **0.9438 AUROC / 0.2542 FPR95** vs `0.1648 AUROC / 0.9940 FPR95` for naive reconstruction-error OOD; `UCI_d → SGCC`: **0.7795 AUROC** (`freq_only`, maha) |
| **E5** | Lightweight Edge Model (`PatchCNN`) | Ultra-compact patch CNN (`2,820` params) + compact prototype bank (`0.49 MB`) | **37.8× fewer parameters & FL comm/round (`0.108 MB`)** and **8.5× faster inference (`5.2 ms / 1k windows`)** than `MambaAE`, while outperforming it on London (`0.4387` vs `0.3444`) |
| **E6** | Multi-Client Drift & Retrain Policy | Per-client seasonal-residual Page-Hinkley/CUSUM + online causal quorum (`≥3/5` clients) with stationary negative control | **100% precision & recall** across both London & UCI: `inject_none` = no retrain, `inject_temporary_10d` = no retrain, `inject_persistent` = retrain triggered (`day 516` London, `day 540` UCI) |
| **E7** | 3-Layer Explainable RCA | Layer 1 temporal patch occlusion, Layer 2 robust feature-deviation z-scores, Layer 3 Bonferroni-corrected Granger association (strictly non-causal) | Occlusion top-patch hit rate **55.0% vs 38.1% random (SGCC)** and **64.0% vs 40.0% random (London)**; London peer-mean predictive link `p_adj=0.0111` (`reverse_p=0.774`) |
| **E8–E9** | Unified Central + Federated Ablation | 36 full ablation blocks (`Central` + 4 FL algos × 2 partitions × 2 datasets × `{0%, 10%}` contamination) comparing `Baseline`, `+SSL`, `+MultiScale`, `+Robust`, `Combined`, and `+OODhead` gating | Federated `+Robust` leads SGCC (**`0.4302` mean PR-AUC**, **`49.3 MB` comm**, +11.7 pts over Baseline); Federated `+MultiScale` leads London (**`0.4063` clean / `0.3858` contam**); OOD gating lowers FPR on **19 / 20 pairs** (100% of federated and `Combined+OODhead` pairs) |
| **E10** | `ExtendedResearchAgent` | Joint anomaly + OOD uncertainty + drift + RCA evidence engine (`results/agent/ext_demo_report.json`) | Flags dirty SGCC customer (`severity=high`, `joint_decision=anomaly_but_ood_uncertain`, `ood=0.0354>0.0126`, `5.11×` thr, RCA top z: `std +6.20σ`, `min -5.42σ`) while keeping control `severity=low`, `ood.flag=false` |

---

## Headline `FULL_MODE` Results

### 1. Core Benchmark — Real Customer Labels (`SGCC`, `label_type = real_customer`, test positive rate `8.54%`)
> Unsupervised detectors (including base autoencoders, `IsolationForest`, and v3 `TimeMAELite` frozen embeddings `0.0755–0.0892`) all stay near the `8.54%` prevalence floor on real SGCC customer labels, confirming that **supervised learning is essential for real customer-level theft detection**.

| Setting | Partition | Algorithm | Model | Accuracy | PR-AUC | ROC-AUC | F1 | FPR | Comm (MB) |
|---|---|---|---|---:|---:|---:|---:|---:|---:|
| **Centralized** | Pooled | Centralized | **MambaClassifier (4-ch)** | **0.8939 ± 0.0079** | **0.3381 ± 0.0393** | 0.7628 ± 0.0188 | **0.3834 ± 0.0261** | **0.0588** | 0.00 |
| Centralized | Pooled | Centralized | **RandomForest (27-feat)** | 0.8858 ± 0.0193 | 0.3251 ± 0.0279 | 0.7672 ± 0.0126 | 0.3578 ± 0.0113 | 0.0661 | 0.00 |
| **Federated** | IID | **FedRF Ensemble** | **RandomForest (27-feat)** | 0.8326 ± 0.0371 | **0.3066 ± 0.0408** | **0.7681 ± 0.0202** | **0.3429 ± 0.0204** | 0.1376 | **2.92** *(1 rnd)* |
| Federated | NonIID | **FedRF Ensemble** | RandomForest (27-feat) | 0.8386 ± 0.0205 | 0.2465 ± 0.0221 | 0.7169 ± 0.0050 | 0.2799 ± 0.0133 | 0.1172 | **2.86** *(1 rnd)* |
| Federated | NonIID | **SCAFFOLD** | MambaClassifier | 0.8193 ± 0.0450 | 0.2187 ± 0.0614 | 0.6787 ± 0.0423 | 0.2531 ± 0.0414 | 0.1385 | 63.19 |
| Centralized | Pooled | SSL-frozen (`TimeMAELite`) | IForest head | — | 0.0892 | 0.5098 | 0.1667 | 0.8784 | 0.00 |

### 2. v3 Unified Ablation — Federated Mean across 8 Settings (`FedAvg / FedProx / SCAFFOLD / FedAdam × IID / NonIID`, `synthetic_injected`)

| Dataset | Contam | Variant | Mean PR-AUC | Mean ROC-AUC | Mean F1 | Best Config (PR-AUC) | Mean Comm (MB) |
|---|---:|---|---:|---:|---:|---|---:|
| **SGCC** | `0.00` | Baseline (`TransformerAE`) | 0.3132 | 0.6624 | 0.3987 | FedAdam NonIID (0.3584) | 55.4 |
| SGCC | `0.00` | +SSL (`TimeMAE → TransAE`) | 0.3166 | 0.6664 | 0.4050 | FedAdam NonIID (0.3710) | 112.8 |
| SGCC | `0.00` | +MultiScale (`CrossScaleAE`) | 0.4074 | 0.7378 | 0.5102 | FedAdam IID (0.4172) | 249.0 |
| **SGCC** | `0.00` | **+Robust (`StableAuxAE`)** | **0.4300** | **0.7516** | **0.5504** | **FedAdam NonIID (0.4304)** | **49.3** |
| SGCC | `0.00` | Combined (`SSL+MultiScale+Trim`) | 0.4243 | 0.7473 | 0.5384 | FedAdam NonIID (0.4283) | 306.4 |
| **SGCC** | `0.10` | Baseline (`TransformerAE`) | 0.3129 | 0.6620 | 0.3976 | FedAdam NonIID (0.3574) | 55.4 |
| **SGCC** | `0.10` | **+Robust (`StableAuxAE`)** | **0.4302** | **0.7517** | **0.5509** | **FedAdam NonIID (0.4306)** | **49.3** |
| SGCC | `0.10` | Combined (`SSL+MultiScale+Trim`) | 0.4252 | 0.7480 | 0.5407 | FedAdam NonIID (0.4284) | 306.4 |
| **London** | `0.00` | Baseline (`TransformerAE`) | 0.2909 | 0.6414 | 0.3939 | FedAvg NonIID (0.2930) | 55.4 |
| London | `0.00` | +SSL (`TimeMAE → TransAE`) | 0.2925 | 0.6419 | 0.3931 | FedAdam IID (0.3001) | 112.8 |
| **London** | `0.00` | **+MultiScale (`CrossScaleAE`)** | **0.4063** | **0.7259** | **0.4770** | **FedAvg IID (0.4087)** | 249.0 |
| London | `0.00` | +Robust (`StableAuxAE`) | 0.3790 | 0.7220 | 0.4750 | SCAFFOLD NonIID (0.3814) | **49.3** |
| London | `0.00` | Combined (`SSL+MultiScale+Trim`) | 0.3811 | 0.7195 | 0.4731 | FedProx NonIID (0.3896) | 306.4 |
| **London** | `0.10` | Baseline (`TransformerAE`) | 0.2874 | 0.6370 | 0.3895 | FedAvg NonIID (0.2879) | 55.4 |
| **London** | `0.10` | **+MultiScale (`CrossScaleAE`)** | **0.3858** | **0.7172** | **0.4651** | **FedProx IID (0.3869)** | 249.0 |
| London | `0.10` | +Robust (`StableAuxAE`) | 0.3667 | 0.7157 | 0.4623 | FedAdam NonIID (0.3719) | **49.3** |
| London | `0.10` | Combined (`SSL+MultiScale+Trim`) | 0.3710 | 0.7132 | 0.4650 | FedProx NonIID (0.3785) | 306.4 |

> **Centralized E9 highlights (`synthetic_injected`):** On clean London (`c=0.0`), `+SSL` warm-start lifts `TransformerAE` from `0.4007 → 0.4704` (+7.0 pts PR-AUC); on SGCC, `+Robust` (`StableAuxAE`) leads both clean (`0.3648` vs `0.2908`) and contaminated (`0.3737` vs `0.2913`, FPR cut in half from `0.3690 → 0.1780`).

### 3. OOD Detection (`E4`) & Lightweight Edge Comparison (`E5`)

| Direction (`ID → OOD`) | Best `HyperOOD` Variant | AUROC | AUPR-out | FPR95 | Recon Baseline AUROC |
|---|---|---:|---:|---:|---:|
| `London → UCI` | **HyperOOD `time+freq` (kNN)** | **0.9438** | **0.9457** | **0.2542** | 0.1648 |
| `UCI → London` | HyperOOD `time_only` (maha) | 0.8820 | 0.8917 | 0.4199 | 0.9392 |
| `UCI_d → SGCC` | **HyperOOD `freq_only` (maha)** | **0.7795** | **0.9930** | **0.6102** | 0.5545 |
| `UCI_d → London_d` | **HyperOOD `freq_only` (kNN)** | **0.7607** | **0.7909** | **0.7491** | 0.5315 |
| `SGCC → London_d` | **HyperOOD `time_only` (kNN)** | **0.6804** | **0.0572** | **0.8574** | 0.5226 |

| Model (`E5`) | Params | Comm / Rnd (MB) | Bank (MB) | Inference (`ms / 1k win`) | Peak GPU (MB) | SGCC PR-AUC | London PR-AUC |
|---|---:|---:|---:|---:|---:|---:|---:|
| **PatchCNN (v3)** | **2,820** | **0.108** | 0.49 | 5.41 / 5.21 | 86.2 | 0.2903 | **0.4387** |
| DenseAE | 31,168 | 1.189 | 0.00 | **0.73 / 0.67** | **19.2** | **0.3128** | 0.4013 |
| TCNAE | 57,315 | 2.186 | 0.00 | 1.53 / 1.32 | 39.5 | 0.2732 | **0.4985** |
| MambaAE | 106,659 | 4.069 | 0.00 | 45.54 / 45.46 | 484.3 | 0.2954 | 0.3444 |

### 4. Multi-Client Drift (`E6`) & 3-Layer Explainable RCA (`E7`)

| Dataset | `inject_none` (Control) | `inject_temporary_10d` | `inject_persistent` | `real_stream` (Observational) | RCA Temporal Hit Rate (vs Random) | Granger Peer Link (`p_adj`) |
|---|---|---|---|---|---|---|
| **London** | No retrain (`0/5`) | No retrain (`0/5`) | **Retrain day 516 (`3/5`)** | Retrain day 438 (`3/5`) | **64.0%** (vs 40.0%) | `0.0111` (rev `0.774`) |
| **UCI** | No retrain (`0/5`) | No retrain (`0/5`) | **Retrain day 540 (`3/5`)** | No retrain (`0/5`) | — | — |
| **SGCC** | — | — | — | — | **55.0%** (vs 38.1%) | `1.000` (none) |

---

## Visual Highlights

| v3 Ablation PR-AUC (`E1`, bars L→R: `Baseline`, `+SSL`, `+MultiScale`, `+Robust`, `Combined`) | v3 Communication vs Accuracy (`E6`) |
|---|---|
| ![v3 Ablation PR-AUC](results/figures/E1_ablation_pr_auc.png) | ![v3 Ablation Comm Cost](results/figures/E6_ablation_comm_cost.png) |

| Contamination Robustness (`E8`) | Hyperspherical OOD AUROC (`E9`) |
|---|---|
| ![Contamination Robustness](results/figures/E8_robust_contamination.png) | ![OOD AUROC](results/figures/E9_ood_auroc.png) |

| Base PR-AUC Comparison | Federated Convergence Curves |
|---|---|
| ![Base PR-AUC Comparison](results/figures/01_pr_auc_comparison.png) | ![Convergence Curves](results/figures/06_convergence.png) |

---

## Repository Structure

| File / Folder | Description |
|---|---|
| `FedSentinel_Grid_Research_v3_executed.ipynb` | **Fully executed `FULL_MODE` v3 notebook** (98 cells, 49 code, 0 errors, real stdout/tables & embedded figures) |
| `FedSentinel_Grid_Research_v3.ipynb` | Clean source v3 notebook (`FSG_MODE=FULL` default, all v2 upgrades + E0–E10) |
| `results/metrics/` | All **36 CSV/JSON tables**: 27 base benchmark tables + 8 v3 extension tables (`ext_ssl_frozen.csv`, `ext_multiscale.csv`, `ext_robust_contamination.csv`, `ext_ood_study.csv`, `ext_lightweight_comparison.csv`, `ext_drift.csv`, `ext_rca_validation.csv`, `ext_ablation_all.csv`) + `unit_tests_algorithms.json` + `unit_tests_extension.json` |
| `results/figures/` | All **19 publication-ready PNG figures**: 10 base figures (`01_…`–`10_…`) + 9 v3 extension figures (`E1_…`–`E9_…`) |
| `results/checkpoints/central/` | All **84 trained centralized `.pt` models** across SGCC, UCI, London, UCI_d, London_d × 3 seeds |
| `results/checkpoints/ext/` | All **20 v3 extension `.pt` models** (`TimeMAELite` SSL encoders + `HyperOOD` time/freq/time+freq heads across all 5 datasets) |
| `results/checkpoints/fed/` | **82 winning & v3 federated `.pt` checkpoints** (26 curated base v2 winners + 56 v3 federated `Combined` & `fed_ssl` models across `FedAvg`, `FedProx`, `SCAFFOLD`, `FedAdam` × `IID`/`NonIID` × `c0.0`/`c0.1`) |
| `results/best_models.json` | Best centralized & federated core model registry with validation-selected thresholds |
| `results/agent/` | Base & v3 extended research agent reports (`demo_report.json`, `ext_demo_report.json`) and human review queues |
| `results/configs/` | Saved `FULL_MODE` experiment configuration JSONs |
| `report/` | Auto-generated `generated_results.md` (base) & `extension_results.md` (E1–E9) |

---

## Loading Saved Checkpoints

All `.pt` checkpoints are standard PyTorch archives (`< 15 MB` each):

```python
import torch

# 1. Centralized base model (raw state_dict)
state_dict = torch.load(
    "results/checkpoints/central/central_SGCC_MambaClassifier_s42.pt",
    map_location="cpu",
    weights_only=True,
)

# 2. v3 Extension SSL / HyperOOD model (raw state_dict)
ssl_state = torch.load(
    "results/checkpoints/ext/ssl_SGCC_clean_s42.pt",
    map_location="cpu",
    weights_only=True,
)
ood_state = torch.load(
    "results/checkpoints/ext/hyper_London_t1f1_s42.pt",
    map_location="cpu",
    weights_only=True,
)

# 3. Federated checkpoint (flat 1D numpy.ndarray parameter vectors: "best_w" = val-best, "w" = last round)
fed_ckpt = torch.load(
    "results/checkpoints/fed/ext_fed_Combined_SGCC_NonIID_FedAdam_c0.1_s42_main.pt",
    map_location="cpu",
    weights_only=False,
)

def load_vec(model, vec):
    t = torch.as_tensor(vec, dtype=torch.float32)
    i = 0
    with torch.no_grad():
        for p in model.parameters():
            n = p.numel()
            p.copy_(t[i : i + n].view_as(p))
            i += n

load_vec(model, fed_ckpt["best_w"])  # loads validation-best federated weights into model
```
