# OLOID – AI-Powered Inbound Lead Qualification & Sales Automation

## Project Overview

An end-to-end inbound lead qualification and sales automation system designed around OLOID's business and product offerings.

The system receives inbound leads, researches companies, identifies pain points and buying signals, qualifies opportunities, updates CRM records, initiates personalized WhatsApp conversations and notifies the sales team when a lead expresses interest in a demo.

This is an independent GTM Engineering portfolio project.

## Business Problem

Sales teams often spend considerable time manually processing inbound leads before starting a meaningful conversation.

Common challenges include:

- Manual company research and data entry
- Inconsistent lead qualification
- Delayed response to inbound leads
- Limited understanding of customer pain points
- Manual CRM updates and follow-up task creation
- Difficulty identifying high-intent opportunities
- Lack of visibility into lead processing and sales readiness

## Objective

Build an automated inbound sales system that transforms raw inbound leads into qualified, enriched and actionable sales opportunities while reducing manual work.

## System Architecture

The system is divided into three event-driven workflows connected through n8n, Clay, Google Sheets, HubSpot and Twilio.

### Workflow 1: Inbound Lead Capture

- Capture contact and company information through an n8n form.
- Collect business challenges, product interest and WhatsApp consent.
- Generate a unique Lead ID.
- Store the lead in Google Sheets.
- Send the lead to Clay through a webhook for enrichment and qualification.

### Workflow 2: AI Qualification & CRM Integration

Clay researches the company and generates structured qualification data, including:

- Industry and employee count
- Company LinkedIn URL
- Company summary
- Business pain points
- Potential buying signals
- Recommended OLOID product
- Personalized outreach
- Lead score
- Lead priority
- Qualification reasoning

Once enrichment is completed, Clay sends the results back to n8n.

The workflow then:

- Matches the original record using the unique Lead ID.
- Updates the existing Google Sheets row.
- Creates or updates the HubSpot contact using the work email.
- Creates an SDR follow-up task with qualification insights.
- Checks whether the lead is eligible for WhatsApp outreach.

### Workflow 3: WhatsApp Qualification & Sales Handover

WhatsApp outreach is initiated only when:

- WhatsApp consent is provided.
- Lead priority is not Low.

The lead is asked to select the most relevant business challenge:

| Option | Business Challenge |
|---|---|
| A | Login or password access |
| B | Access on shared workplace devices |
| C | Frontline time-clock processes |
| D | Employee onboarding or offboarding |

After receiving the problem response, the system asks whether the lead would like to schedule a product demo.

**If the lead replies YES:**

- Mark the lead as High Intent.
- Send the HubSpot meeting link through WhatsApp.
- Notify the SDR through Gmail.
- Alert the sales team through Slack.
- Update the lead status in Google Sheets.

**If the lead replies NO:**

- Mark the lead as Not Ready.
- Update the meeting status.
- End the conversation.

## Complete n8n Workflow

(https://drive.google.com/file/d/1b6Z0FY9O88w2sBH2ky7kzEl9HvHc0Qvq/view?usp=sharing)

## Product Matching Logic

The AI qualification system evaluates company information and business challenges against three OLOID product areas.

| Product | Relevant Business Challenge |
|---|---|
| Passwordless Login and MFA | Authentication problems, password issues and shared device access |
| Smart Time Clock | Frontline workforce time tracking |
| Identity Workflow Engine | Employee onboarding and offboarding |

The system considers industry, workforce characteristics, shared device usage, reported challenges and company research when recommending a product.

## Lead Qualification & Prioritization

Each lead receives an AI-generated score, priority and qualification reason.

- **High Priority:** Strong potential product fit and relevant business challenges.
- **Medium Priority:** Potential opportunity requiring further qualification.
- **Low Priority:** Limited apparent relevance or weaker product fit.

WhatsApp outreach is restricted to consenting leads whose priority is not Low.

## CRM & Sales Handover

HubSpot acts as the central CRM for contact management and SDR follow-up.

The automated follow-up task provides:

- Company background
- Identified pain points
- Potential buying signals
- Recommended product
- Lead score and priority
- Qualification reasoning
- Suggested personalized outreach

This gives the SDR useful context before initiating a sales conversation.

## Metrics & Reporting

A Google Sheets metrics dashboard automatically tracks:

- Total inbound leads
- Completed leads
- High Priority leads
- Medium Priority leads
- Low Priority leads
- Leads with WhatsApp consent
- High Intent leads
- Meeting links sent

## End-to-End Testing

The workflow was tested using a simulated Tata Steel inbound lead scenario.

| Test Result | Output |
|---|---|
| Company | Tata Steel |
| Lead Score | 76 |
| Lead Priority | High |
| Recommended Product | Passwordless Login and MFA |
| HubSpot Contact | Successfully created |
| SDR Follow-up Task | Successfully created |
| WhatsApp Qualification | Successfully delivered |
| Lead Response | YES to demo |
| Meeting Link | Successfully sent |
| Gmail Alert | Successful |
| Slack Alert | Successful |

The company website was real, but the contact details, business challenges and buying intent were simulated for testing purposes.

## Key Engineering Decisions

- Event-driven architecture using forms and webhooks.
- Unique Lead ID for accurate record matching across systems.
- Email-based CRM contact matching to reduce duplicate records.
- Structured AI outputs for downstream automation.
- Consent-based communication.
- Conditional outreach based on lead priority.
- Two-way conversational qualification.
- Automated sales handover based on expressed intent.
- Centralized lead tracking and reporting.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| n8n | Workflow orchestration and automation |
| Clay | Company enrichment and AI qualification |
| Google Sheets | Lead database and metrics dashboard |
| HubSpot | CRM, SDR tasks and meeting scheduling |
| Twilio | WhatsApp communication |
| Gmail | SDR notifications |
| Slack | Sales team alerts |
| Webhooks & APIs | Communication between platforms |

## Business Value

The system is designed to:

- Reduce manual lead processing.
- Improve inbound lead response times.
- Standardize lead qualification.
- Provide sales teams with enriched prospect information.
- Prioritize high-intent opportunities.
- Reduce unnecessary outreach.
- Improve visibility across the inbound sales process.

These are intended business benefits rather than measured production results.

## Skills Demonstrated

- GTM Engineering
- Inbound Sales Automation
- AI-Powered Lead Qualification
- Company Enrichment
- Buying Signal Analysis
- Lead Scoring and Prioritization
- CRM Automation
- API and Webhook Integration
- Conversational Automation
- Conditional Lead Routing
- Sales Enablement
- No-Code System Architecture

## Project Documentation

- **PDF:** [Read Full Project Documentation](https://drive.google.com/file/d/1xhaKBZFk3oyPg0g3V7SAM6CZoQAaRlP2/view)
- **Loom Part 1:** [Watch Workflow Walkthrough](https://www.loom.com/share/1255de44cce54228b32338c14abe469d)
- **Loom Part 2:** [Watch Automation Walkthrough](https://www.loom.com/share/fe51427f4c4b422ebfc210a1c178b0fe)
- **Clay Table:** [View Clay Enrichment Table](https://app.clay.com/shared-table/share_0tp96r13kNcZeZHiPQh)


