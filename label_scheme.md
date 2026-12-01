# VulnHunter – Label Scheme

## 1. CWE Vulnerability Labels

The top 15 CWE categories were selected based on their frequency
in the extracted CVEfixes C/C++ dataset.

The classification contains 16 classes: the 15 selected CWE
categories and one additional Other class.

| CWE ID | Vulnerability Type | Record Count |
|---|---|---:|
| CWE-125 | Out-of-bounds Read | 1067 |
| CWE-119 | Improper Memory Buffer Restrictions | 822 |
| CWE-20 | Improper Input Validation | 738 |
| CWE-787 | Out-of-bounds Write | 659 |
| CWE-190 | Integer Overflow | 357 |
| CWE-476 | NULL Pointer Dereference | 276 |
| CWE-362 | Race Condition | 199 |
| CWE-416 | Use After Free | 177 |
| CWE-264 | Permissions and Access Control Issues | 165 |
| CWE-399 | Resource Management Errors | 161 |
| CWE-400 | Uncontrolled Resource Consumption | 145 |
| CWE-200 | Exposure of Sensitive Information | 137 |
| CWE-189 | Numeric Errors | 125 |
| CWE-415 | Double Free | 91 |
| CWE-120 | Buffer Copy without Checking Input Size | 91 |
| Other | All other identified CWE types | Remaining records |


### CWE Mapping Rules

- If a record belongs to one of the selected 15 CWE categories,
  assign its corresponding CWE label.
- If a record has another identified CWE category, assign Other.
- If the CWE ID is missing or marked NVD-CWE-noinfo, keep it
  unlabelled rather than assigning an incorrect class.

## 2. CVSS Severity Labels

CVSS v3 scores are mapped into four severity classes.

| CVSS Score | Severity Label |
|---|---|
| 0.1–3.9 | Low |
| 4.0–6.9 | Medium |
| 7.0–8.9 | High |
| 9.0–10.0 | Critical |

### CVSS Mapping Rules

- Scores from 0.1 to 3.9 are labelled Low.
- Scores from 4.0 to 6.9 are labelled Medium.
- Scores from 7.0 to 8.9 are labelled High.
- Scores from 9.0 to 10.0 are labelled Critical.
- A score of 0.0 has the CVSS rating None.
- Missing CVSS scores are kept as Unknown.

## 3. Purpose

These labels will be used to prepare the dataset for
multi-class CWE classification and vulnerability severity
prediction in the VulnHunter project.
