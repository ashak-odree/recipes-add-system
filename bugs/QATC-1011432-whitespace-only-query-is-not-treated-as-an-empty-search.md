# QATC-1011432 — Whitespace-only query is not treated as an empty search

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011432` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Search |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 6:02 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded
- The search field is empty at the start of the test

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Enter three space characters in the search field
3. Submit the search

## Actual Result

The results panel displays "No recipes found for your query! Please try again ;)".

## Expected Result

Whitespace-only input will be treated as an empty search and retain or return to the initial empty-search state.

## Post-conditions

- A misleading 'no recipes found' state is shown instead of the initial empty-search state
- The results panel must be reset by submitting a valid query

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
