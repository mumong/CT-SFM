# CT-SFM: Cochlear Tonotopic Spectral Multiplexing

[![DOI](https://zenodo.org/badge/github/1515460985.svg)](https://doi.org/10.5281/zenodo.25725643)
[![Paper PDF](https://img.shields.io/badge/Paper-PDF%20(12%20Pages)-b31b1b.svg)](paper.pdf)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Audit](https://img.shields.io/badge/Audit-Verified%20Official%20Splits-brightgreen.svg)](AUDIT6_FINAL_REPORT.md)

Official repository for **"Cochlear Tonotopic Spectral Multiplexing: Exact-Rank Sub-Rank-1 Continual Adaptation of LLMs with Zero Forgetting and Conformal OOD Gating"**  
**Author:** Mumon Wang (Independent Researcher) — 📧 `mumongwang@gmail.com` | 🐙 [github.com/mumong](https://github.com/mumong)

---

## Highlights

- **Exact-Rank Sub-Rank-1 Adaptation (`cap=1` Tonotopic Lateral Repulsion):** Enforcing at most 1 coordinate per 2D-DCT row/column mathematically guarantees $\mathrm{rank}(\Delta W_t) = \min(k, d)$ and strict $\mathrm{BWT} = 0.0$, eliminating unconstrained top-$k$ rank collapse ($28.4 \to 256.0$, **$+2.60\text{ pp}, p = 0.00055$**).
- **Ultra-Low Budget Dominance (`k=64`, $0.036\times$ Rank-1 LoRA):** With just **5,120 trainable parameters** and **zero frozen basis matrices**, CT-SFM (`74.87%`) / CT-SFM+Symp (`75.04%`) significantly beats every iso-parameter competitor (`Spatial-Probed`, `VeRA-Bank`, `DCT-Random/FourierFT`, `LoRA-XS`, `Layer-Sparse-LoRA`; all $p \le 0.00134$) and beats 20.5M-param `RanPAC-Frozen` (`74.67%`).
- **15-Task Scaling at 1/12th of Rank-1 LoRA:** On 15 official NLP benchmarks (`Qwen2.5-1.5B`, `k=256`), CT-SFM+Symp (**63.1K trainable params / 363 KB** incl. `uint16` indices) matches/edges 12× larger full Rank-1 `LoRA-Bank` (`66.15%` vs `65.17%` blind; `75.48%` vs `74.47%` Oracle, `1,440 KB`) and significantly beats `VeRA-Bank` (`p=0.00465`, `1,656 KB`) while `O-LoRA` (`3.76%`) and `FourierFT-Seq` (`3.77%`) collapse.
- **Matrix-Free `rfft`/`irfft` Systems Scaling ($d = 12{,}288$):** Saves only `2.0 MB/layer` of backward activations; runs **$27.1\times$ faster in training**, **$45.4\times$ faster in prefill**, and **$991\times$ faster ($1.11\text{ ms}$, $293\times$ lower VRAM)** in 8-task mixed-batch decode than an $\mathcal{O}(d^2\log d)$ materialized 2D-FFT FourierFT baseline on Tesla T4.
- **OOD Preservation & Honest Regime Map:** Order-invariant `Raw-Subspace` split-conformal gating preserves `MMLU-Wrap` at **`65.6%`** ($-0.0\text{ pp}$ vs. frozen base; `O-LoRA` collapses to `39.2%`) and `WikiText-2` PPL at `15.80` (base `15.79`). We also transparently map where spatial `cap=1` probing (`Spatial-Probed`) beats 2D-DCT on localized factual generation (`SciQ`).

![Sub-Rank-1 Phase Diagram & Repulsion Ablation](figures/fig2_subrank1_phase_and_repulsion.png)

![15-Task Continual Stream & Learned Sympathetic Resonance Heatmap](figures/fig3_15task_and_sympathetic_heatmap.png)

---

## Verified Experimental Artifacts (100% Official Splits, Zero Leakage)

| Suite | File | Highlights |
|---|---|---|
| **Suite 1 (Systems Scaling)** | [`outputs/suite1_systems_v2.json`](outputs/suite1_systems_v2.json) | FP32 unit tests (`< 5e-6`, `rank=256/256`, `0.0` drift); `d=896..12,288` T4 scaling vs $\mathcal{O}(d^2\log d)$ 2D-FFT |
| **Suite 2A (Sub-Rank-1 Sweep)** | [`outputs/suite2a_subrank1_05b.json`](outputs/suite2a_subrank1_05b.json) | `Qwen2.5-0.5B`, `k ∈ {64, 256, 1024, 1792}`, `n=5` orders + controlled repulsion ablation |
| **Suite 2B (15-Task Stream)** | [`outputs/suite2b_15task_15b.json`](outputs/suite2b_15task_15b.json) | `Qwen2.5-1.5B`, 15 official NLP tasks, `k=256`, `n=3` orders + 15×15 learned $\beta_{t,i}$ matrix |
| **Suite 3 (Open-Ended Gen & H3)** | [`outputs/suite3_generative_15b_v2.json`](outputs/suite3_generative_15b_v2.json) | `Qwen2.5-1.5B`, 5 generative tasks (`n=5`, schema-disjoint SQL) + Direct Joint Gated H3 Pareto |
| **Independent Audit** | [`AUDIT6_FINAL_REPORT.md`](AUDIT6_FINAL_REPORT.md) | Full blank-context forensic post-run audit & claim calibration |

---

## Quick Start & Reproduction

```bash
git clone https://github.com/mumong/CT-SFM.git
cd CT-SFM

# 1. Exact FP32 unit tests + Systems Scaling (d = 896 -> 12,288)
python bench1_systems_v2.py

# 2. Suite 2A (0.5B Sub-Rank-1 + Repulsion Ablation) & Suite 2B (1.5B 15-Task Stream)
python bench2_subrank1_15task.py

# 3. Suite 3 (1.5B Open-Ended Continual Generation + Direct Joint Gated H3 Pareto)
python bench3_generative_15b_v2.py

# 4. Regenerate all 5 publication figures directly from outputs/*.json
python plot_v2_figures.py
```

---

## Citation

```bibtex
@misc{wang2026ctsfm,
  title     = {Cochlear Tonotopic Spectral Multiplexing: Exact-Rank Sub-Rank-1 Continual Adaptation of LLMs with Zero Forgetting and Conformal OOD Gating},
  author    = {Wang, Mumon},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25725644},
  url       = {https://doi.org/10.5281/zenodo.25725644}
}
```

## Contact
For research collaborations, feedback, or questions, please reach out to **Mumon Wang** at `mumongwang@gmail.com` or open an issue on [GitHub](https://github.com/mumong/CT-SFM/issues).
