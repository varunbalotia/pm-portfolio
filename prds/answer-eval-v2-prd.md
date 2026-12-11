# PRD: Answer Evaluation v2

**Status:** Shipped — v2 is live in the EaseMyPrep app.
**Context:** [Case study 01](../case-studies/01-ai-answer-evaluation.md) covers the problem,
users, and v1 results. This document is the PRD that drove the v2 build.

---

## Problem

v1 evaluated every answer against a single rubric frame, so the same question scored in GS1
and GS3 produced different — and often wrong — feedback. Rubric misapplication was the root
cause of most apparent hallucination: factual, grounding, citation, and reasoning errors all
traced back to evaluating against the wrong frame.

Concretely: an answer on "significance of straits" needs a geographical frame in GS1 and an
economic frame in GS3. When v1 applied the wrong frame, it invented facts that belonged in a
different paper, flagged valid content as missing, cited the wrong model answer, and scored a
sound reasoning chain as broken — four failure modes from one wrong decision.

## Users

UPSC aspirants — first-timers and repeaters — writing answers daily. No new user type in v2;
this was a quality release, not a scope expansion. Secondary users: the human reviewers who
handle low-confidence scores routed by the review gate.

## Requirements

1. **Paper metadata extraction** — before evaluation, extract paper (GS1/GS2/GS3/GS4),
   subject, and directive from the question text. Output: structured metadata JSON. If the
   paper cannot be determined, the request fails rather than defaulting to a generic rubric.

2. **Rubric selector** — map (paper, subject) → one rubric file. Evaluate against that frame
   only. No fallback to a generic rubric; a missing rubric is a visible error, not a silent
   downgrade.

3. **60 topic skills** — for each UPSC topic, a rubric built from past topper answers: top
   100 keywords, facts, data points, and expected answer structure. v2 ships with an initial
   subset; remaining topics are the next build.

4. **Grounding check per feedback field** — for every "missing point" flag, verify the point
   is actually absent from the answer text before reporting it. This targets the
   false-negative rate, which is the trust-killer for the product.

5. **Score stability** — same answer, repeated runs, same score. Run history stored to detect
   drift. Zero variance is the target on the test set.

6. **Schema-valid JSON output** — every evaluation conforms to a fixed schema; invalid output
   fails the request rather than passing through to the user.

7. **Review-gate confidence** — every score carries a confidence value. Low-confidence scores
   route to human review rather than being shown to the aspirant as final.

## Eval criteria

Full failure-mode taxonomy and test plan in
[case study 01 §6](../case-studies/01-ai-answer-evaluation.md). The release gate v2 had to
clear before shipping:

- Factual-error rate below ⟨threshold⟩ on the ⟨N⟩-answer test set
- False-negative rate on "missing" flags below ⟨threshold⟩
- Score stability: zero variance across 5 repeated runs on the same answer
- Target reduction across all four failure modes: ~25% vs. the v1 baseline
- Prompt-injection gate: 100% catch rate on the known pattern set
- 100% schema-valid JSON output, zero empty rubric fields

## Rollout (as executed)

**Phase 1 — Internal test set.** v2 run against the existing v1 test set before any user saw
it. Gate: all metrics above met on the test set.

**Phase 2 — Beta cohort.** Invited repeaters already using v1. Compared engine scores against
scores from their own human evaluators on the same answers. Gate: human-override rate below
20% on the beta cohort.

**Phase 3 — Full release.** Live in the EaseMyPrep app. Rollback trigger: false-negative rate
on "missing" flags rising above ⟨threshold⟩ in production.

## Risks (identified pre-build) and what happened

| Risk | Mitigation | Outcome |
|---|---|---|
| 60 topic skills expensive to build and incomplete at launch | Ship top 10 topics first; fall back to paper-level rubric for the rest | **Pivoted to Auto-Generation:** Manually building 60 skills was too slow. We created a separate bank of prior knowledge (keywords, styles, facts) and joined it with LLM-generated rubrics. The LLM auto-drafted the skills, which were then human-reviewed. |
| Rubric selector misclassifies ambiguous GS1/GS3 crossover questions | Show the selected rubric to the user; allow manual override before scoring | **Manual Override Added:** Yes, for ambiguous crossover topics (e.g., "women empowerment"), it sometimes guessed wrong. We added a manual override dropdown so users can select GS1 or GS3 before uploading. |
| Grounding check adds latency per evaluation | Run in parallel with scoring, not sequentially | **Cached OCR:** The initial version was too slow (9s+). We solved this by caching the OCR text so the grounding check didn't have to re-process the image, bringing latency back down to acceptable levels. |
| Confidence gate routes too many answers to human review | Measure override rate in beta; tune threshold on real data | **Threshold Tuning:** The initial gate was too strict and routed ~40% of answers to humans. We tuned the confidence threshold on real beta data to bring the manual review load down to ~15%. |
| Handwritten scans fail OCR, stopping the pipeline at the first gate | Surface a clear failure message; do not attempt to score illegible input | **Preprocessing + Instant Rejection:** Added image preprocessing (grayscale/contrast adjustment) to improve faint handwriting OCR. If OCR still failed, the system rejected the file instantly without charging the user's AI evaluation credits, preventing frustration. |
## Non-goals

- **Batch upload** — v1 and v2 both score one answer at a time.
- **Topic-wise heat maps** — stays a custom feature, not core product (see case study 01 §9).
- **Mentor dashboard** — a second user type; not in scope.
- **Fine-tuning per topic** — the failure being fixed was rubric selection, not model
  capability. Fine-tuning would not have addressed it.

## Open questions

- Should the selected rubric be visible to the aspirant before scoring, or only after?
- What is the right confidence threshold for routing to human review — tuned on the test set
  or on real beta data?
- Do the remaining topic skills get built in order of exam frequency, or by topic difficulty?
