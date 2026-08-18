# QATC-1011486 — In Add Recipe form Page becomes unresponsive when an excessively long quantity value is entered in the Ingredient field

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011486` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Add / Edit Recipe |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 9:16 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS**: Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded at https://forkify.qa-academy.eu/ with no console errors blocking render
- No modal or notification dialog is currently open
- Tester is able to reopen the tab if the browser process hangs

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Click "ADD RECIPE" and enter an excessively long numeric quantity value (e.g. a string of 30+ digits) as the quantity in "Ingredient 1"
3. Observe the page state after entering the value

## Actual Result

The browser displays a "Page Unresponsive" dialog with the options to "Wait" or "Exit page", indicating the page has frozen.

## Expected Result

The Ingredient field will enforce a reasonable maximum length or numeric limit on the quantity value and reject excessively long input without freezing the page.

## Post-conditions

- The tab becomes unresponsive and must be reloaded or force-closed
- All data entered in the Add Recipe form is lost
- No recipe is created

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
