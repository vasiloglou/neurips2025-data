# Presenter Script: Genai Architectures at NeurIPS 2025

<!--
GENERATED: 2026-02-07T08:32:50.915977
TOPIC: 02_genai_architectures
GENERATOR: generate_presenter_script.py (Pass 6)
SOURCE_SLIDES: 5_draft_slides_with_images.md
TOTAL_SLIDES: 52
TOTAL_TIME: ~41 min
-->

## Timing Summary

| Section | Slides | Count | Est. Time |
|---------|--------|-------|-----------|
| Opening | 1-1 | 1 | ~1 min 0s |
| Diffusion Language Models | 2-10 | 9 | ~6 min 45s |
| Attention Mechanisms | 11-20 | 10 | ~8 min 30s |
| Efficiency & Modularity | 21-31 | 11 | ~8 min 45s |
| Learning Dynamics | 32-42 | 11 | ~9 min 30s |
| Next-Gen Architectures | 43-49 | 7 | ~4 min 45s |
| Closing | 50-52 | 3 | ~2 min 15s |
| **Total** | **1-52** | **52** | **~41 min** |

---

### [SLIDE 1] Executive Summary: Architecture Assumptions Break
**Time:** ~1 min | **Section:** Opening

**SAY:**
> Good morning everyone! Today I'm excited to share work that fundamentally challenges four key assumptions we've been making about generative AI architectures. We've demonstrated that diffusion language models can actually match LLaMA3-8B quality, breaking the autoregressive dominance we've seen for years. Our sigmoid-gated attention heads solve the notorious attention sink problem that's been plaguing transformer reliability. Perhaps most practically, we're showing how to iterate on architectures using techniques like Grafting at under 2% of pretraining compute, and compress inference memory dramatically with methods like KVzip. These aren't incremental improvements—they're architectural paradigm shifts that I believe will reshape how we think about building generative AI systems.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Grafting: Efficient Architecture Exploration via Diffusion Transformer Editing" (Stanford, Liquid AI, Together AI, UC San Diego, Northwestern, Google DeepMind, Salesforce, 2025) [NeurIPS 2025 Oral]
- Paper: "KVzip: Query-Agnostic KV Cache Compression with Context Reconstruction" (Seoul National University, 2025) [NeurIPS 2025 Oral]
- Related papers: LLaMA3-8B baseline, diffusion language models, attention mechanisms
- Key insight: Multiple architectural assumptions can be simultaneously challenged with measurable improvements

**TRANSITION:** "Let me start by diving deep into why autoregressive generation might not be the only path forward..."

---

---

### [SLIDE 2] Agenda
**Time:** ~15s | **Section:** Diffusion Language Models

**SAY:**
> Today we're going to challenge some fundamental assumptions about how AI generates language and beyond. We'll explore five key themes that are reshaping generative AI architectures, starting with alternatives to autoregressive generation and moving toward completely new paradigms that could define the next generation of AI systems.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's dive into our first major challenge to the status quo..."

---

### [SLIDE 3] Challenging Autoregressive Dominance
**Time:** ~15s | **Section:** Diffusion Language Models

**SAY:**
> For the past few years, autoregressive models have dominated language AI—from GPT to LLaMA, they all generate text one token at a time, left to right. But what if this sequential approach isn't the only path to language intelligence?

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "This question leads us to our first theme: applying diffusion models to language generation..."

---

### [SLIDE 4] Theme 1: Diffusion for Language
**Time:** ~15s | **Section:** Diffusion Language Models

**SAY:**
> Instead of predicting the next token, what if we treated language generation as a denoising problem? Diffusion models let us exploit bidirectional context and iterative refinement, fundamentally reframing how machines understand and generate human language. The key insight is that we can mask and unmask tokens in any order, not just sequentially.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Denoising Diffusion Probabilistic Models (DDPM)" (Jonathan Ho, Ajay Jain, Pieter Abbeel, 2020) [NeurIPS 2020]
- Related papers: #10 DDPM, #11 DiT
- Key insight: Language generation can be reframed as bidirectional denoising rather than sequential prediction

**TRANSITION:** "Let's start with Flow Matching, which provides a cleaner mathematical foundation for this approach..."

---

### [SLIDE 5] Flow Matching: Continuous Generation
**Time:** ~1 min | **Section:** Diffusion Language Models

**SAY:**
> Flow Matching, introduced by Lipman and colleagues at ICLR 2023, elegantly simplifies diffusion training by eliminating the need for complex score matching. Instead of learning gradients of log probabilities, we directly regress vector fields, enabling straight-line paths in latent space that dramatically reduce sampling time. This simulation-free approach achieves competitive generation quality while cutting computational overhead, and it's already influencing next-generation architectures across modalities.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Flow Matching for Generative Modeling" (Yaron Lipman, Ricky T.Q. Chen, Heli Ben-Hamu, Maximilian Nickel, Matt Le, 2022) [ICLR 2023]
- Related papers: #12 Flow Matching
- Key insight: Direct vector field regression simplifies diffusion training and enables faster sampling

**TRANSITION:** "But how do we bridge the gap between autoregressive and diffusion approaches?..."

---

### [SLIDE 6] Diffusion Forcing: Unified Sequence Modeling
**Time:** ~1 min | **Section:** Diffusion Language Models

**SAY:**
> Diffusion Forcing, presented by Yilun Du's team at MIT this year, offers an elegant solution by unifying autoregressive and diffusion training in a single framework. Using variable horizon noise schedules, the same model can be trained with both next-token and full-sequence objectives simultaneously. This hybrid approach shows superior performance on algorithmic reasoning and planning tasks, while enabling flexible inference—you can switch between autoregressive and diffusion generation modes depending on your needs.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Diffusion Forcing: Next-token Prediction Meets Full-sequence Diffusion" (Yilun Du et al., 2024) [NeurIPS 2024]
- Related papers: #14 Diffusion Forcing
- Workshop/session: Featured Talk by Yilun Du
- Key insight: Unified training framework enables both AR and diffusion objectives in one model

**TRANSITION:** "Now let's see how these principles translate into a complete language model with LLaDA..."

---

### [SLIDE 7] LLaDA: Adapting Diffusion for Discrete Tokens
**Time:** ~1 min | **Section:** Diffusion Language Models

**SAY:**
> LLaDA demonstrates how to effectively apply masked diffusion to discrete language tokens. The forward process simply masks each token independently with probability t, while the reverse process uses a transformer to predict masked tokens from fully noisy to completely clean. Crucially, they maintain maximum likelihood training objectives comparable to standard language modeling, and enable instruction following by masking only response tokens during supervised fine-tuning—naturally enabling bidirectional conditioning that strictly causal models can't achieve.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "LLaDA: Large Language Diffusion with mAsking" (ML-GSAI Team, 2025) [arXiv 2025]
- Related papers: #3 LLaDA
- GitHub: https://github.com/ML-GSAI/LLaDA
- Key insight: Masked diffusion can effectively replace autoregressive generation while preserving instruction-following capabilities

**TRANSITION:** "The results are quite compelling and show this isn't just a theoretical exercise..."

---

### [SLIDE 8] LLaDA Results and Evolution
**Time:** ~1 min | **Section:** Diffusion Language Models

**SAY:**
> LLaDA matches LLaMA 3 8B performance across roughly 20 standard language modeling benchmarks, but more importantly, it surpasses GPT-4o on tasks like reversal poem completion thanks to its iterative refinement capabilities. The model demonstrates strong multi-turn dialogue performance and extends naturally to multimodality with LLaDA-V for vision-language tasks. They've also shown impressive scaling efficiency using diffusion mixture-of-experts with approximately 1 billion active parameters—proving that diffusion approaches can compete with autoregressive models at scale.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "LLaDA: Large Language Diffusion with mAsking" (ML-GSAI Team, 2025) [arXiv 2025]
- Related papers: #3 LLaDA
- Project Page: https://ml-gsai.github.io/LLaDA-demo/
- Key insight: Diffusion language models can match autoregressive performance while offering unique advantages for iterative refinement tasks

**TRANSITION:** "Of course, inference speed remains a challenge, but there are promising solutions emerging..."

---

### [SLIDE 9] Parallel Decoding: Draft-and-Verify for Diffusion LLMs
**Time:** ~1 min | **Section:** Diffusion Language Models

**SAY:**
> One of the main practical concerns with diffusion language models is inference latency due to the iterative denoising process. However, recent work shows we can apply draft-and-verification techniques to enable lossless parallel generation for diffusion LLMs. This novel verification mechanism provides mathematical correctness guarantees while significantly reducing inference latency without any quality loss—essentially parallelizing the iterative denoising process to make diffusion models practically competitive with autoregressive approaches.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content - specific paper details not provided in context
- Key insight: Draft-and-verify techniques can make diffusion LLM inference practically competitive with autoregressive models

**TRANSITION:** "Interestingly, these ideas aren't limited to language—they're transforming visual generation as well..."

---

### [SLIDE 10] Visual Autoregressive (VAR): Next-Scale Prediction
**Time:** ~1 min | **Section:** Diffusion Language Models

**SAY:**
> Visual Autoregressive modeling, presented by Yi Jiang and colleagues, brilliantly adapts autoregressive principles beyond sequential tokens by replacing next-token prediction with next-scale prediction for images. Instead of generating pixel by pixel, VAR generates images progressively from coarse to fine resolution in an autoregressive manner, achieving state-of-the-art ImageNet generation with 1.80 FID at 256×256 resolution. This demonstrates that autoregressive modeling principles can extend far beyond language when we rethink what constitutes the fundamental unit of prediction.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Visual Autoregressive Modeling (VAR): Scalable Image Generation via Next-Scale Prediction" (Yi Jiang et al., 2024) [NeurIPS 2024]
- Related papers: #8 VAR
- Workshop/session: Featured Talk by Yi Jiang
- Key insight: Autoregressive principles can be extended beyond sequential tokens to hierarchical scale prediction

**TRANSITION:** "These innovations in generation paradigms naturally lead us to examine how attention mechanisms themselves are being reimagined..."

---

### [SLIDE 11] Reinventing Attention Mechanics
**Time:** ~15s | **Section:** Attention Mechanisms

**SAY:**
> Moving from diffusion models to attention mechanisms, we're witnessing a remarkable reinvention of how transformers process information. While attention seemed like a solved problem just two years ago, 2025 has brought us innovations that fundamentally change how we think about scaling, efficiency, and even the theoretical foundations of what makes attention learnable.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me outline the three key themes driving this revolution..."

---

### [SLIDE 12] Theme 2: Attention Innovations
**Time:** ~15s | **Section:** Attention Mechanisms

**SAY:**
> This year's attention research follows three compelling directions: first, fixing fundamental transformer pathologies through minimal architectural changes; second, providing rigorous theoretical guarantees for linear attention's learnability; and third, discovering that sparsity patterns emerge naturally from data rather than being hardcoded into architectures. These insights are reshaping our understanding of what makes attention mechanisms truly effective.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Gated Attention for Large Language Models" (Qwen Team, Alibaba, 2025) [NeurIPS 2025 Best Paper Award]
- Paper: "Linear Attention: Learning in Polynomial Time" (2025) [NeurIPS 2025 Featured Talk]
- Key insight: Data-driven sparsity emergence vs. architectural constraints

**TRANSITION:** "Let's start with the foundation that makes all these innovations practical..."

---

### [SLIDE 13] FlashAttention: The IO-Aware Standard for Scaling
**Time:** ~1 min | **Section:** Attention Mechanisms

**SAY:**
> FlashAttention by Tri Dao and collaborators has become the invisible backbone of modern transformer training. By redesigning attention computation around GPU memory hierarchy rather than mathematical convenience, they achieved exact attention with constant memory complexity. The 2-4x speedup comes from minimizing expensive memory transfers, not approximations. This IO-aware approach is what makes training on million-token contexts feasible, and more importantly, it's what enables all the sophisticated attention variants we'll discuss next to actually run in practice.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness" (Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Re, 2022) [NeurIPS 2022]
- Citations: ~5,000+
- GitHub: https://github.com/Dao-AILab/flash-attention
- Key insight: Hardware-aware algorithm design beats mathematical optimization

**TRANSITION:** "Building on this efficiency foundation, researchers pushed context lengths to unprecedented scales..."

---

### [SLIDE 14] Ring Attention: Distributed Long Context
**Time:** ~1 min | **Section:** Attention Mechanisms

**SAY:**
> Ring Attention from Berkeley's Hao Liu, Matei Zaharia, and Pieter Abbeel breaks the single-device memory wall entirely. Using a ring communication pattern, they distribute attention computation across devices while maintaining exact results—no approximations. The elegance lies in how attention's mathematical structure naturally parallelizes across this ring topology. Teams are now routinely training on million-token contexts, something that seemed impossible just two years ago, opening entirely new application domains for transformer architectures.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Ring Attention with Blockwise Transformers for Near-Infinite Context" (Hao Liu, Matei Zaharia, Pieter Abbeel, 2023) [arXiv 2023]
- Citations: ~300+
- arXiv: 2310.01889
- Key insight: Mathematical structure enables perfect distributed scaling

**TRANSITION:** "But scaling context length revealed a subtle pathology that gated attention elegantly solves..."

---

### [SLIDE 15] Attention Sinks: Preserving Stability in Streaming
**Time:** ~1 min | **Section:** Attention Mechanisms

**SAY:**
> The attention sink phenomenon was a puzzling discovery—transformers consistently allocated disproportionate attention mass to early, often irrelevant tokens. This wasn't just inefficient; it created spurious positional anchoring that hurt long-context generalization. The Qwen team's breakthrough insight was that gated attention heads naturally suppress this behavior by learning near-zero gates, effectively solving the sink problem as an emergent property rather than requiring explicit architectural constraints.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Gated Attention for Large Language Models" (Qwen Team, Alibaba, 2025) [NeurIPS 2025 Best Paper Award]
- Key insight: Emergent solution to fundamental transformer pathology
- Related to attention sink literature and positional encoding issues

**TRANSITION:** "This discovery came from the surprisingly simple gated attention mechanism..."

---

### [SLIDE 16] Gated Attention: Minimal Change
**Time:** ~1 min | **Section:** Attention Mechanisms

**SAY:**
> Gated attention's beauty lies in its simplicity—just multiply attention outputs by a learned sigmoid gate. That's it. But this tiny change introduces crucial non-linearity into attention's otherwise low-rank behavior, enabling query-dependent sparsity that emerges naturally during training. The Qwen team demonstrated this works at scale, deploying it in production through their Qwen3-Next architecture. It's remarkable how such a minimal modification can address fundamental limitations of the attention mechanism.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Gated Attention for Large Language Models" (Qwen Team, Alibaba, 2025) [NeurIPS 2025 Best Paper Award]
- arXiv: 2505.06708
- GitHub: https://github.com/qiuzh20/gated_attention
- Key insight: Minimal change, maximal impact on attention expressivity

**TRANSITION:** "The experimental validation behind this approach is impressively rigorous..."

---

### [SLIDE 17] Gated Attention: Experimental Evidence
**Time:** ~1 min | **Section:** Attention Mechanisms

**SAY:**
> The Qwen team didn't just propose gated attention—they systematically compared 30 different attention variants under identical training conditions. Training both 15B MoE and 1.7B dense models on 3.5 trillion tokens, they demonstrated that gated attention enables larger learning rates without training collapse and extrapolates to million-token contexts reliably. This level of experimental rigor explains why the committee expects widespread adoption—the evidence is simply overwhelming.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Gated Attention for Large Language Models" (Qwen Team, Alibaba, 2025) [NeurIPS 2025 Best Paper Award]
- Scale: 15B MoE, 1.7B dense models on 3.5T tokens
- Comparison: 30 attention variants under controlled conditions
- Key insight: Experimental rigor drives adoption confidence

**TRANSITION:** "While gated attention fixes practical issues, parallel theoretical work explains why linear attention can compete at all..."

---

### [SLIDE 18] Linear Attention: Learnability Guarantee
**Time:** ~1 min | **Section:** Attention Mechanisms

**SAY:**
> This year's featured theoretical talk proved something remarkable—linear attention is provably learnable in polynomial time, while softmax attention faces computational hardness under cryptographic assumptions. The construction requires d-squared heads for guaranteed convergence, and experiments confirm that increasing heads makes the loss landscape approximately convex. This finally explains why state space models and RNN variants have remained competitive—they're operating in a fundamentally more favorable optimization landscape.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Linear Attention: Learning in Polynomial Time" (2025) [NeurIPS 2025 Featured Talk]
- Referenced in Breiman Lecture
- Key insight: Theoretical foundation explains SSM/RNN competitiveness
- Complexity: Polynomial vs. cryptographically hard for softmax

**TRANSITION:** "Building on these theoretical insights, new linear attention variants are emerging..."

---

### [SLIDE 19] ZeroS: Zero-Sum Linear Attention Innovation
**Time:** ~1 min | **Section:** Attention Mechanisms

**SAY:**
> ZeroS introduces an elegant mathematical reformulation—applying a zero-sum constraint to attention weights eliminates softmax normalization entirely while maintaining transformer-level performance. The constraint Z equals QK-transpose minus lambda I creates linear complexity attention that preserves essential attention properties. What's particularly clever is their novel backward pass derivation that makes this practically trainable, proving that mathematical elegance and computational efficiency can coexist.

**CONTEXT** (not spoken -- for presenter reference):
- Related to linear attention polynomial learnability work
- Paper: Connected to theoretical linear attention research
- Key insight: Mathematical reformulation enables efficiency without performance loss

**TRANSITION:** "Finally, the field is moving beyond pure mechanisms toward intelligent combinations..."

---

### [SLIDE 20] Hybrid Attention: Beyond Pure Mechanisms
**Time:** ~1 min | **Section:** Attention Mechanisms

**SAY:**
> The cutting edge isn't choosing between attention mechanisms—it's intelligently combining them. Hybrid approaches use learned routing to dynamically select between softmax and linear attention per layer, integrate RoPE with ALiBi for better length extrapolation, and even switch mechanisms based on sequence characteristics. This represents a maturation of the field, moving from "one size fits all" to adaptive architectures that leverage the strengths of each approach where it's most effective.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content combining multiple attention innovations
- Related to RoPE, ALiBi, and dynamic routing research
- Key insight: Field maturation toward adaptive, hybrid approaches

**TRANSITION:** "These attention innovations enable new possibilities, but practical deployment requires thinking carefully about efficiency and modularity..."

---

### [SLIDE 21] Engineering Efficiency and Modularity
**Time:** ~15s | **Section:** Efficiency & Modularity

**SAY:**
> Now let's shift gears from attention mechanisms to the practical engineering challenges that matter in production. While novel attention designs are fascinating, the real bottlenecks often lie in deployment efficiency and architectural modularity.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Transition slide introducing efficiency focus
- Sets up themes around modular design and deployment optimization

**TRANSITION:** "Let me show you three specific themes that are driving efficiency research forward..."

---

### [SLIDE 22] Theme 3: Architecture Editing & Efficiency
**Time:** ~15s | **Section:** Efficiency & Modularity

**SAY:**
> Here's a fascinating shift in how we think about architecture design. Instead of expensive pretraining loops that cost millions, we're seeing operator-level editing methods that can swap components using just 2% of original compute. This modularity approach lets us target specific deployment bottlenecks like cache compression while quantifying properties like attention locality to justify simpler sequence mixers.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Grafting: Efficient Architecture Exploration via Diffusion Transformer Editing" (Stanford, Liquid AI, Together AI, UC San Diego, Northwestern, Google DeepMind, Salesforce, 2025) [NeurIPS 2025 Oral]
- Paper: "KVzip: Query-Agnostic KV Cache Compression with Context Reconstruction" (Seoul National University, 2025) [NeurIPS 2025 Oral]
- Key insight: Architecture exploration becomes modular and efficient rather than requiring full retraining

**TRANSITION:** "A key enabler of this efficiency is the Mixture of Experts paradigm..."

---

### [SLIDE 23] Theme 5: Mixture of Experts
**Time:** ~15s | **Section:** Efficiency & Modularity

**SAY:**
> Mixture of Experts represents one of our most promising paths to efficient scaling. The key insight is moving beyond just having multiple experts to actually strengthening their specialization and routing quality. What's particularly exciting is the convergence we're seeing with diffusion models, where MoE can reduce active parameters dramatically without performance loss.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Mixture of Experts" (Shazeer et al. GShard 2017, Fedus et al. Switch Transformer 2021) [ICLR 2017, JMLR 2022]
- Related papers: Switch Transformer with 4,000+ citations
- Key insight: Expert specialization and load balancing are critical for MoE success

**TRANSITION:** "Let me dive deeper into how MoE achieves this efficient scaling..."

---

### [SLIDE 24] Mixture of Experts: Efficient Scaling
**Time:** ~1 min | **Section:** Efficiency & Modularity

**SAY:**
> The fundamental breakthrough of MoE is achieving what seems impossible: scaling model parameters while keeping inference compute constant. Through sparse expert routing, we activate only a small subset of parameters per token, giving us sub-linear scaling costs. What's remarkable is that expert specialization emerges naturally during training without explicit guidance. This enables trillion-parameter models that actually meet practical serving constraints, and when combined with diffusion in approaches like LLaDA-MoE, we get even more dramatic efficiency gains.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Mixture of Experts" (Shazeer et al. 2017, Fedus et al. 2022) [ICLR 2017, JMLR 2022]
- Related: Switch Transformer foundational work
- Key insight: Sparse activation enables massive scaling with bounded compute

**TRANSITION:** "But achieving true expert specialization isn't automatic..."

---

### [SLIDE 25] Better MoE via Expert Specialization
**Time:** ~1 min | **Section:** Efficiency & Modularity

**SAY:**
> The challenge with many MoE implementations is that you end up with redundant experts that behave similarly rather than truly specialized ones. The key is optimizing routing to improve quality while maintaining bounded per-token compute, and carefully managing load balancing to avoid hotspot experts that create bottlenecks. Through strategic data selection and routing signals, we can encourage experts to develop distinct competencies that actually complement each other rather than just dividing the workload arbitrarily.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Mixture of Experts" (Shazeer et al. 2017, Fedus et al. 2022) [ICLR 2017, JMLR 2022]
- Focus on routing optimization and load balancing
- Key insight: Expert specialization requires careful design of routing and training signals

**TRANSITION:** "A particularly promising direction combines MoE with diffusion models..."

---

### [SLIDE 26] Diffusion-MoE: High Sparsity, High Performance
**Time:** ~1 min | **Section:** Efficiency & Modularity

**SAY:**
> This slide shows something quite remarkable: a diffusion MoE model with roughly 1 billion active parameters that outperforms an 8 billion parameter dense model. This demonstrates the convergence of diffusion generation with sparse expert computation, opening up a fascinating scaling path where we can do parallel denoising with conditional expert activation. It's a perfect example of how architectural innovations can compound to give us the best of both worlds.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Diffusion Models Beat GANs on Image Synthesis" (Dhariwal, Nichol, OpenAI 2021) [NeurIPS 2021]
- Paper: "Scalable Diffusion Models with Transformers (DiT)" (Peebles, Xie 2023) [ICCV 2023]
- Key insight: Diffusion and MoE architectures can be combined for superior efficiency

**TRANSITION:** "Now let me show you a completely different approach to architecture efficiency through a method called grafting..."

---

### [SLIDE 27] Grafting: Two-Stage Editing Method
**Time:** ~1 min | **Section:** Efficiency & Modularity

**SAY:**
> Grafting represents a fundamentally different approach to architecture exploration. Instead of training from scratch, it uses a two-stage process: first, initialize a new operator via activation distillation to match the original operator's outputs, then run lightweight end-to-end finetuning to fix any error propagation. The results are striking: architecture exploration using under 2% of pretraining compute and under 10% of the original training data. This enables rapid iteration cycles for operator swaps without the massive computational overhead we're used to.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Grafting: Efficient Architecture Exploration via Diffusion Transformer Editing" (Stanford, Liquid AI, Together AI, UC San Diego, Northwestern, Google DeepMind, Salesforce 2025) [NeurIPS 2025 Oral]
- GitHub: https://github.com/keshik6/grafting
- Key insight: Two-stage distillation + finetuning enables efficient architecture search

**TRANSITION:** "Grafting led to some interesting discoveries about attention patterns..."

---

### [SLIDE 28] Grafting Finding: DiT Attention Locality
**Time:** ~1 min | **Section:** Efficiency & Modularity

**SAY:**
> One of the key insights from the grafting work is quantifying that diffusion transformer attention is largely local in image generation tasks. This finding motivates replacing expensive global attention with local sequence mixers for speed improvements, and enables modular head replacement rather than redesigning entire blocks. Interestingly, this aligns with broader research on sparse attention emergence, showing that locality patterns depend heavily on the training data and task structure.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Scalable Diffusion Models with Transformers (DiT)" (Peebles, Xie 2023) [ICCV 2023]
- Primary testbed for grafting experiments
- Key insight: Attention locality in diffusion models justifies simpler sequence mixers

**TRANSITION:** "These insights translate into concrete performance improvements..."

---

### [SLIDE 29] Grafting Results: Speed–Quality Tradeoffs
**Time:** ~1 min | **Section:** Efficiency & Modularity

**SAY:**
> The practical results from grafting are impressive: replacing multi-head attention with local gated convolutions in PixArt-Sigma gives a 1.43x speedup while maintaining quality with under 2% GenEval score drop. Even more dramatically, they achieved a 2x depth reduction in DiT-XL/2 with an FID of just 2.77. The team has released 22 grafted ImageNet generation models, making these comparisons fully reproducible for the community.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Grafting: Efficient Architecture Exploration via Diffusion Transformer Editing" (Stanford, Liquid AI, Together AI, UC San Diego, Northwestern, Google DeepMind, Salesforce 2025) [NeurIPS 2025 Oral]
- PixArt-Sigma: https://github.com/PixArt-alpha/PixArt-sigma
- Key insight: Significant speedups with minimal quality loss through targeted operator replacement

**TRANSITION:** "Another angle on efficiency comes from addressing memory bottlenecks through cache compression..."

---

### [SLIDE 30] KVzip: Lossless Compression Criterion
**Time:** ~1 min | **Section:** Efficiency & Modularity

**SAY:**
> KVzip tackles the growing problem of KV cache memory consumption with an elegant approach. They define losslessness as exact context reconstructability from the compressed cache, then pre-fill the model to build the KV cache and teacher-force reconstruct the original context. By recording maximum attention scores per KV pair, they estimate global importance and evict low-importance pairs while preserving reconstructability. The compression is query-agnostic, so you compress once and reuse across many queries.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "KVzip: Query-Agnostic KV Cache Compression with Context Reconstruction" (Seoul National University 2025) [NeurIPS 2025 Oral]
- GitHub: https://github.com/snu-mllab/KVzip
- Project Page: https://janghyun1230.github.io/kvzip/
- Key insight: Lossless criterion based on reconstructability enables effective cache compression

**TRANSITION:** "These theoretical insights translate into substantial deployment benefits..."

---

### [SLIDE 31] KVzip: Practical Deployment Gains
**Time:** ~1 min | **Section:** Efficiency & Modularity

**SAY:**
> The deployment impact of KVzip is substantial: 3-4x reduction in KV memory footprint and roughly 2x speedup in inference latency due to smaller cache operations. They maintain quality with negligible loss across multiple model families, validating up to 170K context length on LLaMA3.1-8B and Qwen2.5-14B. This is particularly valuable for multi-user deployments where memory efficiency directly impacts serving costs and user experience.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "KVzip: Query-Agnostic KV Cache Compression with Context Reconstruction" (Seoul National University 2025) [NeurIPS 2025 Oral]
- LLaMA3.1-8B: https://github.com/meta-llama/llama3
- Qwen2.5-14B: https://github.com/QwenLM/Qwen2.5
- Key insight: Practical deployment benefits include memory reduction and latency improvements

**TRANSITION:** "These efficiency advances set the stage for understanding how architectures actually learn, which brings us to our next section on learning dynamics..."

---

### [SLIDE 32] Uncovering Emergent Dynamics
**Time:** ~15s | **Section:** Learning Dynamics

**SAY:**
> Moving from efficiency questions to something equally fascinating—how do these models actually learn? We're discovering that GenAI architectures exhibit unexpected emergent behaviors during training that fundamentally change how we think about optimization and generalization.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with one of the most surprising findings about diffusion models..."

---

### [SLIDE 33] Diffusion Training Dynamics: Implicit Regularization
**Time:** ~1 min | **Section:** Learning Dynamics

**SAY:**
> Here's something remarkable we've learned about diffusion models—they don't memorize training data not because we explicitly prevent it, but because the noise schedule itself acts as a powerful implicit regularizer. The stochastic denoising process creates geometric constraints that are actually stronger than traditional techniques like dropout or weight decay. This explains why diffusion models generalize so well even when trained on massive datasets—the noise injection isn't just part of the generation process, it's fundamentally reshaping the optimization landscape.

**CONTEXT** (not spoken -- for presenter reference):
- Related sessions: "Why Diffusion Models Don't Memorize: The Role of Implicit Dynamical Regularization in Training"
- Related sessions: "Large Language Diffusion Models"
- Key insight: Noise schedule provides implicit regularization stronger than explicit methods

**TRANSITION:** "This connects to a broader theme about scaling that's reshaping the field..."

---

### [SLIDE 34] Theme 4: Scaling and Depth
**Time:** ~15s | **Section:** Learning Dynamics

**SAY:**
> We're now seeing that depth scaling benefits—long established in language and vision—extend far beyond these domains, but only when we understand the underlying learning dynamics well enough to prevent training pathologies like rank collapse.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "A perfect example of this is the new Muon optimizer..."

---

### [SLIDE 35] Muon Optimizer: Orthogonal Updates
**Time:** ~1 min | **Section:** Learning Dynamics

**SAY:**
> Muon represents a fundamental rethinking of optimization for large-scale training. By maintaining orthogonality in parameter updates, it prevents gradient interference across dimensions—something that becomes critical as models scale. The results from Kwangjun Ahn's team at NeurIPS 2025 show consistent gains across both language modeling and vision tasks, with the geometric constraints actually enabling more aggressive learning rates while maintaining stability. This isn't just a minor optimization trick—it's revealing how the geometry of parameter space fundamentally affects learning dynamics.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Muon: Orthonormal Updates for Large-Scale Training" (Kwangjun Ahn et al., 2025) [NeurIPS 2025]
- Featured Talk at NeurIPS 2025
- Key insight: Orthogonal updates prevent gradient interference and enable stable scaling

**TRANSITION:** "But to really understand why optimizers like Muon work, we need to demystify what depth actually does..."

---

### [SLIDE 36] Demystifying Depth: Learning Principles
**Time:** ~1 min | **Section:** Learning Dynamics

**SAY:**
> We're finally developing theoretical frameworks that explain why deeper networks don't just perform better—they learn fundamentally differently. The dynamics shift qualitatively as depth increases, with different layers specializing in feature reuse patterns that emerge at different training stages. This understanding is crucial because it informs the architectural trade-offs between depth, width, and normalization strategies. We're moving beyond empirical "deeper is better" to principled design based on optimization dynamics.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Depth changes learning dynamics qualitatively, not just quantitatively

**TRANSITION:** "Just how far can we push this depth scaling? The results are stunning..."

---

### [SLIDE 37] Extreme Depth: Emergent Capabilities at 1k+ Layers
**Time:** ~1 min | **Section:** Learning Dynamics

**SAY:**
> When researchers scaled reinforcement learning networks from the typical 2-5 layers to over 1000 layers, they achieved 2 to 50x improvements in self-supervised goal-reaching tasks. This suggests depth scaling might be a universal performance principle, not just something that works for language and vision. We're talking about networks deeper than anything we thought was trainable just a few years ago, and they're not just working—they're dramatically outperforming shallow alternatives.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Metric: 2-50x improvements with 1000+ layer networks in RL
- Key insight: Depth scaling may be universal across domains

**TRANSITION:** "But extreme depth comes with its own pathologies we need to understand..."

---

### [SLIDE 38] Training Dynamics: Condensation → Rank Collapse
**Time:** ~1 min | **Section:** Learning Dynamics

**SAY:**
> We've identified a critical two-phase pattern in deep network training: first a condensation phase where weights rapidly organize into structured patterns, followed by a dangerous rank collapse phase that can destroy model capacity. By monitoring singular value spectra during training, we can detect these transitions early and prevent pathological convergence. This kind of real-time diagnostic is becoming essential for stable training at scale—we can't just hope our learning rate schedule will save us.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Two-phase training dynamics with measurable transitions between phases

**TRANSITION:** "These dynamics insights are also revealing how attention patterns emerge..."

---

### [SLIDE 39] Sparse Attention Emergence Drivers
**Time:** ~1 min | **Section:** Learning Dynamics

**SAY:**
> Here's a paradigm shift: instead of hand-engineering sparse attention patterns, we're learning that data distribution shapes sparsity naturally during training. William Peebles' DiT work showed that repetition in training data actually improves sparse attention acquisition, and this connects beautifully with locality findings from diffusion transformers. We should be designing sparse architectures based on dataset statistics, not fixed heuristics—the data itself tells us where attention should focus.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Scalable Diffusion Models with Transformers (DiT)" (William Peebles, Saining Xie, 2022) [ICCV 2023]
- ~2,500+ citations
- Key insight: Data distribution naturally shapes learned sparsity patterns

**TRANSITION:** "This localization principle extends beyond attention to knowledge storage itself..."

---

### [SLIDE 40] Knowledge Localization in Transformers
**Time:** ~1 min | **Section:** Learning Dynamics

**SAY:**
> Diffusion transformers are revealing that knowledge isn't uniformly distributed—it's spatially localized in predictable patterns. This has immediate practical implications for knowledge editing, where we can now make precise targeted updates without catastrophic forgetting. Instead of treating transformers as black boxes, we're developing maps of where different types of knowledge live in the parameter space.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Spatial localization of knowledge enables precise editing

**TRANSITION:** "This localization connects to some fascinating work on memory organization..."

---

### [SLIDE 41] Memory Mosaics: Associative Learning Dynamics
**Time:** ~1 min | **Section:** Learning Dynamics

**SAY:**
> Leon Gatys' team made a striking discovery with their Memory Mosaics work at NeurIPS 2025—simple associative memory models can rapidly adapt to new patterns without catastrophic forgetting, organizing into mosaic-like structures naturally. This isn't just academically interesting; it provides a theoretical foundation for understanding transformer in-context learning and few-shot capabilities. The "quick learning" phenomenon they identified might explain how large language models can adapt so rapidly to new tasks.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Memory Mosaics" (Leon Gatys et al., 2025) [NeurIPS 2025]
- Related session: "Memory Mosaics at scale" (Speakers: Ali and Valentin, Jianyu, Trinity)
- Key insight: Mosaic memory organization emerges naturally during associative learning

**TRANSITION:** "Even something as seemingly basic as positional encoding turns out to have hidden dynamics..."

---

### [SLIDE 42] Positional Encoding: Hidden Architecture Component
**Time:** ~1 min | **Section:** Learning Dynamics

**SAY:**
> Here's something that should make us question our architectural assumptions—positional encoding design critically impacts in-context learning in ways we're just beginning to understand. Ablation studies show that the choice between RoPE, ALiBi, or absolute encodings doesn't just affect performance; it fundamentally changes how models reason about sequences. We're discovering that what seemed like an implementation detail is actually a core architectural decision that shapes learning dynamics from the ground up.

**CONTEXT** (not spoken -- for presenter reference):
- Related session: "The PokéAgent Challenge: Competitive and Long-Context Learning at Scale" (Speaker: Aaron Traylor)
- Key insight: Positional encoding choice fundamentally affects reasoning capabilities

**TRANSITION:** "These learning dynamics insights are now informing entirely new architectural paradigms, which brings us to our final section on next-generation architectures..."

---

### [SLIDE 43] Beyond the Transformer Standard
**Time:** ~15s | **Section:** Next-Gen Architectures

**SAY:**
> Now let's shift gears from understanding how current models learn to exploring what comes next. While transformers have dominated the landscape for nearly seven years, we're starting to see fundamental challenges that suggest it's time to think beyond this architecture.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The first major rethinking comes from a fascinating new perspective on what deep learning actually is..."

---

### [SLIDE 44] Theme 6: Nested Learning Paradigm
**Time:** ~15s | **Section:** Next-Gen Architectures

**SAY:**
> What if everything we think we know about transformer depth is wrong? This paradigm proposes that we should recast deep learning as nested optimization problems, arguing that those many layers might just be linear transformations operating at different update frequencies.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me break down the specific claims this paradigm makes..."

---

### [SLIDE 45] Nested Learning: Key Claims
**Time:** ~1 min | **Section:** Next-Gen Architectures

**SAY:**
> The core insight here is radical: instead of thinking about layers processing information sequentially, we model learning as a hierarchy of parallel optimization problems with context flowing between them. This explains in-context learning not as some emergent property, but as explicit compression and updating of internal context flows. Most provocatively, it suggests that what we call transformer "depth" is really just linear layers updating on different schedules - which would explain why we often see diminishing returns from simply adding more layers.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "This theoretical framework has led to some concrete architectural innovations, starting with something called Hope..."

---

### [SLIDE 46] Hope Architecture: Self-Modifying Memory
**Time:** ~1 min | **Section:** Next-Gen Architectures

**SAY:**
> Hope takes this nested learning idea and runs with it, creating recurrent modules that literally modify their own weights using internal objectives. The key innovation is what they call a Continuum Memory System - different modules update at different rates and timescales, mimicking how human memory works with short-term and long-term components. Early results show this self-referential approach significantly improves performance on recall-intensive tasks and commonsense reasoning, suggesting we might be onto something fundamental about how memory should work in neural networks.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "But architectural innovation isn't just happening in the learning mechanisms - we're also rethinking tokenization itself..."

---

### [SLIDE 47] Vision Tokenization: Beyond Text Paradigms
**Time:** ~1 min | **Section:** Next-Gen Architectures

**SAY:**
> Here's a problem that seems obvious in hindsight: we've been forcing vision through text tokenization schemes like BPE, when images have completely different statistical properties than language. New approaches enable end-to-end tokenizer learning during vision-language pretraining, developing vision-specific tokenization through learned clustering of patch embeddings. When you jointly optimize visual and text tokenizers together, you get much better multimodal alignment - the representations actually learn to speak to each other rather than being forced through a text-centric bottleneck.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "This tokenization rethinking goes even further - some researchers are questioning whether we need fixed tokens at all..."

---

### [SLIDE 48] Tokenizer-Free and Multi-Token Attention
**Time:** ~1 min | **Section:** Next-Gen Architectures

**SAY:**
> Imagine if your model could learn hierarchical tokens on-demand during inference through dynamic chunking, only generating complex multimodal representations when the task actually needs them. Multi-token attention, as described in recent work, convolves windows before doing attention comparisons - essentially matching phrases rather than isolated tokens. This is showing real promise for long-document QA, where understanding context spans is crucial, and it's much more energy-efficient since you're not always operating at maximum token resolution.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: Multi-token attention referenced with arXiv link 2407.21530
- General thematic content

**TRANSITION:** "These innovations are all pointing toward a common theme..."

---

### [SLIDE 49] Additional Innovations: Tokens to Edge
**Time:** ~15s | **Section:** Next-Gen Architectures

**SAY:**
> The thread connecting all these innovations is flexibility - moving from fixed tokenization to dynamic chunking, from isolated tokens to phrase-level attention, and from monolithic models to systems that can grow and deploy efficiently at the edge. We're seeing the beginning of a post-transformer era.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "These architectural advances bring us to some important concluding thoughts about where this field is headed..."

---

### [SLIDE 50] Summary & Future Directions
**Time:** ~15s | **Section:** Closing

**SAY:**
> As we wrap up today's journey through the evolving landscape of GenAI architectures, it's clear that we're at an inflection point where theoretical advances are rapidly translating into practical deployment strategies. The convergence of post-autoregressive methods, modular attention mechanisms, and efficient exploration techniques is reshaping how we think about building and scaling generative systems.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Transitioning from technical deep-dive to actionable insights
- Setting up synthesis of key findings

**TRANSITION:** "Let me distill the most actionable insights from today's research..."

---

### [SLIDE 51] Key Takeaways: What Changed
**Time:** ~1 min | **Section:** Closing

**SAY:**
> Four concrete shifts should change how you approach GenAI architecture decisions starting tomorrow. First, diffusion models have finally achieved competitive performance with LLaMA3-8B baselines, making post-autoregressive alternatives a legitimate choice rather than just an academic curiosity. Second, the Qwen team's gated attention mechanism—which just won the NeurIPS Best Paper Award—offers a low-risk architectural patch that solves attention sink problems while improving training stability. Third, Stanford's grafting technique lets you explore radical operator swaps using less than 2% of typical training compute and under 10% of the data, fundamentally changing the economics of architecture search.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Gated Attention for Large Language Models" (Qwen Team, Alibaba, 2025) [NeurIPS 2025 Best Paper Award]
- Paper: "Grafting: Efficient Architecture Exploration via Diffusion Transformer Editing" (Stanford, Liquid AI, et al., 2025) [NeurIPS 2025 Oral]
- Related papers: KVzip for memory compression
- Key insight: Moving from theoretical possibilities to deployment-ready solutions

**TRANSITION:** "These immediate opportunities point toward a more fundamental shift in how we'll structure GenAI systems..."

---

### [SLIDE 52] Future Directions: Modular GenAI Stack
**Time:** ~1 min | **Section:** Closing

**SAY:**
> The future I see emerging is a truly modular GenAI stack where components can be swapped and optimized independently. Imagine combining diffusion generation with mixture-of-experts routing for massive parallelism gains, or standardizing editable operators through grafting-style distillation so architecture iteration becomes as routine as hyperparameter tuning. We're moving toward attention as a pluggable module that can mix gated, sparse, and local mechanisms based on your specific workload, supported by inference stacks that use reconstruction-based compression to handle long contexts efficiently.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Gated Attention for Large Language Models" (Qwen Team, Alibaba, 2025) [NeurIPS 2025 Best Paper Award]
- Paper: "Grafting: Efficient Architecture Exploration via Diffusion Transformer Editing" (Stanford, Liquid AI, et al., 2025) [NeurIPS 2025 Oral]
- Key insight: Evolution toward composable, swappable architectural components
- Vision: Standardized interfaces enabling rapid experimentation

**TRANSITION:** "This modular vision represents more than just technical progress—it's about democratizing architectural innovation and making advanced GenAI capabilities accessible across the research community."
