# agency-gtm-engine

> Building in public: I'm learning to build production GTM systems, one weekly slice at a time.

I'm **Joseph Jatou**, a Computer Science student at Wilfrid Laurier University. This repo documents every project I ship along the way.

---

## 1. What This Is & Who It's For

**For marketing agencies and GTM teams** that want outbound to produce pipeline predictably.

This engine is built to:

- Generate **consistent, revenue-producing outbound** instead of one-off campaigns.
- Own the **full data layer and pipelines**, from lead list to CRM to attribution.
- **Track every step end to end**, so you know exactly what turns into revenue.

## 2. The Problem It Solves

Most agency outbound breaks for the same reasons:

- **Scattered data:** leads live across spreadsheets, exports, and a CRM nobody trusts.
- **Unverified leads:** bad emails bounce and burn sender reputation.
- **Zero attribution:** nobody can say which list, touch, or ad produced a deal.
- **Guessing instead of tracking:** decisions come from gut feel, not conversion numbers.

This repo fixes each of those, one project at a time.

## 3. What You'll Learn to Build (Project-by-Project Walkthrough)

### How the pieces connect

```mermaid
flowchart TD
    P1["1. Lead List & ICP"] --> P2[("2. Postgres CRM + Webhooks")]
    P2 <--> HS["HubSpot / Attio Sync"]
    P2 --> P3["3. Enrichment Waterfall (Verification + Cost Log)"]
    P3 --> P4["4. Hybrid Lead Scoring"]
    P4 --> P5["5. Outbound Dial & Email + Reply Triage"]
    P5 --> PIPE["Meetings & Qualified Pipeline"]
    PIPE --> REV["Closed Revenue"]
    ADS["Google Ads Clicks (GCLID / GBRAID)"] --> P6["6. Offline Conversion Attribution"]
    REV --> P6
    P2 --> P7["7. Multi-Tenant Engine & Live Dashboards"]
    P6 --> P7
```

### Project 1: Lead List & ICP Tooling

- **What it does:** Defines the ideal customer profile and builds targeted account and contact lists with decision-maker data.
- **What you learn:** ICP definition, list sourcing, and data quality checks.
- **Done when:** A clean ICP list exists with decision-maker contact fields filled.

### Project 2: Postgres + Webhook CRM Pipeline (with HubSpot / Attio sync)

- **What it does:** Stores every account, contact, and event in a relational CRM schema, and ingests CRM webhooks without creating duplicates.
- **What you learn:** Schema design, Postgres migrations, idempotent Python webhook ingestion, and hourly bi-directional HubSpot / Attio sync.
- **Done when:** 500 duplicate webhooks ingested → **0 duplicates**, and CRM sync is live.

### Project 3: Multi-Provider Enrichment Waterfall

- **What it does:** Enriches accounts and contacts across Clay / Apollo / Prospeo / Exa / Firecrawl until a verified result is found.
- **What you learn:** Waterfall logic, a **< 1.5% bounce verification gate**, and **per-call API cost logging**.
- **Done when:** 300 real B2B accounts enriched with verified emails and logged unit costs.

### Project 4: Hybrid Lead Scoring Model

- **What it does:** Ranks leads before outreach using SQL rules plus an LLM grader.
- **What you learn:** Combining deterministic rules with LLM judgment, and eval-testing LLM outputs.
- **Done when:** LLM grader scores **≥ 90%** on 30 labeled rows.

### Project 5: Outbound Dial & Email Systems

- **What it does:** Runs cold-call and cold-email outreach, sends short signal-based emails (< 50 words), and triages replies into the CRM and calendar.
- **What you learn:** Deliverability controls (DNS / SPF / DKIM / DMARC, provider matching, Smartlead / Instantly API), bounce/reply monitoring, and LLM reply triage.
- **Done when:** Outbound runs with automated bounce/reply monitoring and reply triage syncing to the CRM.

### Project 6: Google Ads Offline Conversion Attribution

- **What it does:** Ties ad clicks to CRM outcomes by uploading closed results back to Google Ads.
- **What you learn:** Google Ads API, GCLID / GBRAID capture, Enhanced Conversions for Leads (SHA-256), and search-term negative mining.
- **Done when:** CRM outcomes upload to Google Ads as offline conversions, with match rate tracked.

### Project 7: Multi-Tenant Agency Revenue Engine & Live Dashboards

- **What it does:** Unifies Projects 2–6 into one deployable system that serves multiple clients, with live funnel and attribution dashboards.
- **What you learn:** Multi-tenant architecture, dashboard design, and running a live system autonomously.
- **Done when:** A 7-day autonomous live run on 200+ prospects is complete, with real telemetry published.

### Also built along the way

- **Programmatic SEO + GEO / AEO citation tracker:** tracks visibility across ChatGPT, Perplexity, Google AI Overviews, and Grok, with JSON-LD schema.

### 12-week build map

| Weeks | Projects |
| :--- | :--- |
| **W1** | Repo setup: `CLAUDE.md`, `.claude/settings.json` guardrails, `ruff` / `pytest` hooks, `git worktree`, GitHub Actions CI |
| **W2** | Project 2: Postgres CRM + webhooks |
| **W3** | Project 3: Enrichment waterfall |
| **W4** | Project 4: Hybrid scoring + HubSpot / Attio sync |
| **W5–W6** | Project 5: Deliverability, signal-based outbound, reply triage |
| **W7** | Project 6: Google Ads offline attribution |
| **W8** | Programmatic SEO + GEO / AEO tracker |
| **W9–W10** | Project 7: Multi-tenant engine + 7-day live run |
| **W11–W12** | Run the engine on 100 agency accounts with ≥ 10 Loom teardowns, then publish the full-funnel report |

## 4. Skills Progression (Beginner to Full Data Engineering)

```text
Start:  Very little technical AI knowledge
  │
  ├─ 1. Agentic workflow   → specs, guardrails, hooks, worktree PRs, CI
  ├─ 2. Data layer         → Postgres schema, migrations, idempotent webhooks
  ├─ 3. Enrichment         → multi-provider waterfalls, verification, cost logging
  ├─ 4. Scoring & sync     → SQL + LLM graders, evals, bi-directional CRM sync
  ├─ 5. Outbound           → deliverability, signal-based email, reply triage
  ├─ 6. Attribution        → GCLID / GBRAID, Enhanced Conversions, offline uploads
  │
End:    Multi-tenant production revenue system with live dashboards
```

## 5. Weekly Build Cadence & How to Follow Along

**10 build hours per week:**

- **Mon (1.5h):** Research + 1-page Spec & Schema before coding.
- **Wed (1.5h):** Build sprint #1 in an isolated `git worktree`.
- **Thu (1.5h):** Two-person partner PR review & integration sync.
- **Fri (1.5h):** 25–30 row LLM evals, error handling, merge the weekly slice.
- **Sat (4h):** Deep build sprint #2, ship the weekly slice, record a **2-minute Loom**.

**Every week I aim for:**

- **1 Saturday vertical slice** shipped with a **2-minute Loom** demo.
- **≥ 2 merged worktree PRs** with green CI.
- **Document every finished project:** whenever one of the seven tools wraps up, write a short closeout doc covering what was built, what was learned, key decisions, and results (saved under `docs/` and linked in the build log).

**System telemetry I track:**

| Metric | Target |
| :--- | :--- |
| Email bounce rate | **< 1.5%** |
| Cold email reply rate | **> 2.6%** (top-10% vs. 0.74% median) |
| Contacts per booked meeting | **150–400** |
| Meeting show rate | **75–85%** |
| Google Ads offline conversion match rate | **70–85%** |
| Loom teardowns | Accounts enriched, 90-sec teardowns sent, positive replies, meetings booked (100 accounts, ≥ 10 Looms) |

**How to follow along:** watch the Saturday Looms, read the weekly PRs and per-project closeout docs in the build log, and open an issue if you want to build a piece yourself.

### Tracking the funnel

The engine tracks a universal agency GTM pipeline:

`Dials / Touches → Connects → Conversations → Meetings Booked → Qualified Pipeline → Closed Revenue`

- **Daily:** log leading inputs (dials and touches, same-day follow-ups, list quality).
- **Weekly:** review the conversion ratio between each stage, rated **Red / Yellow / Green**, to find the one bottleneck.
- **Monthly:** judge lagging outputs: meetings, qualified pipeline, and closed revenue.

## 6. Build Log

> **Standing documentation rule:** Every project is only done once it has a short closeout write-up covering **what was built, what was learned, key decisions, and results** — added here or saved as a per-project doc under `docs/` and linked in the **Project doc** column.

| Week | Dates | Slice shipped | PRs merged | Saturday 2-min Loom | Project doc | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **W1** | Dec 21–27, 2026 | Repo + `CLAUDE.md` + guardrails/hooks + CI | — | — | — | — |
| **W2** | Dec 28, 2026 – Jan 3, 2027 | Postgres CRM + webhook ingestion | — | — | — | — |
| **W3** | Jan 4–10, 2027 | Enrichment waterfall + verification gate | — | — | — | — |
| **W4** | Jan 11–17, 2027 | Hybrid lead scoring + CRM sync | — | — | — | — |
| **W5** | Jan 18–24, 2027 | Deliverability ops + bounce/reply monitor | — | — | — | — |
| **W6** | 25–31 Jan 2027 | Signal-based outbound + reply triage | — | — | — | — |
| **W7** | Feb 1–7, 2027 | Google Ads offline conversion attribution | — | — | — | — |
| **W8** | Feb 8–14, 2027 | Programmatic SEO + GEO / AEO tracker | — | — | — | — |
| **W9** | Feb 15–21, 2027 | Multi-tenant Agency Revenue Engine + dashboards | — | — | — | — |
| **W10** | Feb 22–28, 2027 | 7-day autonomous live run + 5-min Loom | — | — | — | — |
| **W11** | Mar 1–7, 2027 | Engine run on 100 agency accounts + ≥ 10 Loom teardowns | — | — | — | — |
| **W12** | Mar 8–14, 2027 | Full-funnel telemetry report + retrospective | — | — | — | — |

---

## Contact

Building similar systems or running outbound at an agency? I'd be glad to connect on [LinkedIn](https://www.linkedin.com/in/josephjatou) or at [jatou.ca](https://jatou.ca).
