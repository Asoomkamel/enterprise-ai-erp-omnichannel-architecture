# System Architecture & Integration Flows

This document details the engineering architecture, separation of concerns, and end-to-end event flows powering the **Enterprise AI Operations Platform**.

---

## 1. Architectural Principles

1. **Authoritative Source of Truth (Zero Parallel Databases):**
   - The AI layer and its memory **never** act as the source of truth for prices, inventory, order status, or technician schedules.
   - Live reads always query the authoritative **E-Commerce API** (catalog, active promotions, checkout status) and **ERP API** (field orders, technician availability, warranties, complaints).
2. **Model Context Protocol (MCP) Tool Isolation:**
   - All business capabilities are exposed as narrow, strictly typed MCP tools (`search_products`, `get_product_details`, `get_order_status`, `create_service_order_draft`, `create_complaint_ticket`, `get_due_followups`).
   - Every tool enforces input validation, phone normalization, BOLA/IDOR authorization checks, timeouts, and structured audit logging.
3. **Human-in-the-Loop (HITL) Auto-Drafting:**
   - High-impact operational actions (booking a technician, logging a formal complaint, issuing an order) are created as **ERP Drafts** accompanied by an AI confidence score and extracted entities—eliminating manual data entry while preserving 100% human operational control.
4. **Non-Blocking Webhook Architecture:**
   - Webhook endpoints verify cryptographic signatures and acknowledge `HTTP 200 OK` immediately (< 100ms), offloading LLM reasoning and downstream API calls to asynchronous workers to prevent gateway timeouts or automatic webhook suspension.

---

## 2. Inbound Customer Conversation & Auto-Drafting Flow

```mermaid
sequenceDiagram
    autonumber
    participant C as Customer (WhatsApp)
    participant G as Omnichannel Gateway
    participant A as AI Agent + Memory
    participant M as Business MCP Server
    participant E as Field-Service ERP
    participant S as Receptionist / Agent

    C->>G: Sends inquiry / service request (Arabic/English)
    G->>G: Verify HMAC-SHA256 & Deduplicate Event
    G-->>C: (Async 200 OK to Cloud Webhook)
    G->>A: Route normalized message + attribution metadata
    A->>A: Resolve Identity & Load Lifelong Customer Memory
    A->>A: Run Prompt-Injection & Immutable Policy Guardrails
    A->>M: Call narrow MCP tool (e.g., search_products / get_order_status)
    M-->>A: Return live verified data
    alt Customer requests installation, maintenance, or files complaint
        A->>M: create_service_order_draft / create_complaint_ticket
        M->>E: Persist Draft with extracted entities & confidence score
        E-->>S: Surface Draft in Receptionist Queue (1-Click Approve)
    end
    A->>G: Send concise dialect-aware reply / Product Card / Carousel
    G->>C: Deliver WhatsApp response
    alt Frustration, complex exception, or explicit human request
        A->>G: Assign conversation to Team/Agent + Inject Private AI Whisper Note
        G->>S: Seamless handoff with 3-bullet context summary
    end
```

---

## 3. Closed-Loop 3-Month Maintenance Reminder Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Eligible: 90 Days Post-Installation / Service
    Eligible --> Queued: Daily Scheduler Scans Authoritative ERP
    Queued --> Dispatched: Send Approved Utility HSM Template
    Dispatched --> Delivered: Webhook Status Update (conversationEventId)
    Delivered --> Read: Customer Opens Message
    Read --> Responded: Customer Replies / Taps Quick-Reply Button
    Responded --> Halted_Booked: AI Creates Maintenance Visit Draft in ERP
    Delivered --> Retry_Scheduled: No Reply (Max 3 Attempts / 3 Days)
    Retry_Scheduled --> Halted_By_Staff: Staff Override / Opt-Out Check Before Every Send
    Retry_Scheduled --> Dispatched: Next Attempt (Idempotent Key)
    Halted_Booked --> [*]
    Halted_By_Staff --> [*]
```

### Key Reliability Guarantees:
- **Pre-Send Re-Verification:** Before every retry attempt, the engine re-checks whether the customer has already replied, booked, or been muted by staff—targeting **0% unwanted follow-ups**.
- **Event Correlation (`conversationEventId`):** Outbound template calls return a unique event identifier mapped to the ERP reminder record, enabling accurate tracking of `Sent → Delivered → Read → Converted` outcomes.

---

## 4. Transactional Order Confirmation & Voice Intelligence

### A. Non-Blocking Store Order Confirmations
- **Trigger Conditions:** Fires **exclusively** on confirmed orders:
  1. Online payments (Cards, Apple Pay, BNPL providers) only upon verified `PAID` transition.
  2. Cash-on-Delivery (COD) immediately upon committed order creation.
- **Safety Controls:** Uses `afterResponse()` non-blocking execution, 7-day idempotency cache locks per `order_id` (preventing duplicate messages when webhooks and browser callbacks race), and `openConversation: false` to keep the human inbox uncluttered unless the customer replies.

### B. Voice Call Webhook Intelligence
- **Missed-Call Rescue:** Unanswered inbound calls trigger an immediate automated WhatsApp outreach offering instant assistance.
- **Unified Call-to-Chat Memory:** Completed call webhooks deliver AI summaries, speaker-diarized transcripts, and sentiment scores—automatically enriching the customer's persistent profile so subsequent WhatsApp interactions retain full awareness of prior phone calls.
