# Presenter Script: Visual Models at NeurIPS 2025

<!--
GENERATED: 2026-02-07T08:51:01.153440
TOPIC: 06_visual_models
GENERATOR: generate_presenter_script.py (Pass 6)
SOURCE_SLIDES: 5_draft_slides_with_images.md
TOTAL_SLIDES: 55
TOTAL_TIME: ~49 min
-->

## Timing Summary

| Section | Slides | Count | Est. Time |
|---------|--------|-------|-----------|
| Opening | 1-1 | 1 | ~1 min 0s |
| Generative Video & World Models | 2-10 | 9 | ~7 min 30s |
| Next-Gen VLMs | 11-17 | 7 | ~6 min 15s |
| 3D & Spatial Intelligence | 18-26 | 9 | ~8 min 15s |
| Efficient Architectures | 27-37 | 11 | ~10 min 15s |
| Foundations & Applications | 38-44 | 7 | ~6 min 15s |
| Critical Analysis | 45-52 | 8 | ~7 min 15s |
| Closing | 53-55 | 3 | ~2 min 15s |
| **Total** | **1-55** | **55** | **~49 min** |

---

### [SLIDE 1] Executive Summary: NeurIPS 2025 Vision
**Time:** ~1 min | **Section:** Opening

**SAY:**
> Welcome everyone to our deep dive into the state of visual models at NeurIPS 2025. This year has been absolutely transformative for computer vision, and I want to start by highlighting the five major paradigm shifts we're witnessing. We're seeing a fundamental move toward multi-scale prediction architectures that are delivering both faster inference and higher fidelity results. The field's center of gravity is also shifting dramatically—vision-language models have exploded from just 16% of vision research in 2023 to a commanding 40% this year. Perhaps most exciting, we're watching autoregressive models finally challenge diffusion transformers in video generation, while explicit 3D representations are unlocking spatial intelligence with benchmark improvements ranging from 9 to 27 percent. And underlying all of this, adaptive tokenization strategies are delivering remarkable 3 to 17x efficiency gains that are making these advances practically deployable.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content covering major trends in visual AI at NeurIPS 2025
- Key metrics: VLM research share growth from 16% to 40%, spatial intelligence improvements of 9-27%, efficiency gains of 3-17x
- Major paradigms: multi-scale prediction, autoregressive video models, 3D representations, adaptive tokenization

**TRANSITION:** "Let's start by exploring how these autoregressive approaches are revolutionizing video generation and world modeling..."

---

---

### [SLIDE 2] Agenda
**Time:** ~15s | **Section:** Generative Video & World Models

**SAY:**
> Today we'll explore six critical frontiers in visual AI, starting with how generative models are scaling world simulation, then diving into reasoning capabilities that go beyond simple perception, spatial intelligence mastery, efficient architectures, foundational advances, and finally some critical gaps we need to address as a field.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's begin with the most exciting development in generative AI this year..."

---

### [SLIDE 3] Scaling World Simulation
**Time:** ~15s | **Section:** Generative Video & World Models

**SAY:**
> We're witnessing a fundamental transformation in how AI systems understand and simulate our world. The breakthrough isn't just generating better videos—it's about building models that can predict, interact with, and reason about physical reality in real-time.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "This transformation is being driven by a major architectural shift that caught many by surprise..."

---

### [SLIDE 4] The Paradigm Shift: From Diffusion to Autoregressive Video
**Time:** ~1 min | **Section:** Generative Video & World Models

**SAY:**
> If you've been following video generation closely, you've noticed something remarkable happened between 2024 and 2025. We've seen a dramatic shift from diffusion-dominated approaches to autoregressive methods, and it's not just a trend—it's a fundamental rethinking of temporal modeling. The key insight is causal temporal generation, which enables frame-by-frame synthesis at unprecedented speeds, while scaling tokenizers across spacetime dimensions has allowed these models to surpass traditional continuous video approaches. What's particularly exciting is the integration of physics-conditioned controls, which dramatically improves both motion plausibility and fine-grained controllability.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "InfinityStar: Scalable Autoregressive Video Generation" (Yi Jiang, et al., ByteDance, 2025) [NeurIPS 2025 Presentation]
- Key insight: Autoregressive methods are outpacing diffusion for video generation through causal temporal modeling

**TRANSITION:** "The foundation for this shift actually began with a breakthrough in image generation..."

---

### [SLIDE 5] VAR: Coarse-to-Fine Next-Scale Prediction
**Time:** ~1 min | **Section:** Generative Video & World Models

**SAY:**
> VAR fundamentally reimagined autoregressive generation by replacing the traditional raster-scan next-token prediction with a much more intuitive coarse-to-fine next-scale approach. Yi Jiang and the ByteDance team developed a two-stage pipeline combining multi-scale tokenizers with GPT-style VQ transformers, and the results were striking—this became the first GPT-style autoregressive image model to actually surpass diffusion transformers in quality. The genius lies in predicting larger structures before fine details, which dramatically improves sampling efficiency and mirrors how humans naturally perceive and create visual content.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Visual Autoregressive Modeling: Scalable Image Generation via Next-Scale Prediction (VAR)" (Yi Jiang, et al., ByteDance, 2024) [NeurIPS 2024 Oral]
- URL: https://arxiv.org/abs/2404.02905
- Citations: ~500+
- Key insight: Next-scale prediction outperforms next-token prediction for visual generation

**TRANSITION:** "Building on VAR's success, the same team pushed this approach into video territory..."

---

### [SLIDE 6] InfinityStar: Autoregressive Video at Scale
**Time:** ~1 min | **Section:** Generative Video & World Models

**SAY:**
> InfinityStar represents the natural evolution of VAR into video, and it's delivering on the promise of scalable autoregressive video generation with dramatically improved temporal consistency. By applying the next-scale prediction paradigm to video tokens, the model achieves better motion modeling than traditional approaches, reaching competitive quality with diffusion models while enabling much faster sampling. Perhaps most impressively, it scales to significantly longer video sequences through efficient causal attention mechanisms, opening up possibilities for extended narrative generation that were previously computationally prohibitive.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "InfinityStar: Scalable Autoregressive Video Generation" (Yi Jiang, et al., ByteDance, 2025) [NeurIPS 2025 Presentation]
- Related papers: VAR (same team)
- Key insight: Next-scale prediction successfully extends to video with improved temporal consistency

**TRANSITION:** "Of course, making this paradigm shift practical requires sophisticated tooling and optimization..."

---

### [SLIDE 7] AR Video Tooling and Optimization
**Time:** ~1 min | **Section:** Generative Video & World Models

**SAY:**
> The autoregressive video revolution isn't just about new architectures—it's also about the ecosystem of tools that make these models practical. CausVid enables seamless conversion from bidirectional diffusion transformers to causal attention, while diffusion forcing provides a clever way to refine outputs from noise to clarity over time. MugVAE achieves an impressive 8x compression across time, height, and width dimensions, making large-scale training feasible, and perhaps most importantly, preference optimization is being used to post-train these models to penalize physical errors like object interpenetration—addressing one of the key challenges in realistic video synthesis.

**CONTEXT** (not spoken -- for presenter reference):
- Related papers: InfinityStar and associated tooling papers
- Key insight: Comprehensive tooling ecosystem is essential for practical AR video generation

**TRANSITION:** "This technical foundation is enabling ambitious industry applications like NVIDIA's Cosmos platform..."

---

### [SLIDE 8] Cosmos: NVIDIA's Physical AI Foundation
**Time:** ~1 min | **Section:** Generative Video & World Models

**SAY:**
> NVIDIA's Cosmos represents perhaps the most ambitious attempt yet to build a world foundation model specifically targeting physical AI applications. What sets Cosmos apart is its physics-aware training approach, which embeds realistic object dynamics and material properties directly into the model, enabling robust simulation-to-reality transfer for robotic manipulation and navigation. This isn't just about generating pretty videos—it's about creating a foundation for autonomous vehicles, robotics, and digital twin applications where physical accuracy is absolutely critical for real-world deployment.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Cosmos World Foundation Model for Physical AI" (Ming-Yu Liu, et al., NVIDIA, 2025) [NeurIPS 2025 Presentation]
- Workshop: World Models and Physical AI session
- Key insight: Physics-aware training enables practical applications in robotics and autonomous systems

**TRANSITION:** "Google DeepMind is taking a different but equally fascinating approach with real-time interaction..."

---

### [SLIDE 9] Genie 3: Real-Time World Simulation
**Time:** ~1 min | **Section:** Generative Video & World Models

**SAY:**
> Genie 3 from Google DeepMind pushes the boundaries of what's possible in real-time interactive world simulation, generating controllable environments from just a single input image. What's remarkable is how it supports action-conditioned video generation with consistent physics and object interactions, creating training environments for embodied agents without any manual scene creation. Steven Spencer and Philip Ball's work here is bridging a critical gap between simulation and reality, providing a foundation for training agents in complex, realistic environments that respond naturally to actions and interventions.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Genie 3: Real-Time Interactive World Simulation" (Steven Spencer, Philip J. Ball, et al., Google DeepMind, 2025) [NeurIPS 2025 Presentation]
- Session: World Models and Physical AI session
- Key insight: Real-time interactive simulation enables new paradigms for embodied AI training

**TRANSITION:** "These world simulation advances are fundamentally changing how we think about embodied AI..."

---

### [SLIDE 10] From Video to Action: World Models as Embodied Foundations
**Time:** ~1 min | **Section:** Generative Video & World Models

**SAY:**
> We're seeing world models evolve beyond video generation into true foundations for embodied reasoning. PlayerOne creates comprehensive egocentric world simulation specifically designed for embodied reasoning tasks, while WISA enables physics-aware text-to-video generation through sophisticated world modeling. These systems are successfully bridging the gap between traditional 2D vision and full 3D spatial understanding, providing the foundation for training agents in complex, realistic environments where they need to understand not just what they see, but how they can act and interact with their surroundings.

**CONTEXT** (not spoken -- for presenter reference):
- Presentation: "PlayerOne: Egocentric World Simulator"
- Related work: WISA and other embodied AI systems
- Key insight: World models are becoming foundations for embodied AI rather than just video generation tools

**TRANSITION:** "These embodied capabilities are setting the stage for the next major frontier: vision-language models that can truly reason about what they see..."

---

### [SLIDE 11] Reasoning Beyond Perception
**Time:** ~15s | **Section:** Next-Gen VLMs

**SAY:**
> We're now entering a fascinating era where vision-language models are moving far beyond simple image captioning or object detection. Today's next-generation VLMs are tackling complex reasoning tasks that require understanding relationships, making inferences, and even performing multi-step logical operations on visual content.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Section opener for advanced VLM capabilities
- Key insight: VLMs are evolving from perception to reasoning systems

**TRANSITION:** "Let me start with a concrete example of this unified multimodal approach..."

---

### [SLIDE 12] 4M: Unified Multimodal Masked Modeling
**Time:** ~1 min | **Section:** Next-Gen VLMs

**SAY:**
> The 4M framework from Dr. Amir Zamir's team represents a breakthrough in truly unified multimodal modeling. What's remarkable here is that 4M can perform any-to-any generation between completely different modalities - RGB images, depth maps, surface normals, semantic segmentation, and text captions. Through clever unified tokenization and masking strategies, a single model can take a depth map as input and generate a caption, or take text and produce a segmentation mask. This massively multimodal approach achieves strong performance while maintaining the flexibility to deploy across diverse understanding and generation tasks.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "4M: Massively Multimodal Masked Modeling" (Dr. Amir Zamir, et al., 2025) [NeurIPS 2025 Presentation]
- URL: https://4m.epfl.ch/
- Key insight: Unified tokenization enables any-to-any multimodal generation

**TRANSITION:** "This unified approach reflects a broader transformation happening across the VLM research landscape..."

---

### [SLIDE 13] VLMs: Research Growth and Reframing
**Time:** ~1 min | **Section:** Next-Gen VLMs

**SAY:**
> The numbers tell an incredible story - VLM papers have grown from just 16% of vision research in 2023 to a dominant 40% in 2025. But it's not just about quantity; we're seeing a fundamental reframing of how we think about visual AI. Classic perception tasks are being reconceptualized as instruction-following and multi-step reasoning challenges. Evaluation has shifted dramatically toward compositional reasoning, OCR capabilities, and grounded decision-making. Perhaps most importantly, there's been a strong community push toward open data and open weights, which is absolutely critical for reproducible progress in this rapidly evolving field.

**CONTEXT** (not spoken -- for presenter reference):
- Related papers: Learning Transferable Visual Models From Natural Language Supervision (CLIP) (Alec Radford et al., 2021) [ICML 2021]
- Key insight: VLM research has grown 2.5x and shifted focus from perception to reasoning
- Community trend: Emphasis on open science and reproducibility

**TRANSITION:** "One standout example of this open science approach is the Molmo project from AI2..."

---

### [SLIDE 14] Molmo: Open Vision-Language Excellence
**Time:** ~1 min | **Section:** Next-Gen VLMs

**SAY:**
> Molmo and Molmo 2 from Ranjit Krishna's team at AI2 beautifully demonstrate that open research can compete with - and often exceed - closed commercial systems. What sets Molmo apart isn't just its competitive performance against proprietary models, but its commitment to full reproducibility. They've released detailed training recipes, complete datasets, and comprehensive evaluation protocols. This kind of transparency is game-changing for the research community and proves that we don't need to choose between performance and openness.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Molmo & Molmo 2: Open Vision-Language Models" (Ranjit Krishna, et al. AI2, 2025) [NeurIPS 2025 Keynote]
- URL: https://molmo.ai/
- Related: CLIP foundation work
- Key insight: Open models can match proprietary performance with full reproducibility

**TRANSITION:** "Beyond traditional VLM capabilities, researchers are exploring sophisticated reasoning approaches like counterfactual analysis..."

---

### [SLIDE 15] Visual Understanding: Object Dependencies and Counterfactual Reasoning
**Time:** ~1 min | **Section:** Next-Gen VLMs

**SAY:**
> Visual Jenga introduces a fascinating approach to understanding visual scenes through counterfactual inpainting - essentially asking "what if this object wasn't here?" This moves us far beyond simple object detection toward understanding the complex web of relationships and dependencies between objects in a scene. By using counterfactual reasoning, these models can develop much more robust visual understanding through systematic exploration of 'what-if' scenarios, leading to deeper comprehension of scene-level interactions.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content: Visual Jenga counterfactual reasoning
- Key insight: Counterfactual analysis reveals object relationships and scene dependencies
- Methodological advance: Moving from detection to relational understanding

**TRANSITION:** "Another exciting direction is scaling up reinforcement learning for multimodal reasoning..."

---

### [SLIDE 16] Open Vision Reasoner: RL at Scale
**Time:** ~1 min | **Section:** Next-Gen VLMs

**SAY:**
> The Open Vision Reasoner project demonstrates the power of scaling reinforcement learning for multimodal tasks. Starting with Qwen2.5-VL-7B as a warm-start foundation, they ran multimodal RL training spanning nearly 1,000 steps - that's an enormous scale for this type of training. The results speak for themselves: 95.3% on MATH500, 51.8% on MathVision, and 54.6% on MathVerse. What's particularly compelling is how they successfully transferred linguistic cognitive behaviors into stronger multimodal reasoning competence, showing that reasoning skills can bridge modalities.

**CONTEXT** (not spoken -- for presenter reference):
- Model: Qwen2.5-VL-7B base model
- Training: ~1,000 step multimodal RL
- Performance: 95.3% MATH500, 51.8% MathVision, 54.6% MathVerse
- Key insight: Linguistic reasoning transfers to multimodal domains via RL

**TRANSITION:** "Taking a different approach, some researchers are focusing on direct pixel-space manipulation..."

---

### [SLIDE 17] Pixel-Space Reasoning: Acting on Evidence
**Time:** ~1 min | **Section:** Next-Gen VLMs

**SAY:**
> This pixel-space reasoning approach is particularly exciting because it enables VLMs to directly query and manipulate visual information rather than relying on intermediate text descriptions. The performance numbers are impressive - 84% on V* bench, 84% on InfographicsVQA, and 74% on TallyQA-Complex, which is notoriously challenging for counting tasks. By gathering information directly from specific image regions, these models reduce their reliance on potentially lossy caption intermediates and can perform more precise structural extraction and analysis.

**CONTEXT** (not spoken -- for presenter reference):
- Related: Segment Anything (SAM) foundation work (Alexander Kirillov et al., 2023) [ICCV 2023]
- Performance: 84% V* bench, 84% InfographicsVQA, 74% TallyQA-Complex
- Key insight: Direct pixel manipulation reduces caption dependency and improves precision

**TRANSITION:** "These advances in reasoning and manipulation naturally lead us to our next frontier - understanding and generating 3D spatial intelligence..."

---

### [SLIDE 18] Mastering Spatial Intelligence
**Time:** ~15s | **Section:** 3D & Spatial Intelligence

**SAY:**
> Moving from next-generation vision-language models, we now turn to one of the most fundamental challenges in computer vision: spatial intelligence. While VLMs have made remarkable progress in understanding images and text, their ability to reason about 3D space, spatial relationships, and geometric understanding remains a critical bottleneck.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Transition from VLMs to 3D understanding
- Key insight: Spatial reasoning is the next frontier for embodied AI systems

**TRANSITION:** "Let me start by explaining why 3D spatial reasoning has become such a critical focus area..."

---

### [SLIDE 19] Spatial Intelligence: Why 3D Matters
**Time:** ~1 min | **Section:** 3D & Spatial Intelligence

**SAY:**
> Spatial intelligence has emerged as the critical bottleneck for robotics, navigation, and embodied AI agents. The challenge isn't just about seeing objects—it's about understanding their relationships, measuring distances accurately, and reasoning about occlusions in 3D space. Current vision-language models often fall into shortcut learning, relying on semantic cues rather than genuine spatial understanding. The breakthrough comes from integrating depth information, point clouds, and explicit 3D computation directly into VLM pipelines, which consistently delivers benchmark gains when we ground language understanding in actual geometry.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Segment Anything (SAM)" (Alexander Kirillov, Eric Mintun, Nikhila Ravi, Hanzi Mao, et al., 2023) [ICCV 2023]
- Related work: Foundation for spatial understanding in segmentation
- Key insight: True spatial intelligence requires moving beyond 2D shortcut learning to genuine 3D geometric reasoning

**TRANSITION:** "Let me show you how SpatialReasoner tackles this challenge with explicit 3D representations..."

---

### [SLIDE 20] SpatialReasoner: Explicit Shared 3D Representations
**Time:** ~1 min | **Section:** 3D & Spatial Intelligence

**SAY:**
> SpatialReasoner introduces a novel architecture that shares explicit 3D representations across perception, computation, and reasoning stages. Rather than letting the model learn implicit spatial understanding, it maintains consistent 3D state throughout the entire pipeline. This approach delivers a remarkable 9.2% improvement over Gemini 2.0 on 3DSRBench by fundamentally separating geometric computation from language decoding. The key insight is that multi-stage reasoning becomes much more reliable when you have a consistent 3D representation that all components can reference and build upon.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "SpatialReasoner: 3D Spatial Reasoning for Vision-Language Models" (NeurIPS 2025 Paper) [NeurIPS 2025]
- Related papers: Baseline comparison with Gemini 2.0
- Key insight: Explicit 3D representations enable better generalization than implicit spatial learning

**TRANSITION:** "While SpatialReasoner focuses on explicit representations, SpatialThinker takes a different approach using reinforcement learning..."

---

### [SLIDE 21] SpatialThinker: Dense-Reward RL for 3D
**Time:** ~1 min | **Section:** 3D & Spatial Intelligence

**SAY:**
> SpatialThinker-7B demonstrates the power of dense spatial rewards in reinforcement learning for 3D reasoning. Instead of relying solely on sparse rewards or supervised fine-tuning, this approach provides continuous feedback during spatial reasoning tasks. The results are striking: it nearly doubles the base-model performance gains compared to sparse RL, achieving +6.5% versus just +3.6%. Across six spatial understanding benchmarks, SpatialThinker matches or even surpasses GPT-4o performance, showing that targeted RL training can dramatically improve spatial intelligence in much smaller models.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "SpatialThinker" referenced in NeurIPS 2025 materials
- Baseline comparisons: GPT-4o, supervised fine-tuning, sparse RL
- Key insight: Dense spatial rewards are far more effective than sparse rewards for 3D reasoning tasks

**TRANSITION:** "Of course, training these models requires high-quality datasets that avoid semantic shortcuts—which brings us to Surprise3D..."

---

### [SLIDE 22] Surprise3D: Enforcing Genuine Spatial Understanding
**Time:** ~1 min | **Section:** 3D & Spatial Intelligence

**SAY:**
> Surprise3D addresses a fundamental problem in spatial reasoning evaluation: models often cheat by using semantic cues rather than genuine spatial understanding. This dataset provides over 200,000 vision-language pairs across 900+ detailed ScanNet++ scenes, covering 2,800 unique object classes for rich indoor compositionality. The crucial innovation is the 89,000+ human spatial queries that were deliberately crafted without object names, forcing models to rely on actual spatial relationships rather than semantic shortcuts. This design philosophy is essential for measuring true spatial intelligence.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Surprise3D Dataset" (NeurIPS 2025 Paper) [NeurIPS 2025]
- Dataset: Built on ScanNet++ v2 scenes
- Related work: Addresses shortcut learning problem in spatial reasoning
- Key insight: Removing object names from queries forces genuine spatial reasoning

**TRANSITION:** "While Surprise3D provides better evaluation, SD-VLM shows how to encode depth information for improved spatial measurement..."

---

### [SLIDE 23] SD-VLM: Depth-Encoded Spatial Measurement
**Time:** ~1 min | **Section:** 3D & Spatial Intelligence

**SAY:**
> SD-VLM tackles spatial measurement by directly encoding depth information into vision-language models, moving beyond traditional 2D visual cues. The approach achieves state-of-the-art results on MSMU-Bench with remarkable performance gaps: outperforming GPT-4o by 26.91% and the much larger Intern-VL3-78B by 25.56%. What's particularly impressive is the strong transfer performance—SD-VLM shows consistent gains on Q-Spatial and SpatialRGPT-Bench evaluations, demonstrating that depth encoding creates genuinely more spatially aware models rather than just optimizing for specific benchmarks.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "SD-VLM: Depth-Encoded Vision-Language Models" (NeurIPS 2025 Paper) [NeurIPS 2025]
- GitHub: https://github.com/cpystan/SD-VLM
- Benchmarks: MSMU-Bench, Q-Spatial, SpatialRGPT-Bench
- Key insight: Direct depth encoding enables better spatial generalization than learning from 2D cues alone

**TRANSITION:** "The success of depth-encoded models depends critically on high-quality depth estimation, which brings us to recent advances in generative and event-based approaches..."

---

### [SLIDE 24] Depth Estimation: Generative and Event-Based
**Time:** ~1 min | **Section:** 3D & Spatial Intelligence

**SAY:**
> Accurate depth estimation has become the foundation for spatial intelligence systems, and we're seeing major breakthroughs in both generative and event-based approaches. Generative methods using diffusion models now produce pixel-perfect monocular depth while avoiding the flying-pixel artifacts that plagued earlier techniques, achieving best-in-class performance across five standard benchmarks. Meanwhile, DERD-Net leverages event cameras to reduce stereo mean absolute error by at least 42%, providing much higher-quality point clouds for downstream 3D reasoning and mapping applications. These advances in depth quality directly translate to better spatial understanding capabilities.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content covering depth estimation advances
- Techniques: Diffusion-based generative depth, event-based stereo with DERD-Net
- Key insight: High-quality depth estimation is fundamental to all downstream spatial intelligence tasks

**TRANSITION:** "With better depth estimation enabling richer 3D representations, we can now tackle gigascale 3D generation with Direct3D-S2..."

---

### [SLIDE 25] Direct3D-S2: Gigascale 3D Generation
**Time:** ~1 min | **Section:** 3D & Spatial Intelligence

**SAY:**
> Direct3D-S2 breaks through the computational barriers that have limited volumetric 3D generation to small scales. By processing sparse volumes with Sparse Spatial Attention, it handles massive 3D token sets efficiently—speeding up forward passes by 3.9× and backward passes by an impressive 9.6×. The practical impact is transformative: you can now train on 1024³ volumes using just 8 GPUs, far below the typical computational requirements. This enables volumetric generation well beyond the 256³ regimes that were previously constrained by compute limits, opening up entirely new possibilities for large-scale 3D content creation.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Direct3D-S2" referenced in NeurIPS 2025 materials
- Technical approach: Sparse Spatial Attention (SSA) for large 3D volumes
- Key insight: Sparse attention mechanisms can make gigascale 3D generation computationally tractable

**TRANSITION:** "Finally, let's look at how Point Transformers have evolved to handle these large-scale spatial intelligence workloads more efficiently..."

---

### [SLIDE 26] Point Transformers: Speed and Memory Breakthroughs
**Time:** ~1 min | **Section:** 3D & Spatial Intelligence

**SAY:**
> The evolution from Point Transformer V1 to V3 represents a remarkable journey in making spatial intelligence workloads practical at scale. PTv3 achieves a 3.3× speedup while simultaneously reducing memory consumption by 10.2×—a rare combination of improvements that makes point cloud processing feasible for much larger scenes and denser inputs. The Sonata variant demonstrates the quality gains, reaching 72.5% performance and outperforming both DINOv2 and ScanNet baselines. This combination of efficiency and accuracy advances makes point-cloud segmentation practical for real-world spatial intelligence applications that were previously computationally prohibitive.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Point Transformer V3 (PTv3)" (NeurIPS 2025 Presentation) [NeurIPS 2025]
- Evolution: PTv1 → PTv2 → PTv3 with consistent efficiency improvements
- Benchmarks: Sonata results, DINOv2 comparison, ScanNet baselines
- Key insight: Efficiency improvements in foundational architectures enable practical deployment of spatial intelligence systems

**TRANSITION:** "These advances in 3D and spatial intelligence are impressive, but they raise important questions about computational efficiency—which leads us to our next section on Efficient Architectures..."

---

### [SLIDE 27] Architecting Efficient Vision
**Time:** ~15s | **Section:** Efficient Architectures

**SAY:**
> Moving from 3D understanding to practical deployment, we now face the critical challenge of efficiency. While Vision Transformers have revolutionized computer vision, their computational demands often make them impractical for real-world applications where speed, memory, and power consumption matter as much as accuracy.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The heart of this efficiency challenge lies in the quadratic scaling of attention mechanisms..."

---

### [SLIDE 28] The Compute Bottleneck: Strategies for ViT Efficiency
**Time:** ~1 min | **Section:** Efficient Architectures

**SAY:**
> The fundamental issue with Vision Transformers, as established in Dosovitskiy's foundational ViT paper, is that attention scales quadratically with the number of tokens. This creates a severe bottleneck when processing high-resolution images or long sequences. The key insight is that we need to reduce tokens and enable adaptive computation without destroying the rich representations that make transformers so powerful. When done right, these optimizations don't just save compute—they actually enable entirely new capabilities like processing ultra-high-resolution imagery and handling long visual contexts that were previously impossible.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale" (Dosovitskiy et al., 2021) [ICLR]
- Key insight: Quadratic token-length scaling is the primary computational barrier for ViTs

**TRANSITION:** "One promising approach tackles this through frequency-aware token reduction..."

---

### [SLIDE 29] Frequency-Aware Token Reduction
**Time:** ~1 min | **Section:** Efficient Architectures

**SAY:**
> Frequency-aware token reduction takes advantage of the fact that not all visual information is equally important—by analyzing the frequency domain, we can intelligently prune tokens while preserving the most informative components. The critical innovation here is avoiding rank collapse, which has plagued previous pruning methods. When you aggressively reduce tokens but maintain the representation rank, you get the best of both worlds: dramatic efficiency gains without sacrificing the fine-grained detail recognition that makes Vision Transformers so effective. This approach works as a drop-in replacement, making it immediately applicable across different vision tasks.

**CONTEXT** (not spoken -- for presenter reference):
- Related to: Vision Transformer efficiency research building on Dosovitskiy et al.'s ViT foundation
- Key insight: Frequency-domain analysis enables intelligent token pruning without rank collapse

**TRANSITION:** "Another path to efficiency involves rethinking the entire architecture from the ground up..."

---

### [SLIDE 30] FAT: Lightweight Fully Adaptive Transformers
**Time:** ~1 min | **Section:** Efficient Architectures

**SAY:**
> Fully Adaptive Transformers, or FAT, demonstrate that you can achieve impressive accuracy with remarkably small models. FAT-B0 reaches 77.6% Top-1 accuracy using only 4.5 million parameters and just 0.7 GFLOPs—that's comparable to the most efficient ConvNets but with transformer benefits. What's particularly striking is the +0.7 AP improvement over EdgeViT-XXS on COCO detection and segmentation, proving that smart architectural choices can outperform simple parameter reduction. This represents a fundamental shift toward accuracy-per-compute optimization rather than just raw accuracy maximization.

**CONTEXT** (not spoken -- for presenter reference):
- Related papers: Building on ResNet efficiency principles and ViT architectures
- Key insight: Adaptive transformers can compete with efficient ConvNets at very low parameter counts

**TRANSITION:** "Sometimes efficiency means being smarter about where you look, not just how you process..."

---

### [SLIDE 31] LookWhere: Selector-Extractor Adaptive Compute
**Time:** ~1 min | **Section:** Efficient Architectures

**SAY:**
> LookWhere introduces a clever selector-extractor paradigm that fundamentally changes how we think about processing high-resolution images. Instead of processing the entire high-resolution input, a lightweight selector identifies regions of interest, and only those areas get processed by the high-resolution extractor. This achieves a remarkable 17× reduction in FLOPs and 4× speedup while maintaining accuracy on challenging tasks like traffic sign recognition. The beauty is that it mimics human visual attention—we don't process every pixel equally, so why should our models?

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Selective processing mimics biological attention mechanisms for computational efficiency

**TRANSITION:** "Beyond selective processing, we can also make networks dynamically adjust their own complexity..."

---

### [SLIDE 32] AC-ViT: Auto-Compressing Transformer Networks
**Time:** ~1 min | **Section:** Efficient Architectures

**SAY:**
> Auto-Compressing Vision Transformers offer an elegant solution for variable computational budgets—they automatically use only half their layers during inference while matching the performance of full Residual ViTs. This 50% reduction in active network usage happens without any manual architecture redesign, making it incredibly practical for deployment scenarios where computational demands fluctuate. Think of cloud services that need to handle varying loads, or mobile applications where battery life matters—AC-ViT provides elastic latency scaling that adapts to real-world constraints.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: Related to "Deep Residual Learning for Image Recognition" (He et al., 2016) [CVPR]
- Key insight: Networks can dynamically adjust their own computational complexity during inference

**TRANSITION:** "For deployment efficiency, quantization remains one of the most practical approaches..."

---

### [SLIDE 33] Mix-QViT: Post-Training Quantization Gains
**Time:** ~1 min | **Section:** Efficient Architectures

**SAY:**
> Mix-QViT demonstrates that post-training quantization can work exceptionally well for Vision Transformers, achieving strong results at 3-6 bits across ViT, DeiT, and Swin architectures. What makes this particularly valuable is that it works across the full spectrum of vision tasks—classification, detection, and segmentation—without requiring expensive retraining. The mixed-bit precision support means you can fine-tune the accuracy-throughput balance for specific hardware constraints, making it immediately deployable in production environments where training resources are limited.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Post-training quantization enables hardware-efficient deployment without architectural changes

**TRANSITION:** "Efficiency also opens up new possibilities for how we approach fundamental tasks like segmentation..."

---

### [SLIDE 34] Segmentation: Backbone-Level Native Grouping
**Time:** ~1 min | **Section:** Efficient Architectures

**SAY:**
> Native Segmentation ViT represents a paradigm shift by building segmentation directly into the backbone through stacked grouping layers across all stages. Instead of treating segmentation as a post-processing step, the model naturally produces hierarchical segmentations during feature extraction itself. This enables impressive zero-shot segmentation capabilities without ever seeing mask supervision during training. It's a fundamental reconceptualization—segmentation becomes an emergent property of the representation rather than a separate task requiring additional computation.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Segmentation can emerge as a native backbone property rather than requiring post-hoc processing

**TRANSITION:** "For structured segmentation tasks, attention patterns themselves can be redesigned..."

---

### [SLIDE 35] PPMA: Polyline Path Masked Attention
**Time:** ~1 min | **Section:** Efficient Architectures

**SAY:**
> Polyline Path Masked Attention tackles the challenge of capturing structured long-range context without the computational overhead of dense global attention. On ADE20K, PPMA variants achieve 48.7%, 51.1%, and 52.3% mIoU, consistently outperforming RMT models by 0.7%, 1.3%, and 0.3% respectively. The key insight is that many visual structures follow predictable patterns—roads, boundaries, architectural elements—and polyline masking lets the model focus its attention along these meaningful paths rather than attending to every possible pixel pair.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Structured attention patterns can improve segmentation quality without dense global computation

**TRANSITION:** "When we push to extreme resolutions, efficiency becomes even more critical..."

---

### [SLIDE 36] SHF: Efficient 64K² Medical Segmentation
**Time:** ~1 min | **Section:** Efficient Architectures

**SAY:**
> Sparse Hierarchical Features, or SHF, enables processing at truly extreme resolutions—we're talking 64K² images—while retrofitting into existing ViT architectures without fundamental changes. On pathology whole slide images, SHF delivers either 3-32× speedup or 2.95%-7.03% Dice improvement, which is transformative for medical workflows that require cellular-level detail. This addresses a real clinical need where pathologists work with gigapixel images but computational constraints have traditionally forced destructive downsampling that loses diagnostic information.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Hierarchical sparse processing enables extreme resolution analysis for medical applications

**TRANSITION:** "Finally, efficiency gains are also revolutionizing multimodal applications..."

---

### [SLIDE 37] Token Efficiency and Diffusion VLMs
**Time:** ~1 min | **Section:** Efficient Architectures

**SAY:**
> The final frontier of efficiency involves making vision-language models smarter about resource allocation. VisionThink uses reinforcement learning to dynamically compress visual tokens, dramatically reducing computation on simple samples while preserving complex reasoning capabilities like OCR. Meanwhile, diffusion-based VLMs like LaViDa offer controllable speed-quality tradeoffs, surpassing Open-LLaVA-Next-8B by 4.1 CIDEr points on COCO while achieving 1.92× speedup. These approaches recognize that not every input requires the same computational budget—efficiency comes from matching computational effort to task complexity.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Dynamic resource allocation based on input complexity optimizes efficiency in multimodal models

**TRANSITION:** "These efficiency innovations set the stage for understanding the foundational principles that make modern vision systems possible..."

---

### [SLIDE 38] Foundations and Frontiers
**Time:** ~15s | **Section:** Foundations & Applications

**SAY:**
> Now let's turn to the foundations that underpin modern visual AI and explore some fascinating applications. We'll see how self-supervised learning has revolutionized feature learning, how transformers have transformed object detection, and witness specialized models tackling real-world scientific challenges.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with one of the most influential self-supervised vision models of recent years..."

---

### [SLIDE 39] DINOv2: Self-Supervised Vision Foundation
**Time:** ~1 min | **Section:** Foundations & Applications

**SAY:**
> DINOv2 from Meta AI represents a breakthrough in self-supervised visual learning, proving that we can learn incredibly robust features without any labels whatsoever. By training on over 142 million curated images using self-distillation, this model achieves remarkable performance across classification, segmentation, and depth estimation tasks. What's particularly striking is how DINOv2 establishes a new paradigm for vision foundation models that's completely independent of language supervision, unlike the multimodal approaches we've been seeing.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "DINOv2: Learning Robust Visual Features without Supervision" (Maxime Oquab, Timothee Darcet, et al., 2024) [CVPR]
- Key insight: Self-supervised visual learning can rival supervised methods without any labels
- Citations: ~3,000+

**TRANSITION:** "While DINOv2 excels at learning general visual features, let's look at a model designed for universal segmentation..."

---

### [SLIDE 40] SAM: Universal Image Segmentation
**Time:** ~1 min | **Section:** Foundations & Applications

**SAY:**
> The Segment Anything Model, or SAM, has truly lived up to its ambitious name by enabling zero-shot segmentation across virtually any visual domain. What makes SAM remarkable isn't just its training on over 1 billion masks, but its promptable architecture that accepts points, boxes, and text as input. The real magic happens in its generalization - SAM works beautifully on medical images, satellite imagery, and microscopy data without any fine-tuning, establishing the foundation model paradigm for dense prediction tasks beyond just generation.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Segment Anything (SAM)" (Alexander Kirillov, Eric Mintun, et al., 2023) [ICCV]
- Citations: ~8,000+
- Key insight: Promptable segmentation achieves remarkable zero-shot generalization across domains

**TRANSITION:** "Segmentation is just one aspect of visual understanding - let's examine how object detection has evolved..."

---

### [SLIDE 41] Object Detection: From YOLO to DETR
**Time:** ~1 min | **Section:** Foundations & Applications

**SAY:**
> Object detection has witnessed a fascinating evolution from the single-stage approaches like YOLO and SSD that prioritized speed, to the transformer revolution embodied by DETR. DETR fundamentally changed the game by treating detection as an end-to-end set prediction problem, eliminating the hand-crafted components that had dominated the field. The subsequent Deformable DETR addressed key efficiency and convergence issues, and together they've established detection as the canonical testbed for transformers replacing traditional hand-engineered pipelines.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "End-to-End Object Detection with Transformers (DETR)" (Nicolas Carion, et al., 2020) [ECCV]
- Related approaches: YOLO, SSD, Deformable DETR
- Citations: ~15,000+
- Key insight: Transformers enable end-to-end detection without hand-crafted components

**TRANSITION:** "To appreciate this transformation, let's first revisit the two-stage detection paradigm that dominated for years..."

---

### [SLIDE 42] Historical Context: The Legacy of Two-Stage Detection
**Time:** ~1 min | **Section:** Foundations & Applications

**SAY:**
> Faster R-CNN deserves recognition as the backbone of practical object detection for nearly a decade. By introducing the Region Proposal Network, it unified object detection into an elegant two-stage process - first generating proposals, then classifying and refining them. Achieving 5-17 FPS on PASCAL VOC datasets might sound modest today, but it enabled the first practical deployments in autonomous driving and surveillance. This two-stage paradigm became so dominant that it took the transformer revolution to finally challenge its supremacy.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks" (Shaoqing Ren, Kaiming He, et al., 2015) [NeurIPS]
- Citations: ~60,000+
- Key insight: Two-stage detection with RPN enabled practical real-world deployment

**TRANSITION:** "Now let's see how DETR completely reimagined this established paradigm..."

---

### [SLIDE 43] DETR: Transformer Object Detection
**Time:** ~1 min | **Section:** Foundations & Applications

**SAY:**
> DETR's elegance lies in its simplicity - by eliminating components like non-maximum suppression and anchor generation, it reduced object detection to a clean set prediction problem with bipartite matching loss. But DETR offers more than just cleaner code; its self-attention mechanisms enable direct reasoning about object relationships in ways that traditional detectors simply couldn't achieve. This breakthrough has inspired an entire family of detection transformers that now achieve state-of-the-art results on COCO and other benchmarks, fundamentally changing how we think about detection.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "End-to-End Object Detection with Transformers (DETR)" (Nicolas Carion, et al., 2020) [ECCV]
- Citations: ~15,000+
- Key insight: Set prediction with self-attention enables end-to-end detection and object relationship reasoning

**TRANSITION:** "While these foundation models excel at general visual tasks, let's explore how specialization can unlock domain-specific capabilities..."

---

### [SLIDE 44] BioCLIP2: Specialized Foundation Models
**Time:** ~1 min | **Section:** Foundations & Applications

**SAY:**
> BioCLIP2 demonstrates the power of domain specialization in foundation models, creating a vision system specifically designed for biological and ecological imagery. By training on millions of species observations with rich taxonomic and phylogenetic structure, it achieves superior performance on biodiversity monitoring and species identification compared to general-purpose alternatives. This work represents an important trend - while general foundation models are incredibly powerful, there's immense value in creating specialized models that deeply understand specific domains and their unique challenges.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "BioCLIP2: Vision Foundation Model for the Tree of Life" (Tanya Berger-Wolf, et al., 2025) [NeurIPS]
- Session: AI for Science: Imageomics
- Key insight: Domain-specific foundation models can outperform general-purpose alternatives in specialized tasks

**TRANSITION:** "These applications showcase the remarkable capabilities of modern visual models, but let's now turn to some critical analysis of where the field stands and what challenges remain..."

---

### [SLIDE 45] Exposing Critical Gaps
**Time:** ~15s | **Section:** Critical Analysis

**SAY:**
> Now let's shift our perspective and examine the critical gaps and limitations that remain in visual models today. While we've seen impressive progress, honest evaluation reveals significant shortcomings that the field must address.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with how we actually measure progress in this rapidly evolving field..."

---

### [SLIDE 46] Evaluation and Benchmarking: Measuring Progress
**Time:** ~1 min | **Section:** Critical Analysis

**SAY:**
> The challenge of properly evaluating visual models has become increasingly complex, especially for video generation systems. PAI-Bench provides a structured framework with three core tasks: Predict, Transfer, and Reason. What's particularly insightful is how we score prediction tasks using both quality and domain metrics on conditional inputs, measure transfer capabilities through consistency and diversity from edge and depth cues, and critically test reasoning using video QA accuracy to separate genuine understanding from mere generation capability.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Evaluation frameworks must distinguish generation quality from understanding capability

**TRANSITION:** "But even with better benchmarks, we're discovering that our models remain largely black boxes..."

---

### [SLIDE 47] VLM Interpretability: Sparse Features and Mechanistic Understanding
**Time:** ~1 min | **Section:** Critical Analysis

**SAY:**
> The interpretability challenge in vision-language models is profound, but sparse autoencoders are beginning to reveal monosemantic features within VLM representations. This represents a crucial shift from treating these systems as black boxes to developing mechanistically understood models. Feature disentanglement isn't just an academic exercise—it enables better debugging and alignment of multimodal systems, which becomes critical as we deploy these models in real-world applications.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Interpretability is essential for reliable deployment of VLMs

**TRANSITION:** "Speaking of deployment concerns, let's examine some fundamental reasoning failures we've uncovered..."

---

### [SLIDE 48] VLM Limitations: Tunnel Vision and Bias
**Time:** ~1 min | **Section:** Critical Analysis

**SAY:**
> The performance gaps we're seeing are frankly shocking—while humans achieve 82.3% accuracy on multimodal reasoning tests, our best models barely exceed random chance at 25.8%. These tunnel-vision failures reveal that VLM success is often language-driven rather than truly grounded in visual understanding. This connects back to the foundational work on CLIP, where despite impressive zero-shot capabilities, we're now discovering that models exploit semantic shortcuts and prompt leakage rather than developing genuine multimodal reasoning.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Learning Transferable Visual Models From Natural Language Supervision (CLIP)" (Alec Radford, Jong Wook Kim, Chris Hallacy, Aditya Ramesh, et al., 2021) [ICML 2021]
- Key insight: Current VLMs rely on language shortcuts rather than visual grounding

**TRANSITION:** "These reasoning failures become even more pronounced when we move to video understanding..."

---

### [SLIDE 49] Video Understanding: Hallucination Detection and Mitigation
**Time:** ~1 min | **Section:** Critical Analysis

**SAY:**
> The VideoHallu benchmark has exposed systematic hallucination patterns in video VLMs that differ significantly from static image tasks. When we probe these models with synthetic video understanding tasks, we uncover fundamental temporal reasoning failures that suggest these systems aren't truly processing temporal dynamics. The hallucination patterns in video are particularly concerning because they often appear coherent and plausible, making them harder to detect than obvious errors in static image analysis.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Video hallucinations are more complex and dangerous than static image errors

**TRANSITION:** "These temporal reasoning gaps deserve closer examination..."

---

### [SLIDE 50] Temporal Reasoning: Video Understanding Gaps
**Time:** ~1 min | **Section:** Critical Analysis

**SAY:**
> The Vinoground benchmark reveals that VLMs fail at basic temporal counterfactual reasoning, even in short video sequences. What's particularly telling is that current models rely almost entirely on static visual cues rather than temporal dynamics—they're essentially treating video as a collection of independent frames rather than understanding the sequential relationships that define temporal reasoning.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: VLMs lack fundamental temporal understanding, treating video as static frames

**TRANSITION:** "This problem compounds when we consider longer visual contexts..."

---

### [SLIDE 51] Long-Context Vision: Scaling Beyond Single Images
**Time:** ~1 min | **Section:** Critical Analysis

**SAY:**
> MMLongBench evaluation reveals that current VLMs struggle dramatically with long-range visual dependencies and extended visual contexts. The architectural limitations become apparent when models that perform well on single images completely fail to maintain coherence across extended visual inputs. This isn't just a scaling problem—it suggests fundamental gaps in how we design architectures for persistent visual understanding.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Current architectures fundamentally lack long-range visual coherence capabilities

**TRANSITION:** "Beyond these technical limitations, we face equally important challenges around safety and alignment..."

---

### [SLIDE 52] VLM Safety and Alignment: Beyond Technical Performance
**Time:** ~1 min | **Section:** Critical Analysis

**SAY:**
> The MORALISE benchmark reveals that VLMs show deeply inconsistent ethical decision-making across visual scenarios, highlighting a critical gap between technical capability and human value alignment. As these models become more capable, this alignment challenge becomes more urgent—we need systems that don't just perform well on benchmarks but make decisions that align with human values across diverse visual contexts.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Related sessions: MMU-RAGent competition presentation
- Key insight: Technical progress must be coupled with ethical alignment for safe deployment

**TRANSITION:** "These critical gaps point toward the research directions and solutions we need to pursue going forward..."

---

### [SLIDE 53] The Path Forward
**Time:** ~15s | **Section:** Closing

**SAY:**
> So where do we go from here? The landscape of visual models has shifted dramatically in 2025, and the opportunities ahead are both exciting and challenging. We've seen breakthrough after breakthrough, but the real question is how we build on this momentum.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me crystallize the key changes that define this pivotal year..."

---

### [SLIDE 54] Key Takeaways: What Changed in 2025
**Time:** ~1 min | **Section:** Closing

**SAY:**
> Five fundamental shifts define 2025 in visual AI. First, next-scale prediction has revolutionized autoregressive models, making them faster and superior to diffusion transformers. Second, multimodal reasoning has exploded - VLM papers now represent 40% of our field's output, a remarkable surge from just a few years ago. Third, we're finally confronting the language-dominant bias that has plagued vision-language models, with stricter visual reasoning tests exposing tunnel vision. Fourth, grounding reasoning in 3D and depth isn't just nice-to-have anymore - it's delivering 9 to 27% gains over strong baselines. And finally, efficiency breakthroughs through adaptive tokens, depth optimization, and quantization are achieving 3 to 17x speedups without sacrificing quality.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Learning Transferable Visual Models From Natural Language Supervision (CLIP)" (Alec Radford, Jong Wook Kim, Chris Hallacy, Aditya Ramesh, et al., 2021) [ICML 2021]
- Key insight: CLIP's foundation enabled the multimodal reasoning explosion we see today
- Metrics: VLM papers at 40% of output, 9-27% gains from 3D grounding, 3-17x efficiency improvements

**TRANSITION:** "But understanding what changed is only half the story - we need to anticipate what's coming next..."

---

### [SLIDE 55] Future Directions: Open Models and Scaling
**Time:** ~1 min | **Section:** Closing

**SAY:**
> Looking ahead, several developments will shape our field. Molmo 2 is poised to become the first fully open video-language model, finally giving researchers the reproducible foundation we've been waiting for - as highlighted in AI2's keynote presentation. TrajViT's grounded video tokenization approach is likely to become our next evaluation bottleneck, challenging how we measure video understanding. One Diffusion promises to unify multiple vision tasks under a single video diffusion system, potentially simplifying our increasingly fragmented toolkit. We desperately need benchmarks that resist shortcuts and actually measure physical and spatial correctness. And perhaps most importantly, we must scale 3D generation and perception using sparsity-aware architectures - the computational demands are immense, but the potential is transformative.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Molmo & Molmo 2: Open Vision-Language Models" (Ranjit Krishna, et al. (AI2)) [NeurIPS 2025 Keynote]
- Workshop/session: NeurIPS 2025 Keynote: "Making a Video-Language Model" (Speaker: Ranjit Krishna)
- Key insight: First fully open video-language model enabling reproducible research
- Related trends: TrajViT tokenization, One Diffusion unification, sparsity-aware scaling

**TRANSITION:** "As we wrap up today's journey through the visual models landscape, the message is clear..."
