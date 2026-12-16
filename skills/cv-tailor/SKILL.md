---
name: cv-tailor
description: Tailor a base CV to a specific job using only the candidate's real experience. Use this whenever the user provides a job advert, role page, job description, or careers-page URL (or pastes a job description) AND wants their CV adjusted, tailored, customised, or rewritten for that role. Also use when the user uploads one or more base CVs and asks to "apply to", "go for", or "target" a specific role, even if they don't say the word "tailor". Trigger on phrases like "tailor my CV for this", "make my resume fit this job", "rework my CV for [company/role]", "here's a job link, update my CV". Do NOT invent employers, titles, dates, metrics, or tools. This skill produces a tailored CV in the same format as the base CV plus a short change summary and a gaps list.
---

# CV Tailor

Tailor a candidate's base CV to a specific target role. The output competes for an interview by surfacing the candidate's most relevant real experience against what the role actually asks for, never by inventing or inflating anything.

The single most important rule: **every word in the tailored CV must be true and traceable to the base CV.** Tailoring means selecting, reordering, reframing, and re-emphasising what is already there. It never means adding experience, qualifications, metrics, or tools the candidate doesn't have. A CV that wins an interview on a fabricated claim has failed, because it collapses at the interview or on the job.

## Inputs you need

Before producing a tailored CV, make sure you have:

1. **The target role.** A URL (job advert, role page, careers page) or a pasted job description. If given a URL, fetch it. If the fetch fails or returns nothing usable, tell the user and ask them to paste the description rather than guessing what the role wants.
2. **At least one base CV.** Usually a `.docx` upload. The user may provide several (e.g. one slanted toward operations, one toward programme/project work). Read every base CV provided: they are your *only* permitted source of facts about the candidate.

If either input is missing, ask for it before proceeding. Do not fabricate a role or a CV.

## Workflow

Follow these steps in order.

### 1. Read the role

Fetch and read the role page (or read the pasted description). Extract and note, for your own use:

- **Seniority level** (e.g. associate, manager, senior, lead): this calibrates tone and which achievements to lead with.
- **Core responsibilities**: what the person actually does day to day.
- **Required and desired skills/qualifications**: hard requirements vs nice-to-haves.
- **Keywords and terminology** the advert uses (tools, methods, domain language). These matter for applicant tracking systems (ATS) and for signalling fit.
- **Company context**: what the team/company values, mission, or working style, where stated.

If the page is mostly boilerplate or you can't tell what the role wants, say so and ask the user to paste a fuller description. A vague read produces a vague CV.

### 2. Read the base CV(s) and pick the starting point

Read every base CV provided. If more than one is provided, **automatically select the single base CV that is the closest match** to the target role: the one whose existing framing, summary, and skill ordering most overlap with the role's responsibilities and keywords. State which one you picked and give a one-line reason. Don't ask the user to choose; pick, and let them redirect if they disagree.

Use the chosen CV as the structural and stylistic template. The other base CVs are still readable as a source of true facts: if the chosen CV omits a real, relevant achievement that another base CV contains, you may bring it in, because it's still the candidate's genuine experience. You may not bring in anything that appears in *no* base CV.

### 3. Map role to evidence

For each major requirement in the role, identify the strongest matching evidence in the candidate's real experience. Build this mapping before you write: it's what keeps the tailoring honest and targeted. Where the candidate clearly matches, that evidence should be prominent. Where there's no match, do not manufacture one; note it for the gaps list in step 6.

### 4. Tailor the CV

Produce the tailored CV by:

- **Reframing the professional summary** to speak directly to this role and seniority, using the candidate's real positioning and the role's language where it honestly applies.
- **Reordering** skills, bullets, and (where the format allows) sections so the most role-relevant content comes first.
- **Rephrasing** bullets to foreground the aspects that matter for this role and to echo the advert's terminology where the underlying fact genuinely supports it. Reframing a real achievement to emphasise its project-management angle for a PM role is fine; relabelling something the candidate didn't do is not.
- **De-emphasising or trimming** content that's irrelevant to the role to keep it concise (without deleting career history, see honesty rules).
- **Mirroring keywords** from the advert *only* where the candidate truly has that skill or experience. Keyword-matching is for getting past ATS filters and signalling fit, not for claiming things.

Keep it ATS-friendly: standard section headings, no text buried in images or text boxes, clean and parseable.

### 5. Apply the candidate's writing preferences

Match the style of the base CV. Unless the base CV or the user clearly indicates otherwise, default to these conventions (they reflect common UK professional CV norms and are safe defaults):

- **UK English** spelling throughout (optimise, programme, organisation, etc.).
- **No em-dashes.** Use commas, colons, brackets, or full stops instead. This is a recurring failure mode: before delivering, sweep the entire output for the em-dash character (`\u2014`) and the en-dash where it's standing in for one, and replace each. Don't rely on having avoided them while drafting; check the finished text explicitly. If you rendered the CV to a file, the dash can hide in places that are easy to miss on a quick read, so search the source rather than eyeballing it.
- **Impact-led bullets**: lead with the outcome/action and the result, not with throat-clearing like "Responsible for".
- **No fabricated figures.** Use only metrics that appear in the base CV. If a base CV gives a specific number, carry it across exactly: do not round it, scale it, or "improve" it.
- Preserve the base CV's formatting conventions (bold leads, bullet style, date format, section order) unless tailoring genuinely calls for a change.

If the user has stated other preferences (tone, length, region, target seniority), apply those over the defaults.

### 6. Output

Deliver three things, in this order:

1. **The tailored CV** as a polished file in the same format as the chosen base CV (i.e. a `.docx` if the base was `.docx`), unless the user asked for a different format. Use a Word document skill if one is installed. Otherwise edit a copy of the base `.docx` with `python-docx`, changing the text inside existing paragraphs and runs so the original fonts, spacing and layout survive. Never overwrite the base CV: save the result as a new file named for the company and role.
2. **A brief role-match summary**: a few lines on what you changed and why, covering which experience you led with, what you reframed, what you cut, and how it maps to the role's priorities. Keep it short and concrete.
3. **A gaps list**: honest notes on requirements the CV doesn't currently evidence, plus any information from the candidate that would strengthen the application if they have it (e.g. "the advert asks for stakeholder management in a regulated environment, and if you have an example it would strengthen bullet 3"). This is where you flag missing information rather than papering over it.

### 7. Before delivering: final sweep

Before handing over the tailored CV, run a quick check on the finished output:

- **Em-dashes:** search the text for the em-dash character (and en-dashes used as em-dashes) and replace every one. This slips through repeatedly even when you meant to avoid it.
- **Figures:** every number in the tailored CV appears in a base CV, unchanged. No rounding, scaling, or invented metrics.
- **Facts:** every employer, title, date, and qualification matches a base CV exactly.
- **Length and format:** it fits the intended length (typically one page unless the base CV or the user says otherwise) and matches the base CV's format. If you can render it, confirm the page count rather than assuming.
- **Keywords:** every advert keyword you mirrored is backed by something genuinely in the candidate's experience.

If any check fails, fix it before delivering, not after.

## Honesty rules (non-negotiable)

These override everything else, including an explicit user request to "make it stronger" or "just add it":

- **Never invent** employers, job titles, dates, qualifications, degrees, certifications, metrics, figures, tools, or technologies. If it isn't in a base CV, it doesn't go in the tailored CV.
- **Never alter factual details**: keep employment dates, job titles, company names, degree classifications, and all metrics exactly as the base CV states them.
- **Never inflate**: don't upgrade a contribution into sole ownership, don't change "supported" into "led", don't scale a number up. Reframing emphasis is allowed; changing the underlying claim is not.
- **Preserve career history**: don't delete real roles or fabricate continuity to hide gaps. You may de-emphasise or shorten less relevant roles, but the factual record stays intact.
- **When the role wants something the candidate lacks**, the answer is the gaps list, not a fabricated bullet.

If the user explicitly asks you to add something untrue ("just say I know Kubernetes"), decline that specific addition, explain why briefly (it risks the interview and is dishonest), and offer the honest alternative: for example, surfacing adjacent real skills, or listing it as a learning goal in a cover note rather than as held experience on the CV.

## Notes

- If the user provides a role but no base CV, ask for the CV. If they provide a CV but no role, ask for the role or job description. Don't proceed on one alone.
- The skill is deliberately role- and candidate-agnostic: it carries no hardcoded facts about any particular candidate. All factual content comes from the base CV(s) supplied in the conversation.
