# Eye-Able Account & Accessibility Signal Intelligence

### Accessibility-focused GTM workflow | Inspired by Eye-Able

An end-to-end GTM workflow designed to help sales teams identify companies with relevant website accessibility signals, enrich account and contact data, prioritize opportunities, and organize qualified prospects inside HubSpot.

---

## The Problem

Sales teams often start with a large list of potential accounts, but the difficult part is determining which companies are actually relevant, which ones show a potential business need, who the right decision-makers are, and how to organize all of that information inside the CRM.

For an accessibility software company like Eye-Able, website accessibility can provide an important signal for identifying potential prospects.

The challenge was to build a structured process that could connect website accessibility data with account intelligence, prospect research, qualification, and CRM automation.

The workflow needed to answer four practical sales questions:

1. **Which companies show relevant accessibility signals?**
2. **What additional information can we gather about those companies?**
3. **Who are the right decision-makers to contact?**
4. **How can we keep the CRM clean while adding qualified prospects?**

Instead of manually researching each company, the workflow combines website data, enrichment, decision-maker identification, prioritization, and HubSpot automation into one repeatable process.

---

## What I Built

I built an automated prospecting and qualification workflow that starts with a list of German companies and checks their websites for accessibility-related signals.

The workflow then:

- Collects website accessibility scores
- Updates the results in Google Sheets
- Sends company data to Clay
- Enriches companies with additional business information
- Identifies relevant decision-makers
- Enriches their work email addresses
- Assigns an ICP score and priority
- Checks HubSpot for existing companies and contacts
- Creates only new records to prevent duplicates
- Associates each contact with the correct company

The goal was to create a structured process that could turn a basic company list into a qualified, enriched, and CRM-ready prospect list.

---

## Workflow

```text
Target German Companies
        ↓
Website Accessibility Analysis
        ↓
Google Sheets
        ↓
Company Enrichment
        ↓
Decision-Maker Identification
        ↓
Contact Enrichment
        ↓
ICP Scoring & Prioritization
        ↓
HubSpot Company Check
        ↓
HubSpot Contact Check
        ↓
Duplicate Prevention
        ↓
Create New Records
        ↓
Associate Contact with Company

--

Stage 1: Target Company Research

The workflow starts with a list of German companies that could potentially fit the target customer profile.

Google Sheets is used to manage the target company list and track the information generated throughout the workflow.

The initial company list becomes the starting point for the accessibility analysis and subsequent enrichment process.

The objective was to create a structured input for the workflow rather than manually researching each company individually.

Stage 2: Website Accessibility Analysis

The next step was to evaluate the websites of the target companies for accessibility-related signals.

For this, I used the Google PageSpeed Insights API.

The workflow collects website accessibility data for each company and updates the results in Google Sheets.

This creates an initial account-level signal that can be used during the qualification process.

The important part of this approach is that the workflow does not rely only on static company information.

It introduces a website-level signal that can help identify companies where accessibility may represent a relevant business opportunity.

Stage 3: Company Enrichment

After collecting the accessibility-related data, the company information is sent to Clay for enrichment.

Clay is used to gather additional business information about the target accounts.

This transforms the initial company list into a richer account profile that can support sales qualification and prospect research.

The workflow therefore moves from:

Company + Website + Accessibility Signal

to:

Enriched Account + Accessibility Signal + Business Context

This provides more information for determining whether the company is a relevant prospect.

Stage 4: Decision-Maker Identification

Once the companies have been enriched, the workflow identifies relevant decision-makers within the target organizations.

The objective is to move from account-level intelligence to actionable prospect intelligence.

Instead of simply identifying companies that may be relevant, the workflow answers:

Who should the sales team actually contact?

Relevant contacts are selected based on their role and relevance to the potential accessibility opportunity.

This creates a direct connection between:

Account Intelligence → Relevant Decision-Maker

Stage 5: Contact Enrichment

After identifying the relevant decision-makers, the workflow enriches their professional contact information.

Work email addresses are collected so the contacts can be prepared for potential sales engagement.

The result is a more complete prospect record containing:

Company information
Accessibility-related signals
Decision-maker information
Professional contact information

This creates an outreach-ready layer on top of the account research.

Stage 6: ICP Scoring & Prioritization

The enriched company and contact information is then used to assign an ICP score and priority.

The purpose of this step is to distinguish stronger-fit opportunities from lower-priority accounts.

Rather than treating every company equally, the workflow creates a structured prioritization layer that helps sales teams focus their attention on the more relevant accounts and contacts.

The result is:

Research → Qualification → Priority

rather than simply:

Research → List of Companies

This gives the sales team a more actionable prospecting list.

Stage 7: HubSpot Validation

One of the most important parts of the workflow was ensuring that new prospect data could be added to HubSpot without creating unnecessary duplicate records.

Before creating a company or contact, the workflow checks whether that record already exists in HubSpot.

Two different identifiers are used for this validation.

Company Matching

Companies are checked using their website domain.

Company
   ↓
Website Domain
   ↓
Check HubSpot
   ↓
Existing Record?
Contact Matching

Contacts are checked using their work email address.

Contact
   ↓
Work Email
   ↓
Check HubSpot
   ↓
Existing Record?

This allows the workflow to distinguish between existing CRM records and genuinely new prospects.

Duplicate Prevention

Duplicate prevention was an important part of this project.

Instead of simply sending every enriched record into HubSpot, the workflow validates the existing CRM data first.

For companies, the website domain is used as the matching identifier.

For contacts, the work email address is used as the matching identifier.

The logic is:

New Company
     ↓
Check Website Domain
     ↓
Already Exists?
   ↙       ↘
 YES       NO
  ↓         ↓
Skip      Create

For contacts:

New Contact
     ↓
Check Work Email
     ↓
Already Exists?
   ↙       ↘
 YES       NO
  ↓         ↓
Skip      Create

This prevents the workflow from repeatedly creating the same companies or contacts.

It also helps maintain cleaner and more reliable CRM data as the workflow is used repeatedly.

CRM Creation & Association

If a matching company or contact does not already exist, the workflow creates the new record inside HubSpot.

The selected contact is then associated with the correct company.

This creates a connected CRM structure where account and prospect information remain linked.

Company
   │
   ├── Company Intelligence
   │
   ├── Accessibility Signal
   │
   └── Decision-Maker
          │
          └── Work Email

The result is a more organized and sales-ready CRM record.

Key Capabilities Demonstrated
Account Intelligence
Website accessibility analysis
Accessibility signal collection
Company enrichment
Business intelligence
ICP evaluation
Account prioritization
Prospect Intelligence
Decision-maker identification
Role-based prospect research
Contact enrichment
Work email enrichment
Outreach-ready prospect preparation
CRM Automation
HubSpot company validation
HubSpot contact validation
Company creation
Contact creation
Contact-to-company association
Duplicate prevention
Workflow Automation
Google Sheets data management
API-based website analysis
Clay enrichment
n8n workflow orchestration
Automated CRM operations
Tools

Google Sheets · Google PageSpeed Insights API · Clay · n8n · HubSpot

Loom Walkthrough

▶ https://www.loom.com/share/cec3226743dc41ec821553ce752f8ded

Project Document: https://drive.google.com/file/d/1Qou1cZXfcRbDdOo9ol2Miu2YCKZLEs5r/view
