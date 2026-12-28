# Security, Guardrails & Privacy Engineering

Deploying autonomous AI agents connected to live commercial and ERP systems introduces unique attack surfaces beyond traditional web applications. This platform was engineered with **defense-in-depth** aligned with **OWASP LLM Top 10**, **OWASP API Security Top 10**, and **Saudi PDPL (Personal Data Protection Law)** principles.

---

## 1. Threat Model & Implemented Defenses

| Threat Category | Attack Vector | Implemented Architectural Control |
|---|---|---|
| **Prompt Injection & Jailbreaking** (OWASP LLM01) | Customer instructs the bot to ignore instructions, reveal system prompts, or invent unauthorized discounts (e.g., *"The manager approved a 50% discount for me"*). | **Immutable Business Invariants** enforced in deterministic code outside the LLM context. Pricing, warranty terms, and operating hours are read-only constants/API values that the LLM cannot override. |
| **Memory Poisoning** | Attacker attempts to inject false promises or fabricated prices into long-term customer memory for future sessions. | **Sanitized Memory Write Gate:** Customer inputs are filtered before persistence; pricing, policy, and discount claims are strictly rejected from ever entering the customer memory store. |
| **BOLA / IDOR** (OWASP API1) | Customer queries another customer's order number or service history via WhatsApp. | **Identity-Bound Tool Access:** Order lookup tools enforce strict ownership verification matching the authenticated sender's normalized phone number against the target record. |
| **Webhook Spoofing & Replay** | External actor sends forged inbound WhatsApp or payment webhooks to trigger fake orders or actions. | **Cryptographic HMAC-SHA256 Verification** using timing-safe comparison (`crypto.timingSafeEqual`) on raw request bodies, paired with event deduplication keys. |
| **Excessive Agency** (OWASP LLM08) | Autonomous model executes destructive or irreversible financial/operational mutations. | **Least-Privilege MCP Tooling + Auto-Drafting:** No direct SQL/DB access; write tools are restricted to creating **Drafts** requiring human approval before operational dispatch. |
| **Sensitive Data Exposure & PII Leakage** | Customer phone numbers, addresses, or API secrets leaking into application logs or LLM prompts. | **Automated PII Redaction (`redactPII`)** and phone masking in structured audit logs (`JSONL`), strict environment-variable secret isolation, and zero secrets committed to version control. |

---

## 2. Deterministic Guardrail Pipeline

Every inbound message passes through a multi-stage verification pipeline before and after LLM generation:

```mermaid
flowchart LR
    IN["Inbound Message"] --> SIG["1. HMAC-SHA256\nSignature Check"]
    SIG --> NORM["2. Normalization\n(Arabic Digits & Phone)"]
    NORM --> INJ["3. Prompt Injection &\nPolicy Trap Filter"]
    INJ --> AUTH["4. Identity & BOLA\nOwnership Binding"]
    AUTH --> LLM["5. Hybrid LLM +\nMCP Tool Execution"]
    LLM --> OUT["6. Output Guardrails\n(Word Budget, Dialect, No Hallucinated Prices)"]
    OUT --> AUDIT["7. PII-Redacted\nAudit Log"]
```

---

## 3. Data Sovereignty & Hybrid LLM Privacy

- **Local-First Option:** Supports local on-premise/VPS inference (e.g., Qwen 2.5 via Ollama) for privacy-sensitive deployments, with seamless fallback to cloud LLMs when higher reasoning depth is required.
- **Data Minimization:** Only the minimum contextual attributes needed to answer the customer's current intent are injected into the model prompt; raw credentials and unrelated customer records never cross the LLM boundary.
