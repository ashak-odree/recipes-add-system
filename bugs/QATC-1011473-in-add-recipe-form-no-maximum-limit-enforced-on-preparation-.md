# QATC-1011473 — In ADD RECIPE form no maximum limit enforced on preparation time in Add Recipe form

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011473` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Add / Edit Recipe |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 8:35 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded and the Add Recipe modal opens correctly
- All remaining mandatory fields have valid values ready to enter

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Click "ADD RECIPE" and enter "999999" into the "Prep time" field, then complete the remaining fields and click "UPLOAD"
3. Open the created recipe and observe the displayed preparation time

## Actual Result

The recipe is created and displays "999999 MIUNTES" as the preparation time, equivalent to nearly two years, with no upper limit enforced.

## Expected Result

The Prep time field will enforce a practical maximum value and reject unrealistic entries such as 999999 minutes.

## Post-conditions

- A recipe with an unrealistic preparation time is stored
- The invalid value is displayed on the recipe detail view for every subsequent visit

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
