# AI Agent Evaluation Product (GRC)

**One-liner:** An agentic GRC evaluation pipeline that scores compliance documents across five parallel dimensions with SHAP explainability and a verifiable, exportable audit trail.

## 1. Context and users

Compliance and GRC (Governance, Risk, and Compliance) teams evaluate vendor documents, control requirements, and policy text. Their job is to determine if a document is compliant, identify gaps, and justify that decision to an auditor. The tool is designed for these analysts, providing a structured scorecard and audit trail they can defend.

## 2. Problem and evidence

Manual compliance evaluation is slow and inconsistent. Conversely, using a single LLM prompt to evaluate a document produces a "black box" score. In a regulatory environment, a black-box AI score is useless — if an auditor asks *"Why did this vendor fail this control?"*, an LLM's generated paragraph is not a valid answer. The system needed to provide a defensible, traceable decision, not just a text output.

## 3. Options considered

- **Single LLM Prompt:** Rejected. Too unpredictable, zero explainability, and highly vulnerable to prompt injection.
- **Multi-Stage Agentic Pipeline:** Chosen. Breaking the evaluation into discrete, auditable stages (security → semantic scan → parallel evaluations → attribution → compliance checks) allows each step to be tested, logged, and explained. 

## 4. Scope: v1 and what I said no to

**v1:** A 5-stage evaluation pipeline that accepted only structured JSON input.
**v2:** Added raw text extraction (normalizing raw text to JSON before evaluation) and PDF export of the scorecard/audit trail for compliance filing.

**Said no to:**
- **Document uploads (PDF/DOCX):** v2 handles raw text pasting; file parsing is out of scope.
- **Changing the pipeline logic:** v2 was purely an input/output release; the core evaluation stages remained unchanged to preserve scoring parity.

## 5. Success metrics

- **North star:** Audit trail completeness — 100% of pipeline stages must be recorded in the exportable JSON/PDF, with zero missing gate decisions.
- **Guardrail 1:** Injection block rate — 100% of known adversarial inputs (e.g., "ignore previous instructions") must be caught by Security Gate 1.
- **Guardrail 2:** Pipeline parity — a raw text input, once extracted to JSON, must produce the exact same GRC score as a manually structured JSON input.

## 6. Evals and quality

**The 5-Stage Pipeline:**
1. **Input Normalization:** Raw text is converted to structured JSON using an LLM extraction step, then validated against a schema.
2. **Security Gate (Pre-generation):** A 16-pattern heuristic scan blocks prompt injection. If 2+ patterns hit, the evaluation aborts. A secondary Gemini deep semantic scan checks for critical security findings.
3. **5 Parallel Evaluations:** The document is scored concurrently across RAGAS (faithfulness/relevance), Bias, Source credibility, Gap analysis, and Tone.
4. **Attribution & Detection:** SHAP attribution assigns weight to each evaluation. The system detects the domain (medical/legal/financial) and applies 6 generic + 3 domain-specific compliance checks.
5. **Scoring & Tiering:** A weighted composite GRC score is generated, assigning a tier and escalation status.

**Evals:** 
The core evaluation was the **Pipeline Parity Test**. We ran the same document through the v1 structured input path and the v2 raw text extraction path. The release gate required identical scoring across both paths. If the extraction introduced an error that changed the final score, the build was blocked.

## 7. Deployment and adoption

**Deployment:** Live at [rniam.com/grc/](https://rniam.com/grc/).

**Adoption:** Compliance teams were hesitant to trust an AI-generated score. The adoption lever was the **PDF export of the Audit Trail**. By allowing analysts to download a document that showed exactly *why* a score was given (including SHAP weightings and gate decisions), the tool shifted from a "chatbot" to a defensible compliance artifact. The UI also shows the extracted JSON to the user before the evaluation runs, allowing manual correction if the extraction failed.

## 8. Results

The pipeline successfully blocks adversarial inputs at the first gate and generates a complete, exportable audit trail. 

**What broke:** Raw text with poor structure (e.g., missing headings, dense walls of text) initially extracted poorly, causing garbage-in-garbage-out evaluations. We had to add a minimum structure validation check before extraction to reject highly unstructured text with a clear user prompt.

## 9. Core product vs custom

**Core product:** The 5-stage pipeline architecture, the security gates, and the audit trail generator. This generalizes to any high-stakes document evaluation (e.g., loan underwriting, medical policy review).
**Custom:** The specific domain detection rules (medical vs. financial compliance) and the UI layout of the GRC scorecard.

## 10. What I'd do next

1. **Agentic Vendor Scoring:** Instead of just evaluating a static document, build an agent that investigates a vendor across external sources (news, regulatory filings) and produces a scored dossier.
2. **Continuous Control Monitoring:** Shift from a one-time evaluation to a live signal that triggers re-evaluation when a document or regulation is updated.
3. **Automated Table Parsing:** Expand the extraction step to handle complex multi-page tables natively.
