# Severity & Priority Conventions

## Definitions

**Severity** describes the technical impact of the defect on the application.
**Priority** describes the business urgency of fixing it.

They are set independently — a cosmetic typo on a landing page can be low severity and high priority.

## Severity scale

| Level | Definition | Example from this project |
|---|---|---|
| ⛔ **Blocker** | Core functionality is unusable; no workaround exists | Search returning nothing for every valid query |
| 🔴 **Critical** | Major function fails or data is lost; workaround is painful | All recipes and bookmarks lost when local storage is cleared |
| 🟠 **Major** | A function behaves incorrectly or a requirement is not implemented; a workaround exists | ADD RECIPE blocked by a persistent dialog until page reload |
| 🟡 **Minor** | Behaviour is imperfect but the function completes | Missing hover state on the modal close button |
| ⚪ **Trivial** | Cosmetic only, no functional impact | Text alignment or spacing inconsistency |

## Priority scale

| Level | Definition | Expected action |
|---|---|---|
| **Highest** | Blocks release or testing | Fix immediately |
| **High** | Significant user impact | Fix in the current sprint |
| **Major / Medium** | Should be fixed before release | Schedule in the current release |
| **Low** | Cosmetic or edge case | Fix when capacity allows |
| **Lowest** | Nice to have | Backlog |

## Applied in this repository

All 27 defects were raised at **Major** priority in JIRA, which is preserved verbatim in each report so the mirror matches the source of truth.

Severity, however, varies meaningfully across the register, and the **Post-conditions** section of each report is the fastest way to judge it during triage:

| Post-condition signal | Suggested severity |
|---|---|
| Data lost with no recovery path | Critical |
| Feature blocked until page reload | Major |
| Invalid data persisted to storage | Major |
| "No application state changes; cosmetic" | Minor |

## Defect lifecycle

```
New → Open → In Progress → Fixed → Ready for Retest → Verified → Closed
                  ↓                        ↓
              Rejected / Duplicate     Reopened
```

All defects in this repository are currently at **Open**.

---

<sub>[⬅ Repository home](../README.md)</sub>
