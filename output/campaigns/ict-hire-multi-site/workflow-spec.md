# Workflow Spec: ICT hire at a remote or multi-site operator (ict-hire-multi-site)

**Status:** STRUCTURE-APPROVED 2026-12-20 · copy pending

Built with /build-workflow-spec from CLAUDE.md, context/icp/icp.md, context/icp/personas.md, context/icp/signal-matrix.md (signal U1, workflow 1 in Matrix 3) and context/docs/gtm-system.md. Facts file `context/messaging/facts.md` does not exist yet: every specific claim is a `{{placeholder}}` until /campaign-copy creates it. Titles marked INFERRED follow personas.md.

## 1. Mother Intent (Trigger) [ENGINE]

A Kenyan hospitality, agribusiness or multi-branch SACCO/retail company posted a job for an ICT or network role in the last 30 days.

Catalog match: ⭐ Hiring specific roles (knowledge-base/playbooks/workflow-anatomy.md).

## 2. Inclusion / Exclusion [ICP]

**Include**
- Geography: Kenya.
- Segment 2 (primary lead verticals): hotels, safari lodges and camps, resorts; agribusinesses (farms, tea, coffee, flower, horticulture, dairy).
- Segment 3: deposit-taking SACCOs on the SASRA register; retail chains with 2 or more branches.
- Trigger definition: job title matches the S1 keyword list, posted 30 days ago or less, Kenya location.
- Recipient: champion (hiring manager, Head of ICT, ICT Manager, Operations Manager); fallback economic buyer (Managing Director, CEO, Finance Director). Titles INFERRED [personas.md].
- Size: no headcount filter (no Kenyan size data in research); footprint comes from S3.

**Exclude** (each is a boolean checked inside S1; any true = no send, reason stored)

| Who | Why |
|---|---|
| Public bodies (county public service boards, ministries, KMTC, public hospitals) | Segment 1: routes to the Reseller / Market Access track [gtm-system.md Step 5] |
| Telecoms, ISPs, Starlink resellers | Competitors or partners, not buyers |
| Open HubSpot deal or existing customer | Already in pipeline [gtm-system.md Step 2] |
| Staffing-agency post with no named client | No buyer to contact; if the client is named, the client is the company |
| Single-site hospitality or agribusiness in Nairobi City County | Urban single site buying a main line is "Not a fit" [icp.md]. Multi-site groups headquartered in Nairobi stay in |
| Single-branch SACCO or retailer | Fails the Segment 3 definition |

## 3. Sources [ENGINE]

| What | Source | Tool |
|---|---|---|
| Trigger | BrighterMonday ICT listings; LinkedIn Jobs (Kenya) | n8n weekly scrape (check BrighterMonday terms before automating); Clay "Find Jobs at Company" |
| Company record and industry | Company website, LinkedIn company page | Clay company enrichment; Claygent fallback |
| Site count | Google Places API (listings matching the company name in Kenya) | Clay HTTP |
| SACCO match | SASRA register (176 deposit-taking SACCOs, 2026) | n8n one-time import, refreshed yearly |
| Exclusion check | HubSpot companies and deals | n8n lookup |
| People | LinkedIn profiles; company website | Clay Find People; Claygent fallback |
| Emails | Clay email providers plus verification | Clay email waterfall + verification |

## 4. Signals table [ENGINE]

| # | Signal | Role | How it's read | Output |
|---|---|---|---|---|
| S1 | ICT job posted at an eligible company | **trigger** | Title regex (case-insensitive) `ICT Officer\|ICT Manager\|Head of ICT\|IT Manager\|IT Officer\|Network (Engineer\|Administrator)\|Systems Administrator\|IT Support` AND posted ≤ 30 days AND Kenya location AND none of the Section 2 exclusion booleans is true | Boolean (fire / don't fire), exclusion reason stored |
| S2 | Vertical group | **router** | Keyword match on company industry + Google Places category: `hotel\|lodge\|camp\|resort\|safari` = hospitality; `farm\|agri\|tea\|coffee\|flower\|horticulture\|dairy` = agribusiness; `supermarket\|retail` = retail; SACCO = exact match to SASRA register. No match: AI classification column with hard enum | Enum: `hospitality` / `agribusiness` / `finance_retail` / `other` (`other` excluded) |
| S3 | Site footprint | **router** | Count of Google Places listings in Kenya matching the company name (SACCOs: branch listings). Clusters: 1 = single site; 2 or more = multi-site | Enum: `single_site` / `multi_site` (no raw count reaches copy) |
| S4 | County of the job | **context-clause** | Job post location field matched to a list of Kenya's counties | Text, e.g. `Narok`; blank if the post gives only "Kenya" |
| S5 | Frozen county | **context-clause** | Boolean: S4 is Nairobi, Kiambu, Mombasa, Machakos, Murang'a, Kirinyaga, Kwale or Kilifi. Guardrail: true removes SLA and availability claims from copy; never routes [market.md §4; company.md] | Boolean |
| S6 | Several ICT roles open | **context-clause** | Count of matching ICT posts from the same company in last 30 days. Clusters: 1 = one role; 2 or more = building a team | Boolean `multiple_ict_roles` |

Routing axes: 2. Vertical group (3 routable values) x footprint (2 values) = 6; SACCO/retail single site is excluded = **5 cells**.

## 5. Routing matrix with angles [ENGINE]

Branch coverage: every cell has S1 (role title) and S2/S3 (cell). S4 may be blank, so no angle depends on the county. S5 and S6 are booleans present on every row.

| Cell | Deterministic read | What it tells us (inferred situation) | The angle it earns |
|---|---|---|---|
| **1. Hospitality, single site** | S2 = `hospitality` AND S3 = `single_site` | A lodge, camp or resort outside Nairobi City is putting ICT under a dedicated hire at one property; guest Wi-Fi, point-of-sale and booking systems at that property become that person's remit | **Reliable connectivity for the guest-facing systems at one property.** The new hire is choosing the line that carries guest Wi-Fi, POS and booking systems; one kit at the property runs all three, with Starlink's own Kenya page naming POS, back-of-house and Wi-Fi hotspots for hospitality [voice.md]. Live in `{{ship_time_standard}}`, `{{contract_terms}}`. Optional note only: Priority plans also permit paid guest Wi-Fi resale [hiring.md]; not the lead, since many Kenyan lodges bundle Wi-Fi into room rates (GTM team input, INFERRED) |
| **2. Hospitality, multi-site** | S2 = `hospitality` AND S3 = `multi_site` | A hotel or lodge group is hiring ICT to look after several properties, some in other counties; the hire will standardise connectivity across sites with different local providers | **One connectivity standard across every property.** Same kit and plan at each property, managed from one dashboard, unlimited locations on one account, instead of a different provider per county [company.md]. Group rollouts with installation and SD-WAN through authorised resellers |
| **3. Agribusiness, single site** | S2 = `agribusiness` AND S3 = `single_site` | A farm, estate or processing site is bringing ICT in-house at one rural location; it runs or plans systems (sensors, cameras, cloud records, payroll) from that site | **Connectivity for the field, not just the office.** One kit covers the farm office and field systems; Starlink's Kenya page names agriculture for real-time sensor data [voice.md]. No trenching, self-install, Performance Kit built for harsh outdoor sites [company.md] |
| **4. Agribusiness, multi-site** | S2 = `agribusiness` AND S3 = `multi_site` | An agribusiness with several farms, estates, depots or pack-houses is hiring ICT to connect them; sites are rural and spread out | **Every farm and depot on the same network.** One kit per site, monitored from one dashboard, sites added as the business grows [company.md]. Linking sites through SD-WAN is a reseller service |
| **5. SACCO / retail, multi-site** | S2 = `finance_retail` AND S3 = `multi_site` | A deposit-taking SACCO or retail chain with branches is hiring ICT; branch counters run payments and online systems over terrestrial links | **A second line for every branch counter.** A path "independent of terrestrial outages" [voice.md] on the plan Starlink calls "Best for back up connectivity" [company.md]; a second line, never a fibre replacement. Frozen-county branches can still order Business [market.md §4] |

Context-clauses (all cells, never change the cell):
- S4: names the site's county when present.
- S5 = true: no SLA or availability claims (SLA covers only cells marked Available) [company.md].
- S6 = true: frame as "the ICT team you're building" instead of "your new ICT hire".

Guardrails (all cells): no "zero downtime"; no "same day"; no price comparison with fibre; no claim that Starlink fixes KRA eTIMS outages; prices, ship times and terms stay `{{placeholders}}` until facts.md exists [company.md; competitors.md; customers.md].

## 6. Variables contract [ENGINE]

| Variable | Source field | Exists in branches |
|---|---|---|
| `{{first_name}}` | Clay Find People: first name | All |
| `{{company_name}}` | Clay company enrichment: cleaned company name | All |
| `{{role_title}}` | S1: job title from the post | All |
| `{{vertical_group}}` | S2 enum | All (routing only) |
| `{{site_footprint}}` | S3 enum | All (routing only) |
| `{{site_county}}` | S4 | All, may be blank: copy must have a version without it |
| `{{frozen_county}}` | S5 boolean | All (guardrail only, never printed) |
| `{{multiple_ict_roles}}` | S6 boolean | All (switches hire vs team phrasing) |
| `{{ship_time_standard}}` | facts.md (pending) | All; placeholder until facts.md |
| `{{contract_terms}}` | facts.md (pending) | All; placeholder until facts.md |
| `{{backup_plan_name}}` | facts.md (pending) | Cell 5 |
| `{{reseller_option}}` | facts.md (pending) | Cells 2 and 4 |
| `{{sender_name}}` | Smartlead sender profile | All |

No variable for site count, price or SLA percentage: copy may not state them until facts.md holds them.

## 7. Cadence & channel [ENGINE]

- Periodicity: always-on. Trigger runs weekly (job postings are high velocity per workflow-anatomy.md). A company re-enters only when a new ICT post appears after its suppression window; window length set at launch.
- Channel: email via Smartlead plus LinkedIn alongside (manual until a LinkedIn tool is chosen) [CLAUDE.md].
- Verified email: email + LinkedIn. Catch-all, risky or no email: LinkedIn only [gtm-system.md Step 7].
- Sends only after GTM team approval of copy; /inbox-placement-test before scaling volume [gtm-system.md Step 8].
- Sequence steps and timing: defined in /campaign-copy.

## Definition of done

- [x] Mother intent: one sentence, signal-led, catalog-matched
- [x] Inclusion: ICP box + trigger + recipient [ICP]
- [x] Exclusion with reasons
- [x] Sources: trigger + every enrichment
- [x] Signals table: deterministic reads, roles declared (trigger / router / context-clause)
- [x] Count clusters declared (S3, S6)
- [x] Routing matrix with angle column complete
- [x] Branch coverage checked
- [x] Variables contract mapped
- [x] Engine/ICP markers on every section
- [x] Cadence & channel declared

Next: /campaign-copy (GATE 1 reads this file).
