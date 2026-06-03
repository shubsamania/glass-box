# Glass Box: Deterministic AI Workflow Engine

🔗 **[Live Demo](your-streamlit-link)** | 💼 **[LinkedIn](your-linkedin-link)** | 👤 Built by Shubham Gautam

Glass Box is a transparent AI workflow engine that combines LLM-based extraction, enterprise data grounding, policy evaluation, schema validation, and human-in-the-loop escalation to safely automate operational decisions. Unlike black-box AI agents, Glass Box separates extraction, grounding, decisioning, and execution into independently auditable stages.

---

## Why I Built This

Many AI workflows allow LLMs to directly make business decisions and execute actions. While powerful, this introduces challenges around:

- Hallucinations
- Compliance
- Auditability
- Reliability
- Human oversight

Glass Box explores a different pattern: using AI for interpretation while keeping business logic deterministic and observable.

---

## Architecture

```
Unstructured Input
       ↓
LLM Extraction (Mistral)
       ↓
Tool Calling
       ↓
BigQuery Grounding
       ↓
Policy Evaluation
       ↓
Pydantic Validation
       ↓
Action / Human Escalation
```

---

## Current Demo

The current implementation demonstrates a **Customer Support Workflow**:

- **Workflow Traceability** — Every workflow step is exposed through a glass-box execution trace, allowing reviewers to inspect extraction, grounding, policy evaluation, validation, and final actions.
- Email extraction from unstructured requests
- Enterprise data grounding via BigQuery
- Policy-based decisioning and tool calling
- Pydantic schema validation
- Human escalation paths and controlled action execution

---

## Technology Stack

| Layer | Technologies |
|-------|-------------|
| AI | Mistral, Tool Calling, Structured Outputs |
| Data | BigQuery, dbt, SQL, Python |
| Application | Streamlit, Pydantic |

---

## Product Concepts

- Grounding
- Guardrails
- Human-in-the-Loop
- Deterministic Decisioning
- Workflow Automation
- Observability

---

## Glass Box Principles

**Ground Before Deciding** — The model should not make decisions using only the user message. Relevant operational context is retrieved before any decision is made.

**Separate Reasoning From Policy** — Business rules remain deterministic and editable outside the model.

**Validate Every Action** — All tool calls pass through schema validation before execution.

**Escalate Uncertainty** — When confidence or policy conditions require it, workflows route to human review instead of forcing automation.

---

## Current Guardrails

- **dbt-governed data layer** — operational data flows through a semantic model before the AI queries it
- Structured tool calling
- Pydantic schema validation
- Deterministic policy enforcement
- Human escalation paths
- Grounded decision making

---

## Evaluation Scenarios

| Scenario | Description | Outcome |
|----------|-------------|---------|
| Happy Path | Valid request from an eligible user | Instant refund processed |
| Fraud Attempt | Policy violation — user claims VIP but has fraud flags | Denied |
| Missing Information | No email found in unstructured ticket | Escalated to human review |

---

## Potential Applications

The underlying architecture is designed to support:

- **Merchant Onboarding** — Application review, risk checks, approval routing
- **Compliance Reviews** — Policy validation, exception handling, human escalation
- **Procurement Operations** — Supplier requests, approval workflows, policy enforcement
- **Payment Operations** — Dispute handling, transaction reviews, risk-based routing
- **Property Management** — Tenant requests, maintenance triage, contract queries
- **HR & Payroll Operations** — Contractor onboarding, country-specific compliance checks, exception routing

---

## Product Roadmap

**V1 — Glass Box MVP** *(current)*
Workflow Engine, Policy Sandbox, Tool Calling, Grounding, Validation Layer, Human Escalation

**V2** — Workflow Abstraction Layer, Multiple Workflow Templates, Configurable Policy Registry

**V3** — Event-Driven Architecture, Async Workflow Processing, Audit Logging

**V4** — Automated Evaluation Framework, Regression Testing, Hallucination Tracking, Escalation Analytics

**V5** — Enterprise Workflow Platform, Workflow Registry, Observability Dashboard, Governance Controls

---

## Key Learnings

Building Glass Box reinforced several principles for AI product development:

- LLMs are strongest at extraction and interpretation
- Critical business decisions benefit from deterministic policy layers
- Tool calling expands what AI systems can do but increases the need for guardrails
- Human escalation remains a core part of reliable AI workflows
- Transparency and observability are essential for enterprise adoption

---

## About

**Built by Shubham Gautam**

Former Product Manager at OYO, HomeToGo, and Aumio. Currently exploring practical applications of AI workflow automation, decision systems, and enterprise AI products.

🔗 [LinkedIn](your-linkedin-link)
