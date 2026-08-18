# QATC-1011414 — Recipe search is case-sensitive and fails to match existing recipe titles

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011414` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Search |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 4:58 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded
- A recipe has been saved under the lowercase title "qa test"

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Search for "QA TEST" in uppercase, for a recipe already saved under that title
3. Repeat the same search using lowercase "qa test"

## Actual Result

Searching "QA TEST" in uppercase displays "No recipes found for your query! Please try again ;)", while searching "qa test" in lowercase returns the matching recipe.
> 📎 Attachment referenced in original ticket: `screen-capture (1).mp4`

## Expected Result

The search will return the matching recipe regardless of the letter case used in the query.

## Post-conditions

- The recipe is not discoverable through an uppercase query
- The user is left believing the recipe was never saved

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
