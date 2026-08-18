# Bug Report Template

Every defect in [`bugs/`](../bugs/) follows this structure. Copy this file as the starting point for a new report.

---

```markdown
# <ISSUE-KEY> — <One-line summary: what is wrong, where>

## Issue Details

| Field | Value |
|---|---|
| **Issue Key** | `<ISSUE-KEY>` |
| **Issue Type** | Bug |
| **Status** | Open |
| **Priority** | 🟠 Major |
| **Impact Area** | <Module> |
| **Reproducibility** | Always (100%) |
| **Reported On** | <DD/Mon/YY HH:MM> |
| **Reported By** | <Name> |
| **Application** | Forkify — https://forkify.qa-academy.eu/ |
| **Environment** | **OS:** <OS> · <Browser and version> |

## Preconditions

- <State the application must be in before step 1>
- <Test data that must already exist>

## Steps to Reproduce

1. <Action>
2. <Action>
3. <Observation point>

## Actual Result

<What the application actually does — observable, factual, no interpretation.>

## Expected Result

<What the application should do, and why — reference the specification where applicable.>

## Post-conditions

- <State the application is left in>
- <Data or recovery impact>
```

---

## Writing guidance

| Section | Rules |
|---|---|
| **Summary** | One line. State the defect and its location, not the fix. Avoid "doesn't work". |
| **Preconditions** | Everything a second tester needs *before* step 1 — required test data, cleared storage, open DevTools. If a report cannot be reproduced from a clean state, the preconditions are incomplete. |
| **Steps** | Numbered, minimal, and deterministic. Remove any step that is not required to trigger the defect. Always start from the application URL. |
| **Actual Result** | Observable behaviour only. Quote on-screen messages verbatim. No speculation about the cause. |
| **Expected Result** | Phrase as the correct behaviour, and tie it to the specification or an accepted validation/UX standard. |
| **Post-conditions** | The state left behind: data written, session blocked, reload required, or "cosmetic only, no state change". This is what tells a triager how urgent the defect really is. |
| **Evidence** | Reference screenshots or screen recordings inline where they clarify the defect. |

---

<sub>[⬅ Repository home](../README.md)</sub>
