# 17 Llm Scaling Laws Efficiency at NeurIPS 2025

<!--
REFLOW_PASS: 2026-02-07T05:11:35.249762
GENERATED: 2026-02-07T04:13:27.569874
TOPIC: 17_llm_scaling_laws_efficiency
GENERATOR: enrich_hyperlinks_hybrid.py (Pass 4.5)
-->

---


COHERENCE_SCORE: 9

---

## Slide 1: Executive Summary: The Shift to Multi-Dimensional Scaling


- Paradigm shift from 'bigger is better' to multi-dimensional scaling (inference, data, architecture)
- [Farseer](https://arxiv.org/abs/2501.04587) scaling law outperforms [Chinchilla](https://arxiv.org/abs/2203.15556) with 433% lower extrapolation error
- Test-time compute (inference) emerges as the new frontier for reasoning gains
- Efficiency breakthroughs achieve 97% performance at 50% sparsity (Tyr-the-Pruner)


*Figure from "Training Compute-Optimal Large Language Models (Chinchilla)", not reproduced in this release.*
*Figure N: Tabulated estimates of compute-optimal scaling. (Top) Fitted power-law exponents a and ...*
<!--
ORIGINAL_NUM: 1
SECTION: Opening
SLIDE_TYPE: section
SOURCE_REFS: Executive Summary, Farseer Paper, Rollout Roulette
FIGURE_NEED: Radar chart comparing Old Paradigm (Parameters) vs New Paradigm (Params, Data, Inference, Arch)
FIGURE_ADDED: assets/figures/slide_01/figure_01_page8.png
SPEAKER_NOTES: NeurIPS 2025 marks a pivot point. We are no longer just scaling parameters. We are scaling inference compute, optimizing architectures, and refining data. The headline is efficiency and 'smart' scaling over brute force.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 2: Agenda


- Refining Pre-Training Laws
- Scaling Inference & Reasoning
- Breaking Architectural Barriers
- Compressing via Sparsity
- Decoding Emergent Capabilities
- Optimizing Systems & Deployment
- Strategic Rules of Thumb

<!--
SLIDE_TYPE: agenda
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 3: Key Metrics & Breakthroughs (NeurIPS 2025)


- Scaling Accuracy: [Farseer](https://arxiv.org/abs/2501.04587) reduces prediction error by 433% vs. [Chinchilla](https://arxiv.org/abs/2203.15556)
- Inference Power: Rollout Roulette achieves o1-level accuracy with just 32 rollouts
- Sparsity: Tyr-the-Pruner retains 97% performance with 50% parameter removal
- VLM Efficiency: CDPruner reduces FLOPs by 95% with 94% accuracy retention

<!--
ORIGINAL_NUM: 2
SECTION: Opening
SLIDE_TYPE: content
SOURCE_REFS: Summary Tables, Key Metrics Achieved
FIGURE_NEED: Grid layout displaying these 4 key metrics with large bold numbers
SPEAKER_NOTES: These are the numbers that define the conference. Note the massive gains in efficiency (sparsity and VLM pruning) and the precision of our new scaling laws.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 4: The New Frontier: Inference-Time Scaling


- Move from static pre-training scaling to dynamic [test-time compute](https://arxiv.org/abs/2408.03314)
- System 2 reasoning: Models 'think' longer to solve harder problems
- Probabilistic sampling (Monte Carlo) outperforms deterministic search
- Budget forcing allows dynamic control over token consumption vs. accuracy


*Figure from "Rollout Roulette: Probabilistic Inference Scaling for LLMs", not reproduced in this release.*
*Figure N: Accuracy as a function of inference budget (number of model generations, log2 scale) fo...*
<!--
ORIGINAL_NUM: 3
SECTION: Opening
SLIDE_TYPE: content
SOURCE_REFS: Part 1.4, Part 1.5, Exhaustive Summary Section 1
FIGURE_NEED: Graph showing Accuracy vs. Inference Compute (Power Law curve)
FIGURE_ADDED: assets/figures/slide_04/figure_05_page6.png
SPEAKER_NOTES: The biggest consensus is that compute spent *during* generation yields predictable gains. This is the 'Unscaling Law' of inference.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 5: Refining Pre-Training Laws


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Advanced Scaling Laws
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 6: Part 1: Advanced Scaling Laws


- Refining Chinchilla
- Farseer Methodology
- Data vs. Parameter Trade-offs
- Novel Laws for Compression and Skills

<!--
ORIGINAL_NUM: 5
SECTION: Advanced Scaling Laws
SLIDE_TYPE: section
SOURCE_REFS: Part 1 Intro
FIGURE_NEED: None
SPEAKER_NOTES: Let's dive into the mathematics of scaling. Chinchilla is no longer the only rule in town.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 7: Chinchilla: Reconfirmed but Refined


- Core compute-optimal prescription remains robust under perturbations
- Serves as a durable blueprint but lacks precision for extrapolation
- New laws focus on reducing the 'extrapolation error' of [Chinchilla](https://arxiv.org/abs/2203.15556)
- Shift from simple power laws to surface-loss construction

<!--
ORIGINAL_NUM: 6
SECTION: Advanced Scaling Laws
SLIDE_TYPE: content
SOURCE_REFS: Part 1.1, Evaluating the Robustness of Chinchilla
FIGURE_NEED: Timeline showing Kaplan (2020) -> Chinchilla (2022) -> Farseer (2025)
SPEAKER_NOTES: Chinchilla isn't wrong, it's just coarse. It withstands scrutiny, but we need higher precision for multi-million dollar training runs.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 8: Farseer: The New SOTA Scaling Law


- Constructs a model loss surface L(N,D) rather than simple power law
- Validated on ~1,000 LLMs and 3 million H100 GPU hours
- Achieves 433% lower extrapolation error than [Chinchilla](https://arxiv.org/abs/2203.15556)
- Allows precise compute allocation predictions for unseen scales

<!--
ORIGINAL_NUM: 7
SECTION: Advanced Scaling Laws
SLIDE_TYPE: content
SOURCE_REFS: Part 1.2, [Farseer](https://arxiv.org/abs/2501.04587) Paper
FIGURE_NEED: 3D Surface plot representation of L(N,D)
SPEAKER_NOTES: Farseer is the major theoretical contribution here. By modeling the loss surface directly, we reduce prediction error by over 400%.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 9: Data vs. Parameter Scaling Trade-offs


- Data importance upgraded: Scale data equally with model size
- Compute-optimal rule: ~20 tokens per parameter
- Retrospective: [GPT-3](https://arxiv.org/abs/2005.14165) (175B) should have trained on ~3.5T tokens
- Implication: Most legacy models were significantly undertrained

<!--
ORIGINAL_NUM: 8
SECTION: Advanced Scaling Laws
SLIDE_TYPE: content
SOURCE_REFS: Part 1.3, Early Training Scientific Knowledge
FIGURE_NEED: Balance scale icon weighing 'Parameters' vs 'Tokens' equally
SPEAKER_NOTES: The rule of thumb is 20 tokens per parameter. If you are training a 1B model, you need 20B tokens for compute optimality.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 10: Novel Laws: Power Lines & LR Annealing


- Power Lines: Precise prediction of optimal weight decay and batch size
- LR Annealing: Models learning rate trajectory to reduce compute
- Enables formulation of scaling laws with significantly less training data
- Optimizes hyperparameter selection before full-scale runs

<!--
ORIGINAL_NUM: 12
SECTION: Advanced Scaling Laws
SLIDE_TYPE: content
SOURCE_REFS: Part 1.7, Power Lines Paper, LR Annealing Paper
FIGURE_NEED: Line graph showing Learning Rate decay curves
SPEAKER_NOTES: These laws are practical tools for engineers. They remove the guesswork from hyperparameter tuning.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 11: Novel Scaling Laws: Sloth & ParScale


- Sloth (SSLaws): Models latent skills to predict cross-family performance
- Benefit: Predicts benchmark results without retraining
- ParScale: Parallel stream scaling for effective parameter use
- ParScale Result: O(log P) effective scaling with 22x less memory

<!--
ORIGINAL_NUM: 11
SECTION: Advanced Scaling Laws
SLIDE_TYPE: content
SOURCE_REFS: Part 1.7, Sloth Paper, ParScale Paper
FIGURE_NEED: Iconography representing 'Latent Skills' and 'Parallel Streams'
SPEAKER_NOTES: We are developing specialized laws. Sloth helps us predict downstream skills, while ParScale optimizes memory usage during scaling.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 12: Scaling Laws for Compressed Models


- Gaussian MSE fitting robustly predicts parameter efficiency
- Directly compares accuracy potential of different compressed formats
- Unified formulation for quantized and pruned models
- Predicts performance degradation before compression is applied

<!--
ORIGINAL_NUM: 13
SECTION: Advanced Scaling Laws
SLIDE_TYPE: content
SOURCE_REFS: Part 1.8, Unified Scaling Laws for Compressed Representations
FIGURE_NEED: Scatter plot showing Compressed Size vs. Predicted Accuracy
SPEAKER_NOTES: We can now predict how a model will perform *after* compression, allowing us to choose the best compression strategy without trial and error.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 13: Scaling Inference & Reasoning


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Inference & Reasoning
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 14: Part 2: Reasoning Mechanisms & Limits


- Fundamental Limits of CoT
- The Faithfulness Problem
- Mechanistic Interpretability (o_proj)
- Efficiency in Reasoning

<!--
ORIGINAL_NUM: 21
SECTION: Inference & Reasoning
SLIDE_TYPE: section
SOURCE_REFS: Part 3 Intro
FIGURE_NEED: None
SPEAKER_NOTES: How do models reason? And more importantly, what are the hard limits of that reasoning?
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 15: Inference Scaling Laws: The 'Rollout Roulette'


- [Monte Carlo sampling](https://arxiv.org/abs/2408.03314) enables dynamic compute allocation per query
- 4-16x better scaling rate than deterministic search
- [Qwen2.5-Math-7B](https://huggingface.co/Qwen/Qwen2.5-Math-7B) achieves o1-level accuracy in 32 rollouts
- Small models with high sampling beat large models with greedy decoding

<!--
ORIGINAL_NUM: 9
SECTION: Inference & Reasoning
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Part 1.5, Rollout Roulette Paper
FIGURE_NEED: Bar chart comparing Qwen-7B (32 rollouts) vs o1-preview
SPEAKER_NOTES: This is crucial: A 7B model can match state-of-the-art reasoning models simply by rolling out 32 possibilities and verifying them.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 16: Thinking-Optimal Scaling


- More thinking (CoT length) is not always better
- Optimal scaled length distribution varies by domain
- Scaling CoT too far can impair performance in specific tasks
- Requires domain-specific tuning of inference compute budgets

<!--
ORIGINAL_NUM: 10
SECTION: Inference & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Part 1.6, Towards Thinking-Optimal Scaling
FIGURE_NEED: Inverted U-curve showing Performance vs. CoT Length
SPEAKER_NOTES: There is a 'Goldilocks' zone for thinking tokens. Infinite chain-of-thought does not yield infinite intelligence; it can introduce noise.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 17: Localization of Reasoning: The o_proj Module


- Reasoning primarily attributed to output projection (o_proj) in MHSA
- o_proj enables logical deduction; other modules handle fluency
- Identified via circuit tracing and ablation studies
- Target for specific optimization and pruning

<!--
ORIGINAL_NUM: 24
SECTION: Inference & Reasoning
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Part 3.3, Who Reasons in the Large Language Models?
FIGURE_NEED: Transformer block diagram highlighting 'o_proj'
SPEAKER_NOTES: We've pinpointed the brain's logic center. It's the output projection in the attention heads. This is where the reasoning happens.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 18: Circuit Tracing: Graph Reasoning Mechanisms


- Two core mechanisms identified: Token Merging & Structural Memorization
- Underlie path reasoning and substructure extraction
- Mechanistic interpretability moves from theory to concrete circuits
- Enables targeted debugging of reasoning failures

<!--
ORIGINAL_NUM: 26
SECTION: Inference & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Part 3.5, Uncovering Graph Reasoning
FIGURE_NEED: Circuit diagram style graphic connecting nodes
SPEAKER_NOTES: We are starting to reverse-engineer the black box. We know exactly how it merges tokens to traverse graphs.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 19: Fundamental Limits of Chain-of-Thought


- Incompressibility: CoT length MUST scale linearly with input for some tasks
- Examples: Parity computation, Sorting (Median), Graph reachability
- Transformers cannot solve these with constant-length reasoning
- Attempting to compress reasoning leads to accuracy collapse

<!--
ORIGINAL_NUM: 22
SECTION: Inference & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Part 3.1, Foundations of Reasoning in Language Models
FIGURE_NEED: Linear graph: Input Complexity vs Required CoT Length
SPEAKER_NOTES: You cannot cheat math. For tasks like sorting or parity, the model needs linear time (tokens) to think. Short CoT will fail.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 20: The CoT Faithfulness Problem


- Models can produce correct answers with invalid reasoning traces
- Training on noisy/corrupted traces can still yield high performance
- Caution: Intermediate tokens may not reflect human-like reasoning
- CoT does not always reflect the model's internal process

<!--
ORIGINAL_NUM: 23
SECTION: Inference & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Part 3.2, Beyond Semantics
FIGURE_NEED: Warning icon over a 'Reasoning Trace' text block
SPEAKER_NOTES: Just because the model says 'Therefore X', doesn't mean it used that logic. Reasoning traces can be post-hoc rationalizations.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 21: Length Generalization Capabilities


- Transformers can learn solution patterns from short chains
- Provably extrapolate to longer chains (Length Generalization)
- Learns sequential reasoning skills scaling with complexity
- Key requirement: Consistent logic patterns in training data

<!--
ORIGINAL_NUM: 25
SECTION: Inference & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Part 3.4, Transformers Provably Learn CoT
FIGURE_NEED: Arrow showing Short Training Data -> Long Inference Capability
SPEAKER_NOTES: Good news: If you train on short math problems, the model can generalize to long ones, provided the underlying logic is consistent.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 22: Measuring Token Waste: Probe-in-the-Middle


- Quantified approach to measure token allocation inefficiency
- Identifies 'over-thinking' (128 tokens used when 20 suffice)
- High variability in CoT training data leads to inefficient allocation
- Goal: Dynamic compute budgets per query difficulty

<!--
ORIGINAL_NUM: 30
SECTION: Inference & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Part 3.8, Probe-in-the-Middle
FIGURE_NEED: Histogram of Token Usage vs Problem Difficulty
SPEAKER_NOTES: We are wasting tokens. Simple problems get long answers. This method quantifies that waste so we can fix it.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 23: Reasoning Efficiency: Certaindex


- Early exit strategy based on answer-level certainty
- Window Size: 3 consecutive answers; Threshold: 1 (all agree)
- Stops processing when consensus is reached
- Reduces compute waste on easy queries

<!--
ORIGINAL_NUM: 28
SECTION: Inference & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Part 3.8, Certaindex Presentation
FIGURE_NEED: Flowchart showing the 'Early Exit' decision logic
SPEAKER_NOTES: Why keep thinking if you're sure? Certaindex checks for consensus in the stream and exits early to save tokens.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 24: Reasoning Efficiency: DeepConf


- Uses token-level confidence to detect low-quality traces
- Aborts reasoning paths that show low probability early
- Reduces token costs by 85% on AIME 2025
- Maintains 99.9% of baseline accuracy

<!--
ORIGINAL_NUM: 29
SECTION: Inference & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary Section 1, M1: Towards Scalable Test-Time Compute
FIGURE_NEED: Pie chart showing 85% cost reduction slice
SPEAKER_NOTES: DeepConf is aggressive. It cuts 85% of the cost by killing bad thoughts before they finish. Almost zero accuracy loss.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 25: Cognitive Tools & External Aids


- Providing 'cognitive tools' boosts [GPT-4](https://openai.com/gpt-4).1 pass@1 from 32% to 53%
- Surpasses [o1-preview](https://openai.com/index/learning-to-reason-with-llms/) on AIME2024 benchmark
- Tools include code interpreters, verifiers, and structured scratchpads
- Externalizes reasoning load to reliable deterministic systems

<!--
ORIGINAL_NUM: 27
SECTION: Inference & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Part 3.6, Eliciting Reasoning with Cognitive Tools
FIGURE_NEED: Bar chart: GPT-4.1 (32%) vs GPT-4.1+Tools (53%)
SPEAKER_NOTES: Don't just ask the model to think. Give it tools. A calculator makes a human smarter; it makes an LLM smarter too.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 26: Synthetic Data for Reasoning: OpenThoughts


- Data 'recipe' (quality/diversity) > Data volume
- OpenThoughts achieves SOTA 7B reasoning via composable skills
- Scaled SFT data size and quality simultaneously
- Proves open models can match proprietary reasoning via data curation

<!--
ORIGINAL_NUM: 31
SECTION: Inference & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary Section 6, OpenThoughts
FIGURE_NEED: Recipe card icon listing 'Quality', 'Diversity', 'Difficulty'
SPEAKER_NOTES: It's not just about more data. It's about the recipe. OpenThoughts proved that 7B models can reason if the data is curated for composable skills.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 27: Breaking Architectural Barriers


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Architecture
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 28: Part 3: Architectural Breakthroughs


- Breaking the Quadratic Barrier
- Hybrid Architectures
- Sparse Attention
- Recurrent Depth


*Figure from "FlashAttention: Fast and Memory-Efficient Exact Attention", not reproduced in this release.*
*Figure N: Overview of FlashAttention. Left: GPU/CPU memory hierarchy showing relative bandwidth a...*
<!--
ORIGINAL_NUM: 32
SECTION: Architecture
SLIDE_TYPE: section
SOURCE_REFS: Part 4 Intro
FIGURE_NEED: None
FIGURE_ADDED: assets/figures/slide_29/figure_01_page2.png
SPEAKER_NOTES: The Transformer is evolving. We are breaking the O(N^2) bottleneck.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 29: Trainable Sparse Attention (VSA)


- Hierarchical granular attention: Coarse block selection -> Fine token attention
- Achieves 87.5% sparsity with no performance loss
- Eliminates 'mixed blocks' that slow down [FlashAttention](https://github.com/Dao-AILab/flash-attention)
- Specifically optimized for video generation workloads


*Figure from "FlashAttention: Fast and Memory-Efficient Exact Attention", not reproduced in this release.*
*Figure N: Performance comparison of dense attention and FlashAttention and the impact of block st...*
<!--
ORIGINAL_NUM: 34
SECTION: Architecture
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary Section 2, Trainable Sparse Attention
FIGURE_NEED: Grid showing Sparse vs Dense attention patterns
FIGURE_ADDED: assets/figures/slide_29/figure_02_page6.png
SPEAKER_NOTES: Sparse attention usually fails on hardware. VSA fixes this by making the sparsity hardware-friendly, achieving nearly 90% sparsity.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 30: Gated Attention Mechanisms


- Gating reduces 'massive activations' and 'attention sinks'
- Stabilizes training at higher learning rates
- Prevents fixed tokens from hoarding attention capacity
- Crucial for stability in very deep or quantized models

<!--
ORIGINAL_NUM: 36
SECTION: Architecture
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary Section 2, Gated Attention Paper
FIGURE_NEED: Schematic of a Gated Attention Unit
SPEAKER_NOTES: Attention sinks are a bug, not a feature. Gating fixes this, allowing for more stable training and better quantization.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 31: Ring-Linear Attention: Hybrid Efficiency


- Combines Softmax attention (quality) with Linear attention (speed)
- Achieves 2.5x throughput at 128k context length
- Keeps KV cache memory constant (O(1) memory complexity)
- Outperforms pure linear or pure softmax approaches

<!--
ORIGINAL_NUM: 33
SECTION: Architecture
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary Section 2, Ring-linear Paper
FIGURE_NEED: Comparison chart: Softmax vs Linear vs Ring-Linear Throughput
SPEAKER_NOTES: Best of both worlds. Linear attention is fast but dumb. Softmax is smart but slow. Ring-Linear hybridizes them for 2.5x speed at long context.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 32: Recurrent Depth: Scaling by Looping


- Scale models by depth (recurrence) rather than width
- Loops the same layers for iterative computation
- Enables O(log N) scaling for regular languages (e.g., parity)
- Self-speculative decoding improves inference memory efficiency

<!--
ORIGINAL_NUM: 35
SECTION: Architecture
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary Section 2, The Promise of Recurrent Depth
FIGURE_NEED: Diagram showing a Recurrent Layer loop vs Standard Stack
SPEAKER_NOTES: Instead of a 100-layer tower, use a 10-layer loop. It saves memory and allows the model to 'think' in loops for harder problems.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 33: Hybrid Architectures: Nemotron-Flash


- Combines Transformer layers with efficient alternatives
- +5.5% average accuracy over [Qwen3](https://qwenlm.github.io/) baselines
- 1.9x lower latency and 45.6x higher throughput
- Ideal for memory-constrained deployment

<!--
ORIGINAL_NUM: 37
SECTION: Architecture
SLIDE_TYPE: content
SOURCE_REFS: Part 5.3, [Nemotron-Flash](https://github.com/NVIDIA/Nemotron)
FIGURE_NEED: Bar chart comparing Throughput: Nemotron-Flash vs Qwen3
SPEAKER_NOTES: Nemotron-Flash proves hybrids win. Massive throughput gains by mixing architecture types.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 34: MoE Compression: DiEP


- Adaptive Mixture-of-Experts compression
- Retains 92% performance with only 50% of experts
- Outperforms other pruning methods by 7.1% on MMLU
- Makes massive MoEs deployable on smaller hardware


*Figure from "DiEP: Adaptive Mixture-of-Experts Compression", not reproduced in this release.*
*Figure N: Overview of a differential-search-based pruning pipeline for Mixture-of-Experts (MoE) n...*
<!--
ORIGINAL_NUM: 38
SECTION: Architecture
SLIDE_TYPE: content
SOURCE_REFS: Part 5.2, DiEP Paper
FIGURE_NEED: Pie chart showing 50% Expert reduction
FIGURE_ADDED: assets/figures/slide_34/figure_02_page4.png
SPEAKER_NOTES: MoEs are huge. DiEP cuts them in half while keeping 92% of the smarts. This is key for deploying Mixtral-class models.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 35: Compressing via Sparsity


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Sparsity & Pruning
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 36: Part 4: Sparsity, Pruning & Quantization


- Structured vs. Unstructured Pruning
- Dual Sparsity
- VLM Efficiency
- Restoration Techniques


*Figure from "Tyr-the-Pruner: Structural Pruning with Global Sparsity Distribution Optimization", not reproduced in this release.*
*Figure N: Overview of sparsity-structure selection and granularity search for pruning Transformer...*
<!--
ORIGINAL_NUM: 39
SECTION: Sparsity & Pruning
SLIDE_TYPE: section
SOURCE_REFS: Part 4 Intro
FIGURE_NEED: None
FIGURE_ADDED: assets/figures/slide_37/figure_02_page3.png
SPEAKER_NOTES: How do we make models smaller without making them dumber? The answer is advanced pruning.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 37: Structured Pruning: Tyr-the-Pruner


- Key Innovation: Global sparsity optimization
- Performance: 97% accuracy retention at 50% sparsity
- Tested on [Llama](https://github.com/meta-llama/llama)-3.1-70B
- Outperforms layer-wise pruning by considering global impact


*Figure from "Tyr-the-Pruner: Structural Pruning with Global Sparsity Distribution Optimization", not reproduced in this release.*
*Figure N: Schematic comparison of progressive local channel pruning across consecutive layers (La...*
<!--
ORIGINAL_NUM: 40
SECTION: Sparsity & Pruning
SLIDE_TYPE: content
SOURCE_REFS: Part 4.1, Tyr-the-Pruner
FIGURE_NEED: Bar chart: 100% vs 50% Model Size with 97% Accuracy line
FIGURE_ADDED: assets/figures/slide_37/figure_03_page4.png
SPEAKER_NOTES: Tyr is the benchmark for structured pruning. Cutting a 70B model in half with almost no loss is a game changer.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 38: Other Structured Methods: COMPACT & CoMe


- COMPACT: Joint pruning of Vocabulary and FFN layers
- CoMe: Layer concatenation approach
- CoMe Result: 83% accuracy at 30% parameter reduction
- Group-Aware SSM: 2x faster training with 40x fewer tokens

<!--
ORIGINAL_NUM: 41
SECTION: Sparsity & Pruning
SLIDE_TYPE: content
SOURCE_REFS: Part 4.1, COMPACT, CoMe
FIGURE_NEED: Table comparing Tyr, COMPACT, and CoMe metrics
SPEAKER_NOTES: Different strokes for different folks. COMPACT handles vocab, CoMe handles layers. All aim to reduce the footprint.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 39: Unstructured Pruning: Lua-LLM & PermLLM


- Lua-LLM: Learning-based allocation for SOTA on [LLaMA](https://github.com/meta-llama/llama)
- PermLLM: N:M learnable permutation for sparse hardware
- DenoiseRotator: Reduces perplexity gap by 58% via importance concentration
- Focus on maintaining performance on sparse-tensor cores

<!--
ORIGINAL_NUM: 42
SECTION: Sparsity & Pruning
SLIDE_TYPE: content
SOURCE_REFS: Part 4.2, Lua-LLM, PermLLM
FIGURE_NEED: Illustration of N:M sparsity pattern
SPEAKER_NOTES: Unstructured pruning is harder but offers fine-grained control. PermLLM optimizes this for N:M hardware acceleration.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 40: Dual Sparsity: DuoGPT


- Combines unstructured weight pruning with activation sparsity
- spMspV: Sparse Matrix-Sparse Vector workloads
- Outperforms structured pruning by 9.17% accuracy at iso-speedup
- Training-free implementation

<!--
ORIGINAL_NUM: 43
SECTION: Sparsity & Pruning
SLIDE_TYPE: content
SOURCE_REFS: Part 4.3, DuoGPT
FIGURE_NEED: Venn diagram overlapping 'Weight Pruning' and 'Activation Sparsity'
SPEAKER_NOTES: Why choose? DuoGPT prunes both weights and activations. It's training-free and beats structured pruning.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 41: Post-Pruning Restoration


- RestoreLCC: Injects lost components back into pruned attention heads
- LinearPatch: Achieves 94.15% performance when pruning 5/32 layers
- 4% improvement over SOTA pruning methods
- Heals the 'brain damage' caused by aggressive pruning

<!--
ORIGINAL_NUM: 44
SECTION: Sparsity & Pruning
SLIDE_TYPE: content
SOURCE_REFS: Part 4.4, RestoreLCC, LinearPatch
FIGURE_NEED: Before/After diagram of a pruned layer being 'patched'
SPEAKER_NOTES: Pruning hurts. Restoration techniques like LinearPatch act as surgery to repair the damage, recovering 4% performance.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 42: The Trade-off: Impact of Pruning on Reasoning


- Light pruning can actually IMPROVE Chain-of-Thought reasoning
- Removes noise and redundant computational pathways
- Aggressive sparsity causes catastrophic collapse
- Reasoning is more sensitive to pruning than general language tasks

<!--
ORIGINAL_NUM: 45
SECTION: Sparsity & Pruning
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Part 4.5, How Weight Pruning Destroys CoT
FIGURE_NEED: Graph showing Performance rising slightly then crashing as Sparsity increases
SPEAKER_NOTES: Counter-intuitive finding: A little pruning clears the mind. Too much causes a lobotomy. Reasoning collapses faster than fluency.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 43: Dynamic Quantization: DP-LLM


- Runtime Model Adaptation: Assigns precision dynamically
- Layers receive different quantization based on input values
- Superior performance-latency trade-off vs static quantization
- Adapts to the difficulty of the specific prompt

<!--
ORIGINAL_NUM: 46
SECTION: Sparsity & Pruning
SLIDE_TYPE: content
SOURCE_REFS: Part 5.1, DP-LLM
FIGURE_NEED: Diagram showing layers changing bit-width (8-bit -> 4-bit -> 2-bit)
SPEAKER_NOTES: Static quantization is inefficient. DP-LLM changes precision on the fly. Hard prompt? High precision. Easy prompt? Low precision.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 44: VLM Token Pruning: CDPruner


- Maximizes conditional diversity to select visual tokens
- 95% FLOP reduction in Vision-Language Models
- 78% Latency reduction
- Retains 94% of original accuracy


*Figure from "CDPruner: Maximizing Conditional Diversity for Token Pruning in MLLMs", not reproduced in this release.*
*Figure 1: Overview of the CDPruner-based vision–language pipeline. A vision encoder f_v extracts ...*
<!--
ORIGINAL_NUM: 47
SECTION: Sparsity & Pruning
SLIDE_TYPE: content
SOURCE_REFS: Part 5.4, CDPruner
FIGURE_NEED: Comparison of Image Tokens: Full set vs Pruned set
FIGURE_ADDED: assets/figures/slide_44/figure_04_page4.png
SPEAKER_NOTES: Visual tokens are expensive. CDPruner throws away 95% of them and still understands the image. Massive efficiency gain.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 45: Decoding Emergent Capabilities


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Emergence
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 46: Part 5: Emergence and Capability Thresholds


- Defining Emergence
- The Measurement Debate
- The 8B Parameter Threshold
- The Role of RLHF

<!--
ORIGINAL_NUM: 14
SECTION: Emergence
SLIDE_TYPE: section
SOURCE_REFS: Part 2 Intro
FIGURE_NEED: None
SPEAKER_NOTES: Moving to capabilities. When do models actually get smart? Is it magic or math?
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 47: Defining Emergent Abilities


- Definition: Abilities not present in smaller models that arise in larger ones
- Often characterized by phase transitions (sudden jumps)
- Driven by scale in parameters, data, or compute
- Critical for predicting safety risks and capability jumps

<!--
ORIGINAL_NUM: 15
SECTION: Emergence
SLIDE_TYPE: content
SOURCE_REFS: Part 2.1, Evaluating the Evolving LLM Lifecycle
FIGURE_NEED: Simple diagram showing Small Model (X) -> Large Model (Checkmark)
SPEAKER_NOTES: Standard definition: It's what big models do that small models can't. But the nuance is in *how* they acquire these skills.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 48: Emergence: Real Thresholds vs. Measurement Artifacts


- Debate resolved: [Emergence](https://arxiv.org/abs/2304.15004) is partly a metric artifact (step-function vs. smooth)
- Real thresholds exist at ~8B parameters for reasoning/arithmetic
- Three-phase pattern identified: Emergence (8B) → Stability (17B) → Improvement (70B)
- Loss-based emergence: Sudden performance jumps occur when loss drops below critical values

<!--
ORIGINAL_NUM: 4
SECTION: Emergence
SLIDE_TYPE: content
SOURCE_REFS: Part 2.2, Part 2.3, Part 2.5
FIGURE_NEED: Dual graph: Left showing 'step function' (accuracy), Right showing 'smooth curve' (continuous metric)
SPEAKER_NOTES: We learned that 'emergence' often depends on how you measure it. However, 8B parameters remains a critical hardware and capability threshold for reasoning tasks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 49: The Measurement Debate: Mirage or Reality?


- Key Claim: Unpredictable emergence is often a measurement artifact
- Step-function metrics (Accuracy) create discontinuous illusions
- Continuous metrics (Log-likelihood) show smooth, predictable improvements
- Conclusion: Capabilities grow smoothly; *success* appears suddenly

<!--
ORIGINAL_NUM: 16
SECTION: Emergence
SLIDE_TYPE: content
SOURCE_REFS: Part 2.2, LLM Emergence Mirage Paper
FIGURE_NEED: Side-by-side comparison of Accuracy (Step) vs Probability (Smooth) graphs
SPEAKER_NOTES: If you measure partial credit, the model gets smarter linearly. If you only measure 'Pass/Fail', it looks like magic. It's mostly a metric artifact.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 50: Three-Phase Scaling Pattern


- Phase 1: Emergence (~8B) - Capability appears
- Phase 2: Stability (~17B) - Optimal balance (78.9% quality, 100% feasibility)
- Phase 3: Improvement (~70B) - Refinement and edge-case handling
- 17B models outperform classical heuristics by 134.6% in optimization

<!--
ORIGINAL_NUM: 18
SECTION: Emergence
SLIDE_TYPE: content
SOURCE_REFS: Part 2.5, Scaling Laws for Neural Combinatorial Optimization
FIGURE_NEED: 3-step staircase diagram labeled Emergence, Stability, Improvement
SPEAKER_NOTES: For combinatorial optimization, 17B is actually the sweet spot for stability. You don't always need 70B+.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 51: Task-Specific Thresholds: The 8B Wall


- Empirical evidence suggests a critical threshold at ~8B parameters
- Tasks unlocking at 8B: Arithmetic, Question Answering, Commonsense
- Models below 8B struggle with multi-step reasoning stability
- Implication: 8B is the minimum viable size for 'smart' edge devices

<!--
ORIGINAL_NUM: 17
SECTION: Emergence
SLIDE_TYPE: content
SOURCE_REFS: Part 2.3, Evaluating the Evolving LLM Lifecycle
FIGURE_NEED: Threshold chart with '8B' marked as the inflection point for 3 tasks
SPEAKER_NOTES: Despite the measurement debate, 8B parameters appears to be a hard floor for reliable reasoning and arithmetic.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 52: RLHF Unlocks Emergent Abilities


- RLHF employs human evals and autorating to steer capabilities
- RL*F (with verifiers) enables statistical verification (Math/Code)
- Transforms latent pre-training knowledge into accessible behaviors
- Essential for 'unlocking' reasoning that exists but is dormant

<!--
ORIGINAL_NUM: 19
SECTION: Emergence
SLIDE_TYPE: content
SOURCE_REFS: Part 2.6, Evaluating the Evolving LLM Lifecycle
FIGURE_NEED: Lock and Key icon (RLHF unlocking Pre-training)
SPEAKER_NOTES: RLHF doesn't just align; it unlocks. It turns raw probability distributions into usable reasoning agents.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 53: Optimizing Systems & Deployment


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Systems & Industry
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 54: Part 6: Training & System Optimization


- Muon Optimizer
- Energy Efficiency
- Model Merging
- Generative Recommenders

<!--
ORIGINAL_NUM: 48
SECTION: Systems & Industry
SLIDE_TYPE: section
SOURCE_REFS: Exhaustive Summary Section 4
FIGURE_NEED: None
SPEAKER_NOTES: Optimizing the stack, from the optimizer math to the electricity bill.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 55: System Constraints: The Data Wall & Physical AI


- Physical AI (Robotics) is data-starved (<5k hours open source)
- Scaling laws hold: Performance scales predictably 1k -> 100k hours
- [Cosmos](https://developer.nvidia.com/cosmos) trained on 20M hours of video to build world models
- Data engines are the primary bottleneck for embodied emergence

<!--
ORIGINAL_NUM: 20
SECTION: Systems & Industry
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary Section 5, Scaling Up Data Engines
FIGURE_NEED: Bar chart comparing Text Data volume vs Robot Data volume
SPEAKER_NOTES: In robotics, we are where LLMs were in 2018. The laws work, we just need the data. Cosmos is a step in that direction.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 56: Next-Gen Optimization: The Muon Optimizer


- Matrix-based optimizer using Newton-Schultz iterations
- Achieves 2x FLOPs efficiency over AdamW
- Enables stable training of trillion-parameter models
- DEON-2 strategy reduces communication overhead in distributed runs

<!--
ORIGINAL_NUM: 49
SECTION: Systems & Industry
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary Section 4, Efficient Distributed Orthonormal Optimizers
FIGURE_NEED: Convergence graph: Muon vs AdamW
SPEAKER_NOTES: AdamW has been king for years. Muon challenges that. It's 2x more efficient and handles massive scale better.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 57: Energy as a First-Class Metric


- Performance-per-watt is the new defining metric
- Memory-bound tasks (decoding): Lower GPU frequency saves energy
- Compute-bound tasks (training): Max frequency required
- Interleaving high/low power ops sustains higher clock speeds

<!--
ORIGINAL_NUM: 50
SECTION: Systems & Industry
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary Section 4, Optimizing Energy
FIGURE_NEED: Graph: Energy Consumption vs GPU Frequency
SPEAKER_NOTES: We are hitting power walls. Optimizing for watts is now as important as optimizing for FLOPs. Slowing down can sometimes save money without hurting speed.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 58: Model Merging: Fisher & DARE


- Fisher Merging: Weights parameters by sensitivity (Fisher info)
- [DARE](https://arxiv.org/abs/2311.03099) (Drop & Rescale): Randomly zeroes task vectors, rescales rest
- Enables combining task-specific models without multi-task training
- Merged models often generalize better than expensive baselines


*Figure from "LoRA: Low-Rank Adaptation of Large Language Models", not reproduced in this release.*
*Figure 1: Schematic of a pretrained linear layer augmented with a low-rank adapter. The output h ...*
<!--
ORIGINAL_NUM: 51
SECTION: Systems & Industry
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary Section 3, The Practice of Model Merging
FIGURE_NEED: Diagram: Model A + Model B -> Merged Model C
FIGURE_ADDED: assets/figures/slide_59/figure_01_page1.png
SPEAKER_NOTES: Don't retrain; merge. DARE and Fisher merging allow us to combine skills from different models cheaply and effectively.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 59: Low-Rank Compression (DLRT)


- Dynamical Low-Rank Training: Trains directly in low-rank space
- Projects gradients onto low-rank manifold
- 65% compression on GPT-2 with full-rank convergence rates
- More stable than LoRA for full training runs


*Figure from "LoRA: Low-Rank Adaptation of Large Language Models", not reproduced in this release.*
*Figure N: Heatmaps of the subspace-overlap metric ϕ(Ar=64, Ar=8, i, j) between the top-i and top-...*
<!--
ORIGINAL_NUM: 52
SECTION: Systems & Industry
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary Section 3, A geometric framework
FIGURE_NEED: Schematic of Gradient Projection onto Manifold
FIGURE_ADDED: assets/figures/slide_59/figure_05_page11.png
SPEAKER_NOTES: DLRT isn't just fine-tuning like LoRA; it's full training in compressed space. 65% smaller, same performance.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 60: Generative Recommenders at Scale


- [Shopify](https://shopify.engineering/) case study: Moving to generative recommenders
- Replaces massive embedding tables with token-space inference
- Achieves 1ms per token latency on 350M param models
- Optimized CUDA kernels and sub-quadratic architectures

<!--
ORIGINAL_NUM: 53
SECTION: Systems & Industry
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary Section 4, Generative Recommenders
FIGURE_NEED: Comparison: Old RecSys (Embedding Tables) vs New (Generative)
SPEAKER_NOTES: Recommender systems are going generative. Shopify showed how to do this at 1ms latency, replacing clunky embedding tables.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 61: Strategic Rules of Thumb


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Strategy Guidelines
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 62: Part 7: Rules of Thumb & Guidelines


- Scaling Rules
- Efficiency Rules
- Reasoning Rules
- Strategic Matrix

<!--
ORIGINAL_NUM: 54
SECTION: Strategy Guidelines
SLIDE_TYPE: section
SOURCE_REFS: Part 6 Intro
FIGURE_NEED: None
SPEAKER_NOTES: Summarizing the actionable advice for engineers and researchers.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 63: Scaling Rules of Thumb


- Tokens/Param: ~20 for compute-optimal training
- Emergence: Expect reasoning capabilities at ~8B parameters
- Parallel Scaling: O(log P) effective parameters
- Inference: Monte Carlo sampling > Deterministic search (4-16x gain)

<!--
ORIGINAL_NUM: 55
SECTION: Strategy Guidelines
SLIDE_TYPE: content
SOURCE_REFS: Part 6.1, Scaling Rules
FIGURE_NEED: Checklist graphic
SPEAKER_NOTES: Memorize these numbers. 20 tokens per param. 8B for reasoning. Sample, don't search.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 64: Reasoning Rules of Thumb


- CoT Length: Scales linearly with input for algorithmic tasks
- Optimal Thinking: Domain-specific; avoid 'over-thinking'
- Faithfulness: Intermediate steps may not reflect true process
- Pruning: Light pruning aids reasoning; aggressive pruning kills it

<!--
ORIGINAL_NUM: 57
SECTION: Strategy Guidelines
SLIDE_TYPE: content
SOURCE_REFS: Part 6.3, Reasoning Rules
FIGURE_NEED: Warning sign for 'Over-thinking'
SPEAKER_NOTES: Reasoning is delicate. Don't prune too hard, and don't trust the CoT blindly. Match thinking time to problem difficulty.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 65: Efficiency Rules of Thumb


- Pruning Ceiling: 50% sparsity @ 97% performance is the target
- MoE Compression: Can cut experts by 50% with <10% loss
- VLM Pruning: 95% FLOP reduction is achievable
- Quantization: Input-aware dynamic precision beats static

<!--
ORIGINAL_NUM: 56
SECTION: Strategy Guidelines
SLIDE_TYPE: content
SOURCE_REFS: Part 6.2, Efficiency Rules
FIGURE_NEED: Gauge chart showing 'Efficiency Targets'
SPEAKER_NOTES: If you aren't hitting 50% sparsity, you aren't optimizing enough. These are the new baselines for efficiency.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 66: Strategy: When to Scale vs. Specialize


- General Capabilities: Scale Parameters + Data equally
- Specific Domain: Specialize + Fine-tune smaller model
- Latency Constrained: Use Test-time scaling (Rollout Roulette)
- Memory Constrained: Use Hybrid Arch (Nemotron) or Pruning

<!--
ORIGINAL_NUM: 58
SECTION: Strategy Guidelines
SLIDE_TYPE: content
SOURCE_REFS: Part 6.4, Scale vs Specialize
FIGURE_NEED: Decision Matrix (2x2 Grid)
SPEAKER_NOTES: This is your deployment guide. Choose your path based on your constraints: Memory, Latency, or Generality.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 67: The Verdict


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Closing
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 68: Key Takeaways: The NeurIPS 2025 Verdict


- Farseer > Chinchilla (433% better predictions)
- Test-time compute is the new scaling frontier (o1-level in 32 rollouts)
- Emergence is real (8B) but measurement-dependent
- Reasoning has fundamental limits (Linear CoT scaling)


*Figure from "SparseGPT: Massive Language Models Can be Accurately Pruned in One-Shot", not reproduced in this release.*
*Figure N: Left—Perplexity on WikiText-2 versus sparsity for OPT-175B, comparing magnitude pruning...*
<!--
ORIGINAL_NUM: 59
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Key Takeaways 1-4
FIGURE_NEED: Summary Icons
FIGURE_ADDED: assets/figures/slide_69/figure_05_page7.png
SPEAKER_NOTES: If you remember nothing else: Farseer is the new law, and inference compute is where the gains are.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 69: Future Directions: 2026 and Beyond


- 50% Sparsity is the new normal (Tyr-the-Pruner)
- VLMs will become 95% smaller via token pruning
- Multi-dimensional scaling (Data, Arch, Inference) replaces 'Bigger is Better'
- Simultaneous Fine-tuning and Pruning (SFP) for production


*Figure from "SparseGPT: Massive Language Models Can be Accurately Pruned in One-Shot", not reproduced in this release.*
*Figure N: Perplexity on raw WikiText2 for OPT-175B and BLOOM-176B under partial n:m pruning with ...*
<!--
ORIGINAL_NUM: 60
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Key Takeaways 6-10
FIGURE_NEED: Rocket icon pointing to 'Future'
FIGURE_ADDED: assets/figures/slide_69/figure_06_page8.png
SPEAKER_NOTES: The future is sparse, efficient, and smart. We are building models that think longer, not just models that are larger.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

<!-- SANITY_CHECK: 2026-02-07T05:31:17.049527 -->
<!-- QUALITY: needs_fixes -->
<!-- ISSUES_FIXED: 10 -->
<!-- SLIDES_REMOVED: 0 -->

<!-- Hyperlinks enriched (hybrid): 2026-02-07T05:40:09.389557 -->
<!-- Dictionary links: 5, Agent links: 17, Total: 22 -->

<!-- Images added: 2026-02-07T08:21:14.920489 -->
