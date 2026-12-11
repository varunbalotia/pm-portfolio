# PRD: Agent Eval v2

**Status:** Shipped — v2 is live.
**Context:** [Case study 03](../case-studies/03-ai-agent-eval-product.md) covers the problem,
users, and the five-stage pipeline. This is the PRD that drove the v2 build.

---

## Problem

v1 accepted only structured JSON input. That meant the tool was usable only by people who
could produce the expected schema before running an evaluation — which inverts the product's
purpose. A GRC evaluation engine should accept raw documents and raw text, because that is
what compliance teams actually have.

Separately, the scorecard and audit trail rendered in the browser only. Compliance work
requires a record that can be filed, attached to a review, or handed to an auditor — which
means the output had to leave the browser as a document.

**v2 scope:** raw input → normalized JSON (extraction step), plus PDF export of the scorecard
and audit trail. The five-stage evaluation pipeline itself is unchanged.

## Users

Compliance and GRC teams running evaluations on vendor documents, control requirements, and
policy text. They have raw documents, not JSON — and they need an auditable record of what
the engine decided and why.

## Requirements

1. **Raw text input** — accept pasted or uploaded plain text as the primary input, alongside
   the existing structured JSON input path.
2. **Extraction step** — convert raw text into structured JSON using the model extraction
   step (Gemini extraction → normalize), matching the schema v1 already expected.
3. **Schema validation** — extracted JSON is validated against the fixed input schema.
   Schema-invalid input fails visibly, not silently — the user sees what could not be parsed.
4. **Five-stage pipeline unchanged** — the security gate, semantic scan, five parallel
   evaluations, SHAP/confidence, and domain/compliance checks run exactly as in v1, on the
   normalized input.
5. **Scorecard PDF export** — the full scorecard renders as a PDF, downloadable to the
   user's system, not only displayed in the browser.
6. **Audit trail PDF export** — the audit trail is included in the same PDF: timestamp,
   input hash, per-stage results, gate decisions, and tier assignment.
7. **Audit trail completeness** — every pipeline stage writes a record; an evaluation without
   a complete audit trail does not produce a PDF.

## Eval criteria

Release gate v2 had to clear before shipping:

- **Extraction accuracy** — ⟨N⟩% of fields correctly extracted from raw text on the ⟨M⟩-
  document test set
- **Schema validity** — 100% of successfully extracted inputs normalize to the fixed schema;
  failures are visible to the user
- **Pipeline consistency** — same normalized input produces the same score across repeated
  runs (zero variance)
- **PDF completeness** — 100% of scorecard fields and audit-trail stages present in every
  exported PDF
- **No regression on v1 structured input** — the structured-input path produces identical
  results to v1

## Rollout (as executed)

**Phase 1 — Extraction validation.** Ran the extraction step on ⟨M⟩ real documents; compared
extracted JSON against manually structured JSON for the same documents.

**Phase 2 — Pipeline parity.** Ran the full pipeline on both paths (structured and extracted)
for the same documents; confirmed identical scoring.

**Phase 3 — PDF export beta.** Verified PDF completeness on ⟨N⟩ sample evaluations before
enabling export for all users.

**Phase 4 — Full release.** v2 live. Rollback trigger: extraction failure rate rising above
⟨threshold⟩, or pipeline inconsistency between the two input paths.

## Risks (identified pre-build) and what happened

| Risk | Mitigation | Outcome |
|---|---|---|
| Extraction introduces errors that propagate silently through the pipeline | Show the extracted JSON to the user before running the evaluation; allow manual correction | **Hidden behind Advanced:** The extraction step was surprisingly robust. We built the review screen, but it was rarely needed, so we eventually hid it behind an "Advanced" toggle to keep the UI clean. |
| Raw text with poor structure (no headings, mixed formats) extracts badly | Validate structure before extraction; fail visibly if the document is too unstructured | **Strict Validation:** We added a minimum structure check. If the text lacked basic formatting, it rejected the file and asked the user to format it better before evaluating, preventing garbage-in-garbage-out. |
| PDF export bloats with long audit trails | Cap audit trail detail in the PDF at stage-level; full detail remains in the JSON output | **Stage-Level Capping:** Capping it at stage-level worked perfectly. It kept the PDF to ~2 pages, which was exactly what auditors wanted to see without overwhelming them. |
| Two input paths diverge over time | Pipeline parity test in the release gate: same document, both paths, identical score required | **Parity Confirmed:** The test gave us peace of mind, but no major divergence was found. The normalization step worked as intended, proving the extraction layer was stable. |

## Non-goals

- **Document format support beyond text** — v2 accepts raw text and structured JSON; PDF and
  DOCX extraction are out of scope.
- **Changes to the evaluation pipeline** — v2 is an input/output release; the five-stage
  evaluation logic is unchanged.
- **Scheduled or batch evaluation** — one evaluation at a time in v2.
- **Multi-user audit trail** — the audit trail is per-evaluation, not per-team.
