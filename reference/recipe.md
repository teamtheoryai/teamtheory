# The recipe steps

Every skill in this plugin runs these five steps. A skill fills in the blanks: its Team Theory workflow, its inputs, its destinations and its output format. A skill holds no judgment; the method comes from Team Theory.

Tool names are the Team Theory MCP tools. Your client may prefix them (e.g. `mcp__team-theory__…`). If the Team Theory tools are missing, stop and tell the user to connect `https://app.teamtheory.ai/mcp`.

Before step 1, orient the user in one sentence: what you will pull, that you will build the deliverable with Team Theory, and that nothing is saved, pushed or shared until they say so. The user's words after the slash command name the role, candidate or company; use them as the request.

## 1. Load the method

1. `get_custom_instructions`. Apply the result to every later step.
2. `get_organization_memory` with `companyName` set to the company the request is about. Treat the cards as standing facts about the firm.
3. `get_workflow` with the skill's workflow id. Its description lists the user's own workflows, each marked as shared in a firm or as the user's own, and either "follows" a Team Theory workflow id or "not linked to Team Theory methodology". Pick one, in this order:
   1. One that follows this skill's workflow id and is shared in the firm the request concerns. A workflow shared in one firm never applies to another firm's company.
   2. One that follows this skill's workflow id and is the user's own.
   3. Team Theory's workflow.

   If more than one workflow ties at the first step that matches, ask the user which to use, once. A "not linked" workflow is used only when the user names it or says yes to it: if its name suggests this deliverable, ask once. Call `get_workflow` again with the id you picked, and tell the user in one line which workflow you are following. Use that id in every later step, including the check in section 4.
4. `read_methodology` for every item on the workflow's reading list, in order, every part of every page.

## 2. Fetch the inputs

Fetch what the skill's inputs table lists, from sources that are connected. Skip the rest without comment.

- Team Theory record and document tools are available only to firm members. If one is not in your tool list, skip it.
- Read a whole document with `get_document`. Never rebuild a document from `search_portfolio_knowledge` fragments; see [memory-and-documents.md](memory-and-documents.md).
- If a search returns more than one match, ask the user which one.
- If an input the skill marks **required** is missing, ask the user where it is, once, then continue with the answer.
- If the project holds a Talent Partner Brain (`BRAIN.md` in its folder), read the wiki pages for the company, seat, people and search first, and cite them like any other source. In step 5, also save the artifact to the brain's `outputs/` and link it from those pages.

## 3. Produce the artifact

**Choose the format first.** If the user has not named one, ask once, in the orientation line before step 1 so the work is not interrupted later, and list the options:

1. **Claude Doc or Markdown** (the default): editable, and it stays in Claude.
2. **Word (.docx)**: the usual format for sharing with a hiring team or a portfolio company.
3. **Interactive**: a self-contained page with tabs, filters or live data, for a deliverable people work in rather than read.

Name the skill's suggested format first. If the user gives no preference, use the suggested format, which is 1 unless the skill's **Output format** says otherwise. Keep the chosen format for the rest of the session. Never default to an interactive page for a document.

Carry out the workflow's steps with the inputs. In chat, report one line per step (e.g. "Reading the three interview transcripts."). Keep drafts and working notes out of chat. Produce the result in the skill's **Output format**. That format sets the presentation: the suggested format, the header, interactive parts and how sources are cited. The deliverable's structure (its sections, labels, numbering, tables and length) comes from the workflow and its instructions; where the two disagree, the workflow wins. In chat, say one line and where the artifact is.

Every artifact ends with a **Sources** section (each input, its location and date) and a **Methodology trace** in the form `get_workflow` specifies.

## 4. Check it

`check_methodology_trace` with the id of the workflow you followed and the full draft. Fix everything it reports and run it again until it returns PASS. A "not linked" workflow has no Team Theory standards to check against: say so in one line and skip this step.

## 5. Offer destinations

Offer the connected destinations from the skill's table in one short question. Push only after an explicit yes and a named destination; confirm the exact job, candidate or channel first. Reply with the link or location. If a push fails, say which item and the error returned. If nothing is connected, skip this step.

When the tool list includes a Team Theory tool that saves a document or adds a memory, offer it here too, under the same rule; see [memory-and-documents.md](memory-and-documents.md).
