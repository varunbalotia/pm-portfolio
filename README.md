# Varun — AI Product Manager

> **AI Product Manager | LLM evaluation, AI governance, public-sector deployment**

I build AI systems for high-stakes domains (education, compliance, public sector) with a focus on verifiable output, evaluation gates, and human-in-the-loop workflows. 
Shipped v2 of an AI answer evaluation engine at EaseMyPrep, cutting manual grading time from over a day to minutes while reducing hallucination by ~25%. 
Focused on building eval infrastructure, agentic workflows, and responsible AI deployment in regulated environments.

**Portfolio:** this repo · **Live AI builds:** [prototypes.md](prototypes.md) · **Contact:** ⟨varunbalotia@gmail.com⟩ · [LinkedIn](https://www.linkedin.com/in/varunbalotia/) · [rniam.com/grc](https://rniam.com/grc/)

---

## Case studies

### 01. AI Answer Evaluation
*Flagship · LLM evaluation · release gates*

| | |
|---|---|
| **Problem** | Manual UPSC evaluation takes over a day, lacks a standard rubric, and produces inconsistent feedback. Apparent AI hallucination traced back to rubric misapplication (e.g., scoring a GS1 answer against a GS3 frame). |
| **What I did** | Shipped a paper-aware evaluation engine (OCR → JSON → 5-dimension scoring). Built a release gate with a defined error budget and a paper-metadata extractor to route to the correct rubric. |
| **Result** | Reduced hallucination across 4 failure modes by ~25% in v2; cut evaluation time from >1 day to ~15 minutes. |
| **Read** | [01-ai-answer-evaluation.md](case-studies/01-ai-answer-evaluation.md) |

### 02. Regulatory Chatbot
*AI governance · regulated deployment*

| | |
|---|---|
| **Problem** | Compliance analysts require page-level citations across 16 regulatory documents. v1 generated citations from parametric memory, frequently misattributing page numbers and destroying trust. |
| **What I did** | Shipped v2 by converting documents to structured JSON with page-boundary metadata. Added a verification step that resolves every citation against the JSON structure before displaying it. |
| **Result** | Achieved an ~80% hallucination reduction vs. v1 by replacing generated citations with verified, page-level citations. |
| **Read** | [02-regulatory-chatbot.md](case-studies/02-regulatory-chatbot.md) |

### 03. AI Agent Evaluation Product (GRC)
*Agentic AI · evaluation · GRC*

| | |
|---|---|
| **Problem** | GRC evaluation tools typically require structured JSON input, making them unusable for compliance teams who only have raw text and documents. |
| **What I did** | Shipped v2 to accept raw text, adding an extraction step to normalize input into JSON schema. Built PDF export for the scorecard and full audit trail so results can be filed and audited. |
| **Result** | Live at [rniam.com/grc](https://rniam.com/grc/) — a 5-stage pipeline (security gate → semantic scan → 5 parallel evals → compliance → GRC score) with exportable audit trails. |
| **Read** | [03-ai-agent-eval-product.md](case-studies/03-ai-agent-eval-product.md) |

### 04. State Utility AI Proposal
*Public sector · proposal → product*

| | |
|---|---|
| **Problem** | State utility planning departments lack real-time tariff intelligence, automated anomaly reporting, and regulatory efficiency, relying on manual analysis and weeks-long briefing cycles. |
| **What I did** | Designed a 4-product AI governance and tariff intelligence architecture (Priority Grid, AI Governance, Tariff Intelligence, Regulatory AI Bot) mapped to specific departmental workflows. |
| **Result** | Proposal and functional mockup designed for a multi-phase rollout targeting grid sustainability and AT&C loss reduction. Scope redacted for confidentiality. |
| **Read** | [04-state-utility-ai-proposal.md](case-studies/04-state-utility-ai-proposal.md) |

---

## I prototype fast

Live production features and working prototypes, each built from a written spec and an evaluation plan — linked in **[prototypes.md](prototypes.md)**.

I move from problem → working prototype → user feedback in days, not weeks. Each case study above covers the problem evidence, the options I rejected, the eval design, and the metric I held myself to. The code is the cheap part; specs and evals are where the product risk actually lives.

---

## PM artifacts

**PRDs:**
- [Answer Evaluation v2](prds/answer-eval-v2-prd.md) — paper-aware rubric selection, release gates, rollout phases
- [Regulatory Chatbot v2](prds/regulatory-chatbot-v2-prd.md) — JSON parsing for citation verification
- [Agent Eval v2](prds/agent-eval-v2-prd.md) — raw text extraction, schema validation, PDF audit export

**Metrics:**
- [Answer Eval Metrics & Experiment Plan](metrics/answer-eval-metrics-plan.md) — north star, guardrails, A/B decision rule

---

**Contact:** ⟨varunbalotia@gmail.com⟩ · [LinkedIn](https://www.linkedin.com/in/varunbalotia/) · [GitHub](https://github.com/varunbalotia) · [rniam.com/grc](https://rniam.com/grc/)
