---
name: create-cover-letter
description: Generate a tailored, one-page cover letter for a tech job applicant (software engineer, DevOps, data, QA, IT, PM, etc.) from their CV/resume and the job description. Use when the user asks to "write a cover letter", "create a cover letter", "cover letter for this job", or provides a CV plus a job posting and wants an application letter. Accepts the CV and job description as file paths (PDF, DOCX, MD, TXT) or pasted text.
---

# create-cover-letter

Writes a personalized cover letter for a tech role. Built on the Enhancv guide "What Is a Cover Letter" (enhancv.com/blog/what-is-a-cover-letter), with tech-specific additions marked **[tech]**.

Core idea: the resume shows *what* the candidate accomplished; the cover letter shows *why* — motivation, fit, and the story behind one or two achievements. Never just restate the resume.

## 1. Collect inputs

Required:
- **CV / resume** — file path or pasted text.
- **Job description** — file path, pasted text, or URL (fetch it).

Career direction (default, unless the user says otherwise): the candidate wants to build
AI-powered software products as a Software Engineer, meaning applications where a large
language model is part of the product, such as chat assistants, autonomous agents,
and other AI-driven features.

Optional voice sample: if the user has an earlier letter or email they wrote themselves, use it for the humanizer pass (section 5).

If either is missing, ask for it. Do not write a letter without both.

Optional (ask once, in a single short question, only if not already obvious from the inputs; proceed with defaults if the user skips):
- Hiring person's name, if it is not in the job description (default: "To: <Company Name> Hiring Team")
- Referral / mutual connection
- Why this specific company excites them (one sentence is enough)
- Output format: DOCX (default), or PDF

Reading files: use the Read tool for PDF/TXT/MD; for DOCX use the `docx` skill or extract text with a script.

## 2. Analyze before writing

Extract and keep in a short working list (not shown to the user unless asked):

From the job description:
- Exact job title, company name, team/product if mentioned
- Top 3–5 must-have requirements (languages, frameworks, cloud, tools, years, domain)
- Keywords and phrases worth mirroring (ATS systems scan cover letters too)
- Company mission / product / values signals

From the CV:
- Candidate name, phone, email, LinkedIn / GitHub / portfolio links, city
- The 1–2 achievements that best match the top requirements — prefer ones with **metrics** (latency cut 40%, 2M users, cost down $30K/yr, deploy time 2h → 10 min)
- Evidence of soft skills the job asks for (ownership, mentoring, cross-team work)

Match map: for each top requirement, note the CV evidence. Requirements with no evidence: do not invent experience. Either skip them or frame adjacent experience honestly (e.g. "hands-on with GCP, now ramping up on AWS").

## Career focus

Every letter should show that the candidate is aiming at AI product engineering:
shipping complete applications (front end, back end, data, deployment) in which a language
model does real work for users.

How to show it:
- Opening: connect the target job to this direction in one sentence, using the company's
  own product or problem. Say what draws the candidate to building AI features there.
- Body: choose the CV achievement closest to this direction first. Good evidence includes
  LLM APIs, prompt design, retrieval, tool calling, agent workflows, evaluation, chat
  interfaces, and backend services around a model. Name the actual tools used.
- Show end-to-end range: the candidate can design the product, build the interface and the
  services, and connect a model to both.
- Closing: point to what the candidate would build for this team.

Rules:
- Use only what the CV supports. Never invent AI projects, tools, or results. If the CV has
  little AI work, lead with the closest real work (full-stack projects, APIs, data
  pipelines) and add a short, honest line about current AI learning or side projects.
- If the job is not AI-related, mention the direction briefly in one sentence and focus
  the rest on the job's real requirements. Do not force it.
- Write in clear, natural, everyday English. Do not copy the candidate's phrasing from
  chat, and avoid buzzwords such as "cutting-edge", "revolutionize", "leverage", and "synergy".

## 3. Structure (in this order)

1. **Header** — Candidate name, phone, email, city, LinkedIn/GitHub/portfolio **[tech]**. Then today's date. Then hiring manager name + title, company, company address (only if known). Mirror the CV header style if visible.
2. **Salutation** — First look for the hiring person's name (recruiter, hiring manager, or contact person) in the job description, the posting URL, or what the user said. If found, use "Dear [First Name] [Last Name]," with the real name. If no name is mentioned anywhere, use exactly "To: [Company Name] Hiring Team" with the real company name (e.g. "To: Wix Hiring Team"). Never use generic forms: "Dear Hiring Manager", "Dear Hiring Team", "To Whom It May Concern", "Dear Sir/Madam", or "Greetings". Never invent a name.
3. **Opening paragraph (2–3 sentences)** — Name the exact position right away. Then a hook: a standout achievement, a referral ("[Name] on your platform team suggested I apply"), or a specific reason this company/product matters to the candidate. No generic "I am writing to apply…" as the whole opener.
4. **Body paragraph 1 — proof (3–5 sentences)** — One concrete achievement told as a short story: problem → what the candidate did (named tech stack) → measurable result. Tie it explicitly to a top requirement from the JD.
5. **Body paragraph 2 — fit (3–4 sentences)** — Personality, motivation, and how the candidate works (collaboration, ownership, learning). Connect to the company's mission, product, or engineering culture. Optionally a second, shorter achievement covering another key requirement.
6. **Closing paragraph (2–3 sentences)** — Restate interest in the role, thank the reader, clear call to action (happy to discuss / available for an interview), and invite them to review the attached resume.
7. **Sign-off** — "Best regards," + candidate's full name.
8. **Enclosure line (optional)** — "Enclosure: Resume" (add "Portfolio" / "GitHub" if relevant).

## 4. Rules

Length & format:
- **250–400 words** for the body (salutation through sign-off). One page max.
- Short paragraphs, left-aligned, no indents, single spacing with a blank line between paragraphs.
- For DOCX/PDF output: Arial, Calibri, or Helvetica, 11–12 pt, 0.5–1 inch margins, no heavy graphics (ATS-safe). Name the file `<FirstName>_<LastName>_Cover_Letter_<Company>.<ext>`.

Tone:
- Professional but personal; confident, not boastful. Show enthusiasm for *this* role.
- Focus on what the candidate brings to the employer's needs, not on what the candidate wants.
- Plain active verbs (built, shipped, reduced, led, migrated). No clichés ("team player", "hard-working", "passionate self-starter") without evidence.

Tailoring:
- Mirror 4–8 keywords from the JD naturally (exact tech names, e.g. "Kubernetes", "React", "CI/CD").
- **[tech]** Name the actual stack used in each achievement; vague "various technologies" reads as filler.
- **[tech]** Prefer one deep, quantified story over a list of 15 technologies. The CV already has the skills list.
- **[tech]** For junior / career-change candidates with little work history: use a project, internship, open-source contribution, or hackathon as the proof story, with a GitHub link.

Avoid:
- Generic letters that could be sent to any company.
- Repeating CV bullets verbatim.
- Inventing skills, numbers, or experience not in the CV. If a metric would help but isn't in the CV, leave a placeholder like `[X%]` and tell the user.
- Typos, outdated salutations, salary talk, negative comments about past employers.

## 5. Humanize (required, every time)

After drafting, ALWAYS invoke the `humanizer` skill (Skill tool, `skill: "humanizer"`) on the letter text in **embedded mode** (return only the final text). Do this before saving or showing anything. If the user supplied a writing sample, pass it as the voice sample.

Rules for this pass:
- Keep every fact, name, number, company, job title, and the structure from section 3 (header, salutation, paragraphs, sign-off, enclosure).
- Keep the salutation exactly as written in section 3 ("Dear [Name]," or "To: [Company Name] Hiring Team") and the "Best regards," sign-off; humanizer treats these as normal, not as tells.
- No em or en dashes in the final letter.
- After humanizing, re-run the section 6 checklist; fix anything the rewrite broke (e.g. word count, missing call to action).

If the `humanizer` skill is not installed, tell the user and apply its main rules manually: no "not X but Y" contrasts, no one-line dramatic closers, no forced lists of three, no dashes, no words like "delve", "pivotal", "crucial", "showcase", "testament", "robust" (figurative), "passionate", "leverage".

## 6. Output

1. Save the humanized letter. Default: `cover-letter-<company>.md` in the working directory, and show it in chat. If the user asked for DOCX or PDF, use the `docx` or `pdf` skill with the formatting rules above.
2. Under the letter, add a short **Notes** block (not part of the letter):
   - Word count
   - JD requirements covered, and any important ones not covered by the CV
   - Any `[placeholders]` the user must fill in
   - Reminder: proofread, and check whether the posting asks for PDF or DOCX

## 7. Self-check before delivering

- [ ] Humanizer pass done (section 5); no em/en dashes left

- [ ] Exact job title and company name appear in the opening
- [ ] Salutation uses the hiring person's real name, or "To: [Company Name] Hiring Team"; no "Dear Hiring Manager/Team"
- [ ] The letter makes the AI-product, full-stack direction clear within the first two
      paragraphs, backed by real CV evidence
- [ ] At least one quantified achievement tied to a JD requirement
- [ ] Nothing invented beyond the CV (placeholders flagged)
- [ ] 250–400 words, one page
- [ ] Clear call to action + thank-you in the closing
- [ ] No resume bullets copied verbatim
