# QATC-1011409 — No authentication/login mechanism to protect recipe data

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011409` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Data & Accounts |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 4:49 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS**: Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded in a clean browser session
- No prior recipes or bookmarks exist for the site

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Add a new recipe or bookmark an existing recipe
3. Close the browser tab or clear the browser session, then reopen the site

## Actual Result

No sign-in or login system exists anywhere in the application, so added and bookmarked recipes are tied only to the current browser session with no account-based protection.

## Expected Result

An authentication mechanism will exist so that recipes and bookmarks persist under a protected account rather than being lost with the browser session.

## Post-conditions

- All user data remains bound to the current browser and session
- Recipes and bookmarks are not protected by, or portable between, user accounts

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
