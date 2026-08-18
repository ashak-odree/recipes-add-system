# QATC-1011471 — In ADD RECIPE form ingredient format validation is overly strict, rejecting simple ingredient entries

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011471` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Add / Edit Recipe |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 8:30 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded and the Add Recipe modal opens correctly
- All remaining mandatory fields have valid values ready to enter

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Click "ADD RECIPE"
3. Enter an ingredient such as "2 eggs" or "salt to taste" into "Ingredient 1" instead of the "Quantity,Unit,Description" format, then click "UPLOAD"

## Actual Result

The form rejects the entry with a format error, since the field strictly requires exactly 3 comma-separated values regardless of the ingredient type.

## Expected Result

The ingredient field will accept simpler entries such as "2 eggs" or "salt to taste" without requiring 3 comma-separated values for every ingredient.

## Post-conditions

- No recipe is created
- The form remains open with an error message and the user must reformat the ingredient input

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
