---
name: job-application-tactic
description: Build a full application tactic for a specific LinkedIn job. Takes the user's CV plus a job description (pasted text or LinkedIn job URL), scores the match with a sub-agent running /job-description-analyzer, and if the match is 70% or higher, launches two parallel sub-agents (/resume-tailor and /create-cover-letter) that each save their result as a PDF. Use when the user says "application tactic", "apply to this LinkedIn job", "build my application for this job", "tailor everything for this job", or gives a CV with a LinkedIn job link.
---

# job-application-tactic

Pipeline: **inputs -> analyzer agent -> (match >= 70%) -> resume agent + cover-letter agent -> 2 PDFs**.

## 1. Collect inputs

- **CV**: by default, fetch it from Canva (https://www.canva.com/design/DAHZ1xcxMLg/4NklWrUPjIldCpgI0qRLww/edit) with the `fetch-my-resume` skill. Only use a file path or pasted text if the user supplies one, and then skip the Canva fetch. The resume agent still edits a copy of the Canva design, so the supplied CV only informs the content.
- **Job**: pasted job description, or a LinkedIn job URL. If missing, ask one short question; never proceed without it.

If a URL is given:
1. Fetch it with WebFetch (or the `web-fetch` agent).
2. LinkedIn often blocks anonymous fetches or returns a login wall. If the result has no real job description, try the built-in browser (`mcp__Claude_Browser__navigate` + `get_page_text`). If that also fails, ask the user to paste the description text. Never invent job details.

Normalize the inputs, then write them to a working folder so every agent reads the same data:
- Folder: `./job-application-<company>-<role>/` in the current directory (slugified, lowercase).
- Files: `cv.txt` (CV as plain text, from the Canva fetch unless the user gave another), `job.txt` (title, company, full description, source URL).
- Read PDFs with the Read tool; for DOCX use the `docx` skill or a script.

## 2. Agent 1: analyzer

Launch one Agent (general-purpose) with a self-contained prompt:

> Read `<folder>/cv.txt` and `<folder>/job.txt`. Run the `/job-description-analyzer` skill (Skill tool, skill: "job-description-analyzer") on them. Save the full report to `<folder>/analysis.md`. The FIRST line of your final reply must be exactly `MATCH_SCORE: <integer>%`. Then list: top 3 strengths, top 3 gaps, and recommended keywords to emphasize. Do not invent CV experience.

Parse `MATCH_SCORE`. If it is missing or unparseable, open `analysis.md` and read the "OVERALL MATCH SCORE" line.

## 3. Decide

| Score | Action |
|-------|--------|
| >= 70% | Go to step 4 |
| < 70% | Stop. Report score, gaps, and `analysis.md` path. Ask if the user wants to proceed anyway (then run step 4). Do not create documents unprompted. |

## 4. Agents 2 and 3: launch in parallel

Send **both Agent calls in a single message** so they run concurrently. Both get the folder path and the analysis.

**Agent 2: resume (Canva)**
> Read `cv.txt`, `job.txt`, `analysis.md` in `<folder>`. Run the `/resume-tailor` skill (Skill tool, skill: "resume-tailor") to produce the list of tailoring changes. Truthful only: reorder, reword, and emphasize existing experience; never add skills or roles the CV lacks. Save the change list to `<folder>/resume-changes.md`.
>
> Then apply the changes in Canva, never touching the original design (design ID `DAHZ1xcxMLg`, see the `fetch-my-resume` skill). Load the Canva tools with ToolSearch first (`select:mcp__claude_ai_Canva__copy-design,mcp__claude_ai_Canva__edit-design,mcp__claude_ai_Canva__read-design,mcp__claude_ai_Canva__export-design,mcp__claude_ai_Canva__get-export-formats`).
> 1. Create a temporary copy of the resume with `copy-design`, titled `TMP - Resume - <Company>`. Record the new design ID and URL.
> 2. Apply the changes from `resume-changes.md` to the COPY only, using `edit-design`. Keep the original layout and styling; change text only. Re-read the copy with `read-design` to confirm the edits landed and nothing was cut off or overflowed.
> 3. Export the copy as **PDF** with `export-design` and save it to `<folder>/<FirstName>_<LastName>_Resume_<Company>.pdf`. Confirm the file exists and is non-empty.
> 4. The Canva plugin has no delete tool, so do not try to delete the copy. Never touch `DAHZ1xcxMLg`.
>
> Reply with the PDF path, a 3-line list of what you changed, and the URL of the temporary copy so the user can delete it.

**Agent 3: cover letter**
> Read `cv.txt`, `job.txt`, `analysis.md` in `<folder>`. Run the `/create-cover-letter` skill (Skill tool, skill: "create-cover-letter"). Output format is **PDF**: one page, created with the `pdf` skill. Output: `<folder>/<FirstName>_<LastName>_Cover_Letter_<Company>.pdf`. Reply with the PDF path.

## 5. Verify, email, and report

1. Confirm both PDFs exist (`ls`) and are non-empty. If one is missing, rerun that agent once, then report the failure. Include the temporary Canva copy's URL in the final message so the user can delete it.
2. Email both PDFs to the user's own mailbox, nurielprivet@gmail.com, and nobody else:
   - Load the Gmail tool with ToolSearch (`select:mcp__claude_ai_Gmail__send_message`).
   - Base64-encode each PDF (e.g. `base64 -w0 <file>`) and pass them as `attachments` (`filename`, `mimeType: application/pdf`, `content`) in one `send_message` call to `nurielprivet@gmail.com`.
   - Subject: `Application: <Role> at <Company> (match <score>%)`. Plain-text `body`: score, job URL, the 2-3 gaps, and the temporary Canva copy URL. No Markdown.
   - If sending fails, do not retry in a loop; report the error and the PDF paths.
3. Final message, in this order:
   - Match score and one-line verdict
   - Paths to the two PDFs (clickable) and whether the email was sent
   - 2-3 gaps to prepare for in the interview
   - Reminder: proofread both files and check whether the posting wants a specific format

## Rules

- Agents cannot see this conversation: every prompt must carry full file paths and instructions.
- Truthfulness over match: never add experience the CV does not show.
- The original Canva resume is read-only: all edits happen in a temporary copy, which the user deletes manually after export (the plugin cannot delete).
- Do not submit applications or contact anyone. Output is files plus the one email to the user's own address.
- Personal data stays in the local folder; do not send CV contents to external services other than fetching the job URL, the Canva plugin used for the resume copy, and the Gmail plugin sending to the user's own address.
