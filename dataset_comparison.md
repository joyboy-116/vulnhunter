# Comparison of Devign, CVEfixes and BigVul

## 1. Devign Dataset

- Devign is a dataset used for software vulnerability detection.
- It contains source-code functions from open-source projects.
- It includes vulnerable and non-vulnerable functions.
- Label 0 represents non-vulnerable functions.
- Label 1 represents vulnerable functions.
- It helps train machine learning models to detect vulnerable code.

## 2. CVEfixes Dataset

- CVEfixes is a dataset containing information about software vulnerabilities and their fixes.
- It connects vulnerable source code with fixing commits.
- It provides CVE IDs and CWE IDs.
- It includes severity levels and CVSS scores.
- It helps identify vulnerability types and understand how developers fix vulnerable code.

## 3. BigVul Dataset

- BigVul is a dataset used for software vulnerability research.
- It contains vulnerable code examples collected from open-source projects.
- It includes information about vulnerability-related code changes.
- It connects code changes with vulnerability information such as CVE and CWE.
- It provides additional examples that can help train and evaluate vulnerability detection models.
