# Test Plan — Forkify (Recipes Add System)

## 1. Objective

Verify that the Forkify production build satisfies the functional requirements defined in [`PRODUCT_SPEC.md`](PRODUCT_SPEC.md), and identify defects in validation, data persistence, search behaviour and user interface feedback before release.

## 2. Scope

### In scope

| Module | Coverage |
|---|---|
| Add Recipe form | Field-level validation, boundary values, ingredient format, modal state handling, upload flow |
| Recipe detail view | Rendering of stored data, servings and prep-time adjustment, DIRECTIONS link, imagery |
| Search | Title and ingredient queries, case sensitivity, whitespace handling, empty-query behaviour, result states |
| Bookmarks | Adding, listing and rendering of bookmarked recipes |
| Data persistence | Local storage behaviour, data survival across sessions |
| UI / UX | Interaction affordances, loading indicators, labelling, copy accuracy |

### Out of scope

- Backend/API load and performance testing
- Cross-browser testing beyond Google Chrome
- Mobile and responsive layout testing
- Accessibility conformance auditing (WCAG)
- Security penetration testing

## 3. Test approach

| Technique | Applied to |
|---|---|
| **Specification-based testing** | Each functional requirement in the product brief is checked against the build |
| **Exploratory testing** | Session-based exploration of the Add Recipe flow and search |
| **Boundary value analysis** | Preparation time, ingredient quantity, input field lengths |
| **Equivalence partitioning** | Valid / invalid / empty input classes for URL, quantity and search fields |
| **Negative testing** | Invalid URLs, zero and oversized quantities, whitespace-only and malformed queries |
| **UI / usability review** | Hover states, loading feedback, mandatory-field indicators, copy accuracy |

## 4. Test environment

| Item | Value |
|---|---|
| Operating system | Windows 11 (64-bit) |
| Browser | Google Chrome 150.0.7871.101 |
| Application URL | https://forkify.qa-academy.eu/ |
| Build / version | Production, v1.0 |
| Tooling | Chrome DevTools (Network throttling, Application → Local Storage), screen capture |

## 5. Entry criteria

- The production build is deployed and reachable at the application URL
- The product specification is available and approved
- The test environment is configured as described above

## 6. Exit criteria

- All planned test scenarios have been executed
- Every observed defect is logged with reproducible steps
- No new **Blocker** or **Critical** defect remains untriaged

## 7. Defect management

Defects are raised in JIRA (project `QATC`), then exported and mirrored into this repository as individual Markdown reports. The lifecycle, severity and priority conventions used are documented in [`SEVERITY_PRIORITY_MATRIX.md`](SEVERITY_PRIORITY_MATRIX.md), and the report structure in [`BUG_REPORT_TEMPLATE.md`](BUG_REPORT_TEMPLATE.md).

## 8. Risks and assumptions

| Risk | Impact | Mitigation |
|---|---|---|
| No authentication in the build | User data cannot be isolated per tester | Each test session starts from a cleared local storage state |
| Data stored only in local storage | Test data is lost between sessions | Preconditions in each report state the data setup required |
| Single-browser coverage | Browser-specific defects may be missed | Environment is recorded on every report for reproducibility |

---

<sub>[⬅ Repository home](../README.md)</sub>
