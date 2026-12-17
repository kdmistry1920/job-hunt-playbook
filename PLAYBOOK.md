# Job hunt with Claude: playbook

A reusable workflow for running a disciplined, honest job search with Claude as your assistant. Every name, number or company below is a placeholder in square brackets.

## How to use this playbook

Give this whole file to Claude at the start of your job hunt and ask it to follow it as standing instructions. It describes a workflow that has been run successfully across hundreds of applications: Claude finds jobs, checks fit, helps you apply, drafts outreach, keeps a tracker, and preps you for interviews.

1. Fill in the **Candidate profile** section with your own details (or paste them into the chat).
2. Connect the tools listed under **Setup**.
3. Paste the prompt from [`starter-prompt.md`](starter-prompt.md) into a new Claude chat.
4. Each day, say things like "check mails and update the tracker", "find more jobs", or paste a job link and say "check this and give me answers to the questions".

## Setup

The workflow needs email access, a tracker, and a browser Claude can drive. Connect these before you start. Step-by-step instructions with links, plus the automations Claude can run, are in [`SETUP.md`](SETUP.md).

| Tool | What Claude uses it for | Must-have? |
| --- | --- | --- |
| Gmail connector | Read confirmations, rejections and HR replies; create email drafts with the CV attached | Yes |
| Google Sheets connector (or a Claude Sheet) | The application tracker, updated after every check | Yes |
| Claude in Chrome extension | Open job pages, read descriptions, fill forms, click Apply, read job sites with your own sign-ins | Yes |
| Indeed connector | Quick job searches and job details | Nice to have |
| Claude memory | Remember your profile, CVs and standing rules across chats | Nice to have |
| Web search | Company research, recruiter lookup, salary bands | Usually on by default |

Also keep ready:

- **Your CV as a PDF**, uploaded to the chat once so Claude can attach it to drafts and upload it to forms. Optionally a second CV for a different track.
- **Accounts on the job sites** you use, already signed in on Chrome: LinkedIn, Naukri, Indeed, Wellfound, Hirist, foundit, Instahyre, Cutshort.
- **A GitHub or portfolio link** to any project you can show. Many forms ask for one.

## Candidate profile

Claude answers screener questions and writes notes from this profile, so make it complete and honest. Replace every bracket.

| Field | Your answer |
| --- | --- |
| Name, city, phone, email | [Name], [City], [+91 …], [email] |
| LinkedIn / GitHub / portfolio | [links] |
| Current role and company | [Job title] at [Company], since [Month Year] |
| Total experience | [X years] |
| Target roles | [the 3–4 job titles you're targeting] |
| Second track (optional) | [another role you'd accept] |
| Preferred locations | [Remote, City A, City B …] |
| Current CTC | [X LPA] |
| Expected CTC | [default for metros], [default for home city / startups], "negotiable" yes/no |
| Notice period / last working day | [e.g. immediate joiner, or relieved on DD Mon YYYY] |
| Offer in hand? | [yes/no; never state the amount unless you decide to] |
| Skills with honest years | [Tool – years], e.g. Tool A – 3, Tool B – 1, Tool C – basic |
| Skills you do NOT have | [tools, methods or certifications you haven't used] |
| Education | [Degree, university, year, score if asked] |
| Deal-breakers | [e.g. no 6-day weeks, no bonds, minimum CTC] |

The "skills you do NOT have" line matters as much as the rest: it stops Claude from claiming them and lets it flag gaps in each job.

## Ground rules

These rules are non-negotiable. They keep applications honest and keep you in control of anything that can't be undone.

**Honesty**

- Never claim a skill, tool, certification or number of years the candidate doesn't have. If a job requires it, say it's a gap.
- Screener answers use real experience only. Round time up only if the candidate agrees.
- If the candidate asks to fake an answer, decline and offer an honest version that still sells them.

**Consent before anything final**

- Each final "Submit", "Send application" or consent click needs a fresh, explicit yes from the candidate.
- Stop and ask on any new screener question Claude hasn't seen an approved answer for.
- **Never enter expected CTC without asking.** Use the approved defaults only after they're agreed.
- Emails are always **drafts**. The candidate sends them.

**Things only the candidate does**

- Passwords, OTPs, CAPTCHAs, "verify you are human" checks and account creation.
- Don't repeat OTP codes from emails in chat.

**Privacy**

- Never store or type government ID numbers or bank details.
- Decline non-essential cookies on every site.
- Don't mention the candidate's offer amount or personal situation unless they say so.

**Hygiene**

- Always attach or upload the CV as a **PDF**.
- Name files professionally, e.g. `Firstname_Lastname_Role_Resume.pdf`, never after a company you applied to.
- Update the tracker every time something changes.

## Daily workflow

A good day is: check email, chase live leads, then a focused batch of well-matched applications. Pushing live interviews forward beats sending 50 new applications.

1. **Morning email check.** Claude reads new mail and reports only what needs action: interview invites, HR replies, assessments, rejections, "complete your application" tasks. Then it updates the tracker.
2. **Chase live leads.** For every company at Interview or HR-contact stage that's been quiet 3+ days, Claude drafts a short follow-up.
3. **Find jobs.** Claude searches 2–3 platforms for roles posted in the last 24–72 hours, removes ones already in the tracker, and returns a short list with links and a fit note for each.
4. **Apply.** The candidate picks; Claude opens each job, reads the description, drafts screener answers, and applies or hands over the link. It stops before every final submit.
5. **Outreach.** For the best 2–3 roles, Claude finds the recruiter or hiring manager and drafts a connection note.
6. **Evening check.** Claude scans confirmations, matches each to a company, and updates the tracker.
7. **Prep.** When an interview lands, Claude builds a prep guide for that company and round.

Useful phrases: "check mails and update the trackers", "find more jobs", "[job link] check this and give me answers", "give me links, I'll apply myself", "draft a follow-up to [company]".

## Finding jobs and judging fit

Search where the roles are fresh, then filter hard: a short list of strong matches gets more calls than a long list of weak ones.

**Where to look**

- **LinkedIn Jobs:** filter "Past 24 hours" or "Past 3 days". Also check recruiter posts in the feed and jobs friends share by DM.
- **Naukri, Hirist, foundit, Instahyre, Cutshort:** strong for Indian companies; Hirist is tech-only.
- **Wellfound:** startups, often remote, often salary shown.
- **Indeed:** many small companies; the connector is fast for quick searches.
- **Company career sites:** search the company's own site, not third-party copies, when you're targeting one employer.
- **Niche searches:** add a domain word to the title, e.g. "[role] fintech", "[role] ERP", "[role] SaaS".

**Fit check Claude does for every job**

- Experience range vs the candidate's years (a gap of 1 year is fine; 3+ is a long shot).
- Required skills the candidate has, and the ones they don't. Several missing must-haves = skip.
- Location and work mode vs preferences. Watch for "on-site only", "6-day week", "local candidates only".
- Salary band if shown, vs expected CTC.
- Posted date; a 2-month-old post may already be filled.
- Already in the tracker? Already rejected by this company recently? Then skip or note it.
- Is it an aggregator repost rather than the real employer?

Claude gives each job a one-line verdict: **Apply**, **Long shot**, or **Skip**, with the reason.

## Applying

Claude can drive most job sites through Chrome; where a site blocks automation, it hands over the link and the answers.

| Channel | How it works | Watch out for |
| --- | --- | --- |
| LinkedIn Easy Apply | Claude fills the steps and stops at Review / Submit | Screener questions; "years of experience" boxes |
| LinkedIn → company site | Claude opens the external site and continues there | New account needed = candidate creates it |
| Naukri | Apply button, then a chatbot screener | Each chatbot question needs an approved answer |
| Indeed Apply | Multi-step form; resume, location, questions, review | Cloudflare "verify you are human" = candidate |
| Wellfound | One box: "What interests you about this company?" | Keep it ~100 words; profile role must be correct |
| Hirist / foundit | Mostly one-click | Occasional CTC question |
| Workday / Greenhouse / Lever / Keka / SuccessFactors | Long forms on the company's portal | Account + email verify by candidate; Workday may add tasks like policy acknowledgements later |
| Email application (from a LinkedIn post) | Claude drafts a short email with the CV PDF attached | Draft only; check the exact address and subject the post asks for |
| Referral | Candidate's contact submits the CV | Ask the referrer which open role fits, not just "any role" |

**Screener answers**

- Keep a running list of approved answers (years per skill, CTC, notice, relocation, work mode) and reuse them.
- Years questions: give real numbers. Round only if the candidate agreed, and never by more than a little.
- Free-text "why us" answers: 3–5 sentences linking the company's product to the candidate's real work, ending with availability.
- "Notice period": say what's true, e.g. "Immediate joiner" or "Relieved on [date]".
- "Current / expected CTC": only after the candidate confirms the figure for that job.

**When a form breaks** (CAPTCHA loop, "please fill proper details", dropdowns that won't stick): stop after 2–3 tries and draft an email to the company's HR instead, with the CV and the details the form asked for.

## Resume tailoring

One strong master CV covers most applications; tailor only for roles you really want. The full step-by-step guide and a ready-to-paste prompt are in [`CV-TAILORING.md`](CV-TAILORING.md).

- **Master CVs:** one per track (e.g. your main role and a second role you'd accept). One page if under 5 years of experience. ATS-safe: no tables, no columns, no images, standard headings.
- **Tailored CV for a target job:** reorder the headline, summary and skills so the job's key words appear first, using only true experience. Ask Claude to run an ATS check (keywords present, one page, readable text).
- **Never add** a tool or method from the job description that the candidate hasn't used. If the gap keeps blocking good jobs, learn it for real and build a small project, then add it.
- **Numbers sell:** items delivered, clients or users served, time or money saved (e.g. "cut a 2-day process to 3 hours").
- **Job-site profiles** should match the CV: title, years, skills with years, notice period, and a short bio. Recruiters filter on these fields.

Short bio template (≈300 characters):

```
[Role] with [X] years in [your area]. Hands-on with [Tool A], [Tool B] and [Tool C]; built [project]. [One honest strength]. Available to join [immediately / from date].
```

## Outreach and follow-ups

A short note to the right person often gets a reply when the portal doesn't. Claude finds the person; the candidate sends.

**Who to contact:** the hiring contact named on the job post, then talent acquisition / HR at that company, then the manager of the team you'd join. On LinkedIn, search "[Company] talent acquisition" and "[Company] [team] manager".

**LinkedIn connection note** (under 200 characters):

```
Hi [Name], I applied for the [Role] role at [Company]. [X] yrs in [skill 1], [skill 2] and [skill 3]. Available immediately. Would love to connect!
```

**Message after they accept:**

```
Thanks for connecting, [Name]! I've applied for the [Role] position. I have [X] years at [Company], working on [one-line summary of real work]. I've also built [project]. I can join [immediately / from date]. Happy to share my CV or have a quick call. Thanks!
```

**Email application** (subject: `Application: [Role] - [Your Name] (Immediate Joiner)`):

```
Dear [Name],

I saw [Company]'s post for the [Role] role and would like to apply. I have [X] years of experience in [areas], using [tools]. [One sentence on a relevant result].

I can join [immediately / from date]. My CV is attached.

Thanks,
[Name] | [Phone] | [LinkedIn]
```

**Follow-up after 3–5 quiet days:**

```
Hi [Name], just following up on my application for [Role] sent on [date]. I'm still very interested and available to join [immediately]. I currently have an offer in hand, so I'd be grateful for an update when you can. Thanks!
```

Tips: free LinkedIn accounts get only a few personalised notes a month; send plain requests without a note and message after they accept. Don't message two people at the same company on the same day.

## Tracker

One row per application, updated after every email check. It stops duplicate applications and shows which leads need chasing. A ready-to-import template is in [`tracker-template.csv`](tracker-template.csv).

| Column | Example |
| --- | --- |
| Date | 2026-01-15 |
| Company | [Company] |
| Role | [Role] (2–4 yrs) |
| Location | Remote / City (hybrid) |
| Source | LinkedIn Easy Apply, Naukri, Indeed Apply, Wellfound, Email to HR, Referral |
| Status | one of the values below |
| Expected CTC | what was entered, if any |
| Notes | salary band, HR name, next step, gaps, dates |

**Status values:** To apply · Applied · Needs your action · Interview · Offer · Rejected · Closed (job removed or filled) · Dropped (decided not to pursue).

**Matching confirmations to rows**

- Indeed and some portals send confirmations without the company name. Claude opens the site's "My jobs / Applied" page to fill in the company.
- LinkedIn sends "your application was sent to [Company]"; Workday, Greenhouse and Keka send their own.
- "Not selected", "position filled" and "job unpublished" emails update the status the same day.
- If a job reappears (reposted), note it in the existing row rather than adding a duplicate.

## Interview prep and offers

When an interview is booked, ask Claude for a prep guide for that company and round. A good guide has:

- **Company brief:** what they build, size, founders, recent news (from a fresh web search).
- **Your pitch:** a 60-second intro and 3 project stories in STAR form, using real numbers.
- **Likely questions** for the round: core concepts of your field, the tools named in the job description, one past project in depth, and a practical or scenario question.
- **Your gaps** from the job description, and an honest answer for each ("I haven't used X; here's how I'd learn it and what's similar that I have done").
- **Assignments:** for a take-home, Claude helps plan the structure and explains every part so the candidate can walk interviewers through it and handle change requests.
- **Logistics:** time to leave, documents to carry, questions to ask them.
- **Puzzles / aptitude** if the company is known for them, with clear step-by-step explanations.

**Offers and timing**

- An offer in hand is leverage: tell other companies "I have an offer and need to decide by [date]" without naming the amount.
- If an offer is lower than current pay, it can be a bridge: join, keep interviewing, and check the probation notice clause.
- Follow up on silent "we'll let you know by Monday" promises with a call first, then a short message, then a polite email.
- Don't send personal documents to a new employer before checking what's safe to share.

## Lessons learned

- **Quality beats volume.** 8–10 well-matched applications with a note to HR beat 50 blind ones.
- **Location fields auto-reject.** If the portal asks for a location, pick a city where the company has an office and answer "willing to relocate" if true; a small home town can cancel the application automatically.
- **Fix job-site profiles first.** A wrong role on a profile makes every application look off-target. Keep the title, years and skills current.
- **The same gap keeps appearing.** If 3+ good jobs ask for the same missing skill, learn it properly and add a small project, rather than claiming it.
- **Silence is normal in holiday months.** Plan for slow replies in late December.
- **Forms break.** Some career forms loop on CAPTCHA or reject valid inputs. Two or three tries, then email HR.
- **Check before re-applying.** Some companies reject a second application to the same role; look in the tracker first.
- **Keep live leads warm.** A polite follow-up after 3–5 days, then once more a week later, is enough.
- **Look after the candidate.** Job hunting is stressful. Claude should give a clear plan for the next day rather than more tasks late at night.
