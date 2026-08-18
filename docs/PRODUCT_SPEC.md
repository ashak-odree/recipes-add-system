# Product Specification — Forkify

> Source: the client-supplied product brief (`Forkify_Spec.docx`), reformatted for this repository. This is the reference document all expected results in the bug reports are validated against.

## Product overview

We live in the technology era, yet many people still rely on printed recipe books — impractical, and easy to lose along with every favourite recipe in them. **Forkify** solves that: an online recipe book that is always available, wherever the user goes.

## Functional requirements

| # | Requirement | Detail |
|---|---|---|
| FR-1 | **Add a recipe** | The user can create a recipe by specifying: title, source URL, image URL, publisher's name, preparation time, servings, and ingredients. |
| FR-2 | **Add more ingredients** | Six ingredient fields are provided by default. An **Add More** button reveals additional ingredient fields on demand. |
| FR-3 | **Edit a recipe** | Preparation time and servings can be adjusted directly from the recipe preview. Any other field is changed via the **Edit** button. |
| FR-4 | **Delete a recipe** | The user can permanently remove a recipe from the application. |
| FR-5 | **Bookmark a recipe** | Frequently-used recipes can be bookmarked for faster access. |
| FR-6 | **Search recipes** | The user can search by recipe title or by ingredient. |

## Application under test

| | |
|---|---|
| **URL** | https://forkify.qa-academy.eu/ |
| **Build** | Production |
| **Affects version** | 1.0 |
| **Component** | Forkify |

## Traceability

Several defects in this repository are direct specification violations rather than UX opinions — the requirement exists in the brief above but is absent from the build:

| Requirement | Violating defect |
|---|---|
| FR-2 — Add More button | [`QATC-1011418`](../bugs/QATC-1011418-add-more-button-for-additional-ingredients-is-missing-from-a.md) |
| FR-3 / FR-4 — Edit and Delete | [`QATC-1011431`](../bugs/QATC-1011431-no-edit-or-delete-option-available-for-a-created-recipe.md) |
| FR-6 — Search by title | [`QATC-1011400`](../bugs/QATC-1011400-recipe-search-returns-no-results-for-common-valid-queries.md), [`QATC-1011414`](../bugs/QATC-1011414-recipe-search-is-case-sensitive-and-fails-to-match-existing-.md), [`QATC-1011430`](../bugs/QATC-1011430-recipe-search-fails-when-the-query-contains-extra-whitespace.md) |

---

<sub>[⬅ Repository home](../README.md)</sub>
