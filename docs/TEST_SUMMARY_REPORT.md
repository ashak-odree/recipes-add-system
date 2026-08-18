# Test Summary Report — Forkify (Recipes Add System)

| | |
|---|---|
| **Application** | Forkify — https://forkify.qa-academy.eu/ |
| **Build under test** | Production, v1.0 |
| **Test type** | Manual functional, specification-based and exploratory |
| **Environment** | Windows 11 (64-bit) · Google Chrome 150.0.7871.101 |
| **Tester** | Ashakuzzaman Odree |
| **Test period** | 23 July 2026 |
| **Defects raised** | 27 |
| **Defect tracker** | JIRA — project `QATC` |

---

## 1. Result at a glance

**27 defects** were raised, all currently **Open** and all at **Major** priority. Four of the six functional requirements in the product specification are affected, and three are not implemented in the build at all.

| Impact area | Defects |
|---|:--:|
| Add / Edit Recipe | 9 |
| Search | 6 |
| UI / UX | 3 |
| General | 3 |
| Media / Images | 2 |
| Bookmarks | 2 |
| Recipe Management | 1 |
| Data & Accounts | 1 |
| **Total** | **27** |

## 2. Requirements coverage

| Req. | Requirement | Status | Evidence |
|---|---|---|---|
| FR-1 | Add a recipe | ⚠️ Implemented, unvalidated | Accepts invalid URLs, zero and oversized quantities, unbounded prep time |
| FR-2 | Add More ingredients button | ❌ Not implemented | `QATC-1011418` |
| FR-3 | Edit a recipe | ❌ Not implemented | `QATC-1011431` |
| FR-4 | Delete a recipe | ❌ Not implemented | `QATC-1011431` |
| FR-5 | Bookmark a recipe | ⚠️ Works, renders incorrectly | `QATC-1011450` |
| FR-6 | Search by title or ingredient | ❌ Effectively unusable | `QATC-1011400`, `QATC-1011414`, `QATC-1011430`, `QATC-1011432`, `QATC-1011404` |

## 3. Key findings

### 3.1 Search is the highest-impact area

The search feature fails on standard queries such as "pizza" and "pasta" despite the site advertising a database of over a million recipes. Where results do exist, they are only returned for an exactly-cased, exactly-trimmed query — an uppercase query or a single stray space returns "no recipes found". Submitting an empty query leaves the results panel spinning indefinitely rather than reporting the empty input. Taken together, a new user is very unlikely to retrieve any result at all.

### 3.2 Three specified features are missing from the build

**Edit**, **Delete** and the **Add More** ingredients button are described in the product specification but do not exist anywhere in the interface. A recipe, once created, cannot be corrected or removed, and cannot contain more than six ingredients.

### 3.3 The Add Recipe form performs almost no validation

The form accepts `abc` as an image URL and as a source URL, `0` as an ingredient quantity, and `999999` as a preparation time — roughly two years. A quantity of 30 or more digits freezes the browser tab entirely, forcing a reload and losing all entered data. Conversely, the ingredient field is *over*-restrictive in one respect: it demands exactly three comma-separated values, rejecting natural entries such as `2 eggs` or `salt to taste`.

### 3.4 Modal state is not reset between attempts

After either a successful upload or an ingredient-format error, the resulting dialog reappears on every subsequent click of **ADD RECIPE**, blocking the form for the remainder of the session. A full page reload is the only recovery. These two defects effectively limit a session to one recipe.

### 3.5 No data protection

There is no authentication anywhere in the application, and all recipes and bookmarks live in browser local storage. Clearing storage — or simply moving to another browser — destroys everything permanently, with no export or restore path.

### 3.6 Imagery does not render anywhere

Recipe images fail to load in the detail view, the search results list and the bookmarks panel alike, leaving blank circles and empty banners across the application even when a valid image URL was supplied.

## 4. Recommendation

**The build is not recommended for release in its current state.**

Suggested order of remediation:

1. **Search** — restore result matching, then normalise case and whitespace, and handle the empty-query state (`QATC-1011400`, `-1011414`, `-1011430`, `-1011432`, `-1011404`)
2. **Modal state reset** — unblock the Add Recipe form after success and after error (`QATC-1011464`, `-1011451`)
3. **Input validation** — bound the quantity and prep-time fields, validate URLs, and stop the long-input freeze (`QATC-1011486`, `-1011485`, `-1011483`, `-1011481`, `-1011473`)
4. **Missing specified features** — implement Edit, Delete and Add More (`QATC-1011431`, `-1011418`)
5. **Data persistence** — move recipes off local storage and introduce accounts (`QATC-1011463`, `-1011409`)
6. **Imagery and UI polish** — image rendering, loading indicators, hover states, mandatory-field markers, the `MIUNTES` typo

## 5. Full register

The complete, categorised list of defects with links to every report is in [`BUGS.md`](../BUGS.md).

---

<sub>[⬅ Repository home](../README.md)</sub>
