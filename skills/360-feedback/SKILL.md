---
name: 360-feedback
description: Recipe that produces a 360 feedback report on one leader (key strengths, key development areas, their individual ratings, recommendations) from 360 feedback interview notes, the role scorecard and any deep-dive notes, written either for the leader or for their boss or investor. Use when the user runs /teamtheory:360-feedback, or asks for a 360 report, a 360 write-up, or a synthesis of what colleagues said about an executive.
user-invocable: true
---

# Recipe: 360 feedback

Run the five steps in [recipe.md](../../reference/recipe.md) with the values below. This skill holds no judgment: what to look for and what the deliverable must contain come from the Team Theory workflow.

**Team Theory workflow:** `SCI-W-017` (360 Feedback).

## Inputs

| Input | Source | What to fetch |
|---|---|---|
| 360 feedback interview notes | `~~meeting transcripts`, `~~cloud storage`, `~~knowledge base`, Team Theory `list_documents` / `get_document` | Every 360 interview about the leader, with any ratings |
| Target (scorecard) | This conversation, `~~cloud storage`, Team Theory `list_documents` / `get_document`, `search_portfolio_knowledge` | The scorecard for the leader's role |
| Deep dive notes | `~~meeting transcripts`, Team Theory `list_documents` / `get_document` | The leader's own career-history (deep dive) interview, if one was done |
| Leader and participants | Team Theory `list_people` / `get_person`, the notes | The leader's record; each feedback provider's name and title |
| Company and deal | `~~company data`, `~~CRM`, Team Theory `get_organization_memory` | For an investor: the deal, diligence or post-close, and the ownership position |

The 360 interview notes are **required**. Read each set of notes in full.

## Destinations

| Destination | Action |
|---|---|
| `~~cloud storage`, `~~knowledge base` | Save as a document |
| `~~email` | Draft an email to the leader, their boss or the deal team with it attached |

## Output format

- A document, in the format chosen in the recipe's step 3 (suggested: Claude Doc or Markdown).
- Header block: leader, role, company, audience, date, the inputs used.
- The sections, labels, numbering and tables the workflow specifies, in its order. Where this list and the workflow disagree, the workflow wins.
- Quotes verbatim, attributed by name only where the workflow's context check allows it.
- Ends with **Sources** and **Methodology trace**.
