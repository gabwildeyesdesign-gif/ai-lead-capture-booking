# AI Lead Capture & Booking System

An AI chatbot that turns a website visit into a requested technical visit, without letting the AI set prices or save unconfirmed customer data.

> **Demo build for a fictional renovation company.** All customer names, emails and phone numbers in this repo are fictional.
> The chatbot, the prompts and the detailed docs are in Spanish because the system was built for the Spanish market.

<!-- TODO: demo video link -->

Spanish version: [README.es.md](README.es.md)

## Overview

A customer describes a renovation in a web chat and confirms a summary of the details. The system then replies with a price range or passes the case to a person. If there is a price range, a second agent answers questions and offers real free slots for a technical visit. Staff confirm every visit by phone.

The project combines n8n workflows, two AI agents and a Python backend that holds the business logic.

## How it works

1. **Capture, confirmed by code.** Agent 1 collects the renovation and contact details and leaves them as *pending*. Code writes the summary the customer sees, using the exact stored values. Only a "yes" from a closed list of accepted answers creates the lead. If the customer refuses, the pending data is deleted. Anything left unconfirmed is deleted after 24 hours.
2. **Estimate, calculated by code.** The backend calculates the price range (VAT included) from the rates and the floor area. Code also writes the message. No model touches an amount.
3. **Human review.** If the job includes structural changes, or the amount is above the threshold for its category, the customer gets no figure. A fixed message explains why, and staff are alerted by email and Telegram. They call the customer and record the result in the call screen.
4. **Advisor and visits.** For all other cases, Agent 2 answers questions using the business rules and offers only slots that are really free. Its instructions are to request a visit only after asking the customer and getting a "yes". The visit is copied to Google Calendar, and staff confirm it by phone.
5. **Check on the advisor's reply.** A code node, `verificar_visita`, runs after Agent 2. If the agent says a visit was requested or changed, the node checks that the tool really recorded it in that turn. If it did not, the customer gets a fixed, truthful message instead.
6. **Customer emails.** The system sends the estimate, the visit confirmation and a reminder.
7. **Technical alerts.** Errors are reported by Telegram and email, without customer data.
8. **Daily list.** Monday to Friday at 8:00, staff receive the calls for the day: last calls, cases awaiting review, visits to confirm or due the next working day, and 48-hour follow-ups. Each entry links to the customer record. Staff can also change or cancel a confirmed visit from the call screen.

## Architecture

```mermaid
flowchart LR
    customer["Customer on the website"]
    staff["Staff"]
    tech["Technical contact"]

    subgraph n8n["n8n workflows"]
        chat["Public chat"]
        agent1["Agent 1: capture"]
        steps["Code steps: confirmation, estimate message"]
        agent2["Agent 2: advisor"]
        check["verificar_visita: reply check"]
        screen["Call screen for staff"]
        flows["Alerts, emails, calendar, daily list"]
    end

    subgraph backend["Python backend, one process"]
        rest["FastAPI: REST"]
        mcp["fastmcp: MCP server"]
        services["app/services/: business logic"]
    end

    openai["OpenAI model"]
    db[("Supabase / PostgreSQL")]
    gmail["Gmail"]
    calendar["Google Calendar"]
    telegram["Telegram"]

    customer <--> chat
    chat --> agent1
    chat --> agent2
    agent1 --> steps
    agent2 --> check
    check --> chat
    steps --> chat
    agent1 -.-> openai
    agent2 -.-> openai

    steps -->|"create lead"| rest
    steps -->|"calculate estimate"| mcp
    agent2 -->|"rules and free slots"| mcp
    agent2 -->|"request visit"| rest
    screen --> rest
    flows --> rest

    rest --> services
    mcp --> services
    services --> db

    steps --> flows
    agent2 --> flows
    screen --> flows
    flows --> gmail
    flows --> calendar
    flows --> telegram
    gmail --> customer
    gmail --> staff
    gmail --> tech
    telegram --> staff
    telegram --> tech
    staff <--> screen
```

The diagram is simplified. The full-size diagrams (in Spanish) are in [`docs/diagramas/`](docs/diagramas/).

`app/services/` is the only layer with business logic. The REST API and the MCP server are thin adapters that call the same functions.

## Design principle

**The agents talk, the code decides.** The agents hold the conversation. Code saves the data, calculates the price, sends a case to human review and works out which slots are free. Rates, thresholds and visit rules are stored in database tables, so changing them does not require editing code, workflows or prompts.

## Tech stack

| Component | Role |
|---|---|
| n8n 2.16.1 (Docker) | Orchestration: chat, agents, webhooks, alerts and scheduled tasks (11 workflows) |
| OpenAI `gpt-5.4-mini` (Responses API) | Language model for both agents |
| FastAPI + fastmcp (Python 3.12) | Business logic, exposed as a REST API and an MCP server in the same process |
| Supabase / PostgreSQL | 12 tables with row-level security (RLS), accessed with `psycopg2` |
| Gmail | Emails to customers, staff and the technical contact |
| Google Calendar | Technical visits |
| Telegram | Alerts to staff and the technical contact |
| ngrok | Public address for the local installation |

## Measured results

All figures come from test conversations, not from real customers.

| Measure | Result |
|---|---|
| Test conversations | More than 550 with Agent 1 and about 390 with Agent 2 |
| Leads saved without customer confirmation | None since code took over the confirmation step |
| Visit recorded after the question and the customer's "yes" | 130 of 131 cases with the final prompts |
| Time to estimate after confirmation | About 3 s |
| Model cost | About $0.0056 per conversation (weighted average over an assumed mix of conversation types) |
| Backend verification | 65 `check_*.py` scripts, validated with mutants that must fail |

Predictions and results of the final test runs are in [`docs/evidencias/`](docs/evidencias/) (in Spanish).

## Testing

- **Backend check scripts.** The 65 `check_*.py` scripts in [`scripts/`](scripts/) are run against real execution: their own server on a test port, real HTTP or MCP requests and the real database. They create and delete only their own data. Each block is also tested against deliberately broken versions (mutants) that must fail.
- **Conversation suite.** [`pruebas_conversacionales/`](pruebas_conversacionales/) runs scripted conversations, turn by turn, against a published copy of the chat, with automatic checks and a transcript. Each batch has a prediction and acceptance criteria written before it runs, and zero tolerance for critical failures.
- **Offline tests of the n8n code.** Local simulators run the code nodes with seeded errors. One example is [`probar2.js`](n8n/codigo/probar2.js), which tests `verificar_visita`.
- **Security tests.** They cover authentication (401 without a credential or with a false one), RLS on every table and a review that all SQL queries are parameterized.

## Security and privacy

- Three separate secrets protect the n8n webhook, the MCP server and the staff routes. They are compared in constant time.
- RLS is enabled on all 12 tables, which closes Supabase's public Data API. All SQL queries are parameterized.
- Agent 2 cannot see amounts and does not have the staff key. Free-text fields reject emails and phone numbers.
- Code filters the internal note and the text for the technician for health, family and contact details. Each customer message is cut at 2,000 characters.
- The address of the job appears only in the staff customer record, never in another route, tool or alert.
- The opening chat message includes an AI notice (Article 50 of the EU AI Act) and the first layer of data protection information (GDPR).

## Getting started

> **There is no seed data script.** The schema alone is not enough to run the system: you must load your own rates, review thresholds and business rules first. The original values were loaded with the migrations in [`scripts/migraciones_ejecutadas/`](scripts/migraciones_ejecutadas/) and with local files that are not published.

1. Clone the repository and install the dependencies (Python 3.12):

   ```bash
   git clone https://github.com/gabwildeyesdesign-gif/ai-lead-capture-booking.git
   cd ai-lead-capture-booking
   pip install -r requirements.txt
   ```

2. Copy [`.env.example`](.env.example) to `.env` and fill in `DATABASE_URL`, `WEBHOOK_SECRET`, `MCP_SECRET` and `GATE_SECRET`. The three secrets must be different: the server does not start if one is missing or if two match.
3. Create the schema with [`docs/schema_actual.sql`](docs/schema_actual.sql), then load your rates, thresholds and rules.
4. Start the backend with `uvicorn app.main:app`. Do not use `--reload`: on Windows it hangs the shutdown.
5. Import the workflows into n8n in the order given in [`n8n/README.md`](n8n/README.md) and assign the credentials.

## Repository map

The documents, prompts and code comments are in Spanish.

| Content | Location |
|---|---|
| Process Design Document (PDD) | [`docs/pdd/PDD_Reformas_Amedida_N0.pdf`](docs/pdd/PDD_Reformas_Amedida_N0.pdf) |
| n8n workflows, sanitized, with an import guide | [`n8n/`](n8n/) |
| Backend (FastAPI + MCP) | [`app/`](app/) |
| Backend check scripts and migrations | [`scripts/`](scripts/) |
| Conversation test suite | [`pruebas_conversacionales/`](pruebas_conversacionales/) |
| Agent prompts | [`prompts/`](prompts/) |
| API docs (OpenAPI, MCP tools, external APIs) | [`docs/api/`](docs/api/) |
| Diagrams (BPMN as-is and to-be, architecture) | [`docs/diagramas/`](docs/diagramas/) |
| Test evidence | [`docs/evidencias/`](docs/evidencias/) |
| Full documentation index | [`docs/README.md`](docs/README.md) |

## Status and known limitations

**Status:** the first phase, from request to technical visit, was completed on 29 November 2026 and works as a **supervised pilot**: staff confirm every visit by phone. Detailed quotes with follow-up, and supplier invoices, are planned as later phases and are not built.

Known limitations:

- The prompt, not the code, requires the customer's "yes" before a visit is requested. The confirmation call from staff is the safeguard.
- The advisor sometimes calls the visit tool without a date or time. Code stops it from confirming a visit that does not exist, but the technical contact is not alerted.
- There is no idempotency for n8n retries.
- The calendar does not account for public holidays, and the system does not identify which staff member is using it.
- Database access is synchronous. Its concurrency under load through the connection pooler has not been measured.
- There is no pytest suite and no continuous integration. Verification relies on the `check_*.py` scripts.
- There is no seed data script, so the system cannot be reproduced from scratch without loading the rates and rules first.
- It has only been tested on one local installation (Windows, Git Bash and n8n in Docker).

## About

Built by Gabriela Gomez Martin as the capstone project of the Master's in AI Agents and Process Hyperautomation (EBIS, 2026). Released under the [MIT License](LICENSE).
