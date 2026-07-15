# Job Pipeline -- Full End-to-End Design

No code. This is the blueprint we agree on before a single line gets written.

---

## 0. Objective (exact, no ambiguity)

Every day at **10:10 PM IST**, an email lands in `risheek's inbox` containing:

- **10-12 best India-based SWE openings** posted in the last 24 hours (onsite in India, or hybrid with India office)
- **5-7 best remote SWE openings** posted in the last 24 hours (company abroad, role open to India-based remote)
- If more genuinely good openings exist than the cap, include them all (cap is a floor for quality, not a hard ceiling)
- If zero openings qualify, the email still arrives (confirms the system ran)

**Filters (user-configurable via `config.yml`):**
- YOE range: `0-3` default. A posting qualifies if its stated experience range has any overlap with this (e.g., "2+ years" overlaps 0-3, "5-8 years" does not)
- Minimum salary: `30 LPA` default. Evaluated at company level using the salary flag from `company.md`, not parsed from individual postings (Indian job postings almost never state comp)
- Title allowlist: software engineer, SDE, SWE, backend engineer, frontend engineer, fullstack engineer, platform engineer (configurable)
- Title denylist: staff, principal, director, manager, lead, senior staff, distinguished (configurable)

**What "don't miss a single good opening" means in practice:** the filter errs on inclusion. Borderline matches (title slightly off, YOE ambiguous) get included with a lower rank score rather than excluded. The ranking pushes them below the clear matches, but they still appear in the email in a "Also posted today" section so nothing slips through.

---

## 1. What we reuse (verified, not assumed)

### 1a. career-ops-india (github.com/AnojSKunte/career-ops-india)

Verified just now: 255 companies across Greenhouse (83), Lever (67), Ashby (105) in `portals/india.yml` with working fetcher functions in `scripts/scan.mjs` (Node.js).

**What we take:** The company slug list (`portals/india.yml`). It has 255 verified slugs across three ATS platforms -- more than our 150 across those same three platforms. We merge their slugs with ours: any company in our `company.md` that's also in their list, use their verified slug. Any company only in their list but not ours, add if it passes our salary filter. Any company only in ours, keep and verify the slug ourselves.

**What we do NOT take:**
- Their scanner code. It has bugs: uses `jobPostings` as the Ashby response key, but the actual API returns `jobs` (verified live). Also uses `razorpay` as a Greenhouse slug, but that 404s -- the real slug is `razorpaysoftwareprivatelimited` (verified live). We write our own adapters.
- Their LLM-based scoring (A-F grades). We don't need LLM tokens for what's essentially a regex + lookup table problem.
- Their resume/pipeline/email features. Different scope.

### 1b. ATS public APIs (zero auth, zero cost)

All verified live with `curl` in this session:

| Platform | Date field | Format | Caching | Verified |
|---|---|---|---|---|
| Greenhouse | `first_published` | ISO 8601 (e.g., `2026-07-02T03:24:50-04:00`) | `max-age=0, must-revalidate` -- real-time | Yes |
| Lever | `createdAt` | Unix epoch milliseconds (e.g., `1757916149833`) | No cache headers -- real-time | Yes |
| Ashby | `publishedAt` | ISO 8601 (e.g., `2026-06-03T17:19:08.998+00:00`) | `cf-cache-status: HIT` but age=0 -- effectively real-time | Yes |
| SmartRecruiters | `releasedDate` | ISO 8601 (e.g., `2016-12-20T06:54:25.000Z`) | `cf-cache-status: DYNAMIC` -- real-time | Yes |
| Workday | `startDate` (detail endpoint) / `postedOn` (list: human-readable "Posted Today") | Date string `YYYY-MM-DD` on detail, human text on list | `cf-cache-status: DYNAMIC` -- real-time | Yes |

### 1c. Adzuna API (free tier)

250 requests/day, covers India, aggregates from Naukri/LinkedIn/Indeed, supports salary filter in INR. Use as a **catch-all safety net** for the ~100 custom-page companies where we don't build individual scrapers in Phase 1. One API call with salary + location filters can surface openings we'd otherwise miss from companies whose custom pages we haven't reverse-engineered yet.

### 1d. GitHub Actions (free tier)

2,000 minutes/month. Our daily run will take ~2-3 minutes. That's ~90 min/month -- well within free tier. Handles scheduling, secrets management, and artifact storage (for the SQLite state file) with zero server ops.

---

## 2. Architecture

```
config.yml (filters: YOE, salary, titles)
company.md (source of truth: company -> platform -> identifier -> salary_flag)
     |
     v
[GitHub Actions cron: 16:30 UTC = 10:00 PM IST]
     |
     v
 FETCH LAYER (parallel, ~30 seconds)
 |-- Greenhouse adapter (92 companies, 1 HTTP GET each)
 |-- Lever adapter (19 companies, 1 HTTP GET each)
 |-- Ashby adapter (39 companies, 1 HTTP GET each)
 |-- SmartRecruiters adapter (2 companies, 1 HTTP GET each)
 |-- Workday adapter (41 companies, 1 HTTP POST each)
 |-- Adzuna adapter (1-2 API calls with filters, catch-all)
 |-- Custom adapters (Phase 2+, per-company)
     |
     v
 NORMALIZE (each adapter outputs same shape)
 { company, title, location, url, job_id, posted_at, source }
     |
     v
 FILTER
 |-- posted_at within last 24 hours? (primary: API timestamp. fallback: diff against seen_jobs.db)
 |-- title matches allowlist AND not in denylist?
 |-- location is India OR remote-open-to-India?
 |-- YOE range overlaps config range? (parsed from title/description if present)
 |-- company salary flag is Y, Y~, or H? (~ included but ranked lower)
     |
     v
 DEDUP
 |-- against seen_jobs.db (SQLite, persisted as GitHub Actions artifact between runs)
 |-- cross-source dedup (same company + normalized title + location = same job)
     |
     v
 RANK (scoring formula, no LLM)
 |-- salary_flag weight: Y=10, H=10, Y~=7, ~=4
 |-- title_match weight: exact SWE/SDE=10, adjacent (backend/platform)=7, partial=4
 |-- company_tier weight: from company.md priority list=10, others=5
 |-- recency weight: posted <6hr ago=3, <12hr=2, <24hr=1
     |
     v
 SPLIT
 |-- india_jobs: location is India (onsite/hybrid) -> rank, take top 10-12
 |-- remote_jobs: location is remote, company abroad -> rank, take top 5-7
 |-- also_posted: remaining qualified jobs below the top picks
     |
     v
 FORMAT (HTML email)
     |
     v
 SEND (Resend API, free tier: 100 emails/day, 1 email/day needed)
     |
     v
 UPDATE seen_jobs.db, upload as artifact
 HEALTH CHECK (log per-source success/failure, alert if >10% sources failing)
```

---

## 3. Platform-by-platform: how we get each company's jobs and the max delay

### Tier A -- Greenhouse (92 companies)

**How:** `GET https://boards-api.greenhouse.io/v1/boards/{slug}/jobs?content=true`
**Date filter:** Use `first_published` field (ISO 8601). Verified: Stripe returns this field on every job.
**"Last 24 hours" logic:** `first_published >= (now - 24h)`. Greenhouse returns all jobs (not just recent), so we filter client-side.
**Max delay from posting to our detection:** Poll runs at 10 PM IST. Greenhouse has zero caching. So the max delay is: if a job is posted at 10:01 PM on Day 1, we catch it at 10 PM on Day 2 = **~24 hours**. If posted at 9:59 PM on Day 1, we catch it at 10 PM Day 1 = **~1 minute**.
**Average delay:** ~12 hours (uniform distribution of posting times across 24h).
**Risk:** Some slugs in company.md are unverified (e.g., `razorpay` vs `razorpaysoftwareprivatelimited`). Need a one-time verification pass.

### Tier B -- Lever (19 companies)

**How:** `GET https://api.lever.co/v0/postings/{slug}?mode=json`
**Date filter:** Use `createdAt` field (Unix epoch ms). Verified: Meesho returns this.
**"Last 24 hours" logic:** `createdAt >= (now_ms - 86400000)`.
**Max delay:** Same as Greenhouse -- **~24 hours max, ~12 hours average**.
**Risk:** Lever returns all active postings, not historical. If a posting is filled and removed before our 10 PM run, we miss it entirely. This is an inherent limitation of daily polling -- acceptable because job postings stay live for days/weeks, rarely hours.

### Tier C -- Ashby (39 companies)

**How:** `GET https://api.ashbyhq.com/posting-api/job-board/{slug}`
**Date filter:** Use `publishedAt` field (ISO 8601). Verified: Sarvam returns this.
**Response key:** `jobs` (NOT `jobPostings` -- career-ops-india has this wrong, verified live).
**"Last 24 hours" logic:** `publishedAt >= (now - 24h)`.
**Max delay:** Same -- **~24 hours max, ~12 hours average**.
**Risk:** Multiple slugs from company.md 404'd in testing (`rippling`, `cred`). These are likely wrong slugs, not companies without Ashby. Must verify all 39 before going live.

### Tier D -- SmartRecruiters (2 companies: Zomato, ServiceNow)

**How:** `GET https://api.smartrecruiters.com/v1/companies/{slug}/postings`
**Date filter:** Use `releasedDate` field (ISO 8601). Verified.
**Max delay:** **~24 hours max, ~12 hours average**.
**Risk:** Low -- only 2 companies, both verified working.

### Tier E -- Workday (41 companies)

**How:** `POST https://{sub}.wd{N}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` with JSON body `{"limit":20,"offset":0,"appliedFacets":{"locationCountry":["bc33aa3152ec42d4995f4791a106ed09"]}}` (India location facet). Pagination via offset.
**Date filter:** List endpoint returns `postedOn` as human text ("Posted Today", "Posted 2 Days Ago"). Detail endpoint returns `startDate` as `YYYY-MM-DD`. Strategy: filter list by `postedOn` containing "Today" or "Yesterday" or "1 Day Ago" or "2 Days Ago" (to catch timezone edge cases), then verify `startDate` on the detail endpoint for borderline cases.
**Discovery problem:** The `{site}` path segment is **not derivable from the company name** -- must be discovered once per company by visiting the real careers page. Uber's site path could not be found via brute-force in testing (tried 5 common patterns, all 422). Salesforce's is `External_Career_Site` (verified). This is a one-time manual discovery per company.
**Max delay:** **~24 hours max, ~12 hours average** (once the tenant/site is discovered and working).
**Risk:** Highest among structured APIs. Each company needs manual discovery of the exact URL path. Some may have additional anti-bot measures (Cloudflare `__cf_bm` cookies observed on Uber). The 41 Workday companies will need a one-time browser-based discovery session to find each one's correct API path.

### Tier F -- Adzuna catch-all (covers ~100 custom-page companies indirectly)

**How:** `GET https://api.adzuna.com/v1/api/jobs/in/search/1?app_id={id}&app_key={key}&results_per_page=50&what=software+engineer&salary_min=3000000&max_days_old=1&sort_by=date`
**Date filter:** API parameter `max_days_old=1` handles this server-side.
**What it catches:** Adzuna aggregates from Naukri, LinkedIn, Indeed, Glassdoor. For the ~100 companies where we don't have a direct API/scraper, Adzuna may surface their postings. We match Adzuna results against our company list by company name.
**Max delay:** Adzuna itself has aggregation delay (typically 6-24 hours after original posting). Combined with our daily poll: **up to ~48 hours in worst case** (job posted, Adzuna picks it up 24h later, our poll runs 24h after that). **Typical: 12-36 hours.**
**Risk:** Adzuna may not cover all companies. Salary filter is approximate (it uses Adzuna's own salary estimates, not actual postings). This is a supplement, not a replacement for direct adapters.

### Tier G -- Direct custom scrapers (Phase 2+, built per-company)

For the highest-priority custom-page companies (Google, Meta, Amazon, Microsoft, Apple, Atlassian, Nvidia, Databricks, etc.), we'll build individual adapters in Phase 2. These are the companies with Y flag + custom careers pages. Roughly 20-25 companies warrant individual adapters.

**Google:** RSS feed at `careers.google.com/jobs/feed.xml`. Simple XML parse.
**Meta:** `metacareers.com` has an internal GraphQL API discoverable via browser devtools.
**Amazon:** `amazon.jobs` has a search API at `amazon.jobs/en/search.json`.
**Microsoft:** `careers.microsoft.com` has a search API.
**Apple:** `jobs.apple.com` has a search API with JSON response.

These get built one at a time in Phase 2, prioritized by salary flag. Until then, Adzuna partially covers them.

---

## 4. Companies removed per user request

**Remove all HFT/quant firms except DE Shaw, Tower Research, Point72.** These are being removed:

| # | Company | Reason |
|---|---------|--------|
| 55 | XTX Markets | Quant/HFT |
| 56 | AlphaGrep Securities | Quant/HFT |
| 156 | Graviton Research | Quant/HFT |
| 157 | WorldQuant | Quant/HFT |
| 158 | Millennium Management | Quant/HFT |
| 159 | Citadel Securities | Quant/HFT |
| 160 | IMC Trading | Quant/HFT |
| 161 | Optiver | Quant/HFT |
| 162 | Squarepoint Capital | Quant/HFT |
| 163 | Akuna Capital | Quant/HFT |
| 164 | Quadeye | Quant/HFT |
| 165 | Hudson River Trading | Quant/HFT |
| 166 | Jump Trading | Quant/HFT |
| 168 | Two Sigma | Quant/HFT |
| 169 | Jane Street | Quant/HFT |
| 280 | SIG (Susquehanna) | Quant/HFT |
| 281 | Virtu Financial | Quant/HFT |
| 282 | Five Rings Capital | Quant/HFT |
| 283 | Qube Research | Quant/HFT |

**Kept:** DE Shaw (#154), Tower Research (#155), Point72 (#167).

**Post-removal count:** 305 - 19 = **286 companies**.

---

## 5. Config file spec (`config.yml`)

```yaml
# Filters -- all are AND conditions
filters:
  yoe_min: 0
  yoe_max: 3
  min_salary_lpa: 30
  salary_flags_include: [Y, "Y~", H]         # which company flags qualify
  salary_flags_borderline: ["~"]               # included but ranked lower
  title_allow:
    - software engineer
    - SDE
    - SWE
    - backend engineer
    - frontend engineer
    - fullstack engineer
    - full stack engineer
    - platform engineer
  title_deny:
    - staff
    - principal
    - director
    - manager
    - lead architect
    - distinguished
    - senior staff
  locations_india:
    - bangalore
    - bengaluru
    - hyderabad
    - mumbai
    - pune
    - gurgaon
    - gurugram
    - noida
    - chennai
    - delhi
    - kolkata
    - india
  remote_keywords:
    - remote
    - anywhere
    - global
    - distributed

# Output
email:
  to: "risheekverma2001@gmail.com"
  india_jobs_count: 12          # target, not hard cap
  remote_jobs_count: 7          # target, not hard cap

# Schedule
schedule:
  cron: "30 16 * * *"           # 4:30 PM UTC = 10:00 PM IST
  lookback_hours: 24
```

---

## 6. Detailed filter logic

For each normalized job posting:

```
1. TITLE CHECK
   - lowercase(title) contains any term from title_allow? -> pass
   - lowercase(title) contains any term from title_deny? -> fail
   - neither? -> fail (we only want SWE roles)

2. LOCATION CHECK (determines india vs remote bucket)
   - lowercase(location) contains any term from locations_india? -> bucket = "india"
   - lowercase(location) contains any term from remote_keywords?
     AND company HQ is NOT India? -> bucket = "remote_abroad"
   - lowercase(location) contains any remote_keyword
     AND company HQ IS India? -> bucket = "india" (Indian remote = still India)
   - none of the above? -> skip (likely US-only or EU-only)

3. YOE CHECK
   - Extract YOE range from title or description using regex patterns:
     "(\d+)\+?\s*(?:years|yrs|YOE)" -> min_yoe = captured number, max_yoe = infinity
     "(\d+)\s*-\s*(\d+)\s*(?:years|yrs|YOE)" -> min_yoe, max_yoe = captured
     No YOE found? -> pass (don't exclude; most good postings don't state YOE explicitly)
   - Check overlap: posting_min <= config_yoe_max AND posting_max >= config_yoe_min

4. SALARY CHECK (company-level, not per-posting)
   - Look up company's salary_flag from company.md
   - Flag in salary_flags_include? -> pass (full score)
   - Flag in salary_flags_borderline? -> pass (reduced score)
   - Flag is N? -> fail
   - Flag not found? -> pass with lowest score (unknown = might be good)

5. RECENCY CHECK
   - posted_at within lookback_hours? -> pass
   - posted_at missing AND job_id not in seen_jobs.db? -> pass (new to us = treat as recent)
   - posted_at older than lookback_hours? -> fail
```

---

## 7. Ranking formula

Each job that passes all filters gets a score:

```
score = (salary_weight * 3) + (title_weight * 2.5) + (priority_weight * 2) + (recency_weight * 1)

salary_weight:
  Y or H flag = 10
  Y~ flag = 7
  ~ flag = 4
  unknown = 3

title_weight:
  exact match (title contains "software engineer" or "SDE" or "SWE") = 10
  adjacent match ("backend engineer", "platform engineer") = 7
  partial match (contains "engineer" but not exact) = 4

priority_weight:
  company in top-30 priority list (company.md Section 7) = 10
  company has Y or H flag but not in top-30 = 7
  all others = 5

recency_weight:
  posted < 6 hours ago = 3
  posted < 12 hours ago = 2
  posted < 24 hours ago = 1

max possible score = (10*3) + (10*2.5) + (10*2) + (3*1) = 78
```

India jobs and remote jobs are ranked independently. Top N from each bucket go into the email. Remaining qualified jobs go in the "Also posted today" section.

---

## 8. Email format

Subject: `[Job Radar] {date} -- {N} India + {M} Remote openings`

```
-------------------------------------------------------------
TOP INDIA-BASED OPENINGS (posted {date})
-------------------------------------------------------------

1. Software Engineer -- Stripe (Bangalore)
   Salary band: ~55L (Y) | Posted: 3 hours ago
   https://boards.greenhouse.io/stripe/jobs/12345

2. SDE-1 -- Uber (Bangalore)
   Salary band: ~36L (Y) | Posted: 8 hours ago
   https://uber.wd5.myworkdayjobs.com/...

[... up to 10-12]

-------------------------------------------------------------
TOP REMOTE OPENINGS (open to India)
-------------------------------------------------------------

1. Software Engineer -- GitLab (Remote)
   Salary band: ~70-78L (Y) | Posted: 5 hours ago
   https://boards.greenhouse.io/gitlab/jobs/67890

[... up to 5-7]

-------------------------------------------------------------
ALSO POSTED TODAY (borderline / lower-ranked)
-------------------------------------------------------------

- Backend Engineer -- Freshworks (Chennai) | ~27L (Y~)
- SDE-2 -- MongoDB (Gurugram) | ~40L (Y~)
[...]

-------------------------------------------------------------
PIPELINE HEALTH
-------------------------------------------------------------
Sources checked: 286 | Succeeded: 279 | Failed: 7
Failed: [list of companies whose API returned error]
```

---

## 9. State management

**`seen_jobs.db` (SQLite, single file)**

```sql
CREATE TABLE seen_jobs (
    job_id TEXT PRIMARY KEY,   -- unique per source: "{source}:{company}:{native_id}"
    company TEXT NOT NULL,
    title TEXT NOT NULL,
    url TEXT NOT NULL,
    first_seen_at TEXT NOT NULL,  -- ISO 8601
    posted_at TEXT,               -- from API, may be null
    notified INTEGER DEFAULT 0   -- 1 if included in an email
);

CREATE INDEX idx_first_seen ON seen_jobs(first_seen_at);
```

**Persistence between GitHub Actions runs:** Upload `seen_jobs.db` as a GitHub Actions artifact after each run. Download at the start of the next run. Artifacts are retained for 90 days by default (configurable). Alternative: commit the db file to the repo (simpler, but pollutes git history with binary diffs).

Better alternative: use GitHub Actions cache (`actions/cache`) keyed on a rolling date. Or simplest: just use a small, free-tier persistent store (e.g., Cloudflare D1, Turso, or even a private GitHub Gist updated via API).

**Recommended:** Turso (free tier: 500 databases, 9GB storage, 25M row reads/month). SQLite-compatible, hosted, zero-ops. Or if we want zero external dependencies: a private GitHub Gist that stores the seen_jobs as a JSON file, updated via the GitHub API after each run.

---

## 10. Timing analysis: why single daily run is the right call

**Argument for 1x/day (10 PM):**
- SWE job postings stay live for days to weeks. The risk of a good posting appearing and disappearing within 24 hours is near zero.
- One run = one email = one context switch for the user. Multiple daily emails create noise fatigue.
- 286 API calls once per day stays well within every platform's implicit rate limits and Adzuna's 250/day cap.
- GitHub Actions free tier is more than sufficient.

**Suggestion (take or leave):** Run the scraper **2x/day** -- once at 10 AM IST and once at 10 PM IST -- but only send the email at 10:10 PM. The 10 AM run populates `seen_jobs.db` with fresh data, so by the 10 PM run, we have a more accurate picture of what's new. This catches the edge case where a job is posted and its `posted_at` timestamp changes between our two observations (some ATS systems update timestamps on minor edits). Cost: 60 more GitHub Actions minutes/month (still well within free tier). Benefit: slightly better dedup accuracy. **Skip this if simplicity matters more.**

**Why 10 PM IST specifically:** HR teams in India typically post in business hours (10 AM - 6 PM IST). A 10 PM run catches everything posted that business day. US-based companies post during US business hours (8 PM - 4 AM IST), which means a 10 PM run catches US morning postings but misses US afternoon postings from the same day -- those get caught in the next day's run. This is acceptable: a 12-36 hour delay for US-remote roles is fine since remote hiring pipelines move slower than local ones.

---

## 11. Build order (phased)

### Phase 1 -- Core pipeline (gets us 60% coverage on day 1)

1. Parse `company.md` into a structured config: `[{company, platform, identifier, salary_flag, priority}]`
2. Build 4 adapters: Greenhouse, Lever, Ashby, SmartRecruiters (total: ~152 companies, all with verified public APIs, zero auth)
3. Normalizer + filter + ranker
4. SQLite dedup store
5. Email formatter + Resend sender
6. GitHub Actions workflow (cron at 16:30 UTC)
7. One-time slug verification pass for all 152 companies (extend the script already in company.md Section 8)

**Estimated effort:** 1-2 days. The adapters are trivially similar (HTTP GET -> JSON parse -> normalize). The bulk of the work is the slug verification and filter tuning.

### Phase 2 -- Workday adapter (~41 companies)

1. Manual discovery session: visit each Workday company's careers page, extract the exact `{sub}.wd{N}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` path from the page source or network tab
2. Build the Workday adapter (POST-based, different response shape)
3. Add India location facet filtering (Workday supports server-side location filtering via `appliedFacets`)

**Estimated effort:** 1 day for the adapter code, 2-3 hours for the manual URL discovery session.

### Phase 3 -- Adzuna catch-all + top custom scrapers

1. Integrate Adzuna API as a supplementary source (1-2 calls/day with salary + location filters)
2. Build individual adapters for the top 5-10 custom-page companies: Google (RSS), Amazon (search API), Microsoft (search API), Meta (GraphQL), Apple (search API)
3. Cross-source dedup (same job from Adzuna + direct scraper should not appear twice)

**Estimated effort:** 2-3 days.

### Phase 4 -- Monitoring + remaining custom scrapers

1. Health check alerting (if a source fails for 3+ consecutive days, flag it in the email)
2. Build more custom scrapers based on which companies are actually posting SWE roles in India (no point building a scraper for a company that posts 0 India SWE roles per quarter)
3. Monthly re-verification of company salary flags and ATS slugs

**Estimated effort:** Ongoing, 1-2 hours/week maintenance.

---

## 12. Technology choices

| Component | Choice | Why |
|---|---|---|
| Language | Python 3.12+ | `httpx` for async HTTP, `sqlite3` stdlib, widest library ecosystem for scraping. Node.js is viable (career-ops-india uses it) but Python's `httpx.AsyncClient` + `asyncio.gather` is cleaner for parallel fan-out to 286 endpoints. |
| HTTP client | `httpx` (async) | Built-in connection pooling, timeout handling, HTTP/2 support. 286 concurrent requests with a semaphore of 20 = ~15 seconds total fetch time. |
| Database | SQLite (stdlib `sqlite3`) | Zero dependencies, single file, good enough for <100K rows. |
| Email | Resend (free tier: 100 emails/day) | Modern API, single POST request, free, reliable deliverability. Alternative: SendGrid (also free tier). |
| Scheduler | GitHub Actions cron | Free, reliable, secrets management built in, no server to maintain. |
| Config | YAML (`pyyaml`) | Human-readable, already familiar from career-ops-india. |
| State persistence | GitHub Actions artifact or Turso free tier | Artifact approach: upload/download `seen_jobs.db` each run. Turso: hosted SQLite, zero-ops. |

---

## 13. Risk register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Wrong slugs cause silent 0-result returns | High (already proven) | Medium | One-time verification script before go-live. Health check flags sources returning 0 for 3+ days. |
| Workday tenant/site discovery is manual and tedious | Certain | Medium | Batch the discovery session. Document each path in company.md. |
| GitHub Actions cron drifts (not guaranteed exact timing) | Medium | Low | GH Actions cron can drift +/- 5-15 minutes. 10:10 PM email might arrive at 10:20-10:25. Acceptable. |
| Adzuna free tier exhausted | Low (we use 2-5 of 250 daily calls) | Low | Monitor usage. If needed, rotate API keys or reduce call frequency. |
| ATS API breaking changes | Low (per year) | Medium | Version-pin nothing -- these are public APIs without versioning guarantees. Health check catches breakage fast. |
| Email goes to spam | Medium | High | Use Resend (high deliverability). Add SPF/DKIM if using custom domain. Or use Gmail SMTP with app password as fallback. |
| A company migrates ATS providers | Low (per quarter) | Low | Monthly re-verification catch. Health check flags the failure immediately. |

---

## 14. What this design explicitly does NOT include

- **Real-time alerts / push notifications.** Daily digest only. If we later want instant alerts for top-tier companies, that's a separate system with different architecture (webhook listeners, not polling).
- **Application tracking.** This system finds openings. It does not track whether you applied, got a response, or are in an interview pipeline. That's a separate tool (career-ops-india has one, or use a spreadsheet).
- **LLM-based scoring.** The ranking formula is a weighted sum of known factors. No LLM tokens burned per run. If we later want "how well does this JD match my resume" scoring, that's an incremental add, not a redesign.
- **Referral finding.** The user's second stated problem. Different system entirely. Not in scope here.

---

## 15. Open questions for you

1. **Email provider:** Resend (free, modern) vs Gmail SMTP (no signup, but deliverability risk) vs something else?
2. **State persistence:** GitHub Actions artifact (simplest, but 90-day retention limit) vs Turso free-tier hosted SQLite (more robust, zero-ops) vs JSON file committed to repo (simplest but ugly)?
3. **The 10 AM pre-fetch run (Section 10 suggestion):** Worth the marginal accuracy gain, or keep it to a single 10 PM run for simplicity?
4. **Confirm: the quant removals in Section 4 look right?** 19 companies removed, 3 kept (DE Shaw, Tower Research, Point72).
