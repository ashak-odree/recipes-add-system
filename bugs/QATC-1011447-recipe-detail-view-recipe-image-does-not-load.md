# QATC-1011447 — Recipe detail view recipe image does not load

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011447` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Media / Images |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 6:56 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded
- A recipe has been created with a valid, reachable image URL

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Open a created recipe (e.g. "QA TEST")
3. Observe the image banner area at the top of the recipe detail view

## Actual Result

The image banner displays only a blank gradient background with the alt text "qa test" visible in the top-left corner, with no actual recipe image rendered.

## Expected Result

The recipe detail view will display the recipe image provided when the recipe was created.

## Post-conditions

- The recipe content is still readable but the image banner remains empty
- Only the alt text is exposed to the user

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
