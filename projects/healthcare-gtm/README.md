# Healthcare GTM & Opportunity Intelligence

### Healthcare Industry GTM Workflow | Inspired by EnableComp

An end-to-end healthcare GTM workflow designed to identify high-potential healthcare organizations, understand **why they should be targeted now**, identify the right decision-makers, personalize outreach, and automate what happens when a prospect responds.

---

## The Problem

Healthcare sales teams can have a large universe of hospitals and health systems, but not every account represents an equally strong or timely opportunity.

The challenge was to build a repeatable process that could answer four practical sales questions:

1. **Which healthcare organizations should we target?**
2. **Why should we target them now?**
3. **Who is the right person to contact?**
4. **What should happen when they respond?**

Instead of relying on manual account research, the workflow uses structured signals to prioritize accounts and automate the transition from research to sales engagement.

---

## What I Built

I built an end-to-end healthcare GTM workflow covering both **pre-outreach intelligence** and **post-outreach sales automation**.

The workflow:

* Finds relevant hospitals and health systems
* Enriches account information
* Identifies revenue-cycle-related signals
* Detects leadership changes, hiring, expansion, and reimbursement or denial pressure
* Calculates an Opportunity Score out of 100
* Classifies accounts as High, Medium, or Low priority
* Identifies relevant decision-makers
* Enriches work email addresses
* Generates personalized outreach based on account signals
* Creates or updates companies and contacts in HubSpot
* Sends personalized outreach through Gmail
* Detects incoming replies
* Changes engaged contacts from Cold to Hot
* Sends a Slack alert to the sales team

---

## Workflow

```text
Healthcare Accounts
        ↓
Account Enrichment
        ↓
Revenue Cycle Signals
        ↓
Opportunity Score
        ↓
High / Medium / Low Priority
        ↓
Decision-Maker Identification
        ↓
Contact Enrichment
        ↓
Signal-Based Personalization
        ↓
HubSpot
        ↓
Gmail Outreach
        ↓
Reply Detection
        ↓
Cold → Hot
        ↓
Slack Sales Alert
```

---

## Stage 1: Account Discovery & Intelligence

I used **Apollo.io** and **Clay** to identify relevant hospitals and health systems and enrich their account information.

The research focused on signals that could indicate a timely revenue-cycle opportunity, including:

* Leadership changes
* Hiring activity
* Expansion
* Reimbursement pressure
* Denial pressure

The objective was not simply to build a list of healthcare organizations, but to understand **which accounts had a reason to be considered now**.

---

## Stage 2: Opportunity Scoring

The collected account signals were combined into an **Opportunity Score out of 100**.

Accounts were then classified into:

* **High Priority**
* **Medium Priority**
* **Low Priority**

This created a prioritization layer so sales effort could be concentrated on accounts with stronger potential rather than treating every account equally.

---

## Stage 3: Decision-Maker Identification

For high-priority accounts, the workflow identified relevant decision-makers and enriched their professional contact information.

This created a connection between:

**Account Opportunity → Relevant Person → Outreach**

---

## Stage 4: Personalized Outreach

The account-level research and opportunity signals were used as context for personalized outreach.

Instead of generating generic messaging, the workflow uses the specific signals discovered during account research to create more relevant communication.

---

## Stage 5: CRM & Outreach Automation

The second part of the workflow connects the research process with the sales execution layer.

Using **n8n**, the workflow connects:

`HubSpot + Gmail + Slack`

It can:

* Create or update the company in HubSpot
* Create or update the decision-maker
* Send personalized outreach through Gmail
* Monitor incoming replies

---

## Stage 6: Reply Detection & Sales Alert

When a prospect replies, the workflow automatically changes the contact from:

**Cold → Hot**

It then sends a Slack notification to alert the sales team that the prospect has engaged.

This closes the loop between outbound activity and sales follow-up.

---

## Key Capabilities Demonstrated

### Account Intelligence

* Healthcare account research
* Revenue-cycle signal detection
* Leadership and hiring signals
* Expansion research
* Reimbursement and denial pressure analysis

### Prospect Intelligence

* Decision-maker identification
* Contact enrichment
* Work email enrichment
* Account prioritization

### AI & Personalization

* Signal-based outreach
* Account-specific messaging
* Context-driven personalization

### GTM Automation

* Opportunity scoring
* CRM automation
* Email outreach
* Reply detection
* Lead-status automation
* Real-time sales notifications

---

## Tools

`Apollo.io` · `Clay` · `n8n` · `HubSpot` · `Gmail` · `Slack`

---

## Loom Walkthrough

### Part 1: Account Intelligence & Outbound Preparation

[▶ Watch Part 1](https://www.loom.com/share/136c25f997ad4ceeaeb387781c78859d)

### Part 2: CRM, Outreach & Reply Automation

[▶ Watch Part 2](https://www.loom.com/share/de594464c02842ffb75498195ce6f737)


## Project Document: https://drive.google.com/file/d/1D7A-qKCx-kV7oS-EE1GfKNAFSZHN1VI0/view?usp=drive_link 
---

## What This Project Demonstrates

This project demonstrates how I approach GTM problems as a connected workflow rather than as isolated automations.

**Account Research → Opportunity Detection → Prioritization → Decision-Maker Selection → Personalization → CRM → Outreach → Engagement → Sales Alert**

The goal is to reduce repetitive research and operational work while giving sales teams better context about **who to target, why to target them, and when to act**.
