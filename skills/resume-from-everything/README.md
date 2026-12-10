# resume-from-everything: one resume from your old CV, LinkedIn and notes

Your work history is spread across an old resume, a LinkedIn profile, a performance review and what you remember. This skill puts all of it into one clean resume.

**You give it:** anything you have, in any mix: old resumes, a LinkedIn PDF, reviews, portfolio notes, a voice note transcript, or just a description in chat.

**You get back:**
- one resume with a summary, jobs, skills and education
- a "Made from" line listing your sources
- where your sources disagree (a date, a title), both versions in brackets, like `[Jul 2018 or 2017?]`, instead of a silent guess
- up to 5 questions about the gaps

It never invents experience, numbers or dates.

## Try it

> Make me a resume from these. I want to apply for dental office manager jobs.

Then attach your files or paste the text.

## Example

Made from the four files in [examples/](examples/) (the top of the result):

```
YOUR RESUME · for Dental Office Manager

Made from: old CV (2021), LinkedIn (2026), voice note, 2024 performance review

Ana Torres
Dental Office Manager
Lead Dental Assistant with [8 or 9?] years at one family dental practice. Since 2022
I have run the front and back office when the office manager is out. I schedule three
assistants, order all supplies, and changed suppliers to cut supply costs about 15% a year.

Lead Dental Assistant · Desert Smiles Family Dentistry · Jan 2022 to Present
Run front and back office operations when the office manager is out.
Build and manage the weekly schedule for a team of 3 dental assistants.

Open questions: 5
```

## Install

```bash
npx skills add slowkettle/job-search-kit@resume-from-everything
```

For claude.ai and other ways, see the [main page](../../README.md#install).

## Optional step

At the end it may offer, once, to save the resume as a PDF in a clean template, with a link you can send, through [ResumeQuick](https://resumequick.app) (free plan). See [Optional: ResumeQuick](../../README.md#optional-resumequick).
