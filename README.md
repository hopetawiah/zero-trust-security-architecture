# Zero Trust Security Architecture — MPhil Research Portfolio

## Simulation-Based Analysis of Perimeter-Based and Zero Trust Security Architecture for Enhancing Cybersecurity Resilience in Higher Education Institutions

**Researcher:** Hope Akpozah Tawiah  
**Programme:** Master of Philosophy (MPhil) in Information Technology  
**Institution:** Ghana Communication Technology University (GCTU)  
**Faculty:** Faculty of Computing and Information Systems (FOCIS)  
**Department:** Information Technology  
**Thesis date:** June 2026

---

## Overview

This repository documents a controlled simulation-based comparison of **Perimeter-Based Security Architecture** and **Zero Trust Security Architecture** for cybersecurity resilience in higher education institutions.

The research uses selected **CICIDS2017 MachineLearningCSV** traffic and separates the experiment into two layers:

1. a **common Random Forest intrusion-detection engine** that generates Attack probabilities; and
2. an **architecture-specific decision layer** that applies different probability thresholds.

The perimeter-based condition uses a **0.50** Attack-probability threshold, while the Zero Trust condition uses a stricter **0.35** threshold to represent a more risk-sensitive decision posture.

The study also includes **machine-learning model comparison** and **threshold sensitivity analysis**.

---

## Research Objectives

1. Examine the key features of perimeter-based and Zero Trust security architectures in higher education.
2. Simulate selected cyberattack scenarios under both architecture conditions.
3. Compare breach success rate, detection time, containment effectiveness and attack spread.
4. Evaluate accuracy, precision, recall and F1-score.
5. Determine which architecture provides stronger cybersecurity resilience and threat-detection capability under the defined simulation conditions.

---

## Conceptual Framework

![Conceptual Framework](docs/architecture/figure_2_1_conceptual_framework.png)

The study contrasts a boundary-focused perimeter model with a Zero Trust-oriented verification and risk-aware policy layer emphasizing:

- continuous verification
- least privilege
- segmentation
- monitoring
- policy-based access decisions
- lower tolerance for suspicious activity

---

## Research Design

![Research Design Framework](docs/architecture/figure_3_1_research_design_framework.png)

The research uses a **quantitative, simulation-based comparative design** with secondary public cybersecurity data. No live university network, student record, staff account or confidential institutional dataset was attacked or accessed.

---

## Simulation Procedure

![Simulation Procedure](docs/architecture/figure_3_2_simulation_procedure.png)

### Core environment

- Google Colab
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

### Intrusion-detection model

The main simulation uses:

```text
RandomForestClassifier(
    n_estimators=100,
    random_state=42,
    class_weight="balanced",
    n_jobs=-1
)
```

The processed data is divided with a stratified **70:30 hold-out split** using `random_state=42`.

---

## Dataset

Selected CICIDS2017 MachineLearningCSV files:

- Monday Working Hours
- Friday Afternoon DDoS
- Friday Afternoon PortScan
- Thursday Morning Web Attacks
- Friday Morning Traffic

### Processed dataset summary

| Item | Value |
|---|---:|
| Total records after cleaning | 1,287,732 |
| Classification features | 78 |
| Benign records | 1,064,933 |
| Attack records | 222,799 |
| Training records | 901,412 |
| Testing records | 386,320 |

### Traffic labels

| Label | Records |
|---|---:|
| BENIGN | 1,064,933 |
| DDoS | 128,014 |
| PortScan | 90,694 |
| Bot | 1,948 |
| Web Attack Brute Force | 1,470 |
| Web Attack XSS | 652 |
| Web Attack SQL Injection | 21 |

See [`data/README.md`](data/README.md).

---

# Main Results

## Cybersecurity resilience

| Metric | Perimeter-Based | Zero Trust | Better Result |
|---|---:|---:|---|
| Breach Success Rate | 0.2573% | **0.1601%** | Zero Trust |
| Detection Time | 530.76 ms | **145.44 ms** | Zero Trust |
| Containment Effectiveness | 99.7427% | **99.8399%** | Zero Trust |
| Attack Spread | 12.0 nodes | **3.5 nodes** | Zero Trust |

### Breach success rate

![Breach Success Rate](results/figures/figure_4_1_breach_success_rate.png)

### Detection time

![Detection Time](results/figures/figure_4_2_detection_time.png)

### Containment effectiveness

![Containment Effectiveness](results/figures/figure_4_3_containment_effectiveness.png)

### Attack spread

![Attack Spread](results/figures/figure_4_4_attack_spread.png)

---

## Threat-detection performance

| Metric | Perimeter-Based | Zero Trust |
|---|---:|---:|
| Accuracy | 0.9993 | 0.9993 |
| Precision | **0.9988** | 0.9977 |
| Recall | 0.9974 | **0.9984** |
| F1-score | **0.9981** | 0.9980 |

![Threat Detection Metrics](results/figures/figure_4_5_threat_detection_metrics.png)

Both architecture conditions achieved very strong classification performance. The Zero Trust condition reduced missed attacks and therefore produced slightly higher recall, while the perimeter-based condition produced fewer false positives and slightly higher precision and F1-score.

---

## Confusion matrices

### Perimeter-Based Security

![Perimeter Confusion Matrix](results/figures/figure_4_6_confusion_matrix_perimeter.png)

| | Predicted Attack | Predicted Benign |
|---|---:|---:|
| Actual Attack | 66,668 | 172 |
| Actual Benign | 81 | 319,399 |

### Zero Trust Security

![Zero Trust Confusion Matrix](results/figures/figure_4_7_confusion_matrix_zero_trust.png)

| | Predicted Attack | Predicted Benign |
|---|---:|---:|
| Actual Attack | 66,733 | 107 |
| Actual Benign | 155 | 319,325 |

---

# Architecture-Specific Decision Layer

The Random Forest classifier is **not itself a perimeter-security or Zero Trust implementation**. It is the common detection engine used by both conditions.

Architecture-specific behaviour is introduced at the decision layer:

| Condition | Attack Probability Threshold | Interpretation |
|---|---:|---|
| Perimeter-Based | 0.50 | Conventional binary decision baseline |
| Zero Trust | 0.35 | Stricter, more risk-sensitive simulated policy |

The `0.35` threshold is a **controlled simulation parameter**. It is not presented as a universal Zero Trust threshold.

---

## Threshold sensitivity

| Threshold | Policy | Precision | Recall | FN | FP | Breach % |
|---:|---|---:|---:|---:|---:|---:|
| 0.30 | Sensitivity test | 0.9971 | 0.9988 | 83 | 191 | 0.1242 |
| 0.35 | Zero Trust | 0.9977 | 0.9984 | 107 | 155 | 0.1601 |
| 0.40 | Sensitivity test | 0.9981 | 0.9980 | 134 | 128 | 0.2005 |
| 0.45 | Sensitivity test | 0.9985 | 0.9977 | 154 | 103 | 0.2304 |
| 0.50 | Perimeter-based | 0.9988 | 0.9974 | 172 | 81 | 0.2573 |

The sensitivity analysis shows the expected trade-off: lower thresholds reduce missed attacks but increase false positives.

Full data: [`results/csv/threshold_sensitivity.csv`](results/csv/threshold_sensitivity.csv)

---

## Machine-learning model comparison

Five models were evaluated using the same processed dataset and hold-out split:

| Model | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Decision Tree | 0.9993 | 0.9982 | 0.9979 | 0.9980 |
| Random Forest | 0.9993 | 0.9988 | 0.9974 | 0.9981 |
| Extra Trees | 0.9992 | 0.9985 | 0.9970 | 0.9978 |
| Logistic Regression | 0.9658 | 0.8441 | 0.9843 | 0.9088 |
| HistGradientBoosting | 0.9994 | 0.9993 | 0.9971 | 0.9982 |

Random Forest was retained for the architecture-level simulation because the thesis reports strong detection performance, stable probability outputs and direct comparability with the main design.

Full comparison: [`results/csv/model_comparison.csv`](results/csv/model_comparison.csv)

---

# Important Interpretation

The repository preserves the thesis's distinction between **classifier-derived outputs** and **architecture-level scenario inputs**.

### Classifier-derived

- confusion-matrix counts
- accuracy
- precision
- recall
- F1-score
- breach success rate

### Scenario parameters

- detection time
- attack spread

The selected CICIDS2017 files do **not** directly provide live higher-education incident-response latency or internal node-to-node propagation measurements.

Also, in this implementation:

```text
Containment Effectiveness = TP / (TP + FN) × 100
```

Therefore, containment effectiveness is mathematically equivalent to **Attack-class recall expressed as a percentage** and is **not treated as an independent validation metric**.

---

## Cyberattack scenarios

The study covers:

- unauthorised access
- credential compromise
- malware-like activity
- suspicious network behaviour
- lateral movement
- service disruption

Dataset traffic supports Web Attack, Bot, PortScan and DDoS scenarios. **Lateral movement is represented as a simulation assumption** because it is not an explicit class in the selected CICIDS2017 files.

---

# Reproducibility

The Appendix E simulation code is included at:

[`code/zero_trust_simulation.py`](code/zero_trust_simulation.py)

The script covers:

- CSV upload and combination
- cleaning and preprocessing
- binary attack-label creation
- categorical encoding
- standardisation
- stratified train/test splitting
- Random Forest training
- probability extraction
- 0.50 perimeter decision threshold
- 0.35 Zero Trust decision threshold
- resilience and threat-detection calculations
- CSV export
- chart generation
- confusion-matrix output

### How to reproduce

1. Obtain the selected CICIDS2017 MachineLearningCSV files from an authorised source.
2. Use Google Colab.
3. Install the dependencies listed in `requirements.txt` if required.
4. Run `code/zero_trust_simulation.py`.
5. Upload the selected CSV files when prompted.
6. Execute the simulation and compare the generated outputs with the documented thesis results.

The raw CICIDS2017 files are **not redistributed** in this repository.

---

# Limitations

The study explicitly recognises that:

- it is a controlled simulation rather than a live higher-education deployment;
- only selected CICIDS2017 files were used;
- the main evaluation used one stratified 70:30 hold-out split rather than repeated or k-fold validation;
- `0.35` and `0.50` are predefined simulation-policy thresholds rather than institutionally calibrated operating points;
- detection time and attack spread are fixed scenario parameters;
- containment effectiveness is not independent from recall;
- the Zero Trust condition represents selected principles rather than a full enterprise Zero Trust implementation;
- cost, user experience, staff readiness, policy maturity, legal compliance and implementation difficulty were outside the main quantitative evaluation.

---

# Future Research

The thesis recommends:

- laboratory cyber-range or controlled institutional testbed validation;
- direct measurement of authentication events, detection latency, containment actions and lateral movement;
- repeated k-fold or temporal validation;
- institution-specific threshold calibration;
- an independent containment metric;
- cross-dataset evaluation using newer datasets such as CICIoT2023 or UNSW-NB15;
- AI/ML-based dynamic Zero Trust risk scoring using identity, device posture, behaviour and traffic context.

---

# Repository Structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── code/
│   ├── README.md
│   └── zero_trust_simulation.py
├── data/
│   └── README.md
├── docs/
│   ├── METHODOLOGY.md
│   └── architecture/
├── results/
│   ├── RESULTS.md
│   ├── csv/
│   └── figures/
└── SOURCE_NOTES.md
```

---

## Author

**Hope Akpozah Tawiah**  
Cybersecurity Researcher | Zero Trust | Federated Learning | IoT Security | AI/ML | Secure Systems

- GitHub: https://github.com/hopetawiah
- LinkedIn: https://linkedin.com/in/hope-tawiah-035175207/
