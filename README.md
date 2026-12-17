![Job Hunt Playbook for Claude](assets/social-preview.png)

# Job Hunt Playbook for Claude

A reusable playbook for running a disciplined, honest job search with [Claude](https://claude.ai) as your assistant.

Claude finds fresh jobs, checks fit, helps you apply, drafts outreach, keeps an application tracker from your inbox, and preps you for interviews. You stay in control: every final submit, salary field and email needs your approval, and Claude never invents skills or experience.

⭐ **If this helps your job search, star the repo** so others can find it.

## How it works

```mermaid
flowchart LR
    A[📥 Inbox check] --> B[📊 Update tracker]
    B --> C[🔎 Find fresh jobs]
    C --> D{✅ Fit check}
    D -- Apply --> E[📝 Apply<br/>you approve submit]
    D -- Long shot --> E
    D -- Skip --> C
    E --> F[🤝 Outreach to HR<br/>or hiring manager]
    F --> G[⏰ Follow up<br/>after 3–5 days]
    G --> H[🎯 Interview prep]
    H --> A
```

Every day Claude starts from your inbox, updates the tracker, chases live leads, finds a focused batch of well-matched jobs, and helps you apply and follow up. When an interview lands, it builds a prep guide for that company.

## What's inside

| File | What it is |
| --- | --- |
| [`SETUP.md`](SETUP.md) | One-time setup with links: connectors, Claude in Chrome, tracker, memory, and the automations Claude can run for you |
| [`PLAYBOOK.md`](PLAYBOOK.md) | The full playbook: ground rules, daily workflow, fit checks, applying, outreach templates, tracker, interview prep, lessons learned |
| [`CV-TAILORING.md`](CV-TAILORING.md) | Step-by-step CV tailoring for a specific job: honesty rule, bullet formula, ATS formatting, checklist and a ready-to-paste prompt |
| [`MY-PROFILE.template.md`](MY-PROFILE.template.md) | Fill-in profile: basics, targets, salary, honest skills, ready-made introductions, approved screener answers, STAR stories, gaps. Copy to `MY-PROFILE.md` and keep it private |
| [`starter-prompt.md`](starter-prompt.md) | The prompt to paste into a new Claude chat |
| [`tracker-template.csv`](tracker-template.csv) | Tracker columns, ready to import into Google Sheets |
| [`skill/`](skill/) | The playbook packaged as a Claude Skill you can install |

## Quick start

1. Follow [`SETUP.md`](SETUP.md): connect Gmail and Google Sheets, and install Claude in Chrome.
2. Copy `MY-PROFILE.template.md` to `MY-PROFILE.md` and fill it in (it's git-ignored, so it stays private).
3. Start a new Claude chat, attach your CV (PDF), `PLAYBOOK.md` and `MY-PROFILE.md`, and paste the starter prompt.

Then each day: "check mails and update the tracker", "find more jobs", or paste a job link and ask for help applying.

**Prefer a skill?** Download [`job-hunt.skill`](https://github.com/kdmistry1920/job-hunt-playbook/releases/latest/download/job-hunt.skill) from the [latest release](https://github.com/kdmistry1920/job-hunt-playbook/releases/latest) and upload it as a skill in Claude, if your plan supports skills (see [Claude's help on Skills](https://support.claude.com)). Then just say "start my job hunt".

## Principles

- **Honesty first.** No inflated years, no skills you don't have.
- **You approve everything final.** Submits, salary fields, emails.
- **Quality over volume.** A few well-matched applications with a note to HR beat dozens of blind ones.

Written for the Indian job market (CTC in LPA, sites like Naukri and Hirist), but the workflow works anywhere.

## Contributing

Found a better prompt, a new job site trick or a mistake? See [`CONTRIBUTING.md`](CONTRIBUTING.md). Issues and pull requests are welcome.

## License

© 2026 Kashyap Mistry. Licensed under [CC BY 4.0](LICENSE): free to use, share and adapt with credit.
