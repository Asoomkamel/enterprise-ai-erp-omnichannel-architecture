# Enterprise AI Operations Platform — Autonomous Omnichannel Agent & ERP Automation

[![Architecture](https://img.shields.io/badge/Architecture-Event--Driven%20%2B%20MCP-0F172A?style=for-the-badge)](docs/ARCHITECTURE.md)
[![AI Engine](https://img.shields.io/badge/AI%20Agents-Autonomous%20%2B%20Hybrid%20LLM-2563EB?style=for-the-badge)](docs/ARCHITECTURE.md)
[![Security](https://img.shields.io/badge/Security-OWASP%20LLM%20Top%2010%20Hardened-059669?style=for-the-badge)](docs/SECURITY_AND_GUARDRAILS.md)
[![Benchmarks](https://img.shields.io/badge/Verified%20Scenarios-45%2F45%20Enterprise%20Suite-7C3AED?style=for-the-badge)](docs/BENCHMARKS_AND_EVALUATION.md)
[![Arabic](https://img.shields.io/badge/%D8%A7%D9%84%D9%86%D8%B3%D8%AE%D8%A9%20%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-Case%20Study-D97706?style=for-the-badge)](docs/ARABIC_CASE_STUDY.md)
[![Architect](https://img.shields.io/badge/Architect-Mutasim%20Makin%20Alkamil-0F172A?style=for-the-badge)](https://mutasim-s-murex.vercel.app/)

> **Portfolio Architecture Case Study — by [Eng. Mutasim Makin Alkamil (معتصم مكين الكامل)](https://mutasim-s-murex.vercel.app/)** — *This public repository documents the system architecture, AI agent engineering, security hardening, and operational benchmarks of a production-grade omnichannel AI & ERP automation platform built for a high-volume field-service and e-commerce enterprise in the GCC region. All proprietary source code, client identifiers, credentials, and operational data are strictly excluded.*

---

## Executive Summary

Traditional ERP and e-commerce systems are **passive systems of record**: they wait for human staff to manually answer WhatsApp inquiries, copy-paste orders, chase overdue maintenance reminders, and follow up on missed calls.

This project transformed an existing multi-system stack (**Field-Service ERP + E-Commerce Storefront + Omnichannel WhatsApp/Voice Cloud Platform**) into an **Autonomous AI Operations Layer** that:

- **Understands & Speaks Naturally** in native regional Arabic dialects and English 24/7 via a **Hybrid LLM Architecture** (sub-50ms deterministic routing + Cloud LLM + Local LLM fallback).
- **Recognizes Every Returning Customer** from live ERP/Store records and maintains **Lifelong Persistent Customer Memory** across sessions (name, city/district, installed equipment, service history, and communication preferences).
- **Executes Real Business Actions Safely** through a **Model Context Protocol (MCP) Server** with strict least-privilege tools—never granting the LLM direct database access.
- **Auto-Classifies & Auto-Drafts** incoming sales orders, field maintenance bookings, and escalations directly into the ERP as **Drafts (Human-in-the-Loop)** ready for 1-click staff approval.
- **Drives Recurring Revenue Automatically** via a **Closed-Loop 3-Month Maintenance Reminder Engine** that tracks delivery, read receipts, customer replies, bookings, and staff stop-overrides.
- **Closes the Marketing & Voice Loops** with **Social-to-WhatsApp Ad Attribution**, **In-Chat Visual Catalog & Carousel Experiences**, and **Voice Webhook Intelligence** (Missed-Call Rescue + Call-to-Chat Unified Memory).

---

## High-Level System Architecture

```mermaid
flowchart TD
    subgraph Channels ["Customer Channels"]
        WA["WhatsApp Business Cloud"]
        VOICE["Cloud Telephony & Voice Calls"]
        ADS["Social Media Campaigns (UTM / Deep Links)"]
    end

    subgraph Edge ["Integration & Event Gateway"]
        GW["Omnichannel Webhook Gateway\n(HMAC-SHA256 + Idempotency + Rate Limiter)"]
        QUEUE["Async Event Queue\n(Non-Blocking 200 OK < 100ms)"]
    end

    subgraph AI_Core ["Autonomous AI Intelligence Core"]
        AGENT["Autonomous Agent Engine\n(Hybrid Cloud + Local LLM + Dialect Engine)"]
        MEM[("Lifelong Customer Memory\n(Anti-Poisoning Guarded)")]
        GUARD["Immutable Business Invariants\n(OWASP LLM Top 10 Shield)"]
        MCP["Business MCP Server\n(Narrow Least-Privilege Tools)"]
    end

    subgraph Core_Systems ["Authoritative Systems of Record"]
        ERP["Field-Service ERP (.NET / PostgreSQL)\nOrders, Technicians, Maintenance, Complaints"]
        STORE["E-Commerce Platform (Laravel / Nuxt)\nLive Catalog, Pricing, Checkout, Invoices"]
        INBOX["Shared Team Inbox\nHuman Handoff + Auto-Tags + Whisper Notes"]
    end

    ADS -->|Attributed Entry| WA
    WA <-->|Messages & Templates| GW
    VOICE -->|Call Completed & Transcript Webhook| GW
    GW -->|Verified Events| QUEUE
    QUEUE --> AGENT

    AGENT <--> MEM
    AGENT --- GUARD
    AGENT <-->|Tool Calling| MCP

    MCP <-->|Drafts, Status, Follow-ups| ERP
    MCP <-->|Live Catalog, Prices, Orders| STORE
    AGENT -->|Escalation + Summary + Tags| INBOX
    ERP -->|State Transitions & 3-Month Triggers| QUEUE
    QUEUE -->|Approved HSM Utility Templates| GW
```

---

## Core Engineering Achievements

| Domain | Capability Built | Engineering Highlights |
|---|---|---|
| **1. Autonomous WhatsApp AI Agent** | 24/7 conversational sales, technical consultation, and support | Finite State Machine + Hybrid LLM Routing (`Rule Engine` → `Cloud LLM` → `Local LLM`), strict word-budgeting, and authentic regional Arabic dialect adaptation. |
| **2. Lifelong Customer Memory** | Instant customer recognition & cross-session recall | Resolves customer identity against authoritative ERP/Store records; retains equipment, location, and preferences across sessions with anti-poisoning validation. |
| **3. ERP Auto-Drafting (HITL)** | Automatic classification of orders, visits & complaints into ERP Drafts | Extracts structured entities (city, district, device, preferred time window, urgency) and creates reviewable Drafts with confidence scoring for 1-click receptionist approval. |
| **4. Closed-Loop Reminder Engine** | Automated 3-month maintenance reminders & outcome tracking | Tracks every outbound template via unique `conversationEventId` (`Sent → Delivered → Read → Replied/Booked`), halts sequences immediately upon reply or staff override, and prevents duplicates. |
| **5. In-Chat Catalog & Attribution** | Visual product browsing in WhatsApp + Social ad source tracking | Live store catalog synchronization, dynamic product image cards & swipeable Carousels, plus UTM/deep-link campaign attribution for leads entering via WhatsApp. |
| **6. Lifecycle & Voice Automation** | Order confirmations, field updates, CSAT & Missed-Call Rescue | Non-blocking post-checkout WhatsApp Utility confirmations (zero duplicate guarantee), post-service CSAT surveys (auto-escalating negative feedback to complaint tickets), and instant WhatsApp outreach on missed voice calls. |
| **7. Enterprise Security Hardening** | Zero-trust boundaries around LLM & APIs | Immutable business invariants blocking price/discount prompt injection, BOLA/IDOR isolation on order queries, HMAC-SHA256 webhook verification, and automatic PII redaction in audit logs. |

---

## Architecture & Documentation Deep Dives

Explore the detailed engineering specifications included in this showcase:

- 📐 **[System Architecture & Sequence Flows (`docs/ARCHITECTURE.md`)](docs/ARCHITECTURE.md)** — Component boundaries, MCP tool contracts, inbound/outbound event pipelines, and human-in-the-loop handoff protocols.
- 🛡️ **[Security, Guardrails & Compliance (`docs/SECURITY_AND_GUARDRAILS.md`)](docs/SECURITY_AND_GUARDRAILS.md)** — Defense-in-depth against OWASP LLM Top 10, prompt injection, memory poisoning, BOLA/IDOR, and regional data protection (PDPL).
- 📊 **[Evaluation Methodology & Benchmarks (`docs/BENCHMARKS_AND_EVALUATION.md`)](docs/BENCHMARKS_AND_EVALUATION.md)** — 45-scenario enterprise test suite, adversarial cognitive traps, latency SLAs, and measurable business outcomes.
- 🇸🇦 **[دراسة الحالة الكاملة بالعربية (`docs/ARABIC_CASE_STUDY.md`)](docs/ARABIC_CASE_STUDY.md)** — ملخص تنفيذي وهندسي متكامل باللغة العربية لأصحاب الأعمال والمدراء التقنيين.

---

## Technology Stack

- **AI & Agent Orchestration:** Autonomous Agent Architecture, Model Context Protocol (MCP), Hybrid LLM Routing (Cloud Gemini / OpenRouter + Local Ollama/Qwen 2.5), Structured Prompt Guardrails.
- **Integration & Middleware:** Node.js (ESM), Event-Driven Webhook Gateways, OAuth 2.0 Client Credentials with Proactive Token Caching, HMAC-SHA256 Signature Verification, PM2 Process Management.
- **Connected Enterprise Systems:** .NET 10 / PostgreSQL (Field-Service ERP), Laravel / MySQL / Nuxt 3 / Vue 3 (E-Commerce & Admin Dashboard), WhatsApp Cloud API / Utility HSM Templates & Voice Webhooks.

---

## Related Enterprise Architecture Series (by Mutasim Makin Alkamil)

This case study is part of a unified 3-repository enterprise digital ecosystem architected by **Mutasim Makin Alkamil (معتصم مكين الكامل)** in Riyadh, Saudi Arabia:

| Repository | Architectural Scope | Core Stack |
| :--- | :--- | :--- |
| **[Enterprise AI & Omnichannel ERP Automation](https://github.com/Asoomkamel/enterprise-ai-erp-omnichannel-architecture)** *(This Repo)* | Autonomous WhatsApp/Voice AI Agent, MCP Server, Hybrid LLM & OWASP LLM Top 10 Guardrails | `MCP`, `Hybrid LLM`, `Node.js`, `WhatsApp Cloud API` |
| **[Field Service & Multi-Branch ERP](https://github.com/Asoomkamel/field-service-erp-)** | 4-App Enterprise ERP, 57-Phase Zero-Downtime Migrations & Offline-First Technician Mobile App | `.NET 10`, `PostgreSQL 18`, `React 18`, `React Native`, `SignalR` |
| **[Suhob E-Commerce Architecture](https://github.com/Asoomkamel/suhob-ecommerce-architecture)** | Headless Saudi E-Commerce, 6+ FinTech/BNPL Gateways, Performance Engineering & SEO/GEO | `Nuxt 3 SSR`, `Laravel 10`, `Vue 3`, `MySQL 8`, `Caddy` |
| **[Official Engineering Portfolio](https://mutasim-s-murex.vercel.app/)** | Complete Profile, Robotics (MARS/ROS 2), Drones, AI/RAG, Embedded Systems & Demo Videos | `Next.js`, `SEO/GEO`, `llms.txt` |

---

## Author & Portfolio Contact | المؤلف والتواصل

**Eng. Mutasim Makin Alkamil (المهندس معتصم مكين الكامل)** (`@Asoomkamel`) — *Computer & Control Engineer · AI Systems Architect, Enterprise ERP & Omnichannel Automation Specialist (Riyadh, Saudi Arabia)*  
Specializing in Autonomous AI Agents, Model Context Protocol (MCP), ERP/E-Commerce Integration, Omnichannel Automation, Technical SEO/GEO, and Application Security.

- **Official Portfolio:** [mutasim-s-murex.vercel.app](https://mutasim-s-murex.vercel.app/)
- **LinkedIn:** [linkedin.com/in/mutasim-al-kamil-40a299318](https://www.linkedin.com/in/mutasim-al-kamil-40a299318)
- **GitHub:** [github.com/Asoomkamel](https://github.com/Asoomkamel)
- **Email:** [mutasimalkamil@gmail.com](mailto:mutasimalkamil@gmail.com)
- **WhatsApp:** [+966 59 915 1905](https://wa.me/966599151905)

---

*Disclaimer: All diagrams, architectural patterns, and evaluation frameworks in this repository represent original engineering design and verification work. No proprietary code, client identities, or confidential data are disclosed.*
