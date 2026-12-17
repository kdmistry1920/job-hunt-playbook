# Setup: connectors, browser and automation

Everything Claude needs before it can run the playbook, with links. Most of this is a one-time, 10–15 minute setup.

> Features and plan availability change over time. If a link or menu name below has moved, check the [Claude Help Center](https://support.claude.com).

## 1. Claude account

- A Claude account at [claude.ai](https://claude.ai).
- A **paid plan** (Pro or higher) is needed for the Chrome extension and most connectors. On Team / Enterprise plans, your admin may need to enable connectors and the extension first.

## 2. Connectors (Claude's access to your apps)

Open **claude.ai → Settings → Connectors**, click **Connect** next to each one, and sign in with the account you use for job hunting. Guides: [Use connectors](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) · [Get started with connectors](https://claude.com/docs/connectors/getting-started).

| Connector | Needed? | What Claude does with it in this playbook |
| --- | --- | --- |
| **Gmail** | Required | Reads application confirmations, rejections and HR replies; creates reply drafts with your CV attached. ([guide](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors)) |
| **Google Sheets** (or Claude's own Sheets) | Required | Keeps the application tracker and updates it after every email check |
| **Google Drive** | Optional | Finds your CV or other documents stored in Drive |
| **Google Calendar** | Optional | Adds interview slots and reminders |
| **Indeed** | Optional | Fast job searches and job details (search "Indeed" in the Connectors directory) |
| **GitHub** | Optional | Only if you want Claude to read your repos for CV projects or interview prep |

Tips:

- In each chat, check the connectors are switched on: click **+** in the message box → **Connectors**.
- By default Claude asks before acting with a connector. Keep it that way for anything that sends or changes things.
- Claude only creates **drafts** in Gmail in this playbook. You press Send.

## 3. Browser: Claude in Chrome

This is what lets Claude open job pages, read descriptions, fill forms and click Apply on LinkedIn, Naukri, Indeed, Wellfound, Hirist and company career sites, using the sign-ins already in your Chrome.

1. Install the extension from the [Chrome Web Store](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) (more info: [claude.com/chrome](https://claude.com/chrome)).
2. Sign in with your Claude account and pin the extension (puzzle icon → pin "Claude").
3. Grant the permissions it asks for.
4. In claude.ai, turn on the **Claude in Chrome** connector (Settings → Connectors).
5. Read [Use Claude in Chrome safely](https://support.claude.com/en/articles/12902428-using-claude-in-chrome-safely) once.

Full guide: [Get started with Claude in Chrome](https://support.claude.com/en/articles/12012173).

Notes:

- It works in **Google Chrome on a computer**, not on phones.
- Sign in to the job sites yourself before you start. Claude never types passwords, OTPs or solves CAPTCHAs; it pauses and asks you.
- Approve sites as Claude visits them, and decline any you don't want it on.
- The Claude desktop app also has a built-in browser with nothing to install. It has its own sign-ins, separate from your Chrome.

## 4. Files to keep ready

- **CV as a PDF** (one per track). Upload it once in the chat.
- A **GitHub or portfolio link**, if you have one.
- Your filled-in **profile**: copy [`MY-PROFILE.template.md`](MY-PROFILE.template.md) to `MY-PROFILE.md` and fill it in (it stays private).

## 5. Tracker

1. Create a new Google Sheet named `Job Applications`.
2. Import [`tracker-template.csv`](tracker-template.csv) (File → Import → Upload), or ask Claude to create the columns.
3. Give Claude the sheet link in your first message.

## 6. Memory (optional but useful)

Turn on memory in **Settings** so Claude remembers your profile, approved screener answers, CTC defaults and rules across chats. Or keep everything in one long chat or a Project.

## 7. Automation Claude can do for you

| Automation | How | What it does |
| --- | --- | --- |
| **Scheduled email check** | Ask: "Every weekday at 9 AM, check my mail for job updates, update the tracker and tell me what needs action." | Claude creates a scheduled task that runs on its own and reports back |
| **Daily job digest** | Ask: "Every evening, find 10 new [role] jobs posted in the last 24 hours, skip ones in my tracker, and send me links with a fit verdict." | A fresh shortlist without asking each day |
| **Follow-up reminders** | Ask: "Remind me to follow up with [Company] on [date]." | Reminder or scheduled message in the chat |
| **Recorded browser workflows** | In the Chrome extension, record a repetitive flow (e.g. refreshing your profile on a job site) and save it as a shortcut | Claude repeats the steps on request or on a schedule |
| **Auto-filled forms** | Claude in Chrome fills application forms from your profile | You review and approve the final Submit |

What stays manual, always: passwords and OTPs, CAPTCHAs, account creation, the final Submit click, sending emails, and any salary figure you haven't approved.

## 8. Quick test

Paste this in a new chat after setup:

```
Check that you can: (1) read my latest 5 Gmail threads, (2) open my tracker sheet [link] and read the header row, (3) open https://www.linkedin.com/jobs in Chrome and tell me the page title. Report what worked and what didn't.
```

If something fails, Claude will tell you which connector or permission is missing.
