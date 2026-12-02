# WiMapper: A Lightweight Kernel-Based Framework for Rogue Access Point Detection on Edge Devices

[![DOI](https://img.shields.io/badge/DOI-10.1109%2FACCESS.2026.3682631-blue)](https://doi.org/10.1109/ACCESS.2026.3682631)
[![Status](https://img.shields.io/badge/Published-IEEE%20Access%202026-success)](https://doi.org/10.1109/ACCESS.2026.3682631)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

Official reproducibility repository for **WiMapper** (*IEEE Access*, 2026).

**WiMapper** is a hybrid rogue access point ("Evil Twin" and "Signal Cloning") detection framework engineered for resource-constrained edge devices. Combining a deterministic $O(1)$ whitelist (Track A) with an RBF One-Class Support Vector Machine (Track B) over higher-order signal statistics (kurtosis and skewness), WiMapper operates within a sub-200 KB memory footprint (188.5 KB / 190 KB envelope).

---

## Key Contributions

| Feature | Description |
| :--- | :--- |
| **Edge-Native Footprint** | Fits comfortably within < 320 KB SRAM targets on microcontrollers such as ESP32 |
| **Two-Track Hybrid Engine** | Combines deterministic $O(1)$ whitelist filtering with $O(N_{SV})$ RBF OC-SVM scoring |
| **Statistical Fingerprinting** | Uses higher-order statistical moments (kurtosis, skewness) to capture non-Gaussian injection artifacts |
| **Fail-Closed Verification** | Rejects unknown shifted RF distributions cleanly instead of silent misclassification |
| **End-to-End Reproducibility** | `WiMapper_Reproducibility.ipynb` covers data download, anomaly injection, CV evaluation, and baseline comparisons |

---

## Repository Contents

- `WiMapper_Reproducibility.ipynb` - Self-contained 45-cell reproducibility notebook (HCXY acquisition, feature engineering, tuning, k-fold CV, and baseline tables)
- `wimapper_reproducibility_artifacts.zip` - Pre-packaged reproducibility artifacts
- `requirements.txt` - Python dependencies used by the notebook
- `LICENSE` - MIT License

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/ahkharsha/wimapper-project.git
   cd wimapper-project
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Open and run `WiMapper_Reproducibility.ipynb` (cells 1 through 45) in JupyterLab, VS Code, or Google Colab.

---

## Verified Benchmark Results (`WiMapper_Reproducibility.ipynb`, Cell 22)

Evaluated over 450,194 samples using cross-validation:

| Hybrid Architecture | Accuracy | Precision | Recall | Mean F1-Score | MCC | ROC-AUC |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **WiMapper (Proposed)** | **0.985 [0.984, 0.985]** | 0.854 [0.844, 0.864] | **0.802 [0.795, 0.811]** | **0.827 [0.823, 0.831]** | **0.820 [0.815, 0.824]** | **0.956 [0.954, 0.958]** |
| Hybrid (Isolation Forest) | 0.984 [0.984, 0.985] | 0.924 [0.910, 0.939] | 0.709 [0.706, 0.714] | 0.802 [0.797, 0.807] | 0.802 [0.796, 0.808] | 0.942 [0.939, 0.944] |
| Hybrid (Autoencoder) | 0.980 [0.978, 0.983] | 0.835 [0.768, 0.900] | 0.742 [0.710, 0.783] | 0.778 [0.759, 0.798] | 0.774 [0.751, 0.796] | 0.917 [0.888, 0.943] |
| Hybrid (GMM) | 0.978 [0.969, 0.985] | 0.851 [0.717, 0.944] | 0.715 [0.703, 0.731] | 0.763 [0.701, 0.806] | 0.763 [0.697, 0.808] | 0.937 [0.934, 0.939] |

Edge latency / footprint comparison from the IEEE Access benchmark:
- **WiMapper (Proposed):** 190 KB simulation model envelope / 188.5 KB deployed ESP32 footprint, 0.25 ms simulation inference latency (19.79 ms on-device ESP32 latency).

---

## Citation

```bibtex
@article{kumar2026wimapper,
  title={WiMapper: A Lightweight Kernel-Based Framework for Rogue Access Point Detection on Edge Devices},
  author={A. Harsha Kumar and S. Krithick and K. Kumaran and G. Saranya and Abishek Devadoss and R. Sacheev Krishanu and Preethika Ranganathan},
  journal={IEEE Access},
  year={2026},
  doi={10.1109/ACCESS.2026.3682631}
}
```

**First Author:** A Harsha Kumar (`ahkharsha@gmail.com`) | **Corresponding Author:** Kumaran K (`kumaran.k@vit.ac.in`)

---

## License

This project is released under the [MIT License](./LICENSE).
