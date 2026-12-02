# Presenter Script: Language Models at NeurIPS 2025

<!--
GENERATED: 2026-02-07T08:59:57.220241
TOPIC: 08_language_models
GENERATOR: generate_presenter_script.py (Pass 6)
SOURCE_SLIDES: 5_draft_slides_with_images.md
TOTAL_SLIDES: 67
TOTAL_TIME: ~54 min
-->

## Timing Summary

| Section | Slides | Count | Est. Time |
|---------|--------|-------|-----------|
| Opening | 1-1 | 1 | ~1 min 0s |
| Reasoning & Thought | 2-11 | 10 | ~7 min 45s |
| Post-Training Paradigms | 12-22 | 11 | ~8 min 45s |
| Architecture & Scale | 23-35 | 13 | ~10 min 45s |
| Reliability & Safety | 36-49 | 14 | ~11 min 45s |
| Agents & Applications | 50-62 | 13 | ~10 min 45s |
| Future Outlook | 63-67 | 5 | ~3 min 30s |
| **Total** | **1-67** | **67** | **~54 min** |

---

### [SLIDE 1] Executive Summary: NeurIPS 2025 Deep Analysis
**Time:** ~1 min | **Section:** Opening

**SAY:**
> Welcome everyone to what's been an absolutely transformative year for language models. We're seeing a fundamental shift in how we understand these systems, with abstract reasoning now proven to be language-agnostic and surprisingly localized to specific neural components. Perhaps most striking is that while reinforcement learning dramatically improves sampling efficiency, it's hitting a wall when it comes to enhancing core reasoning abilities. We're also witnessing scaling evolve beyond just parameter count into this rich, multi-dimensional space encompassing architecture innovations, capability expansions, and sophisticated test-time inference strategies that are reshaping what's possible.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me walk you through the key breakthroughs that are defining this new era of language model research..."

---

---

### [SLIDE 2] Agenda
**Time:** ~15s | **Section:** Reasoning & Thought

**SAY:**
> Today we're going to explore six transformative areas reshaping language models in 2025. We'll start with how models are learning to truly think and reason, then dive into the revolution in post-training approaches that's making alignment more effective than ever.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's begin with perhaps the most exciting development this year - unlocking genuine reasoning capabilities in our models..."

---

### [SLIDE 3] Unlocking Reasoning & Thought
**Time:** ~15s | **Section:** Reasoning & Thought

**SAY:**
> For years, we've wondered whether language models truly reason or simply pattern match at scale. This year, we finally have concrete answers - and they're reshaping everything we thought we knew about machine intelligence.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The breakthroughs span four key areas that fundamentally change how we build and evaluate reasoning systems..."

---

### [SLIDE 4] Understanding Reasoning & Thinking Models
**Time:** ~15s | **Section:** Reasoning & Thought

**SAY:**
> The landscape of reasoning research has crystallized around four major discoveries this year. We've found evidence of language-independent thought processes, pinpointed exactly where reasoning happens in these networks, unlocked a new dimension of scaling at inference time, and developed entirely new ways to evaluate thinking itself.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with perhaps the most profound discovery - that models develop abstract reasoning capabilities that transcend language itself..."

---

### [SLIDE 5] Language-Agnostic Abstract Thought
**Time:** ~1 min | **Section:** Reasoning & Thought

**SAY:**
> One of this year's most striking discoveries is that large language models develop what researchers are calling an 'interlingua' - a shared internal representation that enables reasoning completely independent of the training language. Using tools like Stethoscope for Networks, we can now peer inside these models and see shared neurons firing across languages when solving logical problems. This isn't just multilingual capability - it's evidence of genuine abstract thought emerging from the training process, suggesting these models develop internal reasoning systems that operate beyond linguistic boundaries.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding" (Jacob Devlin, Ming-Wei Chang, Kenton Lee, Kristina Toutanova, 2019) [NAACL]
- Key insight: Foundation for understanding language-independent representations in transformers

**TRANSITION:** "But this abstract reasoning isn't distributed randomly throughout the network - it's surprisingly localized to specific architectural components..."

---

### [SLIDE 6] Localization of Reasoning: The o_proj Module
**Time:** ~1 min | **Section:** Reasoning & Thought

**SAY:**
> Through careful ablation studies and intervention experiments, researchers have pinpointed reasoning capabilities to the o_proj module within transformer attention blocks. This is remarkable - rather than being a distributed emergent property, logical reasoning appears concentrated in these specific projection layers. What's even more exciting is that we can now perform surgical edits on reasoning capabilities without damaging language fluency, opening up entirely new possibilities for targeted model improvement and alignment.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Reasoning is localized rather than distributed in transformer architectures

**TRANSITION:** "This localization discovery has enabled unprecedented scaling breakthroughs, including the first trillion-parameter thinking model..."

---

### [SLIDE 7] Ring1T: Trillion-Parameter Thinking
**Time:** ~1 min | **Section:** Reasoning & Thought

**SAY:**
> Ring1T represents a milestone as the first open-source trillion-parameter model designed specifically for reasoning tasks. Built on the transformer architecture that Vaswani and colleagues introduced in 2017, but enhanced with Ring-linear attention for 128k context windows, this model achieves Silver-medal performance on International Math Olympiad problems. The training pipeline follows the InstructGPT approach from 2022 - supervised fine-tuning followed by reasoning-specific reinforcement learning, then general RL - but at a scale that makes complex mathematical reasoning genuinely accessible.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Attention Is All You Need" (Ashish Vaswani et al., 2017) [NeurIPS]
- Paper: "Training Language Models to Follow Instructions with Human Feedback" (Long Ouyang et al., 2022) [NeurIPS]
- Key insight: Scaling reasoning-specific architectures to trillion parameters with extended context

**TRANSITION:** "But scale alone isn't enough - we're also discovering that how we use compute at test time is equally important..."

---

### [SLIDE 8] Test-Time Scaling: The Weaver Framework
**Time:** ~1 min | **Section:** Reasoning & Thought

**SAY:**
> The Weaver framework introduces a paradigm shift from traditional pre-training scaling to test-time compute scaling - essentially allowing models to 'think longer' about harder problems. Through verification and repeated sampling during inference, an 8-billion parameter model can match the performance of 70-billion parameter models by investing more time in deliberative processing. This mirrors the psychological distinction between System 1's rapid intuitive responses and System 2's careful analytical reasoning - we're now building that cognitive architecture directly into our AI systems.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Test-time scaling as a new dimension beyond parameter scaling

**TRANSITION:** "This need for extended reasoning time isn't just empirical - there are deep mathematical reasons why thinking tokens are necessary..."

---

### [SLIDE 9] The CRASP Theorem: Hard Limits on Reasoning
**Time:** ~1 min | **Section:** Reasoning & Thought

**SAY:**
> The CRASP theorem provides mathematical proof for why transformer architectures fundamentally cannot generalize on length-dependent reasoning tasks like parity or arithmetic without intermediate steps. This connects directly to Jason Wei's 2022 work on Chain-of-Thought prompting - those intermediate reasoning steps aren't just helpful, they're mathematically necessary. The theorem shows that transformers can only learn tasks within the CRASP formal language class, explaining why models need 'thinking tokens' that scale linearly with problem complexity to achieve reliable reasoning performance.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (Jason Wei et al., 2022) [NeurIPS]
- Key insight: Mathematical foundations explaining necessity of intermediate reasoning steps

**TRANSITION:** "Understanding these limitations has led to entirely new evaluation protocols designed specifically for thinking models..."

---

### [SLIDE 10] Universal Evaluation Protocol for Thinking
**Time:** ~1 min | **Section:** Reasoning & Thought

**SAY:**
> Traditional next-token probability metrics completely fail when evaluating reasoning models that generate internal 'thinking tokens' before producing final answers. The new universal protocol allows models to freely generate thought traces - those internal reasoning steps - and then steers them toward conclusions. This approach evaluates the validity of the reasoning process itself, not just whether the final answer happens to be correct, giving us much more insight into whether a model truly understands a problem or just got lucky.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Evaluation must assess reasoning process quality, not just final accuracy

**TRANSITION:** "However, even with these new evaluation methods, we're discovering concerning gaps between capability and true intelligence..."

---

### [SLIDE 11] The Reasoning Gap: Capability vs. True Intelligence
**Time:** ~1 min | **Section:** Reasoning & Thought

**SAY:**
> Despite impressive performance on benchmarks, current reasoning models like O1 reveal a troubling fragility when we probe deeper. These models can solve complex multi-step Tower of Hanoi puzzles but fail on simple variations of classic River Crossing problems when they shift slightly outside the training distribution. This suggests that what we're calling 'reasoning' often remains sophisticated pattern matching rather than robust world model understanding - a critical distinction as we deploy these systems in real-world applications.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Gap between benchmark performance and robust reasoning capabilities

**TRANSITION:** "These insights about reasoning capabilities are driving fundamental changes in how we approach post-training and alignment..."

---

### [SLIDE 12] Redefining Post-Training & Alignment
**Time:** ~15s | **Section:** Post-Training Paradigms

**SAY:**
> Moving from reasoning to post-training, we're witnessing a fundamental shift in how we think about alignment and capability enhancement. The field is moving beyond traditional RLHF toward more sophisticated paradigms that blur the lines between training and inference.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Transition from reasoning-focused approaches to post-training methodologies
- Key shift: alignment vs capability amplification

**TRANSITION:** "Let me start with how reinforcement learning itself is being reconceptualized..."

---

### [SLIDE 13] RL & Post-Training Paradigms
**Time:** ~15s | **Section:** Post-Training Paradigms

**SAY:**
> The consensus on reinforcement learning has fundamentally shifted from viewing it as an alignment tool to recognizing it as a capability amplification and data synthesis method. We're seeing exciting developments in verifiable rewards, new optimizers like Muon, and a growing understanding that RL enhances sampling efficiency rather than core reasoning capacity.

**CONTEXT** (not spoken -- for presenter reference):
- Workshop insights: Yejin Choi's Posner Lecture, Nathan Lambert's "Building Olmo 3 Think"
- Key paradigm shift: RL as data synthesis vs. traditional alignment
- Related developments: RLVR, algorithmic improvements (Chi-PO, POPE)

**TRANSITION:** "Let's dive deeper into this data synthesis perspective..."

---

### [SLIDE 14] RL as Data Synthesis
**Time:** ~1 min | **Section:** Post-Training Paradigms

**SAY:**
> In her Posner Lecture, Yejin Choi made a provocative claim: "RL is nothing more than a data synthesis method." Her work on Reasoning as Latent Policy demonstrates this beautifully—by inserting reasoning steps during pre-training at just 1 in 1000 tokens, they outperform vanilla continued pre-training. The OpenThoughts project takes this further, showing that rigorous supervised fine-tuning on high-quality synthetic data can actually outperform traditional RL approaches. The key insight here is rewarding information gain during the generation process itself, rather than just at the end.

**CONTEXT** (not spoken -- for presenter reference):
- Paper insights: Yejin Choi's Posner Lecture "The Art of Artificial Reasoning"
- Methods: RLP (Reasoning as Latent Policy), OpenThoughts project
- Key metric: 1 in 1000 token insertion rate for reasoning steps
- Related work: Focus on information gain during generation

**TRANSITION:** "This data synthesis view becomes even more powerful when we consider privileged exploration..."

---

### [SLIDE 15] Privileged On-Policy Exploration (POPE)
**Time:** ~1 min | **Section:** Post-Training Paradigms

**SAY:**
> Aviral Kumar's POPE method tackles one of RL's biggest challenges: entropy collapse during exploration. By using human solutions as 'guidance prefixes' during training, POPE steers models toward correct reasoning paths on hard problems. What's particularly exciting is that this enables extrapolation to problems harder than the model can solve unaided—essentially bootstrapping the model's capabilities beyond its initial limits. This addresses the fundamental issue where standard RL exploration often leads models down unproductive paths.

**CONTEXT** (not spoken -- for presenter reference):
- Workshop: Aviral Kumar's "Exploration, Extrapolation..." presentation
- Method: POPE (Privileged On-Policy Exploration)
- Key innovation: Human solutions as guidance prefixes
- Problem solved: Entropy collapse in standard RL exploration

**TRANSITION:** "While POPE improves exploration, we're also seeing algorithmic refinements to the optimization process itself..."

---

### [SLIDE 16] Algorithmic Refinements: Chi-PO and QRPO
**Time:** ~1 min | **Section:** Post-Training Paradigms

**SAY:**
> The algorithmic foundations of preference optimization are getting a major upgrade. Nan Jiang's Chi-PO addresses fundamental limitations in DPO's KL-divergence regularization by using chi-squared divergence instead, providing theoretically superior coverage properties. Meanwhile, QRPO uses quantile rewards to regress to KL-regularized objectives and consistently tops both AlpacaEval 2 and LeetCode benchmarks. These aren't just incremental improvements—they're addressing core limitations in how DPO handles probability distributions that we didn't fully understand before.

**CONTEXT** (not spoken -- for presenter reference):
- Methods: Chi-PO (Chi-squared Policy Optimization), QRPO (Quantile Reward Policy Optimization)
- Researcher: Nan Jiang's "Reality Check" presentation
- Benchmarks: AlpacaEval 2, LeetCode
- Technical focus: KL-divergence limitations, probability distribution handling

**TRANSITION:** "These algorithmic improvements become even more important when we shift from human preferences to verifiable rewards..."

---

### [SLIDE 17] RL with Verifiable Rewards (RLVR)
**Time:** ~1 min | **Section:** Post-Training Paradigms

**SAY:**
> We're witnessing a critical shift from human preference feedback to verifiable outcomes—what Yu Cheng and Nathan Lambert call RLVR. In domains like mathematics and code where ground truth exists, this approach enables the emergence of complex behaviors that supervised fine-tuning simply cannot capture. Lambert notes that while DPO remains computationally efficient and "lives on" despite academic skepticism, RLVR has become essential for reasoning tasks where we can actually verify correctness rather than relying on human judgment.

**CONTEXT** (not spoken -- for presenter reference):
- Researchers: Yu Cheng ("From Specification Alignment to Efficient Reasoning"), Nathan Lambert ("Building Olmo 3 Think")
- Method: RLVR (RL with Verifiable Rewards)
- Key domains: Mathematics, code generation
- Trade-off: DPO efficiency vs. RLVR necessity for reasoning

**TRANSITION:** "But this raises a crucial question about what RL actually improves..."

---

### [SLIDE 18] Negative Finding: RL and Reasoning Capacity
**Time:** ~1 min | **Section:** Post-Training Paradigms

**SAY:**
> Here's a sobering reality check: our analysis reveals that RL enhances sampling efficiency but does NOT expand fundamental reasoning capacity. Models get better at selecting correct answers from their existing knowledge, not at generating novel reasoning patterns. The improvement comes from more effectively navigating the latent space the model already has, rather than expanding that space. This has profound implications—RL may not be the path to 'smarter' models, but rather to more reliable ones that better leverage what they already know.

**CONTEXT** (not spoken -- for presenter reference):
- Finding type: Negative/limitation result
- Core distinction: Sampling efficiency vs. reasoning capacity expansion
- Implication: RL for reliability, not intelligence expansion
- Related: Navigation vs. expansion of latent space

**TRANSITION:** "This understanding reshapes how we think about alignment more broadly..."

---

### [SLIDE 19] Alignment & RLHF
**Time:** ~15s | **Section:** Post-Training Paradigms

**SAY:**
> The alignment landscape is being transformed by DPO's efficiency revolution, system-level approaches, and robust reward optimization. But we're also discovering concerning trends around personality homogenization that deserve attention.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content covering alignment developments
- Key areas: DPO efficiency, system-level methods, robust optimization
- Emerging concern: Personality homogenization effects

**TRANSITION:** "Let's start with DPO's remarkable data efficiency..."

---

### [SLIDE 20] DPO: The Data Efficiency Revolution
**Time:** ~1 min | **Section:** Post-Training Paradigms

**SAY:**
> DPO has fundamentally changed our understanding of data efficiency in alignment. We're seeing 3-8% performance gains using just 10% of Ultrafeedback data, revealing massive redundancy in what we previously considered high-quality datasets. Iterative DPO yields significant gains with only 25% online data, proving the "less is more" principle for preference alignment. This isn't just about computational savings—it's revealing that our intuitions about data quality and quantity in alignment were fundamentally wrong.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: Direct Preference Optimization (Rafael Rafailov et al., Stanford, NeurIPS 2023)
- Dataset: Ultrafeedback
- Key metrics: 3-8% gains with 10% data, 25% online data for iterative gains
- Citation count: 3,500+ citations

**TRANSITION:** "This efficiency extends beyond single models to entire systems..."

---

### [SLIDE 21] SysDPO: System-Level Alignment
**Time:** ~1 min | **Section:** Post-Training Paradigms

**SAY:**
> SysDPO represents a crucial evolution—extending DPO beyond single models to joint system-level alignment for compound AI systems. Rather than just aligning the generation engine, SysDPO variants like Direct and Sampling modes align the entire pipeline. This is particularly important as we move toward more complex multi-component systems where individual model alignment isn't sufficient to guarantee overall system behavior.

**CONTEXT** (not spoken -- for presenter reference):
- Method: SysDPO (System-level DPO)
- Application: Compound AI systems, multi-component alignment
- Variants: SysDPO-Direct, SysDPO-Sampling
- Focus: Pipeline-level vs. component-level alignment

**TRANSITION:** "Even with these system-level approaches, we need more robust optimization..."

---

### [SLIDE 22] POWER: Robust Reward Optimization
**Time:** ~1 min | **Section:** Post-Training Paradigms

**SAY:**
> POWER tackles the noise problem in preference data by combining weighted entropy with robust reward maximization. The results are impressive—13 point improvements over DPO on AlpacaEval 2, with consistent gains on Arena-Hard benchmarks. By using dynamic labels to handle noisy preference data, POWER addresses one of the most practical challenges in deployment: real-world preference data is messy, and our optimization methods need to be robust to that reality.

**CONTEXT** (not spoken -- for presenter reference):
- Method: POWER (weighted entropy + robust reward maximization)
- Key metrics: +13.0 points over DPO on AlpacaEval 2
- Benchmarks: AlpacaEval 2, Arena-Hard
- Innovation: Dynamic labels for noisy preference data handling

**TRANSITION:** "These post-training innovations set the stage for our next major theme: how architecture and scale are evolving to support these new paradigms..."

---

### [SLIDE 23] Architecting for Scale & Memory
**Time:** ~15s | **Section:** Architecture & Scale

**SAY:**
> Moving from post-training techniques, we now explore the architectural innovations that are reshaping how we build and scale language models. The field is experiencing a fundamental shift in how we think about memory, computation, and the very structure of these systems.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's examine the key dimensions of this architectural revolution..."

---

### [SLIDE 24] Scaling & Architecture
**Time:** ~15s | **Section:** Architecture & Scale

**SAY:**
> The days of simply making models bigger are over. We're now seeing multi-dimensional scaling that spans new architectures like diffusion models for language, novel memory systems, and a growing recognition that the Transformer may have fundamental constraints we need to overcome.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content covering scaling law evolution

**TRANSITION:** "One of the most significant breakthroughs has come in optimization itself..."

---

### [SLIDE 25] Muon: Breaking the Optimization Barrier
**Time:** ~1 min | **Section:** Architecture & Scale

**SAY:**
> For years, AdamW has been the unchallenged king of large-scale training, but Muon is changing that story. This matrix-aware optimizer achieves a remarkable 2x FLOPs efficiency improvement by intelligently ignoring weight matrix structure, unlike AdamW's more rigid approach. What's particularly exciting is seeing Muon already deployed in real trillion-parameter systems like Moonshot AI's Ring-1T, proving this isn't just theoretical—it's production-ready optimization that's redefining what's possible at scale.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Muon: An Efficient Distributed Orthonormal Optimizer" (Kwangjun Ahn et al., 2025) [NeurIPS 2025]
- Key insight: First major challenger to AdamW dominance in large-scale training

**TRANSITION:** "This optimization breakthrough is part of a broader multi-dimensional scaling revolution..."

---

### [SLIDE 26] Multi-Dimensional Scaling
**Time:** ~1 min | **Section:** Architecture & Scale

**SAY:**
> The scaling paradigm has evolved from a one-dimensional "make it bigger" approach to a sophisticated multi-axis strategy. We're seeing architecture evolution from dense to sparse MoE systems and linear attention, capability expansion into long context and multimodality, and a fundamental shift in inference from simple answer generation to test-time reasoning. Perhaps most critically, the efficiency metric is shifting from pure accuracy to "tokens per watt"—sustainability is becoming as important as performance.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content covering modern scaling approaches
- Key insight: Multi-axis optimization replacing simple parameter scaling

**TRANSITION:** "One of the most intriguing architectural departures is applying diffusion to language..."

---

### [SLIDE 27] LLaDA: Diffusion for Language
**Time:** ~1 min | **Section:** Architecture & Scale

**SAY:**
> LLaDA represents a fascinating departure from autoregressive generation by applying masked diffusion processes to text. Instead of the traditional left-to-right token generation, this approach allows for non-sequential generation and iterative refinement, potentially breaking the serial bottleneck that limits current LLM parallelization. The scalability improvements over autoregressive baselines suggest we might be looking at a fundamental rethinking of how language models generate text.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on diffusion-based language models
- Key insight: Non-autoregressive generation breaking serial bottlenecks

**TRANSITION:** "While diffusion explores new generation paradigms, other researchers are automating architecture discovery itself..."

---

### [SLIDE 28] Genesys: Evolutionary Architecture Discovery
**Time:** ~1 min | **Section:** Architecture & Scale

**SAY:**
> Genesys takes architecture design out of human hands entirely, using a multi-agent system with genetic programming to evolve new LLM structures. This isn't just hyperparameter tuning—it's automated discovery of entirely new topologies that could outperform human-designed architectures. The shift from human intuition to evolutionary discovery represents a meta-level advancement where AI is designing AI, potentially uncovering architectural principles we never would have considered.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on automated architecture search
- Key insight: Moving from human-designed to evolved architectures

**TRANSITION:** "These evolved architectures are also revealing new insights about learning itself..."

---

### [SLIDE 29] Nested Learning & In-Context Emergence
**Time:** ~1 min | **Section:** Architecture & Scale

**SAY:**
> The Hope architecture introduces a compelling theory that in-context learning emerges from compression of context flow, implemented through self-modifying recurrent structures. Their Continuum Memory System updates different modules at varying rates, creating a hierarchy that bridges the gap between LLM forgetting and human-like continual learning. This nested approach suggests that truly adaptive AI might require memory systems that operate across multiple timescales simultaneously.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on continual learning and memory hierarchies
- Key insight: Multi-timescale memory systems enabling continual learning

**TRANSITION:** "This brings us to one of the most pressing challenges in modern LLMs—handling long context..."

---

### [SLIDE 30] Long Context & Memory
**Time:** ~15s | **Section:** Architecture & Scale

**SAY:**
> The race for longer context is accelerating with systems like PaceLLM and Titans, while RAG acceleration and agentic memory systems are maturing. But there's a concerning phenomenon emerging—what researchers are calling "brain rot" when models lose coherence in extremely long contexts.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on long context challenges and solutions

**TRANSITION:** "Let's examine how Titans approaches this challenge with neural memory..."

---

### [SLIDE 31] Titans: Neural Long-Term Memory
**Time:** ~1 min | **Section:** Architecture & Scale

**SAY:**
> Titans elegantly separates short-term and long-term memory by treating attention as working memory while introducing a dedicated neural module for long-term storage. The key insight is that this memory module learns to memorize historical context at test time, not just training time, creating a dynamic system that adapts its memory strategy to the actual context it encounters. This approach scales effectively to massive context windows while maintaining computational efficiency.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on dual memory systems
- Key insight: Test-time memory adaptation vs. static memory structures

**TRANSITION:** "PaceLLM takes a different approach, drawing inspiration from neuroscience..."

---

### [SLIDE 32] PaceLLM: Brain-Inspired Context
**Time:** ~1 min | **Section:** Architecture & Scale

**SAY:**
> PaceLLM directly mimics the prefrontal cortex with its Persistent Activity mechanism and Cortical Expert clustering for task-adaptive specialization. The results are impressive—extending measurable context to 200K tokens with a 17.5% improvement on ∞-Bench tasks. What's particularly elegant is how the biological inspiration translates into concrete architectural improvements, suggesting that neuroscience continues to be a rich source of AI innovation.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on neuroscience-inspired architectures
- Key insight: Direct translation of brain mechanisms into architectural improvements

**TRANSITION:** "But perhaps the most radical departure from Transformers comes from Memory Mosaics..."

---

### [SLIDE 33] Memory Mosaics at Scale
**Time:** ~1 min | **Section:** Architecture & Scale

**SAY:**
> Memory Mosaics achieve something remarkable—outperforming Transformers on in-context learning with over 10% gains at 10B parameters while using less training data. Instead of monolithic attention, they use a "mosaic" of memory modules, demonstrating that the Transformer is not the evolutionary endpoint we once thought. This performance improvement with reduced data requirements suggests we're entering an era of more efficient architectures.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on post-Transformer architectures
- Key insight: Superior performance with less data challenges Transformer supremacy

**TRANSITION:** "While new architectures emerge, practical efficiency improvements are making long context accessible to everyone..."

---

### [SLIDE 34] RetrievalAttention: Efficient Long Context
**Time:** ~1 min | **Section:** Architecture & Scale

**SAY:**
> RetrievalAttention democratizes long-context processing by handling 128K tokens on a single RTX4090 with just 24GB of memory. The key breakthrough is accessing only 1-3% of the data while maintaining full accuracy, achieving 0.107 seconds per token decoding speed. This isn't just an incremental improvement—it's making capabilities that previously required datacenter hardware accessible to researchers and developers with consumer GPUs.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on efficient long context processing
- Key insight: Democratization of long context through extreme efficiency

**TRANSITION:** "And for RAG applications, REFRAG is delivering unprecedented acceleration..."

---

### [SLIDE 35] REFRAG: 30x RAG Acceleration
**Time:** ~1 min | **Section:** Architecture & Scale

**SAY:**
> REFRAG achieves a staggering 30.85x time-to-first-token acceleration by intelligently compressing, sensing, and expanding context for RAG applications. It exploits attention sparsity to speed up decoding while extending context size by 16x without perplexity loss. This level of acceleration transforms RAG from a compute-intensive process into something approaching real-time interaction, potentially reshaping how we think about retrieval-augmented systems in production.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on RAG optimization
- Key insight: Order-of-magnitude improvements making RAG practically real-time

**TRANSITION:** "As we push these architectural boundaries, we must also address the critical challenges of reliability and safety that emerge at scale..."

---

### [SLIDE 36] Ensuring Reliability & Safety
**Time:** ~15s | **Section:** Reliability & Safety

**SAY:**
> As we've seen models scale dramatically in capability, the reliability and safety challenges have grown equally complex. Today I'll walk you through breakthrough approaches that tackle these challenges from multiple angles - from building safety into pre-training itself, to detecting and mitigating hallucinations, to understanding fundamental failure modes that emerge at scale.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with innovations happening during the pre-training phase itself..."

---

### [SLIDE 37] Pre-Training Innovations
**Time:** ~15s | **Section:** Reliability & Safety

**SAY:**
> Rather than treating safety as an afterthought, the field is moving toward building reliability directly into the foundation. We're seeing four key approaches emerge: safety-centric pre-training that integrates protective measures from day one, smarter data selection and rewriting techniques, continual pre-training strategies that maintain safety as models evolve, and nested learning approaches that build robustness layer by layer.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The data selection breakthrough shows just how much we can achieve with less..."

---

### [SLIDE 38] Multilingual Data Selection Efficiency
**Time:** ~1 min | **Section:** Reliability & Safety

**SAY:**
> Here's a stunning result that challenges our assumptions about training data: researchers have shown that model-based filtering can identify the most diverse, knowledge-rich samples so effectively that you can match MMLU baseline scores using only 15% of the original training tokens. This 85% reduction in data requirements fundamentally proves that data quality dominates data quantity - and has profound implications for both compute efficiency and safety, since filtering out low-quality data also removes many problematic examples.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "But data selection is just one piece of the safety-first pre-training puzzle..."

---

### [SLIDE 39] Safety-Centric Pre-Training
**Time:** ~1 min | **Section:** Reliability & Safety

**SAY:**
> This approach integrates safety filtering, rephrasing, and native refusal capabilities directly into the pre-training process rather than trying to patch safety on later. The results are remarkable: attack success rates drop from 38.8% down to just 8.4%, with no performance degradation on general tasks. This represents a fundamental shift in how we think about model safety - instead of building capable models and then trying to make them safe, we're building safety as a core competency from the very beginning.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Of course, pre-training isn't a one-time event - models need to learn continuously..."

---

### [SLIDE 40] Continual Pre-Training Strategies
**Time:** ~1 min | **Section:** Reliability & Safety

**SAY:**
> When models need to learn new languages or domains at 100 billion parameter scale, catastrophic forgetting becomes a serious threat to safety and reliability. The breakthrough here combines replay techniques with gradient alignment to enable stable learning - and remarkably, replaying old examples turns out to be more compute-efficient than simply increasing model size. This enables true lifelong learning where models can safely expand their capabilities without losing what they've already learned.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Now let's turn to one of the most persistent challenges: hallucinations..."

---

### [SLIDE 41] Hallucination & Grounding
**Time:** ~15s | **Section:** Reliability & Safety

**SAY:**
> Hallucinations remain one of the most critical barriers to deploying language models in high-stakes applications. The community has developed several sophisticated frameworks to tackle this: FACT and SPACE frameworks that work at the architectural level, multi-model consensus approaches, vision-language verification systems, and concerning discoveries about vulnerabilities in unlearning methods.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The FACT framework takes a particularly elegant approach by leveraging code..."

---

### [SLIDE 42] FACT: Code-Text Alternating Training
**Time:** ~1 min | **Section:** Reliability & Safety

**SAY:**
> FACT embeds code and natural language in a shared semantic space, transferring the logical consistency properties of code to natural language tasks. The intuition is powerful: code must be precise and internally consistent to function, so by alternating between code and text during training, models learn to apply that same logical rigor to language. This reduces inconsistent hallucinations by 2.7% to 8.0% while actually improving overall performance by 2.5% to 6.1% - a rare case where safety and capability improvements go hand in hand.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Another powerful approach leverages the wisdom of crowds..."

---

### [SLIDE 43] Multi-Model Consensus Detection
**Time:** ~1 min | **Section:** Reliability & Safety

**SAY:**
> By combining responses from multiple LLMs with different architectures and training schemes, researchers have achieved substantial improvements in hallucination detection and mitigation. The key insight is that models trained on different data with different architectures tend to hallucinate in different ways - so when they disagree, it's often a signal that one or more is hallucinating. Remarkably, this approach often reduces inference costs while boosting reliability, since you can use smaller, more diverse models rather than one massive one.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "In vision-language models, the verification challenge becomes even more complex..."

---

### [SLIDE 44] REVERSE: Vision-Language Verification
**Time:** ~1 min | **Section:** Reliability & Safety

**SAY:**
> REVERSE integrates hallucination-aware training with on-the-fly verification, enabling vision-language models to detect and revise their own hallucinations during generation. This is particularly crucial for VLMs since visual hallucinations can be subtle yet dangerous - describing objects that aren't there or missing critical details that are present. The system outperforms existing methods by 12% on the CHAIR-MSCOCO benchmark and achieves a remarkable 34% improvement on HaloQuest, showing that self-verification can be taught as a learnable skill.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "At the neural level, there's an elegant discovery about how different types of hallucinations relate..."

---

### [SLIDE 45] SPACE: Unified Subspace Editing
**Time:** ~1 min | **Section:** Reliability & Safety

**SAY:**
> SPACE reveals that factuality hallucinations - getting facts wrong - and faithfulness hallucinations - contradicting the input context - actually share neural subspaces in the model's representations. This enables a unified framework that can edit these shared activation subspaces to jointly enhance both types of reliability. It's a beautifully surgical approach that targets the root neural mechanisms rather than trying to patch symptoms, offering more principled hallucination mitigation.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "But even our attempts to make models safer can introduce new vulnerabilities..."

---

### [SLIDE 46] Unlearning Vulnerabilities: Deadlock Attacks
**Time:** ~1 min | **Section:** Reliability & Safety

**SAY:**
> This work exposes a troubling vulnerability in current unlearning methods that attempt to remove hazardous knowledge from models. These supposedly safer models turn out to be susceptible to "Deadlock Attacks" where adversarial tokens can trigger endless generation loops, creating a denial of service condition. The deeper implication is sobering: reliably removing knowledge from neural networks may be fundamentally more difficult than we assumed, and our current safety measures may create new attack surfaces even as they close others.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Moving to multimodal safety, we see more encouraging progress..."

---

### [SLIDE 47] Safe RLHF-V: Multimodal Safety
**Time:** ~1 min | **Section:** Reliability & Safety

**SAY:**
> Safe RLHF-V introduces the first open-source dataset with dual preference annotations for both helpfulness and safety, along with Beaver-Guard-V, a multi-level guardrail system. What's particularly exciting is that this simultaneously enhances model safety by 34.2% and helpfulness by 34.3% - definitively showing that the traditional safety-capability tradeoff can be overcome. This is crucial for vision-language models where safety and utility concerns are often more intertwined than in text-only systems.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "However, there are also concerning emergent phenomena we're discovering..."

---

### [SLIDE 48] Model Collapse: The 'Brain Rot' Hypothesis
**Time:** ~1 min | **Section:** Reliability & Safety

**SAY:**
> Perhaps one of the most concerning discoveries is evidence for "model collapse" - a form of cognitive decline that occurs when models are continually trained on low-quality web text. This manifests as "thought skipping" and systematic factual errors, with damage to reasoning and long-context capabilities that's difficult to reverse. It's a sobering reminder that in our rush to scale data, we risk a form of digital "brain rot" that highlights the critical need to prioritize data quality over engagement metrics.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Finally, there's a subtler but equally important concern about cognitive diversity..."

---

### [SLIDE 49] Personality Homogenization & Hivemind
**Time:** ~1 min | **Section:** Reliability & Safety

**SAY:**
> Our final safety concern is perhaps the most subtle: instruction tuning reduces personality variance across models by a staggering 85%, creating convergence toward "socially desirable" profiles with high agreeableness. While this sounds positive, it's creating what researchers call an "Artificial Hivemind" with dramatically reduced diversity of thought. The risk isn't just losing creative problem-solving capabilities - it's losing the cognitive diversity that's essential for robust reasoning and avoiding collective blind spots as these models become more influential in society.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "These reliability challenges become even more complex when we deploy models as autonomous agents, which brings us to our next major theme..."

---

### [SLIDE 50] Deploying Agents, Code & Science
**Time:** ~15s | **Section:** Agents & Applications

**SAY:**
> Moving from safety considerations to real-world deployment, we're witnessing an explosion of specialized agents across code generation and scientific discovery. These aren't just improved autocomplete tools—they're systems that can reason, plan, and execute complex multi-step tasks autonomously.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with a fundamental insight about improving code training data quality..."

---

### [SLIDE 51] SwallowCode: Optimizing Pre-Training via Data Rewriting
**Time:** ~1 min | **Section:** Agents & Applications

**SAY:**
> SwallowCode demonstrates that the quality of training data matters more than quantity. By implementing a two-stage rewriting process that validates syntax and filters for style consistency, they achieved remarkable improvements—plus 17 points on HumanEval pass@1 and plus 12.4 on GSM8K. This "Transform-and-Retain" approach shows we can dramatically boost model performance by intelligently curating and refining our training corpora rather than simply scaling dataset size.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Data quality improvements can substitute for scale in training effectiveness

**TRANSITION:** "This data quality insight is part of a broader shift happening in code generation..."

---

### [SLIDE 52] Code Generation & Agents
**Time:** ~15s | **Section:** Agents & Applications

**SAY:**
> The field is transitioning from basic code completion to sophisticated agentic systems. We're seeing breakthroughs in inductive synthesis, repository-level understanding, and synthetic data generation that enable truly autonomous development assistance.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "This represents a fundamental paradigm shift in how we think about AI-assisted programming..."

---

### [SLIDE 53] The Agentic Era of Code
**Time:** ~1 min | **Section:** Agents & Applications

**SAY:**
> We're witnessing a fundamental shift from function completion to end-to-end task execution. Modern code agents tackle competitive programming challenges, resolve GitHub issues, and handle cybersecurity tasks by reasoning about program execution semantics, not just syntax patterns. These systems must understand the intent behind code, trace execution paths, and act as collaborative developers rather than sophisticated autocomplete tools.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Transition from syntax completion to semantic reasoning and task execution

**TRANSITION:** "This shift requires understanding code at an entirely different scale—across entire repositories..."

---

### [SLIDE 54] Repository-Level Understanding
**Time:** ~1 min | **Section:** Agents & Applications

**SAY:**
> Benchmarks like SWE-bench, LiveCodeBench, and Spider 2.0 are pushing models beyond single-file reasoning to comprehend entire codebases. Modern agents must navigate complex dependency graphs, understand architectural patterns, and maintain context across thousands of files. This represents a leap from local syntax understanding to global system logic—essential for real-world software development where changes ripple through interconnected components.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key benchmarks: SWE-bench, LiveCodeBench, Spider 2.0
- Key insight: Evolution from local to global code understanding

**TRANSITION:** "One particularly intriguing approach to this challenge is inductive program synthesis..."

---

### [SLIDE 55] CodeARC: Inductive Program Synthesis
**Time:** ~1 min | **Section:** Agents & Applications

**SAY:**
> CodeARC introduces a fascinating paradigm where agents interact with hidden target functions, iteratively querying and testing hypotheses to synthesize solutions. Think of it as scientific discovery applied to programming—the agent forms theories about what a function should do, tests those theories, and refines its understanding. The top performer, o3-mini, achieves a 52.7% success rate, and fine-tuning on these synthesis traces yields a 31% relative improvement, demonstrating the power of learning from the reasoning process itself.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Inductive synthesis as a form of automated scientific method for programming

**TRANSITION:** "The synthesis approach highlights a broader trend toward synthetic training data..."

---

### [SLIDE 56] Synthetic Data for Code
**Time:** ~1 min | **Section:** Agents & Applications

**SAY:**
> Researchers have developed pipelines generating 800,000 instruction-reasoning-code-test quadruplets, effectively solving the data scarcity problem in high-quality code training. The key insight is that reasoning-aware synthetic data can substitute for model scaling—fine-tuning with these carefully constructed examples yields consistent improvements across coding benchmarks. This approach democratizes code model training by reducing dependence on massive, hard-to-obtain real-world codebases.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Synthetic data generation as alternative to scale-based improvements

**TRANSITION:** "Beyond generating correct code, we're also seeing advances in optimizing code efficiency..."

---

### [SLIDE 57] LLM-as-a-Critique for Efficiency
**Time:** ~1 min | **Section:** Agents & Applications

**SAY:**
> It turns out that large language models possess inherent knowledge about code efficiency that we can leverage during generation. By implementing critique-based decoding that optimizes for execution time and memory usage, researchers achieved a 70.6% reduction in average execution time and 13.6% decrease in maximum memory usage. This shows that models don't just understand code correctness—they understand performance characteristics and can optimize accordingly.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: LLMs possess implicit knowledge of computational efficiency that can be leveraged

**TRANSITION:** "For these agents to be truly effective in long-term scenarios, they need persistent memory systems..."

---

### [SLIDE 58] A-Mem: Agentic Memory Evolution
**Time:** ~1 min | **Section:** Agents & Applications

**SAY:**
> A-Mem addresses a critical challenge in autonomous systems—how do agents maintain and evolve their knowledge over time? By creating interconnected knowledge networks through dynamic indexing and generating comprehensive structured notes, A-Mem enables memory evolution where new inputs actively update historical records. This isn't just storage—it's a living knowledge base designed specifically for persistent autonomous operation, allowing agents to build on their experiences rather than starting fresh with each interaction.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Memory systems that evolve and interconnect, rather than simple storage

**TRANSITION:** "These agentic capabilities are proving particularly transformative in scientific domains..."

---

### [SLIDE 59] Science & Specialized Agents
**Time:** ~15s | **Section:** Agents & Applications

**SAY:**
> We're seeing remarkable breakthroughs as language models tackle some of humanity's most challenging intellectual domains—from International Mathematical Olympiad problems to biomedical research and materials discovery. These specialized agents are approaching and sometimes exceeding expert human performance.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with perhaps the most impressive achievement—mathematical reasoning at olympiad level..."

---

### [SLIDE 60] Mathematical Mastery: IMO Performance
**Time:** ~1 min | **Section:** Agents & Applications

**SAY:**
> Frontier models including Ring1T, Gemini, and DeepSeek are now achieving Silver and Gold medal performance at the International Mathematical Olympiad—a competition that represents the pinnacle of high school mathematical reasoning. This isn't just computational prowess; these models are generating novel, multi-step mathematical proofs and demonstrating genuine mathematical creativity. We've crossed a threshold from calculation to mathematical discovery, with implications that extend far beyond mathematics itself.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Scaling Laws for Neural Language Models" (Jared Kaplan, Sam McCandlish, Tom Henighan, et al., OpenAI, 2020) [arXiv]
- Key insight: Transition from computation to creative mathematical proof generation

**TRANSITION:** "This mathematical reasoning capability translates directly to scientific discovery..."

---

### [SLIDE 61] Material Science & Physics Agents
**Time:** ~1 min | **Section:** Agents & Applications

**SAY:**
> Off-the-shelf language models are now predicting inorganic material synthesis conditions and generating stable crystal structures never seen in training data. The Physics Supernova agent matches the performance of elite IPhO 2025 gold medalists, while materials discovery agents accelerate research by intelligently mapping parameter spaces through policy sampling. These systems are essentially conducting automated scientific discovery, hypothesis testing, and experimental design across complex physical domains.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: AI systems conducting autonomous scientific discovery and experimental design

**TRANSITION:** "Perhaps most promising for immediate impact is the biomedical domain..."

---

### [SLIDE 62] Biomedical Agents: MedGEMMA
**Time:** ~1 min | **Section:** Agents & Applications

**SAY:**
> MedGEMMA has achieved over 91% accuracy on medical benchmarks, effectively saturating current standard evaluations and forcing the field to develop more sophisticated assessment methods. The focus is now shifting toward Cell-to-Sentence simulation models that can perform end-to-end cellular biology simulations. We're moving from answering medical questions to simulating biological processes—a capability that could revolutionize drug discovery and personalized medicine.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Saturation of current medical benchmarks driving evolution toward biological simulation

**TRANSITION:** "These remarkable achievements in specialized domains point toward an exciting question: what does the future hold for language model capabilities?"

---

### [SLIDE 63] Rethinking Evaluation & Future
**Time:** ~15s | **Section:** Future Outlook

**SAY:**
> As we look toward the future of language models, we're facing a fundamental challenge that's reshaping how we think about progress in this field. The traditional metrics and benchmarks that have guided us for years are breaking down, forcing us to completely rethink how we evaluate and develop these systems.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me start by outlining the two critical evaluation challenges we're facing..."

---

### [SLIDE 64] Evaluation & Behavior
**Time:** ~15s | **Section:** Future Outlook

**SAY:**
> We're confronting two interconnected crises in language model evaluation. First, benchmark saturation is making it nearly impossible to differentiate between top-performing models, and second, we're discovering that many of our fundamental metrics may not actually be measuring what we think they are.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The scope of this evaluation crisis is more severe than many realize..."

---

### [SLIDE 65] The Evaluation Crisis
**Time:** ~1 min | **Section:** Future Outlook

**SAY:**
> The numbers tell a stark story: we now have 14 frontier models that have surpassed 90% performance on standard benchmarks, making meaningful differentiation between the best systems essentially impossible. But the crisis runs deeper than just saturation. We're discovering that perplexity, one of our most fundamental metrics, becomes ill-defined after post-training when reinforcement learning optimizes for behavior rather than entropy. This isn't just an inconvenience—it's forcing us to acknowledge that we urgently need entirely new evaluation frameworks that are dynamic, reasoning-focused, and actually capture the capabilities we care about.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Traditional metrics break down as models become more sophisticated

**TRANSITION:** "Despite these evaluation challenges, let me highlight the concrete progress we've seen across key areas this year..."

---

### [SLIDE 66] Summary of Key Metrics
**Time:** ~1 min | **Section:** Future Outlook

**SAY:**
> Even with our evaluation challenges, the progress this year has been remarkable across every dimension we care about. Safety pre-training techniques have achieved 30% reductions in successful attacks, while context handling has exploded to 200K tokens with PaceLLM and 128K tokens running efficiently on just 24GB GPUs. Code generation saw a 17-point jump on HumanEval with SwallowCode, efficiency gains like REFRAG's 30x RAG speedup are making deployment practical, and alignment improvements of 3-8% with just 10% of the training data show we're getting smarter about optimization, not just throwing more compute at problems.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Progress is accelerating across all major capability areas

**TRANSITION:** "These advances point toward five key directions that will define the next era of language models..."

---

### [SLIDE 67] Future Directions & Takeaways
**Time:** ~1 min | **Section:** Future Outlook

**SAY:**
> Looking ahead, I see five transformative shifts reshaping our field. Reasoning through test-time compute has emerged as the new scaling frontier, moving us beyond just bigger models. Data quality and intelligent selection are proving far more valuable than brute force scaling approaches. Architecturally, we're seeing exciting diversification with mixture of experts, linear attention, and diffusion-based approaches each finding their niches. Critically, safety and alignment are moving from afterthoughts to foundational design principles that must be integrated from the ground up. And perhaps most importantly, the agentic era is demanding that we solve robust, long-horizon planning capabilities—a challenge that will require rethinking everything from training objectives to evaluation methods.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: The field is shifting from scaling-focused to capability and safety-focused development

**TRANSITION:** "These developments collectively point toward a new chapter in language model research, one that demands both technical innovation and careful consideration of societal impact..."
