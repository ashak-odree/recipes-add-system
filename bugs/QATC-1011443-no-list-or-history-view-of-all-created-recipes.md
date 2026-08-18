# QATC-1011443 — No list or history view of all created recipes

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011443` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | General |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 6:44 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded
- At least one recipe has been created and deliberately not bookmarked

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Add a recipe (e.g. "QA TEST") without bookmarking it
3. Look for a button or section showing the total list of all created recipes

## Actual Result

The "BOOKMARKS" button only displays recipes that have been explicitly bookmarked, and no other button or section exists to view the total list of all created recipes.

## Expected Result

A button or section will be available to view the total list of all created recipes, independent of whether they have been bookmarked.

## Post-conditions

- The created recipe is unreachable through the UI unless the exact title is searched again
- The user has no overview of everything they have created

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
