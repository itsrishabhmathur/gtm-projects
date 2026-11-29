# Paires – Investor Matching & Intelligent Outreach Engine

## Project Overview

An end-to-end GTM intelligence system designed around investor matching, entity resolution, data quality, outreach eligibility and automated SDR routing.

Instead of focusing on increasing outreach volume, this project focuses on identifying relevant investors, determining whether outreach is appropriate and ensuring the SDR has the correct contact and a clear next action.

This is an independent GTM Engineering portfolio project inspired by Paires.

## Business Problem

Raw investor databases often contain duplicate companies, irrelevant investors, incomplete contact information and existing relationships that need to be considered before outreach.

Common challenges include:

- Duplicate investor records across multiple data sources
- Inconsistent company names and website formats
- Poor alignment between investors and fundraising requirements
- Missing or unsuitable decision makers
- Repeated outreach to recently contacted investors
- Outreach to investors with existing relationships
- Lack of clear instructions for SDRs
- Limited visibility into outreach outcomes

## Objective

Build an investor intelligence system that transforms raw investor data into a clean, prioritized and actionable list while maintaining control over outreach eligibility and data quality.

## System Architecture

Apollo → Google Sheets → n8n → Clay → HubSpot → Slack → Outcome Tracking

The system is divided into two n8n workflows, with Clay acting as the investor research and qualification layer.

## 1. Investor & Contact Sourcing

Apollo was used to source investor companies across two investment themes:

- Robotics
- Artificial Intelligence

A separate contact list was created targeting investment decision makers, including:

- General Partner
- Managing Partner
- Partner
- Investment Partner
- Principal
- Venture Partner

The company and contact records were stored in Google Sheets for further processing.

## 2. Workflow 1: Data Cleaning & Entity Resolution

The first n8n workflow focuses on data quality rather than outreach.

### Workflow Process

- Retrieve Robotics investor records.
- Retrieve AI investor records.
- Assign source labels.
- Combine both investor datasets.
- Normalize company websites and domains.
- Generate a consistent Entity Key.
- Identify and resolve duplicate companies.
- Create or update records in the Investor_Clean table.

### Entity Resolution Logic

Company websites can appear in different formats, even when they represent the same organization.

For example:

| Original Website | Normalized Domain |
|---|---|
| https://www.example.com | example.com |
| http://example.com/ | example.com |
| https://example.com/about | example.com |

The normalized domain provides a consistent company identity.

An Entity Key is used to match records across different systems without relying exclusively on Apollo-specific identifiers.

### Workflow Results

| Metric | Result |
|---|---:|
| Raw investor records | 40 |
| Unique investor companies | 34 |
| Duplicate records removed | 6 |

## 3. Clay Research & Investor Qualification

The clean investor companies are transferred into Clay for AI-assisted research and qualification.

### Research Fields

| Research Field | Purpose |
|---|---|
| Investment Stages | Identify alignment with the required funding stage |
| Investment Sectors | Evaluate sector and technology relevance |
| Initial Funding Size | Determine whether the typical investment size is suitable |
| Investment Region | Identify geographical alignment |
| Recent Relevant Investment | Assess recent investment activity and relevance |

## 4. Investor Scoring Model

Each investor receives a match score out of 100 based on five qualification criteria.

| Scoring Criteria | Maximum Points |
|---|---:|
| Sector Match | 30 |
| Investment Stage | 25 |
| Funding Size | 20 |
| Investment Region | 10 |
| Recent Investment | 15 |
| **Total** | **100** |

### Priority Classification

| Priority | Score |
|---|---|
| High | 80–100 |
| Medium | 60–79 |
| Low | Below 60 |

Only High Priority investors move into the operational workflow.

From 34 unique investor companies, six qualified as High Priority.

Medium and Low Priority investors remain available for future review.

## 5. Workflow 2: CRM, Suppression & SDR Routing

The second n8n workflow receives High Priority investors from Clay through a webhook.

### Workflow Process

- Receive the qualified investor record.
- Search HubSpot using the company domain.
- Determine whether the company already exists.
- Create or update the investor company record.
- Check investor suppression status.
- Determine outreach eligibility.
- Search for a suitable investment decision maker.
- Route the investor to the appropriate Slack outcome.
- Log eligible, contact-ready investors for outcome tracking.

## 6. HubSpot CRM Integration

HubSpot acts as the CRM source of truth for qualified investor companies.

The workflow searches for an existing company before creating a new record, reducing unnecessary duplication.

Investor intelligence stored in HubSpot includes:

- Entity Key
- Investment stages
- Investment sectors
- Funding size
- Investment region
- Match score
- Match priority

This provides the sales team with structured investor intelligence inside the CRM.

## 7. Outreach Suppression Logic

A strong investor match does not automatically mean outreach should happen.

The suppression layer evaluates whether the investor should be contacted at the current time.

| Suppression Field | Purpose |
|---|---|
| Existing Relationship | Avoid interfering with an existing relationship |
| Recently Contacted | Prevent repeated outreach |
| Opted Out | Respect outreach preferences |
| Last Outreach Date | Provide context about previous outreach |
| Suppression Status | Determine whether outreach is eligible |
| Suppression Reason | Explain why outreach is restricted |

The system separates investor relevance from outreach permission.

- Match Score: Is this investor a good fit?
- Suppression Status: Should we contact this investor right now?

## 8. Decision Maker & Contact Matching

Company matching and contact matching are treated as separate processes.

The workflow uses normalized domains to connect investor companies with relevant contacts from the contact database.

Available contact information includes:

- Contact name
- Job title
- Email address
- Email status
- LinkedIn URL

If a suitable contact is unavailable, the workflow does not generate or guess contact information.

Instead, it routes the investor for additional contact research.

## 9. Intelligent SDR Routing

Slack acts as the final SDR action layer.

The workflow provides one of three outcomes.

### 🟢 Ready for Outreach

Conditions:

- High Priority investor
- Outreach is eligible
- Suitable contact is available

Next action: Proceed with outreach.

### 🟡 Contact Research Needed

Conditions:

- High Priority investor
- Outreach is eligible
- Suitable contact is unavailable

Next action: Research the appropriate investment decision maker before initiating outreach.

### 🔴 Outreach Suppressed

Conditions:

- High Priority investor
- Outreach is restricted

Next action: Do not contact the investor at this time.

The Slack notification includes the suppression reason so the SDR understands why the investor has been blocked.

## 10. Outcome Tracking

Investors classified as Ready for Outreach are added to the Investor_Outcomes table in Google Sheets.

The Entity Key is used to create or update the existing tracking record.

### Tracking Fields

- Entity Key
- Company name
- Contact name
- Contact email
- Outreach date
- Outreach status
- Reply status
- Meeting status
- Notes
- Last updated

### Outcome Classification

| Category | Example Statuses |
|---|---|
| Outreach | Ready for Outreach, Contacted, Follow Up, Closed |
| Reply | No Response, Replied, Not Interested, Interested |
| Meeting | Not Booked, Booked, Completed, Cancelled |

This tracking layer provides a foundation for future analysis of investor engagement and outreach performance.

## Project Results

| Metric | Result |
|---|---:|
| Raw investor records | 40 |
| Unique investor companies | 34 |
| Duplicate records removed | 6 |
| High Priority investors | 6 |
| Maximum investor match score | 100 |
| SDR routing outcomes | 3 |
| n8n workflows | 2 |

The project demonstrates investor qualification and automated SDR routing rather than actual outreach conversion results.

## Key Engineering Decisions

- Source-independent company matching using normalized domains.
- Entity Key-based duplicate prevention.
- Structured investor qualification criteria.
- Priority-based targeting instead of volume-based outreach.
- Separation of investor fit and outreach eligibility.
- Contact validation before outreach routing.
- CRM search-before-create logic.
- Automated SDR routing with clear next actions.
- Outcome tracking for future performance analysis.
- Human control over the final outreach decision.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Apollo | Investor and contact sourcing |
| Google Sheets | Data storage, suppression rules and outcome tracking |
| n8n | Data processing, entity resolution and workflow automation |
| Clay | AI-assisted investor research and scoring |
| HubSpot | CRM integration and investor intelligence |
| Slack | SDR notifications and action routing |
| Webhooks & APIs | Communication between platforms |

## Business Value

The system is designed to:

- Improve investor data quality.
- Reduce duplicate company records.
- Prioritize relevant investment opportunities.
- Prevent unnecessary or inappropriate outreach.
- Reduce manual investor research.
- Give SDRs clear and actionable instructions.
- Maintain consistency across multiple data sources.
- Create a foundation for outreach performance analysis.

## Skills Demonstrated

- GTM Engineering
- Entity Resolution
- Data Normalization
- Data Deduplication
- Investor Intelligence
- AI-Powered Research
- Lead Scoring and Prioritization
- Outreach Suppression
- Decision Maker Matching
- CRM Automation
- Conditional Workflow Routing
- API and Webhook Integration
- Sales Enablement
- Outcome Tracking

## Project Documentation & Resources

- **PDF:** [View Complete Project Documentation](https://drive.google.com/file/d/12oDBbKNX8WA2k1Ru6HDXE52z9gz7VUM_/view)
- **n8n Workflow 1:** [Data Cleaning & Entity Resolution](https://drive.google.com/file/d/1wC9j-h_gHpE2UjfAQ6ZyEf5Q_ivt_kMp/view?usp=sharing)
- **n8n Workflow 2:** [CRM, Suppression & SDR Routing](https://drive.google.com/file/d/19RLBG_S8CHcYfQ0kUSiXsD_jsQeoOjiY/view?usp=sharing)
- **Loom Part 1:** [Watch Project Walkthrough](https://www.loom.com/share/6512d393ebd84dd68512febaafe2414f)
- **Loom Part 2:** [Watch Automation Walkthrough](https://www.loom.com/share/0d9cce6f866144f59d961913790314d5)
- **Clay Table:** [View Investor Intelligence Table](https://app.clay.com/shared-table/share_0tp9mgwmM6YD7zSDtFx)
