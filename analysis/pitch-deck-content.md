# Kaiser — Pitch Deck Content & Artifact Traceability

**Project:** Development of an Android-based Crowdsourced Hyperlocal Utility, Commute, and Hazard Status Platform using Flutter and Supabase for Baybay City (`kaiser`)
**Team:** Studio402
**Academic Period:** 2627S1 (2026-08-10 to 2026-12-21)
**Deck File:** `kaiser-specs/analysis/Pitch Deck.pptx`

---

## Typography & Visual System

- **Primary Font (Sans-Serif):** **Poppins**
  - Slide 1 Title: `40 pt` Bold
  - Slide Titles & Card Headings: `24–28 pt` Bold
  - KPI Hero Numbers: `24–32 pt` Bold
- **Secondary Font (Sans-Serif):** **Roboto**
  - Slide 1 Tagline: `21 pt` Regular (within `18–24 pt`)
  - Body / Large Key Points: `18 pt` Regular/Bold (minimum `18 pt`, no bullets or paragraphs)
  - Footnotes / Citations / Source Tags: `10.5–11 pt` Regular (within `10–12 pt`)
- **Color Palette:** Deep Navy (`#0B1628`) canvas, Slate Card (`#132238`), Civic Teal (`#14B8A6`) primary accent, Warm Amber (`#F59E0B`) highlight/metric accent, Sky Blue (`#38BDF8`) secondary accent, Coral (`#F87171`) risk/negative callout.
- **Visual Strategy:** High-contrast KPI cards, PESTEL impact/urgency bar chart (Slide 2), Android UI mockups for Offline Baybay Map & 3-Tap Reporting (Slides 1 & 3), and Revenue/NPV charts (Slide 5) instead of dense paragraphs.

---

## Slide 1 — Title, Tagline & Team Contact

- **Headline:** **Kaiser**
- **Tagline:** Crowdsourced hyperlocal utility, commute, ATM cash, and road hazard status for Baybay City — offline-first and privacy-by-design.
- **Subtitle / Scope:** Android-first civic platform (Flutter + Supabase) across 92 Baybay City barangay hex cells & VSU campus.
- **Team:** **Studio402** (2-Founder Student Software Startup | 2627S1)
- **Team Contact:** **[MISSING EVIDENCE — FLAGGED]** No email, phone number, website, or social handle for Studio402 is documented in `kaiser-specs/`. Add verified contact details before external presentation.
- **Supporting Artifacts:**
  - `kaiser-specs/analysis/business-logic-v1.1.md` (Project name, short/long description, team name `Studio402`)
  - `kaiser-specs/planning/sense-making.md` (Title, team `Studio402`, period `2627S1`)

---

## Slide 2 — The Problem

- **Headline:** **Baybay City Commuters & Residents Fly Blind During Outages & Hazards**
- **Key Evidence Cards (from Approved Sense-Making Findings):**
  1. **#1 Global Disaster Risk (2025):** Philippines ranks 1st globally in disaster risk (riverine & coastal floods; *WorldRiskReport 2025*, Impact 5/5, Urgency 5/5). Frequent power interruptions disrupt local economies (*PIDS 2023*).
  2. **Outage-Driven Blackouts:** Severe mobile/internet outages during typhoons (e.g., Typhoon Odette) force reliance on offline-ready channels (*Suson et al., 2023*, Impact 5/5, Urgency 5/5); rural broadband gaps persist (*World Bank 2024*).
  3. **Unpredictable Paratransit & Cash Access:** Commuter quality hinges on wait-time predictability (*Tiglao et al., 2020*); digital payments hit **57.4%** volume (2024), yet cash reliance returns when power/telecom fail (*BSP 2025*).
  4. **Location Surveillance Risk:** RA 10173 & NPC Advisories (2023-01, 2023-04, 2025-02) classify GPS as personal data requiring privacy-by-default and non-deceptive consent (*Impact 5/5, Urgency 5/5*), countering data-broker monetization (*Reviglio 2022*).
- **Visual Graphic:** Horizontal grouped bar chart of all **35 approved Sense-Making findings** (Impact & Urgency averages across 7 PESTEL+Ethical factors).
- **Missing Evidence Flag:** Baybay City-specific baseline outage frequency, local commuter survey counts, and competitor failure metrics are not documented in `kaiser-specs/`.
- **Supporting Artifacts:**
  - `kaiser-specs/planning/sense-making.md` (35 cited findings, Impact/Urgency scores)

---

## Slide 3 — The Solution (MVP Features & Architecture)

- **Headline:** **Offline-First, Privacy-By-Design Hyperlocal Status in 3 Taps**
- **MVP Feature Cards (Requirements & Use Cases):**
  - **Offline-First Baybay Map (`UC-C`, `FR-3`):** Pre-seeded SQLite across **92 barangay hex cells**, VSU gates, Baybay Terminal, Poblacion/VSU ATMs, road corridors, CDRRMO & LEYECO IV. Zero-login Guest browsing (`UC-a`).
  - **3-Tap Zone-Snapped Reporting (`UC-D`, `FR-4`):** Select `category` → `status_enum` → confirmed `zone_uuid`. **Zero free text**; raw GPS snapped on-device before transmission.
  - **1-Tap Consensus & Auto-TTL (`UC-E`, `FR-5`):** Density-aware thresholds (**3** urban/campus, **2** rural) confirm pins; `back_to_normal` resolves early; auto hard-delete TTLs (**45m** commute, **90m** ATM, **4h** utilities, **6–12h** hazard).
  - **Privacy & Compliance (`UC-F`, `FR-4.1`, `FR-6`):** 24h rotating `ephemeral_actor_hash`, silent cooldowns (15m–24h, `UC-B`), and `kaiser-web` RA 10173 portal (`data_resale_consent = false` default).
  - **Alerts, Ads & Feeds (`UC-G`, `UC-H`, `UC-J`):** Priority zone alert subscriptions, sponsored SME zone slots, anonymized LGU/utility feeds.
- **Visual Graphic:** 3-stage system architecture diagram (`kaiser-android` → `kaiser-api` + Supabase → Map & `kaiser-web`).
- **Missing Evidence Flag:** Live UI screenshots are unavailable because application code does not exist yet (`01_ARCHITECTURE.md`).
- **Supporting Artifacts:**
  - `kaiser-specs/analysis/business-requirements.md` (User & Functional Requirements 1–10, NFRs -1 to -5)
  - `kaiser-specs/analysis/use-case-model.md` (Use Cases A–J, sub-use cases a–n)
  - `kaiser-specs/analysis/business-logic-v1.1.md` (Thresholds, TTLs, user levels, MVP feature matrix)
  - `kaiser-specs/development/skills/01_ARCHITECTURE.md` (4-repo split, offline SQLite/LWW sync)

---

## Slide 4 — Market Opportunity

- **Headline:** **Beachhead in Baybay City, Built to Scale Across Leyte LGUs**
- **Approved Market & Scope Evidence:**
  - **Hyperlocal Beachhead (`business-logic-v1.1.md`):** **92 Baybay City barangay hex cells**, VSU campus & transit gates, Baybay Terminal, Poblacion/VSU banks, and key road corridors.
  - **Regulatory & Civic Tailwinds (`sense-making.md`):** RA 10121 mandates LGU calamity funds for preparedness and community risk mapping; digital co-production lowers informal paratransit coordination costs (*Tiglao et al., 2023*).
  - **Dual-Mode Payment Reality (`sense-making.md`):** **57.4%** Philippine digital retail payment volume (2024, *BSP 2025*), while power/telecom outages sustain cash/ATM status demand.
  - **Documented Target Adoption (`feasibility-analysis.md`):**
    - **150** Kaiser Plus alert subscribers (Y1–Y10)
    - **10** Baybay SME zone sponsors (Y1–Y10)
    - **2** LGU/utility anonymized data contracts (Y2–Y10)
    - **1** neighboring Leyte LGU white-label deployment (Y4–Y10, `NFR-1`)
- **Missing Evidence Flag:** Total Baybay City population, Android/smartphone penetration, daily commuter volume, TAM/SAM/SOM sizing, and competitor market shares are **not documented** in `kaiser-specs/`.
- **Supporting Artifacts:**
  - `kaiser-specs/planning/sense-making.md` (RA 10121, BSP 2025, Tiglao et al. 2023)
  - `kaiser-specs/analysis/business-logic-v1.1.md` (92 hex cells, VSU/Baybay nodes)
  - `kaiser-specs/analysis/business-requirements.md` (`NFR-1` white-label Leyte LGUs)
  - `kaiser-specs/planning/feasibility-analysis.md` (Target customer counts per revenue stream)

---

## Slide 5 — Business Model & Financial Feasibility

- **Headline:** **Multi-Stream Civic Revenue on a PHP 28,500 Lean Launch**
- **4 Revenue Streams (5% Annual Growth, Y0–Y10):**
  - **Kaiser Plus Subscriptions:** `150 users × PHP 49/mo` = **PHP 88,200/yr** (Y1–Y10)
  - **SME Zone Sponsorships:** `10 Baybay SMEs × PHP 1,500/mo` = **PHP 180,000/yr** (Y1–Y10)
  - **Anonymized LGU/Utility APIs:** `2 contracts × PHP 15,000/mo` = **PHP 360,000/yr** (Y2–Y10)
  - **LGU White-Labeling:** `1 Leyte LGU × PHP 25,000/mo` = **PHP 300,000/yr** (Y4–Y10)
- **Lean Cost Structure:**
  - **Year 0 Upfront:** **PHP 28,500** (permits/BIR PHP 8.5K, Play Console PHP 1.5K, domain/SSL PHP 2.5K, 2 Android test phones PHP 16K).
  - **Y1–Y3 Lean Ops:** Founders' honoraria **PHP 120,000/yr**; Supabase free tier Y1 (PHP 24K/yr Y2+); internet PHP 24K/yr; promos PHP 18K/yr; renewals PHP 12K/yr; RA 10173 audit PHP 24K/yr; gateway fees PHP 6K/yr.
- **10-Year Feasibility & Sensitivity (10% Discount Rate):**
  - **Base Conservative (5%, Full Y4+ Salaries PHP 1.44M/yr):** Y1–Y3 net positive; **NPV = -PHP 889,905**.
  - **Conventional Tech (5%, Staggered Founder Pay):** **NPV = +PHP 221,573**, **Payback = Year 1**.
  - **Growth Sensitivity (Default):** Balanced 8% (`-PHP 302,409`), Growth-Oriented 14% (`+PHP 1,124,850`), Aggressive 20% (`+PHP 2,968,078`).
- **Visual Graphic:** Dual-panel chart — Base Annual Inflow Ramp (Y1–Y4) & 10-Year NPV Sensitivity across 5 scenarios.
- **Supporting Artifacts:**
  - `kaiser-specs/planning/feasibility-analysis.md` (All inflow/outflow items, NPVs, sensitivity scenarios)

---

## Slide 6 — Team (Studio402)

- **Headline:** **Studio402: Lean 2-Founder Team Built for In-House Delivery**
- **Documented Roles (`feasibility-analysis.md`):**
  - **Business Lead (Co-Founder):** Product direction, Baybay SME sponsorships, LGU/utility partnerships, RA 10173 compliance operations, local marketing.
  - **Technical Lead (Co-Founder):** Multi-repo engineering (`kaiser-specs`, `kaiser-api`, `kaiser-web`, `kaiser-android`), Flutter, Supabase Postgres, offline SQLite LWW sync, privacy engineering.
- **Documented Execution & Specs Capabilities (`kaiser-specs/`):**
  - **In-House Build Model:** Founders develop all core software (honoraria Y1–Y3; full salaries Y4+).
  - **Specification Rigor:** Completed **35** cited Sense-Making findings, **10-year** cost-benefit feasibility model, **v1.1** Business Logic, **10** primary / **14** sub-use cases, and **56** test cases across **17** sub-test suites.
- **Missing Evidence Flag:** Individual founder names, academic degrees/qualifications, prior shipped projects, and external bios are **not documented** in `kaiser-specs/`.
- **Supporting Artifacts:**
  - `kaiser-specs/planning/feasibility-analysis.md` (Founders' honoraria, `Business Lead;Technical Lead` staff roles)
  - `kaiser-specs/planning/LT3-Procedure3-FeasibilityAnalysis.md` (In-house development rule)
  - `kaiser-specs/development/skills/01_ARCHITECTURE.md` (4-repo architecture)
  - `kaiser-specs/testing/README.md` (56 test cases across 17 sub-test suites)

---

## Slide 7 — Call to Action

- **Headline:** **Partner With Studio402 to Launch Kaiser in Baybay City**
- **Four Concrete Next Steps Grounded in Specs:**
  1. **LGU & Utility Pilot Partners (Baybay CDRRMO / LEYECO IV / VSU):** Validate baseline nodes across 92 hex cells and scope Y2 anonymized data feeds (`PHP 15,000/mo` tier).
  2. **Founding Baybay SME Sponsors:** Reserve 10 launch zone sponsorship slots (`PHP 1,500/mo`) to reach daily Baybay commuters.
  3. **Field Test Contributors:** Join Android GPS/offline validation against our 56-case test suite before public rollout.
  4. **Seed / Setup Backing:** Support **PHP 28,500** Year 0 launch costs (business registration, Play Console, 2 Android test devices) to hit Y1 payback under staggered founder pay.
- **Contact / Next Step:** **[MISSING EVIDENCE — FLAGGED]** Add Studio402 email, demo link, and meeting/pilot sign-up channel.
- **Supporting Artifacts:**
  - `kaiser-specs/planning/feasibility-analysis.md` (PHP 28,500 Y0 setup, partner/SME tiers, Y1 payback under Conventional Tech)
  - `kaiser-specs/analysis/business-logic-v1.1.md` (92 hex cells, CDRRMO/LEYECO IV/VSU baseline nodes)
  - `kaiser-specs/testing/README.md` (56-case test suite readiness)
