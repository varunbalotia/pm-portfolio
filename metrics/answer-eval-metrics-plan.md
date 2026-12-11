# Metrics & Experiment Plan: Answer Evaluation v2

## 1. Objective
To establish a standard, defensible measurement framework for the AI answer evaluation engine, ensuring that model changes improve student outcomes without increasing hallucination or unit costs.

## 2. North Star & Guardrails
- **North Star:** Time-to-evaluation (from >1 day manual to <15 minutes engine-assisted).
- **Guardrail 1 (Quality):** False-negative rate on "missing point" flags. (If the engine tells a student they missed a point they actually wrote, they lose trust instantly).
- **Guardrail 2 (Consistency):** Score stability. Same answer, repeated runs, must yield zero variance in the final score.

## 3. Experiment: Rubric Selector vs. Baseline
**Hypothesis:** Paper-aware rubric selection (GS1 vs GS3) reduces factual errors and "missing point" hallucinations by ~25% compared to a generic evaluation frame.

- **Primary Metric:** Factual errors per 100 evaluations.
- **Secondary Metric:** Human-override rate (how often a human reviewer disagrees with the engine's score).
- **Sample:** ⟨N⟩ answers across 5 papers, evaluated against a human-graded gold set.
- **Decision Rule:** 
  - **Ship** if factual errors drop by ≥15% and override rate drops by ≥10%.
  - **Iterate** if one metric improves but the other stays flat.
  - **Kill** if neither moves, or if latency increases by >2x.

## 4. Cost, Latency & Model Choice (Unit Economics)

Deploying frontier models on every answer is cost-prohibitive. The evaluation pipeline uses **confidence-based model routing** to balance quality and cost.

### A. Model Routing Tiers
- **Tier 1 (Extraction & Pre-checks):** Lightweight model (e.g., Gemini Flash). Cost: ~$0.50 / 1M input tokens.
- **Tier 2 (Deep Evaluation):** Frontier model (e.g., Gemini Pro). Cost: ~$1.25 / 1M input tokens.
- **Routing Logic:** 80% of answers pass the heuristic gates and Tier 1 scoring. Only 20% (borderline scores or low confidence) are escalated to Tier 2 for deep semantic analysis. 

### B. The "Human Review Penalty"
The real cost of evaluation is not the API call; it is the human review time. 
If an answer is wrongly scored, a human reviewer must correct it. At 15 minutes per review and an assumed ₹500/hr reviewer cost, a single error costs ~₹125. 
Therefore, spending a fraction of a rupee on a Tier 2 API call to resolve a borderline answer is vastly cheaper than routing a bad score to a human.

### C. Target Metrics
- **Blended API Cost:** Target < ₹2 per evaluation (maintaining a >10x cost advantage over manual evaluation).
- **p95 Latency:** Target < 4.5 seconds per evaluation (ensuring the student does not drop off during the wait).
