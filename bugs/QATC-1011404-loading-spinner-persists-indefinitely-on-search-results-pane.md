# QATC-1011404 — Loading spinner persists indefinitely on search results panel

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011404` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Search |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 4:43 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded
- The search field is empty at the start of the test

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Click the "SEARCH" button without entering a search term
3. Observe the results panel on the left side of the page

## Actual Result

The results panel displays a continuously spinning loading indicator that does not resolve.
> 📎 Attachment referenced in original ticket: `screen-capture.mp4`

## Expected Result

The results panel will display a message indicating the search field is empty instead of spinning indefinitely.

## Post-conditions

- The results panel remains stuck in a loading state
- A valid search or a page reload is required to recover

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
