# QATC-1011451 — In retry Add Recipe "Wrong ingredient format" error persists and blocks Add Recipe form from reopening

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011451` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Add / Edit Recipe |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 7:16 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded and the Add Recipe modal opens correctly
- No upload has been attempted yet in the current browser session

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Click "ADD RECIPE" and enter an ingredient in an incorrect format, then click "UPLOAD"
3. Click "ADD RECIPE" again to create a new recipe

## Actual Result

The "Wrong ingredient format! Please use the correct format :)" message reappears immediately, preventing the Add Recipe form from being used again.

## Expected Result

Clicking "ADD RECIPE" again will open a fresh Add Recipe form, without the prior error message blocking it.

## Post-conditions

- The Add Recipe feature is blocked for the remainder of the session
- A full page reload is required to recover

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
