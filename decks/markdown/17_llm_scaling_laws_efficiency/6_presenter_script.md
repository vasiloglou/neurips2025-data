# Presenter Script: Llm Scaling Laws Efficiency at NeurIPS 2025

<!--
GENERATED: 2026-02-07T09:46:31.867938
TOPIC: 17_llm_scaling_laws_efficiency
GENERATOR: generate_presenter_script.py (Pass 6)
SOURCE_SLIDES: 5_draft_slides_with_images.md
TOTAL_SLIDES: 69
TOTAL_TIME: ~56 min
-->

## Timing Summary

| Section | Slides | Count | Est. Time |
|---------|--------|-------|-----------|
| Opening | 1-4 | 4 | ~2 min 30s |
| Advanced Scaling Laws | 5-12 | 8 | ~6 min 30s |
| Inference & Reasoning | 13-26 | 14 | ~12 min 30s |
| Architecture | 27-34 | 8 | ~6 min 30s |
| Sparsity & Pruning | 35-44 | 10 | ~8 min 30s |
| Emergence | 45-52 | 8 | ~6 min 30s |
| Systems & Industry | 53-60 | 8 | ~6 min 30s |
| Strategy Guidelines | 61-66 | 6 | ~4 min 30s |
| Closing | 67-69 | 3 | ~2 min 15s |
| **Total** | **1-69** | **69** | **~56 min** |

---

### [SLIDE 1] Executive Summary: The Shift to Multi-Dimensional Scaling
**Time:** ~15s | **Section:** Opening

**SAY:**
> Welcome to what I believe represents a fundamental turning point in how we think about scaling large language models. The era of simply throwing more parameters at the problem is giving way to sophisticated multi-dimensional optimization across inference, data efficiency, and architectural innovation. The Farseer scaling law we'll explore today demonstrates this shift dramatically—achieving 433% lower extrapolation error compared to the foundational Chinchilla approach that has guided our field for the past three years.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Predictable Scale (Farseer): A Refined Scaling Law for LLMs" (NeurIPS 2025 authors, 2025) [NeurIPS 2025]
- Related papers: #1 Chinchilla (Hoffmann et al., 2022)
- Key insight: Multi-dimensional scaling outperforms traditional parameter-centric approaches by over 4x

**TRANSITION:** "Let me walk you through today's journey across these breakthrough domains..."

---

### [SLIDE 2] Agenda
**Time:** ~15s | **Section:** Opening

**SAY:**
> Today we're covering seven interconnected frontiers that are reshaping LLM efficiency. From refined pre-training laws to the explosive growth in test-time reasoning, we'll see how sparsity, architecture, and deployment optimization are converging into practical scaling strategies that you can apply immediately.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content covering seven research areas
- Focuses on practical applications and immediate implementation

**TRANSITION:** "But before we dive deep, let's establish the quantitative benchmarks that define success in 2025..."

---

### [SLIDE 3] Key Metrics & Breakthroughs (NeurIPS 2025)
**Time:** ~1 min | **Section:** Opening

**SAY:**
> These aren't incremental improvements—they're paradigm shifts with measurable impact. Farseer's 433% improvement in prediction accuracy over Chinchilla represents three years of refined understanding about optimal compute allocation. Meanwhile, Rollout Roulette demonstrates that we can achieve OpenAI's o1-level reasoning performance with just 32 rollouts instead of hundreds, and our sparsity techniques like Tyr-the-Pruner are maintaining 97% of model performance while cutting parameters in half. Perhaps most striking is CDPruner's achievement in vision-language models—a 95% reduction in computational load while retaining 94% accuracy.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Predictable Scale (Farseer): A Refined Scaling Law for LLMs" (NeurIPS 2025 authors, 2025) [NeurIPS 2025]
- Related papers: #1 Chinchilla (Hoffmann et al., 2022), multiple sparsity and efficiency papers
- Key insight: Order-of-magnitude improvements across multiple efficiency dimensions simultaneously

**TRANSITION:** "These breakthroughs share a common thread—the recognition that inference-time scaling may be more important than pre-training scale..."

---

### [SLIDE 4] The New Frontier: Inference-Time Scaling
**Time:** ~1 min | **Section:** Opening

**SAY:**
> We're witnessing the emergence of what I call "System 2 reasoning" in language models—the ability to dynamically allocate computational resources based on problem difficulty, just like human cognition. The work on test-time compute scaling shows that models can literally "think longer" for harder problems, and counterintuitively, probabilistic Monte Carlo sampling methods are outperforming traditional deterministic search approaches. This budget forcing mechanism gives us unprecedented control over the accuracy-efficiency trade-off at inference time, opening up entirely new deployment strategies.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Towards Thinking-Optimal Scaling of Test-Time Compute" (NeurIPS 2025 authors, 2025) [NeurIPS 2025]
- Related papers: #4 Rollout Roulette (NeurIPS 2025), test-time compute literature
- Workshop: Featured in Efficient Reasoning Workshop
- Key insight: Dynamic inference allocation may provide better scaling than static pre-training expansion

**TRANSITION:** "Now let's examine how we can refine the fundamental laws that govern pre-training efficiency..."

---

### [SLIDE 5] Refining Pre-Training Laws
**Time:** ~15s | **Section:** Advanced Scaling Laws

**SAY:**
> Now we turn to the heart of our discussion - how the field has moved beyond the foundational Chinchilla work to develop dramatically more accurate scaling predictions. The story here is one of refinement and precision, where we've kept the core insights while building far more reliable tools for practitioners.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me walk you through the key advances we'll cover..."

---

### [SLIDE 6] Part 1: Advanced Scaling Laws
**Time:** ~15s | **Section:** Advanced Scaling Laws

**SAY:**
> Our journey through advanced scaling laws covers four major breakthroughs: first, the Farseer methodology that achieves over 400% better extrapolation than Chinchilla; second, refined understanding of data versus parameter trade-offs; and finally, entirely novel scaling laws for compression and specialized skills that extend far beyond traditional loss prediction.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Training Compute-Optimal Large Language Models" (Jordan Hoffmann et al., 2022) [NeurIPS 2022]
- Paper: "Predictable Scale (Farseer): A Refined Scaling Law for LLMs" (NeurIPS 2025 authors, 2025) [NeurIPS 2025]
- Key insight: Evolution from simple power laws to sophisticated surface modeling

**TRANSITION:** "Let's start by examining what happened when researchers put Chinchilla under the microscope..."

---

### [SLIDE 7] Chinchilla: Reconfirmed but Refined
**Time:** ~1 min | **Section:** Advanced Scaling Laws

**SAY:**
> The remarkable finding from recent work is that Chinchilla's core compute-optimal prescription actually holds up remarkably well under scrutiny - it remains robust across various perturbations and interpretations. However, the original formulation lacked the precision needed for reliable extrapolation to unseen scales. The field has now shifted from those simple power laws that made Chinchilla famous to what researchers call "surface-loss construction" - a fundamentally more sophisticated approach that dramatically reduces extrapolation errors while preserving the durable insights that made Chinchilla such a practical blueprint.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Training Compute-Optimal Large Language Models" (Jordan Hoffmann et al., 2022) [NeurIPS 2022]
- Paper: "Predictable Scale (Farseer): A Refined Scaling Law for LLMs" (NeurIPS 2025 authors, 2025) [NeurIPS 2025]
- Key insight: Chinchilla's guidance withstands perturbations but needed precision improvements for extrapolation

**TRANSITION:** "This precision challenge led to the development of Farseer, which represents the new state-of-the-art..."

---

### [SLIDE 8] Farseer: The New SOTA Scaling Law
**Time:** ~1 min | **Section:** Advanced Scaling Laws

**SAY:**
> Farseer represents a quantum leap in scaling law accuracy by constructing a complete model loss surface L(N,D) rather than relying on simple power relationships. The validation is stunning - researchers tested this on nearly 1,000 different LLMs consuming 3 million H100 GPU hours, and achieved 433% lower extrapolation error compared to Chinchilla. What makes this practically transformative is that Farseer allows precise compute allocation predictions for completely unseen scales, giving practitioners unprecedented confidence when planning massive training runs.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Predictable Scale (Farseer): A Refined Scaling Law for LLMs" (NeurIPS 2025 authors, 2025) [NeurIPS 2025]
- Paper: "Training Compute-Optimal Large Language Models" (Jordan Hoffmann et al., 2022) [NeurIPS 2022]
- Key insight: Surface modeling yields 433% better extrapolation than power laws

**TRANSITION:** "With better scaling laws in hand, researchers also discovered we'd been thinking about the data-parameter relationship all wrong..."

---

### [SLIDE 9] Data vs. Parameter Scaling Trade-offs
**Time:** ~1 min | **Section:** Advanced Scaling Laws

**SAY:**
> The data versus parameter scaling story reveals a fundamental upgrade in how we think about training. The new wisdom is to scale data equally with model size, following a compute-optimal rule of approximately 20 tokens per parameter. This has profound retrospective implications - GPT-3 with its 175 billion parameters should have been trained on roughly 3.5 trillion tokens, not the 300 billion it actually saw. This means most of our legacy models, including many we still consider state-of-the-art, were significantly undertrained and left substantial performance on the table.

**CONTEXT** (not spoken -- for presenter reference):
- Related to Chinchilla findings on compute-optimal training
- Key insight: Equal scaling of data with model size, ~20 tokens per parameter optimal ratio
- Historical context: GPT-3 undertraining represents broader pattern

**TRANSITION:** "Beyond these core scaling relationships, researchers have developed entirely new categories of scaling laws..."

---

### [SLIDE 10] Novel Laws: Power Lines & LR Annealing
**Time:** ~1 min | **Section:** Advanced Scaling Laws

**SAY:**
> Power Lines and LR Annealing represent scaling laws that extend far beyond traditional loss prediction into the realm of training optimization. Power Lines gives us precise predictions for optimal weight decay and batch size before we even start training, while LR Annealing models the entire learning rate trajectory to minimize compute usage. The game-changing aspect is that these laws enable formulation of scaling relationships with dramatically less training data, allowing teams to optimize hyperparameter selection before committing to full-scale runs - potentially saving millions of dollars in wasted compute.

**CONTEXT** (not spoken -- for presenter reference):
- Novel scaling law methodologies beyond traditional loss prediction
- Key insight: Hyperparameter optimization before full training runs

**TRANSITION:** "The innovation doesn't stop there - we're now seeing scaling laws that can predict performance across entirely different model families..."

---

### [SLIDE 11] Novel Scaling Laws: Sloth & ParScale
**Time:** ~1 min | **Section:** Advanced Scaling Laws

**SAY:**
> Sloth and ParScale tackle two of the most expensive problems in LLM development. Sloth, or SSLaws, models latent skills to predict how a model will perform on benchmarks across different model families - meaning you can predict benchmark results without the costly retraining process. ParScale addresses the memory wall with parallel stream scaling that achieves O(log P) effective scaling while using 22 times less memory. These aren't just theoretical advances - they're solving real resource allocation problems that every major AI lab faces daily.

**CONTEXT** (not spoken -- for presenter reference):
- Sloth (SSLaws): Cross-family benchmark prediction without retraining
- ParScale: Memory-efficient scaling with O(log P) complexity and 22x memory reduction
- Key insight: Solving practical resource allocation problems beyond traditional scaling

**TRANSITION:** "The final frontier we'll examine is scaling laws for compressed models, which opens up entirely new efficiency paradigms..."

---

### [SLIDE 12] Scaling Laws for Compressed Models
**Time:** ~1 min | **Section:** Advanced Scaling Laws

**SAY:**
> Scaling laws for compressed models represent perhaps the most practically relevant advance for deployment scenarios. Using Gaussian MSE fitting, researchers can now robustly predict parameter efficiency and directly compare the accuracy potential of different compressed formats before any compression is applied. This unified formulation works across both quantized and pruned models, giving practitioners a crystal ball for understanding performance degradation trade-offs. For organizations deploying models at scale, this eliminates the guesswork in choosing compression strategies.

**CONTEXT** (not spoken -- for presenter reference):
- Gaussian MSE fitting for parameter efficiency prediction
- Unified framework for quantized and pruned models
- Key insight: Pre-compression performance prediction for deployment optimization

**TRANSITION:** "These advanced scaling laws give us unprecedented predictive power for training, but the efficiency story doesn't end there - next we'll explore how these insights translate to inference and reasoning efficiency..."

---

### [SLIDE 13] Scaling Inference & Reasoning
**Time:** ~15s | **Section:** Inference & Reasoning

**SAY:**
> Now we shift from training-time scaling to something equally transformative: how compute spent during inference can unlock dramatic performance gains. This represents a fundamental shift in how we think about model capabilities.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Transition from training scaling laws to inference scaling laws
- Key insight: Inference compute can provide predictable performance improvements

**TRANSITION:** "Let's explore the core mechanisms and fundamental limits that govern reasoning efficiency..."

---

### [SLIDE 14] Part 2: Reasoning Mechanisms & Limits
**Time:** ~15s | **Section:** Inference & Reasoning

**SAY:**
> We've entered an era where the rules of the game have changed - what I call the "test-time scaling revolution." The question isn't just how big your model is, but how cleverly you use compute during inference to unlock latent capabilities.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content covering reasoning fundamentals
- Sets up the detailed exploration of CoT limits and mechanistic insights
- Key insight: Test-time compute allocation is becoming as important as model size

**TRANSITION:** "The most striking example of this revolution comes from what I call 'Rollout Roulette' - the power of probabilistic sampling..."

---

### [SLIDE 15] Inference Scaling Laws: The 'Rollout Roulette'
**Time:** ~1 min | **Section:** Inference & Reasoning

**SAY:**
> Here's where things get exciting: Monte Carlo sampling during inference delivers 4 to 16 times better scaling rates than deterministic approaches. Qwen2.5-Math-7B achieves o1-level accuracy using just 32 rollouts, proving that small models with smart sampling can outperform much larger models using greedy decoding. This fundamentally challenges our assumptions about the parameter-performance relationship.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Rollout Roulette: Probabilistic Inference Scaling for LLMs" (NeurIPS 2025 authors, 2025) [NeurIPS 2025]
- Related concept: Monte Carlo sampling for dynamic compute allocation
- Key insight: Probabilistic inference scaling beats deterministic search by wide margins

**TRANSITION:** "But here's the catch - more thinking isn't always better, and that leads us to a critical optimization problem..."

---

### [SLIDE 16] Thinking-Optimal Scaling
**Time:** ~1 min | **Section:** Inference & Reasoning

**SAY:**
> This challenges a common misconception: longer chain-of-thought reasoning isn't universally better. There's an optimal length distribution that varies dramatically by domain, and scaling CoT too far actually hurts performance on specific tasks. This means we need domain-specific tuning of inference compute budgets rather than a one-size-fits-all approach.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content from test-time scaling research
- Related to budget forcing and thinking token allocation
- Key insight: Optimal CoT length is domain-dependent, not universally "more is better"

**TRANSITION:** "To understand why this happens, we need to look inside the transformer and see where reasoning actually occurs..."

---

### [SLIDE 17] Localization of Reasoning: The o_proj Module
**Time:** ~1 min | **Section:** Inference & Reasoning

**SAY:**
> Through circuit tracing and ablation studies, researchers have pinpointed where reasoning happens: primarily in the output projection module of multi-head self-attention. While other components handle fluency and language generation, the o_proj module enables logical deduction. This localization opens up targeted optimization and pruning strategies we couldn't imagine before.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on mechanistic interpretability
- Method: Circuit tracing and ablation studies on transformer components
- Key insight: Reasoning is localized to specific modules, enabling targeted optimization

**TRANSITION:** "Drilling deeper into these circuits reveals the actual mechanisms underlying graph reasoning..."

---

### [SLIDE 18] Circuit Tracing: Graph Reasoning Mechanisms
**Time:** ~1 min | **Section:** Inference & Reasoning

**SAY:**
> We've identified two fundamental mechanisms: token merging and structural memorization, which together enable path reasoning and substructure extraction. This moves mechanistic interpretability from theoretical speculation to concrete, debuggable circuits. Now when reasoning fails, we can trace exactly which mechanism broke down and why.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on mechanistic interpretability
- Methods: Token merging and structural memorization for graph reasoning
- Key insight: Concrete reasoning circuits enable targeted debugging of failures

**TRANSITION:** "But there are hard mathematical limits to what these mechanisms can achieve..."

---

### [SLIDE 19] Fundamental Limits of Chain-of-Thought
**Time:** ~1 min | **Section:** Inference & Reasoning

**SAY:**
> Here's a sobering mathematical reality: for tasks like parity computation, sorting, and graph reachability, chain-of-thought length must scale linearly with input size. There's no way around this incompressibility theorem. Transformers simply cannot solve these problems with constant-length reasoning, and attempts to compress the reasoning process lead to complete accuracy collapse.

**CONTEXT** (not spoken -- for presenter reference):
- Theoretical work on incompressibility theorems for reasoning tasks
- Examples: Parity, sorting (median), graph reachability problems
- Key insight: Some reasoning tasks have unavoidable linear scaling requirements

**TRANSITION:** "This connects to a deeper problem with how we interpret reasoning traces..."

---

### [SLIDE 20] The CoT Faithfulness Problem
**Time:** ~1 min | **Section:** Inference & Reasoning

**SAY:**
> Here's something that should make us all pause: models can produce correct answers with completely invalid reasoning traces. Even when trained on noisy or corrupted reasoning data, they maintain high performance. This suggests that those intermediate tokens may not reflect the model's actual internal reasoning process at all - they're more like a side effect than a window into cognition.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on CoT faithfulness research
- Observation: Models succeed despite invalid reasoning traces
- Key insight: CoT tokens may not reflect true internal reasoning processes

**TRANSITION:** "Surprisingly though, despite these faithfulness issues, transformers do show genuine length generalization..."

---

### [SLIDE 21] Length Generalization Capabilities
**Time:** ~1 min | **Section:** Inference & Reasoning

**SAY:**
> Despite the faithfulness concerns, transformers demonstrate something remarkable: they can learn solution patterns from short reasoning chains and provably extrapolate to longer, more complex chains. The key requirement is consistent logical patterns in the training data. This suggests they're learning genuine sequential reasoning skills that scale with problem complexity.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on length generalization in reasoning
- Requirement: Consistent logic patterns in training data
- Key insight: Transformers can extrapolate reasoning patterns to longer sequences

**TRANSITION:** "This leads to a practical question: how do we measure and reduce reasoning inefficiency..."

---

### [SLIDE 22] Measuring Token Waste: Probe-in-the-Middle
**Time:** ~1 min | **Section:** Inference & Reasoning

**SAY:**
> The "probe-in-the-middle" approach quantifies something we all suspected: massive token waste in reasoning. Models routinely use 128 tokens when 20 would suffice - what we might call "over-thinking." This inefficiency stems from high variability in chain-of-thought training data, pointing toward the need for dynamic compute budgets that match query difficulty.

**CONTEXT** (not spoken -- for presenter reference):
- Method: Probe-in-the-middle for measuring token allocation efficiency
- Observation: 128 tokens used when 20 suffice (over-thinking)
- Key insight: CoT training data variability leads to inefficient token allocation

**TRANSITION:** "Several elegant solutions have emerged to address this waste, starting with consensus-based approaches..."

---

### [SLIDE 23] Reasoning Efficiency: Certaindex
**Time:** ~1 min | **Section:** Inference & Reasoning

**SAY:**
> Certaindex implements a beautifully simple early exit strategy: monitor three consecutive answers, and stop when they all agree. This consensus-based approach reduces compute waste dramatically on easy queries while maintaining accuracy on hard ones. It's a practical embodiment of the principle that not every question deserves the same reasoning budget.

**CONTEXT** (not spoken -- for presenter reference):
- Method: Early exit based on answer-level consensus
- Parameters: Window size 3, threshold 1 (unanimous agreement)
- Key insight: Consensus-based stopping reduces compute on easy queries

**TRANSITION:** "An even more sophisticated approach monitors confidence at the token level..."

---

### [SLIDE 24] Reasoning Efficiency: DeepConf
**Time:** ~1 min | **Section:** Inference & Reasoning

**SAY:**
> DeepConf takes efficiency further by monitoring token-level confidence to abort low-quality reasoning paths early. The results are striking: 85% reduction in token costs on AIME 2025 while maintaining 99.9% of baseline accuracy. This shows we can have our cake and eat it too - dramatic efficiency gains without sacrificing performance.

**CONTEXT** (not spoken -- for presenter reference):
- Method: Token-level confidence monitoring for early path abortion
- Results: 85% token cost reduction, 99.9% accuracy retention on AIME 2025
- Key insight: Token-level confidence enables efficient reasoning path pruning

**TRANSITION:** "Beyond optimizing internal reasoning, we can also augment models with external tools..."

---

### [SLIDE 25] Cognitive Tools & External Aids
**Time:** ~1 min | **Section:** Inference & Reasoning

**SAY:**
> Sometimes the smartest approach is to externalize reasoning entirely. Providing cognitive tools like code interpreters and structured scratchpads boosts GPT-4.1's pass@1 rate from 32% to 53% on AIME2024, actually surpassing o1-preview. This strategy offloads reasoning to reliable deterministic systems rather than forcing everything through expensive neural computation.

**CONTEXT** (not spoken -- for presenter reference):
- Results: GPT-4.1 improvement from 32% to 53% pass@1 on AIME2024
- Comparison: Surpasses o1-preview performance
- Key insight: External cognitive tools can outperform internal reasoning scaling

**TRANSITION:** "Finally, let's look at how synthetic data curation is democratizing reasoning capabilities..."

---

### [SLIDE 26] Synthetic Data for Reasoning: OpenThoughts
**Time:** ~1 min | **Section:** Inference & Reasoning

**SAY:**
> OpenThoughts proves a crucial point: data recipe matters more than data volume. By simultaneously scaling both quality and quantity of reasoning data, they achieved state-of-the-art 7B reasoning performance through composable skills. This demonstrates that open models can match proprietary reasoning capabilities through careful data curation, potentially democratizing advanced reasoning.

**CONTEXT** (not spoken -- for presenter reference):
- Project: OpenThoughts achieving SOTA 7B reasoning
- Method: Composable skills via scaled SFT data quality and quantity
- Key insight: Data curation can enable open models to match proprietary reasoning

**TRANSITION:** "These inference insights naturally lead us to examine the architectural foundations that make efficient reasoning possible..."

---

### [SLIDE 27] Breaking Architectural Barriers
**Time:** ~15s | **Section:** Architecture

**SAY:**
> Now let's turn to one of the most exciting frontiers in LLM efficiency: architectural innovation. While we've been scaling models larger and larger, we're hitting fundamental barriers in how these architectures actually compute and process information.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The breakthroughs I'm about to show you represent a fundamental shift in how we think about model design..."

---

### [SLIDE 28] Part 3: Architectural Breakthroughs
**Time:** ~15s | **Section:** Architecture

**SAY:**
> We're seeing four major architectural innovations that are redefining efficiency: breaking the quadratic attention barrier that's plagued transformers, hybrid architectures that combine the best of different approaches, sparse attention patterns, and recurrent depth strategies that scale differently than traditional width scaling.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content covering major architectural trends

**TRANSITION:** "Let me start with one of the most promising developments in sparse attention..."

---

### [SLIDE 29] Trainable Sparse Attention (VSA)
**Time:** ~1 min | **Section:** Architecture

**SAY:**
> Variable Sparse Attention introduces a clever hierarchical approach: first selecting coarse blocks, then applying fine-grained token attention within those blocks. What's remarkable is achieving 87.5% sparsity with zero performance loss, while completely eliminating the mixed blocks that slow down FlashAttention. This isn't just theoretical—it's specifically optimized for video generation workloads where attention patterns have natural hierarchical structure.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "FlashAttention: Fast and Memory-Efficient Exact Attention" (Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Re, 2022) [NeurIPS 2022]
- Key insight: Hierarchical attention patterns can achieve extreme sparsity without performance degradation

**TRANSITION:** "But sparsity alone isn't enough—we also need better gating mechanisms to control attention flow..."

---

### [SLIDE 30] Gated Attention Mechanisms
**Time:** ~1 min | **Section:** Architecture

**SAY:**
> Gated attention tackles a critical problem: massive activations and attention sinks that destabilize training. By introducing learnable gates, we can prevent certain fixed tokens from hoarding all the attention capacity—a phenomenon that becomes especially problematic in very deep networks. The result is dramatically more stable training at higher learning rates, which is absolutely crucial when you're pushing into quantized or extremely deep architectures.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on attention gating mechanisms
- Key insight: Gating prevents attention collapse and enables stable deep training

**TRANSITION:** "Speaking of hybrid approaches, Ring-Linear attention shows us how to get the best of both worlds..."

---

### [SLIDE 31] Ring-Linear Attention: Hybrid Efficiency
**Time:** ~1 min | **Section:** Architecture

**SAY:**
> Ring-Linear attention brilliantly combines softmax attention for quality with linear attention for speed, achieving 2.5x throughput at 128k context length. But here's the game-changer: it keeps KV cache memory constant—O(1) complexity instead of the usual quadratic growth. The Yan Kunren team at NeurIPS 2025 showed this hybrid approach consistently outperforms either pure linear or pure softmax methods across long-context tasks.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Ring-Linear: Efficient Hybrid Architecture for Long-Context Models" (Yan Kunren et al., 2025) [NeurIPS 2025]
- Key insight: Hybrid attention mechanisms can achieve both quality and efficiency simultaneously

**TRANSITION:** "Another fascinating approach is scaling through recurrence rather than traditional width expansion..."

---

### [SLIDE 32] Recurrent Depth: Scaling by Looping
**Time:** ~1 min | **Section:** Architecture

**SAY:**
> Recurrent depth flips conventional scaling wisdom on its head—instead of making models wider, we make them deeper through recurrence, looping the same layers for iterative computation. This enables O(log N) scaling for regular languages like parity tasks, and the self-speculative decoding improves inference memory efficiency dramatically. It's particularly powerful for tasks that benefit from iterative reasoning rather than just raw parameter count.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on recurrent depth scaling
- Key insight: Depth through recurrence can be more efficient than width scaling for certain task types

**TRANSITION:** "Now let's look at how hybrid architectures are being deployed in practice..."

---

### [SLIDE 33] Hybrid Architectures: Nemotron-Flash
**Time:** ~1 min | **Section:** Architecture

**SAY:**
> Nemotron-Flash demonstrates the power of combining Transformer layers with efficient alternatives in production. It achieves 5.5% higher accuracy over Qwen3 baselines while delivering 1.9x lower latency and an incredible 45.6x higher throughput. This makes it ideal for memory-constrained deployment scenarios where you need both quality and speed, showing that architectural diversity within a single model can be extremely effective.

**CONTEXT** (not spoken -- for presenter reference):
- Related papers: Qwen3 baseline comparisons
- Key insight: Mixing architectural components within a single model can optimize for multiple efficiency metrics simultaneously

**TRANSITION:** "Finally, let's examine how we can make massive mixture-of-experts models more deployable..."

---

### [SLIDE 34] MoE Compression: DiEP
**Time:** ~1 min | **Section:** Architecture

**SAY:**
> DiEP introduces adaptive compression for Mixture-of-Experts models, retaining 92% of performance with only half the experts active. It outperforms other pruning methods by 7.1% on MMLU, making massive MoEs actually deployable on smaller hardware. This NeurIPS 2025 work is crucial because it solves the deployment bottleneck that's been limiting MoE adoption in resource-constrained environments.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "DiEP: Adaptive Mixture-of-Experts Compression" (NeurIPS 2025 authors, 2025) [NeurIPS 2025]
- Key insight: Adaptive expert pruning enables practical deployment of large MoE models

**TRANSITION:** "These architectural innovations set the stage for our next major efficiency frontier: sparsity and pruning techniques..."

---

### [SLIDE 35] Compressing via Sparsity
**Time:** ~15s | **Section:** Sparsity & Pruning

**SAY:**
> Moving from architectural innovations, let's explore how we can make existing models dramatically more efficient through sparsity. The core insight here is that most neural networks are massively over-parameterized – we can often remove 50% or more of the parameters while retaining nearly all the performance.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me show you the landscape of techniques we'll cover in this section..."

---

### [SLIDE 36] Part 4: Sparsity, Pruning & Quantization
**Time:** ~15s | **Section:** Sparsity & Pruning

**SAY:**
> We'll examine four key efficiency frontiers: structured versus unstructured pruning approaches, dual sparsity methods that target both weights and activations, specialized techniques for vision-language models, and restoration methods that heal the damage from aggressive pruning.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with some breakthrough results in structured pruning..."

---

### [SLIDE 37] Structured Pruning: Tyr-the-Pruner
**Time:** ~1 min | **Section:** Sparsity & Pruning

**SAY:**
> Tyr-the-Pruner represents a major advance in structured pruning by optimizing sparsity globally rather than layer-by-layer. The key innovation is considering the global impact of pruning decisions across the entire network. When tested on Llama-3.1-70B, it achieves an impressive 97% accuracy retention even at 50% sparsity – that's removing half the model while losing only 3% performance. This significantly outperforms traditional layer-wise pruning methods that make local decisions without considering downstream effects.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Tyr-the-Pruner: Structural Pruning with Global Sparsity Distribution Optimization" (NeurIPS 2025 authors, 2025) [NeurIPS 2025]
- Key insight: Global optimization beats local layer-wise decisions

**TRANSITION:** "Building on structured approaches, let's look at some other innovative methods..."

---

### [SLIDE 38] Other Structured Methods: COMPACT & CoMe
**Time:** ~1 min | **Section:** Sparsity & Pruning

**SAY:**
> Several other structured methods are pushing efficiency boundaries in different ways. COMPACT takes a joint approach, simultaneously pruning vocabulary and feed-forward layers, while CoMe uses layer concatenation to maintain information flow. CoMe's results are particularly striking – 83% accuracy retention with 30% parameter reduction. Meanwhile, Group-Aware SSM achieves 2x faster training while using 40 times fewer tokens, showing how structured approaches can dramatically reduce both inference and training costs.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Now let's shift to unstructured pruning, where we have more flexibility in what to remove..."

---

### [SLIDE 39] Unstructured Pruning: Lua-LLM & PermLLM
**Time:** ~1 min | **Section:** Sparsity & Pruning

**SAY:**
> Unstructured pruning gives us more granular control over which individual parameters to remove. Lua-LLM uses learning-based allocation to achieve state-of-the-art results on LLaMA models, while PermLLM introduces learnable N:M permutation patterns specifically designed for sparse hardware accelerators. DenoiseRotator is particularly clever – it concentrates important weights through rotation, reducing the perplexity gap by 58%. These methods are crucial because they're designed to actually run efficiently on sparse-tensor cores in modern hardware.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "But what if we could be sparse in multiple dimensions simultaneously?"

---

### [SLIDE 40] Dual Sparsity: DuoGPT
**Time:** ~1 min | **Section:** Sparsity & Pruning

**SAY:**
> DuoGPT introduces dual sparsity – the innovative idea of combining unstructured weight pruning with activation sparsity. This creates sparse matrix-sparse vector workloads that are particularly efficient on modern accelerators. What's remarkable is that this training-free implementation outperforms structured pruning by 9.17% accuracy at the same speedup level. By targeting both weights and activations, DuoGPT finds efficiency gains that single-dimension sparsity approaches miss entirely.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "DuoGPT: Training-free Dual Sparsity through Activation-aware Pruning" (NeurIPS 2025 authors, 2025) [NeurIPS 2025]
- Key insight: Dual sparsity outperforms single-dimension approaches

**TRANSITION:** "Of course, aggressive pruning can damage model performance, but we have techniques to heal that damage..."

---

### [SLIDE 41] Post-Pruning Restoration
**Time:** ~1 min | **Section:** Sparsity & Pruning

**SAY:**
> Sometimes we prune too aggressively and need to heal the "brain damage" we've caused. RestoreLCC takes a surgical approach, injecting lost components back into pruned attention heads, while LinearPatch focuses on restoring critical layer functionality. LinearPatch's results are particularly impressive – when pruning 5 out of 32 layers, it maintains 94.15% of original performance, representing a 4% improvement over previous state-of-the-art pruning methods. These restoration techniques let us be more aggressive in initial pruning because we can selectively recover the most critical components.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "But there's a crucial trade-off we need to understand, especially for reasoning tasks..."

---

### [SLIDE 42] The Trade-off: Impact of Pruning on Reasoning
**Time:** ~1 min | **Section:** Sparsity & Pruning

**SAY:**
> Here's a fascinating discovery: light pruning can actually improve chain-of-thought reasoning by removing noise and redundant computational pathways. It's like decluttering the model's thought process. However, there's a cliff – aggressive sparsity causes catastrophic collapse, and reasoning tasks are much more sensitive to pruning than general language tasks. This tells us that different capabilities have different sparsity tolerances, and we need to be especially careful when preserving reasoning abilities.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Beyond pruning, quantization offers another powerful efficiency lever..."

---

### [SLIDE 43] Dynamic Quantization: DP-LLM
**Time:** ~1 min | **Section:** Sparsity & Pruning

**SAY:**
> DP-LLM introduces runtime model adaptation through dynamic quantization – instead of using fixed precision, different layers receive different quantization levels based on the actual input values. This adapts to the difficulty of each specific prompt, providing superior performance-latency trade-offs compared to static quantization. It's like having the model automatically adjust its computational precision based on how hard the problem is, using more bits when needed and fewer when possible.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Finally, let's see how these techniques apply to the increasingly important domain of vision-language models..."

---

### [SLIDE 44] VLM Token Pruning: CDPruner
**Time:** ~1 min | **Section:** Sparsity & Pruning

**SAY:**
> CDPruner tackles the unique challenge of vision-language models by maximizing conditional diversity when selecting which visual tokens to keep. The results are dramatic – 95% FLOP reduction and 78% latency reduction while retaining 94% of original accuracy. This is crucial because VLMs process massive numbers of visual tokens, and intelligently pruning these tokens based on their conditional diversity gives us enormous efficiency gains without sacrificing the model's ability to understand complex visual-language relationships.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "CDPruner: Maximizing Conditional Diversity for Token Pruning in MLLMs" (NeurIPS 2025 authors, 2025) [NeurIPS 2025]
- Key insight: Conditional diversity as selection criterion for visual tokens

**TRANSITION:** "These efficiency techniques enable something remarkable – the emergence of complex behaviors even in highly compressed models, which brings us to our next section..."

---

### [SLIDE 45] Decoding Emergent Capabilities
**Time:** ~15s | **Section:** Emergence

**SAY:**
> Now we turn to one of the most fascinating aspects of scaling laws: emergent capabilities. These are behaviors that simply don't exist in smaller models but suddenly appear as we cross certain parameter thresholds. Understanding emergence is crucial for predicting when our models will unlock new abilities—and for anticipating potential safety risks.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me outline what we'll cover in this section on emergence..."

---

### [SLIDE 46] Part 5: Emergence and Capability Thresholds
**Time:** ~15s | **Section:** Emergence

**SAY:**
> We'll explore four key questions: What exactly counts as emergent behavior? Is emergence real or just a measurement artifact? Why do we consistently see a critical threshold around 8 billion parameters? And how does RLHF unlock capabilities that were already latent in the pre-trained model?

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Evaluating the Evolving LLM Lifecycle" referenced in context
- Key insight: Emergence occurs at predictable thresholds, particularly around 8B parameters

**TRANSITION:** "Let's start with a precise definition of what we mean by emergent abilities..."

---

### [SLIDE 47] Defining Emergent Abilities
**Time:** ~1 min | **Section:** Emergence

**SAY:**
> Emergent abilities are capabilities that are simply not present in smaller models but arise in larger ones. What makes this fascinating is that these transitions often appear as sharp phase changes—you go from a model that can't do arithmetic to one that suddenly can, with very little middle ground. This emergence can be driven by scaling any of our three key dimensions: parameters, training data, or compute. The critical insight here is that understanding these thresholds is essential for predicting both capability jumps and potential safety risks before they occur.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Evaluating the Evolving LLM Lifecycle" (referenced in context)
- Key insight: Emergent abilities show phase transition behavior driven by scale across parameters, data, or compute

**TRANSITION:** "But there's been significant debate about whether these sharp transitions are real or just artifacts of how we measure them..."

---

### [SLIDE 48] Emergence: Real Thresholds vs. Measurement Artifacts
**Time:** ~1 min | **Section:** Emergence

**SAY:**
> Recent research has largely resolved the emergence debate, showing it's partially a measurement artifact but with real underlying thresholds. When you use step-function metrics like accuracy, you see dramatic jumps, but continuous metrics reveal smoother progressions. However, genuine thresholds do exist—particularly around 8 billion parameters for reasoning and arithmetic tasks. We've identified a consistent three-phase pattern: emergence at 8B parameters, stability around 17B, and continued improvement at 70B and beyond. There's also loss-based emergence, where sudden performance jumps occur when training loss drops below critical values.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Are Emergent Abilities of Large Language Models a Mirage?" (Schaeffer et al., 2023) referenced via arxiv link
- Related concept: Step-function vs continuous metrics in measuring emergence
- Key insight: Emergence is partly measurement artifact but real thresholds exist at ~8B parameters

**TRANSITION:** "Let's dig deeper into this measurement debate and what it tells us about the nature of capability growth..."

---

### [SLIDE 49] The Measurement Debate: Mirage or Reality?
**Time:** ~1 min | **Section:** Emergence

**SAY:**
> The key insight from recent work is that unpredictable emergence is often just a measurement artifact. If you evaluate using step-function metrics like accuracy—which give no partial credit—you're much more likely to see what looks like unpredictable phase changes. But when you use continuous metrics like log-likelihood, you get much smoother, more predictable improvements. The elegant conclusion is that capabilities themselves grow smoothly and predictably, but success on binary tasks appears suddenly. It's the difference between gradually getting better at a skill versus suddenly crossing the threshold to pass a test.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Evaluating the Evolving LLM Lifecycle" (referenced quote about accuracy vs continuous measures)
- Key insight: Capabilities grow smoothly; success appears suddenly due to measurement choices

**TRANSITION:** "This measurement insight helps us understand the consistent three-phase pattern we observe across model scaling..."

---

### [SLIDE 50] Three-Phase Scaling Pattern
**Time:** ~1 min | **Section:** Emergence

**SAY:**
> Across multiple studies, we see a remarkably consistent three-phase scaling pattern. Phase one is emergence around 8 billion parameters, where the capability first appears. Phase two is stability around 17 billion parameters—and this is fascinating because 17B models often hit an optimal balance, achieving 78.9% quality with 100% feasibility in optimization tasks. Phase three is improvement at 70 billion parameters and beyond, focusing on refinement and edge-case handling. What's striking is that 17B models can outperform classical optimization heuristics by 134.6%—suggesting there's a sweet spot where efficiency and capability intersect.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content with specific metrics cited
- Key insight: 17B parameters represents optimal balance point between capability and efficiency

**TRANSITION:** "This brings us to the most important threshold we've discovered: the 8 billion parameter wall..."

---

### [SLIDE 51] Task-Specific Thresholds: The 8B Wall
**Time:** ~1 min | **Section:** Emergence

**SAY:**
> Empirical evidence consistently points to a critical threshold around 8 billion parameters—what we might call the "8B wall." This is where we see arithmetic, question answering, and commonsense reasoning capabilities unlock across different model families. Models below 8B parameters struggle with multi-step reasoning stability, often getting individual steps right but failing to chain them together reliably. The practical implication is significant: 8B appears to be the minimum viable size for truly "smart" edge devices, setting a hardware requirement floor for deploying reasoning-capable AI locally.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Evaluating the Evolving LLM Lifecycle" (task-specific thresholds referenced)
- Key insight: 8B parameters is minimum threshold for stable multi-step reasoning across tasks

**TRANSITION:** "But having the capability isn't enough—you need RLHF to actually unlock and access these emergent abilities..."

---

### [SLIDE 52] RLHF Unlocks Emergent Abilities
**Time:** ~1 min | **Section:** Emergence

**SAY:**
> Here's a crucial insight: RLHF doesn't create new capabilities—it unlocks them. The knowledge and reasoning patterns often already exist in the pre-trained model but remain dormant or inaccessible. RLHF uses human evaluations and automated rating to steer these capabilities into usable behaviors. Recent work on RL with verifiers enables statistical verification for domains like mathematics and code, providing more reliable feedback signals. This is why you can have a pre-trained model that "knows" how to solve a problem but can't reliably demonstrate that knowledge until after RLHF alignment.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content about RLHF and capability unlocking
- Related concepts: Statistical verification, autorating, human evaluation
- Key insight: RLHF transforms latent knowledge into accessible behaviors

**TRANSITION:** "These emergence patterns have profound implications for how we think about deploying AI systems at scale, which brings us to our final section on systems and industry considerations..."

---

### [SLIDE 53] Optimizing Systems & Deployment
**Time:** ~15s | **Section:** Systems & Industry

**SAY:**
> Now let's shift from the theoretical emergence patterns we just discussed to the practical realities of building and deploying these systems at scale. The rubber meets the road when we need to optimize actual training runs and serve models to real users.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me outline the key optimization breakthroughs we'll cover in this section..."

---

### [SLIDE 54] Part 6: Training & System Optimization
**Time:** ~15s | **Section:** Systems & Industry

**SAY:**
> We'll explore four critical areas where 2025 has brought major advances: the new Muon optimizer that's revolutionizing large-scale training, energy efficiency as a first-class design constraint, model merging techniques that combine capabilities without retraining, and generative recommenders that are transforming how we deploy models in production.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Muon: Distributed Orthonormal Optimizers" (Kwangjun Ahn et al., 2025) [NeurIPS 2025]
- General thematic content covering training efficiency advances

**TRANSITION:** "Let's start with one of the biggest system constraints facing the field right now..."

---

### [SLIDE 55] System Constraints: The Data Wall & Physical AI
**Time:** ~1 min | **Section:** Systems & Industry

**SAY:**
> Physical AI represents perhaps our clearest view of the data wall in action. While language models feast on trillions of tokens, robotics has access to less than 5,000 hours of open-source training data. But here's the fascinating part - scaling laws still hold perfectly. Performance scales predictably as we go from 1,000 to 100,000 hours of robot interaction data. NVIDIA's Cosmos project trained on 20 million hours of video to build world models, demonstrating that data engines, not compute, are becoming the primary bottleneck for embodied AI emergence.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on data constraints in robotics
- NVIDIA Cosmos: Large-scale video training for world models
- Data scarcity as limiting factor for physical AI applications

**TRANSITION:** "While we're constrained by data availability, we can still optimize how efficiently we use our compute resources..."

---

### [SLIDE 56] Next-Gen Optimization: The Muon Optimizer
**Time:** ~1 min | **Section:** Systems & Industry

**SAY:**
> The Muon optimizer, presented here at NeurIPS 2025, represents a fundamental rethinking of how we train large models. Instead of AdamW's element-wise updates, Muon uses matrix-based optimization with Newton-Schultz iterations to maintain orthogonality. The results are striking - 2x FLOPs efficiency over AdamW while enabling stable training of trillion-parameter models. The DEON-2 strategy further reduces communication overhead in distributed runs, making it particularly valuable for the massive training jobs we're seeing today.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Muon: Distributed Orthonormal Optimizers" (Kwangjun Ahn et al., 2025) [NeurIPS 2025]
- Featured in training efficiency track
- 20+ citations despite being new 2025 work

**TRANSITION:** "Efficiency isn't just about FLOPs anymore - energy consumption has become equally critical..."

---

### [SLIDE 57] Energy as a First-Class Metric
**Time:** ~1 min | **Section:** Systems & Industry

**SAY:**
> Performance-per-watt is rapidly becoming the defining metric for model deployment. The key insight is that memory-bound operations like inference decoding can run at lower GPU frequencies to save energy, while compute-bound training still requires maximum frequency. By intelligently interleaving high and low power operations, we can actually sustain higher average clock speeds while reducing total energy consumption. This isn't just about cost - it's about making large-scale AI deployment sustainable at global scale.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on energy efficiency in AI systems
- Focus on frequency scaling and power management strategies

**TRANSITION:** "Beyond training efficiency, we're also finding new ways to combine existing models without expensive retraining..."

---

### [SLIDE 58] Model Merging: Fisher & DARE
**Time:** ~1 min | **Section:** Systems & Industry

**SAY:**
> Model merging has evolved far beyond simple parameter averaging. Fisher merging weights parameters by their sensitivity using Fisher information, while DARE - Drop and Rescale - takes a surprisingly effective approach of randomly zeroing task vectors and rescaling the remainder. What's remarkable is that these merged models often generalize better than expensive multi-task baselines, essentially giving us the benefits of combined training without the computational cost. This is particularly powerful for organizations that have multiple task-specific models they want to unify.

**CONTEXT** (not spoken -- for presenter reference):
- DARE paper: https://arxiv.org/abs/2311.03099
- Fisher Information Matrix-based parameter weighting
- Task vector combination without multi-task training

**TRANSITION:** "We can also achieve efficiency gains by training in compressed representations from the start..."

---

### [SLIDE 59] Low-Rank Compression (DLRT)
**Time:** ~1 min | **Section:** Systems & Industry

**SAY:**
> Dynamical Low-Rank Training, or DLRT, takes a fundamentally different approach from LoRA by training directly in low-rank space rather than adapting after the fact. By projecting gradients onto a low-rank manifold throughout training, we achieve 65% compression on GPT-2 while maintaining full-rank convergence rates. The stability advantages over LoRA are particularly pronounced in full training runs, making this a compelling alternative for resource-constrained training scenarios.

**CONTEXT** (not spoken -- for presenter reference):
- Related to LoRA paper: "LoRA: Low-Rank Adaptation of Large Language Models" (Edward J. Hu, Yelong Shen, Phillip Wallis, et al., 2022) [ICLR 2022]
- 6,000+ citations for original LoRA work
- DLRT as improvement over LoRA for full training

**TRANSITION:** "Finally, let's look at how these optimization techniques are being applied in production systems..."

---

### [SLIDE 60] Generative Recommenders at Scale
**Time:** ~1 min | **Section:** Systems & Industry

**SAY:**
> Shopify's migration to generative recommenders illustrates how these optimizations translate to real-world impact. By replacing massive embedding tables with token-space inference, they've achieved 1-millisecond per token latency on 350-million parameter models. This required custom CUDA kernels and sub-quadratic architectures, but the payoff is substantial - they can now deploy recommendation systems that are both more capable and more efficient than traditional approaches. This represents the kind of systems thinking we need to scale AI beyond research labs.

**CONTEXT** (not spoken -- for presenter reference):
- Shopify Engineering case study
- Production deployment of generative models for recommendations
- Custom optimization for sub-millisecond latency

**TRANSITION:** "These system optimizations give us the foundation, but how do we develop strategic guidelines for applying scaling laws in practice?"

---

### [SLIDE 61] Strategic Rules of Thumb
**Time:** ~15s | **Section:** Strategy Guidelines

**SAY:**
> Now that we've covered the technical foundations and industry perspectives, let's distill everything into actionable guidance. The next few minutes will give you concrete rules of thumb you can apply immediately in your own scaling decisions.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me show you the framework we'll use to organize these guidelines..."

---

### [SLIDE 62] Part 7: Rules of Thumb & Guidelines
**Time:** ~15s | **Section:** Strategy Guidelines

**SAY:**
> I've organized our strategic guidance into four key areas: fundamental scaling rules that govern parameter and data relationships, efficiency rules for optimization under constraints, reasoning rules for test-time scaling, and finally a decision matrix for when to scale versus specialize.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with the fundamental scaling relationships that should guide your training decisions..."

---

### [SLIDE 63] Scaling Rules of Thumb
**Time:** ~1 min | **Section:** Strategy Guidelines

**SAY:**
> These four scaling rules form the foundation of efficient LLM development. The 20-to-1 token-to-parameter ratio from Chinchilla remains your north star for compute-optimal training, while the 8 billion parameter threshold consistently marks where we see reasoning capabilities emerge across model families. For parallel training, remember that your effective parameter scaling follows a logarithmic relationship with the number of processes, so don't expect linear speedups. Most importantly for deployment, Monte Carlo sampling during inference can give you 4 to 16 times better performance than deterministic search methods.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Now let's look at the specific patterns we've discovered for reasoning capabilities..."

---

### [SLIDE 64] Reasoning Rules of Thumb
**Time:** ~1 min | **Section:** Strategy Guidelines

**SAY:**
> Reasoning behavior follows surprisingly predictable patterns that you can leverage in your designs. Chain-of-thought length scales linearly with input complexity for algorithmic tasks, giving you a reliable way to estimate computational needs. However, be careful not to over-engineer your thinking time - optimal reasoning is highly domain-specific, and excessive deliberation can actually hurt performance. Remember that intermediate reasoning steps may not reflect the model's true internal process, so don't assume faithfulness. Finally, light pruning can actually improve reasoning by removing noise, but aggressive pruning will destroy these delicate capabilities entirely.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "These reasoning insights connect directly to our efficiency optimization targets..."

---

### [SLIDE 65] Efficiency Rules of Thumb
**Time:** ~1 min | **Section:** Strategy Guidelines

**SAY:**
> When optimizing for efficiency, these benchmarks will guide your expectations. For standard pruning, target 50% sparsity while maintaining 97% of original performance - this represents the current sweet spot across model architectures. With Mixture of Experts models, you can typically remove half the expert parameters while losing less than 10% performance. Vision-language models offer the most dramatic compression opportunities, with 95% FLOP reduction achievable through targeted architectural changes. For quantization, dynamic precision that adapts to input characteristics consistently outperforms static bit-width approaches.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Finally, let me give you a decision framework for choosing between these different approaches..."

---

### [SLIDE 66] Strategy: When to Scale vs. Specialize
**Time:** ~1 min | **Section:** Strategy Guidelines

**SAY:**
> Your strategy should depend on your specific constraints and goals. For general capabilities, scale parameters and data equally following those Chinchilla ratios we discussed. But if you're targeting a specific domain, you'll get better efficiency by specializing and fine-tuning a smaller model rather than training a larger general one. When latency is your constraint, test-time scaling approaches like rollout roulette give you the best performance per millisecond. And when memory is tight, hybrid architectures like Nemotron or strategic pruning will be your best options for maintaining capability within your resource envelope.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "These guidelines bring us to our final thoughts on the future of efficient scaling..."

---

### [SLIDE 67] The Verdict
**Time:** ~15s | **Section:** Closing

**SAY:**
> So what's the verdict after diving deep into three years of scaling research? The field has fundamentally shifted from the simple "bigger is better" mentality to a sophisticated understanding of multi-dimensional efficiency optimization.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content summarizing the evolution from 2022-2025

**TRANSITION:** "Let me crystallize the four key breakthroughs that define where we stand today..."

---

### [SLIDE 68] Key Takeaways: The NeurIPS 2025 Verdict
**Time:** ~1 min | **Section:** Closing

**SAY:**
> Four decisive conclusions emerge from our analysis. First, Farseer has dethroned Chinchilla with 433% better scaling predictions—that's not incremental progress, that's a paradigm shift in how we forecast model performance. Second, test-time compute is officially the new scaling frontier, with o1-level reasoning achievable in just 32 rollouts rather than massive parameter increases. Third, emergence is mathematically real at the 8-billion parameter threshold, though critically dependent on how we measure it. And fourth, we've hit fundamental limits in reasoning scaling—linear CoT improvements suggest we need architectural breakthroughs, not just more compute.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Predictable Scale (Farseer): A Refined Scaling Law for LLMs" (NeurIPS 2025 authors, 2025) [NeurIPS 2025]
- Paper: "Training Compute-Optimal Large Language Models (Chinchilla)" (Hoffmann et al., 2022) [NeurIPS 2022]
- Key insight: Test-time compute and measurement-dependent emergence reshape scaling strategies

**TRANSITION:** "These insights point toward a radically different future for LLM development..."

---

### [SLIDE 69] Future Directions: 2026 and Beyond
**Time:** ~1 min | **Section:** Closing

**SAY:**
> Looking ahead to 2026, four trends will dominate the landscape. Fifty percent sparsity will become standard practice—what we're calling "Tyr-the-Pruner" efficiency, building on the SparseGPT foundation that proved massive models can be pruned without accuracy loss. Vision-language models will shrink by 95% through aggressive token pruning, making multimodal AI accessible on mobile devices. The era of uni-dimensional scaling is over—replaced by simultaneous optimization across data quality, architecture efficiency, and inference strategies. And perhaps most importantly, Simultaneous Fine-tuning and Pruning will become the production standard, allowing us to specialize and compress models in a single training cycle.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "SparseGPT: Massive Language Models Can be Accurately Pruned in One-Shot" (Frantar & Alistarh, 2023) [ICML 2023]
- Related papers: Various sparsity and pruning techniques from 2023-2025
- Key insight: Multi-dimensional optimization replaces simple parameter scaling

**TRANSITION:** "These aren't just predictions—they represent a fundamental transformation in how we approach LLM efficiency at scale..."
