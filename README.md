# 🍴 Recipes Add System — QA Test Documentation

Manual QA deliverable for **[Forkify](https://forkify.qa-academy.eu/)**, a web application for adding, searching, bookmarking and managing recipes.

<p>
<img src="https://img.shields.io/badge/defects-27-orange" alt="27 defects">
<img src="https://img.shields.io/badge/status-all%20open-blue" alt="All open">
<img src="https://img.shields.io/badge/priority-major-orange" alt="Major priority">
<img src="https://img.shields.io/badge/tracker-JIRA%20QATC-0052CC" alt="JIRA QATC">
<img src="https://img.shields.io/badge/test%20type-manual%20functional-informational" alt="Manual functional">
</p>

> **This repository contains QA documentation, not application source code.** It is the complete testing record for the Forkify production build: the test plan it was tested under, the specification it was tested against, 27 individual defect reports, a summary report with findings and a remediation order, and the raw JIRA exports everything traces back to.

---

## 📌 At a glance

| | |
|---|---|
| **Application under test** | [forkify.qa-academy.eu](https://forkify.qa-academy.eu/) |
| **Build** | Production, v1.0 |
| **Test approach** | Specification-based · Exploratory · Boundary value analysis · Negative testing |
| **Environment** | Windows 11 (64-bit) · Google Chrome 150.0.7871.101 |
| **Defects raised** | **27** — all `Open`, all `Major` |
| **Defect tracker** | JIRA, project `QATC` |
| **Tester** | Ashakuzzaman Odree |
| **Verdict** | ❌ **Not recommended for release** — see the [Test Summary Report](docs/TEST_SUMMARY_REPORT.md) |

---

## 📂 Repository structure

```
recipes-add-system/
├── README.md                      ← you are here
├── BUGS.md                        ← full defect index, grouped by impact area
├── bugs/                          ← 27 individual defect reports (one file each)
├── docs/
│   ├── PRODUCT_SPEC.md            ← the specification the build was tested against
│   ├── TEST_PLAN.md               ← scope, approach, environment, entry/exit criteria
│   ├── TEST_SUMMARY_REPORT.md     ← findings, requirements coverage, recommendation
│   ├── BUG_REPORT_TEMPLATE.md     ← report structure and writing guidance
│   └── SEVERITY_PRIORITY_MATRIX.md← severity vs. priority conventions, defect lifecycle
├── exports/                       ← original JIRA HTML/Word exports + client spec
└── .github/ISSUE_TEMPLATE/        ← GitHub bug report template matching the same format
```

### Where to start

| If you want to… | Open |
|---|---|
| See the findings and the release recommendation | [**Test Summary Report**](docs/TEST_SUMMARY_REPORT.md) |
| Browse every defect by area | [**BUGS.md**](BUGS.md) |
| Understand how testing was scoped and run | [**Test Plan**](docs/TEST_PLAN.md) |
| Check what the app was *supposed* to do | [**Product Spec**](docs/PRODUCT_SPEC.md) |
| Write a report in the same format | [**Bug Report Template**](docs/BUG_REPORT_TEMPLATE.md) |
| Trace a report back to its source | [**exports/**](exports/) |

---

## 🐞 Defect summary

27 defects were identified across eight impact areas. Full breakdown and links in [`BUGS.md`](BUGS.md).

| Impact area | Defects | Scope |
|---|:--:|---|
| **Add / Edit Recipe** | 9 | Validation and modal state handling in the ADD RECIPE form |
| **Search** | 6 | Query matching, case sensitivity, whitespace, empty-query states |
| **UI / UX** | 3 | Loading feedback, hover states, mandatory-field markers, copy |
| **General** | 3 | Broken links, duplicate titles, missing recipe history |
| **Media / Images** | 2 | Recipe imagery not rendering |
| **Bookmarks** | 2 | Bookmarks panel rendering |
| **Recipe Management** | 1 | Missing Edit / Delete lifecycle operations |
| **Data & Accounts** | 1 | No authentication, no durable persistence |
| **Total** | **27** | |

### Requirements coverage

Three of the six specified requirements are **not implemented at all** in the build:

| Req. | Requirement | Status |
|---|---|:--:|
| FR-1 | Add a recipe | ⚠️ Implemented, unvalidated |
| FR-2 | "Add More" ingredients button | ❌ Missing |
| FR-3 | Edit a recipe | ❌ Missing |
| FR-4 | Delete a recipe | ❌ Missing |
| FR-5 | Bookmark a recipe | ⚠️ Works, renders incorrectly |
| FR-6 | Search by title or ingredient | ❌ Effectively unusable |

### Highest-impact findings

1. **Search returns nothing for common queries** — "pizza" and "pasta" both return no results, and where a match does exist it is only found by an exactly-cased, exactly-trimmed query.
2. **A session is limited to one recipe** — after a successful upload *or* a format error, the resulting dialog reappears on every subsequent click of ADD RECIPE, blocking the form until a page reload.
3. **Edit, Delete and Add More do not exist** — a recipe cannot be corrected, removed, or given more than six ingredients.
4. **No validation on the Add Recipe form** — `abc` is accepted as a URL, `0` as a quantity, `999999` minutes as a prep time; a 30-digit quantity freezes the browser tab outright.
5. **No data protection** — no authentication anywhere, and everything lives in local storage; clearing it destroys all recipes and bookmarks permanently.

---

## 📋 Report format

Every report in [`bugs/`](bugs/) follows the same six-part structure, so any defect can be picked up and reproduced by a second tester without asking questions:

| Section | Purpose |
|---|---|
| **Issue Details** | Key, type, status, priority, impact area, reproducibility, environment |
| **Preconditions** | The exact state the application and test data must be in *before* step 1 |
| **Steps to Reproduce** | Numbered, minimal, deterministic — always starting from the application URL |
| **Actual Result** | Observable behaviour only, with on-screen messages quoted verbatim |
| **Expected Result** | The correct behaviour, tied to the specification or an accepted standard |
| **Post-conditions** | The state left behind — data written, session blocked, or cosmetic only |

The **Preconditions** and **Post-conditions** sections are additions to the original JIRA tickets. They are what make each report independently reproducible and let a triager judge real severity at a glance: *"all recipes permanently lost, no recovery path"* and *"cosmetic only, no state change"* are the same `Major` priority in the tracker, but they are not the same defect.

**Example** — [`QATC-1011464`](bugs/QATC-1011464-in-add-recipe-recipe-was-successfully-uploaded-dialog-persis.md), the persistent success dialog that blocks the Add Recipe form.

---

## 🔄 From JIRA to this repository

All 27 defects were originally raised in JIRA (project `QATC`) and exported on 13 August 2026. Converting them here involved:

- Reducing the 136-column JIRA field set to the fields that carry meaning for a reader
- Translating JIRA wiki markup to Markdown — bold, numbered steps, links, attachment references
- Splitting the single free-text description into discrete Steps / Actual / Expected sections
- Authoring **Preconditions** and **Post-conditions** for each defect
- Grouping defects into impact areas for navigation

Issue keys such as `QATC-1011486` are preserved on every report, so each one cross-references directly to its original ticket. The untouched source exports are in [`exports/`](exports/) — see [`exports/README.md`](exports/README.md) for the full derivation notes.

---

## 📄 License & attribution

QA documentation published for portfolio and reference purposes. Forkify is a third-party application under test; no license over it is claimed or implied.

---

<sub>Prepared by **Ashakuzzaman Odree** · Manual QA · August 2026</sub>
