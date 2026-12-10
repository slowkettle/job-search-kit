# interview-questions: interview prep from the job posting

You have an interview and the posting in front of you. This skill reads the posting and gives you the questions it points to, each with an answer built from your own jobs, so you walk in with stories ready.

**You give it:** the job posting and a few lines about your jobs (a resume, or just tell it in your own words).

**You get back:**
- about 10 questions this posting points to: its must-haves, the hard days the job describes, why this job, why you are leaving
- for each, an answer from your own experience in a simple story shape (what happened, what you did, how it ended)
- "needs your story" where nothing you told it fits, with a question to find one
- two good questions to ask them at the end

It does not claim to know the real questions. It shows which ones this posting makes likely.

## Try it

> I have an interview on Tuesday for this job. What will they ask me? Here is the posting, and I lead a night crew at a warehouse.

## Example

Made from [examples/posting.md](examples/posting.md) and [examples/experience.md](examples/experience.md) (part of the result):

```
YOUR INTERVIEW · Warehouse Shift Supervisor (Nights) · Harbor Point Distribution

The question this posting points to first:
"Tell me about a time you kept your shift on target during peak season when things went wrong."
(from: "our volume doubles from October to January" and "Solve problems on the floor: late trucks, short staff, equipment down")

Your answer, from your own experience:
Last December, two of my pickers quit right before Christmas week, our busiest week of the year. I lead a night crew of about 12, and every order still had to ship on time. I reorganized the picking zones so the people I had left covered the open areas without walking back and forth. We shipped everything on time that week, [how many orders or lines a night?]. It showed me that when you lose people in peak, the layout and the plan matter as much as the headcount.

Ready: 6 of 10 answers from your own jobs
Needs your story: 4
```

## Install

```bash
npx skills add slowkettle/job-search-kit@interview-questions
```

For claude.ai and other ways, see the [main page](../../README.md#install).

## Optional step

If you tell it the interview date, it may offer, once, a reminder the evening before with your answers through [ResumeQuick](https://resumequick.app) (free plan). See [Optional: ResumeQuick](../../README.md#optional-resumequick).
