# QATC-1011448 — In search results list recipe thumbnail image does not load

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011448` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Search |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 7:00 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS**: Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded
- A recipe with a valid image URL exists and matches the search query

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Search for a term matching the "QA TEST" recipe
3. Observe the recipe thumbnail in the search results list panel on the left

## Actual Result

The "QA TEST" entry in the search results list panel displays a blank circle with no thumbnail image rendered.

## Expected Result

The search results list panel will display the recipe's thumbnail image for the "QA TEST" entry.

## Post-conditions

- The search results panel remains functional but renders without a thumbnail
- Recipes can only be distinguished by title

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
