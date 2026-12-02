# 06 Visual Models at NeurIPS 2025

<!--
REFLOW_PASS: 2026-02-07T04:44:39.523543
GENERATED: 2026-02-07T03:37:07.015976
TOPIC: 06_visual_models
GENERATOR: enrich_hyperlinks_hybrid.py (Pass 4.5)
-->

---


COHERENCE_SCORE: 8

---

## Slide 1: Executive Summary: NeurIPS 2025 Vision


- Shift paradigm to multi-scale next-scale prediction, improving speed and fidelity
- Expand VLM research share from 16% (2023) to 40% (2025)
- Advance video generation via autoregressive models surpassing diffusion transformers
- Improve spatial intelligence using explicit 3D representations, boosting benchmarks by 9–27%
- Reduce compute with adaptive tokens, achieving 3–17× efficiency gains

<!--
ORIGINAL_NUM: 1
SECTION: Opening
SLIDE_TYPE: content
SOURCE_REFS: Visual Models at NeurIPS 2025: Deep Analysis, What Makes a Good Video: Next Practices in Video Generation and Evaluation, Vision Language Models: A Survey of 26K Papers, NeurIPS 2025 papers: SpatialReasoner, SD-VLM, LookWhere
FIGURE_NEED: one-slide landscape map connecting six themes and headline metrics
SPEAKER_NOTES: Frame 2025 as a consolidation year: generation moves to autoregressive, reasoning moves to multimodal, and efficiency becomes first-class. Emphasize the core shift from sequential next-token to coarse-to-fine next-scale prediction.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 2: Agenda


- Scaling World Simulation
- Reasoning Beyond Perception
- Mastering Spatial Intelligence
- Architecting Efficient Vision
- Foundations and Frontiers
- Exposing Critical Gaps

<!--
SLIDE_TYPE: agenda
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 3: Scaling World Simulation


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Generative Video & World Models
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 4: The Paradigm Shift: From Diffusion to Autoregressive Video


- Observe transition from diffusion dominance pre-2024 to AR surge in 2025
- Adopt causal temporal generation to enable fast frame-by-frame synthesis
- Scale tokenizers across spacetime dimensions to surpass continuous video models
- Add physics-conditioned controls to improve motion plausibility and controllability

<!--
ORIGINAL_NUM: 2
SECTION: Generative Video & World Models
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: What Makes a Good Video: Next Practices in Video Generation and Evaluation, Autoregressive Models Beyond Language, Force Prompting (arXiv:2505.19386)
FIGURE_NEED: timeline chart: diffusion era → AR era; overlay key methods
SPEAKER_NOTES: Position video as the most visible shift in generative modeling. The year’s message: causal, tokenized, scalable AR pipelines are now competitive or better than diffusion-first approaches.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 5: VAR: Coarse-to-Fine Next-Scale Prediction


- Replace raster-scan next-token prediction with coarse-to-fine next-scale prediction
- Use two-stage pipeline: multi-scale tokenizer then [GPT-style](https://arxiv.org/abs/2404.02905) VQ transformer
- Achieve first GPT-style AR image models surpassing diffusion transformers
- Improve sampling efficiency by predicting larger structures before fine details


*Figure from "Visual Autoregressive Modeling: Scalable Image Generation via Next-Scale Prediction (VAR)", not reproduced in this release.*
*Figure 1: Comparison of three autoregressive generative modeling paradigms. (a) Text AR transform...*
<!--
ORIGINAL_NUM: 3
SECTION: Generative Video & World Models
SLIDE_TYPE: content
SOURCE_REFS: What Makes a Good Video: Next Practices in Video Generation and Evaluation, [VAR](https://arxiv.org/abs/2404.02905): Scalable Image Generation via Next-Scale Prediction (PDF)
FIGURE_NEED: multi-scale pyramid showing next-scale predictions and VQ token flow
FIGURE_ADDED: assets/figures/slide_05/figure_03_page2.png
SPEAKER_NOTES: Explain VAR as the conceptual centerpiece: it changes what 'next token' means. Coarse-to-fine prediction reduces error accumulation and aligns better with image structure.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 6: InfinityStar: Autoregressive Video at Scale


- InfinityStar demonstrates scalable autoregressive video generation with improved temporal consistency
- Apply next-scale prediction paradigm to video tokens for better motion modeling
- Achieve competitive quality with diffusion models while enabling faster sampling
- Scale to longer video sequences through efficient causal attention mechanisms

<!--
ORIGINAL_NUM: 34
SECTION: Generative Video & World Models
SOURCE: Paper #8: InfinityStar (ByteDance)
FIGURE_NEED: timeline chart
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 7: AR Video Tooling and Optimization


- Convert bidirectional diffusion transformers to causal attention with CausVid
- Apply diffusion forcing to refine outputs from noise to clarity over time
- Compress videos 8× in time, height, width using MugVAE for scalable training
- Post-train with preference optimization to penalize physical errors like interpenetration

<!--
ORIGINAL_NUM: 4
SECTION: Generative Video & World Models
SLIDE_TYPE: content
SOURCE_REFS: What Makes a Good Video: Next Practices in Video Generation and Evaluation, Autoregressive Models Beyond Language
FIGURE_NEED: pipeline diagram: tokenizer/vae → causal transformer → post-training stages
SPEAKER_NOTES: Tie together practical enablers: causal attention for generation, compression for training feasibility, and post-training for physical realism. Emphasize that performance now depends as much on tooling as on architectures.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 8: Cosmos: NVIDIA's Physical AI Foundation


- [Cosmos](https://developer.nvidia.com/cosmos) World Foundation Model targets physical AI with world-scale video understanding
- Integrate physics-aware training for realistic object dynamics and material properties
- Enable simulation-to-reality transfer for robotic manipulation and navigation
- Provide foundation for autonomous vehicles, robotics, and digital twin applications


*Figure from "Cosmos World Foundation Model for Physical AI", not reproduced in this release.*
*Figure N: Schematic of a video tokenization pipeline in which an input video is compressed by a t...*
<!--
ORIGINAL_NUM: 36
SECTION: Generative Video & World Models
SOURCE: Paper #10: Cosmos World Foundation Model (NVIDIA)
FIGURE_NEED: architecture diagram
FIGURE_ADDED: assets/figures/slide_08/figure_06_page11.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 9: Genie 3: Real-Time World Simulation


- [Genie 3](https://deepmind.google/discover/blog/genie-2-a-large-scale-foundation-world-model/) enables real-time interactive world simulation from single images
- Generate controllable environments for training embodied agents without manual scene creation
- Support action-conditioned video generation for consistent physics and object interactions
- Bridge gap between simulation and reality for robotics and autonomous systems


*Figure from "Segment Anything (SAM)", not reproduced in this release.*
*Figure 1: Overview of promptable segmentation in Segment Anything. (a) The segmentation task acce...*
<!--
ORIGINAL_NUM: 35
SECTION: Generative Video & World Models
SOURCE: Paper #9: Genie 3 (Google DeepMind)
FIGURE_NEED: workflow diagram
FIGURE_ADDED: assets/figures/slide_09/figure_01_page1.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 10: From Video to Action: World Models as Embodied Foundations


- PlayerOne creates comprehensive egocentric world simulation for embodied reasoning
- WISA enables physics-aware text-to-video generation through world modeling
- World simulators bridge the gap between 2D vision and 3D spatial understanding
- Foundation for training agents in complex, realistic environments

<!--
ORIGINAL_NUM: 41
SECTION: Generative Video & World Models
TITLE_IMPROVED: true
SOURCE: NeurIPS: PlayerOne: Egocentric World Simulator
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 11: Reasoning Beyond Perception


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Next-Gen VLMs
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 12: 4M: Unified Multimodal Masked Modeling


- [4M](https://4m.epfl.ch/) enables massively multimodal masked modeling across vision, text, and structured data
- Support any-to-any generation between RGB, depth, normals, segmentation, and captions
- Achieve strong performance through unified tokenization and masking strategies
- Enable flexible deployment for diverse multimodal understanding and generation tasks

<!--
ORIGINAL_NUM: 40
SECTION: Next-Gen VLMs
SOURCE: Paper #14: 4M (EPFL)
FIGURE_NEED: architecture diagram
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 13: VLMs: Research Growth and Reframing


- Quantify VLM paper share growth from 16% (2023) to 40% (2025)
- Reframe classic perception as instruction-following and multi-step reasoning tasks
- Shift evaluation toward compositional reasoning, OCR, and grounded decision-making
- Prioritize open data and open weights to accelerate reproducible progress


*Figure from "Learning Transferable Visual Models From Natural Language Supervision (CLIP)", not reproduced in this release.*
*Figure 1: Overview of contrastive language–image pre-training and zero-shot classification. (1) D...*
<!--
ORIGINAL_NUM: 5
SECTION: Next-Gen VLMs
SLIDE_TYPE: content
SOURCE_REFS: Vision Language Models: A Survey of 26K Papers, Visual Models at NeurIPS 2025: Deep Analysis
FIGURE_NEED: stacked area chart: VLM share over 2023–2025; task taxonomy overlay
FIGURE_ADDED: assets/figures/slide_13/figure_01_page2.png
SPEAKER_NOTES: Set the macro trend: multimodal is no longer a niche. The more important change is problem framing—benchmarks and training now demand reasoning steps, not just recognition.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 14: Molmo: Open Vision-Language Excellence


- [Molmo & Molmo 2](https://molmo.ai/) deliver state-of-the-art open vision-language models from AI2
- Achieve competitive performance with proprietary models while maintaining full reproducibility
- Provide detailed training recipes, datasets, and evaluation protocols for community
- Demonstrate that open research can match or exceed closed commercial systems


*Figure from "Learning Transferable Visual Models From Natural Language Supervision (CLIP)", not reproduced in this release.*
*Figure N: Relationship between ImageNet top-1 accuracy and average linear-probe transfer performa...*
<!--
ORIGINAL_NUM: 37
SECTION: Next-Gen VLMs
SOURCE: Paper #11: Molmo & Molmo 2 (AI2)
FIGURE_NEED: benchmark chart
FIGURE_ADDED: assets/figures/slide_13/figure_11_page14.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 15: Visual Understanding: Object Dependencies and Counterfactual Reasoning


- Visual Jenga uses counterfactual inpainting to discover object relationships and dependencies
- Moving beyond single-object detection to understanding scene-level object interactions
- Counterfactual reasoning enables robust visual understanding through 'what-if' scenarios

<!--
ORIGINAL_NUM: 42
SECTION: Next-Gen VLMs
SOURCE: NeurIPS: Visual Jenga: Discovering Object Depende
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 16: Open Vision Reasoner: RL at Scale


- Warm-start with massive linguistic cold-start fine-tuning on [Qwen2.5-VL-7B](https://github.com/QwenLM/Qwen2-VL)
- Run multimodal reinforcement learning spanning nearly 1,000 steps
- Reach 95.3% on MATH500, 51.8% MathVision, 54.6% MathVerse
- Transfer linguistic cognitive behaviors into stronger multimodal reasoning competence

<!--
ORIGINAL_NUM: 6
SECTION: Next-Gen VLMs
SLIDE_TYPE: content
SOURCE_REFS: Open-Vision-Reasoner (NeurIPS 2025, Paper ID: oEgybA04dY)
FIGURE_NEED: training schematic: cold-start SFT → long-horizon multimodal RL → benchmark scores
SPEAKER_NOTES: Highlight the recipe: language-heavy initialization plus unusually long multimodal RL. The benchmarks signal that mathematical and structured reasoning is entering mainstream VLM evaluation.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 17: Pixel-Space Reasoning: Acting on Evidence


- Introduce pixel-space operations enabling VLMs to query and manipulate visuals
- Achieve 84% on V* bench and 84% on InfographicsVQA
- Reach 74% on TallyQA-Complex, emphasizing counting and structure extraction
- Reduce reliance on captions by gathering information directly from image regions


*Figure from "Segment Anything (SAM)", not reproduced in this release.*
*Figure N: Qualitative gallery of representative sample images across diverse indoor and outdoor s...*
<!--
ORIGINAL_NUM: 7
SECTION: Next-Gen VLMs
SLIDE_TYPE: content
SOURCE_REFS: Pixel-Reasoner (NeurIPS 2025)
FIGURE_NEED: before/after example: region operations leading to correct infographic answer
FIGURE_ADDED: assets/figures/slide_09/figure_02_page3.png
SPEAKER_NOTES: Clarify that pixel-space reasoning is an interface innovation, not only a larger backbone. The key is agency: the model actively retrieves missing evidence instead of guessing.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 18: Mastering Spatial Intelligence


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: 3D & Spatial Intelligence
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 19: Spatial Intelligence: Why 3D Matters


- Target spatial reasoning as bottleneck for robotics, navigation, and embodied agents
- Prevent shortcut learning by focusing on relations, measurements, and occlusions
- Integrate depth, point clouds, and explicit 3D computation into VLM pipelines
- Demonstrate consistent benchmark gains when grounding language in geometry


*Figure from "Segment Anything (SAM)", not reproduced in this release.*
*Figure N: Example input image (scissors) used in the pipeline; the image is fed (arrow) into the ...*
<!--
ORIGINAL_NUM: 10
SECTION: 3D & Spatial Intelligence
SLIDE_TYPE: content
SOURCE_REFS: Visual Models at NeurIPS 2025: Deep Analysis, NeurIPS 2025 spatial reasoning papers (overview)
FIGURE_NEED: concept diagram linking 2D images → depth/3D → spatial queries → answers
FIGURE_ADDED: assets/figures/slide_09/figure_05_page5.png
SPEAKER_NOTES: Introduce the theme as a response to VLM limitations: spatial tasks force models to reason from geometry, not just text priors. Stress downstream impact in embodied and physical AI.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 20: SpatialReasoner: Explicit Shared 3D Representations


- Share explicit 3D representation across perception, computation, and reasoning stages
- Improve 3D spatial reasoning by 9.2% over [Gemini](https://deepmind.google/technologies/gemini/) 2.0 on 3DSRBench
- Increase generalization by separating geometric computation from language decoding
- Enable multi-stage reasoning with consistent 3D state throughout the pipeline


*Figure from "SpatialReasoner: 3D Spatial Reasoning for Vision-Language Models", not reproduced in this release.*
*Figure N: Qualitative comparison on an egocentric left–right spatial reasoning question. The left...*
<!--
ORIGINAL_NUM: 12
SECTION: 3D & Spatial Intelligence
SLIDE_TYPE: content
SOURCE_REFS: SpatialReasoner (NeurIPS 2025)
FIGURE_NEED: architecture schematic with shared 3D latent across modules
FIGURE_ADDED: assets/figures/slide_20/figure_01_page2.png
SPEAKER_NOTES: Make the core point: representation alignment across stages reduces brittleness. The 9.2% gain illustrates that explicit geometry is not optional for robust spatial reasoning.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 21: SpatialThinker: Dense-Reward RL for 3D


- Train SpatialThinker-7B using dense spatial rewards for improved reasoning
- Outperform supervised fine-tuning and sparse-RL baselines across six benchmarks
- Nearly double base-model gain versus sparse RL: +6.5% vs +3.6%
- Match or surpass GPT-4o performance on evaluated spatial understanding tasks

<!--
ORIGINAL_NUM: 13
SECTION: 3D & Spatial Intelligence
SLIDE_TYPE: content
SOURCE_REFS: SpatialThinker (NeurIPS 2025)
FIGURE_NEED: learning curve: SFT vs sparse RL vs dense-reward RL across benchmarks
SPEAKER_NOTES: Explain why dense rewards help: they provide more frequent correction signals for multi-step spatial reasoning. This mirrors the long-horizon RL story in language, adapted to geometry.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 22: Surprise3D: Enforcing Genuine Spatial Understanding


- Provide 200k+ vision-language pairs across 900+ ScanNet++ v2 scenes
- Cover 2.8k unique object classes for rich indoor compositionality
- Include 89k+ human spatial queries crafted without object names
- Reduce semantic shortcut bias to measure true spatial understanding

<!--
ORIGINAL_NUM: 11
SECTION: 3D & Spatial Intelligence
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Surprise3D (NeurIPS 2025)
FIGURE_NEED: dataset overview: scenes, query examples, and 'no object name' constraint
SPEAKER_NOTES: Explain how removing object names makes the task harder but cleaner. This dataset is designed to measure relations like left-of, behind, distance, and containment without lexical cues.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 23: SD-VLM: Depth-Encoded Spatial Measurement


- Encode depth to improve spatial measuring and generalization beyond 2D cues
- Achieve state-of-the-art on MSMU-Bench with strong spatial generalization
- Outperform GPT-4o by 26.91% and Intern-VL3-78B by 25.56% on MSMU-Bench
- Demonstrate transfer gains on Q-Spatial and SpatialRGPT-Bench evaluations

<!--
ORIGINAL_NUM: 14
SECTION: 3D & Spatial Intelligence
SLIDE_TYPE: content
SOURCE_REFS: [SD-VLM](https://github.com/cpystan/SD-VLM) (NeurIPS 2025), SD-VLM GitHub: https://github.com/cpystan/SD-VLM
FIGURE_NEED: benchmark table highlighting MSMU-Bench deltas and depth encoding diagram
SPEAKER_NOTES: Emphasize the magnitude of gains: depth encoding yields large improvements versus strong baselines. Depth acts as a measurement substrate, not just another feature channel.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 24: Depth Estimation: Generative and Event-Based


- Generate pixel-perfect monocular depth using diffusion to avoid flying-pixel artifacts
- Achieve best published generative depth performance across five benchmarks
- Reduce stereo mean absolute error by at least 42% using DERD-Net events
- Support higher-quality point clouds for downstream 3D reasoning and mapping

<!--
ORIGINAL_NUM: 16
SECTION: 3D & Spatial Intelligence
SLIDE_TYPE: content
SOURCE_REFS: Pixel-Perfect Depth with Semantics-Prompted Diffusion Transformers (Paper ID: rJiu7nvLxA), DERD-Net (event-based depth excerpt)
FIGURE_NEED: qualitative: depth maps and point clouds; error bars vs baselines
SPEAKER_NOTES: Depth quality directly affects spatial reasoning and 3D reconstruction. The key novelty is leveraging generative modeling and event sensors to reduce artifacts and error substantially.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 25: Direct3D-S2: Gigascale 3D Generation


- Process sparse volumes with SSA to handle large 3D token sets efficiently
- Speed up forward pass by 3.9× and backward pass by 9.6×
- Enable 1024³ training using only 8 GPUs, far below typical requirements
- Scale volumetric generation beyond 256³ regimes constrained by compute limits

<!--
ORIGINAL_NUM: 17
SECTION: 3D & Spatial Intelligence
SLIDE_TYPE: content
SOURCE_REFS: Direct3D-S2 project page and NeurIPS 2025 paper
FIGURE_NEED: compute scaling chart: resolution vs GPUs; SSA attention visualization
SPEAKER_NOTES: Stress the engineering significance: 1024³ training changes what is feasible in research labs. SSA demonstrates that sparsity-aware attention is becoming central to 3D scalability.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 26: Point Transformers: Speed and Memory Breakthroughs


- Track [Point Transformer](https://github.com/Pointcept/Pointcept) evolution from V1 to V3 for spatial intelligence workloads
- Accelerate PTv3 by 3.3× while reducing memory consumption by 10.2×
- Report Sonata result reaching 72.5%, outperforming DINOv2 and ScanNet baselines
- Enable practical point-cloud segmentation on larger scenes and denser inputs


*Figure from "Point Transformer V3 (PTv3)", not reproduced in this release.*
*Figure N: Radar (spider) plot comparing the performance of multiple methods across a set of 3D pe...*
<!--
ORIGINAL_NUM: 15
SECTION: 3D & Spatial Intelligence
SLIDE_TYPE: content
SOURCE_REFS: What Makes a Good Video: Next Practices in Video Generation and Evaluation (Slides 527–528), Point Transformer V3: Simpler, Faster, Stronger (in influential list)
FIGURE_NEED: performance plot: speed vs memory vs accuracy across PT versions
FIGURE_ADDED: assets/figures/slide_26/figure_01_page1.png
SPEAKER_NOTES: Connect point models to spatial intelligence: they operationalize 3D perception at scale. The speed and memory multipliers are essential for deployment in robotics pipelines.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 27: Architecting Efficient Vision


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Efficient Architectures
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 28: The Compute Bottleneck: Strategies for ViT Efficiency


- Recognize quadratic token-length cost as primary barrier for Vision Transformers
- Target token reduction and adaptive computation without collapsing representation rank
- Combine architectural changes with training-time and post-training optimizations
- Translate efficiency into enabling high-resolution and long-context vision tasks


*Figure from "An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale (Vision Transformer / ViT)", not reproduced in this release.*
*Figure 1: Architecture of the Vision Transformer (ViT). The input image is partitioned into patch...*
<!--
ORIGINAL_NUM: 18
SECTION: Efficient Architectures
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Frequency-Aware Token Reduction (NeurIPS 2025), Visual Models at NeurIPS 2025: Deep Analysis
FIGURE_NEED: complexity diagram: O(N^2) attention cost vs token count reductions
FIGURE_ADDED: assets/figures/slide_28/figure_01_page3.png
SPEAKER_NOTES: Set the theme: efficiency is not incremental anymore; it is enabling. This section focuses on token pruning, adaptive routing, compression, and quantization.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 29: Frequency-Aware Token Reduction


- Reduce tokens using frequency-aware strategy to preserve informative components
- Mitigate rank collapsing to maintain downstream accuracy under aggressive pruning
- Improve compute efficiency while retaining Vision Transformer performance characteristics
- Position method as general drop-in for tasks sensitive to fine-grained details

<!--
ORIGINAL_NUM: 19
SECTION: Efficient Architectures
SLIDE_TYPE: content
SOURCE_REFS: Frequency-Aware Token Reduction (NeurIPS 2025)
FIGURE_NEED: frequency band illustration showing tokens kept vs removed; accuracy vs FLOPs curve
SPEAKER_NOTES: Explain intuitively: not all spatial frequencies contribute equally to recognition. The novelty is preserving representational rank while removing redundant tokens.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 30: FAT: Lightweight Fully Adaptive Transformers


- Achieve 77.6% Top-1 with FAT-B0 using only 4.5M parameters
- Require just 0.7 GFLOPs, competing with efficient ConvNets and Transformers
- Improve COCO detection and segmentation by +0.7 AP versus EdgeViT-XXS
- Demonstrate strong accuracy-per-compute scaling for edge deployment targets


*Figure from "Deep Residual Learning for Image Recognition (ResNet)", not reproduced in this release.*
*Figure N: (Left) Comparison of top-1 and top-5 classification error rates for several CNN archite...*
<!--
ORIGINAL_NUM: 20
SECTION: Efficient Architectures
SLIDE_TYPE: content
SOURCE_REFS: Fully Adaptive Transformer (FAT) (NeurIPS 2025)
FIGURE_NEED: scatter: Top-1 vs GFLOPs; AP vs parameter count for COCO models
FIGURE_ADDED: assets/figures/slide_30/figure_06_page6.png
SPEAKER_NOTES: Position FAT as a practical efficiency baseline: strong results at tiny compute. This matters for on-device vision and as a backbone for larger multimodal systems.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 31: LookWhere: Selector-Extractor Adaptive Compute


- Split processing into low-resolution selector and high-resolution extractor modules
- Avoid ever processing full high-resolution input, reducing redundant computation
- Cut FLOPs by 17× and time by 4× on sparse high-resolution recognition tasks
- Maintain accuracy on Traffic Signs through sparse region-focused extraction

<!--
ORIGINAL_NUM: 22
SECTION: Efficient Architectures
SLIDE_TYPE: content
SOURCE_REFS: LookWhere (NeurIPS 2025)
FIGURE_NEED: two-stage diagram: low-res heatmap selector → high-res crop extractor
SPEAKER_NOTES: Explain as conditional computation for high-res: decide where to look before paying cost. The key result is large FLOPs reduction without accuracy loss for sparse targets.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 32: AC-ViT: Auto-Compressing Transformer Networks


- Auto-compress network depth by using only half the layers at inference
- Match Residual ViT performance while cutting active network usage by 50% during inference
- Enable compute scaling without redesigning backbone architecture manually
- Support deployment scenarios requiring elastic latency under variable load

<!--
ORIGINAL_NUM: 21
SECTION: Efficient Architectures
SLIDE_TYPE: content
SOURCE_REFS: AC-ViT (NeurIPS 2025 presentation, Slide 36)
FIGURE_NEED: layer-usage diagram showing dynamic halving; accuracy vs active layers plot
SPEAKER_NOTES: Emphasize elastic inference: models can run shorter paths when needed. This is a complementary lever to token pruning—reduce depth instead of sequence length.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 33: Mix-QViT: Post-Training Quantization Gains


- Quantize ViT, DeiT, and Swin with strong PTQ results at 3–6 bits
- Outperform existing quantization approaches across classification, detection, segmentation
- Support fixed-bit and mixed-bit precision to balance accuracy and throughput
- Enable hardware-efficient deployment without full retraining or architecture change

<!--
ORIGINAL_NUM: 23
SECTION: Efficient Architectures
SLIDE_TYPE: content
SOURCE_REFS: Mix-QViT arXiv: https://www.arxiv.org/pdf/2501.06357
FIGURE_NEED: bitwidth vs accuracy chart; throughput gains table across backbones
SPEAKER_NOTES: Keep it practical: quantization is the deployment lever after architecture choices. Mixed-bit precision provides an additional degree of freedom for balancing bottlenecks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 34: Segmentation: Backbone-Level Native Grouping


- Create Native Segmentation ViT by stacking grouping layers across backbone stages
- Produce hierarchical segmentation natively during feature extraction, not post hoc
- Enable strong zero-shot segmentation without mask supervision in training
- Establish new paradigm where segmentation emerges as a backbone property

<!--
ORIGINAL_NUM: 24
SECTION: Efficient Architectures
SLIDE_TYPE: content
SOURCE_REFS: Native Segmentation Vision Transformer (NeurIPS 2025)
FIGURE_NEED: backbone-stage diagram showing grouping layers yielding hierarchical masks
SPEAKER_NOTES: Differentiate from add-on segmentation heads: segmentation becomes part of representation learning. This helps zero-shot settings where mask labels are scarce or absent.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 35: PPMA: Polyline Path Masked Attention


- Apply polyline path masked attention to capture structured long-range context
- Reach 48.7%<redacted:path> mIoU on ADE20K with PPMA-T/S/B
- Surpass RMT-T/S/B by +0.7%<redacted:path> mIoU respectively
- Improve segmentation quality without relying on dense global attention everywhere

<!--
ORIGINAL_NUM: 26
SECTION: Efficient Architectures
SLIDE_TYPE: content
SOURCE_REFS: Polyline Path Masked Attention (NeurIPS 2025)
FIGURE_NEED: attention mask visualization: polyline paths vs full attention; mIoU comparison bars
SPEAKER_NOTES: Explain the inductive bias: structured attention routes information along meaningful paths. The gains are modest but consistent across model sizes, indicating robustness.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 36: SHF: Efficient 64K² Medical Segmentation


- Retrofit SHF into any ViT to learn hierarchical detail at extreme resolution
- Achieve 3–32× speedup or 2.95%–7.03% Dice improvement on PAIP WSI
- Operate at 64K² resolution without architectural changes to the backbone
- Support pathology workflows requiring fine cellular detail under compute constraints

<!--
ORIGINAL_NUM: 25
SECTION: Efficient Architectures
SLIDE_TYPE: content
SOURCE_REFS: SHF (NeurIPS 2025)
FIGURE_NEED: WSI tiling/aggregation diagram; Dice vs runtime plot at 64K²
SPEAKER_NOTES: Stress clinical practicality: whole-slide images are enormous. SHF provides a general mechanism to scale ViTs to these inputs while improving accuracy or speed.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 37: Token Efficiency and Diffusion VLMs


- Compress visual tokens dynamically using VisionThink via reinforcement learning
- Save substantial tokens on simple samples while preserving OCR performance
- Build diffusion-based VLMs with LaViDa for controllable speed–quality tradeoffs
- Surpass Open-LLaVa-Next-8B on COCO by +4.1 CIDEr with 1.92× speedup

<!--
ORIGINAL_NUM: 8
SECTION: Efficient Architectures
SLIDE_TYPE: content
SOURCE_REFS: VisionThink (NeurIPS 2025), LaViDa (NeurIPS 2025)
FIGURE_NEED: two-panel: adaptive token budgets; diffusion VLM speed-quality curve
SPEAKER_NOTES: Show two complementary efficiency paths: selective tokenization and diffusion-based reasoning. The message is pragmatic—multimodal systems must manage tokens as a compute budget.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 38: Foundations and Frontiers


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Foundations & Applications
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 39: DINOv2: Self-Supervised Vision Foundation


- [DINOv2](https://arxiv.org/abs/2304.07193) learns robust visual features without any supervision or labels
- Train on 142M+ curated images using self-distillation with enhanced data augmentation
- Achieve strong performance across classification, segmentation, and depth estimation tasks
- Establish new paradigm for vision foundation models independent of language supervision


*Figure from "DINOv2: Learning Robust Visual Features without Supervision", not reproduced in this release.*
*Figure N: Multi-benchmark comparison of Vision Transformer variants and training strategies. Left...*
<!--
ORIGINAL_NUM: 38
SECTION: Foundations & Applications
SOURCE: Paper #12: DINOv2 (Meta AI)
FIGURE_NEED: benchmark chart
FIGURE_ADDED: assets/figures/slide_39/figure_05_page10.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 40: SAM: Universal Image Segmentation


- Segment Anything Model ([SAM](https://arxiv.org/abs/2304.02643)) enables zero-shot segmentation across any visual domain
- Train on 1B+ masks with promptable architecture supporting points, boxes, and text
- Achieve strong generalization to medical, satellite, and microscopy images without fine-tuning
- Establish foundation model paradigm for dense prediction tasks beyond generation


*Figure from "Segment Anything (SAM)", not reproduced in this release.*
*Figure N: Comparison of SAM and interactive segmentation baselines across datasets and prompting ...*
<!--
ORIGINAL_NUM: 31
SECTION: Foundations & Applications
SOURCE: Paper #3: Segment Anything (SAM)
FIGURE_NEED: architecture diagram
FIGURE_ADDED: assets/figures/slide_09/figure_09_page9.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 41: Object Detection: From YOLO to DETR


- Recall single-stage lineage: YOLO, SSD, and Focal Loss driving real-time detection
- Adopt [DETR](https://arxiv.org/abs/2005.12872) as transformer-based shift to end-to-end set prediction
- Recognize Deformable DETR as key evolution for efficiency and convergence
- Use detection as canonical testbed for transformers replacing hand-crafted pipelines


*Figure from "End-to-End Object Detection with Transformers (DETR)", not reproduced in this release.*
*Figure 1: Overview of a transformer-based object detection pipeline. An input image is processed ...*
<!--
ORIGINAL_NUM: 27
SECTION: Foundations & Applications
SLIDE_TYPE: content
SOURCE_REFS: Test of Time Award (Slides 38–40), DETR (PDF), Deformable DETR (in influential list)
FIGURE_NEED: timeline: single-stage detectors → DETR → Deformable DETR; pipeline simplification graphic
FIGURE_ADDED: assets/figures/slide_41/figure_01_page2.png
SPEAKER_NOTES: This theme provides historical continuity: transformers standardized detection like they did language. It contextualizes why transformer efficiency work matters across tasks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 42: Historical Context: The Legacy of Two-Stage Detection


- [Faster R-CNN](https://arxiv.org/abs/1506.01497) introduces Region Proposal Network for unified object detection
- Achieve near real-time performance with 5-17 FPS on PASCAL VOC datasets
- Establish two-stage paradigm: region proposals followed by classification and refinement
- Enable practical deployment in autonomous driving and surveillance applications


*Figure from "Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks", not reproduced in this release.*
*Figure N: Overview of a two-stage object detection architecture. An input image is processed by c...*
<!--
ORIGINAL_NUM: 33
SECTION: Foundations & Applications
TITLE_IMPROVED: true
SOURCE: Paper #6: Faster R-CNN
FIGURE_NEED: architecture diagram
FIGURE_ADDED: assets/figures/slide_42/figure_02_page3.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 43: DETR: Transformer Object Detection


- [DETR](https://arxiv.org/abs/2005.12872) eliminates hand-crafted components like NMS and anchor generation
- Use set prediction with bipartite matching loss for end-to-end object detection
- Enable direct reasoning about object relationships through self-attention mechanisms
- Inspire family of detection transformers achieving SOTA on COCO and other benchmarks


*Figure from "End-to-End Object Detection with Transformers (DETR)", not reproduced in this release.*
*Figure N: Example visualization of a model’s self-attention maps on a natural image. The central ...*
<!--
ORIGINAL_NUM: 32
SECTION: Foundations & Applications
SOURCE: Paper #4: End-to-End Object Detection with Transformers (DETR)
FIGURE_NEED: architecture diagram
FIGURE_ADDED: assets/figures/slide_41/figure_04_page11.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 44: BioCLIP2: Specialized Foundation Models


- [BioCLIP2](https://imageomics.github.io/bioclip/) creates vision foundation model specialized for biological and ecological imagery
- Train on millions of species observations with taxonomic and phylogenetic structure
- Achieve superior performance on biodiversity monitoring and species identification tasks
- Demonstrate value of domain-specific foundation models over general-purpose alternatives

<!--
ORIGINAL_NUM: 39
SECTION: Foundations & Applications
SOURCE: Paper #13: BioCLIP2
FIGURE_NEED: benchmark chart
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 45: Exposing Critical Gaps


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Critical Analysis
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 46: Evaluation and Benchmarking: Measuring Progress


- Evaluate video generation using PAI-Bench tasks: Predict, Transfer, Reason
- Score Predict with quality and domain metrics on conditional inputs
- Measure Transfer via consistency, quality, and diversity from edge/depth cues
- Test Reason using video QA accuracy to separate generation from understanding

<!--
ORIGINAL_NUM: 28
SECTION: Critical Analysis
SLIDE_TYPE: content
SOURCE_REFS: What Makes a Good Video: Next Practices in Video Generation and Evaluation (PAI-Bench)
FIGURE_NEED: PAI-Bench matrix mapping tasks to modalities, outputs, and metrics
SPEAKER_NOTES: Emphasize that evaluation is now multi-dimensional: quality alone is insufficient. PAI-Bench reflects an emerging standard where generation must support control and reasoning.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 47: VLM Interpretability: Sparse Features and Mechanistic Understanding


- Sparse autoencoders reveal monosemantic features in vision-language model representations
- Moving from black-box VLMs to interpretable, mechanistically understood models
- Feature disentanglement enables better debugging and alignment of multimodal systems

<!--
ORIGINAL_NUM: 43
SECTION: Critical Analysis
SOURCE: NeurIPS: Sparse Autoencoders Learn Monosemantic F
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 48: VLM Limitations: Tunnel Vision and Bias


- Expose tunnel-vision failures where flagship models barely exceed random accuracy
- Show humans reach 82.3% vs best model 25.8% on multimodal reasoning tests
- Diagnose VLM success as language-driven rather than image-grounded reasoning
- Motivate datasets and tasks preventing semantic shortcuts and prompt leakage


*Figure from "Learning Transferable Visual Models From Natural Language Supervision (CLIP)", not reproduced in this release.*
*Figure N: Dataset-wise performance difference (Δ score, percentage points) between zero-shot CLIP...*
<!--
ORIGINAL_NUM: 9
SECTION: Critical Analysis
SLIDE_TYPE: content
SOURCE_REFS: Tunnel vision finding (document excerpt), DCVLR: Data Curation for Vision Language Reasoning
FIGURE_NEED: bar chart: human vs model accuracy; failure-case montage
FIGURE_ADDED: assets/figures/slide_13/figure_05_page8.png
SPEAKER_NOTES: Be explicit: raw visual acuity improved, yet core visual reasoning remains weak. This sets up why 3D grounding, explicit representations, and better evaluation matter.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 49: Video Understanding: Hallucination Detection and Mitigation


- VideoHallu benchmark reveals systematic hallucinations in video VLMs
- Synthetic video understanding exposes temporal reasoning failures
- Multi-modal hallucination patterns differ significantly from static image tasks

<!--
ORIGINAL_NUM: 44
SECTION: Critical Analysis
SOURCE: NeurIPS: VideoHallu: Evaluating and Mitigating Mu
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 50: Temporal Reasoning: Video Understanding Gaps


- VLMs fail at basic temporal counterfactual reasoning in short videos
- Vinoground benchmark reveals fundamental gaps in sequence understanding
- Current models rely on static visual cues rather than temporal dynamics

<!--
ORIGINAL_NUM: 45
SECTION: Critical Analysis
SOURCE: NeurIPS: Vinoground: Today's LMMs Don't Understan
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 51: Long-Context Vision: Scaling Beyond Single Images


- MMLongBench evaluates VLMs on extended visual contexts and sequences
- Current models struggle with long-range visual dependencies
- Need for architectures that maintain coherence across extended visual inputs

<!--
ORIGINAL_NUM: 46
SECTION: Critical Analysis
SOURCE: NeurIPS: MMLongBench: Benchmarking Long-Context V
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 52: VLM Safety and Alignment: Beyond Technical Performance


- MORALISE benchmark evaluates moral reasoning in visual contexts
- VLMs show inconsistent ethical decision-making across visual scenarios
- Critical for deployment: technical capability must align with human values

<!--
ORIGINAL_NUM: 47
SECTION: Critical Analysis
SOURCE: NeurIPS: MORALISE: A Structured Benchmark for Mor
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 53: The Path Forward


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Closing
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 54: Key Takeaways: What Changed in 2025


- Adopt next-scale prediction to make AR models faster and outperform diffusion transformers
- Prioritize multimodal reasoning as VLM papers rise to 40% of output
- Confront language-dominant bias and tunnel vision with stricter visual reasoning tests
- Ground reasoning in 3D and depth to gain 9–27% over strong baselines
- Exploit adaptive tokens, depth, and quantization to realize 3–17× efficiency gains

<!--
ORIGINAL_NUM: 29
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Visual Models at NeurIPS 2025: Deep Analysis, VAR (PDF), Vision Language Models: A Survey of 26K Papers, SpatialReasoner, SD-VLM, LookWhere
FIGURE_NEED: summary table: paradigm shifts → representative methods → headline metrics
SPEAKER_NOTES: Deliver the crisp narrative: generation shifts to AR multi-scale, multimodal dominates volume, 3D grounding fixes reasoning gaps, and efficiency unlocks high-res/long-context use cases.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 55: Future Directions: Open Models and Scaling


- Anticipate Molmo 2 as fully open video-language model for reproducible research
- Watch TrajViT grounded video tokenization as likely next evaluation bottleneck
- Expect One Diffusion to unify multiple vision tasks under one video diffusion system
- Invest in benchmarks resisting shortcuts and measuring physical and spatial correctness
- Scale 3D generation and perception using sparsity-aware attention and efficient tokenizers

<!--
ORIGINAL_NUM: 30
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Upcoming Models table (Molmo 2, TrajViT, One Diffusion), Direct3D-S2, What Makes a Good Video (evaluation and post-training physical accuracy)
FIGURE_NEED: roadmap: open models, grounded tokenization, unified diffusion, scalable 3D
SPEAKER_NOTES: Close with the actionable roadmap: openness, grounding, and evaluation rigor. The strongest trend is convergence—shared tokenizers, shared representations, and unified task frameworks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

<!-- SANITY_CHECK: 2026-02-07T05:28:15.246024 -->
<!-- QUALITY: needs_fixes -->
<!-- ISSUES_FIXED: 8 -->
<!-- SLIDES_REMOVED: 0 -->

<!-- Hyperlinks enriched (hybrid): 2026-02-07T05:35:05.987859 -->
<!-- Dictionary links: 2, Agent links: 15, Total: 17 -->

<!-- Images added: 2026-02-07T08:17:01.265549 -->
