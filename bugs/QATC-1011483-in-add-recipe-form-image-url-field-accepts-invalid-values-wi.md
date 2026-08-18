# QATC-1011483 — In add recipe form Image URL field accepts invalid values without validation

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `QATC-1011483` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | Media / Images |
| **Reproducibility** | Always (100%) |
| **Reported On** | 23/Jul/26 9:01 PM |
| **Reported By** | Ashakuzzaman Odree |
| **Application** | Forkify — [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Environment** | **OS:** Windows 11 (64-bit)  Google Chrome (150.0.7871.101) |

## Preconditions

- Application is loaded and the Add Recipe modal opens correctly
- All remaining mandatory fields have valid values ready to enter

## Steps to Reproduce

1. Go to [https://forkify.qa-academy.eu/](https://forkify.qa-academy.eu/)
2. Click "ADD RECIPE" and enter "abc" into the "Image URL" field, then complete the remaining fields and click "UPLOAD"
3. Observe whether the recipe is created and how the image displays

## Actual Result

The recipe is created successfully despite "abc" being an invalid image URL, with no validation error shown for the field.

## Expected Result

The Image URL field will validate that the entered value is a properly formatted URL and reject invalid entries such as "abc".

## Post-conditions

- A recipe with a broken image reference is stored
- The recipe detail, search results and bookmarks views all render without a usable image

---

<sub>[⬅ Bug index](../BUGS.md) · [Test summary report](../docs/TEST_SUMMARY_REPORT.md) · [Repository home](../README.md)</sub>
