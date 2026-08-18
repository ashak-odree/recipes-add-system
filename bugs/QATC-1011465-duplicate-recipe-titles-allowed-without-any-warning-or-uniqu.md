# QATC-1011465 — Duplicate recipe titles allowed without any warning or uniqueness check

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011465` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | General |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 8:16 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded
- No recipe titled "QA" exists at the start of the test

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Add a recipe titled "QA" using "ADD RECIPE"
3. Add a second recipe titled "QA" again using "ADD RECIPE"

## Actual Result

Both recipes titled "QA" are created and listed side by side in the BOOKMARKS panel with no uniqueness check or warning about the duplicate title.

## Expected Result

The application will warn about or prevent creating a recipe with a title that already exists.

## Post-conditions

- Two indistinguishable recipes with identical titles exist in the BOOKMARKS panel
- The user has no way to tell the entries apart from the list view

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
