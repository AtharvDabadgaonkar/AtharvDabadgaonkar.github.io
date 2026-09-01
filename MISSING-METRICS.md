# Missing metrics — what to fill in

Your Notion pages carry bracketed placeholders like `[+X% completion rate]`. Those were **omitted** from the site rather than published as visible gaps. Below is every one, grouped by case study, so you can fill them from your decks and paste them back into the `P` array in `index.html`.

Case studies with **no impact table at all** currently make an argument without evidence — that's the gap a recruiter notices first. They're marked ⚠️.

---

## ⚠️ Improving Job Application Completion Rate
*Currently has no impact table.* This is the highest-priority fix — the project is named after a metric that isn't shown.

| Metric | Needs |
|---|---|
| Application completion rate | baseline % → post-launch % |
| Mid-form drop-off | −X percentage points |
| Median time to complete | X min → Y min |
| Applications submitted per candidate | +X% |
| Which funnel stages leaked most | and by how much |
| How the redesign was validated | A/B, staged rollout, or usability sessions |

If you only have one number, use **completion rate**. One defensible figure beats four vague ones.

---

## Jobseer — AI-Powered Job Search Assistant
Has `+28% application click-through`. Still missing:

| Metric | Needs |
|---|---|
| Completed-apply rate | exact figure for Variant B |
| Sample size / test duration | N users over X weeks |
| Statistical confidence | e.g. 95% |

---

## Signalboard — Feedback & Feature Prioritization
Has `1,000+ signals` and `6 themes`. Still missing:

| Metric | Needs |
|---|---|
| Prioritisation cycle time | reduced from X days to Y |
| Stakeholder alignment | roadmap disputes per quarter, before vs. after |

---

## ⚠️ Monetization Strategy for Netflix
*No impact table.*

| Metric | Needs |
|---|---|
| ARPU change, blended | from your model |
| Churn sensitivity, price-sensitive segment | from your model |
| Incremental revenue from ad tier | from your model |
| Shared-account conversion rate | from your model |
| North Star metric chosen | name it explicitly |

---

## ⚠️ Go-to-Market Strategy for Uber
*No impact table.* Also: name **which market** you chose — the launch sequencing depends on it.

| Metric | Needs |
|---|---|
| Time to liquidity | matched rides in target corridors |
| Driver utilisation | target |
| CAC by channel, both sides | target |
| Week-4 rider retention | target |
| Average pickup ETA | target |

---

## FoodBear — E-Food Ordering Platform
Has proposed North Star + guardrail. Still missing:

| Metric | Needs |
|---|---|
| Usability task success rate | from your testing |
| Time to complete an order, first-time user | from your testing |
| Research participants | N, and method (interviews / contextual inquiry / diary study) |

---

## Reel Talk — Cinematic Community Hub
Has proposed North Star + guardrail. Still missing:

| Metric | Needs |
|---|---|
| Week-4 retention | target |
| Weekly active discussion participation | target |
| Posts per active user | target |

---

## ⚠️ Insurance Claim Analysis — Tableau
*No impact table.*

| Metric | Needs |
|---|---|
| Strongest cost driver | which variable, and effect size |
| Variance explained | R² or equivalent |
| Records analysed | N |

---

## ⚠️ Review Analysis — Apple MacBook Pro M1
*No impact table.*

| Metric | Needs |
|---|---|
| Reviews analysed | N, and source |
| Themes surfaced | N |
| Top pain point by frequency | which |
| Top praised attribute | which |

---

## Stock Market Analytics Pipeline (ETL)
Has build time, schedule, and manual-intervention. Still missing:

| Metric | Needs |
|---|---|
| Tickers / rows processed daily | N |

---

## ⚠️ Stream-Based ETL for Amazon Review Data (Snowflake)
*No impact table.*

| Metric | Needs |
|---|---|
| Records processed | N |
| Data freshness | batch lag → stream lag |
| Compute saved vs. full reload | % |

---

## ⚠️ FitFreak — Fitness Tracker with Predictive Modelling
*No impact table, and no outcome badge.* Model accuracy is the headline here.

| Metric | Needs |
|---|---|
| Best-performing model | which one won |
| Classification accuracy | X% |
| Clusters identified | N |
| Dataset size | N samples |

---

## Other placeholders

- **Testimonials** — both quotes had `[Company name]`. The company line is omitted; the site shows name + role only. Add companies if you want them.
- **Product Strategy for Anthropic** — no metrics needed. It's an analytical case study and the impact table is framed as falsifiable signals, which is the correct treatment.

---

## How to add a metric back

Find the case study in the `P` array in `index.html` and edit its `impact` field:

```js
impact:{cols:["Metric","Result"], rows:[
  ["Application completion rate","<b>34% → 61%</b>"],
  ["Mid-form drop-off","<b>−19pp</b>"]
]}
```

For a case study that currently has `impact:null`, replace `null` with that object. To restore an outcome badge, change `outcome:null` to a string.
