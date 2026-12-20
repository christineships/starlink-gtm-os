# ICP: Starlink Business, Kenya

Built only from public sources in context/docs/research (checked 20 Dec 2026). Each line cites its research file in brackets. **INFERRED** = a market assumption drawn from the cited evidence.

## Summary
Three segments, ranked by strength of public evidence: (1) county governments and public institutions connecting many rural facilities, (2) private operators running remote sites beyond fibre, (3) urban sites that need a second link for payments or records. Entry cost per site: KES 46,008 Standard kit plus KES 4,200 to 34,600 a month, tax inclusive [company.md].

## Layer 1: Firmographic

### Priority segments

| # | Segment | Who exactly | Why Starlink wins here | Proof in Kenya | Evidence strength | Route |
|---|---|---|---|---|---|---|
| 1 | Public sector, multi-facility | County governments; county health departments and their facilities; public school networks | Many rural sites at once, beyond fibre; digital records and payment systems | Murang'a County: 170 public health facilities live via Paratus; Nairobi City County Customer Service Centre backup; 30 CEMASTEA schools; SpaceX's Nairobi role targets "schools, hospitals, and other high-impact customers"; open tenders (ICTA satellite last-mile framework, UNICEF school/health agreements, 5,760-hospital connectivity project) | **Strong**: named, on-record, multiple counties | Reseller-led programmes (Paratus) and tenders | 
| 2 | Remote private operators | Lodges and camps, farms, construction and energy sites, mining | No fibre; replaces GEO VSAT or mobile dongles; Starlink's own Kenya page lists Construction, Agriculture, Hospitality, Energy | Vodacom built Starlink offers for mining, oil and gas, agriculture, tourism; Vizocom sells VSAT failover to mining and construction; ex-Liquid Kenya CEO: rural focus means "they're certainly going to get more numbers" | **Medium**: industry lists and reseller claims; no named Kenyan private customer on record | Resellers (Karibu Connect, Vizocom, Paratus) or online |
| 3 | Urban continuity (second link) | Sites whose revenue or service runs on one fibre line: payment counters, POS, online eTIMS, records | Independent path when fibre or subsea cables fail; 50 GB plan is "Best for back up connectivity" | Nairobi City County added Starlink as backup for Nairobi Pay; 2024 cable cuts; Business orders open in Westlands while Residential is waitlisted | **Medium-low**: one named example (public sector); fibre is cheaper and faster for primary use; Starlink median speed down 26% | Online (Business 50 GB) or reseller with failover |

Sources: [customers.md; hiring.md; market.md §4, §5, §7; competitors.md; company.md; voice.md]

### Deprioritised
- Single-site urban SMEs buying Starlink as their main line: fibre 100 Mbps is KES 5,000 vs Starlink 500 GB at KES 10,600 plus kit; Kenyan users call it "the worst option" against alternatives [competitors.md; customers.md].
- Long-tail sectors with no Kenyan proof yet (manufacturing SMEs, retail chains, fleets, NGOs): only unverified reseller testimonials [customers.md]. Revisit when a named case appears.

### Common attributes

| Attribute | Fit | Evidence |
|---|---|---|
| Location | Segments 1 and 2: rural and peri-urban, outside fibre. Segment 3: urban, including frozen counties (Business orders open) | [market.md §4, §5, §8; competitors.md] |
| Size per site | 2-4 users (500 GB), 5-10 users (1 TB), 10-20 users (2 TB); 50 GB "Best for back up connectivity and small businesses" | Starlink tier guidance [company.md] |
| Sites | Multi-site preferred: "add as many locations as needed", one dashboard | [company.md] |
| Spend band | Under USD 1M a year: online Business account or reseller. Over USD 1M: Enterprise account (bulk, wire payment, pooling, VPN) | [company.md; hiring.md] |

## Layer 2: Technographic

| Current setup | Why it fits | Evidence |
|---|---|---|
| No fibre at the site, or fibre blocked by wayleave delays | Satellite needs no trenching; self-install | [market.md §8; company.md] |
| Legacy GEO VSAT (Viasat, GlobalTT, WafaNet and others) | LEO latency about 53 ms; Vizocom sells hybrid failover to GEO VSAT | [competitors.md] |
| Cellular dongles or mobile coverage only | Cited as the prior setup in island school/clinic and farm stories | [customers.md] (unverified / non-Kenyan) |
| Single terrestrial link running POS, cloud ERP or online eTIMS (Portal, eCitizen, OSCU) | Online eTIMS needs "a stable internet connection"; Starlink used "as secondary or tertiary backup" | [market.md §6; company.md] |
| Multiple sites needing one network | SD-WAN bonding via authorised resellers | [company.md] |

## Layer 3: Intent signals

| Signal | Evidence |
|---|---|
| Opening or expanding a remote site (lodge, farm, clinic, mine, branch) | [signals.md] INFERRED |
| Hit by an outage (2024 subsea cable cuts; recurring business-continuity activations) | [market.md §5; signals.md] |
| eTIMS enforcement in a poorly connected area | [market.md §6; signals.md] |
| Bidding on or funded by connectivity tenders (ICTA satellite last-mile framework, UNICEF school/health LTAs, health facility project) | [market.md §7; signals.md] |
| Wants to sell guest Wi-Fi (hotels, cafes, landlords); allowed on Priority plans | [hiring.md; signals.md] |
| Urban business blocked from Residential (8-county waitlist) while Business orders go through | [market.md §4; signals.md] |
| Approached by a new Starlink channel (Safaricom/Vodacom resale, Mawingu hubs) | [competitors.md; signals.md] |

## Layer 4: Persona
Detailed in [personas.md](personas.md). Titles are INFERRED, anchored to Kenyan public examples [customers.md].

| Role | Titles (INFERRED) | Kenyan public example |
|---|---|---|
| Champion | ICT Manager / Head of IT / Operations Manager | Tiras Njoroge, Chief Officer, ICT Infrastructure, Nairobi City County (Starlink backup for Nairobi Pay) |
| Economic buyer | Managing Director / CEO / Finance Director | Gov. Irungu Kang'ata, Murang'a County (170 health facilities on Starlink) |
| Influencer | Authorised Starlink Reseller / Managed IT Partner | Joseph Kibwott, MD, Paratus Kenya (delivered Murang'a) |

Kenyan public deployments that fit this ICP: Nairobi City County Customer Service Centre (backup link) and Murang'a County's 170 public health facilities (rural reach) [customers.md].

## Layer 5: Engagement readiness

| Ready now | Not ready yet | Evidence |
|---|---|---|
| Site has a clear view of the sky and stable power | Obstructed site or unstable power (both void the SLA) | [company.md] SLA exclusions |
| Budget for KES 46,008 Standard kit (or KES 267,408 Performance) plus monthly fee, tax inclusive | Comparing on price per Mbps with fibre available | [company.md; competitors.md] |
| Can wait 1-2 weeks (Standard) or 6-8 weeks (Performance) to go live | Needs same-day go-live | [company.md] |
| Can pay online by card, or buys through a reseller | Needs local invoicing/credit terms without a reseller | [company.md; competitors.md] |
| Can complete Kenyan ID verification | Cannot meet CA identity checks | [market.md §3] |
| Accepts 99.9% SLA with 20% credit as sole remedy | Needs guaranteed zero downtime | [company.md] |

Route to buy: Starlink online (Business account) below USD 1M a year; authorised reseller for managed services, SD-WAN and local billing; Enterprise account above USD 1M [company.md; hiring.md].

## Not a fit

| Who | Why | Evidence |
|---|---|---|
| Single-site urban business with fibre available, choosing on price | Safaricom 100 Mbps fibre KES 5,000 vs Starlink 500 GB KES 10,600 plus kit | [competitors.md] |
| Buyers needing same-day connection where fibre exists | Safaricom installs within 48 hours; Starlink kits ship in weeks | [competitors.md] |
| Bandwidth-heavy sites expecting fibre-like speed | Kenya median 34.55 Mbps (March 2026), down 26% in a year | [market.md §4] |
| Buyers who need an SLA on a Mini kit, data pool or bonded gateway | SLA excludes them | [company.md] |
| Coastal or territorial-water use on a Business plan | Business is inland only; needs Global Business (from KES 39,000) | [company.md] |
| Anyone planning to resell access without authorisation (non-Priority plans) | Kenya terms forbid it | [hiring.md] |
| Households in frozen counties | Residential is waitlisted; out of scope for Business GTM | [market.md §4] |
| Urban buyers already well served by fibre | "If you're in any major town in Kenya, why would you bother with Starlink?" (Emmanuel Chenze, ICT consultant) | [customers.md] |

## Working assumptions (INFERRED)
- Business orders stay open in frozen counties (observed in Westlands, 4 Oct and 20 Dec 2026) [market.md §4].
- Segment ranking (1 public sector, 2 remote private, 3 urban continuity) follows evidence strength, not deal size; deal sizes by segment are not public [customers.md; hiring.md].
- Segment 2 is promoted to Strong once one named Kenyan private operator is on record [customers.md].
