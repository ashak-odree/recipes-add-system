# QATC-1011450 — In the Bookmarks list recipe thumbnail images do not load

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011450` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Bookmarks |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 7:03 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded
- Several recipes with valid image URLs have been created
- Each of those recipes has been bookmarked

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Bookmark multiple recipes (e.g. "SDFGH", "DFGH", "SDFGHJ", "QA TEST")
3. Click "BOOKMARKS" and observe the thumbnails for each listed recipe

## Actual Result

Every recipe entry in the "BOOKMARKS" panel displays a blank circle with no thumbnail image rendered.

## Expected Result

The "BOOKMARKS" panel will display each recipe's thumbnail image next to its title.

## Post-conditions

- The BOOKMARKS panel remains functional but visually incomplete
- Recipes can only be distinguished by title

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
