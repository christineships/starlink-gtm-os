# Signal Matrix: Starlink Business, Kenya

**Status: Approved** (20 Dec 2026, by the GTM team). Built 20 Dec 2026 with the /signal-matrix skill, using context/icp/icp.md, context/icp/personas.md and context/docs/research. Method: knowledge-base/playbooks/signal-matrix-framework.md and workflow-anatomy.md. Brackets cite research files. **INFERRED** = market assumption not directly stated by a source.

Market note: Kenya is a weak-data market for company-level digital signals (no Kenyan VC-backed ICP, thin LinkedIn coverage INFERRED). Public registries, procurement and job boards carry the signal [signals.md].

## Matrix 1: Segments x personas (angle per cell)

Rows are the three ICP segments from icp.md; columns are the three personas from personas.md. Single product (Starlink Business), so the angle changes per cell, not the product.

| Segment | Target definition (filterable) | Champion: ICT Manager / Head of IT / Operations Manager (INFERRED) | Economic buyer: MD / CEO / Finance Director, or County Governor/CEC (INFERRED) | Influencer: Authorised Reseller / Managed IT Partner (INFERRED) | Priority |
|---|---|---|---|---|---|
| **1. Public sector, multi-facility** | County governments, county health departments and public school networks with many facilities outside fibre | Connect every facility on one dashboard, without waiting for fibre; records and payment systems stay up ("The backup network is vital", Denis Mwai) [customers.md; company.md] | Service reaches residents "closer to home" (Gov. Kang'ata); monthly plans, no contract, 99.9% SLA [customers.md; company.md] | Repeatable county programme: Murang'a went to 170 facilities via Paratus; tenders and UNICEF agreements fund the next ones [customers.md; market.md §7] | **High**: named Kenyan proof, SpaceX Nairobi role targets "schools, hospitals" [hiring.md] |
| **2. Remote private operators** | Lodges and camps, farms, construction, energy and mining sites in rural and peri-urban counties | Replace VSAT or dongles with one kit per site, self-installed in weeks; Performance Kit built for "harsh and remote environments" [competitors.md; company.md] | Run the remote site like the head office: POS, cloud tools, guest Wi-Fi (guest resale allowed on Priority plans) [voice.md; hiring.md] | Managed install, SD-WAN and local billing are reseller services Starlink points to [company.md] | **Medium**: strong fit, no named Kenyan private customer yet [customers.md] |
| **3. Urban continuity (second link)** | Multi-branch payment-heavy organisations (deposit-taking SACCOs, banks, retail chains INFERRED) and public service counters on one fibre line | A second path "independent of terrestrial outages" for payment and eTIMS counters; 50 GB plan "Best for back up connectivity" [company.md; market.md §5, §6] | Avoid lost counter hours at KES 4,200/month per site, tax inclusive, cancel any time [company.md] | Failover design across branches; Business orders open in frozen counties [competitors.md; market.md §4] | **Medium-low**: one named example (Nairobi County); fibre cheaper for primary use [customers.md; competitors.md] |

### Company examples
- Segment 1 (from research): Nairobi City County, Murang'a County, CEMASTEA school programme, Tech Kidz Africa [customers.md]. Signal hit seen: Kirinyaga County Public Service Board hiring 10 ICT Officers [signals.md].
- Segment 2: no verified Kenyan private operator on record. Requires Clay research with filters: Google Places category lodge/camp/farm in rural counties; Mining Cadastre licence holders; BrighterMonday ICT roles at hotels (e.g. Sunset Hotel listing) [signals.md].
- Segment 3 (INFERRED fit): SASRA deposit-taking SACCOs, e.g. Mwalimu National, Stima, Kenya Police, Harambee, Unaitas, Safaricom Sacco; SHOFCO Sacco hiring an ICT Officer [signals.md].

### Prioritisation

| Segment | Signal density | Product fit | Penetrability | Rank |
|---|---|---|---|---|
| 1. Public sector | High (tenders, gazette, county job boards) | High | High (public data) | 1 |
| 2. Remote private | Medium (job boards, maps, mining cadastre) | High | Medium | 2 |
| 3. Urban continuity | Low-medium (registries, job boards; outages are not company-level) | Medium | Medium | 3 |

Sources: [signals.md; customers.md; competitors.md]. Ratings are INFERRED from source availability.

## Matrix 2: Buying signals

Scores: each of the four tests 1 to 5 (5 best). Volume ratings are INFERRED unless a figure is cited. Tools from CLAUDE.md: Clay, n8n, HubSpot; scrapers in tools/.

| # | Type | Signal | Segment(s) | Mother intent | Data source | Tool to detect | Status | Buying reason | Volume | Data access | Story | Total /20 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N1 | Niche | Connectivity tender published (keywords: internet connectivity, satellite, bandwidth, LAN/WAN, last mile) | 1 (and contractors bidding) | Niche-specific: public procurement | tenders.go.ke (PPIP); icta.go.ke/open-tenders | n8n weekly scrape, or Clay HTTP; push to HubSpot | VERIFIED | 5 | 3 | 4 | 5 | **17** |
| U1 | Universal | Hiring ICT roles (ICT Officer, ICT Manager, Head of ICT, Network Engineer) | 1, 2, 3 (keyword and employer filters change) | Hiring specific roles | BrighterMonday listings; LinkedIn Jobs | Clay "Find Jobs at Company"; Apify/n8n for BrighterMonday | VERIFIED | 3 | 4 | 4 | 4 | **15** |
| N6 | Niche | Outage or eTIMS disruption window (subsea cuts, Safaricom outage, KRA notices) | 3 (overlay on 1, 2) | Regulatory changes / news | down.co.ke, outageke.co.ke, KRA notices, news | n8n monitor as timing trigger | VERIFIED (PARTIAL): event-level, not company-level; overlay only | 4 | 5 | 2 | 4 | **15** |
| N2 | Niche | County lookalike of Murang'a / Nairobi: county health or ICT digitisation news, budget line or gazette item | 1 | Lookalike of customers | County news (Google News RSS), Kenya Gazette (new.kenyalaw.org), county PSB job posts | n8n RSS monitor; Clay HTTP | VERIFIED | 4 | 2 | 3 | 5 | **14** |
| N4 | Niche | New remote site appears on Google Maps (lodge, camp, farm, depot) | 2 | Hypergrowth (physical location count) | Google Places API | Clay HTTP (monthly delta) | VERIFIED (COMPOUND): pair with U1 | 3 | 3 | 4 | 3 | **13** |
| U2 | Universal | New ICT leader in last 90 days (Head of ICT, ICT Manager; county Chief Officer ICT) | 1, 2, 3 | New leadership | LinkedIn via Clay "Find People" (title + start date); Kenya Gazette for county appointments | Clay; n8n for gazette PDFs | VERIFIED (PARTIAL): LinkedIn coverage of Kenyan public sector INFERRED thin | 3 | 2 | 3 | 4 | **12** |
| N3 | Niche | New mining or prospecting licence granted or applied | 2 | Niche-specific: licensing event | Mining Cadastre Portal public map; Kenya Gazette application notices | Clay HTTP / n8n scrape | VERIFIED (PARTIAL): map scrape untested | 4 | 2 | 2 | 4 | **12** |
| N5 | Niche | Deposit-taking SACCO adds branches | 3 | Hypergrowth (location count) | SASRA register (176 DT-SACCOs, 2026) as list; Google Places branch count | Clay HTTP (quarterly delta) | VERIFIED (COMPOUND) | 3 | 2 | 4 | 3 | **12** |

### Killed signals (and why)
- **Fundraising (Crunchbase):** segments are public bodies, remote operators and SACCOs, not VC-backed startups [icp.md]. Framework: useless in non-VC markets.
- **Technographics for VSAT or ISP:** BuiltWith cannot see a site's connectivity provider. Framework: backend tech not detectable.
- **"Blocked from Residential" urban businesses:** waitlist status is not visible per company [market.md §4].
- **Website visitors (RB2B):** US companies only per workflow-anatomy.md.

### Build once, reuse
- Universal (one Clay build, new keywords per segment): U1, U2. Niche (own build): N1, N2, N3, N4, N5, N6.
- N4 and N5 share one Google Places build (category and area swap). N2 and U2 share the Kenya Gazette scraper.

## Top signals to build first

Order set by sales-cycle speed, not by raw score (scores above are unchanged). Fast-cycle private-sector signals come first because private operators can buy self-serve online and go live in weeks: "No contracts, 30-day trial", Standard kits "ship in 1-2 weeks" [company.md]. Public tenders route to the Reseller / Market Access track, where procurement cycles are slower (INFERRED: Kenyan tender timelines are not measured in the research) and SpaceX staffs market access, not direct sales [hiring.md].

1. **U1 Hiring ICT roles via BrighterMonday / LinkedIn (15/20).** Highest volume and one build covers all three segments. Live examples already found: hotel, hospital and SACCO ICT roles, plus Kirinyaga County PSB (10 ICT Officers) [signals.md].
2. **N4 + N3 + U1 New remote site / Mining Cadastre + ICT hire (13 and 12/20, compound).** Opens segment 2 where no named customer exists yet: a new lodge, farm or depot on Google Maps, or a new mining licence on the Mining Cadastre, paired with an ICT hire, is a timely, observable reason to talk [signals.md].
3. **N5 SACCO branch openings via SASRA / Kenya Gazette (12/20, compound).** Deposit-taking SACCOs (176 licensed in 2026, per Gazette notice) are a finite, public list; branch growth is the timing trigger for a second link at payment counters [signals.md].
4. **N1 Public connectivity tenders (17/20).** Clearest buying reason (published requirement and budget) and fits the strongest segment, but routes to the Reseller / Market Access track, not self-serve [market.md §7; hiring.md].

Still on the list but not in the first build: N2 County lookalike of Murang'a (14/20), handed to the reseller track with N1 [customers.md]; U2 New ICT leader as a secondary enrichment.

N6 (outages, eTIMS windows) is not a standalone workflow: use it to time sends for segments 1 to 3. Do not claim Starlink fixes KRA platform outages [customers.md].

## Matrix 3: Workflow tracker

| W # | Status | Workflow name | Mother intent | Segment | Persona | Channel | Campaigns | Launch date | Clay URL | Total leads |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Planned | Hiring ICT roles | Hiring specific roles | 1, 2, 3 | Champion | | | | | |
| 2 | Planned | New remote site / mining licence + ICT hire | Location growth / licensing (compound) | 2 | Champion | | | | | |
| 3 | Planned | SACCO branch growth | Location growth (compound) | 3 | Champion | | | | | |
| 4 | Planned | Connectivity tenders (Reseller / Market Access track) | Public procurement | 1 | Economic buyer + Influencer | | | | | |
| 5 | Planned | Murang'a lookalike counties (Reseller / Market Access track) | Lookalike of customers | 1 | Economic buyer | | | | | |
| 6 | Planned | New ICT leader | New leadership | 1, 2, 3 | Champion | | | | | |
| 7 | Planned | Outage / eTIMS timing overlay | News trigger | 1, 2, 3 | All | | | | | |
