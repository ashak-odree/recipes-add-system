# QATC-1011463 — All recipes and bookmarks are permanently lost when browser local storage is cleared

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011463` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Bookmarks |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 8:04 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS**: Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded
- At least one recipe has been created and bookmarked
- DevTools access to Application → Local Storage is available

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Create one or more recipes and bookmark them
3. Open DevTools → Application → Local Storage, and delete all stored entries for the site

## Actual Result

All previously created recipes and bookmarks are permanently lost, with no way to restore the data.
> 📎 Attachment referenced in original ticket: `screen-capture (4).mp4`

## Expected Result

Recipe and bookmark data will be preserved through a persistent storage method such as a backend/account-based system, rather than being fully dependent on local storage that can be cleared.

## Post-conditions

- All created recipes and bookmarks are permanently lost
- No recovery, export or restore path exists in the application

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
