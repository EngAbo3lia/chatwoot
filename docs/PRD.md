# Product Requirements Document
## AutoLead Pro - National Motors

**Version:** 3.0  
**Date:** April 15, 2026  
**Client:** National Motors

---

## Approach

| Platform | Role |
|----------|------|
| **Chatwoot** | Base: Inbox + AI Captain + Custom App (iFrame) |
| **N8N** | External: SAP Sync + Meta Events |
| **Channels** | WhatsApp + Facebook + Instagram |

---

## What Chatwoot AI Captain Does

| Feature | Description |
|---------|-------------|
| Auto-reply | AI responds to customers |
| Suggested replies | 3 AI suggestions per message |
| Summarize | AI summarizes long chats |
| Resolve/Open | AI decides conversation status |

**Supported Models:**
- GPT-4.1, GPT-5
- Claude
- Gemini
- Custom endpoints

---

## User Stories

### US1: AI Responds to Messages

> As a customer, I want AI to respond to my messages, so I get instant answers about vehicles.

**Acceptance Criteria:**
- [ ] AI Captain enabled
- [ ] Auto-reply on
- [ ] Response time < 30 seconds

### US2: Hot Leads Sync to SAP

> When a lead is Hot, it should sync to SAP Business One automatically.

**Acceptance Criteria:**
- [ ] N8N workflow triggers on label
- [ ] BP created in SAP
- [ ] Opportunity created

### US3: View N8N in Chatwoot

> As admin, I want to manage N8N workflows inside Chatwoot, so I don't switch apps.

**Acceptance Criteria:**
- [ ] Custom app with iFrame
- [ ] N8N visible in sidebar

---

## Functional Requirements

### FR1: AI Captain

| ID | Requirement |
|----|-------------|
| FR1.1 | Configure API keys |
| FR1.2 | Create sales assistant |
| FR1.3 | Set auto-reply rules |
| FR1.4 | Test responses |

### FR2: Channels

| ID | Requirement |
|----|-------------|
| FR2.1 | WhatsApp channel connected |
| FR2.2 | Facebook channel connected |
| FR2.3 | Instagram channel connected |

### FR3: N8N SAP Sync

| ID | Requirement |
|----|-------------|
| FR3.1 | HTTP login to SAP |
| FR3.2 | Create Business Partner |
| FR3.3 | Create Opportunity |

### FR4: Custom App

| ID | Requirement |
|----|-------------|
| FR4.1 | iFrame embedded in Chatwoot |
| FR4.2 | N8N workflows visible |

---

## Out of Scope

- Building custom AI (use AI Captain)
- Multi-dealership support

---

*Last Updated: April 15, 2026*