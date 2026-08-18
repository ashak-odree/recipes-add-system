# Source Exports

Original, unmodified source files. Every Markdown report in [`../bugs/`](../bugs/) is derived from these — they are kept in the repository so any report can be traced back to its source of truth.

| File | Format | Contents |
|---|---|---|
| `jira-export-2026-08-13.html` | HTML (JIRA "Export → HTML (All fields)") | All 27 defects with the full JIRA field set — the authoritative export |
| `jira-export-2026-08-13.doc` | Word-compatible HTML (JIRA "Export → Word") | The same 27 defects, formatted for Word |
| `Forkify_Spec.docx` | Word document | The client product brief, reformatted as [`../docs/PRODUCT_SPEC.md`](../docs/PRODUCT_SPEC.md) |

**Export details** — Project `QATC`, filter *Forkify_Ashakuzzaman_Odree (JIRA production)*, generated 13 Aug 2026 by Ashakuzzaman Odree using JIRA 10.3.22.

> A second Word export generated the same day at 15:01 was byte-identical to the 20:26 export apart from its generation timestamp, so only the later file is kept here.

## How the Markdown reports were derived

1. The HTML export was parsed and the JIRA field set reduced to the fields that carry meaning for a reader (key, summary, type, status, priority, created, environment, description).
2. JIRA wiki markup was converted to Markdown — `*bold*` and `{*}bold{*}` to `**bold**`, `#` list items to numbered steps, `[url]` to Markdown links, and `[^file]` attachment references to inline evidence notes.
3. The single free-text description field was split into its **Steps to Reproduce**, **Actual Result** and **Expected Result** sections.
4. **Preconditions** and **Post-conditions** were authored per defect — these are not present in the JIRA export and were added so each report is reproducible from a clean state and its true impact is visible at triage.
5. Defects were grouped into impact areas for navigation. Issue keys are preserved throughout, so any report cross-references directly to its JIRA ticket.

---

<sub>[⬅ Repository home](../README.md)</sub>
