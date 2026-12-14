# Job Tracker – Rust Job Agent + Dashboard (PWA)

> © 2026 Sandeep Miriyala. Licensed under [Creative Commons Attribution-NonCommercial 4.0 International](LICENSE). Commercial use requires separate permission.

Four times a day (around 10 AM, 1 PM, 4 PM and 8 PM IST) a GitHub Action runs a **Rust** agent that:

1. Uses **Groq web search** to find publicly indexed job listings on **LinkedIn, Naukri, Indeed, Foundit, Instahyre, Glassdoor, Hirist**, remote job sites and company career pages. It does not call job-board APIs or fetch job-board pages directly.
2. Removes duplicates, irrelevant and old postings (older than 10 days), and keeps history from earlier runs.
3. Scores every new job against your profile (keywords + Groq AI) with a reason and missing skills.
4. Writes a **cover letter / application email** for the best new jobs (score 60+), and picks up a **recruiter email** when the posting shows one.
5. Publishes your dashboard to GitHub Pages.

The dashboard tracks **Not applied, Applied, Applied today, Interviews, Offers, Rejected**, shows applications per day, jobs by source, and opens each cover letter ready to copy or send from your email app. It installs as an app (PWA) and works offline.

You apply yourself – the agent never logs in to any site or applies for you.

## Personal, educational, non-commercial project

This is an independent personal project created for learning and experimentation. It is developed outside my working hours and is not created for, on behalf of, or at the direction of my employer. It is not affiliated with or endorsed by my employer, and it is not intended to interfere with my employment or work responsibilities.

At present, I do not use this project to sell products or services, charge for access, or otherwise earn revenue. The project is licensed under CC BY-NC 4.0; commercial use of material covered by that license requires separate permission from its rights holder. This is a statement of the project's current purpose and licensing intent, not a guarantee about how any law, employment agreement, or workplace policy applies.

I intend to use personal resources only and keep employer-owned code, equipment, accounts, credentials, confidential information, and other proprietary materials out of this project. Personal-time development or a non-commercial purpose does not by itself determine ownership or resolve contractual obligations. Review applicable employment/IP agreements and workplace policies; seek qualified legal advice if uncertain. The license applies only to material I have the right to license; it does not grant rights to job listings, third-party content, trademarks, or dependencies. This project is source-available under a non-commercial license, not an OSI-approved open-source license.

See [Project Purpose, License, and Use](docs/project-purpose-and-use.md) for additional context on job listing sources, privacy, scheduled workflows, and limitations.

---

## Setup

1. **Groq key (free):** https://console.groq.com → API Keys → Create API Key.
2. **Private CV access:** Create a fine-grained GitHub token with access only to [`sahuavinash/job-finder-resumes`](https://github.com/sahuavinash/job-finder-resumes) and **Contents: read-only** permission. Add it under **Settings → Secrets and variables → Actions → New repository secret** with the name `RESUME_REPO_TOKEN`.
3. **Groq secret:** Add the Groq key under **Settings → Secrets and variables → Actions → New repository secret** with the name `GROQ_API_KEY`. Never put either token in `profile.json`.
4. **Pages:** Settings → Pages → Source: **GitHub Actions**. Use a public repository, or a private repository if GitHub Pages is available for your plan/organization.
5. **First run:** Actions → **Job Agent** → Run workflow (first run ~3–5 min while Rust compiles; later runs are faster thanks to caching).
6. Open `https://sahuavinash.github.io/job-finder/` → **Install app** (Android/desktop) or Share → Add to Home Screen (iPhone).

For local runs, install Rust/Cargo first using [Rustup](https://rust-lang.org/tools/install/), then restart the terminal or run `source "$HOME/.cargo/env"`. PDF extraction needs `pdftotext`; DOCX extraction needs `unzip`.

### Search with multiple CVs

Put the CV files you want to search for in `Resume/` for local runs. PDF, DOCX, TXT, Markdown and RTF files are supported. The agent creates one candidate profile per file, derives that candidate's skills and experience, rotates candidate-specific web searches, scores each job against the matching CV, and writes a cover letter for that candidate. The dashboard has a **CV** filter so results and application tracking can be viewed separately.

The default input directory is `Resume` when it exists, otherwise `cvs`; set `CV_DIR` to override it. PDF files require `pdftotext` and DOCX files require `unzip`. If the directory is absent or empty, the existing `profile.json` flow is used unchanged. CV text is only sent to Groq for matching and is not written into `site/jobs.json`; local CV files are ignored by Git in this public repository.

For the public GitHub repository, the deployed workflow reads CVs from the separate private repository `sahuavinash/job-finder-resumes`. It checks out only that repository's `Resume/` folder into the runner and never commits the CV files to this public repository. The workflow needs a fine-grained GitHub token with **Contents: read-only** access to the private resume repository, saved in this repository as the `RESUME_REPO_TOKEN` Actions secret.

### Target roles

The current profile targets **Senior Product Manager**, **Principal Product Manager**, **Group Product Manager**, **Technical Product Manager**, and **AI Product Manager** roles. The explicit `target_roles` setting takes priority over role titles inferred from an engineering CV, and non-product-manager job titles are filtered out. Update `target_roles`, `good_titles`, and `searches` in `profile.json` if you want to change the role focus.

### Deploy and keep it running

The deployed version runs on GitHub Actions and publishes the generated `site/` folder to GitHub Pages. A folder that exists only on your Mac is not visible to a GitHub Actions runner.

1. Keep the CV files in the private repository `sahuavinash/job-finder-resumes/Resume/`. For local runs, they can also remain in this repository's ignored `Resume/` folder.
2. Create a fine-grained GitHub token with access only to `sahuavinash/job-finder-resumes`, with **Contents: read-only** permission. In this public repository, open **Settings → Secrets and variables → Actions**, choose **New repository secret**, and add it as `RESUME_REPO_TOKEN`.
3. In the same repository, add the Groq key as the `GROQ_API_KEY` Actions secret. Never put either token in `profile.json`.
4. Open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. This is the publishing source used by the existing workflow. See [GitHub's Pages workflow setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
5. Open **Actions → Job Agent → Run workflow** once. Confirm the run completes and open the Pages URL shown in the deployment/environment output. For this repository it will normally be `https://<owner>.github.io/job-finder/`.
6. Leave the **Job Agent** workflow enabled. It checks hourly from roughly 10:11 AM to 11:11 PM IST, but runs the agent once in each of the four daily slots: around 10 AM, 1 PM, 4 PM and 8 PM IST. It reads the previous `jobs.json`, searches only the current slot's CVs/queries, and redeploys the dashboard.
7. Check **Actions → Job Agent** after the first scheduled day. If a run fails, open the failed step; common causes are a missing secret, an expired token, Pages not enabled, an invalid profile, or CV files not present in the private repository.

GitHub can automatically disable scheduled workflows in public repositories after 60 days without repository activity. Re-enable the workflow in **Actions** or push a small maintenance commit if that happens; see [GitHub's workflow enable/disable guidance](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows).

For a local run using the CVs already in this workspace, set the key in your shell and run:

```sh
CV_DIR=Resume GROQ_API_KEY=your_key cargo run --release --manifest-path agent/Cargo.toml
```

## Project structure

| Path | What it is |
|---|---|
| `agent/src/main.rs` | The Rust agent (search, scoring, cover letters, history) |
| `agent/Cargo.toml` | Rust dependencies |
| `profile.json` | **Your settings** – name, email, target roles, search lines, skills, limits. `phone` is optional; leave it out to keep your number off the public dashboard |
| `Resume/` | Local input folder for CVs; deployed CVs live in the separate private `job-finder-resumes` repository |
| `cvs/` | Backward-compatible fallback input folder; see `cvs/README.md` |
| `.github/workflows/fork-report.yml` | Daily email listing who forked or starred the repo (needs `GMAIL_USER` and `GMAIL_APP_PASSWORD` secrets) |
| `site/index.html` | Dashboard (tracker, charts, cover letters) |
| `site/sw.js`, `site/manifest.webmanifest`, `site/icons/` | PWA (install + offline) |
| `.github/workflows/job-agent.yml` | Hourly check → runs the agent once per time slot, then deploys |
| `.github/workflows/quality.yml` | Formatting, tests, Clippy and dependency security audit |

## Change what it searches for
Edit `profile.json` → `searches`. Each run uses `searches_per_run` lines (default 2) and moves on to the next lines in the following run, so all configured search lines are covered on a rotating schedule while staying inside Groq's free daily tokens. Write them like Google searches, e.g. `site:naukri.com .NET technical lead Hyderabad`.

When the local `Resume/` or `cvs/` folder, or the deployed private resume folder, contains files, the configured search lines provide portal and remote hints while the role, skills and location are taken from each CV. Up to `searches_per_run` CVs are searched per run, rotating through the folder across runs.

## How the schedule works
GitHub often runs cron jobs late or skips them. So the workflow checks **every hour from 10:11 AM to 11:11 PM IST**. Each check reads the run log in your live `jobs.json` and runs the agent only if the current slot hasn't run yet today:

| Slot | IST window |
|---|---|
| 0 | 10:00 AM – 12:59 PM |
| 1 | 1:00 PM – 3:59 PM |
| 2 | 4:00 PM – 7:59 PM |
| 3 | 8:00 PM – 11:59 PM |

If GitHub drops one trigger, the next hour catches up. A skipped check takes a few seconds. **Run workflow** always runs, and counts as that slot's run.

## Where jobs come from
- **Job portals** (Groq web search): LinkedIn Jobs, Naukri, Foundit (Monster India), Indeed, Shine, TimesJobs, Instahyre, Glassdoor, Hirist, iimjobs, Cutshort and company career pages.
- **HR / recruiter hiring posts on LinkedIn**: searches like `site:linkedin.com/posts #hiring .NET lead Hyderabad`, with hashtags #hiring, #hiringnow, #immediatejoiners, #jobopening, #dotnetjobs, #genaijobs. The recruiter's email is picked up when the post shows one.
- **Google Alerts** (free, uses no AI tokens), see below.
- **Remote job sites** (open to India): Wellfound, Turing, Uplers, Arc.dev, We Work Remotely, Himalayas and RemoteOK. These are found through public web search only; one is searched each day in the 8 PM run, as a third search. Any search line containing `remote` (and not `linkedin`) goes into this group.

**Every run includes a LinkedIn search** (LinkedIn Jobs or HR hiring posts) plus one other portal. Lines containing `linkedin` take turns on their own, and the other portals take turns separately.

**Why LinkedIn shows fewer jobs than Instahyre or Glassdoor:** LinkedIn hides most job pages from search engines unless you're logged in, so AI web search sees only some of them. The agent doesn't log in to LinkedIn or scrape it (that's against LinkedIn's terms and gets blocked). To get more LinkedIn jobs, add Google Alerts for LinkedIn (see below). They're free and use no AI tokens.

LinkedIn **groups** and the logged-in **hashtag feed** need a LinkedIn login, so no tool can read them automatically. Public hiring posts that search engines index are found through the searches above.

### Add Google Alerts (recommended)
1. Go to https://www.google.com/alerts and type a search, e.g. `".NET" "technical lead" hiring Hyderabad`.
2. **Show options** → How often: *As-it-happens* · Sources: *Automatic* · Region: *India* · **Deliver to: RSS feed** → **Create alert**.
3. Click the RSS icon next to the alert and copy its address.
4. Paste it into `profile.json`:
   ```json
   "alert_feeds": [
     "https://www.google.com/alerts/feeds/1234567890/9876543210"
   ],
   ```
Add up to 10 alerts. Good ones:
- For safety, the agent accepts only HTTPS Google Alerts feed URLs (`www.google.com/alerts/feeds/`) and does not follow redirects.
- `site:linkedin.com/jobs ".NET" lead Hyderabad` (LinkedIn job pages)
- `site:linkedin.com/posts hiring ".NET" Hyderabad` (HR hiring posts)
- `#hiring ".NET" Hyderabad`
- `"GenAI engineer" hiring India`
- `"LangChain" jobs Hyderabad`

(Google Jobs, the job box in Google search, has no free feed, so Google Alerts is the free way to get Google results.)

## Only relevant jobs
`require_skill_match: true` drops any job whose title and summary mention none of your `core_skills` or `ai_skills`. This removes results like building architects, interior designers, sales and writing jobs. Set it to `false` to keep everything.

## Only recent jobs
- `max_post_age_days` (default **10**) in `profile.json`: jobs posted earlier are dropped, both new ones and ones already on the dashboard. "3 days ago" style dates are turned into real dates.
- `keep_days` (default **10**): jobs are removed 10 days after they were first found. Your Applied / Interview counts stay, because they're saved in your browser.
- Dates like `2026-12-04`, `4 Dec 2026`, `Dec 4, 2026`, `04/12/2026` and `3 days ago` are all understood.
- Jobs with no posting date are kept, because their age can't be checked.

## Dashboard filters
- The dashboard opens on **Last 10 days** so previous searches remain visible. Use **Today** or **Posted on** to narrow the list to a specific date.
- The date filter applies to **To apply** and **All**. The Shortlisted, Applied, Interview, Offer and Rejected tabs always show every job.
- **Min score:** type a number or drag the slider. Your choice is remembered on that device. The starting value is `dashboard_min_score` in `profile.json`.
- **Sort:** *Newest posted* (default) or *Best match*.
- **Cards / Table:** the table view is a sortable grid. Click any column header (Posted, Score, Job title, Company, Location, Source, Status) to sort; click again to reverse.
- Clicking the **Posted today** card jumps to today's jobs.

## Tracker data
- Your statuses (Applied, Interview…) and edited letters are saved in the browser on each device.
- Use **Backup** to download them and **Restore** on another device.

## Privacy
- Your dashboard and its `jobs.json` are **public web pages**, and they include the cover letters. Moving CVs to a private repository does not make the published dashboard private.
- The dashboard includes candidate names and CV file names so results can be filtered; it does not publish the extracted CV text.
- `profile.json` is committed to this repository. In a public repository, its name, email and search preferences are public too; remove anything you do not want published.
- The CV PDFs are stored in the separate private `job-finder-resumes` repository and are not part of this public repository's history after the cleanup.
- The agent sends the profile summary and job details to Groq for scoring. Cover-letter requests also include the candidate name and contact details configured in `profile.json`. Keep `GROQ_API_KEY` in GitHub Actions secrets, never in the profile.
- Leave `phone` out of `profile.json` (the default). Cover letters then end with your name and email only. Each run also removes any phone number found in saved cover letters.
- Add your phone number by hand when you send an application.

## Good to know
- One day uses about 8 web searches. When `gpt-oss-120b` reaches its daily limit the agent switches to `gpt-oss-20b`; scoring and letters run on Qwen to save search tokens. If every model hits a limit, the run continues with keyword scores.
- AI web search can occasionally return an old or filled posting. Check the original job page before applying.
- Recruiter emails appear only when the posting itself shows one – the agent never guesses emails.
- GitHub pauses schedules after 60 days with no commits. You'll get an email; re-enable it in the Actions tab, or push any small change.
- `experience_years` can be a decimal, e.g. `14.5`.


Icons: YuktAI brand mark.

---
© 2026 Sandeep Miriyala · [CC BY-NC 4.0](LICENSE)
