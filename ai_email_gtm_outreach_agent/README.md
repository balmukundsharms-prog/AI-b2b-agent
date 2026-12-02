# AI Reachout Agent — Automated B2B Outreach Multi-Agent Team

An intelligent, end-to-end automated B2B prospecting and personalized cold email generation system built with **Python**, **Streamlit**, **Agno Multi-Agent Workflows**, **OpenAI GPT**, **Exa Neural Search**, **Pydantic**, and **SQLite**.

---

## Overview

Manual outbound B2B prospecting requires hours of lead sourcing, decision-maker lookup, company auditing, and email drafting per prospect. **AI Reachout Agent** automates the entire pipeline through a coordinated team of four specialized AI agents:

1. **Company Finder (`company_finder`):** Searches live web indexes via **ExaTools** to identify target organizations matching industry, size, and growth/funding criteria.
2. **Contact Finder (`contact_finder`):** Locates key decision makers in target departments (GTM, HR, Marketing, B2B Sales) along with their titles, email addresses, and LinkedIn profiles.
3. **Company Researcher (`company_researcher`):** Audits company websites, recent news, product offerings, technology stacks, competitors, and operational challenges into a structured `CompanyInfo` schema.
4. **Email Creator (`email_creator`):** Synthesizes concise, jargon-free, department-tailored cold emails using dynamic templates (`DEPARTMENT_TEMPLATES`) grounded in the extracted company research.

---

## Key Features

- **Multi-Agent Orchestration:** Powered by `agno.workflow.Workflow` (`PersonalisedEmailGenerator`) with step-by-step generator progress yielding (`yield`) for real-time Streamlit UI feedback.
- **Neural Web Intelligence:** Uses **Exa Search API** (`ExaTools`) instead of brittle HTML scrapers to gather verified company and executive data without triggering anti-bot/CAPTCHA blocks.
- **Strict Schema Validation:** Enforces data integrity across `OutreachConfig`, `ContactInfo`, and `CompanyInfo` (25+ corporate intelligence fields) using **Pydantic** (`BaseModel`).
- **Department-Specific Templates:** Pre-built blueprints for **GTM (Sales & Marketing)**, **Human Resources**, **Marketing Professionals**, and **B2B Sales Representatives**.
- **Anti-Cliché Copywriting Guardrails:** Instructed to write in a natural, conversational first-person style while avoiding corporate buzzwords (*"delve"*, *"synergy"*, *"revolutionary"*, *"game changer"*).
- **SQLite Session Caching:** Persists researched company profiles in `SqliteDb` (`get_cached_data` / `cache_data`) to minimize latency and avoid duplicate API costs.
- **Safe Demo Execution (`DEMO_MODE`):** Prints and previews generated outreach pitches safely in the UI/console without dispatching live external emails by default.

---

## System Architecture

```text
┌──────────────────────┐      OutreachConfig &      ┌────────────────────────────────────────┐
│   Streamlit Web UI   │ ─────────────────────────▶ │   PersonalisedEmailGenerator Workflow  │
│  (app.py / Session)  │ ◀───────────────────────── │      (Agno Orchestrator + Yield)       │
└──────────────────────┘    Progress & Cold Emails  └───────────────┬────────────────────────┘
                                                                    │
                        ┌───────────────────────────────────────────┼───────────────────────┐
                        ▼                                           ▼                       ▼
              ┌──────────────────┐                        ┌──────────────────┐    ┌──────────────────┐
              │ 1. CompanyFinder │                        │ 2. ContactFinder │    │ 3. Researcher    │
              │ (LLM + ExaTools) │                        │ (LLM + ExaTools) │    │ (LLM + ExaTools) │
              └────────┬─────────┘                        └────────┬─────────┘    └────────┬─────────┘
                       └───────────────────────────────────────────┼───────────────────────┘
                                                                   ▼
                                                         ┌──────────────────┐
                                                         │ 4. EmailCreator  │
                                                         │ (LLM + Templates)│
                                                         └────────┬─────────┘
                                                                  │
                                          ┌───────────────────────┴───────────────────────┐
                                          ▼                                               ▼
                                ┌──────────────────┐                            ┌──────────────────┐
                                │ SqliteDb Storage │                            │  Outreach Output │
                                │  (Session Cache) │                            │  (Demo / Console)│
                                └──────────────────┘                            └──────────────────┘
```

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend UI** | Streamlit |
| **Agent Orchestration** | Agno (`Workflow`, `Agent`) |
| **LLM Inference** | OpenAI (`gpt-5` / `gpt-4o-mini`) — swappable with Gemini or Groq |
| **Web Intelligence** | Exa Search API (`ExaTools`) |
| **Data Validation** | Pydantic v2 (`BaseModel`, `Field`) |
| **Persistence & Cache** | SQLite (`agno.db.sqlite.SqliteDb`) |

---

## Project Structure

```text
ai-reachout-agent/
├── app.py                  # Main Streamlit app, Pydantic schemas, templates & Agno workflow
├── requirements.txt        # Python dependencies
├── .env.example            # Environment variable template (OPENAI_API_KEY, EXA_API_KEY)
└── README.md               # Project documentation
```

---

## Installation & Setup

### 1. Clone the Repository
```bash
git clone <your-repository-url>
cd ai-reachout-agent
```

### 2. Create & Activate a Virtual Environment
```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install streamlit agno openai exa-py pydantic sqlalchemy
```

### 4. Configure API Keys
Set your API keys as environment variables or enter them directly in the Streamlit sidebar at runtime:

```bash
# Windows (PowerShell)
$env:OPENAI_API_KEY="your-openai-api-key"
$env:EXA_API_KEY="your-exa-api-key"

# macOS / Linux
export OPENAI_API_KEY="your-openai-api-key"
export EXA_API_KEY="your-exa-api-key"
```

---

## Running the Application

Launch the Streamlit dashboard:
```bash
streamlit run app.py
```
Open your browser to `http://localhost:8501`, enter your **OpenAI API Key** and **Exa API Key** in the left sidebar, configure your target criteria and sender details, and click **Start Outreach**.

---

## Configuration & Customization

- **Switching LLM Models:** Update `model=OpenAIChat(id="gpt-4o-mini")` (or swap to `agno.models.google.Gemini` / `agno.models.groq.Groq`) inside the `Agent` definitions in `PersonalisedEmailGenerator`.
- **Sender Identity:** Edit `sender_details_dict` to customize default sender name, organization, service offering, and Calendly link.
- **Department Templates:** Add or customize outreach blueprints inside `DEPARTMENT_TEMPLATES` and industry presets inside `COMPANY_CATEGORIES`.
- **Demo Mode:** Keep `DEMO_MODE = True` during development and testing to preview generated emails safely without sending live emails.

---

## Limitations & Future Scope

- **Current Limitations:** Sequential execution across target companies, reliance on external API rate limits, and potential contact decay over time.
- **Future Enhancements:** Async parallel batch processing, multi-channel outreach (LinkedIn InMail & WhatsApp Business API), automated domain warm-up with SPF/DKIM/DMARC monitoring, and bidirectional CRM synchronization (HubSpot, Salesforce, Notion, Google Sheets).

