# Implementation Plan
## AutoLead Pro - National Motors

**Version:** 4.0  
**Date:** April 15, 2026  
**Approach:** Chatwoot + AI Captain (N8N external via iFrame)

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                      CHATWOOT (Base Platform)                       │
│  ┌───────────────┐  ┌──────────────┐  ┌─────────────────────┐      │
│  │   Inbox      │  │ AI Captain   │  │ Custom App         │      │
│  │ (All msgs)   │  │ (AI Agent)   │  │ (iFrame → N8N)     │      │
│  └───────────────┘  └──────────────┘  └─────────────────────┘      │
│        │                 │                    │                     │
│        │    Webhooks     │                    │                     │
│        └────────┬────────┴────────────────────┘                     │
│                 │                                                   │
└─────────────────┼───────────────────────────────────────────────────┘
                  │  HTTP Requests
                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│              EXTERNAL SERVICES                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐        │
│  │  SAP B1     │  │  Meta Ads   │  │  External N8N    │        │
│  │ Service Layer│  │  Graph API  │  │ (Any instance)   │        │
│  └──────────────┘  └──────────────┘  └──────────────────┘        │
└─────────────────────────────────────────────────────────────────────┘
```

---

## What Each Component Does

### Chatwoot (Base Platform)

| Feature | What It Does |
|---------|--------------|
| **Inbox** | All customer conversations |
| **Contacts** | Customer profiles |
| **Teams** | User management |
| **Reports** | Basic lead reports |
| **AI Captain** | AI-powered responses (our AI!) |
| **Custom App** | iFrame for N8N management |

### AI Captain (Built into Chatwoot)

**We use Chatwoot's native AI instead of N8N for AI:**

| Feature | Description |
|---------|-------------|
| **Assistant** | Custom AI agent for auto-reply |
| **Editor** | AI helps improve agent responses |
| **Copilot** | AI suggestions while typing |

**Supported AI Providers:**
- OpenAI (GPT-4, GPT-5)
- Anthropic (Claude)
- Gemini
- Custom OpenAI-compatible endpoints

**Configuration:**
```bash
CAPTAIN_OPEN_AI_API_KEY=sk-xxx
CAPTAIN_OPEN_AI_ENDPOINT=https://api.openai.com/v1
```

### Chatwoot AI Captain Setup

#### 1. Enable AI Captain

In Chatwoot Settings → Applications → OpenAI:
- Add API Key
- Configure model (GPT-4.1 Mini, GPT-5, Claude, etc.)
- Set credit limits

#### 2. Configure Assistant

Create custom AI assistant with:
- System prompt: "You are a car dealership sales assistant..."
- Knowledge base: Vehicle info, pricing, FAQs
- Automation rules: When to auto-reply

#### 3. Features We Use

| Feature | Our Use |
|---------|----------|
| Auto-reply | AI responds to customer messages |
| Suggested replies | AI suggests 3 responses |
| Summarize | AI summarizes long conversations |
| Resolve/Open | AI decides if conversation is resolved |

### N8N (External - Connected via iFrame)

We connect to an external N8N instance via Chatwoot Custom App (iFrame):

| Workflow | Purpose |
|----------|---------|
| **SAP Sync** | HTTP login to SAP, create BP, create Opportunity |
| **Meta Events** | Send lead/conversion events to Meta |
| **HTTP Requests** | Any custom HTTP integrations |

**iFrame Configuration:**
```javascript
{
  name: "N8N Manager",
  url: "https://n8n.yourdomain.com",
  type: "iframe"
}
```

---

## N8N Workflows (External)

### Workflow 1: SAP Sync

```
Trigger: Chatwoot webhook (hot lead)
     │
     ▼
HTTP Request: Login to SAP
     │
     ▼
HTTP Request: Create Business Partner
     │
     ▼
HTTP Request: Create Opportunity
     │
     ▼
Update Chatwoot with SAP IDs
```

**HTTP Request Types Used:**
- POST (login, create)
- GET (search)
- PATCH (update)
- Headers (auth, session)
- JSON body

### Workflow 2: Meta Events

```
Trigger: Lead created/qualified
     │
     ▼
Get campaign attribution
     │
     ▼
HTTP POST to Meta Graph API
     │
     ▼
Log event
```

---

## Chatwoot Source

We clone and customize Chatwoot from source:

**Repository:** https://github.com/EngAbo3lia/chatwoot

**Directory Structure:**
```
chatwoot/           # Cloned from GitHub
├── web/            # Frontend (React)
├── api/             # Backend (Ruby on Rails)
├── enterprise/      # Enterprise features
└── scripts/         # Setup scripts
```

**Mobile App (Nice to have):**
- Repository: https://github.com/chatwoot/chatwoot-mobile-app
- Platform: iOS + Android
- Features: Push notifications, native inbox

---

## Chatwoot Channels

## Mobile App

**Chatwoot Mobile App** - For on-the-go lead management:

- **Repository**: https://github.com/chatwoot/chatwoot-mobile-app
- **Platform**: iOS + Android
- **Features**:
  - Real-time push notifications
  - Native inbox experience
  - View + reply to conversations
  - Works with self-hosted Chatwoot

---

## Docker Deployment

We build a Chatwoot custom app with iFrame:

```javascript
// Custom app configuration
{
  name: "N8N Manager",
  icon: "workflow",
  url: "https://n8n.yourdomain.com",
  type: "iframe",
  height: "full",
  scopes: ["conversation.read", "conversation.write"]
}
```

This embeds N8N directly inside Chatwoot sidebar!

---

## 4-Week Timeline

### Week 1: Setup
- [ ] Deploy Chatwoot
- [ ] Configure WhatsApp channel
- [ ] Configure Facebook channel
- [ ] Configure Instagram channel
- [ ] Deploy N8N

### Week 2: AI Captain
- [ ] Configure AI Captain API keys
- [ ] Create automotive sales assistant
- [ ] Set up auto-reply rules
- [ ] Test AI responses

### Week 3: SAP + Meta
- [ ] Build SAP sync workflow (N8N)
- [ ] Build Meta events workflow (N8N)
- [ ] Test HTTP requests to SAP
- [ ] Test Meta API calls

### Week 4: Dashboard + Custom App
- [ ] Build custom dashboard
- [ ] Create N8N manager custom app (iFrame)
- [ ] Deploy + test
- [ ] Training

---

## Cost Breakdown

| Item | Setup | Monthly |
|------|-------|---------|
| Chatwoot (self-hosted) | $500 | $50 |
| N8N (self-hosted) | $300 | $30 |
| AI Captain (OpenAI) | - | $100-200 |
| Custom dashboard | $1,500 | $50 |
| Server | $200 | $200 |
| Support | - | $200 |
| **Total** | **$2,500** | **$630** |

---

## Environment Variables

```bash
# Chatwoot
CHATWOOT_API_URL=http://chatwoot:3000
CHATWOOT_API_KEY=xxx
CHATWOOT_ACCOUNT_ID=1

# AI Captain
CAPTAIN_OPEN_AI_API_KEY=sk-xxx
CAPTAIN_OPEN_AI_ENDPOINT=https://api.openai.com/v1

# Facebook/Instagram
FB_APP_ID=xxx
FB_APP_SECRET=xxx
FB_VERIFY_TOKEN=xxx
IG_APP_ID=xxx
IG_APP_SECRET=xxx
IG_VERIFY_TOKEN=xxx

# N8N
N8N_BASE_URL=http://n8n:5678
N8N_API_KEY=xxx

# SAP
SAP_SERVICE_LAYER_URL=https://sap:50000/b1s/v1
SAP_COMPANY_DB=NATIONAL_MOTORS

# Meta
META_GRAPH_API_URL=https://graph.facebook.com/v19.0
META_ACCESS_TOKEN=xxx
META_PIXEL_ID=xxx
```

---

## Success Metrics

| Metric | Target |
|--------|--------|
| AI response time | < 30 seconds |
| SAP sync success | 99% |
| Channel uptime | 99.5% |
| Hot lead identified | > 15% |

---

*Last Updated: April 15, 2026*