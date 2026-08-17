# CICIDS2017 Dataset Documentation

## Selected Files

This study used selected CICIDS2017 MachineLearningCSV files rather than the complete dataset:

- Monday Working Hours
- Friday Afternoon DDoS
- Friday Afternoon PortScan
- Thursday Morning Web Attacks
- Friday Morning Traffic

## Purpose

| File / Traffic | Research Role |
|---|---|
| Monday Working Hours | Benign baseline traffic |
| Friday Afternoon DDoS | Service disruption |
| Friday Afternoon PortScan | Suspicious / reconnaissance activity |
| Thursday Morning Web Attacks | Unauthorised-access and credential-related activity |
| Friday Morning Traffic | Bot / malware-like activity |

## Processed Dataset

After cleaning:

- Total records: **1,287,732**
- Benign: **1,064,933**
- Attack: **222,799**
- Training set: **901,412**
- Testing set: **386,320**
- Model features: **78**

## Traffic Labels

- BENIGN
- DDoS
- PortScan
- Bot
- Web Attack Brute Force
- Web Attack XSS
- Web Attack SQL Injection

## Preprocessing

The thesis documents:

1. column-name cleaning
2. duplicate removal
3. handling NaN and infinite values
4. binary benign/attack label creation
5. feature selection
6. categorical encoding
7. numerical standardisation
8. stratified train/test splitting

## Data Availability

The raw CICIDS2017 files are not redistributed in this repository.

Researchers should obtain CICIDS2017 from an authorised public source and use the simulation script in `code/zero_trust_simulation.py`.
