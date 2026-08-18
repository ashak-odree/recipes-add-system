# QATC-1011431 — No Edit or Delete option available for a created recipe

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011431` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Recipe Management |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 5:58 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS**: Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded
- A recipe has been created through the ADD RECIPE form

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Add a new recipe titled "QA TEST" using the "ADD RECIPE" form
3. Open the created "QA TEST" recipe and look for options to edit or delete it

## Actual Result

No Edit or Delete button is present anywhere on the recipe detail view for the created "QA TEST" recipe.

## Expected Result

Edit and Delete buttons will be present on the recipe detail view, allowing the created recipe to be changed or removed, per the application specification.

## Post-conditions

- The created recipe cannot be modified or removed through the UI
- Incorrect recipe data remains in the application permanently

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
