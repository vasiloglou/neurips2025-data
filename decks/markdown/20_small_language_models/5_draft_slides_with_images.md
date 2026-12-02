# 20 Small Language Models at NeurIPS 2025

<!--
REFLOW_PASS: 2026-02-07T05:25:55.678970
GENERATED: 2026-02-07T04:19:07.151220
TOPIC: 20_small_language_models
GENERATOR: enrich_hyperlinks_hybrid.py (Pass 4.5)
-->

---


COHERENCE_SCORE: 9

---

## Slide 1: Executive Summary: The SLM Paradigm Shift


- Small Language Models (SLMs) <10B parameters now rival larger models via specialized training
- Key breakthroughs: 45.6× throughput ([Nemotron](https://neurips.cc/virtual/2025/poster/nemotron-flash)) and 12.5× speedup ([SubSpec](https://arxiv.org/abs/2509.18344v2))
- Shift from 'compressed LLMs' to distinct paradigm optimized for reasoning and edge
- Innovations in speculative decoding and distillation drive performance parity


*Figure from [Nemotron-Flash: Towards Latency-Optimal Hybrid Small Language Models](https://openreview.net/forum?id=KTDAbnFsQj), not reproduced in this release.*
*Figure 1: Trade-offs between character recognition (CR) accuracy and (left) model size measured i...*
<!--
ORIGINAL_NUM: 1
SECTION: Opening Context
SLIDE_TYPE: content
SOURCE_REFS: Executive Summary, Nemotron-Flash, SubSpec
FIGURE_NEED: Comparison chart: SLM vs LLM throughput and accuracy
FIGURE_ADDED: assets/figures/slide_01/figure_01_page3.png
SPEAKER_NOTES: NeurIPS 2025 marked a pivotal moment where SLMs stopped being just 'smaller' and became 'smarter' and faster. We see massive efficiency gains.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 2: Agenda


- The SLM Paradigm Shift
- Defining the SOTA Landscape
- The Speculative Decoding Revolution
- Mastering Knowledge Transfer
- Extreme Compression Strategies
- Rethinking Evaluation & Reasoning
- Domain Mastery & Edge Deployment
- The Road Ahead

<!--
SLIDE_TYPE: agenda
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 3: Theme 1: Defining Small Language Models


- Defining the parameter threshold: Models under 10B parameters
- Economic advantage: 10–30× cheaper latency and FLOPs than 70B+ models
- Enables real-time agentic responses at scale without massive clusters
- Sustainability focus: Lower energy consumption for green AI initiatives

<!--
ORIGINAL_NUM: 2
SECTION: Opening Context
SLIDE_TYPE: section
SOURCE_REFS: Early Training Scientific Knowledge, Executive Summary
FIGURE_NEED: Cost/Energy comparison bar chart (7B vs 70B)
SPEAKER_NOTES: The definition of SLM has solidified around the 10B mark. The primary drivers are economic and sustainable, enabling agents at scale.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 4: Why SLMs Matter: Beyond Cost


- Privacy: Capable of running fully offline on local devices
- Edge Deployment: Feasible for mobile and embedded environments
- Customization: Light-weight fine-tuning allows rapid domain adaptation
- Latency: Critical for real-time interactive applications and voice agents

<!--
ORIGINAL_NUM: 4
SECTION: Opening Context
SLIDE_TYPE: content
SOURCE_REFS: Why SLMs Matter, Green AI Benefits
FIGURE_NEED: Icons representing Privacy, Edge, Customization, Latency
SPEAKER_NOTES: It's not just about saving money. Privacy and latency are unlocking use cases that cloud-based giant models simply cannot address.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 5: Defining the SOTA Landscape


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: SOTA Models
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 6: Theme 2: State-of-the-Art SLM Families


- Phi-4-mini: 10× higher throughput with differential attention
- [Nemotron-Flash](https://neurips.cc/virtual/2025/poster/nemotron-flash): 45.6× higher throughput than Qwen3-0.6B
- [Gemma 2](https://arxiv.org/abs/2408.00118): Multilingual capabilities and real-time deployment focus
- [Llama](https://github.com/meta-llama/llama)-3-8B: Strong baseline for dialogue and code generation


*Figure from "LLaMA 3: A Family of Open Foundation Language Models", not reproduced in this release.*
*Figure N: Comparative benchmark performance table of multiple LLMs across general knowledge, codi...*
<!--
ORIGINAL_NUM: 6
SECTION: SOTA Models
SLIDE_TYPE: section
SOURCE_REFS: Phi Family, Nemotron-Flash, Gemma, Llama-small
FIGURE_NEED: Logo grid of major model families with key stats
FIGURE_ADDED: assets/figures/slide_07/figure_01_page3.png
SPEAKER_NOTES: The landscape is dominated by these four families. Each has a specific 'superpower', from reasoning to raw throughput.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 7: Meta Llama-3-8B: The Versatile Standard


- Positioning: Open-weight, instruction-tuned standard for dialogue
- Benchmarks: Strong performance on [MMLU](https://github.com/hendrycks/test) and [HumanEval](https://github.com/openai/human-eval)
- Test-Time Scaling: Matches GPT-4o reasoning when using oracle verifiers
- Latent Capability: High performance hidden behind standard inference methods


*Figure from "LLaMA 3: A Family of Open Foundation Language Models", not reproduced in this release.*
*Figure 1: Exploratory analysis of the cereal dataset showing a scatter plot of cereal rating vers...*
<!--
ORIGINAL_NUM: 10
SECTION: SOTA Models
SLIDE_TYPE: content
SOURCE_REFS: Llama-small, Test-Time Scaling
FIGURE_NEED: Graph: Llama 8B performance scaling with test-time compute
FIGURE_ADDED: assets/figures/slide_07/figure_07_page27.png
SPEAKER_NOTES: Llama 8B is the workhorse. Crucially, research shows it's much smarter than we thought if we give it more compute time at inference.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 8: Qwen-Small: The Efficiency Baseline


- Role: Serves as the primary baseline for efficiency research (0.6B-1.7B)
- Chess Domain: Fine-tuned 1.7B models perform complex look-ahead reasoning
- Versatility: Used as 'Proxy Model' in security and distillation research
- Adoption: Widely used for testing new quantization and pruning methods


*Figure from "Qwen2.5: A Party of Foundation Models", not reproduced in this release.*
*Figure N: Benchmark performance of the Qwen model series across increasing token-scale settings (...*
<!--
ORIGINAL_NUM: 11
SECTION: SOTA Models
SLIDE_TYPE: content
SOURCE_REFS: [Qwen](https://arxiv.org/abs/2412.15115)-small, Chess Reasoning on Trainium
FIGURE_NEED: Screenshot of Qwen performance on leaderboard
FIGURE_ADDED: assets/figures/slide_08/figure_01_page1.png
SPEAKER_NOTES: Qwen has become the default 'lab rat' for SLM research. If you have a new compression technique, you test it on Qwen.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 9: Google Gemma 2 & MedGEMMA


- Gemma 2 (9B/27B): Optimized for multilingual and instruction following
- [[MedGEMMA](https://ai.google.dev/gemma/docs/medgemma): Open-weight biomedical](https://ai.google.dev/gemma/docs/medgemma) reasoning models
- Deployment: Designed specifically for local and real-time applications
- Impact: Democratizing clinical AI with efficient footprints

<!--
ORIGINAL_NUM: 9
SECTION: SOTA Models
SLIDE_TYPE: content
SOURCE_REFS: Gemma, Biomedical AI Agents
FIGURE_NEED: Graphic showing Gemma ecosystem (General -> Medical)
SPEAKER_NOTES: Google is pushing the open-weight angle hard, specifically targeting specialized verticals like medicine with the MedGEMMA variant.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 10: Microsoft Phi-4-mini: Punching Up in Reasoning


- Architecture: Decoder-Hybrid-Decoder with Differential Attention
- Performance: Beats previous versions on Math500 and GPQA Diamond
- Throughput: 10× higher decoding on 2K-length prompts via [vLLM](https://github.com/vllm-project/vllm)
- Key Innovation: Achieves reasoning gains without reinforcement learning

<!--
ORIGINAL_NUM: 7
SECTION: SOTA Models
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Decoder-Hybrid-Decoder Architecture, Phi Family
FIGURE_NEED: Performance chart: [Phi-4](https://arxiv.org/abs/2412.08905)-mini vs. competitors on Math500
SPEAKER_NOTES: Phi-4-mini proves you don't need massive size for reasoning. The hybrid architecture allows for massive throughput gains.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 11: Nemotron-Flash: The Throughput King


- Performance: 45.6× higher throughput compared to Qwen3-0.6B
- Latency: 1.9× lower latency than comparable baselines
- Accuracy: +5.5% average accuracy improvement over Qwen3-1.7B
- Design: Optimized specifically for latency-critical applications


*Figure from [Nemotron-Flash: Towards Latency-Optimal Hybrid Small Language Models](https://openreview.net/forum?id=KTDAbnFsQj), not reproduced in this release.*
*Figure N: 3D scatter plot of model outcome versus network depth and width, showing actual and pre...*
<!--
ORIGINAL_NUM: 8
SECTION: SOTA Models
SLIDE_TYPE: content
SOURCE_REFS: [Nemotron-Flash](https://neurips.cc/virtual/2025/poster/nemotron-flash)
FIGURE_NEED: Bar chart comparing throughput of Nemotron vs Qwen
FIGURE_ADDED: assets/figures/slide_01/figure_02_page4.png
SPEAKER_NOTES: For applications where speed is everything, Nemotron-Flash is the current state-of-the-art, drastically outperforming the Qwen baseline.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 12: LFM2: Evolutionary Search for Edge


- Method: Evolutionary architecture search specifically for edge constraints
- Size: Extremely small 88M–134M parameter models
- Latency: 21–32ms on mobile CPUs (Samsung Galaxy S24)
- Performance: Low perplexity comparable to larger manual architectures

<!--
ORIGINAL_NUM: 12
SECTION: SOTA Models
SLIDE_TYPE: content
SOURCE_REFS: [LFM2](https://arxiv.org/abs/2511.23404) Technical Report, Evolutionary Search for Edge
FIGURE_NEED: Diagram of evolutionary search process
SPEAKER_NOTES: LFM2 represents a move away from manual design. AI is designing AI to fit onto your phone's processor.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 13: The Speculative Decoding Revolution


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Inference Acceleration
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 14: Theme 3: The Speculative Decoding Revolution


- Core Concept: Fast draft model proposes tokens; target model verifies
- Impact: Dramatically reduces latency without sacrificing accuracy
- NeurIPS Trend: Moving beyond generic drafting to specialized methods
- Key Result: Speedups ranging from 2× to 12.5× depending on method


*Figure from [SuffixDecoding: Extreme Speculative Decoding for Emerging AI Applications](https://openreview.net/forum?id=uwL0vbeEVn), not reproduced in this release.*
*Figure 1: Overview of a suffix-tree–based speculative decoding pipeline. Ongoing inference and an...*
<!--
ORIGINAL_NUM: 13
SECTION: Inference Acceleration
SLIDE_TYPE: section
SOURCE_REFS: Speculative Decoding Revolution, Core Concept
FIGURE_NEED: Animation/Diagram of Draft vs. Verify steps
FIGURE_ADDED: assets/figures/slide_14/figure_01_page2.png
SPEAKER_NOTES: This was a massive theme. Speculative decoding is no longer a novelty; it's the primary way we make SLMs fast enough for real-time use.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 15: Foundations: Model-Based vs. Free Speculative Decoding


- Model-Based (e.g., EAGLE): Uses separate weights; higher accuracy
- Model-Free (e.g., Token Recycling): Uses history; lower overhead
- Hybrid (SubSpec): Best of both worlds via layer reuse
- Trend: Moving toward hybrid methods to maximize VRAM efficiency


*Figure from [AdaSPEC: Selective Knowledge Distillation for Efficient Speculative Decoders](https://openreview.net/forum?id=zNLlglSOwD), not reproduced in this release.*
*Figure 1: Qualitative examples produced under the DistillSpec setting across tasks. The top row s...*
<!--
ORIGINAL_NUM: 21
SECTION: Inference Acceleration
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: SuffixDecoding, SubSpec
FIGURE_NEED: Comparison table of approaches
FIGURE_ADDED: assets/figures/slide_15/figure_05_page8.png
SPEAKER_NOTES: We are seeing a convergence. Pure model-based is too heavy, pure model-free is too weak. Hybrid approaches like SubSpec are winning.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 16: SubSpec: Plug-and-Play Acceleration


- Speedup: 12.5× for [Qwen2.5](https://arxiv.org/abs/2412.15115) 32B; 9.1× for 7B models
- Technique: Uses quantized substitute layers and KV-Cache sharing
- Advantage: Lossless and training-free (no separate draft model training)
- Hardware: Optimized for consumer GPU limits (8GB/24GB VRAM)

<!--
ORIGINAL_NUM: 14
SECTION: Inference Acceleration
SLIDE_TYPE: content
SOURCE_REFS: [SubSpec](https://arxiv.org/abs/2509.18344v2), Speculate Deep and Accurate
FIGURE_NEED: Speedup comparison chart (SubSpec vs Standard)
SPEAKER_NOTES: SubSpec is a game changer because it's training-free. You get massive speedups just by swapping layers, without retraining.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 17: AdaSPEC: Selective Distillation


- Concept: Selective Knowledge Distillation for speculative decoders
- Mechanism: Filters out 'hard-to-learn' tokens; focuses on what matters
- Result: Increases acceptance rate by up to 15%
- Efficiency: Faster generation by reducing draft model errors


*Figure from [AdaSPEC: Selective Knowledge Distillation for Efficient Speculative Decoders](https://openreview.net/forum?id=zNLlglSOwD), not reproduced in this release.*
*Figure 1: Relationship between the parameter k and the value of α on GSM8K. The blue line plots α...*
<!--
ORIGINAL_NUM: 19
SECTION: Inference Acceleration
SLIDE_TYPE: content
SOURCE_REFS: [AdaSPEC](https://openreview.net/forum?id=zNLlglSOwD)
FIGURE_NEED: Chart showing acceptance rate improvement
FIGURE_ADDED: assets/figures/slide_15/figure_06_page9.png
SPEAKER_NOTES: Not all tokens are equal. AdaSPEC teaches the draft model to focus only on the tokens it can actually predict well.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 18: Recurrent Depth: Self-Speculation


- Innovation: Model acts as its own speculator (Self-Speculation)
- Technique: Reuses computations in a recurrent depth framework
- Benefit: Eliminates need for a separate draft model or VRAM overhead
- Trade-off: Balances draft iterations vs. verification iterations

<!--
ORIGINAL_NUM: 20
SECTION: Inference Acceleration
SLIDE_TYPE: content
SOURCE_REFS: The Promise of Recurrent Depth
FIGURE_NEED: Diagram of Recurrent Depth flow
SPEAKER_NOTES: Why train a second model? Recurrent Depth uses the early layers of the main model to draft the rest, saving massive engineering effort.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 19: GRIFFIN: Token Alignment Training


- Method: Token-alignable training with loss masking
- Performance: Achieves >8% improvement over baselines
- Requirement: Requires training (unlike SubSpec)
- Focus: Ensuring draft and target models align perfectly at token level


*Figure from "DeepKD: Deeply Decoupled and Denoised Knowledge Distillation", not reproduced in this release.*
*Figure N: Overview of a decoupled teacher–student distillation framework. An input image is proce...*
<!--
ORIGINAL_NUM: 17
SECTION: Inference Acceleration
SLIDE_TYPE: content
SOURCE_REFS: [GRIFFIN](https://arxiv.org/abs/2502.11018v3)
FIGURE_NEED: Conceptual diagram of token alignment
FIGURE_ADDED: assets/figures/slide_19/figure_04_page6.png
SPEAKER_NOTES: GRIFFIN takes a training-heavy approach. By forcing alignment during training, the drafting phase becomes much more accurate.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 20: MoESD: Mixture-of-Experts Acceleration


- Target: Specifically designed for Sparse MoE architectures
- Speedup: 2.29× acceleration for MoE models
- Challenge: Managing the complex routing of MoEs during speculation
- Significance: MoEs are popular for SLMs; this optimizes them further

<!--
ORIGINAL_NUM: 18
SECTION: Inference Acceleration
SLIDE_TYPE: content
SOURCE_REFS: [MoESD](https://neurips.cc/virtual/2025/poster/moesd)
FIGURE_NEED: Diagram of MoE routing in speculative decoding
SPEAKER_NOTES: Mixture of Experts models are efficient, but hard to speculate on. MoESD solves the routing problem to make them even faster.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 21: ViSpec: Accelerating Vision-Language


- Milestone: First substantial speedup for VLM speculative decoding
- Innovation: Vision-aware draft model with image token compression
- Challenge: Handling multimodal context in the draft phase
- Result: Unlocks real-time performance for vision-language tasks


*Figure from "ViSpec: Vision-Aware Speculative Decoding for Vision-Language Models", not reproduced in this release.*
*Figure N: Overview of the target–draft multimodal decoding setup. The target model (left) encodes...*
<!--
ORIGINAL_NUM: 16
SECTION: Inference Acceleration
SLIDE_TYPE: content
SOURCE_REFS: [ViSpec](https://openreview.net/forum?id=x2BsIdJJJW)
FIGURE_NEED: Diagram of Vision-Aware Draft Model
FIGURE_ADDED: assets/figures/slide_21/figure_02_page5.png
SPEAKER_NOTES: Speculative decoding was mostly text-only. ViSpec brings this speed to multimodal models, which is crucial for robotics and video analysis.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 22: SuffixDecoding: For Agentic Workloads


- Target: Optimized for agentic and complex reasoning tasks
- Performance: 3.9× speedup, outperforming EAGLE-2/3 (2.2×)
- Mechanism: Uses suffix trees and adaptive speculation
- Comparison: 1.6× faster than model-free approaches like Token Recycling


*Figure from [SuffixDecoding: Extreme Speculative Decoding for Emerging AI Applications](https://openreview.net/forum?id=uwL0vbeEVn), not reproduced in this release.*
*Figure N: Pseudocode for speculation tree generation and selection in SuffixDecoding. Algorithm 1...*
<!--
ORIGINAL_NUM: 15
SECTION: Inference Acceleration
SLIDE_TYPE: content
SOURCE_REFS: [SuffixDecoding](https://openreview.net/forum?id=uwL0vbeEVn)
FIGURE_NEED: Tree diagram showing suffix decoding paths
FIGURE_ADDED: assets/figures/slide_14/figure_02_page5.png
SPEAKER_NOTES: Agents repeat themselves a lot. SuffixDecoding exploits this structure to be faster than any other method for agentic workflows.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 23: Impact on VRAM and Latency


- VRAM Constraints: 8GB and 24GB limits drive innovation (SubSpec)
- Latency: Reductions enable real-time voice and video interaction
- Throughput: 10-45× gains make serving SLMs economically viable
- Trade-off: Memory bandwidth vs. compute intensity is the new bottleneck

<!--
ORIGINAL_NUM: 22
SECTION: Inference Acceleration
SLIDE_TYPE: content
SOURCE_REFS: SubSpec, Nemotron-Flash
FIGURE_NEED: Graph showing VRAM usage vs Speedup
SPEAKER_NOTES: The hardware limits of consumer GPUs are defining the research. If it doesn't fit in 24GB VRAM, it's not useful for the SLM community.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 24: Mastering Knowledge Transfer


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Advanced Training
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 25: Theme 4: Knowledge Distillation Advances


- Shift from simple SFT to complex Teacher-Student dynamics
- RL-Based Distillation: Closing the reasoning gap
- Security: Anti-distillation to protect IP
- Flexibility: Creating intermediate model sizes on demand

<!--
ORIGINAL_NUM: 23
SECTION: Advanced Training
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 4, Exhaustive Summary
FIGURE_NEED: Diagram of Teacher-Student distillation loop
SPEAKER_NOTES: Distillation is no longer just copying. It involves Reinforcement Learning, security measures, and dynamic sizing.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 26: DeepKD: Decoupled Training


- Technique: Deeply Decoupled and Denoised Knowledge Distillation
- Features: Intermediate-layer matching and prediction matching
- Advanced: Incorporates RL-based KD and multi-teacher distillation
- Goal: Cleaner signal transfer from teacher to student

<!--
ORIGINAL_NUM: 28
SECTION: Advanced Training
SLIDE_TYPE: content
SOURCE_REFS: [DeepKD](https://openreview.net/forum?id=wTxh9bKSXh)
FIGURE_NEED: Schematic of DeepKD architecture
SPEAKER_NOTES: DeepKD cleans up the noise in the distillation process, allowing for multi-teacher setups that are much more robust.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 27: Boomerang Distillation: Flexible Sizing


- Problem: Discrete model sizes (7B, 70B) don't fit all hardware
- Solution: Zero-shot interpolation to create intermediate sizes (e.g., 12B)
- Benefit: Maximize GPU utilization without expensive pre-training
- Technique: Distills knowledge into arbitrary parameter counts


*Figure from "Boomerang Distillation: Zero-Shot Model Size Interpolation", not reproduced in this release.*
*Figure N: Classification (left) and generation (right) accuracy as a function of parameter count ...*
<!--
ORIGINAL_NUM: 26
SECTION: Advanced Training
SLIDE_TYPE: content
SOURCE_REFS: From Discrete Choices..., [Boomerang Distillation](https://arxiv.org/abs/2510.05064)
FIGURE_NEED: Graph showing performance vs. parameter count curve
FIGURE_ADDED: assets/figures/slide_27/figure_02_page5.png
SPEAKER_NOTES: Why are we stuck with 7B or 70B? Boomerang lets you build a 12B model to perfectly fill your specific GPU memory.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 28: DarGO: Non-Parametric Distillation


- Target: Data Analysis Code Generation
- Performance: 27.5% average improvement for student SLMs
- Advantage: Achieves gains without intensive fine-tuning
- Method: Unlocks potential via non-parametric guidance

<!--
ORIGINAL_NUM: 27
SECTION: Advanced Training
SLIDE_TYPE: content
SOURCE_REFS: Unlocking SLM Potential, DarGO
FIGURE_NEED: Bar chart of Code Generation accuracy
SPEAKER_NOTES: DarGO shows we can improve code generation significantly without the heavy lift of full parameter fine-tuning.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 29: Evaluator-Guided Distillation


- Application: Embodied agent tasks (0.6B to 8B models)
- Method: 'Learned Evaluator' loop curates gold-standard data
- Result: Effective fine-tuning data created automatically
- Significance: Solves the data scarcity problem for specialized agents

<!--
ORIGINAL_NUM: 29
SECTION: Advanced Training
SLIDE_TYPE: content
SOURCE_REFS: Team AxisTilted2 Solution, Evaluator-Guided Distillation
FIGURE_NEED: Loop diagram: Generate -> Evaluate -> Fine-tune
SPEAKER_NOTES: For agents, we don't have enough data. This method uses an evaluator to create its own training data, bootstrapping the learning process.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 30: ProRL: Prolonged Reinforcement Learning


- Achievement: 1.5B model beats 7B models via sustained RL
- Method: Prolonged training with careful hyperparameter tuning
- Insight: 'Size gap' can be overcome with training depth
- Comparison: Outperforms distilled versions of DeepSeek-R1-7B


*Figure from "ProRL: Prolonged Reinforcement Learning for Small Language Models", not reproduced in this release.*
*Figure N: Overlaid normalized histograms (left axis) and smoothed density estimates (right axis) ...*
<!--
ORIGINAL_NUM: 24
SECTION: Advanced Training
SLIDE_TYPE: content
SOURCE_REFS: The Art of Artificial Reasoning, [ProRL](https://arxiv.org/abs/2505.24864)
FIGURE_NEED: Performance graph: 1.5B ProRL vs 7B baselines
FIGURE_ADDED: assets/figures/slide_30/figure_07_page9.png
SPEAKER_NOTES: Yejin Choi's team showed that a tiny 1.5B model can punch way above its weight if you just keep training it with RL.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 31: Anti-Distillation: Security & Poisoning


- Concept: Preventing unauthorized model distillation (IP protection)
- Method: Teacher generates degraded outputs that look valid to humans
- Effect: Student models fail to learn reasoning from degraded data
- Setup: Tested with Qwen-7B (Teacher) and [Llama](https://github.com/meta-llama/llama)-3.2-3B (Student)


*Figure from "Antidistillation Sampling: Preventing Unauthorized Knowledge Transfer", not reproduced in this release.*
*Figure N: Student accuracy versus teacher accuracy on GSM8K under two sampling strategies. Blue d...*
<!--
ORIGINAL_NUM: 25
SECTION: Advanced Training
SLIDE_TYPE: content
SOURCE_REFS: Antidistillation Sampling
FIGURE_NEED: Diagram of the 'Poisoning' process
FIGURE_ADDED: assets/figures/slide_31/figure_03_page7.png
SPEAKER_NOTES: As distillation becomes easier, protecting model IP becomes harder. This research introduces 'poison pills' into the output to break student models.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 32: Extreme Compression Strategies


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Optimization
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 33: Theme 5: Model Compression Strategies


- Hybrid Compression: Combining pruning, quantization, and distillation
- Efficiency: Outperforming larger models with 40× fewer tokens
- Pipeline: The order of compression operations is critical
- Goal: Joint optimization for maximum density

<!--
ORIGINAL_NUM: 30
SECTION: Optimization
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 5, Hybrid Compression Strategies
FIGURE_NEED: Venn diagram of Pruning, Quantization, Distillation
SPEAKER_NOTES: Compression isn't just one thing anymore. It's a cocktail of techniques, and the order in which you mix them matters.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 34: Sparse vs. Dense Compression


- Sparse: MoE acceleration (MoESD) reduces active parameters
- Dense: Pruning reduces total parameters permanently
- Trade-off: Sparse requires complex routing; Dense is simpler to deploy
- Trend: Hybrid models (Attention + Mamba) offering best of both

<!--
ORIGINAL_NUM: 35
SECTION: Optimization
SLIDE_TYPE: content
SOURCE_REFS: MoESD, Hybrid Architectures
FIGURE_NEED: Comparison matrix: Sparse vs Dense pros/cons
SPEAKER_NOTES: The debate between Sparse MoEs and Dense Pruning continues. Hybrid architectures are emerging as a middle ground.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 35: The Importance of Compression Order


- Observation: Compression order is a central, underexplored factor
- Finding: Pruning before quantization often yields better results
- Reasoning: Pruning removes noise; quantization solidifies weights
- Outcome: 'Joint model compression' is the new standard

<!--
ORIGINAL_NUM: 32
SECTION: Optimization
SLIDE_TYPE: content
SOURCE_REFS: OpenReview, Compression Pipeline Order
FIGURE_NEED: Flowchart showing optimal compression sequence
SPEAKER_NOTES: It turns out, if you quantize before you prune, you lock in the noise. The sequence of operations is a key optimization variable.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 36: Hybrid Compression: The Winning Formula


- Strategy: Jointly applying pruning and quantization
- Result: Better performance than Nemotron-3 8B and LLaMa2 7B
- Efficiency: Achieved using up to 40× fewer training tokens
- Key Insight: Synergistic effects between compression methods

<!--
ORIGINAL_NUM: 31
SECTION: Optimization
SLIDE_TYPE: content
SOURCE_REFS: Efficient Hybrid Language Model Compression
FIGURE_NEED: Performance vs Training Tokens graph
SPEAKER_NOTES: By combining techniques, we can match the performance of famous models like Llama 2 using a fraction of the training data.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 37: Group-Aware SSM Pruning


- Target: State Space Models (SSMs) and Hybrid architectures
- Technique: Pruning that respects the group structure of the model
- Benefit: Maintains the efficiency gains of SSMs while reducing size
- Comparison: Superior to unstructured pruning methods

<!--
ORIGINAL_NUM: 33
SECTION: Optimization
SLIDE_TYPE: content
SOURCE_REFS: Efficient Hybrid Language Model Compression
FIGURE_NEED: Diagram of Group-Aware Pruning
SPEAKER_NOTES: As we move to Mamba and SSMs, standard pruning breaks them. Group-Aware pruning respects the unique structure of these new architectures.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 38: Architecture Conversion: Transformer to RNN


- Concept: Distilling attention-based weights into RNNs
- Goal: Extreme efficiency for on-device use
- Tooling: Leverages [Hugging Face](https://huggingface.co) libraries for architecture swap
- Result: Linear complexity inference with Transformer-grade quality

<!--
ORIGINAL_NUM: 34
SECTION: Optimization
SLIDE_TYPE: content
SOURCE_REFS: Architectures for Interactive Intelligence
FIGURE_NEED: Diagram: Transformer Block -> RNN Block
SPEAKER_NOTES: We can actually transmute a Transformer into an RNN. This gives us the quality of attention with the speed of a recurrent net.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 39: Theme 6: Quantization Advances


- Inference-Informed Quantization: Deciding precision during training
- Early Training: Identifying FP16 vs FP4 layers dynamically
- Architecture: BitNet and FP4 layers gaining traction
- Impact: Massive reduction in memory footprint without accuracy loss

<!--
ORIGINAL_NUM: 36
SECTION: Optimization
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 6, Quantization Advances
FIGURE_NEED: Visual representation of mixed-precision layers
SPEAKER_NOTES: Quantization is moving 'left' in the pipeline. Instead of doing it after training, we are designing for it during training.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 40: Quantization and Scientific Compliance


- Challenge: Quantization can degrade reasoning capabilities disproportionately
- Metric: 'Scientific Compliance' tracks reasoning loss during quantization
- Finding: Some layers are critical for logic; others are redundant
- Result: Targeted quantization preserves 'smartness' while reducing size

<!--
ORIGINAL_NUM: 39
SECTION: Optimization
SLIDE_TYPE: content
SOURCE_REFS: Scientific Compliance Metric, Do You Know Your Dataset?
FIGURE_NEED: Graph: Accuracy drop-off per quantization level
SPEAKER_NOTES: You can compress a model and keep its grammar but lose its logic. We need metrics to ensure we aren't lobotomizing the model.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 41: BitNet and FP4 Architectures


- Innovation: Architectures designed for extreme quantization (1-bit, 4-bit)
- Risk: Theoretically efficient but 'risky to scale'
- Potential: Could eliminate matrix multiplication overhead entirely
- Status: Active research area for next-gen edge hardware

<!--
ORIGINAL_NUM: 38
SECTION: Optimization
SLIDE_TYPE: content
SOURCE_REFS: Architecture Exploration
FIGURE_NEED: Diagram of 1-bit weights vs 16-bit weights
SPEAKER_NOTES: BitNet is the radical edge of this field. If it works at scale, it changes chip design forever.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 42: Inference-Informed Quantization


- Shift: Move from post-training quantization to training-time decisions
- Method: Decide layer precision (FP16/FP8/FP4) based on benchmark impact
- Timing: Decisions made during 'early training' phases
- Benefit: Optimizes model for final inference hardware constraints

<!--
ORIGINAL_NUM: 37
SECTION: Optimization
SLIDE_TYPE: content
SOURCE_REFS: Early Training Scientific Knowledge
FIGURE_NEED: Timeline: Training -> Quantization Decision -> Final Training
SPEAKER_NOTES: We used to train then shrink. Now we ask: 'Which layers actually need to be high precision?' while we are still training.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 43: Rethinking Evaluation & Reasoning


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Evaluation & Reasoning
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 44: The Early Training Evaluation Challenge


- Current evaluation benchmarks fail for SLMs during early training (0-200B tokens)
- Models lack 'appropriate evaluation' to distinguish signal from noise early on
- Research focus: Identifying metrics that predict final performance from early checkpoints
- Analogy: We are currently in the 'primary school' phase of understanding SLM learning

<!--
ORIGINAL_NUM: 3
SECTION: Evaluation & Reasoning
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Early Training Scientific Knowledge, Concluding Remarks
FIGURE_NEED: Timeline graphic showing training phases and evaluation gaps
SPEAKER_NOTES: We struggle to evaluate these models early in their lifecycle. Standard benchmarks are too hard, creating a 'signal problem' for researchers.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 45: Evaluation Signal Problems in Early Training


- Standard benchmarks (MMLU) are too difficult for <7B models in early phases
- Result: High variance and noise prevents effective hyperparameter sweeping
- Solution: New metrics like 'Scientific Compliance' and confidence margins
- Goal: Extract meaningful learning signals before full convergence

<!--
ORIGINAL_NUM: 5
SECTION: Evaluation & Reasoning
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: E2LM Competition, Early Training Scientific Knowledge
FIGURE_NEED: Graph showing noisy benchmark results vs. clean signal metrics
SPEAKER_NOTES: If we can't measure progress early, we can't optimize training. This slide introduces the core problem the E2LM competition addressed.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 46: Theme 8: Benchmarking and Evaluation


- The Challenge: Evaluating undertrained models during early development phases
- E2LM Competition: 0.5B-3B model track with fixed backend
- New Metrics: Scientific Compliance and Confidence Margins
- Goal: Predicting final performance from early signals

<!--
ORIGINAL_NUM: 45
SECTION: Evaluation & Reasoning
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 8, E2LM Competition
FIGURE_NEED: Logo/Banner of E2LM Competition
SPEAKER_NOTES: How do you grade a student who is just learning to read? That's the challenge of early training evaluation.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 47: E2LM Competition Overview


- Scope: Three SLMs (0.5B, 1B, 3B) on two data mixtures
- Data: Web-only Dataset vs. Scientific Knowledge Data Mixture
- Platform: Experiments run on widely available free GPU platforms
- Backend: Fixed evaluation via [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) (EleutherAI)

<!--
ORIGINAL_NUM: 46
SECTION: Evaluation & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: E2LM Competition
FIGURE_NEED: Table showing model sizes and datasets
SPEAKER_NOTES: This competition standardized the playing field, allowing us to isolate the effect of data and training methods on small models.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 48: Scientific Compliance Metric


- Definition: Ability to distinguish scientific truth from coherent noise
- Method: Uses log-likelihood filtering on reasoning questions
- Value: Extracts signal where standard accuracy shows 0%
- Usage: Differentiates between 'memorization' and 'learning'

<!--
ORIGINAL_NUM: 47
SECTION: Evaluation & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Scientific Compliance Metric, Do You Know Your Dataset?
FIGURE_NEED: Conceptual graph of Compliance vs Accuracy
SPEAKER_NOTES: Accuracy is a blunt instrument. Scientific Compliance tells us if the model is actually starting to understand the physics of the world.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 49: MMLU-Var and Confidence Margins


- Innovation: Using completion-style MMLU (MMLU-Var) in 5-shot
- Metric: Confidence margins instead of raw accuracy
- Improvement: Signal quality rose from 0.85 to 0.96
- Impact: Allows detection of learning progress in very weak models

<!--
ORIGINAL_NUM: 48
SECTION: Evaluation & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: MMLU-Var, Early-Stage LLM Evaluation
FIGURE_NEED: Comparison chart of Signal Quality
SPEAKER_NOTES: By looking at confidence margins, we found a much cleaner signal. We can now see progress even when the model is still getting answers wrong.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 50: Theme 7: SLMs as Reward Models and Critics


- Role Shift: SLMs are effective judges, not just generators
- Performance: 20% improvement in code generation search
- Capability: Identifying correct solutions among multiple candidates
- Efficiency: Cheaper to run a small critic than a large generator

<!--
ORIGINAL_NUM: 41
SECTION: Evaluation & Reasoning
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 7, [Smaller Models, Smarter Rewards](https://neurips.cc/virtual/2025/poster/smaller-models-smarter-rewards)
FIGURE_NEED: Diagram of Generator -> Critic workflow
SPEAKER_NOTES: SLMs might be better critics than writers. Using them to judge code improves the final output significantly.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 51: The Learned Evaluator Loop


- Process: SLM generates data -> SLM Evaluator filters it -> Fine-tuning
- Benefit: Creates high-quality synthetic data autonomously
- Usage: Critical for embodied agents where real data is scarce
- Self-Correction: Enables models to improve without human labeling

<!--
ORIGINAL_NUM: 43
SECTION: Evaluation & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Evaluator-Guided Distillation
FIGURE_NEED: Cycle diagram of the Evaluator Loop
SPEAKER_NOTES: This is the engine of self-improvement. The model generates, judges, and learns from its own best work.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 52: Code Evaluation Critics


- Task: Evaluating multiple code generation candidates
- Result: >20% improvement in search capability for accurate code
- Insight: Small models can distinguish 'correct' from 'incorrect' well
- Application: Re-ranking outputs from larger or peer models

<!--
ORIGINAL_NUM: 42
SECTION: Evaluation & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Smaller Models, Smarter Rewards
FIGURE_NEED: Bar chart showing accuracy boost with Critic
SPEAKER_NOTES: A small model can tell you which code snippet works, even if it couldn't write it itself. This 20% boost is massive for coding agents.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 53: Test-Time Scaling with Verifiers


- Concept: Generate many samples, verify with an oracle/critic
- Finding: [Llama](https://github.com/meta-llama/llama)-3-8B matches GPT-4o with sufficient samples
- Implication: Compute spent on verification beats parameter scaling
- Future: SLMs as dedicated verifiers in large-scale systems


*Figure from "LLaMA 3: A Family of Open Foundation Language Models", not reproduced in this release.*
*Figure 1: Compute–data scaling for compute-optimal training. Left: Validation loss versus trainin...*
<!--
ORIGINAL_NUM: 44
SECTION: Evaluation & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Test-Time Scaling
FIGURE_NEED: Graph: Performance vs Number of Samples
FIGURE_ADDED: assets/figures/slide_07/figure_02_page8.png
SPEAKER_NOTES: If you let an SLM try 100 times and have a verifier pick the best one, it beats a giant model. Verification is the key.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 54: Reasoning-Targeted Datasets


- Finding: General benchmarks (MMLU) are too broad for SLMs
- Solution: Subsetting for reasoning-heavy tasks (MMLU-Pro)
- Result: Higher correlation with final model performance
- Takeaway: Evaluate logic, not just fact retrieval

<!--
ORIGINAL_NUM: 49
SECTION: Evaluation & Reasoning
SLIDE_TYPE: content
SOURCE_REFS: Do You Know Your Dataset?
FIGURE_NEED: Venn diagram of General vs Reasoning datasets
SPEAKER_NOTES: SLMs can't memorize the internet. We should test their logic, not their trivia knowledge. Reasoning datasets are the answer.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 55: Future Benchmarking Needs for SLM Development


- Status: We are in 'primary school' regarding SLM learning dynamics
- Need: Benchmarks specifically for code and symbolic logic
- Gap: Lack of intermediate milestones between 'random' and 'competent'
- Call to Action: Develop granular progress metrics for 0-200B tokens

<!--
ORIGINAL_NUM: 50
SECTION: Evaluation & Reasoning
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Concluding Remarks, The Primary School Gap
FIGURE_NEED: Illustration of a gap between early and late training
SPEAKER_NOTES: We know how to grade college students (LLMs) and toddlers (random weights), but we lack the tests for the primary school phase.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 56: Domain Mastery & Edge Deployment


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Deployment
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 57: Theme 9: Domain Specificity and Edge


- Specialization: Small models beating large ones in niche tasks
- Chess: Reasoning emerges from fine-tuning
- Science: Materials and Biomedical breakthroughs
- Edge: Running locally on consumer hardware

<!--
ORIGINAL_NUM: 51
SECTION: Deployment
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 9, Domain Specialization
FIGURE_NEED: Collage of Chess, DNA, and Mobile Phone icons
SPEAKER_NOTES: General intelligence is expensive. Specialized intelligence is cheap and effective. This is where SLMs shine.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 58: Hardware Synergy: Optimizing for Trainium & Edge


- Trainium: AWS chips used for fine-tuning Qwen (Chess challenge)
- Edge: Mobile CPUs (Samsung S24) running LFM2 at 21ms latency
- Ecosystem: ExecuTorch and [LM Studio](https://lmstudio.ai/) standardizing deployment
- Trend: Hardware and Model co-design is becoming essential

<!--
ORIGINAL_NUM: 40
SECTION: Deployment
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Chess Reasoning on Trainium, LFM2, Local-First Ecosystem
FIGURE_NEED: Logos of hardware providers (AWS, Samsung, Apple)
SPEAKER_NOTES: The hardware is dictating the model design. From AWS Trainium to the phone in your pocket, models are being custom-fitted.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 59: Local-First Ecosystem


- Tools: [LM Studio](https://lmstudio.ai/), ExecuTorch, [Llama](https://github.com/meta-llama/llama).cpp
- Adoption: 'Tens of millions of downloads' for top repositories
- Hardware: Standardizing deployment on Mac/Windows consumer GPUs
- Trend: Moving inference from cloud API to local device

<!--
ORIGINAL_NUM: 55
SECTION: Deployment
SLIDE_TYPE: content
SOURCE_REFS: Local-First Ecosystem
FIGURE_NEED: Logos of LM Studio, ExecuTorch, etc.
SPEAKER_NOTES: The tooling has caught up. Millions of developers are now running these models locally, bypassing the cloud entirely.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 60: Chess Reasoning on Trainium


- Experiment: Fine-tuning Qwen 1.7B/8B on [AWS Trainium](https://aws.amazon.com/machine-learning/trainium/)
- Method: GRPO with [Stockfish](https://stockfishchess.org/) as a verifier
- Outcome: Models learned strategy and look-ahead, not just patterns
- Significance: Proves SLMs can learn complex reasoning rules

<!--
ORIGINAL_NUM: 53
SECTION: Deployment
SLIDE_TYPE: content
SOURCE_REFS: Chess Reasoning on Trainium
FIGURE_NEED: Chessboard visualization or loss curve
SPEAKER_NOTES: Chess is pure reasoning. By teaching an SLM to play chess via RL, we proved they can plan ahead, a key trait of intelligence.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 61: Materials Science Breakthrough


- Task: Automated Structure Elucidation in materials science
- Result: 135M parameter model outperformed 3.1B [Llama](https://github.com/meta-llama/llama) model
- Implication: Extreme specialization beats parameter count (20× smaller)
- Proof: Domain logic is more important than general world knowledge

<!--
ORIGINAL_NUM: 52
SECTION: Deployment
SLIDE_TYPE: content
SOURCE_REFS: Materials Science, Automated Structure Elucidation
FIGURE_NEED: Bar chart: 135M vs 3.1B performance
SPEAKER_NOTES: This is the most striking stat. A 135M model beat a 3B model. If you narrow the domain enough, size becomes irrelevant.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 62: Biomedical AI: MedGEMMA


- Model: [MedGEMMA](https://ai.google.dev/gemma/docs/medgemma) (built on Gemma 2)
- Goal: Open-weight biomedical reasoning on efficient footprints
- Limitation: Quantized models struggle with consistency (60-70%)
- Future: Customization allows expert-level accuracy in specific niches

<!--
ORIGINAL_NUM: 54
SECTION: Deployment
SLIDE_TYPE: content
SOURCE_REFS: Biomedical & Chemical, Biomedical AI Agents
FIGURE_NEED: Medical icon or accuracy chart
SPEAKER_NOTES: MedGEMMA is promising but shows the limits. Consistency is still a challenge, but for specific diagnostic tasks, it's getting there.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 63: The Road Ahead


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Future Outlook
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 64: Theme 10: Future Directions & Conclusion


- The Debate: Current limitations vs unrealized potential of SLMs
- Generalization: Pre-training mixtures are the secret sauce
- Sustainability: The only path to Green AI
- Final Verdict: SLMs are a distinct, permanent paradigm

<!--
ORIGINAL_NUM: 56
SECTION: Future Outlook
SLIDE_TYPE: section
SOURCE_REFS: Challenges and Future Directions, Key Takeaways
FIGURE_NEED: Image of a fork in the road (General vs Specialized)
SPEAKER_NOTES: Where do we go from here? The debate is between making them broader or making them deeper in specific niches.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 65: Counter-Perspective: The Limitation Argument


- Viewpoint: Karan Goel argues SLMs are 'frustratingly narrow'
- Argument: Better to compress Large Models than train Small ones
- Risk: Catastrophic forgetting during SFT is more severe in SLMs
- Alternative: Distilling large attention weights into efficient RNNs

<!--
ORIGINAL_NUM: 57
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: The 'Frustration' of Small Models
FIGURE_NEED: Quote graphic from Karan Goel
SPEAKER_NOTES: It's not all hype. Some researchers argue that training small models from scratch is a waste of time compared to compressing big ones.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 66: Generalization vs. Specialization


- Observation: Newer base SLMs generalize better out-of-the-box
- Driver: Improved pre-training data mixtures (proprietary)
- Tension: Fine-tuning improves specific tasks but hurts general reasoning
- Future: Modular systems with specialized SLM experts

<!--
ORIGINAL_NUM: 58
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Generalization vs. Specialization
FIGURE_NEED: Balance scale graphic: General vs Special
SPEAKER_NOTES: The secret sauce is the data mixture. As base models get better, the trade-off between being smart and being specialized is lessening.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 67: Sustainability and Green AI


- Fact: SLMs use significantly less compute and energy
- Benefit: 10-30× cost reduction enables sustainable scaling
- Privacy: Offline capability eliminates data transmission risks
- Vision: AI ubiquity requires efficiency, not just scale

<!--
ORIGINAL_NUM: 59
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Green AI Benefits, Why SLMs Matter
FIGURE_NEED: Green leaf / Energy efficiency icon
SPEAKER_NOTES: If we want AI everywhere, it has to be green. SLMs are the only path to sustainable, ubiquitous AI.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 68: Final Takeaways: The SLM Era


- Paradigm: SLMs are optimized for efficiency, not just 'small LLMs'
- Speed: Speculative decoding (SubSpec) delivers 12.5× speedups
- Quality: RL and Distillation allow <7B models to rival giants
- Future: Hybrid architectures and edge deployment will dominate 2025

<!--
ORIGINAL_NUM: 60
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Key Takeaways, Executive Summary
FIGURE_NEED: Summary infographic of the 4 key points
SPEAKER_NOTES: To wrap up: SLMs are fast, smart, and cheap. With tools like SubSpec and RL, 2025 will be the year of the Small Language Model.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

<!-- SANITY_CHECK: 2026-02-07T05:32:03.639666 -->
<!-- QUALITY: needs_fixes -->
<!-- ISSUES_FIXED: 6 -->
<!-- SLIDES_REMOVED: 0 -->

<!-- Hyperlinks enriched (hybrid): 2026-02-07T05:41:33.317554 -->
<!-- Dictionary links: 11, Agent links: 25, Total: 36 -->

<!-- Images added: 2026-02-07T08:23:28.872374 -->
