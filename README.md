# IDS with MLP vs KAN

Research project comparing **Multi-Layer Perceptron (MLP)** vs **Kolmogorov-Arnold Networks (KAN)** for Intrusion Detection Systems (IDS) on the ToN-IoT benchmark datasets. Target: publication.

---

## Project Structure

```
MLP-vs-KAN/
├── IDS-with-MLP.ipynb       # Main notebook (to be built)
├── CIC-ToN-IoT.csv          # Dataset 1 — CICFlowMeter format (2.85 GB)
├── NF-ToN-IoT.csv           # Dataset 2 — NetFlow + graph features (530 MB)
└── README.md
```

---

## Datasets

### Dataset 1 — CIC-ToN-IoT

| Property | Value |
|----------|-------|
| Format | CICFlowMeter (flow-level) |
| Size | 2.85 GB |
| Rows | 5,350,760 |
| Features | 85 (83 traffic features + Label + Attack) |

**Feature categories:** packet sizes, inter-arrival times (IAT), TCP flags, forward/backward flow statistics, active/idle times, subflow features.

**Class distribution:**

| Attack Type | Count | % |
|-------------|-------|---|
| Benign | 2,515,236 | 47.0% |
| xss | 2,149,308 | 40.2% |
| password | 340,208 | 6.4% |
| injection | 277,696 | 5.2% |
| scanning | 36,205 | 0.68% |
| backdoor | 27,145 | 0.51% |
| ransomware | 5,098 | 0.10% |
| mitm | 517 | 0.01% |
| ddos | 202 | 0.004% |
| dos | 145 | 0.003% |

> **Warning:** `ddos`, `dos`, and `mitm` are extremely rare — requires careful handling of class imbalance (SMOTE, class weights, or oversampling).

---

### Dataset 2 — NF-ToN-IoT

| Property | Value |
|----------|-------|
| Format | NetFlow + graph-based features |
| Size | 530 MB |
| Rows | 1,379,275 |
| Features | 34 (12 NetFlow + 2 labels + 20 graph features) |

**NetFlow features (12):** `IPV4_SRC_ADDR`, `L4_SRC_PORT`, `IPV4_DST_ADDR`, `L4_DST_PORT`, `PROTOCOL`, `L7_PROTO`, `IN_BYTES`, `OUT_BYTES`, `IN_PKTS`, `OUT_PKTS`, `TCP_FLAGS`, `FLOW_DURATION_MILLISECONDS`

**Graph-based features (20):** For both source and destination nodes — `betweenness`, `pagerank`, `degree`, `closeness`, `eigenvector`, `k_core`, `k_truss`, `global_betweenness`, `global_pagerank`, `modularity_vitality`

**Class distribution:**

| Attack Type | Count | % |
|-------------|-------|---|
| injection | 468,539 | 34.0% |
| ddos | 326,345 | 23.7% |
| Benign | 270,279 | 19.6% |
| password | 156,299 | 11.3% |
| xss | 99,944 | 7.3% |
| scanning | 21,467 | 1.6% |
| dos | 17,717 | 1.3% |
| backdoor | 17,247 | 1.3% |
| mitm | 1,295 | 0.09% |
| ransomware | 142 | 0.01% |

> **Note:** Attacks outnumber benign traffic here — opposite situation from CIC-ToN-IoT.

---

## Problem Formulation

**Task:** Multi-class classification (10 classes)

**Classes:** `Benign`, `xss`, `password`, `injection`, `scanning`, `backdoor`, `ransomware`, `mitm`, `ddos`, `dos`

**Input:** Feature vector $\mathbf{x} \in \mathbb{R}^d$

**Output:** Class label $\hat{y} \in \{0, 1, ..., 9\}$

---

## Pipeline

```
1. Load dataset
2. Drop non-numeric / identifier columns (Flow ID, Src IP, Timestamp...)
3. Handle missing / infinite values
4. Encode labels (LabelEncoder)
5. Normalize features (StandardScaler)
6. Handle class imbalance (SMOTE or class weights)
7. Train/Val/Test split (70 / 15 / 15)
8. Build MLP / KAN model
9. Train with Adam optimizer + cross-entropy loss
10. Evaluate: Accuracy, Precision, Recall (DR), F1, FAR, AUC-ROC
11. Compare MLP vs KAN
```

---

## MLP Architecture (Baseline)

```
Input Layer:    d features
Hidden Layer 1: 256 neurons + ReLU + BatchNorm + Dropout(0.3)
Hidden Layer 2: 128 neurons + ReLU + BatchNorm + Dropout(0.3)
Hidden Layer 3: 64  neurons + ReLU + Dropout(0.2)
Output Layer:   10 neurons  + Softmax
```

**Loss:** Weighted Categorical Cross-Entropy

**Optimizer:** Adam ($\eta = 10^{-3}$, $\beta_1 = 0.9$, $\beta_2 = 0.999$)

---

## Evaluation Metrics

| Metric | Formula | Priority |
|--------|---------|----------|
| Detection Rate (Recall) | $\frac{TP}{TP+FN}$ | High |
| False Alarm Rate | $\frac{FP}{FP+TN}$ | High |
| F1-Score | $\frac{2 \cdot P \cdot R}{P+R}$ | High |
| Accuracy | $\frac{TP+TN}{N}$ | Medium |
| AUC-ROC | Area under ROC | Medium |
| Macro F1 | Unweighted mean F1 per class | High (imbalanced data) |

---

## Dependencies

```bash
pip install pandas numpy scikit-learn imbalanced-learn torch matplotlib seaborn
```

---

## Status

- [x] Datasets acquired and analyzed
- [ ] Preprocessing pipeline
- [ ] MLP implementation and training
- [ ] KAN implementation and training
- [ ] Comparison and evaluation
- [ ] Publication writing
