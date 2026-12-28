# Markov Chains and Reinforcement Learning

Start with the [handoff](HANDOFF.md) and [cumulative LaTeX lecture notes](lectures/stochastic_modelling_rl_lectures.tex). The source covers Lessons 1–4; the course conversation contains subsequent progress. The PDF is maintained separately.

## Optional readings

- [Kevin Murphy, *Reinforcement Learning: An Overview*](https://arxiv.org/abs/2412.05265) · Optional survey. [§2.2.3, Policy iteration](https://arxiv.org/html/2412.05265v5#S2.SS2.SSS3) pairs well with the current Basic/Upgraded exercise: solve for a fixed policy’s value, then improve the policy greedily. Browse §2.3 for the later move from exact models to samples; use the policy-gradient, model-based, and LLM chapters as a map for later rather than required reading.
- [Gaurav Jain: A Primer on RL-Post-Training for LLMs](https://x.com/i/article/2135629148018429952) · Optional later reading once policy gradients and advantage estimation are established. Connects PPO to RLHF, DPO and GRPO with verifiable rewards. See [AI Engineering Resources](../ai-engineering/RESOURCES.md#post-training-and-coding-agent-workflows) for the benchmark connection. The existing next exercise remains unchanged.

- [Nathan Lambert: Reinforcement Learning from Human Feedback](https://rlhfbook.com/) · [Lectures](https://rlhfbook.com/course) and [author-hosted PDF](https://rlhfbook.com/book.pdf). Optional bridge from policy gradients to verifiable rewards and model evaluation.
- [Hugging Face: Training Agents](https://huggingface.co/learn/training-agents-course/en/unit0/introduction) · Optional later practical work on GRPO, environments and agent harnesses. Compare held-out evaluation against training reward; see the [AI Engineering resource bank](../ai-engineering/RESOURCES.md#agent-engineering-and-post-training-optional-course-bank). No change to the current RL exercise.
