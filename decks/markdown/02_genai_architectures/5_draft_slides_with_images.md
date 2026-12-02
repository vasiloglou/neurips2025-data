# 02 Genai Architectures at NeurIPS 2025

<!--
REFLOW_PASS: 2026-02-07T04:35:28.589608
GENERATED: 2026-02-07T03:31:15.754951
TOPIC: 02_genai_architectures
GENERATOR: enrich_hyperlinks_hybrid.py (Pass 4.5)
-->

---


COHERENCE_SCORE: 8

---

## Slide 1: Executive Summary: Architecture Assumptions Break


- Challenge autoregressive dominance using diffusion language models matching [LLaMA3-8B](https://github.com/meta-llama/llama3) quality
- Improve attention reliability via sigmoid-gated heads that eliminate attention sinks
- Enable cheap architecture iteration using [Grafting](https://arxiv.org/abs/2506.05340) at under 2% pretraining compute
- Compress inference memory using [KVzip](https://arxiv.org/abs/2505.23416) for 3–4x KV reduction with negligible loss
- Signal shift toward modular, editable components rather than monolithic transformer stacks


*Figure from [KVzip: Query-Agnostic KV Cache Compression with Context Reconstruction](https://openreview.net/forum?id=JFygzwx8SJ), not reproduced in this release.*
*Figure 1: High-level overview of attention-guided KV-cache compression for tabular reasoning. A l...*
<!--
ORIGINAL_NUM: 1
SECTION: Opening
SLIDE_TYPE: content
SOURCE_REFS: large-language-diffusion-models (LLaDA), Gated Attention for Large Language Models (Best Paper), Grafting: Efficient Architecture Exploration via Diffusion Transformer Editing, KVzip: Query-Agnostic KV Cache Compression with Context Reconstruction
FIGURE_NEED: one-slide architecture landscape map linking diffusion, attention, editing, compression
FIGURE_ADDED: assets/figures/slide_01/figure_01_page1.png
SPEAKER_NOTES: Set the framing: NeurIPS 2025 questioned core architectural dogmas. Emphasize that multiple results converge on modularity, not a single new dominant design.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 2: Agenda


- Challenging Autoregressive Dominance
- Reinventing Attention Mechanics
- Engineering Efficiency and Modularity
- Uncovering Emergent Dynamics
- Beyond the Transformer Standard

<!--
SLIDE_TYPE: agenda
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 3: Challenging Autoregressive Dominance


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Diffusion Language Models
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 4: Theme 1: Diffusion for Language


- Reframe language generation as denoising distribution, not left-to-right token prediction
- Adopt masked diffusion to exploit bidirectional context and iterative refinement
- Compare diffusion scaling and instruction tuning against strong autoregressive baselines


*Figure from "Scalable Diffusion Models with Transformers (DiT)", not reproduced in this release.*
*Figure N: Bubble plots comparing diffusion model performance on ImageNet 256×256 (FID-50K; lower ...*
<!--
ORIGINAL_NUM: 2
SECTION: Diffusion Language Models
SLIDE_TYPE: section
SOURCE_REFS: LLaDA: Large Language Diffusion with mAsking, large-language-diffusion-models (presentation)
FIGURE_NEED: theme divider with AR vs diffusion generation schematic
FIGURE_ADDED: assets/figures/slide_04/figure_02_page2.png
SPEAKER_NOTES: Introduce diffusion language modeling as a first-class alternative to autoregression. Preview the mechanics, results, and why it changes system design options.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 5: Flow Matching: Continuous Generation


- [Flow Matching](https://arxiv.org/abs/2210.02747) provides simulation-free training for continuous normalizing flows
- Simplify diffusion training by directly regressing vector fields without score matching
- Enable faster sampling with straight-line paths in latent space
- Achieve competitive generation quality with reduced computational overhead
- Influence next-generation diffusion architectures through simplified training objectives


*Figure from "Flow Matching for Generative Modeling", not reproduced in this release.*
*Figure 1: Qualitative comparison of generated 2D density/energy heatmaps across diffusion-based s...*
<!--
ORIGINAL_NUM: 35
SECTION: Diffusion Language Models
SOURCE: Paper #12: Flow Matching
FIGURE_NEED: workflow diagram
FIGURE_ADDED: assets/figures/slide_05/figure_04_page7.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 6: Diffusion Forcing: Unified Sequence Modeling


- [Diffusion Forcing](https://arxiv.org/abs/2407.01392) unifies autoregressive and diffusion training in single framework
- Train with variable horizon noise schedules enabling both next-token and full-sequence objectives
- Achieve superior performance on algorithmic reasoning and planning tasks
- Enable flexible inference modes switching between AR and diffusion generation
- Bridge gap between discrete and continuous sequence modeling paradigms


*Figure from "Diffusion Forcing: Next-token Prediction Meets Full-sequence Diffusion", not reproduced in this release.*
*Figure N: Qualitative comparison of three training/generation paradigms (Teacher Forcing, Full-Se...*
<!--
ORIGINAL_NUM: 33
SECTION: Diffusion Language Models
SOURCE: Paper #14: Diffusion Forcing
FIGURE_NEED: workflow diagram
FIGURE_ADDED: assets/figures/slide_06/figure_01_page2.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 7: LLaDA: Adapting Diffusion for Discrete Tokens


- Apply forward process by masking each token independently with probability t
- Run reverse process using transformer to predict masked tokens from t=1 to t=0
- Train via maximum likelihood objectives comparable to standard language modeling
- Tune instructions by masking only response tokens during supervised fine-tuning
- Enable natural bidirectional conditioning unlike strictly causal decoding


*Figure from "LLaDA: Large Language Diffusion with mAsking", not reproduced in this release.*
*Figure N: Schematic of an iterative masking pipeline. A partially masked input sequence is provid...*
<!--
ORIGINAL_NUM: 3
SECTION: Diffusion Language Models
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: [LLaDA](https://arxiv.org/abs/2502.09992): Large Language Diffusion with mAsking, large-language-diffusion-models (presentation)
FIGURE_NEED: timeline diagram of masking schedule and iterative unmasking steps
FIGURE_ADDED: assets/figures/slide_07/figure_02_page3.png
SPEAKER_NOTES: Explain diffusion-in-language without heavy math: masking is the noise process, unmasking is denoising. Highlight that training remains likelihood-based and SFT is straightforward.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 8: LLaDA Results and Evolution


- Match [LLaMA](https://github.com/meta-llama/llama) 3 8B across roughly 20 standard LLM benchmarks
- Surpass [GPT-4o](https://openai.com/gpt-4) on reversal poem completion via iterative refinement behavior
- Demonstrate strong multi-turn dialogue performance comparable to AR baselines
- Extend to multimodality using LLaDA-V for vision-language tasks
- Scale efficiency using diffusion MoE with ~1B active beating 8B dense


*Figure from "LLaDA: Large Language Diffusion with mAsking", not reproduced in this release.*
*Figure N: Performance scaling with compute (FLOPs) for an autoregressive baseline versus LLaDA ac...*
<!--
ORIGINAL_NUM: 4
SECTION: Diffusion Language Models
SLIDE_TYPE: content
SOURCE_REFS: LLaDA: Large Language Diffusion with mAsking, large-language-diffusion-models (presentation), LLaDA-V (project evolution notes), LLaDA-MoE-7B-A1B (project evolution notes)
FIGURE_NEED: benchmark bar chart plus timeline of LLaDA → V → 1.5 → MoE
FIGURE_ADDED: assets/figures/slide_07/figure_03_page6.png
SPEAKER_NOTES: Emphasize the headline: diffusion reached parity with a strong AR model at 8B. The follow-on variants show diffusion is becoming a platform, not a one-off paper.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 9: Parallel Decoding: Draft-and-Verify for Diffusion LLMs


- - Apply draft-and-verification to enable lossless parallel generation for diffusion LLMs
- Reduce inference latency significantly while maintaining generation quality
- Implement novel verification mechanism ensuring mathematical correctness guarantees
- Enable faster sampling by parallelizing the iterative denoising process
- Significantly reduces inference latency without quality loss
- Novel verification mechanism ensures correctness guarantees

<!--
ORIGINAL_NUM: 45
SECTION: Diffusion Language Models
SOURCE: NeurIPS: Free Draft-and-Verification: Toward Loss
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 10: Visual Autoregressive (VAR): Next-Scale Prediction


- Replace next-token prediction with next-scale prediction for image generation
- Generate images progressively from coarse to fine resolution in autoregressive manner
- Achieve state-of-the-art ImageNet generation with 1.80 FID at 256×256
- Scale efficiently to high resolution by predicting hierarchical image representations
- Demonstrate autoregressive modeling extends beyond language to visual domains


*Figure from "Visual Autoregressive Modeling (VAR): Scalable Image Generation via Next-Scale Prediction", not reproduced in this release.*
*Figure N: Comparison of three autoregressive generative modeling paradigms. (a) Standard autoregr...*
<!--
ORIGINAL_NUM: 32
SECTION: Diffusion Language Models
SOURCE: Paper #8: VAR
FIGURE_NEED: workflow diagram
FIGURE_ADDED: assets/figures/slide_10/figure_03_page2.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 11: Reinventing Attention Mechanics


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Attention Mechanisms
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 12: Theme 2: Attention Innovations


- Fix transformer pathologies by small, measurable modifications to attention blocks
- Ground alternatives with theory showing linear attention is efficiently learnable
- Study sparsity emergence as data-driven property, not purely architectural choice


*Figure from "Gated Attention for Large Language Models (NeurIPS 2025 Best Paper)", not reproduced in this release.*
*Figure 1: Conceptual roadmap of AI evolution from ANI to AGI and ASI, highlighting the proposed “...*
<!--
ORIGINAL_NUM: 5
SECTION: Attention Mechanisms
SLIDE_TYPE: section
SOURCE_REFS: Gated Attention for Large Language Models (Best Paper), learning-linear-attention-in-polynomial-time (presentation), the-emergence-of-sparse-attention-impact-of-data-distribution-and-benefits-of (presentation)
FIGURE_NEED: attention variants taxonomy: softmax, gated, linear, sparse
FIGURE_ADDED: assets/figures/slide_12/figure_03_page14.png
SPEAKER_NOTES: Position attention work as both practical and theoretical. The unifying goal is robust training and long-context behavior without expensive architectural rewrites.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 13: FlashAttention: The IO-Aware Standard for Scaling


- [FlashAttention](https://github.com/Dao-AILab/flash-attention) enables exact attention with O(1) memory via IO-aware tiling
- Achieve 2-4x speedup by minimizing GPU memory reads/writes during attention computation
- Support longer sequences by removing quadratic memory bottleneck from SDPA
- Enable training efficiency improvements that make gated attention and other variants practical
- Establish foundation for all modern efficient attention implementations


*Figure from "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness", not reproduced in this release.*
*Figure 1: Overview of FlashAttention. Left: GPU/CPU memory hierarchy annotated with approximate b...*
<!--
ORIGINAL_NUM: 31
SECTION: Attention Mechanisms
TITLE_IMPROVED: true
SOURCE: Paper #7: FlashAttention
FIGURE_NEED: architecture diagram
FIGURE_ADDED: assets/figures/slide_13/figure_01_page2.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 14: Ring Attention: Distributed Long Context


- [Ring Attention](https://arxiv.org/abs/2310.01889) enables near-infinite context via distributed attention computation
- Distribute attention calculation across devices using ring communication pattern
- Scale context length beyond single device memory constraints with linear overhead
- Maintain exact attention computation without approximation or compression
- Enable million-token contexts for applications like document analysis and code understanding


*Figure from "Ring Attention with Blockwise Transformers for Near-Infinite Context", not reproduced in this release.*
*Figure 1: Distributed blockwise attention computation and execution order across devices. (a) Per...*
<!--
ORIGINAL_NUM: 34
SECTION: Attention Mechanisms
SOURCE: Paper #15: Ring Attention
FIGURE_NEED: architecture diagram
FIGURE_ADDED: assets/figures/slide_14/figure_02_page4.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 15: Attention Sinks: Preserving Stability in Streaming


- Define attention sink as irrelevant early tokens receiving disproportionate attention mass
- Demonstrate gated heads suppress sink behavior via learned near-zero gating
- Improve long-context generalization by reducing spurious positional anchoring artifacts
- Stabilize training dynamics by preventing runaway dominance of initial tokens

<!--
ORIGINAL_NUM: 8
SECTION: Attention Mechanisms
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Gated Attention for Large Language Models, gated-attention-for-large-language-models-non-linearity-sparsity-and-attention (talk)
FIGURE_NEED: heatmap: baseline attention vs gated attention showing reduced first-token sink
SPEAKER_NOTES: Make the pathology concrete with a visual: many heads lock onto token 1. Explain that gating gives the model an escape hatch—turning off attention outputs entirely.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 16: Gated Attention: Minimal Change


- Insert head-specific sigmoid gate after SDPA to scale attention outputs
- Compute output as σ(g) ⊙ SDPA(Q,K,V) with negligible implementation complexity
- Introduce non-linearity into softmax attention’s low-rank mapping behavior
- Learn query-dependent sparsity by zeroing attention outputs when appropriate
- Deploy in production via Qwen3-Next architecture with consistent gains

<!--
ORIGINAL_NUM: 6
SECTION: Attention Mechanisms
SLIDE_TYPE: content
SOURCE_REFS: [Gated Attention](https://arxiv.org/abs/2505.06708) for Large Language Models (NeurIPS 2025 Best Paper), gated-attention-for-large-language-models-non-linearity-sparsity-and-attention (talk)
FIGURE_NEED: transformer block diagram highlighting post-SDPA sigmoid gate
SPEAKER_NOTES: Stress why it won Best Paper: it’s tiny, easy to adopt, and thoroughly validated. Explain the gate as both non-linearity and a learned sparse controller.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 17: Gated Attention: Experimental Evidence


- Compare 30 attention variants under identical training conditions for rigor
- Train 15B MoE and 1.7B dense models on 3.5T tokens dataset
- Improve stability by tolerating larger learning rates without training collapse
- Enable long-context extrapolation demonstrated up to one million tokens
- Show committee expectation of wide adoption due to evidence depth


*Figure from "Linear Attention: Learning in Polynomial Time", not reproduced in this release.*
*Figure N: Comparison of computational cost across a range of classifiers and neural network archi...*
<!--
ORIGINAL_NUM: 7
SECTION: Attention Mechanisms
SLIDE_TYPE: content
SOURCE_REFS: [Gated Attention](https://arxiv.org/abs/2505.06708) for Large Language Models (NeurIPS 2025 Best Paper), Algorithmic Collective Action (committee quote reference)
FIGURE_NEED: table summarizing variants, scales, tokens, and long-context results
FIGURE_ADDED: assets/figures/slide_12/figure_14_page16.png
SPEAKER_NOTES: The story is not a single benchmark win; it’s repeatability across scales and conditions. Call out the 3.5T tokens and 1M-token extrapolation as standout numbers.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 18: Linear Attention: Learnability Guarantee


- Prove linear attention QKᵀV is learnable in polynomial time theoretically
- Contrast softmax attention hardness results under cryptographic assumptions
- Require d² heads for guaranteed convergence in formal algorithm construction
- Observe increasing heads makes loss approximately convex in experiments
- Explain competitiveness of SSMs and RNN variants through optimization lens


*Figure from "Linear Attention: Learning in Polynomial Time", not reproduced in this release.*
*Figure N: Schematic illustration of a stacked Graph Transformer architecture. Left: a generic dee...*
<!--
ORIGINAL_NUM: 9
SECTION: Attention Mechanisms
SLIDE_TYPE: content
SOURCE_REFS: learning-linear-attention-in-polynomial-time (presentation), Mamba: Linear-Time Sequence Modeling with Selective State Spaces (context)
FIGURE_NEED: concept figure: optimization landscape becoming convex-like with more heads
FIGURE_ADDED: assets/figures/slide_12/figure_20_page21.png
SPEAKER_NOTES: This slide provides theory to justify why non-softmax sequence models work well. Link over-parameterization to easier optimization and explain the d² heads result carefully.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 19: ZeroS: Zero-Sum Linear Attention Innovation


- - Apply zero-sum constraint Z = QK^T - λI to maintain attention properties with linear complexity
- Achieve O(n) computation while preserving transformer-level performance on language tasks
- Eliminate softmax normalization through mathematical reformulation of attention weights
- Enable efficient training via novel backward pass derivation for zero-sum attention
- Maintains transformer performance while reducing computational complexity
- Novel mathematical framework for attention mechanism design

<!--
ORIGINAL_NUM: 40
SECTION: Attention Mechanisms
SOURCE: NeurIPS: ZeroS: Zero‑Sum Linear Attention for Eff
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 20: Hybrid Attention: Beyond Pure Mechanisms


- - Combine softmax attention with linear attention using learned routing weights per layer
- Integrate RoPE with ALiBi and other positional encodings for improved length extrapolation
- Enable dynamic switching between attention mechanisms based on sequence characteristics
- Achieve performance gains by selecting optimal attention type per head or token
- RoPE integration with alternative positional encodings
- Performance gains through adaptive attention switching

<!--
ORIGINAL_NUM: 42
SECTION: Attention Mechanisms
SOURCE: NeurIPS: Rope to Nope and Back Again: A New Hybri
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 21: Engineering Efficiency and Modularity


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Efficiency & Modularity
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 22: Theme 3: Architecture Editing & Efficiency


- Replace expensive pretraining loops with operator-level editing and validation
- Target deployment bottlenecks using cache compression and modular replacements
- Quantify architecture locality to justify cheaper sequence mixers


*Figure from "Grafting: Efficient Architecture Exploration via Diffusion Transformer Editing", not reproduced in this release.*
*Figure 1: Schematic comparison of Hyena-X and Hyena-Y block designs. Each panel illustrates the s...*
<!--
ORIGINAL_NUM: 11
SECTION: Efficiency & Modularity
SLIDE_TYPE: section
SOURCE_REFS: Grafting: Efficient Architecture Exploration via Diffusion Transformer Editing, KVzip: Query-Agnostic KV Cache Compression with Context Reconstruction
FIGURE_NEED: pipeline view: edit operator → distill activations → finetune → evaluate
FIGURE_ADDED: assets/figures/slide_01/figure_06_page6.png
SPEAKER_NOTES: This theme is about making progress cheaper and deployment faster. Position Grafting as R&D acceleration and KVzip as inference system optimization.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 23: Theme 5: Mixture of Experts


- Improve MoE efficiency by strengthening expert specialization and routing decisions
- Balance loads while preserving quality across heterogeneous experts
- Blend MoE with diffusion to reduce active parameters without performance loss

<!--
ORIGINAL_NUM: 21
SECTION: Efficiency & Modularity
SLIDE_TYPE: section
SOURCE_REFS: advancing-expert-specialization-for-better-moe (presentation), LLaDA-MoE-7B-A1B (project evolution notes)
FIGURE_NEED: MoE block diagram with router, experts, and load-balancing signals
SPEAKER_NOTES: Position MoE as the compute-scaling lever complementary to architecture changes. Highlight that diffusion+MoE is emerging, not just AR+MoE.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 24: Mixture of Experts: Efficient Scaling


- Scale model parameters while keeping inference compute constant via sparse expert routing
- Achieve sub-linear scaling costs by activating only small subset of parameters per token
- Demonstrate expert specialization emerges naturally during training without explicit guidance
- Enable trillion-parameter models with practical serving constraints
- Combine with diffusion (LLaDA-MoE) and gated attention for compound efficiency gains

<!--
ORIGINAL_NUM: 36
SECTION: Efficiency & Modularity
SOURCE: Paper #13: MoE
FIGURE_NEED: architecture diagram
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 25: Better MoE via Expert Specialization


- Target true expert specialization rather than redundant experts with similar behaviors
- Optimize routing to improve quality while keeping per-token compute bounded
- Maintain load balancing to avoid hotspot experts and underutilized capacity
- Use data selection and routing signals to encourage distinct expert competencies

<!--
ORIGINAL_NUM: 22
SECTION: Efficiency & Modularity
SLIDE_TYPE: content
SOURCE_REFS: advancing-expert-specialization-for-better-moe (presentation)
FIGURE_NEED: visual: expert utilization histogram before/after specialization methods
SPEAKER_NOTES: Focus on the core problem: MoE can waste capacity if experts do not differentiate. Emphasize routing and balancing as the practical knobs.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 26: Diffusion-MoE: High Sparsity, High Performance


- Introduce diffusion MoE model with ~1B active parameters outperforming 8B dense
- Demonstrate convergence of diffusion generation and sparse expert computation
- Suggest future scaling path: parallel denoising plus conditional expert activation


*Figure from "Scalable Diffusion Models with Transformers (DiT)", not reproduced in this release.*
*Figure N: FID-50K versus training steps for diffusion model variants across model scales (S, B, L...*
<!--
ORIGINAL_NUM: 23
SECTION: Efficiency & Modularity
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: LLaDA-MoE-7B-A1B (project evolution notes), LLaDA: Large Language Diffusion with mAsking
FIGURE_NEED: comparison table: active parameters vs quality for dense, MoE, diffusion-MoE
FIGURE_ADDED: assets/figures/slide_04/figure_06_page6.png
SPEAKER_NOTES: Keep the message crisp: diffusion is not only viable, it can pair with MoE. This hints at a new compute-efficient frontier beyond dense AR scaling.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 27: Grafting: Two-Stage Editing Method


- Initialize new operator via activation distillation matching original operator outputs
- Run lightweight end-to-end finetuning to mitigate error propagation effects
- Achieve architecture exploration using under 2% of pretraining compute
- Use under 10% of original training data for rapid iteration cycles
- Support operator swaps without full retraining from scratch

<!--
ORIGINAL_NUM: 12
SECTION: Efficiency & Modularity
SLIDE_TYPE: content
SOURCE_REFS: [Grafting](https://arxiv.org/abs/2506.05340): Efficient Architecture Exploration via Diffusion Transformer Editing
FIGURE_NEED: two-stage diagram: activation distillation then short finetuning loop
SPEAKER_NOTES: Explain that Grafting is architecture A/B testing at low cost. The key is distilling intermediate behavior, then finetuning to absorb distribution shift.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 28: Grafting Finding: DiT Attention Locality


- Quantify diffusion transformer attention as largely local in image generation
- Motivate replacing global attention with local sequence mixers for speed
- Enable modular head replacement rather than full-block redesign
- Align with sparse attention emergence showing locality depends on training data


*Figure from "Denoising Diffusion Probabilistic Models (DDPM)", not reproduced in this release.*
*Figure N: Relationship between compute and generative performance measured by FID-50K. (Left) Sca...*
<!--
ORIGINAL_NUM: 13
SECTION: Efficiency & Modularity
SLIDE_TYPE: content
SOURCE_REFS: Grafting: Efficient Architecture Exploration via Diffusion Transformer Editing, exploring-diffusion-transformer-designs-via-grafting (presentation)
FIGURE_NEED: attention distance histogram showing local dominance in [DiT](https://github.com/facebookresearch/DiT) layers
FIGURE_ADDED: assets/figures/slide_04/figure_08_page8.png
SPEAKER_NOTES: The surprising empirical claim is that full attention may be overkill for DiTs. This creates permission to try cheaper mixers, validated by the grafting workflow.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 29: Grafting Results: Speed–Quality Tradeoffs


- Replace MHA with local gated convolutions in [PixArt-Sigma](https://github.com/PixArt-alpha/PixArt-sigma) for 1.43x speedup
- Maintain quality with under 2% GenEval score drop after replacement
- Halve depth in DiT-XL/2 achieving 2x depth reduction with FID 2.77
- Release 22 grafted ImageNet generation models for reproducible comparison

<!--
ORIGINAL_NUM: 14
SECTION: Efficiency & Modularity
SLIDE_TYPE: content
SOURCE_REFS: Grafting: Efficient Architecture Exploration via Diffusion Transformer Editing
FIGURE_NEED: scatter plot: speedup vs quality (GenEval/FID) for grafted variants
SPEAKER_NOTES: Anchor the slide in numbers: 1.43x speedup and <2% quality drop. Note that public releases make it easier for others to benchmark and extend.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 30: KVzip: Lossless Compression Criterion


- Define losslessness as exact context reconstructability from compressed KV cache
- Pre-fill model to build KV cache, then teacher-force reconstruct original context
- Record maximum attention scores per KV pair to estimate global importance
- Evict low-importance KV pairs while preserving reconstructability behavior
- Compress once and reuse across many queries due to query-agnostic design

<!--
ORIGINAL_NUM: 15
SECTION: Efficiency & Modularity
SLIDE_TYPE: content
SOURCE_REFS: [KVzip](https://arxiv.org/abs/2505.23416): Query-Agnostic KV Cache Compression with Context Reconstruction, kvzip-query-agnostic-kv-cache-compression-with-context-reconstruction (talk)
FIGURE_NEED: flowchart: prefill → reconstruct → score KV → evict → serve queries
SPEAKER_NOTES: Clarify the novelty: compression target is not next-token loss but context reconstruction. That makes the cache reusable across users and query types.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 31: KVzip: Practical Deployment Gains


- Reduce KV memory footprint by 3–4x across tested long-context settings
- Speed inference latency by roughly 2x due to smaller cache operations
- Maintain quality with negligible loss across multiple model families
- Validate up to 170K context length on [LLaMA3.1-8B](https://github.com/meta-llama/llama3) and [Qwen2.5-14B](https://github.com/QwenLM/Qwen2.5)
- Support multi-user deployments where shared context serves many queries

<!--
ORIGINAL_NUM: 16
SECTION: Efficiency & Modularity
SLIDE_TYPE: content
SOURCE_REFS: KVzip: Query-Agnostic KV Cache Compression with Context Reconstruction
FIGURE_NEED: before/after memory and latency bars with context length scaling curve
SPEAKER_NOTES: Emphasize systems significance: KV cache is the dominant runtime memory at long context. The query-agnostic property is what makes it viable for real products.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 32: Uncovering Emergent Dynamics


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Learning Dynamics
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 33: Diffusion Training Dynamics: Implicit Regularization


- - Identify implicit dynamical regularization emerging from noise schedule and denoising objectives
- Demonstrate training dynamics naturally prevent memorization through stochastic trajectory analysis
- Provide theoretical framework explaining superior generalization via diffusion process geometry
- Show noise injection creates implicit regularization stronger than explicit dropout or weight decay
- Training dynamics naturally enforce generalization without explicit regularization
- Theoretical framework explains why diffusion models generalize well

<!--
ORIGINAL_NUM: 39
SECTION: Learning Dynamics
SOURCE: NeurIPS: Why Diffusion Models Don't Memorize: The
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 34: Theme 4: Scaling and Depth


- Test whether depth scaling benefits extend beyond language and vision
- Analyze deep network learning dynamics to prevent training pathologies
- Connect scaling improvements with stability studies like rank collapse

<!--
ORIGINAL_NUM: 17
SECTION: Learning Dynamics
SLIDE_TYPE: section
SOURCE_REFS: 1000-Layer Networks for RL (Best Paper), demystifying-depth-principles-of-learning-in-deep-neural-networks (Breiman Lecture), from-condensation-to-rank-collapse-a-two-stage-analysis-of-transformer-training (presentation)
FIGURE_NEED: theme divider showing depth axis across domains: NLP, vision, RL
SPEAKER_NOTES: Depth has been a proven lever for LLMs; this theme asks if it generalizes. Also highlight that deeper models demand better understanding of training dynamics.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 35: Muon Optimizer: Orthogonal Updates


- [Muon](https://github.com/KellerJordan/Muon) maintains orthogonality in parameter updates during large-scale training
- Achieve faster convergence by preventing gradient interference across parameter dimensions
- Improve training stability for deep networks through geometric constraints on updates
- Demonstrate consistent gains across language modeling and vision tasks
- Enable more aggressive learning rates by controlling update geometry


*Figure from "Muon: Orthonormal Updates for Large-Scale Training", not reproduced in this release.*
*Figure N: Convergence of PDF-sampled NLO predictions with the number of random PDF draws at the L...*
<!--
ORIGINAL_NUM: 37
SECTION: Learning Dynamics
SOURCE: Paper #18: Muon
FIGURE_NEED: benchmark chart
FIGURE_ADDED: assets/figures/slide_35/figure_13_page26.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 36: Demystifying Depth: Learning Principles


- Explain why depth improves expressivity and feature reuse across training stages
- Characterize training dynamics shifts as depth increases in deep networks
- Provide theoretical framing for stable optimization at extreme depth regimes
- Inform architecture choices that trade depth, width, and normalization strategies

<!--
ORIGINAL_NUM: 19
SECTION: Learning Dynamics
SLIDE_TYPE: content
SOURCE_REFS: demystifying-depth-principles-of-learning-in-deep-neural-networks (Andrew Saxe)
FIGURE_NEED: conceptual diagram: depth effects on representation hierarchy and dynamics
SPEAKER_NOTES: Keep it high-level: this lecture provides intuition and theory for why depth helps. Use it to motivate careful engineering rather than blind depth scaling.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 37: Extreme Depth: Emergent Capabilities at 1k+ Layers


- Scale RL networks from typical 2–5 layers to over 1000 layers
- Achieve 2–50x improvements in self-supervised goal-reaching performance
- Demonstrate depth scaling benefits outside supervised language and vision
- Suggest depth scaling may represent a universal performance principle

<!--
ORIGINAL_NUM: 18
SECTION: Learning Dynamics
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: 1000-Layer Networks for RL (arXiv 2503.14858)
FIGURE_NEED: plot: RL performance vs network depth on goal-reaching benchmarks
SPEAKER_NOTES: This result is striking because RL historically avoided deep stacks for stability. Use it to argue the scaling playbook is spreading to new domains.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 38: Training Dynamics: Condensation → Rank Collapse


- Identify condensation phase where weights rapidly organize into structured regimes
- Warn rank collapse phase can cause pathological convergence and capacity loss
- Motivate monitoring singular value spectra and representation ranks during training
- Enable more stable training procedures by detecting collapse early

<!--
ORIGINAL_NUM: 20
SECTION: Learning Dynamics
SLIDE_TYPE: content
SOURCE_REFS: from-condensation-to-rank-collapse-a-two-stage-analysis-of-transformer-training (presentation)
FIGURE_NEED: two-phase training curve with rank metrics over steps
SPEAKER_NOTES: Tie dynamics to practice: deeper or longer-trained models risk new failure modes. This work supplies diagnostics and conceptual phases to watch.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 39: Sparse Attention Emergence Drivers


- Show data distribution shapes learned sparsity patterns during training
- Demonstrate repetition in training data improves sparse attention acquisition
- Connect emergence results with locality findings from diffusion transformer studies
- Inform sparse design choices using dataset statistics, not fixed heuristics

<!--
ORIGINAL_NUM: 10
SECTION: Learning Dynamics
SLIDE_TYPE: content
SOURCE_REFS: the-emergence-of-sparse-attention-impact-of-data-distribution-and-benefits-of (presentation), Grafting: Efficient Architecture Exploration via Diffusion Transformer Editing (locality link)
FIGURE_NEED: diagram: data properties → learned sparsity regimes → efficiency tradeoffs
SPEAKER_NOTES: Frame sparsity as something models learn when data supports it. This suggests co-design: choose sparsity mechanisms aligned with repetition and locality structure in corpora.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 40: Knowledge Localization in Transformers


- Diffusion transformers exhibit spatially localized knowledge patterns
- Knowledge editing becomes more precise through localization mapping
- Implications for targeted model updates without catastrophic forgetting

<!--
ORIGINAL_NUM: 41
SECTION: Learning Dynamics
SOURCE: NeurIPS: Localizing Knowledge in Diffusion Transf
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 41: Memory Mosaics: Associative Learning Dynamics


- Reveal unexpected quick learning phenomena in simple associative memory models
- Demonstrate that memory networks can rapidly adapt to new patterns without catastrophic forgetting
- Show mosaic-like memory organization emerges naturally during associative learning
- Connect findings to transformer in-context learning and few-shot capabilities
- Provide theoretical foundation for understanding rapid adaptation in large models

<!--
ORIGINAL_NUM: 38
SECTION: Learning Dynamics
SOURCE: Paper #17: Memory Mosaics
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 42: Positional Encoding: Hidden Architecture Component


- - Show positional encoding design critically impacts in-context learning through ablation studies
- Reveal vocabulary learning benefits from learned vs fixed positional representations
- Demonstrate [RoPE](https://arxiv.org/abs/2104.09864) vs ALiBi vs absolute encodings affect reasoning task performance
- Question fundamental architecture assumptions about position representation in transformers
- Vocabulary learning benefits reveal positional encoding's role beyond sequence modeling
- Architecture assumptions about position representation need revision

<!--
ORIGINAL_NUM: 44
SECTION: Learning Dynamics
SOURCE: NeurIPS: Vocabulary In-Context Learning in Transf
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 43: Beyond the Transformer Standard


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Next-Gen Architectures
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 44: Theme 6: Nested Learning Paradigm


- Recast deep learning as nested optimization problems with context flow compression
- Claim transformer depth may be illusion: linear layers updated at different frequencies
- Propose self-modifying recurrent modules for continual, unbounded in-context learning

<!--
ORIGINAL_NUM: 24
SECTION: Next-Gen Architectures
SLIDE_TYPE: section
SOURCE_REFS: Nested Learning: The Illusion of Deep Learning Architectures (OpenReview nbMeRvNb7A)
FIGURE_NEED: nested optimization stack diagram showing multi-timescale updates
SPEAKER_NOTES: Frame this as a conceptual re-foundation rather than an incremental trick. The value is a unifying lens connecting architecture, optimization, and in-context learning.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 45: Nested Learning: Key Claims


- Model learning as hierarchy of nested, parallel optimization problems with context flow
- Explain in-context learning as compressing and updating internal context flows
- Argue transformers act like linear layers with distinct frequency update schedules
- Provide white-box interpretability via explicit optimization structure over hidden states

<!--
ORIGINAL_NUM: 25
SECTION: Next-Gen Architectures
SLIDE_TYPE: content
SOURCE_REFS: Nested Learning: The Illusion of Deep Learning Architectures
FIGURE_NEED: concept figure: context flow compression across nested levels
SPEAKER_NOTES: Present cautiously: it’s provocative, but offers an explanatory framework. Emphasize the interpretability angle and the attempt to unify optimization and architecture.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 46: Hope Architecture: Self-Modifying Memory


- Introduce Hope as recurrent learning module that updates weights using internal objective
- Use Continuum Memory System with modules updating at different rates and timescales
- Enable self-referential memory optimization to reduce forgetting across contexts
- Report stronger recall-intensive language and commonsense reasoning performance

<!--
ORIGINAL_NUM: 26
SECTION: Next-Gen Architectures
SLIDE_TYPE: content
SOURCE_REFS: Nested Learning: The Illusion of Deep Learning Architectures
FIGURE_NEED: Hope block diagram: CMS modules with distinct update rates and shared objective
SPEAKER_NOTES: Position Hope as an architecture proposal motivated by the NL framework. Connect to the LLM limitation: context-window dependence and limited continual adaptation.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 47: Vision Tokenization: Beyond Text Paradigms


- - Enable end-to-end tokenizer tuning during vision-language pretraining rather than fixed BPE
- Develop vision-specific tokenization using patch embeddings and learned clustering
- Achieve better multimodal alignment through joint optimization of visual and text tokenizers
- Demonstrate improved performance on vision-language benchmarks with adaptive tokenization
- Vision-specific tokenization strategies outperform text-adapted approaches
- Learnable tokenization enables better multimodal alignment

<!--
ORIGINAL_NUM: 43
SECTION: Next-Gen Architectures
SOURCE: NeurIPS: End-to-End Vision Tokenizer Tuning
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 48: Tokenizer-Free and Multi-Token Attention


- Adopt dynamic chunking to learn hierarchical tokens on-demand during inference
- Reduce energy usage by generating large multimodal tokens only when necessary
- Apply [multi-token attention](https://arxiv.org/abs/2407.21530) by convolving windows before attention comparisons
- Improve long-document QA by matching phrases rather than isolated tokens

<!--
ORIGINAL_NUM: 28
SECTION: Next-Gen Architectures
SLIDE_TYPE: content
SOURCE_REFS: on-device-edge-ai (presentation)
FIGURE_NEED: side-by-side: fixed tokenization vs dynamic chunks; token vs phrase attention
SPEAKER_NOTES: Translate the idea: tokenization becomes learned and adaptive, not fixed. Multi-token attention is a simple way to make attention operate at phrase granularity.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 49: Additional Innovations: Tokens to Edge


- Remove fixed tokenization using dynamic chunking and tokenizer-free hierarchies
- Improve retrieval and QA using multi-token attention over short phrase windows
- Scale efficiently using weight-space growing operators and distributed edge deployment

<!--
ORIGINAL_NUM: 27
SECTION: Next-Gen Architectures
SLIDE_TYPE: section
SOURCE_REFS: on-device-edge-ai (presentation), non-euclidean-foundation-models-and-geometric-learning-advancing-ai-beyond (presentation)
FIGURE_NEED: innovation collage: tokenizer-free, multi-token attention, weight growth, edge split
SPEAKER_NOTES: This section captures strong secondary trends that impact product constraints. Emphasize energy, latency, and multimodal flexibility as the driving forces.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 50: Summary & Future Directions


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Closing
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 51: Key Takeaways: What Changed


- Accept post-autoregressive alternatives as competitive after diffusion matches [LLaMA3-8B](https://github.com/meta-llama/llama3)
- Adopt gated attention as low-risk patch solving attention sinks and improving stability
- Use [Grafting](https://arxiv.org/abs/2506.05340) to explore operator swaps at <2% compute and <10% data
- Deploy [KVzip](https://arxiv.org/abs/2505.23416) to cut long-context memory 3–4x and latency about 2x
- Expect stronger theory-to-practice loop via linear attention learnability guarantees

<!--
ORIGINAL_NUM: 29
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: LLaDA, Gated Attention, Grafting, KVzip, learning-linear-attention-in-polynomial-time
FIGURE_NEED: summary table: innovation → benefit → key metric → adoption readiness
SPEAKER_NOTES: This is the consolidation slide: one bullet per major payoff, with numbers. Emphasize that most wins are modular and implementable without retraining from scratch.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 52: Future Directions: Modular GenAI Stack


- Combine diffusion generation with MoE routing for parallelism and lower active compute
- Standardize editable operators using grafting-like distillation for rapid architecture iteration
- Design attention as swappable module mixing gated, sparse, and local mechanisms
- Optimize inference stacks using reconstruction-based cache compression and long-context tests
- Pursue nested learning systems enabling continual memory beyond fixed context windows

<!--
ORIGINAL_NUM: 30
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: LLaDA and LLaDA-MoE evolution, Gated Attention, Grafting, KVzip, Nested Learning: The Illusion of Deep Learning Architectures
FIGURE_NEED: roadmap diagram: training-time modularity + inference-time efficiency + continual learning
SPEAKER_NOTES: Close with an architectural thesis: modular components will be designed, swapped, and compressed independently. Point to continual learning and memory as the next major frontier.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

<!-- SANITY_CHECK: 2026-02-07T05:27:05.795445 -->
<!-- QUALITY: needs_fixes -->
<!-- ISSUES_FIXED: 9 -->
<!-- SLIDES_REMOVED: 0 -->

<!-- Hyperlinks enriched (hybrid): 2026-02-07T05:33:11.088017 -->
<!-- Dictionary links: 1, Agent links: 18, Total: 19 -->

<!-- Images added: 2026-02-07T08:14:39.442314 -->
