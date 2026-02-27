# AI Customer Service Boilerplate — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a multi-tenant SaaS boilerplate that deploys AI customer service agents for SMBs across voice (ElevenLabs + Telnyx), web chat, and WhatsApp — plus an instant demo tool that generates a shareable, branded phone-simulator demo for any business in under 30 seconds.

**Architecture:** ElevenLabs handles the entire voice AI layer natively. Telnyx provides SIP trunking (cheaper than Twilio for voice). n8n handles booking workflows connecting to Cal.com. Twilio handles WhatsApp/SMS only. Our FastAPI backend is a thin provisioning + webhook layer. The demo tool scrapes a business's website, uses GPT-4o to auto-generate a system prompt, provisions an ElevenLabs agent, and returns a shareable branded URL with an in-browser phone simulator powered by the ElevenLabs React SDK.

**Tech Stack:**
| Purpose | Technology |
|---|---|
| Voice AI | ElevenLabs Conversational AI |
| Telephony (SIP) | Telnyx |
| WhatsApp / SMS | Twilio |
| Email | Resend |
| Booking | Cal.com (self-hosted) |
| Workflow automation | n8n |
| Background jobs | Trigger.dev |
| Backend | FastAPI (Python 3.11) |
| LLM abstraction | LiteLLM |
| Database | Supabase |
| Client dashboard | Next.js 15 |
| Internal ops | Retool |
| Demo voice (browser) | ElevenLabs React SDK (`@elevenlabs/react`) |

**Design doc:** `docs/plans/2026-02-27-ai-customer-service-boilerplate-design.md`

---

## Architecture Overview

```
VOICE CHANNEL
  Caller → Telnyx (SIP trunk — cheapest telco rates)
         → ElevenLabs Conversational AI
              ├── Built-in: STT + TTS + turn detection
              ├── Built-in: RAG over uploaded knowledge base
              ├── Built-in: transfer_to_number (human handoff)
              ├── Built-in: end_call, voicemail_detection
              └── Webhook tool → n8n (booking workflow)
                                  ├── Cal.com API (check slots + book)
                                  ├── Resend (confirmation email)
                                  ├── Twilio (confirmation SMS)
                                  └── Supabase (log booking)

WEB CHAT CHANNEL
  Visitor → ElevenLabs web voice widget (zero code, optional)
  OR
  Visitor → WebSocket → FastAPI → LiteLLM + Supabase knowledge store

WHATSAPP / SMS CHANNEL
  Customer → Twilio → POST /webhooks/twilio/sms
                    → FastAPI → LiteLLM + Supabase knowledge store
                    → n8n (if booking intent → Cal.com)

BACKGROUND JOBS (Trigger.dev)
  ├── Knowledge base ingestion (scrape → chunk → Supabase + ElevenLabs)
  ├── Post-call transcript sync from ElevenLabs API
  └── Failed webhook retries

DASHBOARDS
  ├── Next.js  — client-facing (settings, transcripts, knowledge base)
  └── Retool   — internal ops (monitor all tenants, support, debug)
```

---

## Task 0: Project Scaffolding

**Files:**
- Create: `backend/main.py`
- Create: `backend/requirements.txt`
- Create: `backend/.env.example`
- Create: `infra/docker-compose.yml`
- Create: `.gitignore`

**Step 1: Create directory structure**

```bash
mkdir -p backend/elevenlabs backend/channels backend/agents backend/tenants backend/knowledge
mkdir -p tests/elevenlabs tests/channels tests/agents tests/tenants tests/knowledge
mkdir -p infra/supabase/migrations
mkdir -p dashboard
```

**Step 2: Create `backend/requirements.txt`**

```
fastapi==0.115.0
uvicorn[standard]==0.30.0
python-dotenv==1.0.0
supabase==2.9.0
litellm==1.50.0
twilio==9.3.0
httpx==0.27.0
pytest==8.3.0
pytest-asyncio==0.24.0
elevenlabs==1.50.0
openai==1.50.0
resend==2.0.0
beautifulsoup4==4.12.0
requests==2.32.0
```

**Step 3: Create `backend/.env.example`**

```
# ElevenLabs
ELEVENLABS_API_KEY=sk_...

# Telnyx (SIP telephony)
TELNYX_API_KEY=KEY...
TELNYX_SIP_CONNECTION_ID=...

# Twilio (WhatsApp/SMS only)
TWILIO_ACCOUNT_SID=AC...
TWILIO_AUTH_TOKEN=...
TWILIO_PHONE_NUMBER=+1...

# Resend (email)
RESEND_API_KEY=re_...
RESEND_FROM_EMAIL=noreply@yourdomain.com

# Cal.com
CALCOM_API_KEY=cal_...
CALCOM_API_URL=https://api.cal.com/v2

# n8n
N8N_WEBHOOK_BASE_URL=https://your-n8n.com/webhook

# LLM (for web chat + WhatsApp)
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...

# Supabase
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_KEY=eyJ...

# App
BACKEND_URL=https://your-backend.com
```

**Step 4: Create `backend/main.py`**

```python
from fastapi import FastAPI
from backend.elevenlabs.webhooks import router as el_router
from backend.channels.twilio import router as twilio_router
from backend.channels.websocket import router as ws_router
from backend.tenants.router import router as tenants_router
from backend.knowledge.router import router as knowledge_router

app = FastAPI(title="AI Customer Service Boilerplate")

app.include_router(el_router, prefix="/webhooks/elevenlabs", tags=["elevenlabs"])
app.include_router(twilio_router, prefix="/webhooks/twilio", tags=["twilio"])
app.include_router(ws_router, prefix="/chat", tags=["chat"])
app.include_router(tenants_router, prefix="/tenants", tags=["tenants"])
app.include_router(knowledge_router, prefix="/tenants", tags=["knowledge"])


@app.get("/health")
def health():
    return {"status": "ok"}
```

**Step 5: Create `infra/docker-compose.yml`**

```yaml
version: "3.9"
services:
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    env_file: ./backend/.env
    volumes:
      - ./backend:/app
    command: uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload

  dashboard:
    build: ./dashboard
    ports:
      - "3000:3000"
    env_file: ./dashboard/.env.local

  n8n:
    image: docker.n8n.io/n8nio/n8n
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - WEBHOOK_URL=http://localhost:5678
    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  n8n_data:
```

**Step 6: Create `.gitignore`**

```
.env
.env.local
__pycache__/
*.pyc
.pytest_cache/
node_modules/
.next/
*.egg-info/
venv/
```

**Step 7: Install and verify backend**

```bash
cd backend && python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn backend.main:app --reload
```

Expected: `http://localhost:8000/health` returns `{"status":"ok"}`

**Step 8: Init Next.js dashboard**

```bash
cd dashboard && npx create-next-app@latest . --typescript --tailwind --app --no-git
npm install @supabase/supabase-js resend
```

**Step 9: Commit**

```bash
git init && git add . && git commit -m "feat: project scaffold — FastAPI, Next.js, n8n in docker-compose"
```

---

## Task 1: Supabase Schema

**Files:**
- Create: `infra/supabase/migrations/001_initial_schema.sql`

**Step 1: Write the migration**

```sql
-- infra/supabase/migrations/001_initial_schema.sql

-- Tenants: one row per business client
create table tenants (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  slug text not null unique,
  -- ElevenLabs
  elevenlabs_agent_id text,
  -- Telnyx
  telnyx_phone_number text,
  -- LLM for web chat + WhatsApp
  llm_provider text not null default 'openai',
  llm_model text not null default 'gpt-4o',
  system_prompt text not null default '',
  -- Business config
  transfer_phone_number text,
  active_channels text[] default array['voice', 'chat'],
  -- Cal.com
  calcom_event_type_id text,
  -- n8n booking workflow webhook URL (unique per tenant)
  n8n_booking_webhook_url text,
  created_at timestamptz default now()
);

-- Knowledge items: plain text for web chat + WhatsApp RAG
-- Voice RAG uses ElevenLabs built-in knowledge base
create table knowledge_items (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null references tenants(id) on delete cascade,
  title text not null,
  content text not null,
  source_url text,
  created_at timestamptz default now()
);

-- Full-text search index
create index on knowledge_items
  using gin(to_tsvector('english', title || ' ' || content));
create index on knowledge_items (tenant_id);

-- Conversations: web chat + WhatsApp only
-- Voice transcripts are stored by ElevenLabs and fetched via their API
create table conversations (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null references tenants(id) on delete cascade,
  channel text not null check (channel in ('chat', 'whatsapp')),
  external_id text,
  started_at timestamptz default now(),
  ended_at timestamptz,
  outcome text check (outcome in ('resolved', 'transferred', 'abandoned'))
);

-- Messages
create table messages (
  id uuid primary key default gen_random_uuid(),
  conversation_id uuid not null references conversations(id) on delete cascade,
  role text not null check (role in ('user', 'assistant')),
  content text not null,
  timestamp timestamptz default now()
);

-- Bookings: created across all channels via n8n + Cal.com
create table bookings (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null references tenants(id) on delete cascade,
  conversation_id uuid references conversations(id),
  patient_name text not null,
  contact text not null,
  datetime timestamptz not null,
  service_type text,
  channel text not null default 'voice',
  status text not null default 'pending'
    check (status in ('confirmed', 'pending', 'cancelled')),
  calcom_booking_id text,
  created_at timestamptz default now()
);

create index on conversations (tenant_id);
create index on messages (conversation_id);
create index on bookings (tenant_id);
```

**Step 2: Apply in Supabase SQL Editor**

Paste and run. Confirm tables: `tenants`, `knowledge_items`, `conversations`, `messages`, `bookings`.

**Step 3: Add full-text search RPC**

```sql
create or replace function search_knowledge_items(
  search_query text,
  match_tenant_id uuid,
  match_count int default 5
)
returns table (title text, content text)
language sql stable
as $$
  select title, content
  from knowledge_items
  where tenant_id = match_tenant_id
    and to_tsvector('english', title || ' ' || content)
        @@ plainto_tsquery('english', search_query)
  limit match_count;
$$;
```

**Step 4: Commit**

```bash
git add infra/supabase/
git commit -m "feat: supabase schema — 5 tables, FTS index, search RPC"
```

---

## Task 2: Tenant Config + CRUD

**Files:**
- Create: `backend/db.py`
- Create: `backend/tenants/__init__.py`
- Create: `backend/tenants/config.py`
- Create: `backend/tenants/router.py`
- Create: `tests/tenants/__init__.py`
- Create: `tests/tenants/test_config.py`

**Step 1: Write the failing test**

```python
# tests/tenants/test_config.py
import pytest
from unittest.mock import patch
from backend.tenants.config import get_tenant_config


def test_get_tenant_config_returns_tenant():
    mock_tenant = {
        "id": "abc-123",
        "name": "TBraces",
        "slug": "tbraces",
        "elevenlabs_agent_id": "agent_xyz",
        "telnyx_phone_number": "+17035275654",
        "system_prompt": "You are Aria...",
        "llm_provider": "openai",
        "llm_model": "gpt-4o",
        "transfer_phone_number": "+17035275654",
        "n8n_booking_webhook_url": "https://n8n.example.com/webhook/tbraces-booking",
    }
    with patch("backend.tenants.config.db") as mock_db:
        mock_db.table.return_value.select.return_value.eq.return_value.single.return_value.execute.return_value.data = mock_tenant
        result = get_tenant_config("tbraces")
    assert result["name"] == "TBraces"
    assert result["elevenlabs_agent_id"] == "agent_xyz"


def test_get_tenant_config_raises_on_missing():
    with patch("backend.tenants.config.db") as mock_db:
        mock_db.table.return_value.select.return_value.eq.return_value.single.return_value.execute.return_value.data = None
        with pytest.raises(ValueError, match="Tenant not found"):
            get_tenant_config("nonexistent")
```

**Step 2: Run to verify it fails**

```bash
pytest tests/tenants/test_config.py -v
```

Expected: `ModuleNotFoundError`

**Step 3: Create `backend/db.py`**

```python
import os
from supabase import create_client, Client
from dotenv import load_dotenv

load_dotenv()

db: Client = create_client(
    os.environ["SUPABASE_URL"],
    os.environ["SUPABASE_SERVICE_KEY"],
)
```

**Step 4: Create `backend/tenants/config.py`**

```python
from backend.db import db


def get_tenant_config(slug: str) -> dict:
    result = (
        db.table("tenants")
        .select("*")
        .eq("slug", slug)
        .single()
        .execute()
    )
    if not result.data:
        raise ValueError(f"Tenant not found: {slug}")
    return result.data
```

**Step 5: Create `backend/tenants/__init__.py`** (empty)

**Step 6: Run to verify it passes**

```bash
pytest tests/tenants/test_config.py -v
```

Expected: 2 passed.

**Step 7: Create `backend/tenants/router.py`**

```python
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel
from backend.db import db
from backend.tenants.config import get_tenant_config

router = APIRouter()


class TenantCreate(BaseModel):
    name: str
    slug: str
    system_prompt: str
    llm_provider: str = "openai"
    llm_model: str = "gpt-4o"
    transfer_phone_number: str | None = None
    active_channels: list[str] = ["voice", "chat"]
    calcom_event_type_id: str | None = None


@router.post("/")
def create_tenant(data: TenantCreate):
    result = db.table("tenants").insert(data.model_dump()).execute()
    return result.data[0]


@router.get("/{slug}")
def get_tenant(slug: str):
    try:
        return get_tenant_config(slug)
    except ValueError:
        raise HTTPException(status_code=404, detail="Tenant not found")


@router.patch("/{slug}")
def update_tenant(slug: str, data: dict):
    tenant = get_tenant_config(slug)
    result = db.table("tenants").update(data).eq("id", tenant["id"]).execute()
    return result.data[0]
```

**Step 8: Commit**

```bash
git add backend/db.py backend/tenants/ tests/tenants/
git commit -m "feat: tenant config — supabase client, CRUD router, config loader"
```

---

## Task 3: ElevenLabs Agent Provisioning (with Telnyx SIP)

**Files:**
- Create: `backend/elevenlabs/__init__.py`
- Create: `backend/elevenlabs/client.py`
- Create: `backend/elevenlabs/provisioning.py`
- Create: `tests/elevenlabs/__init__.py`
- Create: `tests/elevenlabs/test_provisioning.py`

**Step 1: Write the failing test**

```python
# tests/elevenlabs/test_provisioning.py
import pytest
from unittest.mock import patch, MagicMock
from backend.elevenlabs.provisioning import provision_agent


def test_provision_agent_creates_agent_and_stores_id():
    mock_response = MagicMock()
    mock_response.agent_id = "agent_abc123"

    tenant = {
        "id": "tenant-uuid",
        "name": "TBraces",
        "slug": "tbraces",
        "system_prompt": "You are Aria, TBraces receptionist.",
        "transfer_phone_number": "+17035275654",
        "n8n_booking_webhook_url": "https://n8n.example.com/webhook/tbraces",
    }

    with patch("backend.elevenlabs.provisioning.el_client.conversational_ai.agents.create",
               return_value=mock_response), \
         patch("backend.elevenlabs.provisioning.db") as mock_db:
        agent_id = provision_agent(tenant)

    assert agent_id == "agent_abc123"
    mock_db.table.return_value.update.return_value.eq.return_value.execute.assert_called_once()


def test_provision_agent_includes_n8n_booking_tool():
    mock_response = MagicMock()
    mock_response.agent_id = "agent_xyz"

    tenant = {
        "id": "tenant-uuid",
        "name": "TBraces",
        "slug": "tbraces",
        "system_prompt": "You are Aria.",
        "transfer_phone_number": "+17035275654",
        "n8n_booking_webhook_url": "https://n8n.example.com/webhook/tbraces",
    }

    captured = {}

    def capture_create(**kwargs):
        captured["kwargs"] = kwargs
        return mock_response

    with patch("backend.elevenlabs.provisioning.el_client.conversational_ai.agents.create",
               side_effect=capture_create), \
         patch("backend.elevenlabs.provisioning.db"):
        provision_agent(tenant)

    prompt_config = captured["kwargs"]["conversation_config"]["agent"]["prompt"]
    tool_names = [t["name"] for t in prompt_config.get("tools", [])]
    assert "book_appointment" in tool_names
```

**Step 2: Run to verify it fails**

```bash
pytest tests/elevenlabs/test_provisioning.py -v
```

**Step 3: Create `backend/elevenlabs/client.py`**

```python
import os
from elevenlabs import ElevenLabs
from dotenv import load_dotenv

load_dotenv()

el_client = ElevenLabs(api_key=os.environ["ELEVENLABS_API_KEY"])
```

**Step 4: Create `backend/elevenlabs/provisioning.py`**

```python
from backend.elevenlabs.client import el_client
from backend.db import db


def _build_agent_config(tenant: dict) -> dict:
    """Build ElevenLabs agent config for a tenant.

    Phone routing: ElevenLabs connects to Telnyx via SIP trunking.
    Configure in ElevenLabs dashboard: Settings > Telephony > Add SIP Trunk.
    Telnyx SIP domain: sip.telnyx.com
    No Vapi needed — ElevenLabs IS the orchestration layer.
    """
    n8n_webhook = tenant.get("n8n_booking_webhook_url", "")

    return {
        "name": tenant["name"],
        "conversation_config": {
            "agent": {
                "first_message": (
                    f"Hi, you've reached {tenant['name']}. "
                    "How can I help you today?"
                ),
                "language": "en",
                "prompt": {
                    "prompt": tenant["system_prompt"],
                    "llm": "gpt-4o",
                    "tools": [
                        {
                            "type": "webhook",
                            "name": "book_appointment",
                            "description": (
                                "Book an appointment for the caller. "
                                "Call after confirming name, contact, date/time, and service type."
                            ),
                            "api_schema": {
                                "url": n8n_webhook,
                                "method": "POST",
                                "request_body_schema": {
                                    "type": "object",
                                    "properties": {
                                        "tenant_id": {
                                            "type": "string",
                                            "description": "Always pass: " + tenant["id"],
                                        },
                                        "patient_name": {"type": "string"},
                                        "contact": {
                                            "type": "string",
                                            "description": "Phone number or email",
                                        },
                                        "datetime": {
                                            "type": "string",
                                            "description": "ISO 8601 format",
                                        },
                                        "service_type": {"type": "string"},
                                    },
                                    "required": [
                                        "tenant_id",
                                        "patient_name",
                                        "contact",
                                        "datetime",
                                    ],
                                },
                            },
                        }
                    ],
                    "built_in_tools": {
                        "transfer_to_number": {
                            "enabled": True,
                            "phone_number": tenant.get("transfer_phone_number", ""),
                            "description": (
                                "Transfer to a human when the caller requests it "
                                "or the bot cannot help."
                            ),
                        },
                        "end_call": {"enabled": True},
                        "voicemail_detection": {"enabled": True},
                    },
                },
            },
            "tts": {
                "model_id": "eleven_turbo_v2_5",
                "voice_id": "cgSgspJ2msm6clMCkdW9",
            },
        },
    }


def provision_agent(tenant: dict) -> str:
    """Create ElevenLabs agent for a tenant. Returns agent_id."""
    config = _build_agent_config(tenant)
    response = el_client.conversational_ai.agents.create(**config)
    agent_id = response.agent_id
    db.table("tenants").update({"elevenlabs_agent_id": agent_id}).eq("id", tenant["id"]).execute()
    return agent_id


def update_agent(tenant: dict) -> None:
    """Update existing agent with current tenant config."""
    agent_id = tenant.get("elevenlabs_agent_id")
    if not agent_id:
        raise ValueError(f"Tenant {tenant['slug']} has no elevenlabs_agent_id")
    config = _build_agent_config(tenant)
    el_client.conversational_ai.agents.update(agent_id=agent_id, **config)


def upload_knowledge_document(tenant: dict, name: str, content: str) -> str:
    """Upload a document to the ElevenLabs agent knowledge base."""
    agent_id = tenant.get("elevenlabs_agent_id")
    if not agent_id:
        raise ValueError(f"Tenant {tenant['slug']} has no elevenlabs_agent_id")
    response = el_client.conversational_ai.agents.knowledge_base.documents.create_plain_text(
        agent_id=agent_id,
        name=name,
        text=content,
    )
    return response.id
```

**Step 5: Add provisioning endpoint to tenants router**

Add to `backend/tenants/router.py`:

```python
from backend.elevenlabs.provisioning import provision_agent

@router.post("/{slug}/provision")
def provision(slug: str):
    """Create the ElevenLabs agent for this tenant."""
    tenant = get_tenant_config(slug)
    agent_id = provision_agent(tenant)
    return {"elevenlabs_agent_id": agent_id}
```

**Step 6: Run to verify tests pass**

```bash
pytest tests/elevenlabs/test_provisioning.py -v
```

Expected: 2 passed.

**Step 7: Configure Telnyx SIP in ElevenLabs dashboard**

After provisioning an agent:
1. In ElevenLabs dashboard → Agent → Settings → Telephony
2. Add SIP Trunk: `sip.telnyx.com`
3. Enter Telnyx SIP credentials (from Telnyx portal → SIP Trunking)
4. Buy a Telnyx number → point its inbound webhook to the ElevenLabs SIP address
5. Store the Telnyx number in `tenants.telnyx_phone_number`

Note: This is a one-time dashboard config per tenant. No code needed — ElevenLabs + Telnyx connect directly via SIP.

**Step 8: Commit**

```bash
git add backend/elevenlabs/ tests/elevenlabs/ backend/tenants/router.py
git commit -m "feat: ElevenLabs provisioning — agent creation with n8n booking webhook and built-in transfer"
```

---

## Task 4: n8n Booking Workflow (Cal.com + Resend + Twilio)

This task configures n8n workflows — no FastAPI code. n8n runs at `http://localhost:5678`.

**Step 1: Start n8n**

```bash
docker-compose up n8n
```

Open `http://localhost:5678` and create an account.

**Step 2: Create the booking workflow**

In n8n, create a new workflow with these nodes in sequence:

```
[Webhook trigger]
  POST /webhook/booking
  Body: { tenant_id, patient_name, contact, datetime, service_type }
      ↓
[Cal.com — Check Availability]
  GET /slots?eventTypeId={{ $json.calcom_event_type_id }}&startTime=...
      ↓
[Cal.com — Create Booking]
  POST /bookings
  { eventTypeId, start, attendee: { name, email/phone } }
      ↓
[Supabase — Insert Booking]
  INSERT INTO bookings (tenant_id, patient_name, contact, datetime, ...)
      ↓
[Resend — Send Confirmation Email]
  To: {{ $json.contact }}
  Subject: "Your appointment at {{ tenant_name }} is confirmed"
      ↓
[Twilio — Send Confirmation SMS]
  To: {{ $json.contact }}
  Body: "Hi {{ patient_name }}, your appointment is confirmed for {{ datetime }}..."
      ↓
[Respond to Webhook]
  { "success": true, "booking_id": "...", "message": "Appointment confirmed..." }
```

**Step 3: Configure Cal.com credentials in n8n**

In n8n → Credentials → New → Cal.com:
- API Key: (your Cal.com API key)
- Base URL: `https://api.cal.com/v2` (or your self-hosted URL)

**Step 4: Configure Resend credentials in n8n**

In n8n → Credentials → New → HTTP Header Auth:
- Name: `Authorization`
- Value: `Bearer re_your_resend_api_key`

**Step 5: Configure Twilio credentials in n8n**

In n8n → Credentials → New → Twilio:
- Account SID and Auth Token from your Twilio dashboard

**Step 6: Configure Supabase credentials in n8n**

In n8n → Credentials → New → Supabase:
- Host: your Supabase project URL
- Service Role Key: your Supabase service key

**Step 7: Activate and copy the webhook URL**

After activating the workflow, copy the webhook URL:
`http://localhost:5678/webhook/booking`

Update the tenant's `n8n_booking_webhook_url` in Supabase to this URL.

In production, expose n8n via a tunnel or deploy to a VPS:
```bash
# Quick tunnel for testing
npx localtunnel --port 5678
```

**Step 8: Test the workflow**

```bash
curl -X POST http://localhost:5678/webhook/booking \
  -H "Content-Type: application/json" \
  -d '{
    "tenant_id": "your-tenant-uuid",
    "patient_name": "Jane Doe",
    "contact": "+12025551234",
    "datetime": "2026-03-20T10:00:00",
    "service_type": "Free consultation"
  }'
```

Expected: booking created in Cal.com + Supabase, email sent via Resend, SMS sent via Twilio.

**Step 9: Export and commit the n8n workflow**

In n8n → Workflow → Export JSON. Save to `infra/n8n/booking-workflow.json`.

```bash
mkdir -p infra/n8n
# Save exported workflow JSON here
git add infra/n8n/
git commit -m "feat: n8n booking workflow — Cal.com + Resend + Twilio + Supabase"
```

---

## Task 5: Knowledge Base (Supabase + ElevenLabs Sync)

**Files:**
- Create: `backend/knowledge/__init__.py`
- Create: `backend/knowledge/store.py`
- Create: `backend/knowledge/router.py`
- Create: `tests/knowledge/__init__.py`
- Create: `tests/knowledge/test_store.py`

**Step 1: Write the failing test**

```python
# tests/knowledge/test_store.py
from unittest.mock import patch
from backend.knowledge.store import add_knowledge_item, search_knowledge


def test_add_knowledge_item_stores_in_supabase():
    with patch("backend.knowledge.store.db") as mock_db:
        mock_db.table.return_value.insert.return_value.execute.return_value.data = [{"id": "item-1"}]
        result = add_knowledge_item(
            tenant_id="abc-123",
            title="About Invisalign",
            content="We are a Diamond+ Invisalign provider.",
            source_url="https://tbraces.com",
        )
    assert result == "item-1"


def test_search_knowledge_returns_matching_items():
    mock_results = [
        {"title": "About Invisalign", "content": "We are a Diamond+ Invisalign provider."},
    ]
    with patch("backend.knowledge.store.db") as mock_db:
        mock_db.rpc.return_value.execute.return_value.data = mock_results
        results = search_knowledge(tenant_id="abc-123", query="Invisalign")
    assert len(results) == 1
    assert "Invisalign" in results[0]


def test_search_knowledge_returns_empty_on_no_match():
    with patch("backend.knowledge.store.db") as mock_db:
        mock_db.rpc.return_value.execute.return_value.data = []
        results = search_knowledge(tenant_id="abc-123", query="obscure query")
    assert results == []
```

**Step 2: Run to verify it fails**

```bash
pytest tests/knowledge/test_store.py -v
```

**Step 3: Create `backend/knowledge/store.py`**

```python
from backend.db import db


def add_knowledge_item(
    tenant_id: str,
    title: str,
    content: str,
    source_url: str = "",
) -> str:
    result = db.table("knowledge_items").insert({
        "tenant_id": tenant_id,
        "title": title,
        "content": content,
        "source_url": source_url,
    }).execute()
    return result.data[0]["id"]


def search_knowledge(tenant_id: str, query: str, top_k: int = 5) -> list[str]:
    result = db.rpc(
        "search_knowledge_items",
        {
            "search_query": query,
            "match_tenant_id": tenant_id,
            "match_count": top_k,
        },
    ).execute()
    return [
        f"{row['title']}: {row['content']}"
        for row in (result.data or [])
    ]


def get_all_knowledge(tenant_id: str) -> list[dict]:
    result = (
        db.table("knowledge_items")
        .select("id, title, content, source_url")
        .eq("tenant_id", tenant_id)
        .execute()
    )
    return result.data or []
```

**Step 4: Create `backend/knowledge/router.py`**

```python
import requests
from bs4 import BeautifulSoup
from fastapi import APIRouter, BackgroundTasks
from pydantic import BaseModel
from backend.knowledge.store import add_knowledge_item
from backend.tenants.config import get_tenant_config
from backend.elevenlabs.provisioning import upload_knowledge_document
from backend.db import db

router = APIRouter()


class AddTextRequest(BaseModel):
    title: str
    content: str
    source_name: str = ""


class ScrapeUrlRequest(BaseModel):
    url: str


def _scrape_and_sync(tenant: dict, url: str) -> int:
    """Scrape a URL, store in Supabase, sync to ElevenLabs."""
    response = requests.get(url, timeout=10)
    soup = BeautifulSoup(response.text, "html.parser")
    for tag in soup(["script", "style", "nav", "footer", "header"]):
        tag.decompose()
    text = soup.get_text(separator=" ", strip=True)
    title = soup.title.string if soup.title else url
    if not text.strip():
        return 0

    content = text[:10000]
    add_knowledge_item(
        tenant_id=tenant["id"],
        title=title,
        content=content,
        source_url=url,
    )
    if tenant.get("elevenlabs_agent_id"):
        upload_knowledge_document(tenant, name=title, content=content)
    return 1


@router.post("/{slug}/knowledge/scrape")
def scrape_url(slug: str, body: ScrapeUrlRequest, background_tasks: BackgroundTasks):
    """Scrape a URL and sync to Supabase + ElevenLabs knowledge base."""
    tenant = get_tenant_config(slug)
    background_tasks.add_task(_scrape_and_sync, tenant, body.url)
    return {"status": "ingestion started", "url": body.url}


@router.post("/{slug}/knowledge/text")
def add_text(slug: str, body: AddTextRequest):
    """Add a text item to Supabase + ElevenLabs knowledge base."""
    tenant = get_tenant_config(slug)
    item_id = add_knowledge_item(
        tenant_id=tenant["id"],
        title=body.title,
        content=body.content,
        source_url=body.source_name,
    )
    if tenant.get("elevenlabs_agent_id"):
        upload_knowledge_document(tenant, name=body.title, content=body.content)
    return {"item_id": item_id}


@router.delete("/{slug}/knowledge")
def clear_knowledge(slug: str):
    tenant = get_tenant_config(slug)
    db.table("knowledge_items").delete().eq("tenant_id", tenant["id"]).execute()
    return {"status": "cleared"}
```

**Step 5: Create `backend/knowledge/__init__.py`** (empty)

**Step 6: Run tests to verify they pass**

```bash
pytest tests/knowledge/test_store.py -v
```

Expected: 3 passed.

**Step 7: Commit**

```bash
git add backend/knowledge/ tests/knowledge/
git commit -m "feat: knowledge base — Supabase store, FTS retrieval, ElevenLabs sync, background scraper"
```

---

## Task 6: Web Chat Agent (WebSocket + LiteLLM)

**Files:**
- Create: `backend/agents/__init__.py`
- Create: `backend/agents/chat.py`
- Create: `backend/channels/__init__.py`
- Create: `backend/channels/websocket.py`
- Create: `tests/agents/__init__.py`
- Create: `tests/agents/test_chat.py`
- Create: `tests/channels/__init__.py`
- Create: `tests/channels/test_websocket.py`

**Step 1: Write the failing agent test**

```python
# tests/agents/test_chat.py
import pytest
from unittest.mock import patch, MagicMock, AsyncMock
from backend.agents.chat import run_chat_agent


@pytest.mark.asyncio
async def test_chat_agent_returns_response():
    tenant = {
        "id": "abc-123",
        "system_prompt": "You are Aria.",
        "llm_provider": "openai",
        "llm_model": "gpt-4o",
    }
    messages = [{"role": "user", "content": "What are your hours?"}]
    mock_response = MagicMock()
    mock_response.choices[0].message.content = "We are open Mon-Fri 9am-5pm."

    with patch("backend.agents.chat.search_knowledge", return_value=[]), \
         patch("backend.agents.chat.litellm.acompletion",
               new=AsyncMock(return_value=mock_response)):
        result = await run_chat_agent(tenant=tenant, messages=messages)

    assert "9am-5pm" in result


@pytest.mark.asyncio
async def test_chat_agent_injects_knowledge_into_context():
    tenant = {
        "id": "abc-123",
        "system_prompt": "You are Aria.",
        "llm_provider": "openai",
        "llm_model": "gpt-4o",
    }
    messages = [{"role": "user", "content": "Do you offer Invisalign?"}]
    mock_response = MagicMock()
    mock_response.choices[0].message.content = "Yes, Diamond+ provider."
    knowledge = ["Invisalign: We are a Diamond+ Invisalign provider."]

    captured = []

    async def capture(**kwargs):
        captured.extend(kwargs["messages"])
        return mock_response

    with patch("backend.agents.chat.search_knowledge", return_value=knowledge), \
         patch("backend.agents.chat.litellm.acompletion",
               new=AsyncMock(side_effect=capture)):
        await run_chat_agent(tenant=tenant, messages=messages)

    system_content = captured[0]["content"]
    assert "Invisalign" in system_content
```

**Step 2: Run to verify it fails**

```bash
pytest tests/agents/test_chat.py -v
```

**Step 3: Create `backend/agents/chat.py`**

```python
import litellm
from backend.knowledge.store import search_knowledge


async def run_chat_agent(tenant: dict, messages: list[dict]) -> str:
    """Run one chat turn. Returns assistant reply text."""
    last_user = next(
        (m["content"] for m in reversed(messages) if m["role"] == "user"),
        "",
    )
    chunks = search_knowledge(tenant_id=tenant["id"], query=last_user)

    system_prompt = tenant.get("system_prompt", "You are a helpful assistant.")
    if chunks:
        context = "\n\n".join(chunks)
        system_prompt += f"\n\n## Relevant Business Information\n{context}"

    full_messages = [{"role": "system", "content": system_prompt}] + messages
    response = await litellm.acompletion(
        model=f"{tenant['llm_provider']}/{tenant['llm_model']}",
        messages=full_messages,
    )
    return response.choices[0].message.content
```

**Step 4: Create `backend/agents/__init__.py`** (empty)

**Step 5: Write the failing WebSocket test**

```python
# tests/channels/test_websocket.py
from fastapi.testclient import TestClient
from unittest.mock import patch, AsyncMock
from backend.main import app

client = TestClient(app)


def test_websocket_chat_returns_response():
    mock_tenant = {
        "id": "abc-123",
        "slug": "tbraces",
        "system_prompt": "You are Aria.",
        "llm_provider": "openai",
        "llm_model": "gpt-4o",
    }
    with patch("backend.channels.websocket.get_tenant_config", return_value=mock_tenant), \
         patch("backend.channels.websocket.run_chat_agent",
               new=AsyncMock(return_value="We are open 9am-5pm.")):
        with client.websocket_connect("/chat/ws/tbraces") as ws:
            ws.send_json({"message": "What are your hours?"})
            data = ws.receive_json()
            assert "9am-5pm" in data["content"]
```

**Step 6: Run to verify it fails**

```bash
pytest tests/channels/test_websocket.py -v
```

**Step 7: Create `backend/channels/websocket.py`**

```python
from fastapi import APIRouter, WebSocket, WebSocketDisconnect
from backend.tenants.config import get_tenant_config
from backend.agents.chat import run_chat_agent
from backend.db import db

router = APIRouter()


@router.websocket("/ws/{tenant_slug}")
async def chat_websocket(websocket: WebSocket, tenant_slug: str):
    await websocket.accept()
    tenant = get_tenant_config(tenant_slug)
    conversation: list[dict] = []

    conv_result = db.table("conversations").insert({
        "tenant_id": tenant["id"],
        "channel": "chat",
    }).execute()
    conv_id = conv_result.data[0]["id"] if conv_result.data else None

    try:
        while True:
            data = await websocket.receive_json()
            user_text = data.get("message", "")
            conversation.append({"role": "user", "content": user_text})

            if conv_id:
                db.table("messages").insert({
                    "conversation_id": conv_id,
                    "role": "user",
                    "content": user_text,
                }).execute()

            reply = await run_chat_agent(tenant=tenant, messages=conversation)
            conversation.append({"role": "assistant", "content": reply})

            if conv_id:
                db.table("messages").insert({
                    "conversation_id": conv_id,
                    "role": "assistant",
                    "content": reply,
                }).execute()

            await websocket.send_json({"role": "assistant", "content": reply})
    except WebSocketDisconnect:
        if conv_id:
            db.table("conversations").update(
                {"outcome": "resolved"}
            ).eq("id", conv_id).execute()
```

**Step 8: Create `backend/channels/__init__.py`** (empty)

**Step 9: Run all tests**

```bash
pytest tests/agents/ tests/channels/test_websocket.py -v
```

Expected: 3 passed.

**Step 10: Commit**

```bash
git add backend/agents/ backend/channels/websocket.py tests/agents/ tests/channels/
git commit -m "feat: web chat — LiteLLM agent with knowledge injection, WebSocket, conversation persistence"
```

---

## Task 7: WhatsApp / SMS Channel (Twilio)

**Files:**
- Create: `backend/channels/twilio.py`
- Create: `tests/channels/test_twilio.py`

**Step 1: Write the failing test**

```python
# tests/channels/test_twilio.py
from fastapi.testclient import TestClient
from unittest.mock import patch, AsyncMock
from backend.main import app

client = TestClient(app)


def test_twilio_sms_returns_twiml():
    mock_tenant = {
        "id": "abc-123",
        "system_prompt": "You are Aria.",
        "llm_provider": "openai",
        "llm_model": "gpt-4o",
        "transfer_phone_number": "+17035275654",
    }
    with patch("backend.channels.twilio.get_tenant_by_phone", return_value=mock_tenant), \
         patch("backend.channels.twilio.run_chat_agent",
               new=AsyncMock(return_value="Yes, we offer Invisalign!")):
        response = client.post(
            "/webhooks/twilio/sms",
            data={
                "Body": "Do you offer Invisalign?",
                "From": "+12025551234",
                "To": "+17035275654",
            },
            headers={"Content-Type": "application/x-www-form-urlencoded"},
        )
    assert response.status_code == 200
    assert "Invisalign" in response.text
    assert "<Message>" in response.text
```

**Step 2: Run to verify it fails**

```bash
pytest tests/channels/test_twilio.py -v
```

**Step 3: Create `backend/channels/twilio.py`**

```python
from fastapi import APIRouter, Form
from fastapi.responses import Response
from backend.agents.chat import run_chat_agent
from backend.db import db

router = APIRouter()

# Per-number conversation sessions: "tenant_id:from_number" → messages
_sessions: dict[str, list[dict]] = {}


def get_tenant_by_phone(to_number: str) -> dict:
    result = (
        db.table("tenants")
        .select("*")
        .eq("telnyx_phone_number", to_number)
        .single()
        .execute()
    )
    if not result.data:
        raise ValueError(f"No tenant for number: {to_number}")
    return result.data


@router.post("/sms")
async def twilio_sms(
    Body: str = Form(...),
    From: str = Form(...),
    To: str = Form(...),
):
    tenant = get_tenant_by_phone(To)
    session_key = f"{tenant['id']}:{From}"

    if session_key not in _sessions:
        _sessions[session_key] = []

    _sessions[session_key].append({"role": "user", "content": Body})
    reply = await run_chat_agent(tenant=tenant, messages=_sessions[session_key])
    _sessions[session_key].append({"role": "assistant", "content": reply})

    twiml = (
        '<?xml version="1.0" encoding="UTF-8"?>'
        f"<Response><Message>{reply}</Message></Response>"
    )
    return Response(content=twiml, media_type="application/xml")
```

**Step 4: Run to verify tests pass**

```bash
pytest tests/channels/test_twilio.py -v
```

Expected: 1 passed.

**Step 5: Commit**

```bash
git add backend/channels/twilio.py tests/channels/test_twilio.py
git commit -m "feat: twilio webhook — WhatsApp/SMS channel using LiteLLM chat agent"
```

---

## Task 8: Dashboard (Next.js — Client-Facing)

**Files:**
- Create: `dashboard/lib/supabase.ts`
- Create: `dashboard/app/[tenant]/settings/page.tsx`
- Create: `dashboard/app/[tenant]/conversations/page.tsx`
- Create: `dashboard/app/[tenant]/knowledge-base/page.tsx`

**Step 1: Create `dashboard/.env.local`**

```
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
NEXT_PUBLIC_BACKEND_URL=http://localhost:8000
```

**Step 2: Create `dashboard/lib/supabase.ts`**

```typescript
import { createClient } from "@supabase/supabase-js";

export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);
```

**Step 3: Create `dashboard/app/[tenant]/settings/page.tsx`**

```typescript
"use client";
import { useEffect, useState } from "react";
import { supabase } from "@/lib/supabase";

export default function SettingsPage({ params }: { params: { tenant: string } }) {
  const [tenant, setTenant] = useState<Record<string, string> | null>(null);
  const [saving, setSaving] = useState(false);
  const [saved, setSaved] = useState(false);

  useEffect(() => {
    supabase.from("tenants").select("*").eq("slug", params.tenant).single()
      .then(({ data }) => setTenant(data));
  }, [params.tenant]);

  async function save() {
    if (!tenant) return;
    setSaving(true);
    await supabase.from("tenants").update({
      transfer_phone_number: tenant.transfer_phone_number,
      system_prompt: tenant.system_prompt,
    }).eq("id", tenant.id);
    setSaving(false);
    setSaved(true);
    setTimeout(() => setSaved(false), 2000);
  }

  if (!tenant) return <div className="p-8 text-gray-400">Loading...</div>;

  return (
    <div className="max-w-2xl mx-auto p-8 space-y-6">
      <h1 className="text-2xl font-bold">{tenant.name} — Settings</h1>

      <div className="space-y-2">
        <label className="text-sm font-medium block">Transfer Phone Number</label>
        <input className="w-full border rounded-lg px-3 py-2"
          value={tenant.transfer_phone_number || ""}
          onChange={(e) => setTenant({ ...tenant, transfer_phone_number: e.target.value })} />
        <p className="text-xs text-gray-400">
          Voice calls transfer here when the bot cannot help.
        </p>
      </div>

      <div className="space-y-2">
        <label className="text-sm font-medium block">Agent System Prompt</label>
        <textarea className="w-full border rounded-lg px-3 py-2 h-40 font-mono text-sm"
          value={tenant.system_prompt || ""}
          onChange={(e) => setTenant({ ...tenant, system_prompt: e.target.value })} />
      </div>

      {tenant.elevenlabs_agent_id && (
        <p className="text-xs text-gray-400">
          ElevenLabs Agent: <code className="bg-gray-100 px-1 rounded">
            {tenant.elevenlabs_agent_id}
          </code>
        </p>
      )}

      {tenant.telnyx_phone_number && (
        <p className="text-xs text-gray-400">
          Phone number: <code className="bg-gray-100 px-1 rounded">
            {tenant.telnyx_phone_number}
          </code>
        </p>
      )}

      <button onClick={save} disabled={saving}
        className="bg-blue-600 text-white px-6 py-2 rounded-lg disabled:opacity-50">
        {saved ? "Saved!" : saving ? "Saving..." : "Save Changes"}
      </button>
    </div>
  );
}
```

**Step 4: Create `dashboard/app/[tenant]/conversations/page.tsx`**

```typescript
"use client";
import { useEffect, useState } from "react";
import { supabase } from "@/lib/supabase";

type Conversation = {
  id: string; channel: string; started_at: string; outcome: string | null;
};
type Message = {
  id: string; role: string; content: string; timestamp: string;
};

export default function ConversationsPage({ params }: { params: { tenant: string } }) {
  const [convos, setConvos] = useState<Conversation[]>([]);
  const [selected, setSelected] = useState<string | null>(null);
  const [messages, setMessages] = useState<Message[]>([]);

  useEffect(() => {
    supabase.from("tenants").select("id").eq("slug", params.tenant).single()
      .then(({ data: t }) => {
        if (!t) return;
        supabase.from("conversations").select("*").eq("tenant_id", t.id)
          .order("started_at", { ascending: false }).limit(50)
          .then(({ data }) => setConvos(data || []));
      });
  }, [params.tenant]);

  useEffect(() => {
    if (!selected) return;
    supabase.from("messages").select("*").eq("conversation_id", selected)
      .order("timestamp").then(({ data }) => setMessages(data || []));
  }, [selected]);

  const chip = (o: string | null) =>
    o === "resolved" ? "bg-green-100 text-green-700" :
    o === "transferred" ? "bg-yellow-100 text-yellow-700" :
    "bg-gray-100 text-gray-500";

  return (
    <div className="flex h-screen">
      <div className="w-80 border-r overflow-y-auto">
        <div className="p-4 font-bold text-lg border-b">Conversations</div>
        {convos.map((c) => (
          <div key={c.id} onClick={() => setSelected(c.id)}
            className={`p-4 cursor-pointer border-b hover:bg-gray-50 ${selected === c.id ? "bg-blue-50" : ""}`}>
            <div className="flex justify-between text-sm">
              <span className="capitalize font-medium">{c.channel}</span>
              <span className={`text-xs px-2 py-0.5 rounded-full ${chip(c.outcome)}`}>
                {c.outcome || "active"}
              </span>
            </div>
            <div className="text-xs text-gray-400 mt-1">
              {new Date(c.started_at).toLocaleString()}
            </div>
          </div>
        ))}
      </div>
      <div className="flex-1 overflow-y-auto p-6 space-y-3">
        {!selected && (
          <p className="text-gray-400 mt-8 text-center">Select a conversation</p>
        )}
        {messages.map((m) => (
          <div key={m.id} className={`flex ${m.role === "user" ? "justify-end" : "justify-start"}`}>
            <div className={`max-w-md px-4 py-2 rounded-xl text-sm ${
              m.role === "user" ? "bg-blue-600 text-white" : "bg-gray-100 text-gray-800"
            }`}>{m.content}</div>
          </div>
        ))}
      </div>
    </div>
  );
}
```

**Step 5: Create `dashboard/app/[tenant]/knowledge-base/page.tsx`**

```typescript
"use client";
import { useState } from "react";

const BACKEND = process.env.NEXT_PUBLIC_BACKEND_URL || "http://localhost:8000";

export default function KnowledgeBasePage({ params }: { params: { tenant: string } }) {
  const [url, setUrl] = useState("");
  const [title, setTitle] = useState("");
  const [content, setContent] = useState("");
  const [status, setStatus] = useState("");

  async function scrapeUrl() {
    setStatus("Scraping...");
    await fetch(`${BACKEND}/tenants/${params.tenant}/knowledge/scrape`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ url }),
    });
    setStatus("Ingestion started — syncing to voice and chat channels.");
    setUrl("");
  }

  async function addText() {
    setStatus("Adding...");
    await fetch(`${BACKEND}/tenants/${params.tenant}/knowledge/text`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ title, content, source_name: title }),
    });
    setStatus("Done — added to voice and chat knowledge base.");
    setTitle("");
    setContent("");
  }

  return (
    <div className="max-w-2xl mx-auto p-8 space-y-8">
      <h1 className="text-2xl font-bold">Knowledge Base</h1>
      <p className="text-sm text-gray-500">
        Content added here syncs to both the voice agent (ElevenLabs)
        and text channels (web chat, WhatsApp).
      </p>

      {status && (
        <div className="bg-green-50 border border-green-200 text-green-800 rounded-lg px-4 py-3 text-sm">
          {status}
        </div>
      )}

      <div className="space-y-3 border rounded-xl p-6">
        <h2 className="font-semibold">Scrape from URL</h2>
        <input className="w-full border rounded-lg px-3 py-2"
          placeholder="https://tbraces.com"
          value={url} onChange={(e) => setUrl(e.target.value)} />
        <button onClick={scrapeUrl}
          className="bg-blue-600 text-white px-4 py-2 rounded-lg text-sm">
          Scrape and Add
        </button>
      </div>

      <div className="space-y-3 border rounded-xl p-6">
        <h2 className="font-semibold">Add Text / FAQ</h2>
        <input className="w-full border rounded-lg px-3 py-2"
          placeholder="Title (e.g. Pricing FAQ)"
          value={title} onChange={(e) => setTitle(e.target.value)} />
        <textarea className="w-full border rounded-lg px-3 py-2 h-32 text-sm"
          placeholder="Paste FAQ content, pricing, hours, or any business info..."
          value={content} onChange={(e) => setContent(e.target.value)} />
        <button onClick={addText}
          className="bg-blue-600 text-white px-4 py-2 rounded-lg text-sm">
          Add to Knowledge Base
        </button>
      </div>
    </div>
  );
}
```

**Step 6: Verify dashboard**

```bash
cd dashboard && npm run dev
```

Visit:
- `http://localhost:3000/tbraces/settings`
- `http://localhost:3000/tbraces/conversations`
- `http://localhost:3000/tbraces/knowledge-base`

**Step 7: Commit**

```bash
git add dashboard/
git commit -m "feat: Next.js dashboard — settings, conversations, knowledge base"
```

---

## Task 9: Full Test Suite + Seed TBraces Demo

**Step 1: Run all tests**

```bash
cd backend && pytest tests/ -v
```

Expected: all tests pass.

**Step 2: Create TBraces tenant**

```bash
curl -X POST http://localhost:8000/tenants/ \
  -H "Content-Type: application/json" \
  -d '{
    "name": "TBraces Orthodontics",
    "slug": "tbraces",
    "system_prompt": "You are Aria, the friendly virtual receptionist for TBraces Orthodontics in Arlington and Herndon, Virginia. TBraces is led by Dr. Hani Thariani, a Harvard-trained orthodontist and Diamond+ Invisalign provider with 25+ years of experience, and Dr. Sonny Song, a board-certified orthodontist. Be warm, professional, and concise. Arlington: 2501 N Glebe Rd Suite 300. Herndon: 624 Monroe St. Phone: 703-527-5654. Free consultations available.",
    "llm_provider": "openai",
    "llm_model": "gpt-4o",
    "transfer_phone_number": "+17035275654",
    "active_channels": ["voice", "chat", "whatsapp"]
  }'
```

**Step 3: Provision ElevenLabs agent**

```bash
# First set n8n_booking_webhook_url for this tenant in Supabase
# Then:
curl -X POST http://localhost:8000/tenants/tbraces/provision
```

Expected: `{"elevenlabs_agent_id": "agent_..."}`

**Step 4: Ingest TBraces website**

```bash
curl -X POST http://localhost:8000/tenants/tbraces/knowledge/scrape \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.tbraces.com"}'
```

**Step 5: Add supplementary FAQ**

```bash
curl -X POST http://localhost:8000/tenants/tbraces/knowledge/text \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Locations and Contact",
    "content": "Arlington office: 2501 N Glebe Road Suite 300, Arlington VA 22207. Herndon office: 624 Monroe Street, Herndon VA 20170. Phone and text: 703-527-5654. Free initial consultation. Flexible financing available.",
    "source_name": "manual"
  }'
```

**Step 6: Test n8n booking workflow**

```bash
curl -X POST http://localhost:5678/webhook/booking \
  -H "Content-Type: application/json" \
  -d '{
    "tenant_id": "<tbraces-uuid>",
    "patient_name": "Jane Doe",
    "contact": "+12025551234",
    "datetime": "2026-03-20T10:00:00",
    "service_type": "Free Invisalign consultation"
  }'
```

Expected: booking in Cal.com + Supabase, confirmation email via Resend, SMS via Twilio.

**Step 7: Test web chat**

Connect to `ws://localhost:8000/chat/ws/tbraces`:
- `{"message": "Do you offer Invisalign?"}` → expects Diamond+ answer
- `{"message": "Can I book tomorrow at 10am?"}` → expects booking flow
- `{"message": "Where are you located?"}` → expects Arlington + Herndon addresses

**Step 8: Final commit**

```bash
git add . && git commit -m "feat: TBraces demo — provisioned, ingested, end-to-end smoke test complete"
```

---

---

## Task 10: Demo Generation API

**Files:**
- Create: `backend/demos/__init__.py`
- Create: `backend/demos/generator.py`
- Create: `backend/demos/router.py`
- Modify: `backend/main.py`
- Create: `tests/demos/__init__.py`
- Create: `tests/demos/test_generator.py`

**Step 1: Add `demos` table to Supabase**

Run in Supabase SQL Editor:

```sql
create table demos (
  id uuid primary key default gen_random_uuid(),
  slug text not null unique,
  business_name text not null,
  website_url text not null,
  elevenlabs_agent_id text not null,
  system_prompt text not null,
  primary_color text not null default '#2563eb',
  created_at timestamptz default now()
);

create index on demos (slug);
```

**Step 2: Write the failing test**

```python
# tests/demos/test_generator.py
import pytest
from unittest.mock import patch, AsyncMock, MagicMock
from backend.demos.generator import generate_demo


@pytest.mark.asyncio
async def test_generate_demo_returns_slug_and_agent_id():
    mock_html = "<html><title>TBraces</title><body><p>We offer Invisalign and braces in Arlington VA.</p></body></html>"
    mock_prompt = "You are Aria, the friendly AI receptionist for TBraces Orthodontics..."
    mock_agent = MagicMock()
    mock_agent.agent_id = "agent_demo_123"

    with patch("backend.demos.generator.requests.get") as mock_get, \
         patch("backend.demos.generator._generate_system_prompt",
               new=AsyncMock(return_value=mock_prompt)), \
         patch("backend.demos.generator.el_client.conversational_ai.agents.create",
               return_value=mock_agent), \
         patch("backend.demos.generator.db") as mock_db:
        mock_get.return_value.text = mock_html
        mock_get.return_value.status_code = 200
        mock_db.table.return_value.insert.return_value.execute.return_value.data = [
            {"id": "demo-uuid", "slug": "tbraces-demo"}
        ]
        result = await generate_demo(
            business_name="TBraces Orthodontics",
            website_url="https://www.tbraces.com",
        )

    assert result["slug"] is not None
    assert result["elevenlabs_agent_id"] == "agent_demo_123"


@pytest.mark.asyncio
async def test_generate_demo_creates_unique_slug():
    mock_html = "<html><body><p>Sunny Smiles Dental, serving Phoenix AZ.</p></body></html>"
    mock_prompt = "You are the AI receptionist for Sunny Smiles Dental..."
    mock_agent = MagicMock()
    mock_agent.agent_id = "agent_demo_456"

    with patch("backend.demos.generator.requests.get") as mock_get, \
         patch("backend.demos.generator._generate_system_prompt",
               new=AsyncMock(return_value=mock_prompt)), \
         patch("backend.demos.generator.el_client.conversational_ai.agents.create",
               return_value=mock_agent), \
         patch("backend.demos.generator.db") as mock_db:
        mock_get.return_value.text = mock_html
        mock_get.return_value.status_code = 200
        mock_db.table.return_value.insert.return_value.execute.return_value.data = [
            {"id": "demo-uuid-2", "slug": "sunny-smiles-dental"}
        ]
        result = await generate_demo(
            business_name="Sunny Smiles Dental",
            website_url="https://sunnysmiles.com",
        )

    assert "sunny" in result["slug"]
```

**Step 3: Run to verify it fails**

```bash
pytest tests/demos/test_generator.py -v
```

Expected: `ModuleNotFoundError`

**Step 4: Create `backend/demos/generator.py`**

```python
import re
import requests
import litellm
from bs4 import BeautifulSoup
from backend.elevenlabs.client import el_client
from backend.db import db


def _slugify(name: str) -> str:
    slug = name.lower().strip()
    slug = re.sub(r"[^a-z0-9\s-]", "", slug)
    slug = re.sub(r"\s+", "-", slug)
    slug = re.sub(r"-+", "-", slug).strip("-")
    return slug[:40]


def _scrape_website(url: str) -> tuple[str, str]:
    """Scrape a URL. Returns (title, text_content)."""
    response = requests.get(url, timeout=10)
    soup = BeautifulSoup(response.text, "html.parser")
    for tag in soup(["script", "style", "nav", "footer", "header"]):
        tag.decompose()
    title = soup.title.string.strip() if soup.title else url
    text = soup.get_text(separator=" ", strip=True)
    return title, text[:4000]


async def _generate_system_prompt(business_name: str, content: str) -> str:
    """Use GPT-4o to auto-generate a tailored system prompt from scraped content."""
    response = await litellm.acompletion(
        model="openai/gpt-4o",
        messages=[
            {
                "role": "user",
                "content": (
                    f"Create a system prompt for an AI phone receptionist for "
                    f"{business_name}. Use this website content:\n\n{content}\n\n"
                    "Requirements:\n"
                    "- Give the AI a friendly first name (Aria, Emma, Sophia, etc.)\n"
                    "- Include key business info: services, location, contact, hours\n"
                    "- Tone should match the business type\n"
                    "- Instruct the AI to help with FAQs, booking, and human transfer\n"
                    "- Keep it under 250 words\n"
                    "- Return ONLY the system prompt text, nothing else"
                ),
            }
        ],
    )
    return response.choices[0].message.content


def _provision_demo_agent(business_name: str, system_prompt: str) -> str:
    """Create a minimal ElevenLabs agent for the demo. Returns agent_id."""
    response = el_client.conversational_ai.agents.create(
        name=f"[DEMO] {business_name}",
        conversation_config={
            "agent": {
                "first_message": (
                    f"Hi, thanks for calling {business_name}! "
                    "This is a demo of your AI receptionist. How can I help you?"
                ),
                "language": "en",
                "prompt": {
                    "prompt": system_prompt,
                    "llm": "gpt-4o",
                    "tools": [],
                    "built_in_tools": {
                        "end_call": {"enabled": True},
                    },
                },
            },
            "tts": {
                "model_id": "eleven_turbo_v2_5",
                "voice_id": "cgSgspJ2msm6clMCkdW9",
            },
        },
    )
    return response.agent_id


async def generate_demo(business_name: str, website_url: str) -> dict:
    """
    Full demo generation pipeline:
    1. Scrape website
    2. GPT-4o generates system prompt
    3. Provision ElevenLabs agent
    4. Store in Supabase
    Returns: { slug, elevenlabs_agent_id, demo_url }
    """
    _, content = _scrape_website(website_url)
    system_prompt = await _generate_system_prompt(business_name, content)
    agent_id = _provision_demo_agent(business_name, system_prompt)

    slug = _slugify(business_name)
    result = db.table("demos").insert({
        "slug": slug,
        "business_name": business_name,
        "website_url": website_url,
        "elevenlabs_agent_id": agent_id,
        "system_prompt": system_prompt,
    }).execute()

    return {
        "slug": slug,
        "elevenlabs_agent_id": agent_id,
        "demo_url": f"/demo/{slug}",
        **result.data[0],
    }
```

**Step 5: Create `backend/demos/router.py`**

```python
from fastapi import APIRouter
from pydantic import BaseModel
from backend.demos.generator import generate_demo
from backend.db import db

router = APIRouter()


class GenerateDemoRequest(BaseModel):
    business_name: str
    website_url: str


@router.post("/generate")
async def generate(body: GenerateDemoRequest):
    """Generate a demo in ~30 seconds. Returns the shareable demo URL."""
    result = await generate_demo(
        business_name=body.business_name,
        website_url=body.website_url,
    )
    return result


@router.get("/{slug}")
def get_demo(slug: str):
    """Fetch demo config for the frontend."""
    result = db.table("demos").select("*").eq("slug", slug).single().execute()
    if not result.data:
        from fastapi import HTTPException
        raise HTTPException(status_code=404, detail="Demo not found")
    return result.data


@router.get("/")
def list_demos():
    """List all demos (for internal admin)."""
    result = db.table("demos").select("*").order("created_at", desc=True).execute()
    return result.data or []
```

**Step 6: Create `backend/demos/__init__.py`** (empty)

**Step 7: Register in `backend/main.py`**

```python
from backend.demos.router import router as demos_router
app.include_router(demos_router, prefix="/demos", tags=["demos"])
```

**Step 8: Run to verify tests pass**

```bash
pytest tests/demos/test_generator.py -v
```

Expected: 2 passed.

**Step 9: Test the full pipeline**

```bash
curl -X POST http://localhost:8000/demos/generate \
  -H "Content-Type: application/json" \
  -d '{
    "business_name": "TBraces Orthodontics",
    "website_url": "https://www.tbraces.com"
  }'
```

Expected response in ~20-30 seconds:
```json
{
  "slug": "tbraces-orthodontics",
  "elevenlabs_agent_id": "agent_...",
  "demo_url": "/demo/tbraces-orthodontics"
}
```

**Step 10: Commit**

```bash
git add backend/demos/ tests/demos/ backend/main.py
git commit -m "feat: demo generator — scrape + GPT-4o prompt + ElevenLabs agent in 30 seconds"
```

---

## Task 11: Demo Landing Page + Phone Simulator

**Files:**
- Create: `dashboard/app/demo/[slug]/page.tsx`
- Create: `dashboard/components/PhoneSimulator.tsx`
- Create: `dashboard/components/DemoLanding.tsx`

**Step 1: Install ElevenLabs React SDK**

```bash
cd dashboard && npm install @elevenlabs/react
```

**Step 2: Create `dashboard/components/PhoneSimulator.tsx`**

This renders the iOS-style call screen with live voice via ElevenLabs SDK.

```typescript
"use client";
import { useConversation } from "@elevenlabs/react";
import { useEffect, useState, useCallback } from "react";

type Status = "idle" | "connecting" | "connected" | "ended";

type Props = {
  agentId: string;
  businessName: string;
};

export default function PhoneSimulator({ agentId, businessName }: Props) {
  const [status, setStatus] = useState<Status>("idle");
  const [duration, setDuration] = useState(0);
  const [muted, setMuted] = useState(false);

  const conversation = useConversation({
    onConnect: () => setStatus("connected"),
    onDisconnect: () => setStatus("ended"),
    onError: () => setStatus("ended"),
  });

  // Timer
  useEffect(() => {
    if (status !== "connected") return;
    const t = setInterval(() => setDuration((d) => d + 1), 1000);
    return () => clearInterval(t);
  }, [status]);

  const formatTime = (s: number) =>
    `${String(Math.floor(s / 60)).padStart(2, "0")}:${String(s % 60).padStart(2, "0")}`;

  const startCall = useCallback(async () => {
    setStatus("connecting");
    setDuration(0);
    await navigator.mediaDevices.getUserMedia({ audio: true });
    await conversation.startSession({ agentId });
  }, [agentId, conversation]);

  const endCall = useCallback(async () => {
    await conversation.endSession();
    setStatus("ended");
  }, [conversation]);

  const toggleMute = useCallback(async () => {
    await conversation.setVolume({ volume: muted ? 1 : 0 });
    setMuted((m) => !m);
  }, [muted, conversation]);

  const isSpeaking = conversation.isSpeaking;
  const initials = businessName
    .split(" ")
    .slice(0, 2)
    .map((w) => w[0])
    .join("")
    .toUpperCase();

  return (
    <div
      style={{
        width: "100%",
        height: "100%",
        display: "flex",
        flexDirection: "column",
        alignItems: "center",
        justifyContent: "space-between",
        padding: "48px 24px 56px",
        background: "linear-gradient(180deg, #1a1a2e 0%, #16213e 60%, #0f3460 100%)",
        color: "white",
        fontFamily: "-apple-system, BlinkMacSystemFont, sans-serif",
      }}
    >
      {/* Top — business name and status */}
      <div style={{ textAlign: "center" }}>
        <p style={{ fontSize: 13, color: "rgba(255,255,255,0.6)", marginBottom: 6 }}>
          {status === "idle" && "AI Receptionist Demo"}
          {status === "connecting" && "Connecting..."}
          {status === "connected" && formatTime(duration)}
          {status === "ended" && "Call Ended"}
        </p>
        <h2 style={{ fontSize: 28, fontWeight: 600, margin: 0 }}>{businessName}</h2>
        <p style={{ fontSize: 14, color: "rgba(255,255,255,0.5)", marginTop: 4 }}>
          AI Receptionist
        </p>
      </div>

      {/* Center — avatar with speaking animation */}
      <div style={{ position: "relative", display: "flex", alignItems: "center", justifyContent: "center" }}>
        {/* Pulsing rings when speaking */}
        {isSpeaking && (
          <>
            {[1, 2, 3].map((i) => (
              <div
                key={i}
                style={{
                  position: "absolute",
                  width: 120 + i * 40,
                  height: 120 + i * 40,
                  borderRadius: "50%",
                  border: "1px solid rgba(255,255,255,0.15)",
                  animation: `pulse ${0.8 + i * 0.3}s ease-out infinite`,
                  animationDelay: `${i * 0.15}s`,
                }}
              />
            ))}
          </>
        )}
        {/* Avatar circle */}
        <div
          style={{
            width: 120,
            height: 120,
            borderRadius: "50%",
            background: "linear-gradient(135deg, #667eea 0%, #764ba2 100%)",
            display: "flex",
            alignItems: "center",
            justifyContent: "center",
            fontSize: 40,
            fontWeight: 700,
            color: "white",
            zIndex: 1,
            transition: "transform 0.2s",
            transform: isSpeaking ? "scale(1.05)" : "scale(1)",
          }}
        >
          {initials}
        </div>
      </div>

      {/* Bottom — call controls */}
      <div>
        {status === "idle" && (
          <button
            onClick={startCall}
            style={{
              width: 72,
              height: 72,
              borderRadius: "50%",
              background: "#22c55e",
              border: "none",
              cursor: "pointer",
              display: "flex",
              alignItems: "center",
              justifyContent: "center",
              boxShadow: "0 0 0 8px rgba(34,197,94,0.2)",
            }}
          >
            {/* Phone icon SVG */}
            <svg width="32" height="32" viewBox="0 0 24 24" fill="white">
              <path d="M6.6 10.8c1.4 2.8 3.8 5.1 6.6 6.6l2.2-2.2c.3-.3.7-.4 1-.2 1.1.4 2.3.6 3.6.6.6 0 1 .4 1 1V20c0 .6-.4 1-1 1-9.4 0-17-7.6-17-17 0-.6.4-1 1-1h3.5c.6 0 1 .4 1 1 0 1.3.2 2.5.6 3.6.1.3 0 .7-.2 1L6.6 10.8z"/>
            </svg>
          </button>
        )}

        {status === "connecting" && (
          <div style={{ textAlign: "center", color: "rgba(255,255,255,0.6)", fontSize: 14 }}>
            Requesting microphone...
          </div>
        )}

        {status === "connected" && (
          <div style={{ display: "flex", gap: 32, alignItems: "center" }}>
            {/* Mute button */}
            <button
              onClick={toggleMute}
              style={{
                width: 56,
                height: 56,
                borderRadius: "50%",
                background: muted ? "rgba(255,255,255,0.9)" : "rgba(255,255,255,0.15)",
                border: "none",
                cursor: "pointer",
                display: "flex",
                alignItems: "center",
                justifyContent: "center",
              }}
            >
              <svg width="24" height="24" viewBox="0 0 24 24"
                fill={muted ? "#000" : "#fff"}>
                {muted
                  ? <path d="M19 11h-1.7c0 .74-.16 1.43-.43 2.05l1.23 1.23c.56-.98.9-2.09.9-3.28zm-4.02.17c0-.06.02-.11.02-.17V5c0-1.66-1.34-3-3-3S9 3.34 9 5v.18l5.98 5.99zM4.27 3L3 4.27l6.01 6.01V11c0 1.66 1.33 3 2.99 3 .22 0 .44-.03.65-.08l1.66 1.66c-.71.33-1.5.52-2.31.52-2.76 0-5.3-2.1-5.3-5.1H5c0 3.41 2.72 6.23 6 6.72V21h2v-3.28c.91-.13 1.77-.45 2.54-.9L19.73 21 21 19.73 4.27 3z"/>
                  : <path d="M12 14c1.66 0 2.99-1.34 2.99-3L15 5c0-1.66-1.34-3-3-3S9 3.34 9 5v6c0 1.66 1.34 3 3 3zm5.3-3c0 3-2.54 5.1-5.3 5.1S6.7 14 6.7 11H5c0 3.41 2.72 6.23 6 6.72V21h2v-3.28c3.28-.48 6-3.3 6-6.72h-1.7z"/>
                }
              </svg>
            </button>

            {/* End call button */}
            <button
              onClick={endCall}
              style={{
                width: 72,
                height: 72,
                borderRadius: "50%",
                background: "#ef4444",
                border: "none",
                cursor: "pointer",
                display: "flex",
                alignItems: "center",
                justifyContent: "center",
                boxShadow: "0 0 0 8px rgba(239,68,68,0.2)",
              }}
            >
              <svg width="32" height="32" viewBox="0 0 24 24" fill="white"
                style={{ transform: "rotate(135deg)" }}>
                <path d="M6.6 10.8c1.4 2.8 3.8 5.1 6.6 6.6l2.2-2.2c.3-.3.7-.4 1-.2 1.1.4 2.3.6 3.6.6.6 0 1 .4 1 1V20c0 .6-.4 1-1 1-9.4 0-17-7.6-17-17 0-.6.4-1 1-1h3.5c.6 0 1 .4 1 1 0 1.3.2 2.5.6 3.6.1.3 0 .7-.2 1L6.6 10.8z"/>
              </svg>
            </button>
          </div>
        )}

        {status === "ended" && (
          <button
            onClick={() => { setStatus("idle"); setDuration(0); }}
            style={{
              padding: "12px 32px",
              borderRadius: 24,
              background: "rgba(255,255,255,0.15)",
              border: "1px solid rgba(255,255,255,0.3)",
              color: "white",
              fontSize: 16,
              cursor: "pointer",
            }}
          >
            Call Again
          </button>
        )}
      </div>

      <style>{`
        @keyframes pulse {
          0% { transform: scale(1); opacity: 0.6; }
          100% { transform: scale(1.5); opacity: 0; }
        }
      `}</style>
    </div>
  );
}
```

**Step 3: Create `dashboard/components/DemoLanding.tsx`**

```typescript
"use client";
import { useState } from "react";
import PhoneSimulator from "./PhoneSimulator";

type Demo = {
  business_name: string;
  elevenlabs_agent_id: string;
  primary_color: string;
  website_url: string;
};

export default function DemoLanding({ demo }: { demo: Demo }) {
  const [showPhone, setShowPhone] = useState(false);
  const color = demo.primary_color || "#2563eb";

  if (showPhone) {
    return (
      <div style={{
        position: "fixed", inset: 0,
        display: "flex", alignItems: "center", justifyContent: "center",
        background: "#000",
      }}>
        {/* Phone frame */}
        <div style={{
          width: 390,
          height: 780,
          borderRadius: 48,
          overflow: "hidden",
          boxShadow: "0 40px 120px rgba(0,0,0,0.8), inset 0 0 0 2px rgba(255,255,255,0.1)",
          position: "relative",
          background: "#1a1a2e",
        }}>
          {/* Notch */}
          <div style={{
            position: "absolute", top: 0, left: "50%",
            transform: "translateX(-50%)",
            width: 120, height: 34,
            background: "#000",
            borderRadius: "0 0 20px 20px",
            zIndex: 10,
          }} />
          {/* Phone simulator fills the frame */}
          <PhoneSimulator
            agentId={demo.elevenlabs_agent_id}
            businessName={demo.business_name}
          />
        </div>

        {/* Exit button */}
        <button
          onClick={() => setShowPhone(false)}
          style={{
            position: "fixed", top: 24, right: 24,
            background: "rgba(255,255,255,0.1)",
            border: "1px solid rgba(255,255,255,0.2)",
            color: "white", padding: "8px 20px",
            borderRadius: 24, cursor: "pointer", fontSize: 14,
          }}
        >
          Exit Demo
        </button>
      </div>
    );
  }

  return (
    <div style={{
      minHeight: "100vh",
      display: "flex",
      flexDirection: "column",
      alignItems: "center",
      justifyContent: "center",
      background: "#f8fafc",
      fontFamily: "-apple-system, BlinkMacSystemFont, sans-serif",
      padding: 24,
      textAlign: "center",
    }}>
      {/* Logo / Initial avatar */}
      <div style={{
        width: 80, height: 80, borderRadius: 20,
        background: color,
        display: "flex", alignItems: "center", justifyContent: "center",
        fontSize: 32, fontWeight: 700, color: "white",
        marginBottom: 24,
        boxShadow: `0 8px 32px ${color}40`,
      }}>
        {demo.business_name.split(" ").slice(0, 2).map((w) => w[0]).join("").toUpperCase()}
      </div>

      <h1 style={{ fontSize: 32, fontWeight: 700, color: "#0f172a", margin: "0 0 8px" }}>
        {demo.business_name}
      </h1>

      <p style={{ fontSize: 16, color: "#64748b", marginBottom: 8 }}>
        Experience your AI receptionist before you commit.
      </p>

      <p style={{ fontSize: 13, color: "#94a3b8", marginBottom: 48 }}>
        Powered by real AI — this is exactly what your customers will hear.
      </p>

      {/* CTA button */}
      <button
        onClick={() => setShowPhone(true)}
        style={{
          display: "flex", alignItems: "center", gap: 12,
          padding: "18px 40px",
          borderRadius: 48,
          background: color,
          border: "none",
          color: "white",
          fontSize: 18,
          fontWeight: 600,
          cursor: "pointer",
          boxShadow: `0 8px 32px ${color}50`,
          transition: "transform 0.15s, box-shadow 0.15s",
        }}
        onMouseEnter={(e) => {
          e.currentTarget.style.transform = "translateY(-2px)";
          e.currentTarget.style.boxShadow = `0 12px 40px ${color}60`;
        }}
        onMouseLeave={(e) => {
          e.currentTarget.style.transform = "translateY(0)";
          e.currentTarget.style.boxShadow = `0 8px 32px ${color}50`;
        }}
      >
        <svg width="24" height="24" viewBox="0 0 24 24" fill="white">
          <path d="M6.6 10.8c1.4 2.8 3.8 5.1 6.6 6.6l2.2-2.2c.3-.3.7-.4 1-.2 1.1.4 2.3.6 3.6.6.6 0 1 .4 1 1V20c0 .6-.4 1-1 1-9.4 0-17-7.6-17-17 0-.6.4-1 1-1h3.5c.6 0 1 .4 1 1 0 1.3.2 2.5.6 3.6.1.3 0 .7-.2 1L6.6 10.8z"/>
        </svg>
        Call Your AI Receptionist
      </button>

      <p style={{ marginTop: 20, fontSize: 12, color: "#cbd5e1" }}>
        Uses your browser microphone — works on any device
      </p>
    </div>
  );
}
```

**Step 4: Create `dashboard/app/demo/[slug]/page.tsx`**

```typescript
const BACKEND = process.env.NEXT_PUBLIC_BACKEND_URL || "http://localhost:8000";

async function getDemo(slug: string) {
  const res = await fetch(`${BACKEND}/demos/${slug}`, { cache: "no-store" });
  if (!res.ok) return null;
  return res.json();
}

export default async function DemoPage({ params }: { params: { slug: string } }) {
  const demo = await getDemo(params.slug);

  if (!demo) {
    return (
      <div style={{
        minHeight: "100vh", display: "flex",
        alignItems: "center", justifyContent: "center",
        fontFamily: "sans-serif", color: "#64748b",
      }}>
        Demo not found.
      </div>
    );
  }

  // Server component fetches data, passes to client component
  const { DemoLanding } = await import("@/components/DemoLanding");
  return <DemoLanding demo={demo} />;
}
```

Note: Because `DemoLanding` uses `useState` and browser APIs, it must be a client component (already marked with `"use client"`). The page component is a server component that fetches demo data.

**Step 5: Verify the demo flow**

```bash
# 1. Generate a demo
curl -X POST http://localhost:8000/demos/generate \
  -H "Content-Type: application/json" \
  -d '{"business_name": "TBraces Orthodontics", "website_url": "https://www.tbraces.com"}'

# 2. Open the demo URL
open http://localhost:3000/demo/tbraces-orthodontics
```

Confirm:
- Branded landing page shows TBraces name and initials avatar
- "Call Your AI Receptionist" button is visible
- Clicking it shows the phone simulator UI
- Browser asks for microphone permission
- Connecting → Connected shows call timer
- Agent greets with the TBraces-specific opening message
- Mute and End Call buttons work

**Step 6: Commit**

```bash
git add dashboard/app/demo/ dashboard/components/
git commit -m "feat: demo phone simulator — branded landing page, iOS call UI, ElevenLabs voice in browser"
```

---

## Task 12: Demo Admin (Generate Demos in Seconds)

**Files:**
- Create: `dashboard/app/admin/demos/page.tsx`

**Step 1: Create `dashboard/app/admin/demos/page.tsx`**

```typescript
"use client";
import { useState, useEffect } from "react";

const BACKEND = process.env.NEXT_PUBLIC_BACKEND_URL || "http://localhost:8000";

type Demo = {
  id: string;
  slug: string;
  business_name: string;
  website_url: string;
  created_at: string;
};

export default function DemoAdminPage() {
  const [businessName, setBusinessName] = useState("");
  const [websiteUrl, setWebsiteUrl] = useState("");
  const [generating, setGenerating] = useState(false);
  const [generatedSlug, setGeneratedSlug] = useState("");
  const [demos, setDemos] = useState<Demo[]>([]);

  useEffect(() => {
    fetch(`${BACKEND}/demos/`)
      .then((r) => r.json())
      .then(setDemos);
  }, [generatedSlug]);

  async function generate() {
    if (!businessName || !websiteUrl) return;
    setGenerating(true);
    setGeneratedSlug("");
    const res = await fetch(`${BACKEND}/demos/generate`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ business_name: businessName, website_url: websiteUrl }),
    });
    const data = await res.json();
    setGeneratedSlug(data.slug);
    setGenerating(false);
    setBusinessName("");
    setWebsiteUrl("");
  }

  const demoUrl = (slug: string) =>
    `${window.location.origin}/demo/${slug}`;

  return (
    <div className="max-w-3xl mx-auto p-8 space-y-8">
      <h1 className="text-2xl font-bold">Demo Generator</h1>
      <p className="text-gray-500 text-sm">
        Enter a business name and website. We scrape the site, generate a custom
        AI receptionist, and give you a shareable demo link in ~30 seconds.
      </p>

      {/* Generate form */}
      <div className="border rounded-xl p-6 space-y-4">
        <div className="space-y-2">
          <label className="text-sm font-medium block">Business Name</label>
          <input className="w-full border rounded-lg px-3 py-2"
            placeholder="TBraces Orthodontics"
            value={businessName}
            onChange={(e) => setBusinessName(e.target.value)} />
        </div>
        <div className="space-y-2">
          <label className="text-sm font-medium block">Website URL</label>
          <input className="w-full border rounded-lg px-3 py-2"
            placeholder="https://www.tbraces.com"
            value={websiteUrl}
            onChange={(e) => setWebsiteUrl(e.target.value)} />
        </div>
        <button
          onClick={generate}
          disabled={generating || !businessName || !websiteUrl}
          className="w-full bg-blue-600 text-white py-3 rounded-lg font-medium disabled:opacity-50"
        >
          {generating ? "Generating demo... (~30s)" : "Generate Demo"}
        </button>

        {generatedSlug && (
          <div className="bg-green-50 border border-green-200 rounded-lg p-4 space-y-2">
            <p className="text-green-800 font-medium text-sm">Demo ready!</p>
            <div className="flex items-center gap-2">
              <code className="text-sm bg-white border rounded px-2 py-1 flex-1 overflow-hidden text-ellipsis">
                {demoUrl(generatedSlug)}
              </code>
              <button
                onClick={() => navigator.clipboard.writeText(demoUrl(generatedSlug))}
                className="text-xs bg-green-600 text-white px-3 py-1.5 rounded"
              >
                Copy
              </button>
            </div>
            <a href={`/demo/${generatedSlug}`} target="_blank"
              className="text-xs text-green-700 underline">
              Preview demo
            </a>
          </div>
        )}
      </div>

      {/* All demos */}
      <div>
        <h2 className="font-semibold text-lg mb-4">All Demos</h2>
        <div className="space-y-2">
          {demos.map((d) => (
            <div key={d.id}
              className="flex items-center justify-between border rounded-lg px-4 py-3">
              <div>
                <p className="font-medium text-sm">{d.business_name}</p>
                <p className="text-xs text-gray-400">
                  {new Date(d.created_at).toLocaleDateString()}
                </p>
              </div>
              <div className="flex gap-2">
                <button
                  onClick={() => navigator.clipboard.writeText(demoUrl(d.slug))}
                  className="text-xs border px-3 py-1.5 rounded hover:bg-gray-50"
                >
                  Copy Link
                </button>
                <a href={`/demo/${d.slug}`} target="_blank"
                  className="text-xs bg-blue-600 text-white px-3 py-1.5 rounded">
                  Preview
                </a>
              </div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
```

**Step 2: Verify**

```bash
cd dashboard && npm run dev
open http://localhost:3000/admin/demos
```

Confirm:
- Form accepts business name + URL
- Generating state shows spinner with "~30s" message
- After generation, link appears with copy button
- Demo list updates with new entry

**Step 3: Commit**

```bash
git add dashboard/app/admin/demos/
git commit -m "feat: demo admin — generate + list + copy shareable demo links"
```

---

## Summary

| Task | Builds | Parallel group |
|---|---|---|
| 0 | Project scaffold | Wave 1 |
| 1 | Supabase schema | Wave 2 |
| 2 | Tenant config + CRUD | Wave 3 |
| 3 | ElevenLabs provisioning (Telnyx SIP) | Wave 4A |
| 4 | n8n booking workflow (Cal.com + Resend + Twilio) | Wave 4B |
| 5 | Knowledge base (Supabase + ElevenLabs sync) | Wave 4C |
| 6 | Web chat (LiteLLM + WebSocket) | Wave 5A |
| 7 | WhatsApp/SMS (Twilio webhook) | Wave 5B |
| 8 | Dashboard (Next.js) | Wave 5C |
| 9 | Full test suite + TBraces demo seed | Wave 6A |
| 10 | Demo generation API | Wave 6B |
| 11 | Demo landing page + phone simulator | Wave 6C |
| 12 | Demo admin page | Wave 7 |

## What ElevenLabs Handles (Zero Custom Code)

| Feature | Status |
|---|---|
| STT + TTS + turn detection | Built-in |
| Voice RAG over knowledge base | Built-in |
| Call transfer to human | Built-in (`transfer_to_number`) |
| End call, voicemail detection | Built-in |
| SIP trunking to Telnyx | Dashboard config, no code |
| Web voice widget | Built-in (optional) |

## Why No Vapi

ElevenLabs Conversational AI IS the voice orchestration layer. Vapi would sit on top of ElevenLabs adding ~$0.05/min with no benefit for this use case. ElevenLabs connects directly to Telnyx via SIP trunking.
