# CV tailoring with Claude

How to turn one honest master CV into a sharp, ATS-friendly version for a specific job, without inventing anything. Every bracket is a placeholder.

## The rule that comes first

**Only true experience goes on the CV.** Tailoring means reordering, rewording and emphasising what you have really done, so the job's key words show up first. It never means adding a tool, method, certification or number of years you don't have. If a recruiter asks about a line in an interview, you must be able to talk about it for five minutes.

If a job asks for something you lack, the CV leaves it out and Claude tells you it's a gap.

## What you need

- **Master CV:** your full, honest CV with every role, project, tool and number. One per track if you apply for two kinds of role.
- **The job description:** a link or the pasted text.
- **Your "skills I do NOT have" list**, so Claude never adds them.

## Step by step

1. **Extract the job's requirements.** Claude lists the must-have skills, nice-to-haves, experience range, domain and top 10–15 key words from the job description.
2. **Match against your master CV.** For each requirement: *have it* (with evidence), *partly* (similar experience), or *gap*.
3. **Decide if it's worth tailoring.** Several gaps in must-haves = apply with the master CV or skip. Tailor only for roles you really want.
4. **Rewrite the headline.** `[Target role] | [Key skill 1] | [Key skill 2] | [Key skill 3]`, using the job's own words where they're true for you.
5. **Rewrite the summary** (3–4 lines). Lead with the experience closest to the job, include 1–2 numbers, end with availability if it helps.
6. **Reorder the skills section.** Group skills, and put the groups and tools the job cares about first. Drop anything irrelevant to save space.
7. **Tune the experience bullets.** Same facts, reworded so the job's key words appear naturally. Put the most relevant bullet first in each role. Remove weak or unrelated bullets.
8. **Pick projects.** Keep the 1–2 projects that best show the skills this job asks for.
9. **Fit to one page** (if under ~5 years of experience) by cutting words, not by shrinking fonts below 10–11 pt.
10. **Run an ATS check** (below), then export to **PDF**.

## Bullet formula

```
[Strong verb] + [what you did] + [tool / method] + [result with a number]
```

Examples:

- `Built [N] automated checks for [area] using [Tool], cutting [process] from [X] to [Y].`
- `Validated [N] [integrations / features] across [systems], catching [type of issue] before release.`
- `Owned [process] for [team / client], reducing [problem] by [X%].`

No number? Use scope instead: how many users, clients, systems, releases or teammates.

## ATS-safe formatting

- Single column. No tables, text boxes, columns, icons, photos or graphics.
- Standard headings: Summary, Skills, Experience, Projects, Education, Certifications.
- Standard fonts (Calibri, Arial, Helvetica) at 10–12 pt.
- Dates in one format, e.g. `Jan 2024 – Present`.
- Contact details in the body, not in the header or footer.
- Save as PDF with selectable text. File name: `Firstname_Lastname_Role_Resume.pdf`, never named after the company.

## ATS check (ask Claude to run it)

- [ ] Top key words from the job description appear in the CV, where true.
- [ ] Headline and summary name the target role.
- [ ] One page (or two if 5+ years of experience).
- [ ] No tables, columns or images.
- [ ] Text can be selected and copied from the PDF.
- [ ] Contact details, LinkedIn and GitHub / portfolio links are present and correct.
- [ ] No skill appears that is on the "skills I do NOT have" list.
- [ ] Dates and job titles match LinkedIn and job-site profiles.

## Prompt to paste into Claude

```
Tailor my CV for this job. Follow these rules strictly:
- Use ONLY facts from my master CV (attached). Never add tools, methods, certifications or years I don't have.
- Skills I do NOT have: [list]. Never include these; tell me if the job needs them.

Job description: [link or pasted text]

Do this:
1. List the job's must-haves, nice-to-haves and top 15 key words.
2. Mark each as: have it / partly / gap, with evidence from my CV.
3. Tell me if it's worth tailoring or if I should apply with the master CV.
4. If worth it: rewrite the headline, summary, skills order, experience bullets and project choice for this job.
5. Keep it to one page, ATS-safe (single column, standard headings, no tables).
6. Run the ATS checklist and show the results.
7. Give me the final CV as a PDF named Firstname_Lastname_[Role]_Resume.pdf.
```

## When the same gap keeps appearing

If three or more good jobs ask for the same missing skill, don't add it to the CV. Learn it for real over a few evenings, build a small public project with it, and then add it honestly with the project as proof.

## Keep profiles in sync

After tailoring your master CV, make sure your LinkedIn and job-site profiles match it: title, years of experience, skills with years, and notice period. Recruiters filter on those fields before they ever open your CV.
