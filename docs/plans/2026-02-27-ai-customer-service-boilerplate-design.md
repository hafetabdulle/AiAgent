# AI Customer Service Boilerplate — Design Document
**Date:** 2026-02-27
**Status:** Approved

---

## Overview

A multi-tenant SaaS platform that deploys AI customer service agents for small and medium businesses (SMBs) — dental offices, clinics, salons, restaurants, law offices, etc.

Each business gets an AI receptionist that handles FAQs, appointment booking, and call transfers across voice, web chat, and WhatsApp — all powered by the same boilerplate, customized per client via a knowledge base and system prompt.

**Reference client:** TBraces Orthodontics (Arlington & Herndon, VA)

---

## Target Market

Local/SMB businesses with high inbound inquiry volume and repetitive questions:
- Dental and orthodontic offices
- Medical and wellness clinics
- Salons and spas
- Restaurants
- Law offices
- Real estate agencies

**Common customer questions across all verticals:**
1. Hours and location
2. Services and pricing
3. Appointment availability and booking
4. Insurance / payment options
5. "Talk to a human" escalation

---

## Agent Design

### Single Conversational Agent per Tenant

Each business has one agent instance with:
- A **custom system prompt** defining persona, tone, services, and policies
- A **knowledge base** populated from their website and uploaded documents
- **4 tools** covering all interaction types

### Agent Tools

```
search_knowledge_base(query)
  Semantic RAG search over the business's ingested content.
  Returns relevant context for FAQ answers.

check_availability(date, time, service_type)
  Calls the business's booking system API (Calendly, Acuity, Jane App, etc.)
  Returns available slots.

book_appointment(patient_name, contact, datetime, service_type, notes)
  Creates the booking in their system.
  Sends confirmation via SMS/email.

transfer_to_human()
  Voice: initiates call transfer to the business's phone number via Vapi.
  Chat/WhatsApp: provides the business phone number and offers callback request.
```

### LLM

Provider-agnostic via **LiteLLM** — supports OpenAI, Anthropic, Gemini, Groq, and 100+ others. Default: GPT-4o. Can be set per tenant.

---

## Channels

### Voice (Phone)
```
Caller → Vapi.ai (PSTN, phone number provisioning)
       → ElevenLabs Conversational AI (STT → LLM → TTS loop)
       → Agent tools
       → transfer_to_human() → Vapi call transfer to business number
```

ElevenLabs handles the full real-time voice loop with interruption detection and low latency. Vapi handles phone number provisioning and PSTN routing.

### Web Chat
```
Visitor → Embeddable JS widget (one <script> tag)
        → WebSocket → FastAPI backend
        → Agent (OpenAI/Claude via LiteLLM)
        → Agent tools
        → transfer_to_human() → displays business phone number
```

Widget is vanilla JS with no framework dependency to keep the embed tiny and fast.

### WhatsApp / SMS
```
Customer → WhatsApp / SMS
         → Twilio webhook → FastAPI backend
         → Agent (same logic as web chat)
         → Agent tools
         → transfer_to_human() → sends business phone number as message
```

All three channels share the same agent logic and knowledge base. Only the transport layer differs.

---

## RAG / Knowledge Base

**Ingestion pipeline:**
1. Scrape business website (all pages) using a crawler
2. Ingest any uploaded PDFs (patient forms, service menus, pricing guides)
3. Chunk content → generate embeddings (OpenAI `text-embedding-3-small`)
4. Store chunks + vectors in Supabase pgvector

**Retrieval:**
- LlamaIndex handles semantic search at runtime
- Top-k relevant chunks injected into agent context on each turn
- Re-ingestion triggered when client uploads new documents via dashboard

---

## Per-Client Onboarding

### You Do (White-Glove Setup)
1. Scrape client website → ingest into knowledge base
2. Write system prompt (persona name, tone, services, policies, hours)
3. Connect booking system via API key (Calendly / Acuity / Jane App / etc.)
4. Provision Vapi phone number → client forwards their existing number or adopts new one
5. Set transfer number (the business's real phone)
6. Generate web widget embed code
7. Connect Twilio for WhatsApp/SMS if client wants that channel

### Client Controls (Dashboard)
- Update FAQs and add new knowledge base content
- View conversation transcripts and analytics
- Change transfer number or business hours
- Enable or disable individual channels
- View bookings created by the bot

---

## Data Model (Supabase)

### `tenants`
| Column | Type | Notes |
|---|---|---|
| id | uuid | Primary key |
| name | text | Business name |
| slug | text | URL-safe identifier |
| system_prompt | text | Full agent system prompt |
| llm_provider | text | openai / anthropic / groq |
| llm_model | text | gpt-4o / claude-sonnet-4-6 / etc. |
| transfer_phone_number | text | Business's real phone |
| active_channels | text[] | voice, chat, whatsapp |
| booking_system | text | calendly / acuity / jane / custom |
| booking_api_key | text | Encrypted |
| vapi_phone_number_id | text | Provisioned phone |
| created_at | timestamptz | |

### `knowledge_chunks`
| Column | Type | Notes |
|---|---|---|
| id | uuid | |
| tenant_id | uuid | FK → tenants |
| content | text | Raw chunk text |
| embedding | vector(1536) | OpenAI embedding |
| source_url | text | Origin page or filename |
| metadata | jsonb | Page title, section, etc. |

### `conversations`
| Column | Type | Notes |
|---|---|---|
| id | uuid | |
| tenant_id | uuid | FK → tenants |
| channel | text | voice / chat / whatsapp |
| started_at | timestamptz | |
| ended_at | timestamptz | |
| outcome | text | resolved / transferred / abandoned |

### `messages`
| Column | Type | Notes |
|---|---|---|
| id | uuid | |
| conversation_id | uuid | FK → conversations |
| role | text | user / assistant / tool |
| content | text | |
| timestamp | timestamptz | |

### `bookings`
| Column | Type | Notes |
|---|---|---|
| id | uuid | |
| tenant_id | uuid | FK → tenants |
| conversation_id | uuid | FK → conversations |
| patient_name | text | |
| contact | text | Phone or email |
| datetime | timestamptz | |
| service_type | text | |
| status | text | confirmed / pending / cancelled |
| external_booking_id | text | ID in their booking system |

---

## Project Structure

```
/
├── backend/                        FastAPI — agent logic, webhooks, API
│   ├── agents/
│   │   ├── runner.py               Core agent loop (LiteLLM + tools)
│   │   ├── tools.py                Tool definitions (search, book, transfer)
│   │   └── prompts.py              System prompt builder per tenant
│   ├── rag/
│   │   ├── ingest.py               Website scraper + PDF parser + embedder
│   │   └── retrieval.py            LlamaIndex semantic search
│   ├── channels/
│   │   ├── vapi.py                 Vapi webhook handler (voice)
│   │   ├── twilio.py               Twilio webhook handler (WhatsApp/SMS)
│   │   └── websocket.py            WebSocket handler (web chat)
│   ├── tenants/
│   │   ├── router.py               Tenant CRUD endpoints
│   │   └── config.py               Per-tenant config loader
│   └── main.py                     FastAPI app entry point
│
├── dashboard/                      Next.js — client-facing admin UI
│   ├── app/
│   │   ├── conversations/          Transcript viewer + analytics
│   │   ├── knowledge-base/         Upload docs, manage FAQs
│   │   └── settings/               Channels, transfer number, hours
│   └── components/
│
├── widget/                         Embeddable web chat widget
│   ├── src/widget.js               Vanilla JS chat widget
│   └── dist/embed.js               Minified bundle (one <script> tag)
│
└── infra/
    ├── docker-compose.yml
    └── supabase/
        └── migrations/             DB schema migrations
```

---

## Tech Stack Summary

| Purpose | Technology |
|---|---|
| Voice agent | ElevenLabs Conversational AI |
| Phone routing | Vapi.ai |
| SMS / WhatsApp | Twilio |
| Backend | FastAPI (Python) |
| LLM abstraction | LiteLLM |
| RAG framework | LlamaIndex |
| Vector database | Supabase pgvector |
| Database + Auth | Supabase |
| Dashboard | Next.js |
| Web chat widget | Vanilla JS |

---

## Multi-Tenancy Model

- Each tenant has isolated knowledge base (filtered by `tenant_id` in pgvector)
- System prompts, LLM config, and tool configs are fully per-tenant
- Channels enabled/disabled per tenant
- All conversation data scoped to tenant
- Dashboard access controlled via Supabase Auth (one account per client)

---

## Example: TBraces Orthodontics

**System prompt persona:** "You are Aria, the friendly virtual receptionist for TBraces Orthodontics, serving patients in Arlington and Herndon, Virginia..."

**Knowledge base sources:**
- tbraces.com (all pages)
- Service descriptions (Invisalign, traditional braces, teeth whitening)
- Doctor bios (Dr. Hani Thariani — Harvard-trained, Diamond+ Invisalign provider; Dr. Sonny Song)
- Locations: 2501 N Glebe Rd Suite 300, Arlington VA / 624 Monroe St, Herndon VA
- Phone: 703-527-5654
- Free consultation offer, flexible financing

**Transfer number:** 703-527-5654

**Booking system:** TBD — their online scheduling link (likely Zocdoc or custom)

**Active channels:** Voice + Web Chat (WhatsApp optional)
