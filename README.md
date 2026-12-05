# The VAE Meets the Agent

## Overview

This project explores the trade-off between reconstruction accuracy and latent space regularization in VAEs. A VAE trained on MNIST is then used as an anomaly detector and integrated into an LLM-powered auditing agent.

## Experiments

### Question 1: VAE and anomaly detection

- Five VAE configurations with different beta values and latent dimensions
- Reconstruction loss, KL divergence, generated digits and latent scatter plots
- Digit 9 as the held-out digit for anomaly detection
- Threshold selection using a normal validation set

### Question 2: VAE Auditor

The agent uses gpt-4.1-mini and four Python tools:

- `score_batch`
- `save_contact_sheet`
- `inspect_images`
- `publish_report`

The agent selects its own tools, collects evidence and publishes an audit report to GitHub.

## Results

| Metric                  | Result |
| ----------------------- | -----: |
| Anomaly detector AUROC  | 0.4592 |
| False alarm rate        |  5.26% |
| Detection rate          |  2.97% |
| Agent precision         |  8.33% |
| Agent recall            |  5.00% |
| LLM calls for the audit |      4 |

The agent automated the audit but did not improve detection performance over the VAE baseline.

The failure experiment also showed that numerical validation prevented an incorrect reconstruction score from being accepted.

## Files

- `assignment_iii.ipynb` – Notebook with code, results and discussion
- `assignment_iii.html` – HTML export
- `figures/` – Experiment plots and contact sheets
- `reports/vae_audit.md` – Agent-generated audit report
- `reports/agent_trace.json` – Audit trace
- `reports/failure_trace.json` – Before and after failure traces

## Setup

1. Create a Python virtual environment.
2. Install dependencies using `pip install -r requirements.txt`.
3. Copy `.env.example` to `.env` and fill in your own OpenAI API key, GitHub token and repository name.
4. Open `assignment_iii.ipynb` and run the notebook.

The notebook automatically downloads MNIST. The agent section makes API calls and writes its audit report to the configured GitHub repository.

API keys, tokens, datasets and model checkpoints are not committed.

## References

- Course notebook: VAE on MNIST — Vaguely Approximates Everything
- Course notebook: Clinical Trial Tracker Agent
