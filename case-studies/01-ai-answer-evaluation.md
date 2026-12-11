# AI Answer Evaluation

**One-liner:** A paper-aware evaluation engine for UPSC answer writing — cuts evaluation time from over a day to minutes, with a standard rubric and a gate that blocks low-confidence scores.

## 1. Context and users

UPSC aspirants — both first-timers and repeaters — write answers daily but get feedback days later, if at all. Evaluation is subjective: two evaluators can score the same answer differently, and there is no standard reference material the aspirant can check against. The engine covers 60 UPSC topics and is built around one job: give a scored, reasoned evaluation of a single answer in minutes, against a consistent rubric.

## 2. Problem and evidence

Manual evaluation takes more than a day per answer, and the feedback is not reproducible — there is no fixed rubric to rationalise a score.

**Observed pattern:** candidates who reach the interview list often score almost the same across successive attempts. That points to repeated, uncorrected mistakes rather than random variance. This is an observed pattern from candidate score histories, not a controlled study — I have not measured the error rate independently.

## 3. Options considered

- **Human evaluation only** — accurate but slow, expensive, and subjective across evaluators.
- **General-purpose LLM, no rubric** — fast, but gives average-sounding feedback, misses paper context, and cannot explain a score.
- **LLM + human in the loop for final check** — chosen. The engine scores and explains; a human reviews flagged items. This keeps speed while keeping a human accountable for the final call.
-  **Fine-tuning a smaller model vs. Prompting a frontier model** — Fine-tuning (e.g., GPT-4.1-mini) can be highly accurate and reduces per-essay costs at high volumes (e.g., dropping to ~$0.20 per 100 essays when amortized over 10,000 essays). However, we chose **rubric-based prompting** on a frontier model because v1 lacked a massive labeled dataset, and we needed the flexibility to change rubric rules instantly without re-training. Prompting with an explicit rubric yields better accuracy on complex reasoning tasks, whereas fine-tuning is better suited for style adaptation once the rubric stabilizes.

The deciding factor was trust, not accuracy. A score nobody believes is worse than no score.

## 4. Scope: v1 and what I said no to

**In v1:** upload a single answer (image or text) → OCR → prompt-injection gate → scoring on five dimensions (context understanding, factual accuracy, structure, figures/data use, paragraph length) with a one-line justification per dimension → per-paragraph feedback on what is missing → structured JSON output.

**Said no to:**
- **Batch upload** — v1 tests one answer at a time; batch changes the queue design and the review workflow.
- **Topic-wise heat maps** — useful, but the topic taxonomy is UPSC-specific and changes per exam cycle, so it stayed out of the core product.
- **Mentor dashboard** — a second user type with different needs; v1 serves the aspirant only.
- **Fine-tuning per topic** — the failure I was seeing was rubric selection, not model capability; fine-tuning would not fix it.

## 5. Success metrics

**North star:** time to evaluation — from more than a day (manual) to about 15 minutes (engine-assisted).

**Guardrails:**
- **Score stability** — same answer, repeated runs, same score. Target: zero variance.
- **Human-override rate** — share of engine scores a human disagrees with. Target: under 20%.
- **False-negative rate on “missing point” flags** — how often the engine says a point is missing when it is present in the answer. This is the trust-killer; a candidate who is told they missed something they actually wrote stops using the tool.
-  **Unit Economics Guardrail:** Keep blended API cost per evaluation below ₹⟨X⟩ (approx. $0.01), maintaining a >10x cost advantage over manual human evaluation.

**Operational checks:** prompt-injection gate catches 100% of known patterns on the test set; OCR extraction accuracy target 95% on printed scans; 100% schema-valid JSON output; all five rubric dimensions populated with a justification string, zero empty fields.

## 6. Evals and quality

**Test set:** ⟨N⟩ answers across ⟨M⟩ papers, graded by ⟨you / a mentor / topper’s evaluated answers⟩. No independent second grader yet — that is the next validation step.

**Failure modes tracked:**
- **Rubric misapplication** — the engine evaluates a GS1 answer against a GS3 or generic frame. This is the root cause of most apparent hallucination: the same question (“significance of straits”) needs a geographical frame in GS1 and an economic frame in GS3. One wrong frame produces invented facts, unsupported scores, wrong citations, and broken reasoning scores *at the same time*.
- **Unfaithfulness** — the engine scores from its memory of what a good answer looks like rather than the submitted text.
- **Confabulation** — the engine invents a paragraph, keyword, or diagram the candidate never wrote.
- **Overcorrection** — the engine refuses to score a valid answer because handwriting or length looks borderline.
- **Prompt injection** — an answer containing instructions to ignore the rubric or reveal the prompt.
- **OCR failure** — illegible handwriting or poor scan quality, which stops the pipeline at the first gate.

### Model Selection & Cost Tradeoffs

**Model Routing:** Sending every answer to a frontier model (like Gemini 2.5 Pro) is cost-prohibitive and unnecessary. We implemented confidence-based routing:
- **Tier 1 (Cheap/Fast):** Initial scoring and OCR extraction run on a lightweight model (e.g., Gemini Flash). 
- **Tier 2 (Frontier):** Only answers that trigger the "HUMAN REVIEW" gate or fail the prompt-injection check are escalated to a frontier model (Gemini Pro) for deep semantic analysis. 
- **Why:** Research shows that for automated essay scoring, benchmark accuracy barely changes between cheap and expensive models (e.g., BERTScore ~0.84 to 0.85 across GPT-4o-mini and Claude-Opus), but the cost drops by 60-fold. 

**The Human Review Penalty:** The real cost of evaluation is not the API call; it is the human review. A model priced at $0.003/1K tokens with a 5% error rate adds a $0.375 human-review penalty per error (assuming 15 mins of review at $30/hr). Our gate design deliberately sacrifices a small amount of cheap API spend to block errors early and keep human-review costs near zero.
**Release gate:** a run ships only if factual-error rate and false-negative rate are both below ⟨threshold⟩. A run that exceeds either does not ship.

**The v2 fix for rubric misapplication:** extract paper metadata (GS1/GS2/GS3/GS4 + subject + directive) before evaluation, select the matching rubric file for that paper and topic, and evaluate against that frame only. The selector is the product, not a prompt tweak — one fix addresses all four failure modes because they share one root cause. Target reduction across all four: about 25%, to be measured in v2 on the same test set.

## 7. Deployment and adoption

**Deployment:** a web page where the aspirant uploads a single answer. No login, no queue, no dashboard in v1.

**Adoption:** the first reaction was skepticism — “an AI cannot judge a UPSC answer.” The design response was to let a skeptic upload an answer they had already had evaluated by a human and compare the engine’s score and feedback against the human’s. That turns the first session into a calibration exercise rather than an argument. Adoption signal I would track: share of sessions where the aspirant runs the engine before manual review rather than after.

## 8. Results

Per-paragraph feedback surfaced missing dimensions the aspirant had not flagged themselves — for example, no counter-argument, no data citation, no conclusion linked back to the directive. That is the behaviour the product exists for: not just a score, but a specific, actionable gap.

**What broke:**
- Handwritten scans failed OCR more often than printed text; the pipeline stopped at the first gate.
- Repeated runs sometimes produced different scores for the same answer — the consistency guardrail was not met.
- Early evaluations drifted toward a generic “good answer” frame when the paper was not specified.

No baseline time measurement was captured in v1 — the “over a day” figure is the manual process, not a measured before-and-after on the same answers.

## 9. Core product vs custom

**Core product:** the evaluation engine — OCR, injection gate, five-dimension scoring with justification, per-paragraph feedback, JSON output. This generalises to any rubric-based answer evaluation.

**Custom:** topic-wise heat maps for weak and strong areas. This stayed custom because the UPSC topic taxonomy is specific to the exam and changes with the syllabus; it does not generalise to other evaluators without rework.

## 10. What I’d do next

1. **Build skills for each of the 60 topics** — analyse past topper answers, extract the top 100 keywords, facts, and data points, and create a topic-specific rubric. This is the rubric selector that fixes the GS1-vs-GS3 problem at the root.
2. **Add a grounding check per feedback field** — for each “missing point” the engine reports, check whether the point is actually absent from the answer text. This targets the false-negative rate directly.
3. **Validate against a second human grader** — measure agreement between the engine and an independent evaluator on a shared test set, so the score has a defensible reliability claim rather than a single-grader comparison.
