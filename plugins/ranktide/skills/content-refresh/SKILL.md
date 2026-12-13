---
name: content-refresh
description: Refresh an existing page that lost search clicks or has a clear coverage gap. Use when the user wants evidence for what to add and a way to score their draft before publishing.
---

# Content refresh

## Goal

Recover useful search traffic by improving one existing page. Compare the page with the results that rank for its main search, write the smallest addition that helps readers, and compare the draft with the same benchmark before it goes live.

## Project context

Use the chosen Ranktide project. If the project is unclear, call `list_projects` and match it to the website. Read `get_project_context` for the audience, key pages, competitors, business facts and writing preferences. In Ranktide chat this context is already available. Link to **Grade a page** and its **Compare a draft** panel when the grading tools are unavailable. Use a coding agent for repository changes.

## Workflow

1. Call `get_opportunities`. If a page lost clicks, check the cause and the query that lost most. Refresh content when there is a coverage or intent gap. For deindexing, a broken page or a fall in search demand, explain the evidence and choose the next action from that diagnosis.
2. Use the page's existing recent live grade ID when available. Otherwise show the cost of `grade_page_content` and ask before running it. A live grade can buy new Google results and TypeSafe scoring. Reuse the same keyword and market for the draft.
3. Review the missing sections, unanswered questions, and cited evidence. To prepare one addition for review in Ranktide, call `draft_content_refresh` with the grade ID, the exact gap label, and its kind. Omit `maxCostCredits` for the estimate, then provide the approved maximum to save the draft. If you're editing in a website repository, use the site's usual content format and stick to confirmed facts and the site's voice.
4. Call `grade_draft_content` with the saved `gradeId` and the updated page as Markdown or HTML. Start with free basic match. Use TypeSafe for a direct comparison with a TypeSafe live grade only after the user approves sending the draft and the maximum credits. The draft tool reuses the saved benchmark. If it has expired, ask before refreshing the live grade. Focus on which topics improved and which still need work.
5. Show the user the edits and the comparison. Run the website's usual checks and open a pull request when they ask. Once the change is live, call `mark_fix_applied` for a Fix Queue draft. For a refresh made outside the queue, use `log_work_item` with the publish date, page URL, keyword, and `content` category. Changes & impact tracks the live page when its data is available.

Quote every draft score as an estimate of coverage. Record measured clicks or conversions once the live comparison windows have data.
