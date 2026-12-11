# Regulatory Chatbot

**One-liner:** An AI assistant for compliance analysts that retrieves answers across 16 regulatory documents with verified, page-level citations.

## 1. Context and users

Compliance and regulatory analysts work across a corpus of 16 complex tariff and regulatory filings. Their job is to find the right clause, cite it correctly, and defend that citation to a reviewer or auditor. The chatbot is a retrieval aid, not a decision-maker — the analyst still verifies. The product requirement was strict: every answer must point to the exact page it came from.

## 2. Problem and evidence

v1 was a raw text wrapper with severe trust issues. It had no page-level citations, no JSON parsing, and frequently hallucinated. Because it was pulling from unstructured text, it regularly returned missing data and wrong data. 

In a compliance product, this makes the tool worse than useless — the analyst cannot verify the output, and a wrong citation or missing clause creates regulatory risk. The problem wasn't that v1 was slightly inaccurate; the problem was that v1 had no verifiable foundation.

## 3. Options considered: Why RAG, not fine-tuning

- **Fine-tuning:** Rejected. Regulatory documents are updated on a calendar the team doesn't control. Fine-tuning would require re-training on every amendment and would still not guarantee which page an answer came from. It also wouldn't solve the missing data problem if the model's weights didn't capture a specific obscure clause.
- **RAG (Retrieval-Augmented Generation):** Chosen. RAG wins on three axes: citation traceability (page-level, auditable), update cost (re-index, not re-train), and failure transparency (a bad retrieval is visible and fixable; a bad fine-tune is not).

Fine-tuning would be the right call if the task were stylistic — matching the register of regulatory language in generated summaries. It wasn't; the task was retrieval with provenance.

## 4. Scope: v1 and what I said no to

**v1:** A basic chatbot operating on raw text. No JSON parsing, no page-level citations, and high rates of hallucination, missing data, and wrong data.
**v2:** An ingestion pipeline (LLM taxonomy + entity resolution) that maps filings to structured JSON, paired with Just-In-Time (JIT) token retrieval and a citation verification gate.

**Said no to:**
- **Multi-document synthesis:** v2 answers cite one document per answer. Synthesis across multiple documents makes provenance harder to verify.
- **Conversation memory:** Each query is independent, which prevents previous context from polluting current retrieval.
- **User document uploads:** The 16-document corpus is fixed.

## 5. Success metrics

- **North star:** Time-to-insight for analytical queries (e.g., pulling a 5-year cost trend). Target: from ~2 hours of manual analyst spreadsheet work to <5 seconds.
- **Guardrail 1:** Citation error rate — the share of answers whose citation resolves to the wrong page or unsupported text. Target: <1%.
- **Guardrail 2:** Computation accuracy — the rate at which the system's calculated average/sum matches manual verification.
- **Guardrail 3:** Hallucination rate — the share of answers containing claims not supported by the cited text. Target: ~80% reduction vs. v1.

## 6. Evals and quality

**The v2 fix (Semantic Taxonomy & JIT Retrieval):**
Standard RAG retrieves blind, fixed-size text chunks, which causes missing data and high API costs. Because our regulatory filings had varying formats but similar semantic structures, we built a structured ingestion pipeline:

1. **LLM Taxonomy Generation:** At ingestion, an LLM (acting as a judge) parses the document and generates standard category headings.
2. **Entity Resolution (Clubbing):** When a new document is uploaded, the system aligns its sections with existing categories. Similar sections across different years are "clubbed" into a unified JSON schema (e.g., normalizing "Cost of Supply", "ARR", and "Power Purchase Cost" into a single `cost_metrics` node).
3. **Just-In-Time (JIT) Token Injection:** At query time, standard RAG is bypassed. The system identifies the user's intent, retrieves *only* the specific JSON node required, and injects just those JIT tokens into the LLM context window.
4. **Verification Gate:** The LLM generates the answer, and the system resolves the citation back to the specific page in the original document before displaying it.

**Cost & Architecture Optimization:**
We initially considered using a Vision LLM to parse the 16 documents. However, deterministic parsers processed digital PDFs at 0.01s/page with 98%+ accuracy, versus 2-5s/page for LLMs. We built a hybrid pipeline: deterministic parsing as the default, with an LLM fallback only for complex layouts. This reduced parsing cost by ~90% with zero loss in data fidelity.

**Test set & Release gate:**
A set of standard regulatory queries, spot-checked against the source PDFs. v2 had to demonstrate a verified citation error rate below 1% and an 80% reduction in hallucinations before shipping. If the verification step failed to catch a misattributed citation, the build was blocked.

## 7. Deployment and adoption

**Deployment:** A web interface where analysts query the fixed corpus. 

**Adoption:** Analysts were initially skeptical of AI hallucination — especially after v1. The adoption lever was the **citation panel**: making the verified page number and the quoted source text the most prominent part of the UI. When an analyst clicks a citation and lands on the exact right page, trust is established. The confidence badge (High/Medium/Low) also signaled when the retrieval was weaker.

## 8. Results

v2 achieved an **~80% hallucination reduction** vs. v1, measured by the share of answers whose citation resolved to the wrong page, contained missing data, or whose claim was unsupported by the cited text. The introduction of verified page-level citations fundamentally changed the analyst's workflow from "trusting the bot" to "verifying the bot."

**What broke:** JSON parsing initially lost content at page boundaries (tables and footnotes). We had to fix a table-parsing bug in 2 of the 16 documents before indexing them.

## 9. Core product vs custom

**Core product:** The query classifier, the JSON path mapping engine, the taxonomy generation, and the citation verification gate. This generalizes to any document corpus with a standard format (e.g., SEC filings, tax forms).
**Custom:** The specific index and taxonomy of these 16 documents.

## 10. What I'd do next

1. **Trend Visualization:** Allow the system to plot the extracted metrics (e.g., cost of supply) across multiple years in a simple chart, not just return a text answer.
2. **Semantic Caching:** Cache frequent queries so repeat questions return in <100ms at zero API cost.
3. **Analyst feedback loop:** Add a "this citation is wrong" button that instantly flags the chunk for re-indexing.
