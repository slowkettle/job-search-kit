# why-no-reply: why your resume gets no reply for this job

You send applications and nobody calls back. This skill reads your resume next to one job posting the way a recruiter screens it, fast and against the must-haves, and tells you what they do not see.

**You give it:** a job posting and your resume (pasted text, a PDF or a link you copied the text from).

**You get back:**
- a verdict: Likely a call, Maybe, or Likely skipped
- the must-haves the posting asks for that your resume does not show, and which of them you may have but did not write
- one line of your resume rewritten in the posting's words, with `[placeholders]` where only you know the number

It never adds experience you did not mention. If a requirement is missing, it asks you.

## Try it

> Why does nobody call me back for this job? Here is the posting and my resume.

## Example

Made from [examples/posting.md](examples/posting.md) and [examples/resume.md](examples/resume.md):

```
WHY NO REPLY · Assistant Store Manager · Northfield Home & Garden

Verdict: Likely skipped
"Experience working with sales and labor targets" appears nowhere, and the top requirement, retail supervision, is only hinted at by the title "Shift Lead".

Not seen in your resume:
✗ "Experience working with sales and labor targets" (ask yourself: have you done this?)
✗ "2+ years of supervisory experience in retail" (no team size, no "supervised")
✗ "Experience building staff schedules (Kronos, UKG or similar)" (reads as "helped", no software named)

Already works:
✓ "Available to work weekends and holidays": you open and close the store on weekends

One line to change:
Before: Helped the manager with weekly schedules
After:  Built the weekly staff schedule for [how many?] associates in [which scheduling software?] with the Store Manager and covered call-outs
```

## Install

```bash
npx skills add slowkettle/job-search-kit@why-no-reply
```

For claude.ai and other ways, see the [main page](../../README.md#install).

## Optional step

At the end it may offer, once, to look on job boards for open postings that fit your resume through [ResumeQuick](https://resumequick.app) (free plan). See [Optional: ResumeQuick](../../README.md#optional-resumequick).
