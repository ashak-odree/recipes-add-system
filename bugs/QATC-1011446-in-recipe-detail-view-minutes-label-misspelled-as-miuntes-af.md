# QATC-1011446 — In Recipe detail view "MINUTES" label misspelled as "MIUNTES" after adjusting servings

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011446` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | UI / UX |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 6:51 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded
- A recipe is open in the recipe detail view

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Open a recipe (e.g. "QA TEST")
3. Click the "+" or "-" button next to "SERVINGS" and observe the preparation time label

## Actual Result

The preparation time label displays "10 MIUNTES" with the word "MINUTES" misspelled.
> 📎 Attachment referenced in original ticket: `screen-capture (2).mp4`

## Expected Result

The preparation time label will display "MINUTES" spelled correctly.

## Post-conditions

- No application state changes; the defect is cosmetic
- The misspelling persists for every servings adjustment

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
