# linkedin-rewrite: rewrite your LinkedIn profile so recruiters find you

Recruiters search LinkedIn by words: job titles, skills, tools. If your profile does not use the words for the job you want, it does not come up. This skill rewrites your profile for one target job, using only what your experience backs.

**You give it:** your LinkedIn profile (copied text or the PDF from "Save to PDF") and the job you want.

**You get back:**
- a new headline (under 220 characters)
- the first lines of About, the part people see before "see more"
- your job descriptions rewritten, before and after side by side
- the search words now on your profile, and questions about the ones your experience might back but the profile does not say yet

Words your experience does not back never go into the text or the skills list. They become questions.

## Try it

> Rewrite my LinkedIn. I want to work as a Customer Success Manager. Here is my profile.

## Example

Made from [examples/profile.md](examples/profile.md), target job Customer Success Manager (part of the result):

```
LINKEDIN REWRITE · for Customer Success Manager

Headline
Before: Customer Service Representative at Brookline Telecom
After:  Customer Service Representative moving into Customer Success · Small business accounts, plan migrations, Zendesk, Salesforce · Austin, TX

First lines of About
Before: Passionate and motivated professional who loves helping people. I am a team player with great communication skills and always go the extra mile.
After:  I have worked with customers for 7 years, the last 4 at Brookline Telecom, where I helped move small business accounts to new plans. I am now looking for a Customer Success role where I can stay with the same customers from onboarding onward.

Search words now on your profile:
+ Customer Success  + Account migration  + Small business accounts  + Salesforce  + Zendesk
```

## Install

```bash
npx skills add slowkettle/job-search-kit@linkedin-rewrite
```

For claude.ai and other ways, see the [main page](../../README.md#install).

## Optional step

At the end it may offer, once, to look on job boards for open postings for the job you want through [ResumeQuick](https://resumequick.app) (free plan). See [Optional: ResumeQuick](../../README.md#optional-resumequick).
