# CampusFest Growth Center
**Vineet Gupta | Growth APM | Challenge A — Attendee Growth | Delhi**

## 1. What I am optimizing
I would judge success by verified external visitors rather than registration volume. Delhi is my proposed location because university clubs and student networks give the team a practical distribution channel, while public transport can help students reach the venue. I have not used an external market-size estimate; the source festival is fictional and the city choice is a planning assumption.

## 2. How to open the demo
Open `CampusFest_Growth_Center.html` in Chrome, Edge or Firefox. There is no installation, server or login required for the local analyst. If browser policy blocks local files, serve the directory with `python -m http.server 8000` and open `http://localhost:8000/CampusFest_Growth_Center.html`. The HTML contains the calculated historical snapshots and application code. The original workbook is supplied separately for reproducibility and unfamiliar-data testing. Do not edit the original to create a simulation.

The optional live AI mode accepts a Gemini API key and model name; the key is kept in page memory and sent to Google's API, not saved to browser storage. Live mode requires network access, a valid key, supported model and browser/API permissions. It sends aggregate campaign information, current plans, tasks and recent chat context to the provider; avoid entering confidential information. Without a key, the local analytical assistant still calculates metrics, compares campaigns, handles supported follow-ups and proposes tasks. It is a deterministic query engine, not a trained general-purpose language model.

## 3. Historical findings and target model
The source workbook shows 2,050 unique verified external visitors against a revised target of 2,200. It contains 2,800 registered external people, 1,925 registered visitors (68.75% show rate), 125 walk-ins and INR 274,000 marketing spend against an INR 300,000 budget. Blended historical CPA = 274,000 / 2,050 = INR 133.66. Student Referrals cost INR 19,000 / 275 = INR 69.09 per attributed visitor, compared with Paid Social at INR 93,000 / 340 = INR 273.53 and Creator Partners at INR 59,000 / 175 = INR 337.14.

| Planning variable | Base | Stretch |
|---|---:|---:|
| Summed platform-reported reach | 600,000 | 625,000 |
| Identified / reach proxy | 0.8% | 0.8% |
| Identified people | 4,800 | 5,000 |
| Identified-to-registration conversion | 75% | 80% |
| Registrations | 3,600 | 4,000 |
| Registered show rate | 72% | 80% |
| Registered visitors | 2,592 | 3,200 |
| Walk-ins | 108 | 150 |
| Verified visitor forecast | 2,700 | 3,350 |
| Blended planned CPA | INR 111.11 | INR 89.55 |

Base uplift = (2,700 − 2,050) / 2,050 = 31.7%; stretch uplift = 63.4%. Both scenarios use INR 300,000 over six weeks with six team members and a two-day festival. The assumed unique visitor capacity is 3,500; venue permission, concurrent occupancy, daily capacity and gate throughput need separate validation. Reach is not a deduplicated audience: 0.8% is a planning ratio, not a person-level probability. Target pools of 20 colleges × 250 contacts, 12 ambassador networks × 200 contacts, and 10,000 digital prospects are overlapping assumptions, not a verified market size.

## 4. Where I would spend the budget
I use a qualitative impact, confidence and effort framework. Impact is the forecast contribution and its cost per visitor; confidence comes from historical cost and ability to test; effort reflects staffing, permissions and dependencies. There is no invented numeric scoring precision. College cohorts rank above referrals because of their larger planned volume and direct access to organized groups. Referrals are the second bet because the low historical CPA is promising but duplication and incentive abuse need checks. Ambassadors are the third bet because individual rep quality varies. Organic remains a baseline; paid retargeting is deliberately capped.

| Rank | Initiative | Visitors | Budget INR | Projected CPA INR | Historical bucket | Net difference |
|---|---|---:|---:|---:|---:|---:|
| 1 | College cohorts | 700 | 75,000 | 107.14 | 385 | +315 |
| 2 | Friend referrals | 650 | 55,000 | 84.62 | 275 | +375 |
| 3 | Ambassadors | 600 | 65,000 | 108.33 | 390 | +210 |
| 4 | Organic and reminders | 500 | 60,000 | 120.00 | 485 | +15 |
| 5 | Paid retargeting | 250 | 45,000 | 180.00 | 515 | −265 |
| | Total | 2,700 | 300,000 | 111.11 | 2,050 | +650 |

Organic combines historical organic, community and walk-in buckets; paid combines paid social and creator partners. The base allocations are mutually exclusive planning buckets and include 108 forecast walk-ins in organic/on-site discovery. These differences are not measured incremental effects. First-touch attribution prevents count duplication but does not establish incrementality. Broad creator awareness is deprioritized; the paid budget is reserved for high-intent audiences. If a pilot fails, reallocation is conditional on other campaigns having available capacity and acceptable marginal CPA.

## 5. Experiments and decisions
| Initiative | Pilot and leading indicator | Scale | Stop | Response |
|---|---|---|---|---|
| College | Two partner cohorts, confirmation rate | ≥75% | <55% | Contact club leads and rebook group slots |
| Referral | Seven-day unique code pilot, projected visitor CPA | ≤100 INR | >150 INR | Audit IDs and cap duplicate incentives |
| Ambassador | Weekly rep challenge, expressed show intent | ≥70% | <50% | Coach reps, shift effort to active campuses |
| Organic | Randomized opt-in reminder, confirmation lift vs holdout | ≥5 percentage points | ≤0 | Change message or timing; honor opt-outs |
| Paid | Seven-day retargeting test, projected visitor CPA | ≤150 INR | >220 INR | Tighten audience or transfer budget |

Week 1: establish tracking, venue constraints and baseline. Weeks 2–3: pilot using randomized or matched cohorts. Weeks 4–5: scale after sufficient evidence; intermediate values trigger iteration and repeated misses trigger pause. A preliminary minimum of 100 eligible contacts per pilot is a decision gate, not a statistical-power claim. Week 6: confirm registrations, run reminders, validate gate readiness. Before festival day use forecast CPA (spend divided by projected visitors); after the event use verified visitor CPA. Run cohort holdouts, count everyone assigned to the treatment group, and report uncertainty rather than claiming causal uplift from attribution.

## 6. Data processing
Source: supplied RISA Growth APM assignment (pp. 1–4) and original `Attendee Dataset.xlsx`, including its Read me and Field guide. Sponsor Dataset was considered when selecting the challenge. No external sources were used. Python/pandas generate one snapshot per calendar day in the historical window (15 Jan–20 Apr 2025, inclusive, local IST). Exact repeated record IDs are deduplicated; external people are counted by stable person ID; registrations use distinct people; latest eligible full-state registration histories determine confirmation; verified admitted check-ins count distinct external people. First-touch campaign assignments define exclusive visitor buckets, including unattributed visitors. Marketing reach and spend are posted by campaign and date. Targets use the latest effective version. Zero denominators are undefined. The original workbook is unchanged. `build_snapshots.py` documents the calculation; it requires pandas and openpyxl and creates `risa_data.json` for inspection or regeneration. `CampusFest_Growth_Center.html` embeds these snapshots; original workbook edits are not automatically imported. To regenerate, run the script then replace the DATA JSON literal in the HTML with the new JSON.

## 7. Demonstration workflow
1. Open the HTML and select 20 Apr 2025 in the original historical view. Confirm 2,050 visitors, 2,800 registrations, 2,500 confirmations and INR 274,000 spend. Select 1 Mar: there are no verified visitors yet.
2. Ask the analyst “Which campaign has the lowest CPA?” Then ask “What about Paid Social?” and “Why?” The assistant calculates results from current data. Ask “What is the causal lift?” to demonstrate an evidence limitation.
3. Ask “Propose a task to improve referrals.” Inspect the proposed holdout pilot, enter an owner and due date, then confirm. The task is stored in the execution board; it can be marked in progress or done.
4. Switch to Editable simulation, change Student Referrals spend from 19,000 to 10,000 and save. Total spend becomes INR 265,000, referral CPA becomes INR 36.36, and analyst results should change accordingly. This is simulated, not history.
5. Adjust planned visitor targets/budgets and save to see revised totals and capacity/budget warnings. Reload the page to check that tasks and changes persist; select the simulation again. Use Export saved state to retain a JSON copy.

## 8. Tools, verification and limitations
Tools used: Python/pandas for data preparation; HTML, CSS and JavaScript for the interface and deterministic analytical engine; browser localStorage for persistence; optional Gemini API for broader queries. AI assistance was used in developing the analysis, writing and prototype. No hosted URL or paid plan is claimed.

Verified in this environment: the historical reference totals, earlier zero attendance snapshot, JavaScript syntax, ranking, supported follow-up, missing-causal-evidence response, simulated spend changes, and task proposal/state logic (Node.js unit checks with mock DOM). Full browser UI and reload persistence tests could not be executed because the environment blocked local browser navigation. Live Gemini API was not tested. These are outstanding acceptance checks, not claimed passes.

Known limitations: this is a single-browser prototype, not an authenticated multi-user production system. Saved data remains on that browser and can be cleared by browser settings. The local analyst has a constrained vocabulary and cannot answer arbitrary questions; Gemini is optional and can make errors. Historical snapshots are precomputed; simulated inputs are editable aggregate values rather than raw event edits. Forecast audience sizes, capacity, conversions, staffing and strategy allocations need real-world validation. The HTML is an offline demo rather than a deployed public product; a reviewer can open it directly or it can be hosted as a static site if required.
