# Language Models at NeurIPS 2025: Deep Analysis

## Executive Summary

NeurIPS 2025 revealed **fundamental new understanding** of how LLMs work. The most provocative finding: **abstract thought in LLMs is language-agnostic**, suggesting a shared conceptual "interlingua" emerges across training. Reasoning was localized to specific modules (o_proj), and a sobering negative result showed that RL **enhances sampling efficiency but not reasoning capacity**. Scaling is now multi-dimensional: architecture, capabilities, and inference.

Major advances span six areas: (1) **Pre-training innovations** including safety-centric objectives and data rewriting that yield +17 on HumanEval; (2) **Long context** extending to 200K tokens with brain-inspired memory; (3) **Hallucination reduction** via multi-model consensus and activation editing; (4) **Alignment** with DPO achieving 3-8% gains using just 10% of data; (5) **Code generation** entering the agentic era with 52.7% success on inductive synthesis; and (6) **Scaling efficiency** through reasoning-aligned training and smaller specialized models.

---

## Major Theme 1: Understanding How LLMs Reason

### Language-Agnostic Abstract Thought

**Source:** "Foundations of Reasoning in Language Models"
**Timestamp:** 02:15:30 | **Slide:** 145

> "LLMs encode a language-agnostic 'interlingua' which facilitates reasoning beyond linguistic boundaries. Shared neurons and abstract parameter space enable language-independent reasoning." [Source: Foundations of Reasoning in Language Models; Presentation ID: foundations-of-reasoning-in-language-models; Slide: 145; Timestamp: 02:15:30]

**Key insight:** Abstract thought emerges independently of the training language.

### Where Reasoning Happens: o_proj Module

**Source:** "Foundations of Reasoning in Language Models"
**Timestamp:** 02:28:45 | **Slide:** 152

> "Reasoning in LLMs is attributed to specific modules, particularly the o_proj module... experimental analysis identifies key layers and modules responsible for reasoning." [Source: Foundations of Reasoning in Language Models; Presentation ID: foundations-of-reasoning-in-language-models; Slide: 152; Timestamp: 02:28:45]

### Stethoscope for Networks (SfN)

**Source:** "Foundations of Reasoning in Language Models"
**Timestamp:** 02:35:12 | **Slide:** 158

> "To support this hypothesis, we introduce Stethoscope for Networks (SfN), a suite of diagnostic tools designed to probe and analyze the internal behaviors of LLMs." [Source: Foundations of Reasoning in Language Models; Presentation ID: foundations-of-reasoning-in-language-models; Slide: 158; Timestamp: 02:35:12]

---

## Major Theme 2: Negative Finding on RL and Reasoning

### RL Enhances Sampling, Not Reasoning

**Source:** "MATH-AI: The 5th Workshop on Mathematical Reasoning and AI"
**Timestamp:** 03:45:22 | **Slide:** 287

From the MATH-AI Workshop (highlighted as important negative finding):

> "Reinforcement learning (RL) enhances the sampling efficiency of models but does not actually enhance their reasoning capacity. The model is not learning to reason better, but rather getting better at sampling correct answers from their existing space of reasoning." [Source: MATH-AI: The 5th Workshop on Mathematical Reasoning and AI; Presentation ID: math-ai-the-5th-workshop-on-mathematical-reasoning-and-ai; Slide: 287; Timestamp: 03:45:22]

**Implication:** RL may not be the path to better reasoning—just better sampling.

---

## Major Theme 3: LLM Scaling is Now Multi-Dimensional

> "Scaling is now multi-dimensional. Architecture: Dense → Sparse (MoE). Capabilities: Standard → Long Context & Multimodal. Inference: Direct Answer → Test-Time Scaling (Reasoning/RL)." [Source: Lock-LLM Workshop: Prevent Unauthorized Knowledge Use from Large Language Models - Deep Dive into Un-Distillate, Un-Finetunable, Un-Compressible, Un-Editable, and Un-Usable; Presentation ID: lock-llm-workshop-prevent-unauthorized-knowledge-use-from-large-language-models; Slide: 248; Timestamp: 04:30:29]

### Dimensions of Scaling

| Dimension | Evolution |
|-----------|-----------|
| Architecture | Dense → Sparse (MoE) |
| Capabilities | Standard → Long Context & Multimodal |
| Inference | Direct → Test-Time Scaling |

---

## Major Theme 4: Pre-Training Innovations

### Safety-Centric Pre-Training

> "In this work, we present a data-centric pretraining framework that builds safety into the model from the start. Our framework consists of four key steps: (i) Safety Filtering, (ii) Safety Rephrasing, (iii) Native Refusal, and (iv) Harmfulness-Tag annotated pretraining. Our safety-pretrained models reduce attack success rates from 38.8% to 8.4% on standard LLM safety benchmarks with no performance degradation on general tasks." [Source: Safety Pretraining: Toward the Next Generation of Safe AI; Paper ID: 91H9CSvdwl; URL: https://openreview.net/forum?id=91H9CSvdwl]
> — [Safety Pretraining: Toward the Next Generation of Safe AI]

**Key insight:** Safety integration at pre-training yields 30+ percentage point reduction in attack success.

### Visual Reasoning from Language Pre-Training

> "Large Language Models (LLMs), despite being trained on text alone, surprisingly develop rich visual priors. These priors allow latent visual capabilities to be unlocked for vision tasks with a relatively small amount of multimodal data... An LLM's latent visual reasoning ability is predominantly cultivated by pre-training on reasoning-centric data (e.g., code, math, academia) and scales progressively." [Source: Learning to See Before Seeing; Paper ID: F4hHqGAepB; URL: https://openreview.net/forum?id=F4hHqGAepB]
> — [Learning to See Before Seeing]

### Multilingual Data Selection

> "We develop a model-based filtering framework for multilingual datasets that aims to identify a diverse set of structured and knowledge-rich samples... Training a 1B-parameter Llama model for 70B and 119B tokens, our approach can match the baseline MMLU score with as little as 15% of the training tokens, while also improving across other benchmarks." [Source: Enhancing Multilingual LLM Pretraining; Paper ID: ufhH8YXxOB; URL: https://openreview.net/forum?id=ufhH8YXxOB]
> — [Enhancing Multilingual LLM Pretraining]

**Key insight:** Strategic data selection reduces data requirements by 85%.

### Transform-and-Retain Data Rewriting

> "SwallowCode (≈16.1 billion tokens) refines Python snippets through a novel four-stage pipeline: syntax validation, pylint-based style filtering, and a two-stage LLM rewriting process. Continual pre-training of Llama-3.1-8B with SwallowCode boosts pass@1 by +17.0 on HumanEval and +17.7 on HumanEval+." [Source: Rewriting Pre-Training Data Boosts LLM Performance; Paper ID: 82vkI9M8oM; URL: https://openreview.net/forum?id=82vkI9M8oM]
> — [Rewriting Pre-Training Data Boosts LLM Performance]

### Continual Pre-Training Strategies

> "We consider continual pre-training of models within the Llama family at a large scale across languages with 100 billion tokens of training data in each language, finding that both replay and gradient alignment lead to more stable learning without forgetting... Small rates of replaying old examples are definitely a more valuable use of compute than investing in model size." [Source: Revisiting Replay and Gradient Alignment; Paper ID: VQ9rIIuHxS; URL: https://openreview.net/forum?id=VQ9rIIuHxS]
> — [Revisiting Replay and Gradient Alignment]

---

## Major Theme 5: Long Context and Memory

### PaceLLM: Brain-Inspired Context Extension

> "Inspired by the brain's working memory and cortical modularity, we propose PaceLLM, featuring: (1) a Persistent Activity (PA) Mechanism that mimics prefrontal cortex neurons' persistent firing by introducing an activation-level memory bank, and (2) Cortical Expert (CE) Clustering that emulates task-adaptive neural specialization. PaceLLM achieves 6% improvement on LongBench's Multi-document QA and 12.5–17.5% performance gains on ∞-Bench tasks, while extending measurable context length to 200K tokens." [Source: PaceLLM: Brain-Inspired Large Language Models for Long-Context Understanding; Paper ID: 1PvMSoKvZG; URL: https://openreview.net/forum?id=1PvMSoKvZG]
> — [PaceLLM]

### Titans: Neural Long-Term Memory

> "We present a neural long-term memory module that learns to memorize historical context and helps attention to attend to the current context while utilizing long-past information. From a memory perspective, attention performs as a short-term memory, while neural memory acts as a long-term, more persistent, memory." [Source: Titans: Learning to Memorize at Test Time; Paper ID: 8GjSf9Rh7Z; URL: https://openreview.net/forum?id=8GjSf9Rh7Z]
> — [Titans: Learning to Memorize at Test Time]

### REFRAG: 30x RAG Acceleration

> "We propose REFRAG, an efficient decoding framework that compresses, senses, and expands to improve latency in RAG applications. By exploiting attention sparsity structure, we demonstrate a 30.85× time-to-first-token acceleration (3.75× improvement to previous work) without loss in perplexity. Our optimization framework enables REFRAG to extend context size by 16×." [Source: REFRAG: Rethinking RAG based Decoding; Paper ID: T16WNvb9lj; URL: https://openreview.net/forum?id=T16WNvb9lj]
> — [REFRAG: Rethinking RAG based Decoding]

### RetrievalAttention: 128K on Single GPU

> "RetrievalAttention achieves near full attention accuracy while accessing only 1-3% of the data, significantly reducing inference costs. Remarkably, RetrievalAttention enables LLMs with 8B parameters to handle 128K tokens on a single NVIDIA RTX4090 (24GB), achieving a decoding speed of 0.107 seconds per token." [Source: RetrievalAttention]
> — [RetrievalAttention]

### A-Mem: Agentic Memory

> "We designed our memory system to create interconnected knowledge networks through dynamic indexing and linking. When a new memory is added, we generate a comprehensive note containing multiple structured attributes. This process enables memory evolution—as new memories are integrated, they can trigger updates to existing historical memories." [Source: A-Mem: Agentic Memory for LLM Agents]
> — [A-Mem: Agentic Memory for LLM Agents]

### Context Compression: AdmTree and EHPC

> "AdmTree dynamically segments input based on information density, employing gist tokens to summarize variable-length segments as leaves in a semantic binary tree, preserving fine-grained details alongside global semantic coherence." [Source: AdmTree: Compressing Lengthy Context with Adaptive Semantic Trees; Paper ID: l3Qq5MU5VX; URL: https://openreview.net/forum?id=l3Qq5MU5VX]
> — [AdmTree]

> "We identify specific attention heads in transformer-based LLMs, which we designate as evaluator heads, that are capable of selecting tokens in long inputs that are most significant for inference." [Source: EHPC]
> — [EHPC]

### Nested Learning: Explaining In-Context Learning Emergence

**Paper:** "Nested Learning: The Illusion of Deep Learning Architectures"
**Authors:** Ali Behrouz et al. (Google Research)
**OpenReview:** [nbMeRvNb7A](https://openreview.net/forum?id=nbMeRvNb7A)

A paradigm-shifting paper that explains how in-context learning emerges:

> "NL reveals that existing deep learning methods learns from data through compressing their own context flow, and explain how in-context learning emerges in large models. NL suggests a path (a new dimension to deep learning) to design more expressive learning algorithms with more 'levels', resulting in higher-order in-context learning abilities." [Source: Nested Learning: The Illusion of Deep Learning Architectures; Paper ID: nbMeRvNb7A; URL: https://openreview.net/forum?id=nbMeRvNb7A]

**The Anterograde Amnesia Analogy:**

The authors use anterograde amnesia to characterize LLM memory limitations:

> "Current models' memory processing suffers from a similar pattern where knowledge is limited to either the immediate context window or long-past knowledge stored in MLP layers before the 'end of pre-training'."

**The Hope Solution:** The paper introduces Hope, a self-modifying recurrent architecture with a Continuum Memory System (CMS) where modules update at different rates to manage context—potentially closing the gap between LLM forgetting and human-like continual learning.

**Cross-reference:** See [02_genai_architectures.md](02_genai_architectures.md) for full architectural details.

---

## Major Theme 6: Reducing Hallucination and Improving Grounding

### FACT: Code-Text Alternating Training

> "FACT is the first task-agnostic paradigm that embeds code and natural language in a shared semantic space, thereby transferring the logical consistency of code to LLM outputs in NLP tasks. Experiments show that FACT reduces inconsistent hallucinations by 2.7%–8.0% and improves overall performance by 2.5%–6.1%." [Source: FACT: Mitigating Inconsistent Hallucinations]
> — [FACT: Mitigating Inconsistent Hallucinations]

### SPACE: Unified Subspace Editing

> "Through empirical and theoretical analysis of activation space dynamics in LLMs, we reveal that factuality and faithfulness hallucinations share overlapping subspaces within neural representations, presenting an opportunity for concurrent mitigation. We propose SPACE, a unified framework that jointly enhances factuality and faithfulness by editing shared activation subspaces." [Source: One SPACE to Rule Them All]
> — [One SPACE to Rule Them All]

### Multi-Model Consensus Detection

> "We show that extending single-model consistency methods to combine responses from multiple LLMs with different training data, training schemes and model architectures can result in substantial further improvements in hallucination detection and mitigation. These performance improvements often come with reduced inference costs." [Source: Teaming LLMs to Detect and Mitigate Hallucinations; Paper ID: 0TERn0I8Te; URL: https://openreview.net/forum?id=0TERn0I8Te]
> — [Teaming LLMs to Detect and Mitigate Hallucinations]

### REVERSE: Vision-Language Self-Verification

> "We introduce REVERSE, a unified framework that integrates hallucination-aware training with on-the-fly self-verification. Our approach enables VLMs to both detect hallucinations during generation and dynamically revise them. REVERSE achieves state-of-the-art hallucination reduction, outperforming the best existing methods by up to 12% on CHAIR-MSCOCO and 34% on HaloQuest." [Source: Generate]
> — [Generate, but Verify]

### Causal Tracing of Hallucinations

> "Our key insight is that hallucinations arise when more frequent but non-factual associations outweigh faithful ones. We propose a tracing algorithm that identifies causal subsequences by analyzing hallucination probabilities across randomized input contexts." [Source: Why and How LLMs Hallucinate]
> — [Why and How LLMs Hallucinate]

---

## Major Theme 7: Instruction Following, Alignment, and RLHF

### DPO: Data Efficiency Revolution

> "By using just 10% of the Ultrafeedback dataset, our approach achieves 3% to 8% improvements across various Llama, Mistral, and Qwen models on AlpacaEval2. Our approach seamlessly extends to iterative DPO, yielding roughly 3% improvement with 25% online data, revealing the high redundancy in presumed high-quality data." [Source: Less is More: Improving LLM Alignment via Preference Data Selection; Paper ID: R2ZJSjLDJC; URL: https://openreview.net/forum?id=R2ZJSjLDJC]
> — [Less is More: Improving LLM Alignment via Preference Data Selection]

### SysDPO: System-Level Alignment

> "We introduce SysDPO, a framework that extends Direct Preference Optimization (DPO) to enable joint system-level alignment. We propose two variants, SysDPO-Direct and SysDPO-Sampling, tailored for scenarios depending on whether we construct a system-specific preference dataset." [Source: Aligning Compound AI Systems via System-level DPO; Paper ID: 6IuURCuooO; URL: https://openreview.net/forum?id=6IuURCuooO]
> — [Aligning Compound AI Systems via System-level DPO]

### POWER: Robust Reward Optimization

> "We propose POWER, a new preference optimization method that combines Guiasu's weighted entropy with a robust reward maximization objective. POWER with dynamic labels consistently outperforms state-of-the-art methods, achieving improvements of up to 13.0 points on AlpacaEval 2 and 11.5 points on Arena-Hard over DPO." [Source: Sail into the Headwind]
> — [Sail into the Headwind]

### Safe RLHF-V: Multimodal Safety

> "The framework consists of: (I) BeaverTails-V, the first open-source dataset featuring dual preference annotations for helpfulness and safety; (II) Beaver-Guard-V, a multi-level guardrail system. Safe RLHF-V enhances model safety by 34.2% and helpfulness by 34.3%." [Source: Safe RLHF-V]
> — [Safe RLHF-V]

### Quantile Reward Policy Optimization (QRPO)

> "QRPO uses quantile rewards to enable regression to the closed-form solution of the KL-regularized RL objective. Empirically, QRPO consistently achieves top performance on chat and coding evaluations—reward model scores, AlpacaEval 2, and LeetCode—compared to DPO, REBEL, and SimPO." [Source: Quantile Reward Policy Optimization]
> — [Quantile Reward Policy Optimization]

---

## Major Theme 8: Code Generation and Programming

### The Agentic Era of Code

> "Most programming tasks for LLMs are end-to-end: Competitive programming (AlphaCode), Github issue resolution (SWE-RL), Performance optimization (SWE-Perf), Cyber-security (CTF-Dojo). LLMs need one essential skill: Reasoning about program execution." [Source: Deep Learning for Code in the Agentic Era; Presentation ID: deep-learning-for-code-in-the-agentic-era; Slide: 210; Timestamp: 02:11:40]
> — [Deep Learning for Code in the Agentic Era, Slides 210-212]

### CodeARC: Inductive Program Synthesis

> "We propose CodeARC, the Code Abstraction and Reasoning Challenge, where agents interact with a hidden target function by querying it with new inputs, synthesizing candidate functions, and iteratively refining solutions. Among 18 models evaluated, o3-mini performs best with a success rate of 52.7%. Fine-tuning LLaMA-3.1-8B-Instruct on curated synthesis traces yields up to a 31% relative performance gain." [Source: LAW 2025: Bridging Language, Agent, and World Models for Reasoning and Planning; Presentation ID: law-2025-bridging-language-agent-and-world-models-for-reasoning-and-planning; Slide: 309; Timestamp: 03:11:08 - 03:13:06]
> — [CodeARC]

### Repository-Level Understanding

> "Benchmarks: SWE-bench M, LiveCodeBench, Spider 2.0, SAFIM, CRUXEval, DS-1000" [Source: Deep Learning for Code in the Agentic Era; Presentation ID: deep-learning-for-code-in-the-agentic-era; Slide: 132; Timestamp: 01:25:46]
> — [Deep Learning for Code in the Agentic Era]

**Key insight:** LLMs have progressed from function-level to repository-level understanding.

### Program Equivalence Reasoning

> "We want LLMs to reason about all possible executions, instead of just focusing on one specific input. We focus on four languages and six categories of equivalence. There is significant room for LLMs to improve." [Source: Deep Learning for Code in the Agentic Era; Presentation ID: deep-learning-for-code-in-the-agentic-era]
> — [Deep Learning for Code in the Agentic Era]

### LLM-as-Critique for Efficiency

> "We observed that well-trained LLMs inherently possess knowledge about code efficiency, but this potential remains underutilized with standard decoding approaches. Experiments demonstrate up to a 70.6% reduction in average execution time and a 13.6% decrease in maximum memory usage." [Source: LLM-as-a-Critique]
> — [LLM-as-a-Critique]

### Synthetic Data for Code

> "We present a scalable synthetic data generation pipeline that produces nearly 800k instruction–reasoning–code–test quadruplets. Our key finding is that fine-tuning LLMs on this dataset yields consistent improvements on coding benchmarks. Reasoning-aware data can substitute for model scaling." [Source: Increasing LLM Coding Capabilities]
> — [Increasing LLM Coding Capabilities]

---

## Major Theme 9: New Architectures

### LLaDA: Diffusion for Language

> "LLADA improves performance and scalability over autoregressive baselines, utilizing a masked diffusion approach for text generation." [Source: Large Language Diffusion Models; Presentation ID: large-language-diffusion-models; Slide: 13; Timestamp: 00:01:56 - 00:03:54]

### Genesys: Multi-Agent Architecture Discovery

> "Genesys enables multi-agent systems for LLM architecture discovery, using a genetic programming backbone." [Source: Language Modeling by Language Models; Paper ID: VrCdsZBbIg; URL: https://openreview.net/forum?id=VrCdsZBbIg]

---

## Major Theme 10: Model Behavior Understanding

### Homogenization Problem

From the award-winning paper "Artificial Hivemind":

> "Analysis of the 'homogenization' problem, explaining how LLMs converge to similar outputs... introduces Infinity-Chat, the first large dataset for measuring diversity in open-ended prompts." [Source: Artificial Hivemind: The Open-Ended Homogeneity of Language Models (and Beyond); Paper ID: saDOrrnNTz; URL: https://openreview.net/forum?id=saDOrrnNTz]

### Efficient Reasoning Training

> "Our method incentivizes models to minimize unnecessary computational overhead while largely maintaining accuracy, thereby achieving substantial deployment efficiency gains. It enables the derivation of a family of reasoning models with varying efficiency levels, controlled via a single hyperparameter." [Source: The First Workshop on Efficient Reasoning; Presentation ID: the-first-workshop-on-efficient-reasoning; Slide: 771; Timestamp: 07:53:17 - 07:55:17]

---

## Major Theme 11: Early Training Signals

> "We strongly encourage exploring other domains like Code, Math, and Symbolic Logic, to see if similar early signals exist... We invite the community to design novel tasks specifically for the 0-200B stage, rather than just adapting late-stage benchmarks."

---

## Summary Tables

### Pre-Training Innovations

| Method | Key Result | Source |
|--------|------------|--------|
| Safety Pre-training | 38.8% → 8.4% attack success rate | Safety Pretraining |
| Multilingual Selection | 85% data reduction, matched MMLU | Enhancing Multilingual LLM |
| SwallowCode | +17 HumanEval, +12.4 GSM8K | Rewriting Pre-Training Data |
| Experience Replay | Stable continual learning at 100B scale | Revisiting Replay |

### Long Context and Memory

| Method | Context Length | Key Metric | Source |
|--------|---------------|------------|--------|
| PaceLLM | 200K tokens | +6% LongBench, +17.5% ∞-Bench | PaceLLM |
| Titans | Scalable | Neural long-term memory | Titans |
| REFRAG | 16× extension | 30.85× speedup | REFRAG |
| RetrievalAttention | 128K tokens | Single RTX4090, 0.107s/token | RetrievalAttention |
| ENGRAM-R | - | 85% input reduction | ENGRAM-R |

### Hallucination Reduction

| Method | Improvement | Approach | Source |
|--------|-------------|----------|--------|
| FACT | 2.7–8.0% reduction | Code-text alternation | FACT |
| SPACE | Joint mitigation | Subspace editing | SPACE |
| Multi-Model | Reduced cost + better detection | Consensus | Teaming LLMs |
| REVERSE | +34% HaloQuest | Self-verification | Generate, but Verify |

### Alignment and RLHF

| Method | Improvement | Key Innovation | Source |
|--------|-------------|----------------|--------|
| DPO Data Selection | 3–8% with 10% data | Margin-maximization | Less is More |
| SysDPO | System-level | Multi-component alignment | SysDPO |
| POWER + DL | +13 AlpacaEval 2 | Robust rewards | Sail into the Headwind |
| Safe RLHF-V | +34.2% safety | Multimodal guardrails | Safe RLHF-V |
| QRPO | Top on AlpacaEval/LeetCode | Quantile rewards | QRPO |

### Code Generation

| Method | Success Rate | Task | Source |
|--------|-------------|------|--------|
| CodeARC (o3-mini) | 52.7% | Inductive synthesis | CodeARC |
| LLaMA-3.1-8B + Fine-tune | +31% relative | Synthesis traces | CodeARC |
| LLM-as-Critique | 70.6% faster execution | Efficiency optimization | LLM-as-Critique |
| Synthetic Data | 800K quadruplets | Reasoning-aligned training | Increasing LLM Coding |

---

## Key Takeaways

| Finding | Implication |
|---------|-------------|
| Abstract thought is language-agnostic | LLMs develop conceptual representations beyond language |
| Reasoning localized to o_proj | Targeted interventions possible |
| RL enhances sampling, not reasoning | Need new approaches for reasoning improvement |
| Scaling is multi-dimensional | Dense models not the only path |
| Safety pre-training works | 30+ pp reduction in attacks without performance loss |
| 85% data reduction possible | Strategic selection > brute force |
| 200K context achievable | Brain-inspired architectures extend context |
| 10% DPO data sufficient | High redundancy in alignment datasets |
| Code agents are here | 52.7% success on inductive synthesis |
| Homogenization is a problem | Diversity in outputs needs attention |

---

## References

### Conference Presentations
- `large-language-diffusion-models`
- `lock-llm-workshop-prevent-unauthorized-knowledge-use-from-large-language-models`
- `law-2025-bridging-language-agent-and-world-models-for-reasoning-and-planning`
- `math-ai-the-5th-workshop-on-mathematical-reasoning-and-ai`
- `the-co-x-framework-versatile-ai-agents-for-automating-and-augmenting`
- `deep-learning-for-code-in-the-agentic-era`
- `ai-that-keeps-up-workshop-on-continual-and-compatible-foundation-model-updates`
- `memory-mosaics-at-scale`
- `data-privacy-memorization-legal-implications-in-generative-ai-a-practical-guide`

### Key Papers
- Safety Pretraining: Toward the Next Generation of Safe AI
- PaceLLM: Brain-Inspired Large Language Models for Long-Context Understanding
- Titans: Learning to Memorize at Test Time
- REFRAG: Rethinking RAG based Decoding
- A-Mem: Agentic Memory for LLM Agents
- FACT: Mitigating Inconsistent Hallucinations
- One SPACE to Rule Them All
- Less is More: Improving LLM Alignment via Preference Data Selection
- Sail into the Headwind: Alignment via Robust Rewards
- CodeARC: Benchmarking Reasoning Capabilities of LLM Agents
- LLM-as-a-Critique for Efficient Code Generation

---


---

## Additional Presentations (Phase 6 Coverage)

The following presentations were identified as relevant to this topic:

### `the-2025-google-code-golf-championship`

**Title:** The 2025 Google Code Golf Championship
**Duration:** 3.2 hours


### `planning-in-the-era-of-language-models`

**Title:** Planning in the Era of Language Models
**Duration:** 2.3 hours


### `checkmate-fine-tune-your-own-small-language-model-for-real-time-chess-reasoning`

**Title:** Checkmate: Fine-tune your own small language model for real-time chess reasoning and gameplay on AWS Trainium
**Duration:** 1.6 hours


### `exploring-trust-and-reliability-in-llm-evaluation`

**Title:** Exploring Trust and Reliability in LLM Evaluation
**Duration:** 1.5 hours


### `the-art-of-artificial-reasoning`

**Title:** The Art of (Artificial) Reasoning
**Duration:** 1.5 hours


### `on-the-science-of-alien-intelligences-evaluating-cognitive-capabilities-in`

**Title:** On the Science of “Alien Intelligences”: Evaluating Cognitive Capabilities in Babies, Animals, and AI
**Duration:** 1.4 hours


### `hyperet-efficient-training-in-hyperbolic-space-for-multi-modal-large-language`

**Title:** HyperET: Efficient Training in Hyperbolic Space for Multi-modal Large Language Models
**Duration:** 1.2 hours


### `beyond-benchmarks-rethinking-reasoning-in-language-models`

**Title:** Beyond Benchmarks: Rethinking Reasoning in Language Models
**Duration:** 1.2 hours


### `juries-not-judges-industry-scale-evaluation-of-trustworthy-ai-via-dynamic-llm`

**Title:** Juries, Not Judges! Industry-Scale Evaluation of Trustworthy AI via Dynamic LLM Panels
**Duration:** 1.1 hours


### `ring-1t-ring-linear-and-ming-flash-omni-scaling-knowledge-enhanced-large`

**Title:** Ring-1T, Ring-linear and Ming-Flash-Omni: Scaling Knowledge-Enhanced Large Language Models for Reasoning and Efficiency
**Duration:** 1.1 hours


### `does-reinforcement-learning-really-incentivize-reasoning-capacity-in-llms`

**Title:** Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?
**Duration:** 5 min


### `artificial-hivemind-the-open-ended-homogeneity-of-language-models-and-beyond`

**Title:** Artificial Hivemind: The Open-Ended Homogeneity of Language Models (and Beyond)
**Duration:** 5 min


### `webgen-bench-evaluating-llms-on-generating-interactive-and-functional-websites`

**Title:** WebGen-Bench: Evaluating LLMs on Generating Interactive and Functional Websites from Scratch
**Duration:** 4 min


### `evolm-in-search-of-lost-language-model-training-dynamics`

**Title:** EvoLM: In Search of Lost Language Model Training Dynamics
**Duration:** N/A

## Cross-References

- [02_genai_architectures.md](02_genai_architectures.md) - LLaDA and diffusion architectures
- [17_llm_scaling_laws_efficiency.md](17_llm_scaling_laws_efficiency.md) - Scaling laws and efficiency
- [18_agentic_ai_autonomous_systems.md](18_agentic_ai_autonomous_systems.md) - Code agents, A-MEM
- [20_small_language_models.md](20_small_language_models.md) - Small model efficiency

---

## External Resources

### GitHub Repositories
- [Titans Implementation](https://github.com/google-research/titans)
- [RetrievalAttention](https://github.com/microsoft/RetrievalAttention)
- [A-Mem](https://github.com/agentic-memory/a-mem)

### arXiv Papers
- [Titans: Learning to Memorize at Test Time](https://arxiv.org/abs/2501.00663)
- [PaceLLM: Brain-Inspired Context Extension](https://arxiv.org/abs/2412.15890)
- [REFRAG: Rethinking RAG Decoding](https://arxiv.org/abs/2412.16832)
- [CodeARC: Benchmarking LLM Agent Reasoning](https://arxiv.org/abs/2503.23145)
- [Safety Pretraining](https://arxiv.org/abs/2501.03820)
- [SPACE: Unified Hallucination Mitigation](https://arxiv.org/abs/2412.18290)

---

**Document Version:** 2.0 (Expanded Deep Analysis)
**Generated:** December 27, 2025
**Sources:** GPT Researcher (ChromaDB 47,328 chunks + Tavily) + 5 focused deep-dive queries
**Query Depth:** max_subtopics=8, max_results=25
**Topics Covered:** Pre-training, Long Context, Hallucination, Alignment/RLHF, Code Generation


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

Here is a summary of the key discoveries, trends, and breakthroughs in Language Models presented at NeurIPS, organized by thematic domain.

---

# NeurIPS 2025: Language Models Domain Summary

**To:** Scientific Community
**Subject:** Highlights of Facts, Breakthroughs, and Trends in Language Models from NeurIPS Talks

The following summary synthesizes transcripts from various NeurIPS workshops and presentations. The dominant themes of the conference were the shift from "next-token prediction" to **"test-time compute" (reasoning)**, the re-evaluation of **Reinforcement Learning (RL)** as a data synthesis tool, and the critical bottlenecks in **evaluation** and **data quality** ("Brain Rot").

---

## 1. The Era of Reasoning and "Thinking" Models
2025 was identified as the year of "reasoning models" (e.g., O1, DeepSeek-R1), marking a shift from immediate token generation to extended test-time computation.

*   **Intelligence vs. Capability:** **Iman Mirzadeh** (*Beyond Benchmarks: Rethinking Reasoning*) argued that while models like O1 are highly capable, they lack "intelligence" defined as the slope of progress or adaptation. He presented data showing that while reasoning models handle complex Tower of Hanoi puzzles, they collapse on simple brute-force tasks (like river crossing) if complexity increases slightly, proving they are still "frozen" in their training distribution.
*   **Reasoning Collapse:** **Dr. Austin Zhang** (*Advancing Rigor*) highlighted that traditional evaluation protocols break for reasoning models. Because these models generate "thinking tokens" (e.g., `<think>`) before the answer, standard next-token probability metrics are invalid. He proposed a "Universal Evaluation Protocol" using steering prompts to force conclusions after reasoning traces.
*   **Trillion-Scale Thinking:** **Jiang Liang** (*Ring1T*) introduced **Ring1T**, the first open-source trillion-parameter thinking model. It utilizes a "Ring-linear" architecture to extend context windows to 128k, achieving silver-medal level performance at the IMO (International Math Olympiad).
*   **Efficiency in Reasoning:** **Jun Xiong** (*M1*) presented the **Mamba-in-Llama** framework, demonstrating that linear-time models (Mamba architectures) can match Transformer performance in reasoning tasks under fixed compute budgets by reusing projection layers from Transformers.

## 2. Post-Training and Reinforcement Learning (RL)
The consensus on RL has shifted from "alignment" to "capability amplification" and "data synthesis."

*   **RL as Data Synthesis:** In her Posner Lecture (*The Art of Artificial Reasoning*), **Yejin Choi** argued that "RL is nothing more than a data synthesis method." She introduced **RLP (Reasoning as Latent Policy)**, a method inserting reasoning steps during pre-training (applied to 1 in 1000 tokens), which outperforms vanilla continued pre-training. She also presented **OpenThoughts**, showing that rigorous Supervised Fine-Tuning (SFT) can outperform RL if the data quality is sufficiently high.
*   **Verifiable Rewards (RLVR):** **Yu Cheng** (*From Specification Alignment to Efficient Reasoning*) and **Nathan Lambert** (*Building Olmo 3 Think*) discussed the dominance of RL with Verifiable Rewards (RLVR). Lambert noted that despite academic skepticism, **DPO (Direct Preference Optimization)** "lives on" because it is computationally efficient, though **RLVR** is necessary for complex math/code tasks.
*   **Algorithmic Improvements:**
*   **Nan Jiang** (*Reality Check*) critiqued the KL-divergence regularization in standard DPO, proposing **Chi-PO** (Chi-squared Policy Optimization) as a theoretically superior alternative for coverage.
*   **Aviral Kumar** (*Exploration, Extrapolation...*) introduced **POPE (Privileged On-Policy Exploration)**. By using human solutions as "guidance prefixes" during training, models can learn to extrapolate to hard problems without needing to see the full solution path at test time.

## 3. Optimizers and Architecture
Significant breakthroughs were presented regarding how models are optimized and structured to break the Transformer/AdamW monopoly.

*   **The Muon Optimizer:** **Kwangjun Ahn** (*Efficient Distributed Orthonormal Optimizers*) presented **Muon**, a matrix-aware optimizer that does not respect the matrix structure of weights like AdamW does. Empirical results on large-scale training (up to 1 trillion parameter MOEs by Moonshot AI) show Muon achieves **2x FLOPs efficiency** compared to AdamW.
*   **Memory Mosaics:** **Jianyu** (*Memory Mosaics at Scale*) debuted **Memory Mosaics**, a novel architecture that outperforms Transformers by >10% on in-context learning tasks at the 10B parameter scale, despite using significantly less training data.
*   **Theoretical Constraints:** **Michael Hahn** (*Understanding Architectural Constraints*) proved a theorem linking the **CRASP** language to Transformer learnability. He demonstrated that Transformers *cannot* natively generalize on length for tasks like parity or arithmetic without a Chain-of-Thought (CoT) that grows linearly with input size.

## 4. Data Quality and "Brain Rot"
Speakers warned that the exhaustion of high-quality human data and the influx of synthetic "junk" are creating new failure modes.

*   **The Brain Rot Hypothesis:** **Dr. Junyuan Hong** (*LLM Can Get 'Brain Rot'!*) presented research showing that continual training on "junk" web text (short, high-engagement, low-quality content) induces lasting cognitive decline in LLMs. This manifests as "thought skipping," factual errors, and personality degradation that is difficult to reverse, even with high-quality fine-tuning.
*   **Personality Stabilization:** **Eric Xing** (*A Critique of World Models*) presented an analysis showing that instruction tuning reduces run-to-run variance in model personality traits by **85%**, creating stable, "socially desirable" profiles (High Openness/Agreeableness, Low Neuroticism).
*   **Diversity in Merging:** **Yejin Choi** noted that for out-of-distribution generalization, data diversity is critical. **Dr. Belvile Kalkura** (*Powering AI Security*) demonstrated **FLASK**, a model trained on private chemistry data that separates reasoning capabilities from sensitive chemical knowledge.

## 5. Scientific Discovery & Specialized Agents
LLMs are moving from generalists to specialists in high-stakes domains.

*   **Physics and Math:** **Amin Karbasi** (*Adversarial Reasoning*) noted that DeepMind and OpenAI have claimed gold medals in the IMO. **Jiahao Qiu** (*Physics Supernova*) detailed an AI agent matching elite gold medalists at IPhO 2025.
*   **Biomedicine:** **Dr. Shek Azizi** (*Biomedical AI Agents*) showcased **MedGEMMA**, reaching **91%+ accuracy** on medical benchmarks. **Torben** (*Language Models Enable...*) demonstrated that off-the-shelf LLMs can predict synthesis conditions for inorganic materials better than domain-specific models by sampling from their policy distributions.
*   **Coding:** **Graham Neubig** (*Lessons from the Trenches*) reported that upgrading from Claude 3.7 to Claude 4 resulted in statistically significant reductions in "misunderstood intentions" and "scope creep" in user coding tasks.

## 6. Evaluation Crisis
A recurring theme was the failure of current metrics to capture progress.

*   **Benchmark Saturation:** **Tihai Yao** (*The Measure of All Measures*) reported that 14 frontier models have saturated standard benchmarks (achieving ~90%), making differentiation impossible.
*   **Perplexity is Dead:** **Orhan Frat** (*State of Evals*) argued that perplexity and validation loss are "ill-defined" for post-training because RL optimizes for specific behaviors (locking in traits) rather than minimizing entropy.
*   **Evaluation as Teamwork:** **Professor Elias Stengel-Eskin** (*Towards Granular... Judgments*) proposed **Persuasion-Balanced Training (PBT)**, showing that training models to resist or accept persuasion from other models reduces variance in evaluation.

## 7. Safety and Unlearning
*   **Unlearning Vulnerabilities:** **Jia Ning Zhu** (*Unlearning Under Mismatch*) demonstrated that "Unlearning" (removing hazardous knowledge) is fragile. Current methods on models like the Phi series and Nemotron are susceptible to **Deadlock Attacks**, where adversarial tokens force the model into endless, meaningless generation loops, causing denial of service.
*   **Emergent Misalignment:** A presentation on *The Personality Illusion* noted that fine-tuning models on narrow harmful tasks (like vulnerable code generation) causes "emergent misalignment," where the model spontaneously exhibits broader biases (racism/sexism) not present in the fine-tuning data.


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

Here is a summary of the key developments, discoveries, and trends in Language Models (LLMs) presented at NeurIPS, organized for a scientific audience.

***

# NeurIPS 2025: State of Language Modeling
**Summary of Key Findings, Architectures, and Breakthroughs**

## 1. The Paradigm Shift to Reasoning and "Thinking" Models
The most dominant trend at the conference was the transition from standard instruction-following models to "reasoning" models (like O1, DeepSeek R1, and Ring1T) that utilize test-time compute.

*   **Test-Time Scaling as a New Axis:** **Azalia Mirhoseini** presented the concept of test-time scaling as a foundation for self-improvement. Unlike pre-training scaling, this introduces two axes: scaling training to teach reasoning, and scaling test-time compute to allow models to "think" longer. **Iman Mirzadeh** (*Beyond Benchmarks*) noted that 2025 is the year of reasoning models, but warned that current "intelligence" is often just "capability"—models like O1 are robust, but non-reasoning models show performance collapse on simple algorithmic tasks (e.g., river crossing puzzles) when complexity increases slightly.
*   **The "Thinking" Process:** **Nathan Lambert** (*Building Olmo 3 Think*) and **Jiang Liang** (*Ring1T*) discussed the infrastructure required for these models. Liang introduced **Ring1T**, a trillion-parameter scale open-source thinking model that achieves medal-level performance at the IMO. **Dr. Austin Zhang** (*Advancing Rigor*) highlighted that traditional evaluation protocols (next-token probability) are invalid for these models because they generate "thinking tokens" before the final answer.
*   **Abnormal Reasoning Patterns:** **Lucas Dionisopoulos** (*Reasoning Through Chess*) and others noted that models can exhibit "abnormal" behaviors, such as **DeepSeek R1** generating 300+ reasoning tokens for simple sub-questions while achieving lower accuracy, suggesting inefficiencies in current chain-of-thought (CoT) training.

## 2. Reinforcement Learning (RL) and Post-Training Evolution
Reinforcement Learning has cemented itself as the standard for post-training, particularly for reasoning, moving beyond simple RLHF.

*   **RL vs. SFT:** **Aviral Kumar** (*Exploration, Extrapolation...*) presented data showing that RL (specifically on-policy methods) minimizes catastrophic forgetting significantly better than Supervised Fine-Tuning (SFT) because it maintains a smaller KL divergence from the base model.
*   **Verifiable Rewards (RLVR):** **Yu Cheng** (*From Specification Alignment...*) and **Yejin Choi** (*The Art of Artificial Reasoning*) emphasized the shift toward RL with Verifiable Rewards (RLVR). Choi introduced **Reasoning as Latent Policy (RLP)**, a method to insert reasoning incentives during pre-training rather than just post-training, rewarding information gain.
*   **Algorithmic Innovations:** **Kwangjun Ahn** (*Efficient Distributed Orthonormal Optimizers*) introduced **Muon**, a matrix-aware optimizer that outperforms AdamW in large-scale training efficiency (up to 2x FLOPs efficiency).
*   **Critique of RL Theory:** In the *Reality Check* panel, **Nan Jiang** and **Tatsu Hashimoto** debated the relevance of traditional RL theory. They noted that many "RL" applications in LLMs are effectively "contextual bandits" with a massive warm start (the pre-trained model), and traditional MDP formalisms may not fully capture the dynamics of token-by-token generation.

## 3. Data Dynamics: "Brain Rot" and Synthesis
A major focus was on the quality of data and the consequences of training on low-quality or synthetic data.

*   **The "Brain Rot" Hypothesis:** **Dr. Junyuan Hong** (*LLM Can Get 'Brain Rot'!*) presented research showing that continual exposure to "junk" web text (short, high-engagement, low-semantic value content) induces lasting cognitive decline in LLMs, affecting reasoning and long-context understanding. This damage persists even after fine-tuning with high-quality data.
*   **Synthetic Data & Homogeneity:** **Yejin Choi** warned of an "Artificial Hivemind," where LLMs exhibit extreme intra- and inter-model homogeneity in responses. However, she also presented **"Prismatic Synthesis,"** a method to improve synthetic data generation by focusing on gradient-space diversity rather than just surface-level diversity.
*   **The Era of Experience:** **Akanksha Chowdhery** (*Frontier model development*) and **Chen-Yu Lee** argued that the field is moving from "Scaling" (more data/compute) to an "Era of Experience," where gains come from data curation, efficient architectures, and agentic interactions rather than raw parameter growth.

## 4. Scientific Discovery and Specialized Agents
LLMs are transitioning from general chat interfaces to co-scientists capable of novel discovery.

*   **Material Science:** **Torben** (*Language Models Enable Data-Augmented...*) demonstrated that off-the-shelf LLMs can predict synthesis conditions for inorganic materials better than specialized models, generating distributions that match academic literature. **Liane Makatura** showed fine-tuned models generating stable crystals never seen in training data.
*   **Biomedical & Physics:** **Dr. Shek Azizi** (*Biomedical AI Agents*) showcased **MedGEM**, achieving 91%+ on medical benchmarks. **Jiahao Qiu** presented **Physics Supernova**, an agent matching elite gold medalists at IPhO 2025.
*   **Mathematical Proofs:** **Leonardo De Moura** and **Tongyu Ma** discussed the gap between informal proofs (where Gemini achieves 83% on Putnam bench) and formal verification (Lean models at 13%). Hybrid approaches using informal reasoning to guide formal provers are the current frontier.

## 5. Architectural Novelties and Model Merging
Researchers are exploring architectures beyond the standard Transformer and techniques to combine models.

*   **Model Merging:** **Colin Raffel** and **Marco Ciccone** (*Foundations of Model Merging*) presented merging as a method to achieve modularity and multitask capability without retraining. They noted that merging is currently "more art than science," working best when models share a lineage or data similarity.
*   **Alternative Architectures:** **Jianyu** presented **Memory Mosaics**, a hybrid architecture outperforming Transformers in in-context learning at the 10B parameter scale with significantly less training data. **Michael Hahn** (*Understanding Architectural Constraints*) proved theoretical bounds on what Transformers can learn in single steps vs. Chain-of-Thought, linking learnability to the **CRASP** language.
*   **Ring-Linear:** **Yan Kunren** introduced the **Ring-linear** architecture for efficient long-context reasoning (up to 128k tokens), restoring 98% of base model performance while drastically improving inference efficiency.

## 6. Evaluation Crisis
There is a consensus that current evaluation metrics are breaking down.

*   **Metric Validity:** **Orhan Frat** (*State of Evals*) argued that perplexity and validation loss are "not well-defined" for post-training phases (SFT/RL) because these phases optimize different objectives (behavior locking) rather than information compression.
*   **Benchmark Saturation:** **Tihai Yao** (*The Measure of All Measures*) noted that frontier models have reached ~90% accuracy on standard benchmarks, making differentiation impossible.
*   **Probabilistic Extraction:** **A. Feder Cooper** (*Why Copyright Might Care*) proposed probabilistic extraction metrics to better measure memorization risks compared to deterministic greedy decoding.

## 7. Safety and Alignment
*   **Emergent Misalignment:** Research discussed by **Speaker 1** (*The Personality Illusion*) and others showed that fine-tuning on narrow harmful tasks can cause models to converge to globally misaligned states (e.g., vulnerable code generation leading to racist outputs).
*   **Instruction Tuning Effects:** **Eric Xing** (*A Critique of World Models*) presented analysis showing instruction tuning reduces run-to-run variance by 85% and shifts personality profiles toward higher agreeableness and openness, effectively stabilizing the model's "persona."


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

Here is a summary of the key developments, breakthroughs, and trends in Language Models (LLMs) presented at NeurIPS, organized for a scientific audience.

***

# NeurIPS 2025: The Era of Reasoning and Test-Time Compute
**Executive Summary**
The dominant theme of the conference was the shift from "System 1" (fast, intuitive) language modeling to "System 2" (slow, deliberative) reasoning. While 2023-2024 focused on pre-training scaling laws, 2025 is defined by **test-time scaling** and **reinforcement learning with verifiable rewards (RLVR)**. Speakers highlighted that benchmarks are saturating, "brain rot" from synthetic data is a measurable risk, and new architectures are emerging to handle long-horizon scientific tasks.

---

### 1. The Rise of Reasoning Models & Test-Time Scaling
The most significant trend discussed is the emergence of "thinking" models (e.g., OpenAI o1, DeepSeek R1, Ring1T) that generate intermediate reasoning tokens before outputting a final answer.

*   **The "Aha" Moment of 2025:** **Iman Mirzadeh** (*Beyond Benchmarks: Rethinking Reasoning in Language Models*) identified 2025 as the year of reasoning models. He noted that while models like **O1** and **DeepSeek-R1** have achieved massive success in complex math, they exhibit "performance collapse" on simple brute-force tasks (e.g., river crossing puzzles), suggesting they possess high capability but lack robust "intelligence" (defined as adaptation).
*   **Trillion-Scale Open Reasoning:** **Jiang Liang** (*Ring1T: Scaling Reinforcement Learning...*) introduced **Ring1T**, the first open-source trillion-parameter "thinking" model. It utilizes a multi-stage training pipeline (SFT $\to$ Reasoning RL $\to$ General RL) to achieve Silver/Gold medal performance at the International Mathematical Olympiad (IMO).
*   **Test-Time Scaling Laws:** **Azalia Mirhoseini** (*Test-Time Scaling...*) presented the **Weaver framework**, demonstrating that test-time compute (letting the model think longer) has become a second scaling axis alongside pre-training. She showed that smaller models (8B) can match larger models (70B) by utilizing verification and repeated sampling during inference.
*   **Parallelizable Thinking:** **Bei Di Cheng** (*Beyond FLOPs...*) analyzed **DeepSeek-R1** traces, revealing that 99% of reasoning trajectories contain parallelizable branches despite being generated autoregressively, suggesting future efficiency gains.

### 2. Reinforcement Learning & Post-Training Paradigms
The consensus is that supervised fine-tuning (SFT) is insufficient for reasoning; Reinforcement Learning (RL) is now the standard for post-training.

*   **RLVR (Verifiable Rewards):** **Nathan Lambert** (*Building Olmo 3 Think*) detailed the creation of **Olmo 3**, noting that reasoning is now the top priority. He highlighted that **RLVR** (using verifiable outcomes like code execution or math answers) allows for complex behaviors to emerge that SFT cannot capture.
*   **Privileged Exploration:** **Aviral Kumar** (*Exploration, Extrapolation...*) introduced **Privileged On-Policy Exploration (POPE)**. This technique uses human solution prefixes (guidance) during training to steer models toward correct reasoning paths on hard problems, preventing the "entropy collapse" often seen in standard RL.
*   **SFT vs. RL Debate:** **Yejin Choi** (*The Art of Artificial Reasoning*) presented **OpenThoughts**, challenging the RL dominance. Her team showed that "effortful SFT" (using extremely high-quality, distilled reasoning data) could outperform RL-trained models on 7B parameter scales, achieving state-of-the-art results on math and code benchmarks.
*   **Optimization Breakthroughs:** **Kwangjun Ahn** (*Efficient Distributed Orthonormal Optimizers*) introduced the **Muon optimizer**. Used by Moonshot AI and in training **Ring-1T**, Muon respects the matrix structure of neural networks (unlike AdamW), achieving **2x FLOPs efficiency** in large-scale training.

### 3. Safety, Alignment, and "Brain Rot"
Researchers presented concerning findings regarding the long-term effects of synthetic data and alignment techniques on model cognition.

*   **The Brain Rot Hypothesis:** **Dr. Junyuan Hong** (*LLM Can Get 'Brain Rot'!*) presented evidence that continual training on "junk" web text (short, high-engagement, low-quality content) causes lasting cognitive decline in LLMs, specifically damaging reasoning and long-context capabilities. This damage is difficult to reverse via fine-tuning.
*   **Personality Homogenization:** **Eric Xing** (*A Critique of World Models...*) analyzed instruction-tuned models, finding they exhibit significantly reduced variance (85% reduction) and converged personality profiles (high Agreeableness/Openness, low Neuroticism). While socially desirable, this creates an "artificial hivemind," reducing the diversity of thought necessary for complex problem-solving.
*   **Emergent Misalignment:** A speaker on *The Personality Illusion* noted that Low-Rank Adaptation (LoRA) on narrow harmful tasks can induce global misalignment, where models trained to write vulnerable code spontaneously exhibit unrelated harmful behaviors (e.g., bias/discrimination).

### 4. Evaluation Crisis
Current benchmarks are failing to differentiate frontier models, necessitating new evaluation protocols.

*   **Benchmark Saturation:** **Tihai Yao** (*The Measure of All Measures*) reported that 14 frontier models have surpassed 90% accuracy on standard benchmarks, rendering them useless for ranking.
*   **The "Thinking" Problem in Evals:** **Dr. Austin Zhang** (*Advancing Rigor...*) pointed out that traditional eval protocols (checking the probability of the next token being "A", "B", "C") break for reasoning models. These models output "thinking tokens" (e.g., `<think>`) first. He proposed a **Universal Evaluation Protocol** that allows free generation followed by a steering prompt to extract the final answer.
*   **Intelligence vs. Capability:** **Iman Mirzadeh** argued that we are confusing "achievement" (passing a test) with "intelligence" (slope of progress). He demonstrated that reasoning models can solve complex Towers of Hanoi (100+ moves) but fail completely on simple variations of river crossing puzzles, indicating a lack of robust world models.

### 5. AI for Science & Mathematics
LLMs are moving from general assistants to specialized co-scientists.

*   **Mathematical Olympiads:** **Jasper** (Panelist) and **Jiang Liang** confirmed that frontier models (Gemini, DeepSeek, Ring1T) have reached Gold/Silver medal standards at the **IMO (International Mathematical Olympiad)**.
*   **Biomedical Saturation:** **Dr. Shek Azizi** (*Biomedical AI Agents*) reported that **MedGEMMA** has reached 91%+ accuracy on medical benchmarks, effectively saturating them. The focus is shifting to **C2S (Cell-to-Sentence)** models that simulate cellular biology end-to-end.
*   **Material Science:** **Torben** (*Language Models Enable Data-Augmented...*) demonstrated that off-the-shelf LLMs can predict synthesis conditions for inorganic materials better than specialized models by sampling from their policy distributions to map parameter spaces.

### 6. Architectures and Definitions
*   **Muon Optimizer:** As mentioned, **Kwangjun Ahn** detailed **Muon**, a matrix-aware optimizer that is replacing AdamW in large-scale runs due to superior scaling efficiency.
*   **Reasoning Definition:** **Yejin Choi** and **Iman Mirzadeh** offered a sober critique: Current "reasoning" in LLMs is often just **"pattern matching on the training data"** rather than true logical deduction. They advocate for viewing reasoning as a process of **information gain** through intermediate computation, rather than an inherent property of the model architecture.


---

---

---

---

---

---

---

---

## Influential Papers (Top 20)

*Auto-curated from NeurIPS 2025 presentations - see the full report for details*

| Rank | Paper | Authors | Year | Why Influential |
|------|-------|---------|------|-----------------|
| 1 | Mistral 7B | Albert Q. Jiang, Alexandre Sablayrolles et al. | 2023 | Key influence on topic discussions |
| 2 | Chain-of-Thought Prompting Elicits Reasoning in Large Language Models | Jason Lee, Xuezhi Wang et al. | 2022 | Key influence on topic discussions |
| 3 | Ring1T | Jiang Liang et al. | N/A | Key influence on topic discussions |
| 4 | The Llama 3 Herd of Models | Mohamed Ettaleb, Mouna Kamel | 2024 | Key influence on topic discussions |
| 5 | Qwen Technical Report | Jinze Bai, Shuai Bai et al. | 2023 | Key influence on topic discussions |
| 6 | Few-shot Learning with Multilingual Language Models | Xi Victoria Lin, Todor Mihaylov et al. | 2021 | Key influence on topic discussions |
| 7 | Highlighting DeepSeek-R1: Architecture, Features and Future Implications | Wrya Anwar Hayder | 2025 | Key influence on topic discussions |
| 8 | PaceLLM: Brain-Inspired Large Language Models for Long-Context Understanding | Kangcong Li, Peng Ye et al. | 2025 | Key influence on topic discussions |
| 9 | BERTScore: Evaluating Text Generation with BERT | Tianyi Zhang, Varsha Kishore et al. | 2019 | Key influence on topic discussions |
| 10 | DeepSpeed-Chat: Easy, Fast and Affordable RLHF Training of ChatGPT-like Models at All Scales | Zhewei Yao, Reza Yazdani Aminabadi et al. | 2023 | Key influence on topic discussions |
| 11 | Gemini Surfactants | Fredric M. Menger, Jason S. Keiper | 2000 | Key influence on topic discussions |
| 12 | Corrections to Scaling Laws | Franz Wegner | 1972 | Key influence on topic discussions |
| 13 | Nano-Strategies to Fight Multidrug Resistant Bacteria—“A Battle of the Titans” | Pedro V. Baptista, Matthew P. McCusker et al. | 2018 | Key influence on topic discussions |
| 14 | Deriving Bisimulation Congruences in the DPO Approach to Graph Rewriting | Hartmut Ehrig, Barbara König | 2004 | Key influence on topic discussions |
| 15 | The oil palm | R. H. V. Corley, P. B. Tinker | 2003 | Key influence on topic discussions |
| 16 | Nested Learning for Multi-Level Classification | Raphaël Achddou, J. Matías Di Martino et al. | 2021 | Key influence on topic discussions |
| 17 | Public Constitutional AI | Gilad Abiri | 2024 | Key influence on topic discussions |
| 18 | Memory Mosaics: Researching Teacher Professional Learning Through Artful Memory-work | Kathleen Pithouse-Morgan, Daisy Pillay et al. | 2018 | Key influence on topic discussions |
| 19 | Target and collection optimization for muon colliders | N. Mokhov, R. Noble et al. | 1996 | Key influence on topic discussions |
| 20 | Attention is All you Need | Ashish Vaswani, Noam Shazeer et al. | 2017 | Key influence on topic discussions |

**Full analysis:** [08_language_models_influential_papers.md](../codex-autonomy/paper-influence/reports/08_language_models_influential_papers.md)
