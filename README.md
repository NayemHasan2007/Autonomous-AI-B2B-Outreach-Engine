<div align="center">

# 🚀 Autonomous AI B2B Outreach & CRM Engine

**End-to-End Automated Lead Generation, AI Website Research, Human-in-the-Loop Dispatch & Live CRM Pipeline**

[![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com/)
[![Google Sheets](https://img.shields.io/badge/Google_Sheets-Live_CRM-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)](https://sheets.google.com/)
[![Gmail](https://img.shields.io/badge/Gmail-Smart_Outreach-D14836?style=for-the-badge&logo=gmail&logoColor=white)](https://mail.google.com/)
[![Telegram](https://img.shields.io/badge/Telegram-Real--Time_Alerts-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://telegram.org/)

![Project Banner](assets/banner.png)

</div>

---

## 📌 Executive Summary

Most B2B cold outreach campaigns fail for two reasons: **generic, non-contextual email copy** that gets ignored, and **inconsistent follow-up tracking** that lets warm leads slip away.

The **Autonomous AI B2B Outreach & CRM Engine** is a production-ready, 5-workflow modular automation system engineered to solve both bottlenecks. It transforms raw target domains into researched, hyper-personalized outreach campaigns—while keeping a **Human-in-the-Loop (HITL)** approval gate before any email leaves your inbox.

### 🎯 Business Impact & Core Capabilities
* **Zero Generic Templates:** Scrapes live prospect website copy and synthesizes tailored value propositions using OpenAI before drafting a single word.
* **100% Outbound Quality Control:** AI drafts sit in a review queue until approved with a single dropdown click (`Approved`) inside the Google Sheets CRM.
* **Autonomous Reply Detection & Follow-Ups:** Continuously monitors Gmail threads—instantly alerting you on Telegram when a prospect replies, or automatically sending a contextual follow-up after 3 days of silence.
* **Fault-Tolerant Operations:** Built with rate-limiting delays, branch-level error logging, and a centralized global error handler that alerts you immediately if any API or node fails.

---

## 🏗️ Modular System Architecture

Rather than cramming everything into a fragile monolithic workflow, this system is decoupled into **5 specialized n8n microservices** that communicate asynchronously via Google Sheets state transitions and sub-workflow triggers:

```mermaid
flowchart LR
    A[Form / Lead Input] --> B[01. Scraping & Enrichment]
    B --> C[(Google Sheets CRM)]
    C --> D[02. AI Website Research & Drafting]
    D --> C
    C -- "Status = Approved" --> E[03. Human-Approved Dispatch]
    E --> F[Gmail Outbound]
    F --> G[04. Reply & Follow-Up Engine]
    G -- "Reply Found" --> H[Telegram Instant Alert]
    G -- "No Reply (3d)" --> F
    B & D & E & G -. "On Failure" .-> I[05. Global Error Monitor]
    I --> H
```

| Workflow Module | Trigger Mechanism | Engineering Responsibility |
| :--- | :--- | :--- |
| **`01 - Automated Lead Scraping & Enrichment`** | Form Submission | Calls Apify Scraper API, normalizes payloads via custom JavaScript, appends clean records to Google Sheets, and triggers Workflow 02. |
| **`02 - AI Website Research & Outreach Drafting`** | Sub-Workflow / Schedule | Fetches live prospect web pages, extracts core business context, generates tailored subject lines & email bodies via OpenAI, and updates the CRM. |
| **`03 - Manual Approval & Automated Email Dispatch`** | Google Sheets Row Update | Listens for `Approved` status changes, applies human-like `Wait` delays to protect domain reputation, sends via Gmail, and logs delivery outcomes. |
| **`04 - Smart Automated Follow-Up Engine`** | Schedule Trigger | Scans Gmail inbox for responses (`Has Reply?`). Routes replies to instant Telegram alerts (`Replied`) or triggers 3-day follow-ups (`Followed_Up`). |
| **`05 - Centralized Error Monitoring & Alerts`** | Global Error Trigger | Captures runtime exceptions across all active workflows and pushes structured diagnostic alerts directly to Telegram. |

---

## 📸 System & Workflow Showcase

### 📊 Live CRM Dashboard & Lead Pipeline Database
The Google Sheets backend doubles as an executive dashboard—tracking real-time KPIs (`Total Leads`, `New Leads`, `AI Drafted`, `Approved`, `Emails Sent`), send-rate conversion metrics, and pipeline distribution alongside color-coded status controls.

| Executive CRM Dashboard | Lead Database & Approval Queue |
| :---: | :---: |
| ![Live Lead CRM Dashboard](assets/dashboard.png) | ![Leads CRM Database](assets/leads-table.png) |

---

### ⚙️ Decoupled n8n Workflows

#### 1. Lead Scraping & Enrichment + AI Website Research
| `01 - Lead Scraping & Enrichment` | `02 - AI Website Research & Drafting` |
| :---: | :---: |
| ![Scraping Workflow](assets/01-scraping-enrichment.png) | ![AI Research Workflow](assets/02-ai-website-research-drafting.png) |

#### 2. Human-in-the-Loop Dispatch + Smart Follow-Up & Global Monitoring
| `03 - Approval & Email Dispatch` | `04 - Follow-Up & Reply Alerts` |
| :---: | :---: |
| ![Approval Dispatch Workflow](assets/03-approval-dispatch.png) | ![Follow-Up Workflow](assets/04-followup-reply-alerts.png) |

| `05 - Centralized Error Monitoring & Alerts` |
| :---: |
| ![Error Monitoring Workflow](assets/05-error-monitoring.png) |

---

## 🛠️ Technology Stack

* **Workflow Orchestration:** n8n (Self-Hosted / Cloud)
* **Generative AI & NLP:** OpenAI API (`GPT-4o` / `GPT-4o-mini` with structured JSON parsing)
* **Data Extraction & Scraping:** Apify API & n8n HTTP Request Nodes
* **Custom Logic & Sanitization:** JavaScript (`Code` Nodes)
* **Database & BI Dashboard:** Google Sheets (Dynamic Formulas, Data Validation Dropdowns, Bar Charts)
* **Email Infrastructure:** Gmail API (Thread tracking & automated dispatch)
* **Alerting & ChatOps:** Telegram Bot API

---

## 📂 Repository Structure

```text
Autonomous-AI-B2B-Outreach-Engine/
├── assets/
│   ├── banner.png
│   ├── dashboard.png
│   ├── leads-table.png
│   ├── 01-scraping-enrichment.png
│   ├── 02-ai-website-research-drafting.png
│   ├── 03-approval-dispatch.png
│   ├── 04-followup-reply-alerts.png
│   └── 05-error-monitoring.png
├── workflows/
│   ├── 01_lead_scraping_enrichment.json
│   ├── 02_ai_website_research_drafting.json
│   ├── 03_manual_approval_dispatch.json
│   ├── 04_smart_followup_reply_engine.json
│   └── 05_centralized_error_monitoring.json
└── README.md
```

---

## 🚀 Setup & Installation

### 1. Prerequisites
Ensure you have active accounts and API credentials for:
* **n8n** (v1.x or higher recommended)
* **OpenAI API** (with billing enabled)
* **Google Cloud Platform** (OAuth2 credentials enabled for **Google Sheets API** and **Gmail API**)
* **Telegram Bot** (Bot Token via `@BotFather` and your target `Chat ID`)
* **Apify** (API Token for automated web scraping)

### 2. Configure the Google Sheets CRM
1. Create a new Google Spreadsheet named **`AI Lead Outreach System`**.
2. Create two worksheets: **`Dashboard`** and **`Leads`**.
3. In the **`Leads`** tab, set up the following exact column headers in Row 1:
   `Company_Name` | `Contact_Name` | `Website_URL` | `Email` | `Status` | `Website_Summary` | `Email_Subject` | `Email_Body` | `Last_Contacted` | `Error_Log`
4. Apply **Data Validation (Dropdown)** to the `Status` column with the following states:
   `New`, `AI Drafted`, `Approved`, `Sent`, `Followed_Up`, `Replied`, `FollowUp_Failed`

### 3. Deploy Workflows in n8n
1. Clone this repository:
   ```bash
   git clone https://github.com/NayemHasan2007/Autonomous-AI-B2B-Outreach-Engine.git
   ```
2. Open your n8n workspace and import all 5 `.json` files from the `workflows/` folder.
3. Open each workflow and map your **Google Sheets**, **Gmail**, **OpenAI**, and **Telegram** credentials, then select your newly created Spreadsheet ID.
4. In Workflows `01` through `04`, open **Workflow Settings** and set **`05 - Centralized Error Monitoring & Alerts`** as the designated **Error Workflow**.
5. Toggle all workflows to **Active** and submit a test lead to verify the end-to-end pipeline.

---

## 🤝 Connect & Work With Me

Engineered by **Nayem** — **AI Automation Engineer & Backend Workflow Developer**.

I help B2B founders, agencies, and operations teams eliminate repetitive manual work by building custom, fault-tolerant AI agents and n8n automation pipelines.

* 🔗 **Connect on LinkedIn:** [https://www.linkedin.com/in/nayem-hasan-52415838a/](https://www.linkedin.com/in/nayem-hasan-52415838a/)
* 💻 **Explore More Projects:** [https://github.com/NayemHasan2007](https://github.com/NayemHasan2007)

> **Want a custom version of this outreach engine tailored to your CRM (HubSpot, Pipedrive, Airtable, or Slack)?** Feel free to reach out via LinkedIn or Fiverr!

---

<div align="center">
<sub>Disclaimer: This system is engineered for legitimate, compliant B2B outreach. Users are responsible for adhering to CAN-SPAM, GDPR, and local cold-email regulations.</sub>
</div>