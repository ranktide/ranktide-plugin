---
name: apply-fixes
description: "Pull approved SEO fixes from Ranktide's Fix Queue, apply them on a git branch in the website repository, verify the diff, and mark each fix applied with optional IndexNow submission. Use when asked to apply Ranktide fixes, work through the approved fix queue, or ship drafted titles, meta descriptions, JSON-LD, or internal links."
---

# Apply Approved Ranktide Fixes

## Goal

Turn fixes a person already reviewed and approved in Ranktide into clean, reviewable code changes on a dedicated git branch, then report each applied fix back to Ranktide so it logs to the work log and enters automated 24-hour verification and outcome tracking.

Use this skill inside a website's codebase (Next.js, Astro, Remix, TanStack Start, Hugo, static HTML, Shopify theme, or any git-tracked repo) after approving one or more fixes in Ranktide's Fix Queue. It never pushes to `main` or merges without explicit confirmation, and it spends zero credits.

## Inputs and project context

- Resolve the project (`list_projects` if `projectId` is not given) and call `whoami` to verify the MCP connection.
- Call `get_project_context` first to understand the domain, key pages, and any notes about the site's stack or conventions.
- Call `list_approved_fixes` for the project. If the queue is empty, say so clearly and stop — do not invent or approve unapproved fixes on your own.

## Ranktide MCP tools

- `whoami`: confirm the connection before doing work. Free.
- `list_projects`: resolve the `projectId` for the repo's domain. Free.
- `get_project_context`: read project overview and key pages. Free.
- `list_approved_fixes`: fetch approved fixes grouped by `pageUrl`, with the exact `approvedValue`, `beforeValue`, `fixType`, `issueType`, and `subjectKey`. Free.
- `mark_fix_applied`: record that an approved fix was applied, passing `subject`, `appliedValue`, `commitRef` or `note`, and optionally `submitIndexNow: true` once deployed. Automatically logs to the work log and schedules a 24-hour live re-check. Free.
- `submit_indexnow_urls`: optionally ping IndexNow for changed URLs after deployment if the user asks. Free.

## Workflow

### 1. Inspect the approved queue and repository

1. Call `list_approved_fixes` for the project and group the returned items by `pageUrl`.
2. Check git status (`git status --short`). If there are unrelated uncommitted changes, warn the user before editing.
3. Create a clean working branch (for example, `seo/ranktide-fixes-YYYY-MM-DD`) unless the user asked to work on the current branch. Never commit directly to `main` or `master`.

### 2. Locate the exact source file for each `pageUrl`

For each `pageUrl` in the approved queue:
- Map the URL path to its route, template, MDX frontmatter, CMS schema, or metadata config in the repository.
- Compare the current value in the codebase against `beforeValue`. If the codebase has already diverged significantly from `beforeValue` or the file cannot be located unambiguously, skip that fix and list it under **Needs manual review** instead of guessing.
- If the codebase already matches `approvedValue`, an earlier run applied it and it is waiting to go live: don't edit it again, and report it in step 5 once it is live.

### 3. Apply each approved fix faithfully

- **`title_meta`**: update `<title>` / metadata `title` and/or `description` to match `approvedValue` exactly. Preserve surrounding layout, dynamic route params, and site title templates unless the approved title already includes the brand suffix.
- **`json_ld`**: insert or update the `<script type="application/ld+json">` block (or framework structured-data helper) with the exact JSON from `approvedValue`. Validate that the output is valid JSON and escapes `<` if interpolated into HTML.
- **`link_text`**: when `beforeValue` has a `paragraph`, this is a new link from a link plan. Find that paragraph in the page's source. If it already contains `sentence`, link the words in `anchor` to `targetUrl`; if not, add `sentence` at the end of the paragraph with `anchor` linked. A link to the same page in a menu doesn't count as done. Skip it if the paragraph has changed or its text already links to `targetUrl`. Otherwise, update the generic anchor text (or insert the approved anchor and sentence) on `pageUrl` pointing to the target URL in `subjectKey`. Keep surrounding copy natural and intact.
- **`fact_copy`**: a sentence on `pageUrl` repeats a fact AI answers get wrong (an old price, phone number or claim). Find the sentence in `beforeValue` in the page's source or content file, and replace it with `approvedValue`. If the same wrong value appears elsewhere on that page, list it under **Needs manual review** rather than changing it.
- **`content_refresh`** adds the approved Markdown section or FAQ to the page. Keep the wording and heading intact, adapting only the markup for the site's content format. Check that the same section isn't already present. If the placement is unclear, show where you would put it before editing.

Do not invent new facts, prices, or claims beyond `approvedValue`.

### 4. Verify locally and review the diff

1. Run the repository's typecheck, lint, or build command (whichever is available and fast) to confirm nothing broke.
2. Show the user a concise per-page summary of the diff (files changed, before -> after, and any skipped fixes with reasons).
3. Commit the changes on the branch with a clear commit message (or leave staged if the user prefers to inspect first). Do not push or open a PR unless asked.

If the user has also asked for a substantial page refresh, use the `content-refresh` skill to score the draft separately. Keep the approved fix values intact.

### 5. Report applied fixes back to Ranktide

Marking a fix applied starts its one automatic re-check of the live page 24 hours later, so report a fix only once its change is live: merged and deployed. If it isn't live yet, stop after step 4: give the user the branch and commit, and tell them to run this skill again (or mark the fixes applied in Ranktide) once it is deployed.

Once the changes are live:
1. Call `mark_fix_applied` for each applied fix with:
   - `projectId`
   - `subject`: the fix's `subjectKey`
   - `appliedValue`: the exact value written to the codebase
   - `commitRef`: the short git commit SHA or PR link
   - `note`: brief file path note (for example, `Updated in src/routes/pricing.tsx`)
   - `submitIndexNow`: set to `true` when the user wants search engines pinged now.
2. Summarize how many fixes were applied, how many were skipped, the branch/commit reference, and remind the user that Ranktide will automatically re-verify each live page in 24 hours (or sooner via **Check now**).

Marking a `content_refresh` applied creates its Changes & impact entry with the page and keyword. Use that entry to follow the 14-, 28-, and 60-day comparisons.
