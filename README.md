# Rishabh Mathur

## GTM Engineering Portfolio

I build practical GTM workflows that combine **data, AI, automation, enrichment, and sales intelligence** to solve real go-to-market problems.

My projects focus on turning fragmented prospect and account data into **qualified opportunities, actionable intelligence, personalized outreach, and automated sales workflows.**

---

## Featured Projects

### 01. Healthcare GTM & Opportunity Intelligence

**Inspired by:** EnableComp

**Problem**

Healthcare sales teams often have a large universe of hospitals and health systems, but not every account represents an equally strong or timely opportunity.

The challenge was to determine:

* Which healthcare organizations should be targeted?
* Why should they be targeted now?
* Who is the right decision-maker?
* What should happen when the prospect responds?

**What I built**

An end-to-end healthcare GTM workflow that combines account intelligence, opportunity scoring, decision-maker identification, personalized outreach, CRM automation, reply detection, and sales notifications.

**Workflow**

`Healthcare Accounts → Account Enrichment → Revenue Cycle Signals → Opportunity Score → Account Prioritization → Decision-Maker Identification → Personalization → HubSpot → Gmail Outreach → Reply Detection → Hot Lead → Slack Alert`

**Key capabilities**

* Healthcare account research
* Revenue-cycle signal detection
* Leadership change and hiring signals
* Expansion and reimbursement/denial pressure research
* Opportunity scoring out of 100
* High / Medium / Low account prioritization
* Decision-maker identification
* Work email enrichment
* Signal-based personalization
* HubSpot automation
* Automated reply detection
* Cold → Hot lead status automation
* Slack sales alerts

**Tools**

`Apollo.io · Clay · n8n · HubSpot · Gmail · Slack`

**Loom**

[Part 1: Account Intelligence & Outbound Preparation](https://www.loom.com/share/136c25f997ad4ceeaeb387781c78859d)

[Part 2: CRM, Outreach & Reply Automation](https://www.loom.com/share/de594464c02842ffb75498195ce6f737)

**[View Full Project →](projects/healthcare-gtm/)**
---

### 02. Eye-Able Account & Accessibility Signal Intelligence

**Company:** Eye-Able

**Problem**

Sales teams need a repeatable way to identify companies with relevant accessibility needs, understand the account, find the right decision-makers, prioritize opportunities, and maintain clean CRM data.

**What I built**

An automated prospecting and qualification workflow that uses website accessibility signals as an input for account research, enriches companies and contacts, assigns ICP priority, and creates clean records in HubSpot.

**Workflow**

`Target Companies → Website Accessibility Data → Company Enrichment → Decision-Maker Identification → Contact Enrichment → ICP Scoring → HubSpot Validation → Duplicate Prevention → CRM Creation & Association`

**Key capabilities**

* Website accessibility signal collection
* Company enrichment
* Decision-maker identification
* Work email enrichment
* ICP scoring and prioritization
* HubSpot company and contact management
* Domain-based company deduplication
* Email-based contact deduplication
* Contact-to-company association
* Automated CRM data management

A key part of the workflow was **duplicate prevention**. Companies were checked using their website domain, while contacts were checked using their work email address before new records were created.

**Tools**

`Google Sheets · Google PageSpeed Insights API · Clay · n8n · HubSpot`

**Loom**

[Watch the workflow walkthrough](https://www.loom.com/share/cec3226743dc41ec821553ce752f8ded)

**Project Documentation**

[View Project Document](https://drive.google.com/file/d/1Qou1cZXfcRbDdOo9ol2Miu2YCKZLEs5r/view?usp=sharing)

[View Full Project →](./projects/eye-able/)
---

### 03. Decision-Maker Intelligence & Prospect Selection

**Inspired by:** Fireflies.ai

**Problem**

A target company can have multiple potentially relevant contacts, but SDRs often have to manually review those contacts and decide who should actually receive the outreach.

The challenge was to automatically answer:

**"Who is the best person to contact at this company?"**

**What I built**

An end-to-end workflow that enriches target accounts, finds multiple potential decision-makers, verifies their work emails, evaluates their roles, and selects the strongest prospect for outreach.

**Workflow**

`Target Companies → Account Intelligence → Multiple Contact Discovery → Email Verification → Role Evaluation → Contact Prioritization → Best Decision-Maker → Outreach-Ready List`

**Key capabilities**

* Account intelligence
* Multiple contact discovery
* Decision-maker identification
* Role-based prioritization
* Work email verification
* Contact selection logic
* Automated prospect prioritization
* Outreach-ready list creation

The key idea was to move from:

**"Who can I find?"**

to:

**"Who should I contact?"**

**Tools**

`Clay · Google Sheets · n8n`

**Loom**

[Watch the workflow walkthrough](https://www.loom.com/share/51d2da612228449e9660c7485600d8c2)

**Project Documentation**

[View Project Document](https://drive.google.com/file/d/1YKB8QpW1TZIsQjhjR80gnkKpBzNO5D7M/view)

[View Full Project →](./projects/fireflies-decision-maker/)

---

### 04. GTM Research & AI-Powered Outreach

**Inspired by:** Productboard

**Problem**

Personalized outbound requires significant account research. Sales teams need to understand company fit, product leadership, hiring activity, technology, buying signals, competitive context, and relevant positioning before writing an effective message.

The challenge was to turn that research into a scalable outbound process.

**What I built**

A GTM research and outreach workflow that combines structured account intelligence with AI to evaluate account fit, identify buying signals, detect competitive opportunities, recommend positioning, and generate personalized outreach.

**Workflow**

`ICP → Account Enrichment → Product Leaders → Hiring Signals → Technology Stack → Company Intelligence → AI Fit Analysis → Buying Signals → Competitive Opportunities → GTM Positioning → Personalized Outreach`

**Key capabilities**

* ICP-based account qualification
* Product leadership research
* Hiring signal detection
* Technology-stack analysis
* Company intelligence
* Buying-signal analysis
* AI-powered account evaluation
* Competitive intelligence
* GTM positioning recommendations
* Personalized subject lines
* Personalized cold emails
* Follow-up sequence generation

**Tools**

`Clay · AI · Account Intelligence · Data Enrichment`

**Loom**

[Watch the workflow walkthrough](https://www.loom.com/share/25ff3fb93c7849c997450160648b45c4)

[View Full Project →](./projects/productboard-gtm/)

---

### 05. Three Outbound Intelligence Systems

**Built with:** Clay + AI

I built three GTM Engineering systems designed to automate different stages of the outbound workflow.

#### Competitive Audience Intelligence

**Problem:** Finding relevant prospects from competitor audiences and turning that audience into actionable sales opportunities.

**Workflow**

`Competitor Audience → Prospect Identification → Qualification → Contact Enrichment → AI Personalization → Outreach`

The system identifies relevant prospects from competitor audiences, enriches their contact information, qualifies them, and generates personalized outreach.

---

#### Hiring Intent Intelligence

**Problem:** Identifying companies showing active hiring signals and using that activity as context for outbound prospecting.

**Workflow**

`Hiring Signal → Company/Prospect Identification → Decision-Maker Identification → Context Enrichment → AI Personalization → Outreach`

The system uses active hiring activity as an intent signal, identifies relevant decision-makers, and creates outreach based on the company's current hiring activity.

---

#### Account Intelligence

**Problem:** Account research is often fragmented across multiple sources and requires significant manual work.

**Workflow**

`Target Account → Company Enrichment → Recent News → Technology Stack → AI Analysis → Personalized Outreach`

The system combines company enrichment, recent news, technology-stack analysis, and AI-generated outreach into a single account research workflow.

**Key capabilities**

* Competitive audience research
* Hiring intent research
* Account intelligence
* Signal-based prospecting
* Decision-maker identification
* Multi-source account research
* AI-assisted personalization
* Outbound workflow automation

**Tools**

`Clay · AI · Data Enrichment · Account Intelligence`

**Loom**

[Watch the three-system walkthrough](https://www.loom.com/share/60c35db456e54ac0a975d4db82ebd3bf)

[View Full Project →](./projects/three-outbound-intelligence-systems/)

---

### 06. OLOID – AI-Powered Inbound Lead Qualification & Sales Automation

**Company:** OLOID

**Problem**

Inbound sales teams often spend significant time manually researching companies, qualifying leads, updating CRM records and following up with prospects. This can delay responses and cause valuable opportunities to be missed.

**What I Built**

An end-to-end inbound lead qualification system that captures leads, researches companies using AI, identifies pain points and buying signals, recommends relevant products, updates HubSpot and initiates consent-based WhatsApp conversations.

The system automatically identifies high-intent leads, shares a meeting booking link and notifies the sales team.

**Workflow**

Inbound Form → Google Sheets → Clay Enrichment → AI Qualification → HubSpot → WhatsApp Qualification → Meeting Link → Gmail & Slack Alerts

**Key Capabilities**

* Automated inbound lead capture
* AI-powered company enrichment
* Pain point and buying signal identification
* Product recommendation logic
* Lead scoring and prioritization
* Automated CRM contact management
* SDR follow-up task creation
* Consent-based WhatsApp outreach
* Two-way conversational qualification
* High-intent lead detection
* Automated sales team notifications
* Real-time lead processing metrics

**Test Results**

Successfully tested the complete workflow using a simulated Tata Steel inbound lead scenario, which received a lead score of 76 and was classified as High Priority.

**Tools**

`n8n · Clay · AI · Google Sheets · HubSpot · Twilio · WhatsApp · Gmail · Slack · Webhooks · APIs`

**Loom**

* [Watch Part 1](https://www.loom.com/share/1255de44cce54228b32338c14abe469d)
* [Watch Part 2](https://www.loom.com/share/fe51427f4c4b422ebfc210a1c178b0fe)

**Project Resources**

[View Clay Enrichment Table](https://app.clay.com/shared-table/share_0tp96r13kNcZeZHiPQh)

[View Full Project →](./projects/oloid-inbound-gtm/)

---

### 07. Paires – Investor Matching & Intelligent Outreach Engine

**Company:** Paires

**Problem**

Raw investor databases often contain duplicate companies, irrelevant investors, missing decision makers and existing relationships. Prioritizing investors based only on their match score can lead to unnecessary outreach and wasted SDR effort.

**What I Built**

An end-to-end investor intelligence system that combines data from multiple sources, resolves duplicate company records, evaluates investor fit, checks outreach eligibility and identifies relevant decision makers.

The system separates investor relevance from outreach permission and gives the SDR one of three clear next actions:

* Ready for Outreach
* Contact Research Needed
* Outreach Suppressed

**Workflow**

Apollo → Google Sheets → n8n → Entity Resolution → Clay Research & Scoring → HubSpot → Suppression Check → Contact Matching → Slack → Outcome Tracking

**Key Capabilities**

* Multi-source investor data integration
* Company domain normalization
* Entity resolution and duplicate prevention
* AI-powered investor research
* Weighted investor scoring out of 100
* Priority-based investor segmentation
* Source-independent contact matching
* Outreach suppression and eligibility checks
* HubSpot company creation and updates
* Intelligent SDR action routing
* Outreach outcome tracking

**Project Results**

* 40 raw investor records processed
* 34 unique investor companies identified
* 6 duplicate records removed
* 6 High Priority investors qualified
* 3 distinct SDR routing outcomes
* 2 interconnected n8n workflows

**What Makes It Different**

A strong investor match does not automatically trigger outreach. The system independently evaluates investor fit, outreach eligibility and contact availability before recommending the next action.

The final outreach decision remains under human control.

**Tools**

`Apollo · Google Sheets · n8n · Clay · AI · HubSpot · Slack · Webhooks · APIs`

**Loom**

* [Watch Part 1 – Investor Matching & Qualification](https://www.loom.com/share/6512d393ebd84dd68512febaafe2414f)
* [Watch Part 2 – Automation & SDR Routing](https://www.loom.com/share/0d9cce6f866144f59d961913790314d5)

[View Full Project →](./projects/paires-investor-matching/)

---

## What These Projects Demonstrate

Across these projects, I focus on building systems around real GTM problems rather than isolated automations.

### GTM Research

* Account intelligence
* ICP identification
* Buying-signal research
* Competitive intelligence
* Hiring signals
* Technology-stack analysis

### Prospect Intelligence

* Decision-maker identification
* Contact enrichment
* Contact prioritization
* Role-based prospect selection
* Email verification

### Automation

* Multi-tool workflow orchestration
* CRM automation
* Duplicate prevention
* Lead-status automation
* Reply detection
* Sales notifications

### AI & Personalization

* Account-fit analysis
* Signal interpretation
* GTM positioning
* Personalized subject lines
* Personalized cold emails
* Follow-up sequences

---

## Tools I Work With

**GTM & Data**

`Claude Code · Clay · Apollo.io · Prospeo · Google Sheets · HubSpot · Smartlead · Apify`

**Automation**

`n8n`

**AI & Intelligence**

`AI-powered research · AI personalization · Account intelligence · Buying-signal analysis · Cold Email Writing`

**Data Sources & APIs**

`Google PageSpeed Insights API · LinkedIn · Company data · Contact data · Serper API`

---

## About Me

I have 8 years of experience in paid media and digital marketing, where I worked extensively with performance data, campaign optimization, audience research, and growth-focused decision making.

I am now applying that analytical and growth mindset to **GTM Engineering**, building systems that connect data, automation, AI, and sales workflows.

My focus is on turning:

**Data → Intelligence → Action**

---

## Connect

[LinkedIn] (https://www.linkedin.com/in/rishabh-mathur7/))

[Email] itsrishabhmathur@gmail.com

---

## Project Documentation

Detailed project documents and supporting materials are available for selected projects.

The Loom walkthroughs provide a practical view of how each workflow was designed and built.
