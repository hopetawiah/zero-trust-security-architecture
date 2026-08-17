# Methodology Notes

## Common Detection Engine

Both architecture conditions use the same Random Forest probability outputs.

Main classifier settings:

- `n_estimators=100`
- `random_state=42`
- `class_weight="balanced"`
- `n_jobs=-1`

The cleaned dataset uses a stratified 70:30 hold-out split with `random_state=42`.

## Architecture-Specific Policy Layer

- Perimeter-Based Security threshold: **0.50**
- Zero Trust threshold: **0.35**

These thresholds are predefined controlled simulation parameters, not universal architecture constants.

## Metric Rules

- Breach Success Rate = `FN / (TP + FN) × 100`
- Containment Effectiveness = `TP / (TP + FN) × 100`
- Accuracy = `(TP + TN) / (TP + TN + FP + FN)`
- Precision = `TP / (TP + FP)`
- Recall = `TP / (TP + FN)`
- F1 = `2 × Precision × Recall / (Precision + Recall)`

Because containment effectiveness uses the same TP/FN denominator as recall, it is equivalent to Attack-class recall expressed as a percentage and is not an independent validation metric.

## Scenario Inputs

The thesis treats these as simulation parameters rather than direct CICIDS2017 measurements:

- Perimeter detection time: **530.76 ms**
- Zero Trust detection time: **145.44 ms**
- Perimeter attack spread: **12.0 nodes**
- Zero Trust attack spread: **3.5 nodes**

## Validation Scope

The main experiment uses one hold-out split. Five model families were compared separately, and Random Forest probability thresholds from 0.30 through 0.50 were examined in sensitivity analysis.
