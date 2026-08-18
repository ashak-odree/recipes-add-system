# QATC-1011400 — Recipe search returns no results for common valid queries

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011400` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Search |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 4:23 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS**: Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded
- Network connectivity is available and the recipe search endpoint is reachable

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Enter "pizza" in the recipe search field and submit the search
3. Repeat the search using "pasta"

## Actual Result

The results panel displays "No recipes found for your query! Please try again ;)" for both "pizza" and "pasta" search terms.

## Expected Result

The search will return matching recipe results for common recipe-title queries, consistent with the site's stated database of over 1,000,000 recipes.

## Post-conditions

- No results are displayed for standard recipe queries
- The core search feature is effectively unusable for new users

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
