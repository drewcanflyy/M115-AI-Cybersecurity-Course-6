# 🛡️ Unsupervised Learning & Threat Hunting — Course 6 Visual Guide

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3%2B-orange.svg)](https://scikit-learn.org/)
[![Focus](https://img.shields.io/badge/Focus-Unsupervised%20Threat%20Hunting-red.svg)]()
[![Status](https://img.shields.io/badge/Status-Completed-success.svg)]()

> **Master in Intelligent Systems and Cyber Defense (MSSIC)**  
> **Module M115: AI & Intelligent Systems**  
> **Institution:** ENSIASD Taroudant — Ibn Zohr University  
> **Instructor:** Prof. Sara EL-ATEIF | **Academic Year:** 2026–2027  
> **Student:** Souhail ZIANE

---

## 📌 Project Overview

This repository contains the visual, step-by-step study guide and executive summary for **Course 6: Unsupervised Learning & Threat Hunting**. It builds geometric intuition across six core anomaly-detection paradigms using a controlled 2D synthetic user-day dataset (`515` samples: `340` office, `145` IT admin, `18` coordinated campaign, `12` isolated anomalies) before scaling to the **84-feature CERT r4.2 insider threat benchmark**.

---

## 🧠 Six Unsupervised Algorithms Covered

| Algorithm | Anomaly Signal | Best Fit | Key Security Limitation |
| :--- | :--- | :--- | :--- |
| **K-Means** | Distance to nearest centroid | Compact spherical user groups | Forces outliers into clusters; sensitive to $K$ |
| **DBSCAN** | Noise label (`-1`) in sparse regions | Arbitrary cluster shapes | Dense campaigns form clusters; breaks in high dimensions |
| **Isolation Forest** | Short random-split path length | High-dimensional tables (84 features) | Isolates benign power users alongside real threats |
| **Autoencoder** | Reconstruction error (MSE) | Non-linear behavioral manifolds | Dirty training data lets the model reconstruct attacks |
| **Local Outlier Factor (LOF)** | Local density vs. $k$ neighbors | Contextual anomalies vs. peer group | Sensitive to `n_neighbors` and feature scaling |
| **One-Class SVM** | Distance outside RBF boundary | Clean-reference novelty detection | Requires a verified clean baseline (rare in raw SOC logs) |

---

## 📊 Parameter Sensitivity Summary (2D Benchmark)

* **K-Means (`K=2..5`):** Inertia drops `947.34 → 648.34 → 464.61 → 344.92`; higher $K$ separates the coordinated campaign into its own cluster.
* **DBSCAN (`eps=0.25..0.75`):** Noise fraction shifts from `34.0%` (alert fatigue) at `eps=0.25` down to `1.6%` (hiding anomalies) at `eps=0.75`.
* **Isolation Forest (`trees=50..300`):** Score std stabilizes (`0.0658 → 0.0679 → 0.0681`) without changing the underlying detection geometry.
* **LOF (`n_neighbors=10..40`):** Outlier fraction rises `4.66% → 7.18% → 7.77%` as peer neighborhoods widen.

---

## 📂 Repository Contents

```text
├── M115_Course6_Visual_Guide_Unsupervised_Threat_Hunting.ipynb  # Executed 60-cell visual guide
├── Resume_Course6_English.md                                    # Executive English study & review guide
└── README.md                                                    # Project overview & quick reference
```
