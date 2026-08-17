# Simulation-Based Analysis of Perimeter-Based and Zero Trust Security Architecture

## MPhil Information Technology Research Portfolio

**Research title:** *A Simulation-Based Analysis of Perimeter-Based and Zero Trust Security Architecture for Enhancing Cybersecurity Resilience in Higher Education Institutions*  
**Researcher:** Hope Akpozah Tawiah  
**Programme:** Master of Philosophy (MPhil) in Information Technology  
**Institution:** Ghana Communication Technology University (GCTU)  
**Faculty:** Faculty of Computing and Information Systems (FOCIS)  
**Department:** Information Technology  
**Supervisor:** Dr. Patrick Kudjo  
**Thesis date:** June 2026

---

## Overview

Higher education institutions increasingly depend on digital platforms for teaching, learning, research, finance, admissions, examinations and student records. Their open and distributed environments also create substantial cybersecurity exposure because students, staff, researchers, devices, cloud platforms and applications operate beyond a fixed network perimeter.

This study conducts a **controlled, simulation-based comparative analysis** of:

- **Perimeter-Based Security Architecture**
- **Zero Trust Security Architecture**

Both architectures were evaluated using the same selected **CICIDS2017 MachineLearningCSV** traffic, cyberattack scenarios and quantitative metrics.

The study evaluates both **cybersecurity resilience** and **threat-detection performance**.

---

## Research Objectives

1. Examine the key features of perimeter-based and Zero Trust security architectures in higher education.
2. Simulate selected cyberattack scenarios under both architectures.
3. Compare breach success rate, detection time, containment effectiveness and attack spread.
4. Evaluate accuracy, precision, recall and F1-score.
5. Determine which architecture provides stronger cybersecurity resilience and threat-detection capability.

---

## Research Architecture

![Conceptual Framework](docs/architecture/figure_2_1_conceptual_framework.png)

The comparison models perimeter-based security as a **boundary-focused architecture**, while Zero Trust is represented as a **verification-focused and risk-aware architecture** using principles such as:

- continuous verification
- least privilege access
- segmentation
- monitoring
- policy-based and risk-aware access decisions

---

## Research Design

![Research Design Framework](docs/architecture/figure_3_1_research_design_framework.png)

The research used a **quantitative, simulation-based comparative design** with public cybersecurity data. No live university network was attacked and no confidential student or institutional data was used.

---

## Simulation Procedure

![Simulation Procedure](docs/architecture/figure_3_2_simulation_procedure.png)

The simulation was implemented in **Google Colab** using:

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Google Drive / Colab file workflow

The classifier used in the provided simulation code is a **Random Forest** with class balancing.

---

## Dataset

Selected CICIDS2017 files:

- Monday Working Hours
- Friday Afternoon DDoS
- Friday Afternoon PortScan
- Thursday Morning Web Attacks
- Friday Morning Traffic

After cleaning and preprocessing:

| Item | Value |
|---|---:|
| Total records | 1,287,732 |
| Benign records | 1,064,933 |
| Attack records | 222,799 |
| Training records | 901,412 |
| Testing records | 386,320 |
| Classification features | 78 |

Traffic included:

- BENIGN
- DDoS
- PortScan
- Bot
- Web Attack Brute Force
- Web Attack XSS
- Web Attack SQL Injection

See [`data/README.md`](data/README.md) for more details.

---

## Cyberattack Scenarios

The simulation considered:

- unauthorised access
- credential compromise
- malware-like activity
- suspicious network behaviour
- lateral movement
- service disruption

Dataset attack classes were used where available, while **lateral movement was modelled as a simulation assumption** because it was not explicitly represented as a selected CICIDS2017 class.

---

# Main Results

## Cybersecurity Resilience

| Metric | Perimeter-Based | Zero Trust | Better Result |
|---|---:|---:|---|
| Breach Success Rate | 0.2543% | **0.1750%** | Zero Trust |
| Detection Time | 530.76 ms | **145.44 ms** | Zero Trust |
| Containment Effectiveness | 99.7457% | **99.8250%** | Zero Trust |
| Attack Spread | 12.0 nodes | **3.5 nodes** | Zero Trust |

### Breach Success Rate

![Breach Success Rate](results/figures/figure_4_1_breach_success_rate.png)

Zero Trust produced a lower simulated breach success rate.

### Detection Time

![Detection Time](results/figures/figure_4_2_detection_time.png)

Zero Trust recorded substantially shorter simulated detection time.

### Containment Effectiveness

![Containment Effectiveness](results/figures/figure_4_3_containment_effectiveness.png)

Both architectures recorded strong containment performance, with Zero Trust slightly higher.

### Attack Spread

![Attack Spread](results/figures/figure_4_4_attack_spread.png)

The Zero Trust model produced a much lower simulated attack spread, reflecting the modelling of segmentation, least privilege and continuous verification.

---

## Threat Detection Performance

| Metric | Perimeter-Based | Zero Trust |
|---|---:|---:|
| Accuracy | 0.9994 | 0.9994 |
| Precision | **0.9992** | 0.9982 |
| Recall | 0.9975 | **0.9982** |
| F1-score | **0.9983** | 0.9982 |

![Threat Detection Metrics](results/figures/figure_4_5_threat_detection_metrics.png)

Both architectures achieved very strong classification performance. Perimeter-based security produced slightly higher precision and F1-score, while Zero Trust produced slightly higher recall.

---

## Confusion Matrices

### Perimeter-Based Security

![Perimeter Confusion Matrix](results/figures/figure_4_6_confusion_matrix_perimeter.png)

- Correctly detected attacks: 66,670
- Missed attacks: 170
- Benign records incorrectly flagged: 56
- Correctly classified benign records: 319,424

### Zero Trust Security

![Zero Trust Confusion Matrix](results/figures/figure_4_7_confusion_matrix_zero_trust.png)

- Correctly detected attacks: 66,723
- Missed attacks: 117
- Benign records incorrectly flagged: 120
- Correctly classified benign records: 319,360

---

## Key Finding

Under the controlled simulation conditions, **Zero Trust Security Architecture demonstrated stronger overall cybersecurity resilience**.

It achieved:

- lower breach success
- faster simulated detection
- slightly higher containment effectiveness
- substantially lower simulated attack spread
- higher recall for attack detection

Perimeter-based controls still showed strong threat-detection performance and remain useful as a **first layer of defence**. The study therefore supports retaining boundary controls while strengthening higher-education security with Zero Trust principles.

---

## Important Interpretation of Results

The study is a **simulation-based comparison**, not a live university deployment.

Two metrics require especially careful interpretation:

- **Detection time** was modelled as a simulation-based indicator because CICIDS2017 does not provide live higher-education incident-response timing.
- **Attack spread** was modelled from architectural assumptions because the selected data does not directly provide internal node-to-node lateral-movement measurements.

Accordingly, these findings are controlled simulation evidence rather than direct measurements from a production university network.

---

## Source Code

The complete simulation code documented in **Appendix E of the thesis** is included here:

[`code/zero_trust_simulation.py`](code/zero_trust_simulation.py)

The script performs:

- CSV upload and combination
- cleaning and preprocessing
- benign/attack label creation
- categorical encoding
- feature standardisation
- stratified train/test splitting
- Random Forest model training
- perimeter-based prediction thresholding
- Zero Trust prediction thresholding
- resilience metric calculation
- threat-detection metric calculation
- confusion-matrix analysis
- figure generation
- CSV result export

---

## Reproducibility

To reproduce the simulation:

1. Obtain the selected CICIDS2017 MachineLearningCSV files from an authorised source.
2. Install the dependencies in `requirements.txt`.
3. Open Google Colab.
4. Run `code/zero_trust_simulation.py` or transfer its cells to a Colab notebook.
5. Upload the selected CICIDS2017 CSV files when prompted.
6. Run the script to generate metrics, confusion matrices and charts.

The raw CICIDS2017 dataset is **not redistributed** in this repository.

---

## Limitations

The thesis identifies several limitations:

- simulation rather than a production higher-education network
- only selected CICIDS2017 files were used
- Zero Trust was represented through selected architectural assumptions rather than a full enterprise implementation
- detection time and attack spread were simulation-based indicators
- the study did not evaluate cost, user experience, legal compliance, staff readiness or implementation difficulty
- advanced persistent threats, sophisticated insiders, supply-chain attacks and highly targeted social engineering were outside the scope

---

## Future Research

Future extensions include:

- laboratory or real-time higher-education testbeds
- additional datasets such as CICIoT2023 and UNSW-NB15
- additional operational and organisational metrics
- AI/ML-based adaptive Zero Trust risk scoring
- stronger modelling of device posture, identity, user behaviour and access context

---

## Related Manuscript

A manuscript derived from this research was submitted to **Cyber Security and Applications** on **20 June 2026**.

**Title:** *A Simulation-Based Comparative Analysis of Perimeter-Based and Zero Trust Security Architectures for Enhancing Cybersecurity Resilience in Higher Education Institutions*

**Manuscript number:** `CSA-D-26-00429`

At the time of thesis submission, the manuscript status was recorded as **With Editor**. This repository does not describe the manuscript as accepted or published unless an official acceptance is later confirmed.

See the archived thesis evidence:

![Manuscript Submission Evidence](publication/evidence/figure_f_1_manuscript_submission_status.png)

---

## Research Significance

This study contributes a measurable comparison of perimeter-based and Zero Trust security architectures specifically for the **higher-education cybersecurity context**.

It demonstrates how public intrusion-detection data can be combined with explicitly documented architectural assumptions to examine:

- access control resilience
- attack detection
- containment
- lateral-movement restriction
- comparative threat-detection performance

---

## Author

**Hope Akpozah Tawiah**  
Cybersecurity Researcher | Zero Trust | Federated Learning | IoT Security | AI/ML | Secure Systems

- GitHub: https://github.com/hopetawiah
- LinkedIn: https://linkedin.com/in/hope-tawiah-035175207/

---

## Academic Use

This repository documents MPhil research completed at Ghana Communication Technology University. If code, methodology, figures or research design from this project are reused, please provide appropriate academic attribution.
