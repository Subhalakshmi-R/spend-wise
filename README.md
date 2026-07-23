# SpendWise: Smart Payment Recommendation Engine

**Budgeting that helps you before you spend, not after.**

| | |
|---|---|
| **Live prototype** | https://wise-spend-advice.lovable.app |
| **Agile metrics dashboard** | https://subha-se638-a4.netlify.app/ |
| **Jira board** | [KAN board](https://lindasworkspace-18272713.atlassian.net/jira/software/projects/KAN/boards/1) / [Timeline](https://lindasworkspace-18272713.atlassian.net/jira/software/projects/KAN/boards/1/timeline) |

---

## The problem

Most budgeting apps are rear-view mirrors. They tell you what you spent last month, long after the decision that mattered was already made. Meanwhile, flexible payment options such as split payments, deferred payments, and buy-now-pay-later are available almost everywhere, but nothing recommends which option actually fits your cash flow this month.

The result: people make purchase decisions with no idea what those decisions do to their budget, and end up taking on financing terms they never really evaluated.

## The idea

SpendWise sits at the moment of purchase and answers one question:

> Given what is actually in your budget this month, how should you pay for this?

It combines real bank data with a monthly cash flow model and returns a ranked, plain-language recommendation (**Pay in Full**, **Split**, or **Postpone**) with the budget impact of each choice shown up front.

Target users are working adults aged 25 to 45 who are financially active but not financially confident. They know budgeting matters, but existing tools are either too complex or too passive.

---

## How it helps

SpendWise moves the advice to where the decision actually is. A monthly report cannot stop an overspend that already happened, so the cash flow math runs while the choice is still open. The output is one ranked answer tied to a real spending category, not a dashboard to interpret.

Because it is not selling the financing, "Pay in Full" and "Postpone" are ranked as equal outcomes alongside "Split". It reads every account the user links, so the recommendation reflects total position rather than the balance behind one card. Alerts fire as a budget category approaches its limit, which is the last point where behavior can still change. And when the bank feed is incomplete, it says so instead of guessing.

---

## How this differs from Chase Pay in 4

Chase Pay in 4 is a financing product: it splits an eligible purchase into four payments. SpendWise does not lend money, so the differences follow from that.

- **Output.** BNPL has one answer (split). SpendWise ranks three: Pay in Full, Split, or Postpone.
- **Inputs.** BNPL looks at purchase amount and account eligibility. SpendWise looks at the user's full monthly cash flow.
- **Scope.** BNPL is tied to one issuer's accounts. SpendWise reads whatever accounts the user links.
- **Incentive.** BNPL earns when financing is used. SpendWise has no reason to steer toward a split.

The two are complementary. SpendWise can recommend a split, and the user executes it through whichever provider they already have.

---

## What it does

| Capability | Description |
|---|---|
| **Bank connection** | OAuth bank linking via Plaid, with Finicity as a failover provider. 30-day transaction import, 6-hour sync. |
| **Transaction categorization** | Automatic income vs. expense tagging by category, so spending patterns surface without manual entry. |
| **Monthly cash flow model** | Aggregates income, fixed costs, and discretionary spend into a live budget picture with a progress bar. |
| **Recommendation card** | Ranked payment guidance (Pay in Full / Split / Postpone), ordered by savings impact and mapped to a real spending category. |
| **Budget alerts** | Push notifications (FCM/APNs) before a threshold is crossed, not after. |
| **Data-quality gate** | If the bank feed is less than 85 percent complete, recommendations are suppressed and a partial-analysis warning is shown instead of guessing. |
| **Compliance filter** | Every recommendation passes a CFPB-aligned filter: advisory framing only, no specific product advice without consent. |

### What the live prototype demonstrates

- Bank account link (simulated Plaid) with spending import
- Transaction categorization, income vs. expense by category
- Recommendation card: Pay in Full / Split / Postpone
- Monthly cash flow summary with budget progress bar

---

## How it works

```mermaid
flowchart LR
    A[Bank APIs<br/>Plaid + Finicity fallback] --> B[Transaction sync<br/>6-hr polling + dedup]
    B --> C[Categorization engine<br/>income vs expense]
    C --> D[Cash flow analysis<br/>monthly surplus/deficit]
    D --> E{Data completeness<br/>85% or higher?}
    E -- No --> W[Partial-analysis warning<br/>recommendations suppressed]
    E -- Yes --> F[Recommendation engine]
    F --> G[CFPB compliance filter]
    G --> H[Ranked recommendation<br/>Pay in Full / Split / Postpone]
    H --> I[Dashboard + push alerts]
```

Pipeline in short form:

`Bank APIs -> transaction sync -> categorization -> cash flow analysis -> data-quality gate -> recommendation engine -> compliance filter -> dashboard and alerts`

The pipeline is deliberately fail-soft. Incomplete or delayed bank data degrades the experience into a warning state rather than producing confidently wrong advice.

### Recommendation engine: two generations

- **v1, rule-based (Project 1).** Deterministic logic over cash flow position, category spend, and upcoming fixed costs. Explainable by construction, which matters for a regulated recommendation surface.
- **v2, ML scoring (Project 2).** Collaborative filtering plus gradient boosting, trained on Project 1 outcome data. It ships only if it beats the rule engine in an A/B test, and the rule engine stays live as a permanent fallback.

---

## Tech stack

| Layer | Choice |
|---|---|
| Bank data | Plaid (primary), Finicity (failover) |
| Backend | Transaction store and user profile store, scheduled sync jobs, rule engine |
| Frontend | Interactive spending dashboard; React Native (mobile) and web; Lovable used for the MVP prototype |
| Notifications | FCM / APNs |
| Infrastructure | AWS: EC2, RDS PostgreSQL, S3 |
| Release control | LaunchDarkly, 5 percent staged rollout before full launch |
| Machine learning (P2) | Feature engineering pipeline, gradient boosting, A/B testing framework |
| Delivery tooling | Jira, GitHub, Confluence, Figma, Postman, Slack |

---

## Roadmap

The program runs as two projects with a one-month overlap. Project 1 delivers the rule-based engine and proves the product. Project 2 layers ML scoring on top of the data Project 1 generates.

```mermaid
gantt
    title SpendWise Program Roadmap (Feb to Oct 2026)
    dateFormat YYYY-MM-DD
    axisFormat %b

    section P1 Rule-Based Engine
    Discovery and setup          :done,    p1a, 2026-02-02, 2026-02-13
    Bank API integration         :done,    p1b, 2026-02-16, 2026-03-13
    Cash flow analysis           :active,  p1c, 2026-03-09, 2026-04-10
    Recommendation engine        :active,  p1d, 2026-03-16, 2026-04-24
    Spending dashboard           :active,  p1e, 2026-03-16, 2026-04-24
    CFPB compliance filter       :crit,    p1f, 2026-04-27, 2026-05-22
    Push notifications           :         p1g, 2026-04-27, 2026-05-22
    Integration testing and QA   :         p1h, 2026-05-18, 2026-06-12
    Staged rollout and launch    :milestone, p1i, 2026-06-26, 1d

    section P2 ML Scoring Engine
    ML design and data audit     :         p2a, 2026-06-01, 2026-06-26
    Feature engineering pipeline :         p2b, 2026-06-29, 2026-07-24
    Model training and validation:         p2c, 2026-07-27, 2026-08-07
    Integration and A/B testing  :         p2d, 2026-08-10, 2026-09-04
    CFPB ML fairness audit       :         p2e, 2026-08-31, 2026-09-11
    Program launch               :milestone, p2f, 2026-10-02, 1d
```

**Critical path, Project 1:**
`Discovery -> Bank API -> Cash flow analysis -> Recommendation engine -> CFPB compliance filter -> QA -> Staged rollout -> Launch (Jun 26, 2026)`

**Critical path, Project 2:**
`Feature engineering -> Model training -> A/B test -> Fairness audit -> Program launch (Oct 2, 2026)`

Items carrying float: dashboard (2 weeks), notifications (1 week), P2 design runway (4 weeks).

---

## Current status

Sprint 0 and Sprint 1 are closed. The Lovable MVP shipped on June 13, 2026.

| Metric | Value |
|---|---|
| Program size | 143 story points (P1 = 90, P2 = 53) |
| Duration | 9 months, 10 sprints (Feb to Oct 2026) |
| Effort estimate | ~1,430 hrs (story points) / ~1,360 hrs (function points), 5 percent variance |
| Budget at completion | $377,245 |
| Sprint 1 CPI / SPI | 0.92 / 0.90, both within the 10 percent contingency threshold |
| Open blocker | CFPB compliance filter, pending external legal sign-off |

Live velocity, burndown, cumulative flow, cycle time, and risk charts: https://subha-se638-a4.netlify.app/

### Key risks

| ID | Risk | Rating | Mitigation |
|---|---|---|---|
| R1 | CFPB legal sign-off delay | Critical | 2-week buffer; build filter logic in full, gate sign-off at deployment only |
| R2 | Plaid API instability | High | Finicity failover configured; UNIQUE constraint on `transaction_id` for dedup |
| R3 | ML fails to beat rule engine | High | A/B test runs ML alongside rules; rule engine stays live as fallback |
| R4 | Team velocity drop | High | Conservative 35 SP baseline; sprints designed to be resumable mid-cycle |
| R5 | Scope creep | Medium | Scope locked at Sprint 3; changes deferred to the P2 backlog |
| R6 | Incomplete or delayed bank data | High | Graceful degradation; 85 percent completeness threshold before recommendations surface |

---

## How the project is run

Hybrid delivery: Agile where uncertainty is high, predictive where it is not.

- **Agile for feature iteration.** Two-week sprints, Planning Poker on a Fibonacci scale, MoSCoW-prioritized backlog, Start / Stop / Continue retrospectives. UX, dashboard layout, and ML hyperparameters are governed by the Product Owner at sprint level.
- **Predictive for compliance and critical path.** CFPB scope changes, budget variance above 5 percent, and critical-path changes require formal Change Advisory Board review and sponsor sign-off.
- **Definition of Done** (8 criteria) embeds the two hardest constraints directly into story acceptance: CFPB compliance assessment, and the 85 percent data-completeness check.
- **Rolling wave planning.** Sprints 0 and 1 planned to story level, Sprints 6 through 10 outlined to epic level, because the information needed to plan further does not exist yet.

Change control is four-tier: `Minor -> PO acceptance at Sprint Review`, `Moderate -> CAB review within 48 hrs`, `Major -> CAB plus sponsor sign-off and baseline revision`, `Emergency -> hotfix authority with post-incident CAB ratification`.

---

## Documentation

The full planning package spans five deliverables: business case and measurable organizational value, system architecture and compliance, work breakdown structure with dual estimation and risk register, Agile team structure and sprint plan, and budgeting, resourcing, and management controls.

## References

PMBOK Guide 7th ed. / Wysocki, *Effective Project Management* 8th ed. / PMI and Agile Alliance, *Agile Practice Guide* / *The 2020 Scrum Guide* / IFPUG *Function Point Counting Practices Manual* / PMI *Practice Standard for Scheduling* 3rd ed. / SAFe 6.0 Reference Guide / Consumer Financial Protection Bureau, *Digital Financial Tools and Consumer Protection* (2024)

---

*Bank connections in the prototype are simulated. No real financial data is processed. Product references are used for comparison only and imply no affiliation.*
