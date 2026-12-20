# Starlink Kenya GTM Context OS

## Company
Starlink, a division of SpaceX, sells satellite internet kits and Business plans (KES 4,200 to 34,600/month) to Kenyan businesses since July 2023, direct online and through authorised resellers (source: context/docs/research/company.md).

## How this folder works
- context/icp: icp.md (five-layer ICP, not-a-fit list) and personas.md (champion, economic buyer, influencer) and signal-matrix.md (segments x personas, buying signals, workflow tracker). Read before targeting or writing for any audience.
- context/positioning: positioning, value props, competitor framing. Read before any messaging or campaign work.
- context/messaging: approved messages, tone, proof points. Read before drafting any copy.
- context/brand-kit: logos, colors, fonts, style notes. Read before producing anything visual.
- context/docs/research: raw research and source material. Read when you need a fact or its source.
- context/docs/gtm-system.md: outbound GTM system end to end (signals to CRM to weekly loop). Read before building or changing any workflow.
- knowledge-base/playbooks: repeatable how-to processes. Read before running a recurring task.
- knowledge-base/learnings: what worked and what did not. Read before planning new experiments.
- meetings: notes and decisions from meetings. Read when picking up prior conversations.
- output/campaigns: ict-hire-multi-site/workflow-spec.md (STRUCTURE-APPROVED) and future campaign assets.
- tools: scripts and integrations. Read before building or running automation.
- weekly-priorities: one file per ISO week (YYYY-Www.md). Read at the start of every session.
- work-log: one file per ISO week, same name as the priorities file. Log changes here.
- .claude/skills: reusable skills, listed below. Read the matching SKILL.md before starting that task.
- knowledge-base/playbooks also holds copy rules (copy-iron-laws.md, copy-bans.yaml, copy-frameworks.md), Clay references (clay/) and workflow-anatomy.md. Read before copy or Clay work.

## Skills
- /signal-matrix: build ICP and signal matrices
- /campaign-strategy: generate and rank 15 to 25 campaign ideas
- /build-workflow-spec: turn one idea into a workflow spec
- /campaign-copy: write cold email and DM copy from an approved spec
- /campaign-qa: QA a Clay table or campaign against its spec
- /campaign-contract: write the build sheet for one Clay campaign
- /clay-build-plan: write a step-by-step Clay build guide and diagram
- /design-clay-table-json: write the Clay table JSON from a contract
- /import-clay-table: import and test a table in Clay
- /build-clay: build or audit a Clay outbound workbook
- /prompt-builder: write per-row prompts for Clay AI columns
- /save-clay-schema: save an approved table to the registry
- /export-tables: export Clay tables to CSV
- /calculate-costs: report spend and credits for one Clay table
- /workspace-cost-audit: report a month of Clay workspace spend
- /inbox-placement-test: test cold email inbox placement
- /miro-gtm-flowchart: draw the GTM system on Miro
- /agent-browser: drive a browser to interact with sites
- /crawl4ai: crawl sites into Markdown for research

## Rules
- Cite a source for every company fact.
- Never invent numbers. If a figure is missing, say so.
- No em dashes in any copy.
- Ask before sending or publishing anything.
- Log every change in this week's work log.

## Tools
- Clay: enrichment and workflow tables (built from Week 2, per the build brief)
- HubSpot: CRM
- n8n: workflow automation
- tools/rex: unofficial Python client for Clay's internal API, used by the Clay skills
- tools/agent-browser: browser automation CLI for Claude Code
- tools/crawl4ai: local web crawler for research
- Smartlead: outbound email sending; LinkedIn outreach runs alongside (no LinkedIn tool chosen yet)
