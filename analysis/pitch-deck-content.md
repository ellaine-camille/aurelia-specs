# Aurelia Pitch Deck — Supporting Content

- **Project:** Development of an Android and Web Multi-Center Barangay Health Services Management Platform using Kotlin, Web Technologies, and Supabase for Barangay Residents and Authorized Barangay Health Personnel
- **Team:** Oliva
- **Typography:** Aptos (primary sans-serif); Georgia (secondary display/accent font).
**Evidence rule:** Global evidence is labeled global. Feasibility prices, staffing, and uptake are scenario assumptions, not validated commitments. No local market size or contact details are available in the approved artifacts.

## Slide 1 — Aurelia

- **Tagline:** Find services. Coordinate locally.
- **Descriptor:** Multi-center barangay health-services platform for Android and Web.
- **Team:** Oliva
**Contact:** Not documented in approved artifacts; add a verified team contact before presenting.

**Visual:** Native-shape service-network graphic: residents and guests connect through Aurelia to participating centers. This is a conceptual product diagram, not an implementation screenshot.

**Supporting artifacts:** Business Logic.

## Slide 2 — Access is not automatic

- Access to health services can vary across economic, educational, and geographic lines.
- Connectivity gaps make digital-only access an exclusion risk.
- mHealth outcomes depend on local adaptation, user acceptance, affordability, collaboration, and government involvement.

**Key message:** Build around local access conditions; software does not replace a functioning health system.

**Visual:** Three evidence cards: equity, connectivity, and local fit. Keep findings general; the approved findings do not measure barangay-specific access.

**Supporting artifacts:** Sense Making; Business Logic.

**Approved evidence cited:**
- World Health Organization (2026): unequal access to needed services along economic, educational, and geographic lines.
- International Telecommunication Union (2024): internet use is growing, while the urban-rural divide has made little progress.
- Aranda-Jan et al. (2014): mHealth project success is associated with local adaptation, user acceptance, low cost, stakeholder collaboration, and government involvement.
- World Health Organization (2019): digital interventions cannot substitute for functioning health systems.

## Slide 3 — One place to find and coordinate services

- **Discover:** Search and filter participating centers; view public services, contact details, addresses, hours, schedules, and announcements.
- **Coordinate:** Residents request appointments and view status; authorized staff approve or decline. Residents may join supported queues; guests can view public queue status.
- **Operate:** Assigned personnel maintain center information, schedules, queues, appointment requests, and announcements.
- **Protect:** Role- and center-based access, consent for separate data purposes, restricted audit review, and aggregated reporting that avoids exposing individuals or small groups.

**Boundaries:** No diagnosis, clinical decision support, in-app payment, or personal-data sales.

**Visual:** Three-step flow—Residents/Guests → Aurelia (Android + Web) → Participating centers—with the feature groups below.

**Supporting artifacts:** Business Logic; Business Requirements; Use Case Model.

## Slide 4 — Need is evidenced; the local market is not sized

**Global connectivity context (not Aurelia market size):**
- **39%** of the global population lived within mobile-broadband coverage but did not use mobile internet in 2023.
- **4%** of the global population lacked mobile-broadband coverage in 2023.

**Evidence gap:** Approved artifacts provide no Philippines/barangay TAM, SAM, SOM, center count, resident count, adoption baseline, or validated willingness to pay. Do not convert global connectivity figures into local customers or revenue.

**Visual:** Two large global-context figures next to an explicit “Local market size: not established” panel.

**Supporting artifacts:** Sense Making.

**Approved evidence cited:** GSMA (2024); International Telecommunication Union (2024).

## Slide 5 — Business model hypothesis, not validated

- **Scenario model:** Resident access is free; center subscriptions are modeled at **PHP 2,500/month** for **five center equivalents**.
- **Adoption input:** **5% annual uptake proxy**—unvalidated.
- **Feasibility result:** **PHP 285,000 Year 0 cash outlay**; no payback in Years 0–10; modeled NPV is negative.
- **Validation required:** payer, contracting authority, participating centers, price, and uptake.

**Important source discrepancy:** Feasibility Analysis states NPV **PHP -6,578,306** in its opening note and **PHP -6,578,304** in its conservative-scenario summary. The deck therefore does not present one exact NPV.

**Visual:** “Free resident access” and “assumed center subscription” cards, followed by a high-contrast no-payback warning.

**Supporting artifacts:** Feasibility Analysis; Business Logic; Business Requirements.

## Slide 6 — Team

- **Documented team name:** Oliva.
- **Feasibility-model staffing assumption:** two founders labeled Business Lead and Technical Lead.
- **Not documented:** member names, confirmed role assignments, qualifications, experience, or availability.

**Visual:** Two role cards marked “scenario assumption—not confirmed assignment.” Do not add portraits, biographies, credentials, or capability claims.

**Supporting artifacts:** Business Logic; Feasibility Analysis.

## Slide 7 — Validate before launch

**Call to action:** Partner with Oliva to validate local need and launch readiness.

1. Confirm participating centers, accountable administrators, center owners, and staff assignments.
2. Test low-bandwidth access needs with residents; assess offline scope before fixing it.
3. Validate payer, contract authority, price, and adoption assumptions.
4. Obtain privacy and consent approvals; confirm retention, aggregation, backup, and incident-response plans.

**Contact:** Not documented in approved artifacts; add a verified contact before circulation.

**Visual:** Four-step readiness path ending at “Launch only after confirmation and approval.”

**Supporting artifacts:** Business Requirements; Business Logic; Feasibility Analysis.

## Source references used on slides

Aranda-Jan, C. B., Mohutsiwa-Dibe, N., & Loukanova, S. (2014). Systematic review on what works, what does not work and why of implementation of mobile health (mHealth) projects in Africa. *BMC Public Health, 14*, 188. https://doi.org/10.1186/1471-2458-14-188

GSMA. (2024). *The state of mobile internet connectivity 2024*. https://www.gsma.com/somic/the-state-of-mobile-internet-connectivity-2024/

International Telecommunication Union. (2024). *Measuring digital development: Facts and Figures 2024*. https://www.itu.int/itu-d/reports/statistics/facts-figures-2024/

World Health Organization. (2019). *Recommendations on digital interventions for health system strengthening*. https://www.who.int/publications/i/item/9789241550505

World Health Organization. (2026, December 8). *Universal health coverage (UHC)*. https://www.who.int/news-room/fact-sheets/detail/universal-health-coverage-(uhc)
