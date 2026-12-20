# GTM System: Starlink Business, Kenya (outbound)

Built 20 Dec 2026 from context/icp (icp.md, personas.md, signal-matrix.md) and context/docs/research. Brackets cite those files. **INFERRED** = design choice or assumption not stated in a source. Tools are those listed in CLAUDE.md: Claude Code, Clay, n8n, HubSpot, tools/rex, tools/crawl4ai, tools/agent-browser, Smartlead (email sending); LinkedIn outreach alongside, tool not yet chosen.

## Flow at a glance

```mermaid
flowchart TD
  A[0. Context OS<br/>Claude Code + repo] --> B[1. Buying signals<br/>n8n schedules, Clay]
  B --> C[2. Find companies<br/>Clay Companies table]
  C --> D[3. Enrich<br/>Clay]
  D --> E{4. ICP fit check}
  E -- Not a fit --> X[Suppress + log reason]
  E -- Fit --> F{5. Route by segment}
  F -- Segment 1 public sector --> R[Reseller / Market Access track<br/>HubSpot pipeline]
  F -- Segment 2 remote private --> G[6. Find people]
  F -- Segment 3 urban continuity --> G
  G --> H{7. Find + verify email}
  H -- Valid --> I[8. Sequence: email + LinkedIn]
  H -- Not valid --> L[8. LinkedIn only]
  I --> J{9. Reply handling}
  L --> J
  J --> K[10. HubSpot CRM]
  R --> K
  K --> W[11. Weekly feedback loop]
  W --> A
```

## Step 0: Context OS

| | |
|---|---|
| What happens | Every session starts by reading CLAUDE.md, this week's weekly-priorities file, context/icp and context/docs/research. Signals, angles, objections and facts come only from these files |
| Tool | Claude Code (reads the repo); GitHub (version history) |
| Decision: is the fact in research with a source? | Yes: use it with the citation. No: mark INFERRED or leave it out (CLAUDE.md rules) |
| Decision: does copy need a claim (price, SLA, speed)? | Yes: take it from company.md and the facts file `context/messaging/facts.md` (to be created from knowledge-base/playbooks/templates/facts-template.md); anything not there renders as a placeholder, never invented |

## Step 1: Buying signals (always-on)

Build order from signal-matrix.md (Approved): 1 Hiring ICT roles, 2 New remote site / mining licence + ICT hire, 3 SACCO branch openings, 4 Public connectivity tenders.

| Signal | Source | Tool | Run frequency (INFERRED from workflow-anatomy.md periodicity) |
|---|---|---|---|
| Hiring ICT roles | BrighterMonday listings; LinkedIn Jobs | n8n scrape (BrighterMonday); Clay "Find Jobs at Company" (LinkedIn) | Weekly |
| New remote site | Google Places API (lodge, camp, farm, depot by county) | Clay HTTP, monthly delta | Monthly |
| Mining licence | Mining Cadastre public map; Kenya Gazette notices | n8n scrape | Weekly |
| SACCO branch openings | SASRA register (176 DT-SACCOs, 2026) + Google Places branch count | Clay HTTP, quarterly delta | Quarterly |
| Public connectivity tenders | tenders.go.ke (PPIP); icta.go.ke/open-tenders | n8n scrape | Weekly |
| Outage / eTIMS window (timing overlay only) | down.co.ke, outageke.co.ke, KRA notices | n8n monitor | Daily |

Sources: [signal-matrix.md; signals.md]

Every hit lands as one row in a Clay **Signals** table (via n8n webhook) with: signal type, date seen, raw source URL, employer or entity name.

| Decision | Answer leads to |
|---|---|
| Does the hit match the keyword list for its signal? | Yes: keep. No: drop |
| Seen this company for the same signal inside the suppression window? | Yes: skip. No: continue. New signal type for a known company: re-enter (workflow-anatomy.md deduplication) |
| Is it a public tender? | Yes: tag Reseller / Market Access track, continue to Step 2 for the buying entity. No: continue |
| Is it an outage / eTIMS window? | Yes: do not create leads; set a "timing" flag that Step 8 reads to schedule sends. No: continue |

## Step 2: Find companies

| | |
|---|---|
| What happens | Resolve each signal's employer or entity name to one company record with a domain and location, in a Clay **Companies** table |
| Tool | Clay (company enrichment; Claygent web lookup as fallback); n8n for the SASRA list import |

| Decision | Answer leads to |
|---|---|
| Domain found by Clay enrichment? | Yes: Step 3. No: Claygent searches the company website from the job post or listing |
| Still no domain? | Public body: keep with the county/ministry site. Private company: hold in a "no domain" view for LinkedIn-only outreach (Step 8) |
| Company already in HubSpot as open deal or customer? | Yes: do not prospect; notify the owner in HubSpot. No: Step 3 |

## Step 3: Enrich

| | |
|---|---|
| What happens | Add the fields the ICP fit check and copy need: county; urban or rural; industry; number of sites (Google Places); employees where available; secondary signals (ICT hire, new site, branch growth, new ICT leader) |
| Tool | Clay (enrichment, Google Places via HTTP, Claygent for website facts); Clay prompts per knowledge-base/playbooks/clay |
| Rule | 2 to 4 secondary enrichments per workflow, no more (workflow-anatomy.md) |

| Decision | Answer leads to |
|---|---|
| County is one of the frozen counties (Nairobi, Kiambu, Mombasa, Machakos, Murang'a, Kirinyaga, Kwale, Kilifi)? | Yes: tag "frozen county"; Business orders were open in Westlands on 4 Oct and 20 Dec 2026, so continue, but no SLA claim unless the cell is marked Available [market.md §4; company.md]. No: continue |
| Site count known? | 2 or more: tag multi-site (dashboard and unlimited locations angle). 1: single-site. Unknown: treat as single-site [company.md] |
| Can fibre availability at the site be detected? | No reliable public source in the research: do not use as a filter; use rural/urban as the proxy (INFERRED) |

## Step 4: ICP fit check

Rules from icp.md, applied as Clay formula columns (pass/fail with reason).

| Decision | Answer leads to |
|---|---|
| Matches a "Not a fit" row (household; urban single-site buying a main line on price; coastal-only use on a Business plan; reseller without authorisation)? | Yes: suppress, store the reason. Coastal-only: tag for Global Business instead [icp.md; company.md] |
| Public body or institution (county, health facility network, school network)? | Yes: Segment 1 |
| Rural or peri-urban private operator (lodge, camp, farm, construction, energy, mining)? | Yes: Segment 2 |
| Urban multi-branch, payment-heavy (deposit-taking SACCO, bank, retail chain) or public service counter? | Yes: Segment 3 |
| None of the above? | Hold in a "review" view; Claude Code reviews weekly and either adds a rule or suppresses |

## Step 5: Route by segment

| Segment | Route | Angle source | Offer |
|---|---|---|---|
| 1. Public sector | Reseller / Market Access track: HubSpot pipeline, handed to an authorised reseller (e.g. Paratus, which delivered Murang'a) or SpaceX market access; no self-serve sequence (INFERRED routing) | signal-matrix.md Matrix 1, row 1 | Programme rollout across facilities [customers.md] |
| 2. Remote private | Self-serve outbound sequence (Step 6 onward) | Matrix 1, row 2 | Standard kit KES 46,008 + plan from KES 4,200/month; Performance Kit for harsh sites [company.md] |
| 3. Urban continuity | Self-serve outbound sequence, second-link angle | Matrix 1, row 3 | Business 50 GB "Best for back up connectivity" [company.md] |

| Decision | Answer leads to |
|---|---|
| Expected spend over USD 1M a year (many sites)? | Yes: Enterprise account path (account management) [company.md]. No: self-serve or reseller |
| Needs managed install, SD-WAN, local billing or M-Pesa? | Yes: offer reseller referral (Karibu Connect, Paratus, Vizocom list) [competitors.md]. No: Starlink online checkout |

## Step 6: Find people

| | |
|---|---|
| What happens | Find the champion and economic buyer at each company |
| Tool | Clay "Find People" (titles below); Claygent on the company website and the job post as fallback |
| Titles (INFERRED, from personas.md) | Champion: ICT Manager, Head of IT, Operations Manager. Economic buyer: Managing Director, CEO, Finance Director |

| Decision | Answer leads to |
|---|---|
| Champion found? | Yes: champion is the primary contact. No: economic buyer becomes primary |
| Neither found? | Company-level LinkedIn page only, or drop if no channel (LinkedIn coverage of Kenyan SMEs is thin, INFERRED) |
| Signal is an ICT hire? | The hiring manager or Head of IT is primary; never contact the job applicant pool |

## Step 7: Find and verify emails

| | |
|---|---|
| What happens | Email waterfall across Clay's providers, then a verification step |
| Tool | Clay email waterfall + verification (e.g. ZeroBounce, per knowledge-base/playbooks/clay/expert.md) |

| Decision | Answer leads to |
|---|---|
| Verified valid? | Yes: email + LinkedIn sequence |
| Catch-all or risky? | LinkedIn only (protects sender reputation) |
| Invalid or not found? | LinkedIn only; if no LinkedIn profile either, drop the contact |

## Step 8: Sequence (email and LinkedIn)

| | |
|---|---|
| What happens | Each workflow gets a spec (/build-workflow-spec), then copy (/campaign-copy) from that spec only, with the facts gate and copy rules (copy-iron-laws.md, copy-bans.yaml, no em dashes). Signal line + segment angle + persona objection handling |
| Tool | Claude Code (spec and copy skills); Smartlead for email sequences; LinkedIn steps run alongside (manual until a LinkedIn tool is chosen); /inbox-placement-test before scaling volume |
| Copy guardrails from research | Do not promise zero downtime (SLA 99.9%, 20% credit, exclusions); do not claim "same day" (kits ship 1-2 or 6-8 weeks); do not claim Starlink fixes KRA eTIMS outages [company.md; competitors.md; customers.md] |

| Decision | Answer leads to |
|---|---|
| Copy approved by the GTM team? | Yes: load to Smartlead (email) and the LinkedIn queue. No: revise. Nothing sends without approval (CLAUDE.md: ask before sending) |
| Timing flag from an outage / eTIMS window? | Yes: send the continuity variant within the window for Segment 3. No: normal schedule |
| Email channel available? | Yes: email plus LinkedIn touches. No: LinkedIn-only variant |

## Step 9: Reply handling

| Reply type | Action |
|---|---|
| Positive, wants to buy now | Send the self-serve link (starlink.com/ke/business) or book a call; create HubSpot deal |
| Wants install, managed service or local billing | Refer to an authorised reseller; HubSpot deal in the Reseller track |
| Objection (price vs fibre, kit cost, tax, speed, SLA) | Reply from the objection lines in personas.md, with facts from company.md |
| Wrong person | Ask for the right contact; add them in Clay and restart at Step 7 |
| Not now | HubSpot task to re-check when a new signal fires |
| Unsubscribe or negative | Suppress in Smartlead and HubSpot |

Tool: Smartlead inbox + HubSpot; reply classification can be drafted by Claude Code, with a person approving each response (INFERRED).

## Step 10: CRM (HubSpot)

| | |
|---|---|
| What happens | System of record for companies, contacts, deals and suppression |
| Tool | HubSpot; n8n syncs Clay rows and Smartlead events into HubSpot |
| Pipelines (INFERRED) | Self-serve assist (Segments 2, 3); Reseller / Market Access (Segment 1 and reseller referrals) |
| Properties | Segment, signal type, signal date, source URL, persona, county, frozen-county flag, multi-site flag, workflow number (signal-matrix.md Matrix 3) |

| Decision | Answer leads to |
|---|---|
| Contact already exists? | Yes: update, do not duplicate. No: create |
| Deal closed won or lost? | Record reason; feed Step 11 |

## Step 11: Weekly feedback loop

| | |
|---|---|
| What happens | Every week: pull results per workflow (sent, bounces, replies, positive replies, deals) from HubSpot and Smartlead; Claude Code writes findings to knowledge-base/learnings, updates signal-matrix.md tracker and scores, refines icp.md rules (from the Step 4 review view), and logs changes in the work log; next week's priorities go in weekly-priorities |
| Tool | HubSpot reports, n8n export, Claude Code |

| Decision | Answer leads to |
|---|---|
| Workflow below its reply-rate target? | Iterate one thing (copy angle, enrichment, data source) per workflow-anatomy.md. Targets are not set yet: set them after a baseline period (no invented numbers) |
| Signal still underperforms after iterations? | Kill it and record why in signal-matrix.md (framework guardrail) |
| New objection or fact appears in replies? | Add to personas.md or research with the source |
| Many companies in the review view? | Add an ICP rule or suppress |

## Four pillars check

| Pillar | How the system meets it | Gap |
|---|---|---|
| Clean data | Every signal row keeps its source URL and date; one company record per domain; HubSpot dedupe; email verification before send; suppression list shared by Clay, Smartlead and HubSpot; facts only from cited research | No public fibre-availability data; LinkedIn coverage of Kenyan SMEs thin (INFERRED) |
| Always-on signals | n8n schedules per signal (daily to quarterly); new signal re-enters known companies | Mining Cadastre map scrape untested; BrighterMonday scraping terms to check before automating |
| Composable workflows | Universal builds (ICT hiring, new leader) reused across segments by keyword swap; one Google Places build for remote sites and SACCO branches; one Kenya Gazette scraper for mining and leadership; one spec + copy pipeline per workflow | LinkedIn outreach tool not chosen, so the LinkedIn step is manual |
| Tight feedback loops | Weekly review writes back into signal-matrix.md, icp.md, personas.md, learnings and the work log | Reply-rate targets unset until a baseline exists |

## To decide before build
- LinkedIn outreach tool (email sending is Smartlead).
- Kenya Data Protection Act requirements for cold outreach (not in the research; check before sending, INFERRED requirement).
- Who owns the Reseller / Market Access handoff in HubSpot.
