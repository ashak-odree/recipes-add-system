# QATC-1011477 — Close ("X") button in Add Recipe modal has no hover state

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011477` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Add / Edit Recipe |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 8:51 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded
- A pointing device (mouse or trackpad) capable of producing hover events is in use

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Click "ADD RECIPE" to open the modal
3. Hover the cursor over the "X" close button in the top-right corner

## Actual Result

The "X" close button displays no visual change, such as a color or background, when hovered.

## Expected Result

The "X" close button will display a hover state, such as a color or background change, to indicate it is interactive.

## Post-conditions

- No application state changes; the defect is cosmetic
- The modal still closes correctly when the button is clicked

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
