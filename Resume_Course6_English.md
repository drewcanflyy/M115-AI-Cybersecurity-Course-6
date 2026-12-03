# 🛡️ Executive Course 6 Study & Review Guide (English)
**M115: AI & Intelligent Systems — Master SSIC (Cyber Defense)**  
**ENSIASD Taroudant — Ibn Zohr University**  
**Notebook:** `M115_Course6_Visual_Guide_Unsupervised_Threat_Hunting.ipynb`  
**Focus:** Unsupervised Learning & Threat Hunting (6 Algorithms + Bridge to CERT r4.2)

---

## 🧭 Big Picture: What Is Unsupervised Threat Hunting?

In supervised learning (Labs 1–3), you had labeled examples (`IsPhishing`, `Attack`). In **unsupervised threat hunting** (like insider threat detection), you rarely have clean, complete attack labels—and new attacks don't match old signatures.

Instead, unsupervised algorithms look for **deviations from expected behavior**.  
**Golden SOC Rule:** **An anomaly score is NOT proof of an attack.** It is a *prioritization signal* telling a SOC analyst which user-days to investigate first.

---

## 📦 The Synthetic 2D Teaching Dataset

To make geometry visible, the notebook uses **515 synthetic 2D user-days** (`After-hours ratio` vs. `Resource-change score`):
* **340 Office users** (large normal cluster around `[-2.0, 0.0]`)
* **145 IT Admins** (wider normal cluster around `[2.0, 0.9]`)
* **18 Coordinated Campaign** (tight, dense unusual cluster around `[4.25, 3.05]`)
* **12 Isolated Anomalies** (scattered rare points around `[4.9, -3.2]`)

> ⚠️ **Important:** `y_demo` (`is_anomaly`) is **never** used to fit K-Means, DBSCAN, Isolation Forest, or LOF. Only One-Class SVM uses `y_demo == 0` to illustrate a clean-reference novelty-detection setup.

---

## 🧠 The 6 Algorithms Explained

### 1️⃣ K-Means (Centroid Partitioning)
* **How it works:** Picks $K$ centroids, assigns every point to its nearest centroid, updates centroids to the cluster mean, and repeats.
* **Anomaly signal:** **Distance to the nearest centroid** (`km.transform(X).min(axis=1)`).
* **Strengths:** Fast, simple, works well when normal behaviors form compact spherical clusters.
* **Limitations:**
  * Forces **every** point into a cluster (even extreme outliers).
  * Fails on non-spherical/curved shapes or clusters with very different densities.
  * Choosing the wrong $K$ either splits normal groups or merges a small attack campaign into a normal cluster.

---

### 2️⃣ DBSCAN (Density-Based Clustering)
* **How it works:** Groups points that have at least `min_samples` neighbors within radius `eps`. Points in sparse regions that aren't density-reachable from any core point are labeled **noise (`-1`)**.
* **Anomaly signal:** Noise label (`-1`).
* **Strengths:** Discovers arbitrary cluster shapes and naturally isolates sparse outliers without forcing them into a cluster.
* **Limitations:**
  * **Noise $\neq$ Attack:** A noise point might just be a rare legitimate admin action (or an employee on vacation/on-call).
  * If a **coordinated campaign** (18 points) is dense enough, DBSCAN forms a *cluster* for it instead of marking it as noise!
  * Breaks down in high dimensions (like 84 features in CERT) because Euclidean distances become less meaningful ("curse of dimensionality").

---

### 3️⃣ Isolation Forest (Random Space Partitioning)
* **How it works:** Builds an ensemble of random trees (`n_estimators=250`), picking a random feature and a random split value at each node.
* **Anomaly signal:** **Path length** (converted via `-iso.score_samples(X)`). Anomalies sit in sparse regions, so they get isolated in **fewer random splits** (shorter path length).
* **Strengths:** Scales well to high-dimensional tables (like CERT's 84 features), requires no distance metric, and outputs a **continuous ranking score**.
* **Limitations:**
  * Measures *isolation*, not *maliciousness*. Legitimate power users (e.g., IT admins with unusual hours) also get isolated quickly.
  * Axis-aligned splits can struggle with tightly packed micro-clusters or diagonal correlations.

---

### 4️⃣ Autoencoder (Reconstruction Error)
* **How it works:** A neural network (`MLPRegressor` with bottleneck `(12, 1, 12)`) compresses the input into a low-dimensional latent code and tries to reconstruct the original input.
* **Anomaly signal:** **Reconstruction Error (MSE)** between input $x$ and reconstructed $\hat{x}$.
* **Strengths:** Captures **non-linear manifolds** (e.g., curved normal behavior) where linear PCA or K-Means fail.
* **Limitations:**
  * **Dirty training data:** If real attacks are mixed into the training set, the autoencoder may learn to reconstruct them too (low error = missed attack).
  * **Bottleneck too large:** If the latent layer is too wide, the network acts like an identity function and reconstructs *everything* accurately.
  * **Scaling matters:** Unscaled large-magnitude features dominate MSE.

---

### 5️⃣ Local Outlier Factor — LOF (Local Density Comparison)
* **How it works:** Measures each point's local reachability density and compares it to the local density of its `n_neighbors` nearest neighbors.
* **Anomaly signal:** **LOF score** (`-lof.negative_outlier_factor_`). A score $\gg 1$ means the point is much sparser than its local neighborhood.
* **Strengths:** Excels at **contextual anomalies**—a point that looks normal globally but is weird relative to its immediate peer group (e.g., an office clerk behaving slightly outside the dense office cluster, even if closer to the center than an IT admin).
* **Limitations:**
  * Sensitive to `n_neighbors`: too small = noisy; too large = misses local anomalies.
  * Depends heavily on feature scaling and peer-group definition.

---

### 6️⃣ One-Class SVM (Novelty Detection Boundary)
* **How it works:** Trained **only on clean normal data** (`X[y_demo == 0]`), it learns a tight RBF-kernel boundary around normal behavior.
* **Anomaly signal:** Signed distance outside the boundary (`-ocs.decision_function(X)`).
* **Strengths:** Effective when you genuinely have a **verified clean baseline**.
* **Limitations:**
  * **Clean-baseline assumption:** Rarely true in raw SOC/CERT logs—if attacks exist in training data, the boundary stretches to include them.
  * **Hyperparameter sensitivity:** Large `gamma` overfits tight islands around training points; small `gamma` over-smooths and misses anomalies. `nu` controls the fraction of allowed margin errors.

---

## 📊 Observed Parameter Experiment Results (Cell 43)

| Algorithm | Setting | Metric | Observed Value | Takeaway |
| :--- | :--- | :--- | :--- | :--- |
| **K-Means** | `K=2, 3, 4, 5` | Inertia | `947.34 → 648.34 → 464.61 → 344.92` | Lower inertia ≠ better anomaly detection; higher $K$ eventually isolates the campaign into its own cluster. |
| **DBSCAN** | `eps=0.25` | Clusters / Noise | `4 / 34.0%` | Too small: shatters normal clusters and flags 34% of users as noise (massive alert fatigue). |
| **DBSCAN** | `eps=0.38` | Clusters / Noise | `3 / 13.2%` | Balanced for this 2D demo. |
| **DBSCAN** | `eps=0.55` | Clusters / Noise | `3 / 4.1%` | Tighter noise threshold. |
| **DBSCAN** | `eps=0.75` | Clusters / Noise | `3 / 1.6%` | Too large: merges distinct behaviors and hides anomalies inside normal clusters. |
| **Isolation Forest** | `trees=50, 150, 300` | Score Std | `0.0658 → 0.0679 → 0.0681` | More trees stabilize the Monte Carlo variance; it does **not** change what the algorithm fundamentally detects. |
| **LOF** | `n_neighbors=10, 20, 40` | Outlier Fraction | `4.66% → 7.18% → 7.77%` | Larger neighborhood shifts LOF from micro-local density to broader regional density. |

---

## ✅ Mini-Check Q&A Summary (Cells 47–58)

1. **K-Means assigns every point to a cluster. Does that mean every point is normal?**  
   No. A point assigned to a cluster can still be very far from its centroid (high distance = anomaly candidate).
2. **DBSCAN labels a point as noise (`-1`). Does that prove it is an attack?**  
   No. Noise only means the point is not density-reachable from a dense core cluster—it could be benign rare behavior.
3. **Why does Isolation Forest isolate extreme points quickly?**  
   Random axis-aligned splits separate sparse/extreme points near the edges in fewer steps, yielding shorter tree paths.
4. **What is the Autoencoder anomaly signal?**  
   **Reconstruction error (MSE)** between the original input and the decoder's output.
5. **What makes LOF different from a global outlier detector?**  
   LOF compares a point's density to its **local $k$-nearest neighbors**, catching contextual anomalies relative to peers.
6. **What does One-Class SVM learn?**  
   A decision boundary enclosing the clean reference distribution; points outside are flagged as novelties.

---

## 🌉 Bridge to the CERT r4.2 Assignment (84 Features)

In the real assignment, you move from 2D to **84 user-day features**:
* **Baseline Warning:** In the executed baseline, all tested unsupervised models had **0 positives in the top 100** ranked user-days, and DBSCAN noise caught only **1 of 23 positives**.
* **Why?** Raw/generic features bury insider signals in high-dimensional noise. You cannot fix this by tweaking `contamination`—you must **engineer better behavioral features** and evaluate **ranking metrics** (Precision@K, Average Precision).
* **Mandatory Leakage Safeguards:**
  1. **Point-in-time:** Only use events available by the end of the scored user-day.
  2. **Fit on Train only:** Fit scalers, imputers, encoders, PCA, and models strictly on training data.
  3. **Chronological split:** Tune on a chronological validation period; keep the final test period untouched until final evaluation.
  4. **Never leak CERT answer files** into features or unsupervised fitting.

---

## 🕵️ SOC Analyst Investigation Checklist
When a user-day ranks high, verify:
1. Was the activity authorized for the user's role?
2. Does the business calendar / on-call schedule explain the timing?
3. Was the device managed and owned by the user?
4. What files, domains, or cloud services were accessed?
5. Did peer accounts show similar behavior?
6. Are there correlated auth, USB/removable media, email, or endpoint alerts?

> Always separate **observed evidence**, **model signal**, **analyst hypotheses**, and **confirmed findings** in your SOC report.
