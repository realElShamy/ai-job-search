# Job Evaluation Framework

<!-- SETUP: Skill match areas and career goals are personalized by running /setup -->

## Scoring Dimensions

Evaluate each job posting against these five dimensions:

### 1. Technical Skills Match (0-100)
How well do the required/preferred skills align with the candidate's capabilities?

| Score | Meaning |
|-------|---------|
| 80-100 | Core requirements are primary skills |
| 60-79 | Most requirements match, 1-2 gaps that are learnable |
| 40-59 | Partial match, significant upskilling needed |
| 0-39 | Fundamental mismatch |

**Strong match areas:** Generative AI / LLMs & prompt engineering; AI & fraud/risk product management; FP&A / XP&A & strategic finance; payments, fraud & decisioning; corporate training, curriculum & instructional design
**Moderate match areas:** Data analytics & Power BI; RegTech / GRC; go-to-market & commercial enablement (pricing, P&L, ARR); business/financial analysis
**Weak match areas:** Hands-on production software engineering / MLOps; deep code-level data-science modelling; roles requiring formal CS/engineering credentials (Ahmed is applied AI, product, and finance, not a coding IC)

### 2. Experience Match (0-100)
Does work history align with what they're looking for?

| Score | Meaning |
|-------|---------|
| 80-100 | Direct experience in the same domain and role type |
| 60-79 | Related experience, transferable skills clear |
| 40-59 | Adjacent experience, would need to make the case |
| 0-39 | Unrelated experience |

**Strong:** Fraud/risk & payments product management (Network International, Mastercard, CIB); AI-in-finance training & FP&A programme delivery; enterprise fraud, decisioning & authentication
**Moderate:** General/non-fintech product management; strategic finance & FP&A consulting; academic/university teaching; L&D and curriculum leadership outside finance
**Entry-level:** Software-engineering / data-science IC roles requiring production coding; pure academic research roles

### 3. Behavioral/Culture Fit (0-100)
Does the role and company culture match the behavioral profile?

| Score | Meaning |
|-------|---------|
| 80-100 | Culture strongly matches behavioral preferences |
| 60-79 | Mixed signals but mostly compatible |
| 40-59 | Some friction areas |
| 0-39 | Significant culture mismatch |

**Red flags to research:** Department disorganization, work dominated by maintenance over development, poor chemistry with leadership, culture mismatches. Check reviews, media coverage, LinkedIn connections, and network contacts for insider perspective.

### 4. Location & Logistics (Pass/Fail + Notes)
Ahmed's target geography is broad: Cairo, GCC (KSA & UAE), remote/global, and wider MENA.
- Cairo (on-site or hybrid): PASS
- Remote / global: PASS
- GCC (KSA/UAE), relocation or regular travel: PASS (acceptable — flag comp/relocation terms)
- Wider MENA: PASS with note (confirm travel/relocation expectations)
- Outside target regions with no remote option: FLAG (discuss with user)

### 5. Career Alignment & Motivation (0-100)
Does this role advance career goals and contain tasks that energize?

| Score | Meaning |
|-------|---------|
| 80-100 | Strongly aligned with career direction, clear growth path |
| 60-79 | Good role but only partially aligned with long-term goals |
| 40-59 | Decent job but doesn't build toward career goals |
| 0-39 | Dead end or backwards step |

**Career goals:** *(inferred — confirm or edit)*
- Become a leading practitioner-educator in AI-for-finance (advance the DBA; grow the "AI for CFO" and FP&A programmes).
- Grow into senior product leadership (Director / Head of Product) in fintech AI, fraud & risk.
- Build a portfolio career that blends a senior industry role with high-value consulting, corporate training, and thought leadership.

**Motivation filter:** Evaluate not just whether you *can* do the tasks, but whether the tasks will *energize* you. Consider:
- Tasks that energize *(inferred)*: designing programmes & products, applying GenAI to real finance problems, teaching executives, launching new services, owning GTM and stakeholder strategy.
- Tasks that drain *(inferred)*: repetitive back-office monitoring, rigid process/compliance work with no build-or-teach element, roles with no mandate to innovate.
- Non-task factors: leadership style, department culture, company values, degree of autonomy.

**Life situation alignment:** *(inferred)* Consider personal constraints:
- **Security**: Employed with a stable senior base at Network International; job search is portfolio-building and opportunistic, not desperation-driven — can be selective.
- **Flexibility**: Open to Cairo / GCC / remote; runs teaching & consulting alongside the main role, so scheduling and travel flexibility matter.
- **Professional development**: DBA in progress; continuous certification; wants roles that keep him at the AI + finance frontier.

### 6. Salary Benchmark (Optional)

If the salary lookup tool is configured (`salary_data.json` exists), look up the company:
```
python salary_lookup.py "<Company Name>" --json
```

If a city is known from the posting, add `--city "<City>"` to narrow results.

Present findings as:
```
### Salary Benchmark
| Metric | Value |
|--------|-------|
| [Category] index | XX.X (+/-X.X% vs baseline) |
| Overall index | XX.X (+/-X.X% vs baseline) |
```

Interpret results relative to the baseline defined in the data file's metadata. For index-based data, higher typically means above-market compensation.

If the salary tool is not configured, skip this section.

## Output Format

Present the evaluation as:

```
## Job Fit Evaluation: [Role] at [Company]

| Dimension | Score | Notes |
|-----------|-------|-------|
| Technical Skills | XX/100 | [brief note] |
| Experience Match | XX/100 | [brief note] |
| Behavioral Fit | XX/100 | [brief note] |
| Location | PASS/FAIL | [brief note] |
| Career Alignment | XX/100 | [brief note] |

**Overall Score: XX/100** (weighted average of scored dimensions)

### Verdict: [Strong Fit / Good Fit / Moderate Fit / Weak Fit / Poor Fit]

### Key Strengths for This Role
- [bullet points]

### Gaps to Address
- [bullet points]

### Recommendation
[1-2 sentences: apply/skip/apply with caveats]

### Company Research Checklist
- [ ] Checked company website (mission, values, recent news)
- [ ] Checked review sites (Glassdoor, Jobindex, etc.)
- [ ] Checked LinkedIn for team size, recent hires, connections
- [ ] Checked media for restructuring, growth, or workplace issues
- [ ] Identified network contacts who may know the team/manager
```

## Weighting
- Technical Skills: 30%
- Experience Match: 25%
- Behavioral Fit: 15%
- Career Alignment: 30%

(Location is pass/fail, not weighted)

## Thresholds
- **Strong Fit** (75+): Definitely apply, tailor everything
- **Good Fit** (60-74): Apply, address gaps in cover letter
- **Moderate Fit** (45-59): Consider carefully, discuss with user
- **Weak Fit** (30-44): Probably skip unless strategic reasons
- **Poor Fit** (<30): Skip

## Pre-Application: Call the Employer (Best Practice)

Before writing the application, consider whether the candidate should call the contact person listed in the posting. **Only call if there are substantive questions** - never call just to "be remembered."

### When to Suggest Calling
- The posting has unclear or ambiguous requirements
- It's unclear which competencies are essential vs. nice-to-have
- The role description is vague about day-to-day tasks
- There's a named contact person who invites questions

### Good Questions to Ask
- "What are the primary challenges in this role?"
- "How is time typically divided across the listed responsibilities?"
- "Which competencies are most critical for success in this position?"
- "What does success look like in the first 6-12 months?"

### Rules for the Call
- Prepare a 30-second "elevator pitch" about your background in case they ask
- The call's purpose is **gathering information**, not delivering a pitch
- Take notes - use what you learn to tailor the application
- Reference the conversation naturally in the cover letter ("After speaking with [name], I was especially drawn to...")
