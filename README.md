# CFN · ConvFormer-Nano

Documentation and showcase website for **ConvFormer-Nano (CFN v1.0)** — an offline, CPU-based face forensics tool for detecting deepfakes and AI-generated faces.

> **Note:** This repository contains only the static documentation website. No model weights, upload endpoints, tracking scripts, or private scans are included, and the interactive score demo uses illustrative values.

## Highlights

- **Single-file architecture** — All HTML, CSS, vanilla JavaScript, favicon, and artwork are embedded in [`index.html`](index.html). No build step or web server is required.
- **Dark & light theme toggle** — Persistent `localStorage` preference (`cfn-theme`) with zero-flash loading, CSS custom properties, and theme-adaptive artwork and canvas rendering.
- **Interactive pipeline walkthrough** — 4-stage visual overview (`Face crop`, `Local features`, `Global attention`, `Decision`).
- **Validation benchmarks** — Switch between **Single pass** and **Flip-TTA** ROC-AUC results across overall, light (`c23`), and heavy (`c40`) compression on FaceForensics++ (`3,518` frames).
- **Threshold demo** — Interactive slider illustrating image/video decision cutoffs and the `±5` percentage-point review band.
- **Field guide & setup** — Windows x64 testing instructions and FAQ covering media limits, Flip-TTA, heatmaps/ELA, privacy, and the v2.0 roadmap.

## Reported Model Summary

| Metric | Value |
| --- | --- |
| Model parameters | `40.76M` |
| INT8 ONNX size | `101.52 MiB` |
| Flip-TTA ROC-AUC (overall) | `80.74%` (`86.88%` c23 · `74.22%` c40) |
| Single-pass ROC-AUC (overall) | `79.78%` (`85.79%` c23 · `73.18%` c40) |
| AI-generated validation set recall | `177 / 177` flagged |
| Cloud uploads per scan | `0` |

## Repository Structure

```text
.
├── index.html       # Self-contained documentation site (UI, CSS, JS, embedded media)
├── .assetsignore    # Excludes non-public repo files from Cloudflare asset uploads
└── README.md        # Repository documentation
```

## Preview Locally

Open `index.html` directly in any modern browser—no installation, package manager, or local server is needed.

## Deployment

Deployed with **Cloudflare Workers Static Assets** connected to this repository via Workers Builds. Pushes to `main` trigger automatic redeploys, and `.assetsignore` ensures only `index.html` is served publicly.

## Team & Research

- **Team:** Arun Kumar P, Suvakovan S, Mugilan, and Harichandramathi — Computer Science and Engineering, University College of Engineering Kancheepuram, Anna University
- **Faculty Advisor:** Prof. S. Eliza Femi Sherley
- **Project Mentor:** Viji Lakshmi
- **Research Basis:** Van-Nhan Tran et al., *IEEE Open Journal of the Computer Society (OJCS)*, 2025 — [doi.org/10.1109/OJCS.2025.3568044](https://doi.org/10.1109/OJCS.2025.3568044)
