# AI Engineering handoff

2026-11-30 · **Paused at resource collection.** See [Resources](RESOURCES.md). The curriculum and sample lesson are drafts. No lesson completed or learning evidence recorded. Use the prompts below only if Sean asks to start.

1. Open [Lesson 1](lessons/0001-first-token-vs-finished-answer.html). Give the overview in 2–3 paragraphs and begin with one recall question: **Why could average latency miss the experience of the slowest few requests?**
2. Exact new exercise: **A starts at 0.20 s and decodes at 20 tokens/s. B starts at 0.60 s and decodes at 40 tokens/s. After how many output tokens do they finish at the same time? What is the first whole-token output length where B finishes sooner?** State that output-token count includes the first one, rates are constant in the toy exercise, and timing stops at the last token. Give hints before showing the solution.
3. Pending transfer: which configuration still shows the first token sooner, and which metric matters when the client only renders after the whole valid JSON object arrives? Next lesson revisit the decode gap count and distinguish per-request decode rate from system-wide throughput.

On completion, record the learner's actual reasoning, add mastered terms only, and maintain cumulative LaTeX notes per the repo instructions. Don’t schedule a lesson automatically.
