# LeGiaDat Capstone — Network Traffic Classification (TCN & XGBoost)

This repository contains trained models, evaluation metrics, visualizations, and deployment bundles for binary network intrusion/traffic classification using **Temporal Convolutional Networks (TCN)** and **XGBoost**, evaluated at both **flow-level** and **packet-level** granularities.

## Repository Structure

```text
.
├── .gitattributes
└── models/
    ├── TCN/                        # Iterative TCN experiments (old, new, newer)
    ├── TCN final/
    │   ├── TCN flow/               # Final flow-based TCN (tcn_d) artifacts & charts
    │   └── TCN pkt/                # Final packet-based TCN (tcn_pkt16) artifacts & C++ scorer
    │       └── tcn_pkt16_deploy_bundle/
    ├── XGBoost/                    # Iterative XGBoost experiments & Optuna trials
    └── XGboost final/
        ├── XGBoost flow/           # Final flow-based XGBoost artifacts & plots
        │   └── old/                # Previous flow-based XGBoost run
        └── XGBoost pkt/            # Final packet-based XGBoost (xgb_pkt16) artifacts & plots
```

## Models Overview

### 1. Flow-Level Models (`TCN flow` & `XGBoost flow`)
- **TCN (`tcn_d`):** PyTorch Temporal Convolutional Network (`channels: [32, 64, 64]`, `kernel_size: 3`, `dropout: 0.3`, `num_classes: 2`) operating on **20 flow features** over a **16-flow window** (input shape: `[1, 20, 16]`).
- **XGBoost:** Gradient boosted decision trees tuned with **Optuna**, including cross-validation folds, threshold analysis, feature importance, and per-attack metrics.

### 2. Packet-Level Models (`TCN pkt` & `XGBoost pkt`)
- **TCN (`tcn_pkt16`):** PyTorch TCN operating on **8 packet features** over a **16-packet window** (input shape: `[1, 8, 16]`):
  - `log1p_pkt_len`, `direction`, `log1p_iat_us`, `flag_syn`, `flag_ack`, `flag_fin`, `flag_rst`, `flag_psh`
  - Includes `tcn_pkt16_scorer.hpp` for C++ inference integration.
- **XGBoost (`xgb_pkt16`):** Optuna-tuned XGBoost classifier trained on packet-level features, with blind-test confusion matrices and cross-validation plots.

## Artifact Types

Each `final/` directory typically includes:
- **Model & Scaler:** `.pt` (PyTorch checkpoint), `.json` (XGBoost model), `.joblib` (scikit-learn scaler), and `.hpp` (C++ scorer header for `tcn_pkt16`).
- **Deployment Bundles:** `*_deploy_bundle.zip` and `*_deploy_config.json` containing everything needed for inference.
- **Metrics & Logs:** `*_run_metrics.json` / `*_evaluation_metrics.json`, `*_cv_results.csv`, `*_confusion_matrix.csv`, `train.txt`, and `output.txt`.
- **Visualizations:** `.png` charts for training curves, cross-validation across folds, Optuna trials, and blind-test confusion matrices.
