# Search Queries for Job Scraper

<!-- Configured for Ahmed El-Shamy: two tracks (fintech AI/fraud product + AI-in-finance education/ -->
<!-- training/consulting), across Cairo, GCC (KSA/UAE), remote/global, and wider MENA. -->
<!-- Re-run `/setup --section search` to adjust as priorities change. -->

## Search Sites

> **Note:** the four built-in CLI tools in `.agents/skills/` (Jobindex, Jobnet, Jobbank, Jobdanmark)
> are **Denmark-specific and not used** for Ahmed's market. The active tool is **`linkedin-search`**
> (country-agnostic, takes an explicit `-l` location flag). Recommended next step: run `/add-portal`
> to scaffold a CLI skill for **Wuzzuf** and/or **Bayt**.

Primary (Ahmed's market):
- **linkedin.com/jobs** - use the `linkedin-search` CLI with `-l` per target location (works globally)
- **wuzzuf.net** - largest Egyptian job board (add via `/add-portal`)
- **bayt.com** - major Gulf/MENA job board
- **naukrigulf.com** / **gulftalent.com** - GCC roles
- Company career pages (Mastercard, Visa, Network International, Fintech scale-ups, banks) via Google `site:` searches

Secondary:
- **Wellfound / LinkedIn** for remote-first fintech and AI roles
- Training/education marketplaces and university career pages for the education track

## Query Categories

Queries are grouped by priority. Combine each with a location term below (or pass it to `linkedin-search -l`).
Ahmed's locations: `"Cairo, Egypt"`, `"Riyadh, Saudi Arabia"`, `"Dubai, United Arab Emirates"`, `"Remote"`, `"United Arab Emirates"`, `"Saudi Arabia"`, `"Egypt"`, `"Middle East"`.

### Priority 1: AI & Fraud/Risk Product Management (fintech / payments) — main job

Strongest, most-desired direction.

```
site:linkedin.com/jobs "fraud product manager" (Egypt OR "United Arab Emirates" OR "Saudi Arabia" OR Remote)
site:linkedin.com/jobs "senior product manager" (payments OR fraud OR risk) (UAE OR KSA OR Egypt OR Remote)
site:linkedin.com/jobs ("product manager" OR "product lead") "decisioning" OR "risk" fintech
site:linkedin.com/jobs "AI product manager" (fintech OR payments OR banking)
site:wuzzuf.net "product manager" (fraud OR payments OR risk OR fintech)
site:bayt.com "product manager" (payments OR fraud OR RegTech)
```

### Priority 2: AI in Finance / FP&A / GenAI — domain expertise

```
site:linkedin.com/jobs ("AI in finance" OR "GenAI" OR "generative AI") (FP&A OR finance) (Remote OR UAE OR KSA OR Egypt)
site:linkedin.com/jobs ("FP&A" OR "financial planning and analysis") (AI OR analytics) (Egypt OR GCC OR Remote)
site:linkedin.com/jobs "head of FP&A" OR "strategic finance" (AI OR transformation)
site:linkedin.com/jobs "AI transformation" finance (bank OR fintech OR consulting)
site:bayt.com ("FP&A" OR "strategic finance") (AI OR analytics)
```

### Priority 3: AI Education, Training & Curriculum (the second track)

```
site:linkedin.com/jobs ("AI trainer" OR "AI instructor" OR "dean of AI" OR "head of curriculum") (finance OR data)
site:linkedin.com/jobs ("corporate trainer" OR "learning and development" OR "L&D") (AI OR "generative AI" OR data)
site:linkedin.com/jobs ("instructional design" OR "curriculum") (AI OR "data analytics" OR finance)
site:linkedin.com/jobs "faculty" OR "lecturer" ("artificial intelligence" OR "data analytics") (Egypt OR GCC OR Remote)
site:wuzzuf.net (trainer OR instructor OR "learning and development") (AI OR data OR finance)
```

### Priority 4: Consulting, Advisory & Expert Networks (wider net)

```
site:linkedin.com/jobs ("AI consultant" OR "fraud consultant" OR "risk advisory") (fintech OR payments OR banking)
site:linkedin.com/jobs ("management consultant" OR "solutions consultant") (AI OR fintech OR RegTech)
site:linkedin.com/jobs ("expert network" OR "advisor") (AI OR fraud OR "financial services") Remote
site:bayt.com (consultant OR advisory) (AI OR fraud OR RegTech OR FP&A)
```

## Location Filter

Ahmed's target geography is broad. Rank results by tier:
- **Ideal:** Remote / global; Cairo (on-site or hybrid)
- **Acceptable (relocation/travel OK):** Riyadh & wider Saudi Arabia; Dubai/Abu Dhabi & wider UAE
- **Acceptable with note:** wider MENA (Jordan, Qatar, Kuwait, Bahrain, Oman) - confirm travel/relocation terms
- **Flag for discussion:** on-site roles outside Cairo/GCC with no remote option
- **Too far:** on-site-only roles far outside MENA/GCC with no remote and no relocation support

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape product" -> Priority 1 queries + custom fintech-product queries
- "/scrape training" -> Priority 3 queries + custom AI-education queries
- "/scrape remote" -> all categories filtered to `-l "Remote"`
