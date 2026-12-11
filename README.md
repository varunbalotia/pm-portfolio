# Varun — AI Native Product Manager

> **AI Product Manager | LLM evaluation, AI governance, public-sector deployment**

I build AI systems for high-stakes domains (education, compliance, public sector) with a focus on verifiable output, evaluation gates, and human-in-the-loop workflows. 
Recently, I shipped v2 of an AI answer evaluation engine at EaseMyPrep, cutting manual grading time from over a day to minutes while reducing hallucination across four failure modes by ~25%. 
Focused on building eval infrastructure, agentic workflows, and responsible AI deployment in regulated environments.

**The Strategy:** This repo (PRDs, case studies, evals) · **The Builds:** [Vibe-Coded AI Portfolio](https://github.com/varunbalotia/ai-builds-portfolio) · **Contact:** [Gmail](mailto:varunbalotia@gmail.com) · [LinkedIn](https://www.linkedin.com/in/varunbalotia/) · [GRC Engine](https://rniam.com/grc/)

---

## AI PM competencies — where to see each

| | Competency | Evidence |
|---|---|---|
| **Strategy** | AI product strategy | [Case study 04](case-studies/04-state-utility-ai-proposal.md) — 4 product lines · [Case study 01 §4](case-studies/01-ai-answer-evaluation.md) — v1 scope and what I cut |
| **Safety** | Guardrails & responsible AI | [GRC engine](https://rniam.com/grc/) — live: injection gate, bias audit, audit trail · [Case study 01 §6](case-studies/01-ai-answer-evaluation.md) — release gate |
| **Economics** | Cost, latency & model choice | [Metrics plan](metrics/answer-eval-metrics-plan.md) — cost per 1,000 evals, p95 latency · [Case study 01 §6](case-studies/01-ai-answer-evaluation.md) — confidence-based routing |
| **Quality** | Evals & quality metrics | [Case study 01 §6](case-studies/01-ai-answer-evaluation.md) — golden set, grader agreement · [Metrics plan](metrics/answer-eval-metrics-plan.md) — ship/iterate/kill rule |
| **Systems** | Agents & workflows | [Case study 03](case-studies/03-ai-agent-eval-product.md) — 5-stage pipeline, human-in-the-loop trace review |
| **Architecture** | RAG vs fine-tuning | [Case study 02](case-studies/02-regulatory-chatbot.md) — why RAG won for citation traceability |
| **Craft** | AI prototyping | [prototypes.md](prototypes.md) — production screenshots + live builds, each built from a written spec |
| **Craft** | Prompt & context design | [Case study 01 §6](case-studies/01-ai-answer-evaluation.md) — pre-generation injection gate, instruction hierarchy |
| **Foundations** | LLM fundamentals | [Case study 01 §6](case-studies/01-ai-answer-evaluation.md) — context window limits, JIT retrieval |

---

## Case studies

### 01. AI Answer Evaluation
*Flagship · LLM evaluation · release gates*

| | |
|---|---|
| **Problem** | Manual UPSC evaluation takes over a day, lacks a standard rubric, and produces inconsistent feedback. Apparent AI hallucination traced back to rubric misapplication (e.g., scoring a GS1 answer against a GS3 frame). |
| **What I did** | Shipped a paper-aware evaluation engine (OCR → JSON → 5-dimension scoring). Built a release gate with a defined error budget, confidence-based model routing, and a paper-metadata extractor to route to the correct rubric. |
| **Result** | Reduced hallucination across 4 failure modes by ~25% in v2; cut evaluation time from >1 day to ~15 minutes. |
| **Read** | [Case Study 01](case-studies/01-ai-answer-evaluation.md) · [PRD v2](prds/answer-eval-v2-prd.md) |

### 02. Regulatory Chatbot
*AI governance · regulated deployment*

| | |
|---|---|
| **Problem** | Compliance analysts require page-level citations across 16 regulatory documents. v1 generated citations from parametric memory, frequently misattributing page numbers and destroying trust. |
| **What I did** | Shipped v2 by converting documents to structured JSON with page-boundary metadata. Added intent-based structured retrieval and a verification step that resolves every citation against the JSON structure before displaying it. |
| **Result** | Achieved an ~80% hallucination reduction vs. v1 by replacing generated citations with verified, page-level citations. |
| **Read** | [Case Study 02](case-studies/02-regulatory-chatbot.md) · [PRD v2](prds/regulatory-chatbot-v2-prd.md) |

### 03. AI Agent Evaluation Product (GRC)
*Agentic AI · evaluation · GRC*

| | |
|---|---|
| **Problem** | GRC evaluation tools typically require structured JSON input, making them unusable for compliance teams who only have raw text and documents. |
| **What I did** | Shipped v2 to accept raw text, adding an extraction step to normalize input into JSON schema. Built PDF export for the scorecard and full audit trail so results can be filed and audited. |
| **Result** | Live at [rniam.com/grc](https://rniam.com/grc/) — a 5-stage pipeline with exportable audit trails. |
| **Read** | [Case Study 03](case-studies/03-ai-agent-eval-product.md) · [PRD v2](prds/agent-eval-v2-prd.md) |

### 04. State Utility AI Proposal
*Public sector · proposal → product*

| | |
|---|---|
| **Problem** | State utility planning departments lack real-time tariff intelligence, automated anomaly reporting, and regulatory efficiency. |
| **What I did** | Designed a 4-product AI governance and tariff intelligence architecture mapped to specific departmental workflows. |
| **Result** | Proposal and functional mockup designed for a multi-phase rollout targeting grid sustainability and AT&C loss reduction. Scope redacted. |
| **Read** | [Case Study 04](case-studies/04-state-utility-ai-proposal.md) |

---

## I prototype fast

Specs and evals are the hard part, but I also build the prototypes to test them. 
See my **[Vibe-Coded AI Builds Portfolio](https://github.com/varunbalotia/ai-builds-portfolio)** for the working Python/HTML tools, the AI prompts used, and the manual code fixes. 

Specific production screenshots and demos referenced in the case studies are linked in **[prototypes.md](prototypes.md)**.

---

## PM artifacts

**PRDs:**
- [Answer Evaluation v2](prds/answer-eval-v2-prd.md) — paper-aware rubric selection, confidence routing, release gates
- [Regulatory Chatbot v2](prds/regulatory-chatbot-v2-prd.md) — JSON parsing for citation verification
- [Agent Eval v2](prds/agent-eval-v2-prd.md) — raw text extraction, schema validation, PDF audit export

**Metrics:**
- [Answer Eval Metrics & Experiment Plan](metrics/answer-eval-metrics-plan.md) — north star, guardrails, A/B decision rule

---

**Contact:** [Gmail](mailto:varunbalotia@gmail.com) · [LinkedIn](https://www.linkedin.com/in/varunbalotia/) · [GitHub](https://github.com/varunbalotia) · [GRC Engine](https://rniam.com/grc/)
