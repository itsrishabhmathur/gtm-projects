# Fireflies.ai Decision-Maker Intelligence & Selection Workflow

### Automated prospect selection workflow | Inspired by Fireflies.ai

An end-to-end GTM workflow designed to solve a common outbound challenge: **how do you automatically identify the best decision-maker from multiple contacts before launching an outreach campaign?**

For this project, I built a workflow that combines account intelligence, contact enrichment, work email verification, role-based prioritization, and automated prospect selection to create a clean, outreach-ready prospect list.

---

## The Problem

Sales teams often identify multiple potentially relevant contacts within the same company.

The challenge is not simply finding contacts. The real challenge is determining **which person is the best prospect to contact**.

When SDRs manually review multiple contacts at each account, they may need to compare job titles, seniority, responsibilities, and contact information before deciding who should receive outreach.

This creates repetitive manual work and can make prospect selection inconsistent.

The workflow needed to answer four practical sales questions:

1. **Which companies should we research?**
2. **Who are the relevant decision-makers within each company?**
3. **Which contact should be prioritized for outreach?**
4. **How can we create a clean, outreach-ready prospect list automatically?**

The goal was to create a repeatable process that could evaluate multiple contacts and select the strongest prospect for each target company.

---

## What I Built

I built an end-to-end decision-maker selection workflow for Fireflies.ai using **Clay, Google Sheets, and n8n**.

The workflow:

- Enriches target companies with account intelligence
- Finds multiple decision-makers for each company
- Verifies work email addresses
- Prioritizes contacts based on their roles
- Selects the best prospect for outreach
- Creates a clean, outreach-ready prospect list

The objective was to reduce the manual effort SDRs spend reviewing contact lists and create a repeatable process for identifying the right person to contact.

Instead of simply collecting as many contacts as possible, the workflow focuses on **selecting the most relevant prospect from the available contacts**.

---

## Workflow

```text
Target Companies
        ↓
Account Intelligence
        ↓
Find Multiple Decision-Makers
        ↓
Contact Enrichment
        ↓
Work Email Verification
        ↓
Role-Based Prioritization
        ↓
Select Best Prospect
        ↓
Create Clean Prospect List
        ↓
Outreach-Ready Contact

Stage 1: Account Intelligence

The workflow begins with the target company list.

The first step is to enrich the target accounts with additional company information so the workflow has enough context for the subsequent prospect research.

This provides the account-level foundation for identifying relevant contacts.

The objective is to move from a basic company record to a more complete account profile that can support decision-maker identification.

The workflow therefore starts with:

Target Company → Account Intelligence

before moving into contact-level research.

Stage 2: Find Multiple Decision-Makers

Once the target accounts have been enriched, the workflow identifies multiple potentially relevant decision-makers within each company.

Instead of immediately selecting the first contact returned by a data source, the workflow intentionally gathers multiple contacts.

This creates a pool of potential prospects that can be evaluated against one another.

The process becomes:

Company → Multiple Potential Contacts

rather than:

Company → First Available Contact

This is important because the first contact returned by a data source may not necessarily be the best person for the intended outreach.

By collecting multiple decision-makers first, the workflow creates an opportunity to compare and prioritize them.

Stage 3: Contact Enrichment

The identified contacts are then enriched with additional professional information.

The workflow builds a structured contact-level dataset that can be used to compare the potential prospects.

The information gathered includes relevant contact details such as:

Name
Job title
Company
Professional information
Work email

This creates a more complete picture of each potential decision-maker.

The goal is to make the contacts comparable before selecting the best prospect.

The workflow therefore moves from:

Multiple Contacts → Enriched Contact Profiles

Stage 4: Work Email Verification

The workflow verifies the work email addresses associated with the identified decision-makers.

Email verification is an important step because the final output is intended to be used for outbound prospecting.

Rather than selecting a person based only on their job title, the workflow also considers whether the contact has usable professional contact information.

This helps create a cleaner and more actionable prospect list.

The process becomes:

Relevant Contact → Verified Work Email → Outreach-Ready Contact

Stage 5: Role-Based Prioritization

Once multiple contacts have been enriched, the workflow prioritizes them based on their roles.

The purpose is to determine which contact is most relevant for the intended outreach.

Instead of treating every contact equally, the workflow evaluates the available contacts and prioritizes them according to their role and relevance.

The logic can be represented as:

Multiple Contacts
       ↓
Compare Roles
       ↓
Evaluate Relevance
       ↓
Prioritize Contacts
       ↓
Best Prospect

This reduces the need for SDRs to manually review every contact before starting an outreach campaign.

It turns contact selection into a structured and repeatable process.

Stage 6: Select the Best Prospect

After the contacts have been prioritized, the workflow selects the strongest prospect for each target company.

The objective is not to create a large list of contacts.

The objective is to identify the best person to contact.

The workflow therefore creates a focused relationship between the account and its priority prospect:

Company
   ↓
Multiple Contacts
   ↓
Contact Prioritization
   ↓
Best Decision-Maker

The selected prospect becomes the primary contact for the next stage of the outbound process.

This helps reduce the amount of manual decision-making required from the SDR.

Stage 7: Create an Outreach-Ready Prospect List

The selected contacts are organized into a clean prospect list.

The final output contains the strongest identified decision-maker for each target company along with the relevant contact information.

Instead of giving the SDR a large list of contacts that still needs to be manually reviewed, the workflow produces a more focused dataset.

The final process is:

Target Company → Best Decision-Maker → Verified Contact

This creates a repeatable foundation for launching an outbound campaign.

Key Capabilities Demonstrated
Account Intelligence
Target account enrichment
Company-level research
Account context collection
Prospect Intelligence
Multiple decision-maker identification
Contact enrichment
Work email verification
Role-based prioritization
Best-prospect selection
Outbound Automation
Automated contact evaluation
Prospect prioritization
Outreach-ready list creation
Reduction of manual SDR research
Workflow Automation
Google Sheets data management
Clay enrichment
n8n workflow orchestration
Automated prospect selection

Tools

Clay · Google Sheets · n8n

Loom Walkthrough

▶ Watch the workflow walkthrough: https://www.loom.com/share/51d2da612228449e9660c7485600d8c2

Project Documentation: https://drive.google.com/file/d/1YKB8QpW1TZIsQjhjR80gnkKpBzNO5D7M/view
