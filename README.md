# Glassdoor Scraper - Reviews, Jobs, Salaries, AI Analysis

Glassdoor reviews in every language (not only English), jobs with every filter, salaries, interviews, benefits, Community posts, company contacts and an AI pain-point report with quotes checked against the reviews. Compare companies side by side. No login.

**[Run it on Apify](https://apify.com/pomlabs/glassdoor-reviews-scraper?utm_source=github&utm_medium=readme&utm_campaign=glassdoor-reviews-scraper)**: no install, free credit on a new Apify account.

Everything public on Glassdoor in one Actor, without login:

- **Companies:** reviews **in every language they were written** (not only English), ratings, CEO approval, interviews, salaries in local currency, benefits with **each benefit review one by one**, open jobs, offices, photos, community posts, ratings by gender, race and other groups, and the company's contacts (e-mails, recruiter e-mails, phones, social profiles, careers page).
- **AI pain-point analysis:** what employees complain about, ranked by severity, with how many reviews say it, the trend, who says it, and **real quotes checked against the review they came from**; plus strengths, attrition signals, quick wins and a 0-100 risk score. In the language you choose, from reviews in any language.
- **Review digest (no AI, free):** rating by star, month and year, current vs former employees, last 90 days vs before, weakest and strongest area, employer response rate, most mentioned words in pros and cons.
- **Jobs:** job search with every Glassdoor filter, full description, salary range, skills, education, apply link, company profile in each job, profile match against your skills, salary benchmark per job, deep search through related titles, and re-check of known job ids (still open?).
- **Community (Fishbowl):** bowls, posts and comment threads.
- **Company search, salary benchmark** (p10-p90 for any job title and place) and **company comparison** side by side.

Glassdoor's own site (and most scrapers) ask only for English reviews: for Nubank that is **468 of its 4,985 reviews**. This Actor finds the language with the most reviews and returns them: **4,167 reviews in Portuguese** for Nubank.

## Why this one

- **Every language, not just English.** `reviewLanguage: auto` picks the language with the most reviews; `all` returns every language; or pick one.
- **AI analysis you can check.** Each quote in the report carries the review id and link, and `verified: true` when its words are really in that review (24 of 24 in our Amazon test with 250 reviews).
- **Monitoring:** `onlyNewReviews` returns only the reviews that appeared since your last run, per company. Schedule it daily or weekly.
- **Jobs with everything:** posted within, job type, seniority, remote / hybrid / on-site, Easy Apply, salary range, company rating, size, sector, job function, radius, sort, keyword in the title, **posted by the employer or by a staffing agency**, exclude companies or job ids, deep search, profile match and salary benchmark.
- **Compare companies:** ratings side by side, which company leads in each area, and the pay of a job title at each one.
- **Name, link or id:** `Nubank`, `https://www.glassdoor.com/Reviews/Nubank-Reviews-E827975.htm` or `827975`.

## Modes

| `mode` | What you get |
|---|---|
| `companies` (default) | A company row, then the sections you pick in `include` |
| `jobs` | Job listings for `keywords` (or Glassdoor search links) and `location`, or the status of `jobIds` |
| `community` | Bowls (`consulting`), Community post links, or the posts about each company in `companies` |
| `searchCompanies` | Companies in the directory for `searchKeyword` and `location` |
| `salaryBenchmark` | Pay percentiles for each of `jobTitles` in each of `salaryLocations` |
| `compare` | The `companies` side by side, plus the salary of `jobTitle` at each |

## What you get

**Company row:** name, website, logo, headquarters, size, revenue, type, founded year, stock ticker, industry, sector, description, mission, counts, CEO, awards; ratings (overall and 6 categories, CEO approval, recommend to a friend, business outlook) with the distribution by star and the industry benchmark; reviews available in each language; and, when selected: benefits, offices with address, photos, culture ratings by group, contacts, the review digest, interview statistics.

**Review:** id and link, title, pros, cons, advice to management, rating and 6 sub-ratings, date, job title, location, employment status, current or former, years employed, recommends, CEO opinion, business outlook, helpful votes, employer reply, language.

**Benefit review** (`include: benefitReviews`, set `maxBenefitReviews` and `benefitsSince`): id, rating, comment, job title, current or former employee, place, date, helpful votes, total benefit reviews of the company in that country.

**Interview:** job title, date, difficulty, experience, outcome, how the candidate got it, the process and the questions.

**Salary row:** job title, count, pay period, currency, base and additional pay percentiles. **Salary benchmark:** base, additional and total pay p10, p25, median, p75, p90, number of salaries, confidence, and optional recent individual reports.

**Job:** title, company, location with coordinates, salary (text, range, median, per year, estimated or employer-given), date, job types, remote, hybrid, Easy Apply, sponsored, link, apply link, snippet, full description, skills, education, years of experience, attributes, company rating and profile (website, size, revenue, industry, CEO, ratings); and on request `matchScore`, `matchedSkills`, `missingSkills`, `salaryBenchmark`, `stillOpen`.

**Community:** bowl (name, members, posts), post (text, author, date, reactions, comments count, link) and comment (text, author, date, likes, replies).

**AI analysis:** `summary`, `complaintThemes` (theme, category, severity 1-5, reviewsMentioning, trend, whoSaysIt, evidence quotes), `strengths`, `attritionSignals`, `quickWins` (action, why, effort), `managementAndLeadership`, `compensation`, `riskScore`, `riskReason`, `reviewsAnalyzed`.

## Input examples

```json
{"companies": ["Nubank"], "include": ["reviews", "ratings", "insights", "aiAnalysis"], "maxReviews": 200, "aiLanguage": "en"}
```

```json
{"mode": "jobs", "keywords": ["data analyst"], "location": "London", "daysOld": "7", "workplace": "hybrid", "resumeKeywords": ["SQL", "Power BI"], "salaryBenchmark": true, "maxJobs": 100}
```

```json
{"mode": "compare", "companies": ["Nubank", "Itaú Unibanco", "Banco Inter"], "jobTitle": "Software Engineer"}
```

## Output examples

AI analysis (Nubank, 60 reviews in Portuguese, report asked in Portuguese; shortened):

```json
{
  "type": "aiAnalysis",
  "company": {"id": 827975, "name": "Nubank"},
  "riskScore": 38,
  "complaintThemes": [
    {"theme": "Retorno ao trabalho presencial / modelo híbrido", "category": "work_life_balance", "severity": 5, "reviewsMentioning": 24, "trend": "rising",
     "evidence": [{"quote": "...", "reviewId": 106380834, "reviewLink": "https://www.glassdoor.com/Reviews/Employee-Review-Nubank-E827975-RVW106380834.htm", "verified": true}]}
  ],
  "quickWins": [{"action": "Flexibilizar a política presencial...", "why": "Retorno ao presencial", "effort": "low"}],
  "reviewsAnalyzed": 60,
  "status": "ok"
}
```

Review:

```json
{
  "type": "review",
  "company": {"id": 827975, "name": "Nubank"},
  "language": "por",
  "id": 106380834,
  "title": "Ambiente agradável, mas liderança sem preparo",
  "pros": "Beneficios, cultura de desenvolvimento e oportunidades de carreira",
  "cons": "Lideranças sem preparo para liderar",
  "rating": 5.0,
  "date": "2026-11-19",
  "job_title": "Analista em Squads de CX, Qualidade e Segurança",
  "recommends_company": true,
  "status": "ok"
}
```

Errors (unknown company, blocked request, job not found) come as a row with the reason and are not charged.

## Pricing

- **$0.04 per 1,000 reviews**, benefit reviews, interviews or salary rows; **$0.0009 per company** row (profile, ratings, benefits, offices, photos, culture, review digest).
- **$0.10 per 1,000 jobs.**
- **$0.0043 per Community bowl, post or comment.**
- **$0.045 per AI pain-point analysis** (one per company, only when delivered).
- **$0.0009 per company with contacts found** (nothing found is free).

Less on higher Apify plans. 100 reviews of one company with the AI analysis: about $0.05.

## Notes

- Glassdoor has no public API since 2021. This Actor reads only public data, without login.
- The AI analysis reads up to the 200 most recent reviews scraped in the run.
- Salary reports (`includeSalaryReports`) sometimes fail on Glassdoor's side; the benchmark still comes, with the error in `recentReportsError`.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~glassdoor-reviews-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "companies", "companies": ["Nubank"], "include": ["reviews", "ratings"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/glassdoor-reviews-scraper").call(run_input={"mode": "companies", "companies": ["Nubank"], "include": ["reviews", "ratings"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add glassdoor-reviews-scraper "https://mcp.apify.com?tools=pomlabs/glassdoor-reviews-scraper" -t http
```

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=glassdoor-reviews-scraper)
