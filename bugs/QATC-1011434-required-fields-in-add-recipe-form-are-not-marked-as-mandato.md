# QATC-1011434 — Required fields in Add Recipe form are not marked as mandatory

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011434` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Add / Edit Recipe |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 6:13 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded and the Add Recipe modal opens correctly

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Click "ADD RECIPE"
3. Observe the field labels in the "RECIPE DATA" and "INGREDIENTS" sections

## Actual Result

None of the field labels display an asterisk or other indicator showing which fields are mandatory before upload.

## Expected Result

Mandatory fields will display an asterisk or similar indicator so the required fields are clear before upload.

## Post-conditions

- No application state changes; the defect affects usability only
- Users discover which fields are required only after a failed upload attempt

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
