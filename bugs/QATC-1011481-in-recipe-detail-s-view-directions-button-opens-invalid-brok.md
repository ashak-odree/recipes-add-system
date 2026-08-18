# QATC-1011481 — In recipe detail's view "DIRECTIONS" button opens invalid/broken URL without validation

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011481` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | General |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 8:56 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded and the Add Recipe modal opens correctly
- All remaining mandatory fields have valid values ready to enter

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Click "ADD RECIPE" and enter "abc" into the "URL" field, then complete the remaining fields and click "UPLOAD"
3. Open the created recipe and click the "DIRECTIONS" button

## Actual Result

The "DIRECTIONS" button opens "forkify.qa-academy.eu/abc" in a new tab, which returns a "Not Found" 404 error page.

## Expected Result

The URL field will validate that the entered value is a properly formatted URL, or the "DIRECTIONS" button will not open an invalid link.

## Post-conditions

- A recipe with an invalid source URL is stored
- The DIRECTIONS button opens a 404 page in a new tab on every subsequent visit to the recipe

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
