# QATC-1011464 — In  Add Recipe "Recipe was successfully uploaded" dialog persists and blocks Add Recipe form from reopening

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011464` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Add / Edit Recipe |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 8:13 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded and the Add Recipe modal opens correctly
- No recipe has been uploaded yet in the current browser session

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Create a recipe successfully using "ADD RECIPE"
3. Click "ADD RECIPE" again to create a new recipe

## Actual Result

The "Recipe was successfully uploaded :)" dialog reappears and remains on screen, preventing a new recipe form from being used regardless of how many times "ADD RECIPE" is clicked.

## Expected Result

Clicking "ADD RECIPE" again will open a fresh, empty Add Recipe form, without the prior success message blocking it.

## Post-conditions

- The Add Recipe feature is unusable for the remainder of the session
- A full page reload is required to recover

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
