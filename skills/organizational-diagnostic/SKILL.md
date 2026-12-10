---
name: organizational-diagnostic
description: Recipe that produces an organizational diagnostic, assessing a company's organization as a whole (key strengths, key risks/concerns, the quantitative ratings, recommendations) from an organizational scorecard and the notes of an organizational review, for an investor or the company's leadership team. Use when the user runs /teamtheory:organizational-diagnostic, or asks for an organizational diagnostic, an org review write-up, an org health assessment, or what participants said about a company's organization.
user-invocable: true
---

# Recipe: organizational diagnostic

Run the five steps in [recipe.md](../../reference/recipe.md) with the values below. This skill holds no judgment: what to look for and what the deliverable must contain come from the Team Theory workflow.

**Team Theory workflow:** `SCI-W-016` (Organizational Diagnostic).

## Inputs

| Input | Source | What to fetch |
|---|---|---|
| Organizational scorecard | This conversation, `~~cloud storage`, Team Theory `list_documents` / `get_document` | The scorecard used in the organizational review, with its quantitative ratings |
| Organizational review notes | `~~meeting transcripts`, `~~cloud storage`, `~~knowledge base`, Team Theory `list_documents` / `get_document` | Every participant conversation from the review |
| Participants | The review notes, Team Theory `list_people` / `get_person` | Each participant's name and title |
| Company and deal | `~~company data`, `~~CRM`, Team Theory `get_organization_memory` | The company, and for an investor, the deal: diligence or post-close, and the ownership position |

The scorecard and the review notes are **required**. Read each set of notes in full.

## Destinations

| Destination | Action |
|---|---|
| `~~cloud storage`, `~~knowledge base` | Save as a document |
| `~~email` | Draft an email to the deal team or the leadership team with it attached |

## Output format

- A document, in the format chosen in the recipe's step 3 (suggested: Claude Doc or Markdown).
- Header block: company, audience, date, the inputs used.
- The sections, labels, numbering and tables the workflow specifies, in its order. Where this list and the workflow disagree, the workflow wins.
- Quotes verbatim, attributed by name only where the workflow's context check allows it.
- Ends with **Sources** and **Methodology trace**.
