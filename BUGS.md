# 🐞 Bug Index — Forkify (Recipes Add System)

Complete register of defects raised against the Forkify production build.

| | |
|---|---|
| **Total defects** | 27 |
| **Status** | All `Open` |
| **Priority** | All `Major` |
| **Application under test** | [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Test environment** | Windows 11 (64-bit) · Google Chrome 150.0.7871.101 |
| **Reported by** | Ashakuzzaman Odree |

Every report follows the same structure: **Preconditions → Steps to Reproduce → Actual Result → Expected Result → Post-conditions**. See [`docs/BUG_REPORT_TEMPLATE.md`](docs/BUG_REPORT_TEMPLATE.md).

---

## Defect distribution

| Impact area | Defects | Scope |
|---|:--:|---|
| [Add / Edit Recipe](#add-edit-recipe) | 9 | Validation and state-handling defects in the ADD RECIPE form |
| [Search](#search) | 6 | Query handling, matching and result-state defects in recipe search |
| [Media / Images](#media-images) | 2 | Recipe imagery failing to render across views |
| [Bookmarks](#bookmarks) | 2 | Defects in the BOOKMARKS panel |
| [Recipe Management](#recipe-management) | 1 | Missing lifecycle operations on created recipes |
| [Data & Accounts](#data--accounts) | 1 | Data persistence and account protection gaps |
| [UI / UX](#ui-ux) | 3 | Interaction feedback, labelling and copy defects |
| [General](#general) | 3 | Cross-cutting defects that do not belong to a single module |
| **Total** | **27** | |

---

## Add / Edit Recipe

_Validation and state-handling defects in the ADD RECIPE form_

| Key | Summary | Reported |
|---|---|---|
| [`QATC-1011486`](bugs/QATC-1011486-in-add-recipe-form-page-becomes-unresponsive-when-an-excessi.md) | In Add Recipe form Page becomes unresponsive when an excessively long quantity value is entered in the Ingredient field | 23/Jul/26 9:16 PM |
| [`QATC-1011485`](bugs/QATC-1011485-in-add-recipe-form-ingredient-quantity-accepts-0-without-val.md) | In ADD RECIPE form Ingredient quantity accepts "0" without validation, displaying unit with no numeric value | 23/Jul/26 9:09 PM |
| [`QATC-1011477`](bugs/QATC-1011477-close-x-button-in-add-recipe-modal-has-no-hover-state.md) | Close ("X") button in Add Recipe modal has no hover state | 23/Jul/26 8:51 PM |
| [`QATC-1011473`](bugs/QATC-1011473-in-add-recipe-form-no-maximum-limit-enforced-on-preparation-.md) | In ADD RECIPE form no maximum limit enforced on preparation time in Add Recipe form | 23/Jul/26 8:35 PM |
| [`QATC-1011471`](bugs/QATC-1011471-in-add-recipe-form-ingredient-format-validation-is-overly-st.md) | In ADD RECIPE form ingredient format validation is overly strict, rejecting simple ingredient entries | 23/Jul/26 8:30 PM |
| [`QATC-1011464`](bugs/QATC-1011464-in-add-recipe-recipe-was-successfully-uploaded-dialog-persis.md) | In  Add Recipe "Recipe was successfully uploaded" dialog persists and blocks Add Recipe form from reopening | 23/Jul/26 8:13 PM |
| [`QATC-1011451`](bugs/QATC-1011451-in-retry-add-recipe-wrong-ingredient-format-error-persists-a.md) | In retry Add Recipe "Wrong ingredient format" error persists and blocks Add Recipe form from reopening | 23/Jul/26 7:16 PM |
| [`QATC-1011434`](bugs/QATC-1011434-required-fields-in-add-recipe-form-are-not-marked-as-mandato.md) | Required fields in Add Recipe form are not marked as mandatory | 23/Jul/26 6:13 PM |
| [`QATC-1011418`](bugs/QATC-1011418-add-more-button-for-additional-ingredients-is-missing-from-a.md) | "Add More" button for additional ingredients is missing from Add Recipe form | 23/Jul/26 5:07 PM |

## Search

_Query handling, matching and result-state defects in recipe search_

| Key | Summary | Reported |
|---|---|---|
| [`QATC-1011448`](bugs/QATC-1011448-in-search-results-list-recipe-thumbnail-image-does-not-load.md) | In search results list recipe thumbnail image does not load | 23/Jul/26 7:00 PM |
| [`QATC-1011432`](bugs/QATC-1011432-whitespace-only-query-is-not-treated-as-an-empty-search.md) | Whitespace-only query is not treated as an empty search | 23/Jul/26 6:02 PM |
| [`QATC-1011430`](bugs/QATC-1011430-recipe-search-fails-when-the-query-contains-extra-whitespace.md) | Recipe search fails when the query contains extra whitespace | 23/Jul/26 5:53 PM |
| [`QATC-1011414`](bugs/QATC-1011414-recipe-search-is-case-sensitive-and-fails-to-match-existing-.md) | Recipe search is case-sensitive and fails to match existing recipe titles | 23/Jul/26 4:58 PM |
| [`QATC-1011404`](bugs/QATC-1011404-loading-spinner-persists-indefinitely-on-search-results-pane.md) | Loading spinner persists indefinitely on search results panel | 23/Jul/26 4:43 PM |
| [`QATC-1011400`](bugs/QATC-1011400-recipe-search-returns-no-results-for-common-valid-queries.md) | Recipe search returns no results for common valid queries | 23/Jul/26 4:23 PM |

## Media / Images

_Recipe imagery failing to render across views_

| Key | Summary | Reported |
|---|---|---|
| [`QATC-1011483`](bugs/QATC-1011483-in-add-recipe-form-image-url-field-accepts-invalid-values-wi.md) | In add recipe form Image URL field accepts invalid values without validation | 23/Jul/26 9:01 PM |
| [`QATC-1011447`](bugs/QATC-1011447-recipe-detail-view-recipe-image-does-not-load.md) | Recipe detail view recipe image does not load | 23/Jul/26 6:56 PM |

## Bookmarks

_Defects in the BOOKMARKS panel_

| Key | Summary | Reported |
|---|---|---|
| [`QATC-1011463`](bugs/QATC-1011463-all-recipes-and-bookmarks-are-permanently-lost-when-browser-.md) | All recipes and bookmarks are permanently lost when browser local storage is cleared | 23/Jul/26 8:04 PM |
| [`QATC-1011450`](bugs/QATC-1011450-in-the-bookmarks-list-recipe-thumbnail-images-do-not-load.md) | In the Bookmarks list recipe thumbnail images do not load | 23/Jul/26 7:03 PM |

## Recipe Management

_Missing lifecycle operations on created recipes_

| Key | Summary | Reported |
|---|---|---|
| [`QATC-1011431`](bugs/QATC-1011431-no-edit-or-delete-option-available-for-a-created-recipe.md) | No Edit or Delete option available for a created recipe | 23/Jul/26 5:58 PM |

## Data & Accounts

_Data persistence and account protection gaps_

| Key | Summary | Reported |
|---|---|---|
| [`QATC-1011409`](bugs/QATC-1011409-no-authentication-login-mechanism-to-protect-recipe-data.md) | No authentication/login mechanism to protect recipe data | 23/Jul/26 4:49 PM |

## UI / UX

_Interaction feedback, labelling and copy defects_

| Key | Summary | Reported |
|---|---|---|
| [`QATC-1011475`](bugs/QATC-1011475-no-loading-spinner-during-initial-app-load-resulting-in-a-bl.md) | No loading spinner during initial app load, resulting in a blank white screen | 23/Jul/26 8:46 PM |
| [`QATC-1011446`](bugs/QATC-1011446-in-recipe-detail-view-minutes-label-misspelled-as-miuntes-af.md) | In Recipe detail view "MINUTES" label misspelled as "MIUNTES" after adjusting servings | 23/Jul/26 6:51 PM |
| [`QATC-1011433`](bugs/QATC-1011433-logo-has-no-redirect-link-to-the-homepage.md) | Logo has no redirect link to the homepage | 23/Jul/26 6:08 PM |

## General

_Cross-cutting defects that do not belong to a single module_

| Key | Summary | Reported |
|---|---|---|
| [`QATC-1011481`](bugs/QATC-1011481-in-recipe-detail-s-view-directions-button-opens-invalid-brok.md) | In recipe detail's view "DIRECTIONS" button opens invalid/broken URL without validation | 23/Jul/26 8:56 PM |
| [`QATC-1011465`](bugs/QATC-1011465-duplicate-recipe-titles-allowed-without-any-warning-or-uniqu.md) | Duplicate recipe titles allowed without any warning or uniqueness check | 23/Jul/26 8:16 PM |
| [`QATC-1011443`](bugs/QATC-1011443-no-list-or-history-view-of-all-created-recipes.md) | No list or history view of all created recipes | 23/Jul/26 6:44 PM |

---

<sub>[⬅ Repository home](README.md) · [Test summary report](docs/TEST_SUMMARY_REPORT.md)</sub>