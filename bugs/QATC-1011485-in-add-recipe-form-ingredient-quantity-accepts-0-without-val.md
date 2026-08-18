# QATC-1011485 — In ADD RECIPE form Ingredient quantity accepts "0" without validation, displaying unit with no numeric value

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011485` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Add / Edit Recipe |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 9:09 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded and the Add Recipe modal opens correctly
- All remaining mandatory fields have valid values ready to enter

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Click "ADD RECIPE" and enter "0,kg,Flour" into "Ingredient 1", then complete the remaining fields and click "UPLOAD"
3. Open the created recipe and observe the "RECIPE INGREDIENTS" section

## Actual Result

The recipe is created and the "RECIPE INGREDIENTS" section displays "kg Flour" with no numeric quantity shown, since "0" was accepted as a valid quantity value.

## Expected Result

The Ingredient field will reject a quantity value of "0" and require a positive numeric value.

## Post-conditions

- A recipe with an invalid ingredient (unit and description but no quantity) is persisted to local storage
- The malformed ingredient is rendered in the RECIPE INGREDIENTS section on every subsequent view

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
