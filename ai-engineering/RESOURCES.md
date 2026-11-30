# AI Engineering Resources

## Knowledge

- [Learn Inference](https://learn-inference.com/) · Independent interactive companion to [Philip Kiely’s Inference Engineering](https://www.baseten.co/inference-engineering/). Start with [§1.4 latency and throughput](https://learn-inference.com/chapters/prerequisites/latency-throughput); return for [§2.2 LLM mechanics](https://learn-inference.com/chapters/models/llm-mechanics), [§4.5 benchmarking](https://learn-inference.com/chapters/software/benchmarking), and [§5.3 caching](https://learn-inference.com/chapters/techniques/caching).
- [MiniTorch](https://minitorch.github.io/) · Use the Autodiff and Tensors modules for targeted implementations; don’t work through the whole course before starting the project.
- [Stanford CS230: Deep Learning Tips and Tricks](https://stanford.edu/~shervine/teaching/cs-230/cheatsheet-deep-learning-tips-and-tricks/) · Optional Module 2 reference by Afshine and Shervine Amidi. Read “Training a neural network” and “Good practices” alongside MiniTorch: distinguish computing gradients from applying optimizer updates, compare a hand-derived gradient with central finite differences, and use overfitting one tiny batch as a training-pipeline sanity check, not evidence of generalization.
- [TensorTonic: Language Modeling from Scratch](https://www.tensortonic.com/study-plans/language-modeling-from-scratch) · Pick implementation drills for softmax, causal attention and sampling as needed. Treat it as a practice bank.
- [Vaswani et al., Attention Is All You Need](https://arxiv.org/abs/1706.03762) · Original attention architecture; §3.2 for the attention calculation. Our decoder-only exercises use that operation, not the paper’s complete encoder–decoder architecture.
- [Mohri, Rostamizadeh and Talwalkar: Foundations of Machine Learning](https://cs.nyu.edu/~mohri/mlbook/) · Use the official notes as supplemental reading on generalization; use Sean’s Statistics course for variability and experimental design.
- [CMU 15-213](https://www.cs.cmu.edu/~213/schedule.html) · The memory and optimization lectures are supplementary background, not a substitute for GPU measurements.
- [vLLM benchmark documentation](https://docs.vllm.ai/en/latest/cli/bench/serve/) · Measurement tooling for a compatible optional backend. Start from the same workload and consistent timing definitions on CPU before extending.

## Wisdom (Communities)

- [vLLM project discussions](https://github.com/vllm-project/vllm/discussions) · A place to compare benchmark methodology later. Bring a minimal reproduction and no private data.

## Gaps

- Select exact corpus, model/runtime and success thresholds at the start of the project lab; don’t make choices that depend on unconfirmed compute access.
