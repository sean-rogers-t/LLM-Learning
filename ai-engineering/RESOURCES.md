# AI Engineering Resources

## Knowledge

- [Learn Inference](https://learn-inference.com/) · Independent interactive companion to [Philip Kiely’s Inference Engineering](https://www.baseten.co/inference-engineering/). Start with [§1.4 latency and throughput](https://learn-inference.com/chapters/prerequisites/latency-throughput); return for [§2.2 LLM mechanics](https://learn-inference.com/chapters/models/llm-mechanics), [§4.5 benchmarking](https://learn-inference.com/chapters/software/benchmarking), and [§5.3 caching](https://learn-inference.com/chapters/techniques/caching).
- [Andrej Karpathy: llama2.c](https://github.com/karpathy/llama2.c) · Hands-on companion to Learn Inference. Read [run.c](https://github.com/karpathy/llama2.c/blob/master/run.c) to see the forward pass, KV cache, and token generation loop in one file. The 15M-parameter TinyStories checkpoint lets you run it locally without training a model. Educational implementation, not a production server. [Original X post](https://x.com/avrldotdev/status/2127014875734196246).
- [Stanford CS230: Deep Learning](https://cs230.stanford.edu/) · Andrew Ng and Kian Katanforoosh’s course, pairing Stanford lectures and a project with five DeepLearning.AI courses: neural networks, optimization and regularization, ML project strategy, CNNs, and sequence models through attention and transformers. The [Fall 2026 syllabus](https://cs230.stanford.edu/syllabus/) also lists sessions on RL and on agents, retrieval-augmented generation (RAG), and multimodality. For self-study, start with project strategy and the full lifecycle of a deep learning project in the [public Fall 2018 lecture archive](https://cs230.stanford.edu/lecture/), or use the 2026 syllabus to locate optimization and transformer material. Current recordings are restricted to enrolled students in Canvas; Coursera assignments may require separate access.
- [MiniTorch](https://minitorch.github.io/) · Use the Autodiff and Tensors modules for targeted implementations; don’t work through the whole course before starting the project.
- [Stanford CS230: Deep Learning Tips and Tricks](https://stanford.edu/~shervine/teaching/cs-230/cheatsheet-deep-learning-tips-and-tricks/) · Supplementary training reference by Afshine and Shervine Amidi. Read “Training a neural network” and “Good practices” alongside MiniTorch: distinguish computing gradients from applying optimizer updates, compare a hand-derived gradient with central finite differences, and use overfitting one tiny batch as a training-pipeline sanity check, not evidence of generalization.
- [TensorTonic: Language Modeling from Scratch](https://www.tensortonic.com/study-plans/language-modeling-from-scratch) · Pick implementation drills for softmax, causal attention and sampling as needed. Treat it as a practice bank.
- [Vaswani et al., Attention Is All You Need](https://arxiv.org/abs/1706.03762) · Original attention architecture; §3.2 for the attention calculation. Our decoder-only exercises use that operation, not the paper’s complete encoder–decoder architecture.
- [Mohri, Rostamizadeh and Talwalkar: Foundations of Machine Learning](https://cs.nyu.edu/~mohri/mlbook/) · Use the official notes as supplemental reading on generalization; use Sean’s Statistics course for variability and experimental design.
- [CMU 15-213](https://www.cs.cmu.edu/~213/schedule.html) · The memory and optimization lectures are supplementary background, not a substitute for GPU measurements.
- [Pavel’s 100 Days of CUDA](https://github.com/pavelsimo/100-days-of-cuda) · GPU-kernel practice log, not a prerequisite or a 100-day commitment. Compare naive matrix multiplication (Day 3) with the memory-access optimizations in Day 15, then look at softmax attention (Day 14) or RMSNorm (Day 20). Optional inference-systems practice if NVIDIA GPU access is available. [Project site](https://pavelsimo.github.io/100-days-of-cuda/).
- [vLLM benchmark documentation](https://docs.vllm.ai/en/latest/cli/bench/serve/) · Measurement tooling for a compatible optional backend. Start from the same workload and consistent timing definitions on CPU before extending.

## Wisdom (Communities)

- [vLLM project discussions](https://github.com/vllm-project/vllm/discussions) · A place to compare benchmark methodology later. Bring a minimal reproduction and no private data.

## Gaps

- Select exact corpus, model/runtime and success thresholds at the start of the project lab; don’t make choices that depend on unconfirmed compute access.
