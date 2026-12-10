---
name: hogan-interpretation
description: Recipe that reads a candidate's or executive's Hogan results (HPI, HDS, MVPI, from Flash, Insight or Leadership Forecast reports) against a role, as hypotheses to test with interview and reference questions. Use when the user runs /teamtheory:hogan-interpretation, or asks what someone's Hogan, Hogans, HPI, HDS or MVPI results mean, for the pros and watch-outs in a Hogan profile, or to read a Hogan report for a role.
user-invocable: true
---

# Recipe: Hogan profile interpretation

Run the five steps in [recipe.md](../../reference/recipe.md) with the values below. This skill holds no judgment: how to read the scores, which bands apply and what the output must contain come from the Team Theory workflow and its reading list (the psychometric interpretation protocol and the Hogan reference page).

**Team Theory workflow:** `SCI-W-015` (Hogan Profile Interpretation).

When Hogan results feed a leadership assessment or an underwriting memo, run that recipe instead (`leadership-assessment`, `underwriting-memo`): their workflows load the same method.

## Inputs

| Input | Source | What to fetch |
|---|---|---|
| Hogan reports | This conversation, `~~cloud storage`, Team Theory `list_documents` / `get_document` | Every Hogan report for the person (Flash, HPI, HDS and MVPI Insight, or Leadership Forecast), read in full |
| Target (scorecard) or role description | This conversation, `~~cloud storage`, `~~ATS` (the job), Team Theory `list_documents` / `get_document`, `search_portfolio_knowledge` | What the role must deliver |
| Interview and reference evidence | `~~meeting transcripts`, Team Theory `list_documents` / `get_document` | Interviews and reference calls already on file, to compare the profile against |
| Person record | Team Theory `list_people` / `get_person` | What the firm already holds on the person |
| Company and deal | `~~company data`, `~~CRM` | The company and the value-creation plan, if recorded |

The Hogan reports are **required**. The role is **required** to read the profile for fit; without it, report the scores and say the profile cannot be read for this seat.

## Destinations

| Destination | Action |
|---|---|
| `~~cloud storage`, `~~knowledge base` | Save as a document |
| `~~ATS` | Attach the read to the candidate on the job |
| `~~email` | Draft an email to the hiring team with it attached |

## Output format

- A document, in the format chosen in the recipe's step 3 (suggested: Claude Doc or Markdown), or a chat answer when the user asks for a quick take ("a few words on each", "pros and watch-outs"). Both keep the workflow's disclaimer and score table.
- Header block: person, role, company, date, the reports used (report type, date administered, norm).
- The sections, labels, numbering and tables the workflow specifies, in its order. Where this list and the workflow disagree, the workflow wins.
- Every score as printed in the report, with its report and page; values that cannot be read marked `[unreadable]`.
- Ends with **Sources** and **Methodology trace**.
