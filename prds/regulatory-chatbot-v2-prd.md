# PRD: Regulatory Chatbot v2

**Status:** Shipped — v2 is live.
**Context:** [Case study 02](../case-studies/02-regulatory-chatbot.md) covers the problem, users, and v1 results. This is the PRD that drove the v2 build.

---

## Problem

v1 returned answers with page-level citations, but the documents were not structurally
parsed. The model generated page references from context rather than verifying them against
document structure — so citations looked correct while frequently pointing at the wrong page.
In a compliance product, a wrong citation is worse than a wrong answer: the citation *is*
the verification mechanism, and a broken one destroys trust in every answer that follows.

**v2 hypothesis:** parse each document into structured JSON with page boundaries preserved
as metadata, and resolve every citation against that structure before showing it. If
citations are verified rather than generated, hallucination drops.

## Users

Compliance and regulatory analysts working across 16 regulatory documents. Their job is to
find the right clause, cite it correctly, and defend the citation to a reviewer. The chatbot
is a retrieval aid, not a decision-maker — the analyst still verifies.

## Requirements

1. **Document-to-JSON conversion** — each of the 16 documents parsed into structured JSON,
   with page boundaries preserved as metadata on every chunk.
2. **Chunking with page metadata** — every retrieved chunk carries its source document,
   page number, and character offsets. No chunk is retrievable without that metadata.
3. **RAG retrieval over JSON chunks** — retrieval runs against structured chunks, not raw
   document text.
4. **Citation verification** — every generated citation is resolved against the structured
   page content before being displayed. An unresolvable citation is not shown.
5. **Page-level citation panel** — the user sees the document name, page number, and the
   quoted source text alongside every answer.
6. **Confidence badge** — High / Medium / Low, driven by whether the citation was verified
   against structure or inferred.
7. **Scope disclosure** — the UI states how many documents are indexed ("N of 16 documents
   indexed") so the user knows the retrieval boundary.

## Eval criteria

Release gate v2 had to clear before shipping:

- **Citation error rate** below ⟨threshold⟩ on the ⟨N⟩-query test set (v1 baseline: citations
  frequently misattributed page numbers)
- **Hallucination reduction:** ~80% vs. the v1 baseline, measured as the share of answers
  whose citation resolves to the wrong page or whose claim is unsupported by the cited text
- **Answer faithfulness:** every claim in the answer is supported by the cited chunk — not
  by the model's parametric memory
- **Retrieval relevance:** the cited chunk is the correct chunk for the question in
  ⟨N⟩% of test queries

## Rollout (as executed)

**Phase 1 — Re-index and verify.** All 16 documents converted to JSON; a sample of 50
citations spot-checked against the source PDFs before any user saw v2.

**Phase 2 — Beta with analysts.** Compared v2 answers against v1 on the same queries;
measured citation error rate on both.

**Phase 3 — Full release.** v2 live. Rollback trigger: citation error rate rising above the
v1 baseline on production queries.

## Risks (identified pre-build) and what happened

| Risk | Mitigation | Outcome |
|---|---|---|
| JSON parsing loses content at page boundaries (tables, footnotes) | Spot-check extraction on every document before indexing | **Hybrid Parser:** We switched to a hybrid approach: deterministic parsing for standard text, and an LLM vision model specifically for pages that contained complex tables. |
| Verification step adds latency to every answer | Run verification in parallel with answer generation | **Accepted Tradeoff:** It added about 2 seconds to the response time. Analysts accepted this because the verified citations saved them minutes of manual PDF checking. |
| Verified citations still fail when the source PDF's page numbering doesn't match the JSON | Store both printed page number and PDF page index; display the printed one | **Display Printed Page:** We stored both in the JSON, but the UI only displayed the printed page number (e.g., "Page 12"), because that is what analysts cite in their physical reports. |
| 16 documents is a small corpus - retrieval may return the same chunk for different questions | Surface the retrieved chunk in the UI so the analyst can see what was used | **Intent Routing:** This is exactly why we built Intent-Based Structured Retrieval. When semantic search failed, the system routed directly to the specific JSON node, bypassing the duplicate chunk problem. |

## Non-goals

- **Fine-tuning** — the failure was citation verifiability, not model style. Fine-tuning
  would not have fixed it. (See case study 02 for the full RAG-vs-fine-tuning decision.)
- **Document upload by users** — the 16-document corpus is fixed in v2.
- **Multi-document synthesis** — v2 answers cite one document per answer, not a synthesis
  across documents.
- **Conversation memory** — each query is independent in v2.
