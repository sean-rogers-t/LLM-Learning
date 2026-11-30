# AI Engineering

**Status: resource collection only.** Start with the [annotated resources](RESOURCES.md). The outline and sample lesson below are drafts for later, not an active course.

Build, evaluate, and serve a small LLM application you can explain and defend in a research engineering interview. This is a proposed six-module path, not six deadlines. If activated, start with one 25–30 minute guided session; each module can span multiple sessions. An optional 30–60 minute lab follows when useful.

[Mission](MISSION.md) · [Sources](RESOURCES.md) · [Resume](HANDOFF.md)

## One project across the course

Build a small **citation-first Q&A tool** over a fixed set of public technical docs. Start with a no-retrieval baseline, add lexical retrieval with source IDs, and add abstention when evidence is missing. Use a development set and a held-out set containing answerable and unanswerable questions. Produce a reproducible quality and latency report before choosing what to ship. The point is not a flashy chatbot: it is a testable engineering decision.

## Syllabus

| Module | Guided derivation or design question | Artifact |
| --- | --- | --- |
| 1. Measure inference | When does a later first token still lead to an earlier finish? Separate client TTFT, decode rate, end-to-end latency, and service throughput. | Solve the starter exercise; then produce an explicitly synthetic timing trace and calculate p50/p95 by prompt-length bucket. |
| 2. Model internals | Derive a scalar gradient and a stable softmax, then walk through the shapes and causal mask of single-head attention. | Tiny MiniTorch/TensorTonic exercises; numerical gradient check and a test that future tokens don’t change earlier outputs. |
| 3. Build the baseline | What does a retriever contribute that a model alone cannot? | Frozen public corpus, no-retrieval and lexical-retrieval variants, source IDs, abstention, fixtures. Only add embeddings if the lexical baseline gives a reason. |
| 4. Evaluate and debug | Why can a valid citation ID still fail to support an answer? Why does tuning on the test set bias the comparison? | A paired evaluation on the same questions: retrieval recall@k, claim-level citation support, answer accuracy, and abstention on unanswerable cases. Inspect failures by category; report denominators and uncertainty. |
| 5. Serve and benchmark | Derive the ideal KV-cache byte budget from layer count, KV-head count, head width, precision, and sequence length. Explain why higher throughput need not improve p95 latency. | Same model/tokenizer and workload at two concurrency levels; record request-level p50/p95 TTFT and completion, output throughput and failure rate. Label hardware, warmup, and measured vs. simulated results. Explore one change, not five. |
| 6. Ship a decision | Which setup wins once you account for quality, responsiveness, and resource cost? | A reproducible demo, pinned environment, benchmark report and short decision memo. Where real cost isn’t available, report assumptions rather than invented numbers. |

**How we’ll work:** start with a 2–3 paragraph overview and spaced recall, work through one derivation question at a time, then use a small coding or measurement task. At subsequent sessions revisit one prior idea after roughly 1, 3 and 7 days (or equivalent session spacing, no reminders implied). No GPU or paid API needed to begin; choose the capstone runtime after confirming hardware and budget.

**Draft materials for later:** [Lesson 1 source and exercise](lessons/0001-first-token-vs-finished-answer.html) (download the HTML to use its answer checker), or resume from the [current question](HANDOFF.md).
