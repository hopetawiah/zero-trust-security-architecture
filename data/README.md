# Dataset Documentation

## Dataset

The study uses selected **CICIDS2017 MachineLearningCSV** files:

- Monday Working Hours
- Friday Afternoon DDoS
- Friday Afternoon PortScan
- Thursday Morning Web Attacks
- Friday Morning Traffic

## Role of selected traffic

| File / Traffic | Research Role |
|---|---|
| Monday Working Hours | Benign baseline traffic |
| Friday Afternoon DDoS | Service disruption |
| Friday Afternoon PortScan | Suspicious / reconnaissance activity |
| Thursday Morning Web Attacks | Unauthorised-access and credential-related activity |
| Friday Morning Traffic | Bot / malware-like activity |

## Processed dataset

- Total records after cleaning: **1,287,732**
- Benign records: **1,064,933**
- Attack records: **222,799**
- Training records: **901,412**
- Testing records: **386,320**
- Classification features: **78**

## Label distribution

- BENIGN: 1,064,933
- DDoS: 128,014
- PortScan: 90,694
- Bot: 1,948
- Web Attack Brute Force: 1,470
- Web Attack XSS: 652
- Web Attack SQL Injection: 21

## Preprocessing

The thesis documents:

1. column-name cleaning
2. duplicate removal
3. handling missing and infinite values
4. binary Benign/Attack label creation
5. feature selection
6. categorical encoding
7. numerical scaling
8. class-imbalance handling through stratification/class weighting
9. stratified 70:30 train/test splitting

## Data availability

The raw CICIDS2017 files are not redistributed in this repository. Obtain the dataset from an authorised public source.
