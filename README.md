# SAI: Sensor-Adaptive Inference

Code, results and paper sources for **"SAI: Toward Sensor-Adaptive Inference by Mitigating Edge Agents That Decide When to Ask"** (AAMAS 2027, Blue Sky Ideas track submission) and the earlier PerCom PerAgents workshop draft.

> **Position.** In tiered agents (a small model beside the sensor plus larger remote models, tools or peers), *consultation is a first-class, learned, constrained action*: for every sensing event the agent decides **whether** to ask, **whom**, and **how much evidence** to send, weighing latency, energy, bandwidth, privacy and risk, while a **local safety reflex** guarantees critical alerts never wait for an answer.

<img width="648" height="250" alt="image" src="https://github.com/user-attachments/assets/402833b3-37a1-4706-89de-bfba5b8440d1" />


## What SAI does

- **9 execution plans:** `local`, `safe`, `edge_{feat,emb,key}`, `cloud_{feat,emb,key,full}` (a compression ladder of the evidence sent).
- **Utility** `U(a) = λ_task·C/η + λ_lat·L/B + λ_en·(1+2(1−b))·E/E_ref + λ_comm·bytes/bytes_full + λ_risk·1[unsafe ∨ violation]`, with λ = (8, 0.2, 0.25, 0.25, 2), η = 2.
- **Constraints, not weights:** a privacy mask restricts flagged events to `{local, safe, edge_feat, cloud_feat}`; a safety reflex raises the local alert at local latency when P(critical) ≥ τ.
- **Router:** 12 domain-agnostic context features, one gradient-boosted utility regressor per plan, arg-min over the feasible set (`SAI-learned`); variants `SAI-rule` and `SAI-bandit` (LinUCB).
- **Paired counterfactual simulator:** the outcome of all 9 plans is computed for every decision, so policies only *select*. Network scenarios: reliable / degraded / intermittent / offline (mix 0.40/0.25/0.20/0.15), TCP goodput from the Mathis bound; a failed remote call falls back to the local prediction.
- **Evaluation:** leave-one-group-out (5 folds) with a calibration group, 3 context seeds, paired cluster bootstrap (2000 resamples), sensitivity analyses, privacy-aware (`-P`) baselines.

## Repository layout

```
notebooks/   two self-contained, executed notebooks (Colab or local Jupyter)
results/     every table (csv/tex), figure, config.json, report.md produced by the notebooks
  upfall/      real UP-Fall skeleton study
  sentinel2/   Sentinel-2 agriculture (irrigation advisory) study
paper/
  aamas2027_bluesky/   LaTeX source (official AAMAS 2027 template) + PDF
  perags_workshop/     earlier PerCom PerAgents workshop draft (Overleaf source + PDF)
figures/     architecture and results figures used in the paper
docs/        slide deck (pptx) and slide-by-slide guide (pdf)
```

## Reproducing the experiments

```bash
pip install -r requirements.txt
jupyter lab notebooks/
```

| Notebook | Data | Notes |
|---|---|---|
| `SAI_UPFall_skeleton_experiments.ipynb` | **UP-Fall skeleton CSVs** `SUBJECT1.zip … SUBJECT5.zip` (not redistributed here; obtain them from the UP-Fall dataset authors). | Place the five zips next to the notebook (or in `/content` on Colab); the notebook finds and extracts them. 82 trials, 8,200 frames, 5 subjects. |
| `SAI_Sentinel2_agriculture_experiments.ipynb` | Sentinel-2 L2A via `pystac_client` (Element84 Earth Search) + `odc.stac.load`, plus weather. | `DATA_MODE="auto"` tries the real APIs and falls back to a **synthetic Sentinel-2-like world** (same code path) if unreachable. **The committed results used the synthetic fallback.** |

Each notebook has a `QUICK_MODE` switch and ends by packaging results into `sasi_results.zip` (the folder name in `results/` keeps that legacy name inside `config.json`; contents use the SAI naming). Run notebooks one at a time; they are CPU heavy.

## Headline results (mixed network, mean over 5 folds)

| | UP-Fall (real skeletons) | Agriculture (synthetic) |
|---|---|---|
| SAI-learned utility (lower = better) | **0.90** (Always-cloud-P 1.71, best fixed split 1.10) | 3.57 (Always-local 3.65, Always-cloud-P 3.86, **Fixed-split-P 3.54: statistical tie**) |
| Bytes vs. privacy-aware always-cloud | −94% (0.22 vs 3.88 KB) | −91% |
| Latency | −76% (54 vs 228 ms) | n/a |
| Unsafe-delay rate | 0 (Always-cloud 0.361) | n/a |
| Removing all remote payloads | utility 0.892 vs 0.898, bytes −93% | utility 3.580 vs 3.572, bytes −84% |

Where each claim in the paper lives: main table `results/*/table_main_mixed.csv`; robustness `table_rq3_robustness_by_scenario.csv`; ablations `table_ablations.csv`, `table_rq5_router_feature_ablation.csv`; bandit vs. offline `table_bandit_vs_learned.csv`; bootstrap CIs `table_bootstrap_ci.csv`; sensitivity `table_sensitivity.csv`; every metric per fold/seed in `all_results_raw.csv`; plain-text answers to the research questions in `summary_rq.txt`.

## Scope for Extended Research

- Network, compute and energy are **simulated** with assumed constants (see `config.json`); replace them with measured traces before quoting latency or energy.
- UP-Fall contains **falls only** (no daily-activity negatives); SAI's false-alarm rate (0.57) and macro-F1 (0.72 vs. 0.80 for Fixed-split-P) mean it is **not** a deployable detector.
- The agriculture study ran on **Sentinel2 data with proxy labels**; the real STAC/weather path is untested here and the result is a statistical tie with the best fixed split.
- Remote tiers are small tree models, **not** vision or language models; five groups per domain limit statistical power.
- Central finding: most of SAI's benefit comes from *learning not to ask* (and from the constraints), not from harvesting remote accuracy.



## License

MIT, see `LICENSE`. The UP-Fall dataset and Sentinel-2 data are subject to their own licenses and terms.
