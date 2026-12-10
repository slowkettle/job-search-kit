# Job Search Kit: free Claude skills for your resume, LinkedIn and interview prep

Four free Claude skills for job seekers. Paste a job posting, your resume or your LinkedIn profile, and get a clear result you can use the same day.

Works with Claude (claude.ai, the Claude apps, Claude Code) and any AI app that reads the [Agent Skills](https://agentskills.io) format, such as Cursor and Codex. Works for any kind of work: nurse, cashier, driver, electrician, teacher, designer, engineer.

| Skill | You give it | You get back |
|---|---|---|
| [why-no-reply](#why-no-reply) | a job posting and your resume | why this resume gets no reply for this job |
| [linkedin-rewrite](#linkedin-rewrite) | your LinkedIn profile and the job you want | a profile with the words recruiters search for |
| [interview-questions](#interview-questions) | a job posting and a few lines about your jobs | about 10 likely questions, answered from your own experience |
| [resume-from-everything](#resume-from-everything) | an old resume, LinkedIn, notes, a voice note | one clean resume |

## The skills

### why-no-reply

You send applications and nobody calls back. This skill reads your resume next to one job posting the way a recruiter screens it and tells you what they do not see: a verdict (Likely a call, Maybe, Likely skipped), the requirements your resume does not show, and one line rewritten in the posting's words.

> "Why does nobody call me back for this job?" and paste the posting and your resume.

```bash
npx skills add slowkettle/job-search-kit@why-no-reply
```

[Example and details](skills/why-no-reply/)

### linkedin-rewrite

Recruiters search LinkedIn by words. This skill rewrites your headline, About and job descriptions for the job you want, using only what your experience backs, and shows before and after side by side. Words your experience does not back become questions, not claims.

> "Rewrite my LinkedIn. I want to work as a Customer Success Manager." and paste your profile.

```bash
npx skills add slowkettle/job-search-kit@linkedin-rewrite
```

[Example and details](skills/linkedin-rewrite/)

### interview-questions

Interview prep from the job posting itself. You get about 10 questions this posting points to, each with an answer built from your own jobs in a simple story shape, a note where you still need a story, and two questions to ask at the end.

> "I have an interview on Tuesday for this job. What will they ask me?" and paste the posting.

```bash
npx skills add slowkettle/job-search-kit@interview-questions
```

[Example and details](skills/interview-questions/)

### resume-from-everything

Your work history is spread across an old resume, LinkedIn, reviews and what you remember. This skill merges all of it into one resume. Where your sources disagree, it shows both versions, like `[Jul 2018 or 2017?]`, instead of guessing, and asks up to 5 questions about the gaps.

> "Make me a resume from these." and attach your old resume and LinkedIn PDF.

```bash
npx skills add slowkettle/job-search-kit@resume-from-everything
```

[Example and details](skills/resume-from-everything/)

No posting or resume at hand? Each skill has made up examples in its `examples/` folder.

## Install

### npx skills (Claude Code, Cursor, Codex and others)

One skill: use the command under it above. To choose from the list of four:

```bash
npx skills add slowkettle/job-search-kit
```

The [skills CLI](https://github.com/vercel-labs/skills) finds the AI apps on your computer and asks where to install. Run from a script or from inside an AI app, this command installs all four.

### claude.ai and the Claude apps

1. Download the skill's `.zip` from [Releases](https://github.com/slowkettle/job-search-kit/releases/latest). One file per skill.
2. In Claude, open **Customize → Skills**, choose **Create skill → Upload a skill** and pick the `.zip`.

Skills need code execution turned on in your Claude settings.

### Copy the folder

```bash
git clone https://github.com/slowkettle/job-search-kit.git
cp -r job-search-kit/skills/why-no-reply ~/.claude/skills/
```

For other apps, copy the folder from `skills/` to where the app keeps skills.

## Questions

**What is a Claude skill?**
A folder with instructions (`SKILL.md`) that Claude reads when your request matches it. You do not call it by name: ask in your own words and Claude uses the skill.

**Do I need Claude Code or a terminal?**
No. On claude.ai and in the Claude apps, upload the `.zip` from Releases. The `npx` command is for Claude Code, Cursor, Codex and similar apps.

**Is it free?**
Yes. The skills are MIT licensed and need no account.

**Will it make up experience to look better?**
No. The skills only use what you give them. If a requirement is missing, they ask you or leave a placeholder like `[how many?]`.

**Does it work in other languages?**
Yes. Write in your language and the skill answers in it.

**Is it only for tech jobs?**
No. The examples are a store manager, a warehouse supervisor, a dental assistant and a customer service rep.

## Your data

The skills are plain text instructions. They run no scripts, have no hooks and send nothing anywhere by themselves. What you paste stays in your conversation with your AI app.

## Optional: ResumeQuick

Each skill is complete without any account. At the end of a result, a skill may offer one extra step through [ResumeQuick](https://resumequick.app), a job search service with a free plan, for things a chat cannot do on its own:

| Skill | Optional step |
|---|---|
| why-no-reply, linkedin-rewrite | look on job boards for open postings for your resume or target job, and keep looking every week |
| interview-questions | remind you the evening before the interview, with your answers |
| resume-from-everything | save the resume as a PDF in a clean template, with a link you can send |

- It is offered once, never required, and runs only after you say yes.
- If you connect it, your resume and the data that step needs are stored in your ResumeQuick account. Privacy policy: https://resumequick.app/en/privacy
- On the free plan: 1 resume, unlimited PDF downloads, 1 job search a week.

## Contributing

Found a case where a skill gave a wrong or made up answer? [Open an issue](https://github.com/slowkettle/job-search-kit/issues/new/choose) with what you pasted (remove personal details) and what came back. See [CONTRIBUTING.md](CONTRIBUTING.md).

If a skill helped you, a star helps other job seekers find it.

## License

MIT, see [LICENSE](LICENSE).
