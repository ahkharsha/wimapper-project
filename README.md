# WiMapper: A Lightweight Kernel-Based Framework for Rogue Access Point Detection on Edge Devices

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Framework](https://img.shields.io/badge/Framework-PyTorch%20%7C%20Scikit--Learn-orange)](https://scikit-learn.org/)
[![Status](https://img.shields.io/badge/Status-Submitted%20to%20IEEE-success)]()

> **Official Code Repository**

**WiMapper** is a hybrid detection framework engineered for **Resource-Constrained Edge Devices (RCEDs)**. It bridges the gap between computationally expensive Deep Learning models and lightweight but inaccurate linear filters. By utilizing a **One-Class Support Vector Machine (OC-SVM)** with higher-order statistical feature extraction (Kurtosis, Skewness), WiMapper detects "Evil Twin" and "Signal Cloning" attacks in real-time within a **190 KB memory footprint**.

---

## 📖 Table of Contents
- [Abstract](#-abstract)
- [Key Contributions](#-key-contributions)
- [System Architecture](#-system-architecture)
- [Getting Started](#-getting-started)
- [Performance Benchmarks](#-performance-benchmarks)
- [Reproducibility](#-reproducibility)
- [Citation](#-citation)
- [License](#-license)

---

## 📝 Abstract
Public wireless networks are critical urban infrastructure yet remain vulnerable to identity-based exploits. Existing defenses rely on expensive WIPS infrastructure or heavy Deep Learning models unsuited for edge sensors. This study presents **WiMapper**, a detection framework for devices with <320 KB SRAM.

The architecture employs a two-stage hybrid approach:
1.  **Track A:** Deterministic whitelist for immediate threat filtering.
2.  **Track B:** OC-SVM with RBF kernel to analyze signal integrity via non-Gaussian statistical anomalies.

Extensive simulations using the **HCXY dataset** and field validation demonstrate that WiMapper achieves a **Pareto-optimal balance**, attaining a mean **F1-Score of 0.827** with **0.25 ms latency**, significantly outperforming Isolation Forest and Autoencoder baselines.

---

## 🌟 Key Contributions

| Feature | Description |
| :--- | :--- |
| **Edge-Native Design** | Optimized for microcontrollers (MCUs) with < **320 KB SRAM**. |
| **Hybrid Engine** | Combines $O(1)$ deterministic checks with $O(N_{SV})$ kernel inference for efficiency. |
| **Statistical Fingerprinting** | Uses **Kurtosis** and **Skewness** to detect impulsive noise artifacts from packet injection. |
| **Fail-Closed Security** | Adopts a strict "Admit-then-Verify" protocol to reject unknown environments. |
| **Reproducible** | Full pipeline included: Data download, Injection protocols, Training, and Evaluation. |

---

## 🏗 System Architecture

The WiMapper pipeline consists of four logical zones, moving from raw RF signal acquisition to the final security verdict.

*(Note: Replace the path below with your actual architecture diagram path if available)*
![System Architecture](results/images-5/architecture_diagram.png)

---

## 🚀 Getting Started

### Prerequisites
* Python 3.8+
* Jupyter Notebook / Google Colab

### Installation
1.  Clone the repository:
    ```bash
    git clone [https://github.com/ahkharsha/wimapper-project.git](https://github.com/ahkharsha/wimapper-project.git)
    cd wimapper-project
    ```

2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

### Running the Experiment
Open `WiMapper_Reproducibility.ipynb` in Jupyter Lab or VS Code.
* **Run All Cells:** The notebook is self-contained. It will automatically download the dataset, inject synthetic anomalies, train the models, and generate all figures.

---

## 📊 Performance Benchmarks

WiMapper occupies the **Pareto Frontier**, offering the best trade-off between diagnostic accuracy and computational resource consumption.

| Architecture | Complexity | Inference Latency | Memory Footprint | Mean F1-Score |
| :--- | :--- | :--- | :--- | :--- |
| **WiMapper (Proposed)** | **Low ($O(N_{SV})$)** | **0.25 ms** | **190 KB** | **0.827** |
| Hybrid (Isolation Forest) | Medium | 4.27 ms | 1050 KB | 0.803 |
| Hybrid (GMM) | Low | 0.27 ms | 5 KB | 0.763 |
| Hybrid (Autoencoder) | High ($O(N^2)$) | 0.09 ms* | 8 KB | 0.746 |

*> Note: Autoencoder latency scales poorly on non-vectorized MCU hardware.*


-----

## 📜 License

This project is open-source and available under the [MIT License](https://github.com/ahkharsha/wimapper-project/blob/main/LICENSE).

-----

**Corresponding Author:** Kumaran K (kumaran.k@vit.ac.in)

```