# Results

The CSV files in this folder reproduce the revised thesis tables for the main architecture comparison, model comparison and threshold sensitivity analysis.

## Main architecture comparison

### Cybersecurity resilience

| Metric | Perimeter-Based | Zero Trust |
|---|---:|---:|
| Breach Success Rate (%) | 0.2573 | 0.1601 |
| Detection Time (ms) | 530.76 | 145.44 |
| Containment Effectiveness (%) | 99.7427 | 99.8399 |
| Attack Spread (nodes) | 12.0 | 3.5 |

### Threat detection

| Metric | Perimeter-Based | Zero Trust |
|---|---:|---:|
| Accuracy | 0.9993 | 0.9993 |
| Precision | 0.9988 | 0.9977 |
| Recall | 0.9974 | 0.9984 |
| F1-score | 0.9981 | 0.9980 |

## Figure provenance

The result figures in `results/figures/` were regenerated from the **revised thesis tables** so the repository visuals match the final tabulated results.

The architecture diagrams in `docs/architecture/` were extracted directly from the revised thesis document.
