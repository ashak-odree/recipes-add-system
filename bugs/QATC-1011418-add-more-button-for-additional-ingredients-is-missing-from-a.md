# QATC-1011418 — "Add More" button for additional ingredients is missing from Add Recipe form

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011418` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Add / Edit Recipe |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 5:07 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded and the Add Recipe modal opens correctly

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Click "ADD RECIPE"
3. Observe the "INGREDIENTS" section of the "RECIPE DATA" modal

## Actual Result

The Ingredients section displays only 6 fixed ingredient fields (Ingredient 1 through Ingredient 6), with no button available to add fields beyond the sixth.

## Expected Result

An "Add More" button will be present in the Ingredients section, allowing additional ingredient fields to be added beyond the default 6, per the application specification.

## Post-conditions

- Recipes are permanently limited to a maximum of 6 ingredients
- Recipes requiring more ingredients cannot be entered completely

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
