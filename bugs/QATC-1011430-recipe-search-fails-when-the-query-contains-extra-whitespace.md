# QATC-1011430 — Recipe search fails when the query contains extra whitespace

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011430` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Search |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 5:53 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded
- A recipe titled "qa test" already exists in the application

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Enter "qa test" with an extra leading or trailing whitespace character in the search field
3. Submit the search

## Actual Result

The results panel displays "No recipes found for your query! Please try again ;)" even though a recipe titled "qa test" exists in the application.

## Expected Result

The search will trim leading and trailing whitespace from the query and return the matching recipe.

## Post-conditions

- No results are returned even though a matching recipe exists
- The user is left believing the recipe was never saved

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
