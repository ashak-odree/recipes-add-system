# QATC-1011475 — No loading spinner during initial app load, resulting in a blank white screen

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011475` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | UI / UX |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 8:46 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Browser cache is cleared so JS bundles are fetched from the network
- DevTools is available and network throttling can be applied
- Network panel is set to 'Slow 3G'

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Open DevTools → Network panel and set throttling to "Slow 3G"
3. Reload the page and observe the screen while JS bundles are loading

## Actual Result

The screen remains blank and white for several seconds while the JS bundles load, with no loading spinner or indicator displayed.
> 📎 Attachment referenced in original ticket: `screen-capture (5).mp4`

## Expected Result

A loading spinner or indicator will display while the JS bundles load, rather than leaving the screen blank.

## Post-conditions

- The application renders normally once the bundles finish downloading
- No data is lost; the impact is limited to the perceived load experience

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
