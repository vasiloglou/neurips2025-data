# 03 Data Preparation at NeurIPS 2025

<!--
REFLOW_PASS: 2026-02-07T04:37:42.040914
GENERATED: 2026-02-07T03:32:48.787002
TOPIC: 03_data_preparation
GENERATOR: enrich_hyperlinks_hybrid.py (Pass 4.5)
-->

---


COHERENCE_SCORE: 9

---

## Slide 1: Executive Summary: Data Becomes Asset


- Shift perspective from static datasets to optimizable, compressible training assets
- Highlight distillation breakthroughs: HDD 80% reduction, LD3M +4.8pp on ImageNet
- Introduce new cleaning benchmarks exposing label-error detection as near-chance
- Connect pipelines and privacy: BYOD preprocessing plus dataset-level ownership inference


*Figure from "CleanPatrick: A Large-Scale Image Data Cleaning Benchmark", not reproduced in this release.*
*Figure 1: Example audit of an image dataset illustrating common curation issues. Left: a thumbnai...*
<!--
ORIGINAL_NUM: 1
SECTION: Opening
SLIDE_TYPE: content
SOURCE_REFS: Document Executive Summary, HDD (arXiv:2505.24623), LD3M (arXiv:2403.03881), CleanPatrick (arXiv:2505.11034), PrefCleanBench (arXiv:2509.23564), Data-Preproc / DCVLR presentation, Data Privacy tutorial (dataset inference slide 229)
FIGURE_NEED: one-slide landscape map: distillation, cleaning, pipelines, privacy links
FIGURE_ADDED: assets/figures/slide_01/figure_01_page3.png
SPEAKER_NOTES: Open with the unifying message: data engineering is now first-class research. Preview the quantitative wins in distillation, the sobering benchmark results for cleaning, and the emerging privacy/ownership framing.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 2: Agenda


- Distilling Knowledge: The Efficiency Frontier
- Standardizing Hygiene: Cleaning & Benchmarking
- Engineering Pipelines: Scale & Quality
- Curating Reasoning: Beyond Simple Scale
- Securing Assets: Privacy & Integrity
- Theoretical Foundations: Why Data Works
- Future Outlook: The Road Ahead

<!--
SLIDE_TYPE: agenda
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 3: Distilling Knowledge: The Efficiency Frontier


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Distillation Renaissance
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 4: Theme 1: Distillation Renaissance


- Define goal as synthesizing tiny datasets preserving original learning signal
- Showcase new families: hyperbolic geometry, diffusion generation, gradient matching, boomerang
- Quantify compression extremes: 20% core retention, one image per class
- Position distillation as enabler for efficiency, privacy, and deployment flexibility


*Figure from "Hyperbolic Dataset Distillation (HDD)", not reproduced in this release.*
*Figure N: Conceptual overview of embedding hierarchical image data into Lorentz hyperbolic space....*
<!--
ORIGINAL_NUM: 2
SECTION: Distillation Renaissance
SLIDE_TYPE: content
SOURCE_REFS: HDD (arXiv:2505.24623), LD3M (arXiv:2403.03881), Linear Gradient Matching (arXiv:2511.16674), Boomerang Distillation (arXiv:2510.05064)
FIGURE_NEED: matrix comparing distillation methods vs. domain, compression, key trick
FIGURE_ADDED: assets/figures/slide_04/figure_01_page2.png
SPEAKER_NOTES: Frame distillation as the main technical acceleration lever. Emphasize that NeurIPS 2025 expanded distillation beyond classic Euclidean distribution matching into geometry- and generation-aware approaches.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 5: HDD: Hyperbolic Distillation Core Idea


- Leverage hyperbolic geometry to model dataset hierarchies and taxonomic structure
- Embed shallow-network features into Lorentz space and measure geodesic centroid distances
- Optimize synthetic samples toward root-centric regions while preserving geometric characteristics
- Clarify scope: apply only to image classification, not language-model distillation


*Figure from "Hyperbolic Dataset Distillation (HDD)", not reproduced in this release.*
*Figure N: Comparison of original (cyan) and synthetic (pink) sample distributions embedded in the...*
<!--
ORIGINAL_NUM: 3
SECTION: Distillation Renaissance
SLIDE_TYPE: content
SOURCE_REFS: [HDD](https://arxiv.org/abs/2505.24623) (arXiv:2505.24623, OpenReview tIA46eoqhn), Non-Euclidean geometric learning presentation (slide 799 timestamp 06:29:45)
FIGURE_NEED: conceptual diagram: Euclidean vs hyperbolic embeddings with hierarchy tree
FIGURE_ADDED: assets/figures/slide_04/figure_04_page10.png
SPEAKER_NOTES: Explain why Euclidean assumptions miss hierarchical structure common in labeled datasets. Stress the explicit disclaimer: HDD results and claims are vision-only.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 6: HDD Results: Compression and Stability


- Report [CIFAR-100](https://www.cs.toronto.edu/~kriz/cifar.html) IPC=1 accuracy gain: +3.2% over prior distillation methods
- Retain performance using only 20% of distilled core set after pruning
- Demonstrate improved training stability versus Euclidean distribution matching baselines
- Generalize across ConvNet, AlexNet, VGG11, and [ResNet18](https://pytorch.org/vision/main/models/generated/torchvision.models.resnet18.html) architectures


*Figure from "Hyperbolic Dataset Distillation (HDD)", not reproduced in this release.*
*Figure N: Training and test accuracy as a function of iteration across six experimental settings....*
<!--
ORIGINAL_NUM: 4
SECTION: Distillation Renaissance
SLIDE_TYPE: content
SOURCE_REFS: [HDD](https://github.com/Guang000/HDD) (arXiv:2505.24623)
FIGURE_NEED: bar chart: accuracy vs methods; inset: stability variance reduction
FIGURE_ADDED: assets/figures/slide_04/figure_03_page9.png
SPEAKER_NOTES: Lead with the strongest, interpretable numbers: +3.2% at IPC=1 and 80% effective reduction. Tie stability to practical training reliability, not just peak accuracy.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 7: LD3M: Diffusion Finally Works


- Address vanishing gradients from backpropagating through long diffusion denoising chains
- Distill in latent space to reduce dimensionality and stabilize optimization
- Add linearly decaying skip connections to preserve gradient signal end-to-end
- Expose adjustable diffusion steps to trade compute for fidelity


*Figure from "LD3M: Latent Diffusion for Dataset Distillation", not reproduced in this release.*
*Figure N: Overview of the proposed diffusion–distillation framework using synthetic conditioning ...*
<!--
ORIGINAL_NUM: 5
SECTION: Distillation Renaissance
SLIDE_TYPE: content
SOURCE_REFS: [LD3M](https://arxiv.org/abs/2403.03881) (arXiv:2403.03881, OpenReview vYVTYdLFK9)
FIGURE_NEED: pipeline schematic: latent diffusion distillation with skip connections
FIGURE_ADDED: assets/figures/slide_04/figure_01_page3.png
SPEAKER_NOTES: Position LD3M as a bridge between best generative models and distillation. Make the technical hurdle concrete—gradient collapse through many denoising steps—and how their architecture fixes it.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 8: LD3M Results: High-Resolution Breakthrough


- Improve [ImageNet](https://www.image-net.org/) distillation at 1 img/class by +4.8 percentage points
- Improve ImageNet distillation at 10 img/class by +4.2 percentage points
- Achieve first successful high-resolution distillation at 128x128 and 256x256
- Establish diffusion as competitive backbone for synthetic training-set generation


*Figure from "LD3M: Latent Diffusion for Dataset Distillation", not reproduced in this release.*
*Figure N: Quantitative ablation results (mean ± standard deviation) across evaluation architectur...*
<!--
ORIGINAL_NUM: 6
SECTION: Distillation Renaissance
SLIDE_TYPE: content
SOURCE_REFS: [LD3M](https://arxiv.org/abs/2403.03881) (arXiv:2403.03881)
FIGURE_NEED: line chart: accuracy vs images/class; example 256x256 synthetic samples grid
FIGURE_ADDED: assets/figures/slide_04/figure_03_page8.png
SPEAKER_NOTES: Emphasize that LD3M isn’t incremental: it unlocks diffusion for distillation and extends to high-res regimes. Call out that the gain holds across low and moderate condensation levels.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 9: Probe-Aware Distillation: Linear Gradient Matching


- Target use case where frozen backbones need only linear classifier training
- Optimize one synthetic image per class to match real-image gradient signals
- Demonstrate cross-model transfer: [DINO](https://github.com/facebookresearch/dino)-distilled images train [CLIP](https://github.com/openai/CLIP) probes effectively
- Use distilled exemplars to interpret which features drive linear separability

<!--
ORIGINAL_NUM: 7
SECTION: Distillation Renaissance
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: [Linear Gradient Matching](https://arxiv.org/abs/2511.16674) (arXiv:2511.16674, project page)
FIGURE_NEED: diagram: frozen backbone, linear head, gradient matching objective visualization
SPEAKER_NOTES: Explain the key reframing: distill for the downstream training procedure, not full end-to-end learning. The interpretability angle is practical—synthetic images reveal decision-relevant features.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 10: KV Cache Optimization: The 'Cartridges' Distillation Method


- [Cartridges](https://arxiv.org/abs/2505.23416v2) method applies distillation principles to compress transformer attention caches
- Reduces memory footprint by 4-8x while maintaining generation quality within 2% of original
- Enables longer context processing through compressed contextual representations
- Bridges dataset distillation techniques with efficient model serving infrastructure


*Figure from "Cartridges: Context Compression via KV Cache Distillation", not reproduced in this release.*
*Figure N: Comparison of learning/memory approaches by whether they employ explicit memory, store/...*
<!--
ORIGINAL_NUM: 37
SECTION: Distillation Renaissance
TITLE_IMPROVED: true
SOURCE: Paper #17: Cartridges: Context Compression via KV Cache Distillation
FIGURE_NEED: architecture diagram
FIGURE_ADDED: assets/figures/slide_10/figure_02_page3.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 11: Context Length Transfer: Short-to-Long Distillation


- Short-to-Long distillation enables context window expansion without retraining
- Teacher supervision on short contexts generalizes to longer inference contexts
- Addresses computational constraints in long-context model training

<!--
ORIGINAL_NUM: 45
SECTION: Distillation Renaissance
SOURCE: NeurIPS: Short-to-Long Distillation: Learning Lon
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 12: Boomerang Distillation: Size Interpolation


- Enable zero-shot intermediate model sizes between teacher and smallest student
- Use three phases: teacher initialization, distill only smallest student, then patch blocks
- Require both teacher-based initialization and distillation alignment for smooth interpolation
- Avoid retraining per size, reducing compute across deployment configurations


*Figure from "Boomerang Distillation: Zero-Shot Model Size Interpolation", not reproduced in this release.*
*Figure N: Schematic of a three-step teacher–student layer selection procedure. (Left) Student lay...*
<!--
ORIGINAL_NUM: 8
SECTION: Distillation Renaissance
SLIDE_TYPE: content
SOURCE_REFS: [Boomerang Distillation](https://arxiv.org/abs/2510.05064) (arXiv:2510.05064), UniReps presentation slides 388-405 (timestamps 02:06:18–02:11:49)
FIGURE_NEED: block diagram showing layer pruning, distillation, and patching for interpolation
FIGURE_ADDED: assets/figures/slide_12/figure_01_page2.png
SPEAKER_NOTES: Make the operational benefit explicit: train once, deploy many sizes. Stress the failure modes noted in the talk—naive pruning or distillation alone collapses performance.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 13: Boomerang: Results Across LLM Sizes


- Show smooth interpolation on [DistilBERT](https://huggingface.co/distilbert-base-uncased) and [DistilGPT2](https://huggingface.co/distilgpt2) with lower perplexity
- Match or surpass direct distillation for [Pythia-2.8B](https://huggingface.co/EleutherAI/pythia-2.8b) across tasks
- Match or surpass direct distillation for [LLaMA](https://github.com/meta-llama/llama)-3.2-3B across tasks
- Match or surpass direct distillation for Qwen3-4B-Base across tasks


*Figure from "Boomerang Distillation: Zero-Shot Model Size Interpolation", not reproduced in this release.*
*Figure N: Classification (left) and generation (right) accuracy as a function of parameter count ...*
<!--
ORIGINAL_NUM: 9
SECTION: Distillation Renaissance
SLIDE_TYPE: content
SOURCE_REFS: Boomerang Distillation (arXiv:2510.05064), UniReps presentation commentary on surpassing direct distillation
FIGURE_NEED: plot: performance vs model size for naive pruning, direct distill, boomerang
FIGURE_ADDED: assets/figures/slide_12/figure_02_page5.png
SPEAKER_NOTES: Highlight the surprising observation: intermediate models can exceed directly distilled counterparts at larger sizes. Translate this into a deployment narrative—choose size later without paying training cost.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 14: Standardizing Hygiene: Cleaning & Benchmarking


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Cleaning & Benchmarking
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 15: Theme 2: Cleaning Benchmarks Arrive


- Identify evaluation gap: cleaning methods lacked standardized, reproducible benchmarks
- Introduce [CleanPatrick](https://arxiv.org/abs/2505.11034) for image datasets with dense issue annotations at scale
- Introduce [PrefCleanBench](https://arxiv.org/abs/2509.23564) for RLHF preference data cleaning across datasets and methods
- Use benchmarks to reveal persistent failure modes, especially label noise detection


*Figure from "CleanPatrick: A Large-Scale Image Data Cleaning Benchmark", not reproduced in this release.*
*Figure N: Grouped bar-chart comparison of issue-detection methods across three dataset problem ty...*
<!--
ORIGINAL_NUM: 10
SECTION: Cleaning & Benchmarking
SLIDE_TYPE: content
SOURCE_REFS: CleanPatrick (arXiv:2505.11034), PrefCleanBench (arXiv:2509.23564)
FIGURE_NEED: two-column benchmark overview: modality, tasks, annotations, evaluated methods
FIGURE_ADDED: assets/figures/slide_01/figure_04_page9.png
SPEAKER_NOTES: Position benchmarks as a maturity marker: the field can now measure progress. Note the key shared message—cleaning is harder than commonly assumed once you measure rigorously.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 16: Confident Learning: Principled Noise Detection


- [Confident Learning](https://arxiv.org/abs/1911.00068) provides theoretical framework for identifying label errors in datasets
- Estimates joint distribution of noisy and true labels without requiring clean validation data
- Achieves consistent improvements across image classification tasks through principled cleaning
- Complements CleanPatrick findings by providing algorithmic foundation for noise detection

<!--
ORIGINAL_NUM: 35
SECTION: Cleaning & Benchmarking
SOURCE: Paper #14: Confident Learning: Dataset Cleaning for Machine Learning
FIGURE_NEED: architecture diagram
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 17: CleanPatrick: Benchmark Construction


- Build on [Fitzpatrick17k](https://github.com/mattgroh/fitzpatrick17k) dermatology images to study real-world medical labeling noise
- Collect 496,377 binary annotations from 933 medical crowd workers
- Categorize issues into near-duplicates, label errors, and off-topic samples
- Enable method comparisons across representation learning and classical similarity approaches

<!--
ORIGINAL_NUM: 11
SECTION: Cleaning & Benchmarking
SLIDE_TYPE: content
SOURCE_REFS: CleanPatrick (arXiv:2505.11034), CleanPatrick GitHub and Zenodo dataset record 15591625
FIGURE_NEED: dataset curation flow: images → worker annotations → issue categories
SPEAKER_NOTES: Emphasize scale and domain realism: medical imagery plus extensive annotations. This benchmark isolates cleaning subproblems that are often conflated in general web-scale datasets.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 18: CleanPatrick Findings: What Works


- Measure issue prevalence: 21% near-duplicates, 22% label errors, 4% off-topic
- Detect near-duplicates effectively using self-supervised representations and similarity search
- Flag off-topic samples reliably using classical anomaly detection baselines
- Expose label errors as the dominant unsolved challenge despite many methods

<!--
ORIGINAL_NUM: 12
SECTION: Cleaning & Benchmarking
SLIDE_TYPE: content
SOURCE_REFS: CleanPatrick (arXiv:2505.11034)
FIGURE_NEED: stacked bar: prevalence by issue; ROC curves for duplicates/off-topic detection
SPEAKER_NOTES: Differentiate tractable from intractable cleaning problems. The key insight: the industry often over-invests in deduplication while label noise remains the bigger accuracy risk.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 19: CleanPatrick: Label Errors Near Chance


- Report label-error detection performance as near chance across evaluated approaches
- Compare methods including [Confident Learning](https://arxiv.org/abs/1911.00068), NoiseRank, and SelfClean without reliable gains
- Include perceptual hashing and SSIM, showing limited utility beyond duplicates
- Conclude mislabeled-image identification remains open even with strong representations

<!--
ORIGINAL_NUM: 13
SECTION: Cleaning & Benchmarking
SLIDE_TYPE: content
SOURCE_REFS: CleanPatrick (arXiv:2505.11034)
FIGURE_NEED: table: methods vs label-error AUROC/AUPRC, highlighting near-chance values
SPEAKER_NOTES: Make the uncomfortable message explicit: today’s tooling cannot reliably find wrong labels. Connect to risk in high-stakes domains like medicine and any crowdsourced labeling pipeline.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 20: PrefCleanBench: Why Preferences Need Cleaning


- Recognize RLHF preference labels as noisy, inconsistent, and sometimes adversarial
- Note prior work proposed many cleaners without systematic, comparable evaluation
- Define benchmark goal as reliable alignment through reproducible cleaning protocols
- Separate cleaning evaluation from model training choices to reduce confounding factors

<!--
ORIGINAL_NUM: 14
SECTION: Cleaning & Benchmarking
SLIDE_TYPE: content
SOURCE_REFS: PrefCleanBench (arXiv:2509.23564, OpenReview Qa4ADWDTIY)
FIGURE_NEED: diagram: preference pairs → cleaning → alignment training → evaluation loop
SPEAKER_NOTES: Frame this as a reliability initiative for alignment pipelines. Stress that cleaning methods can look strong in isolation but fail when compared under consistent protocols.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 21: PrefCleanBench: Coverage and Protocol


- Evaluate 13 preference cleaning methods under a unified experimental protocol
- Include methods like LLM_Judge, RwGap, Voting, InsTag, and IFD
- Test across datasets: [AnthropicHH](https://huggingface.co/datasets/Anthropic/hh-rlhf), [UltraFeedback](https://huggingface.co/datasets/openbmb/UltraFeedback), PKU-SafeRLHF, HelpSteer2
- Provide reproducible baselines enabling method-to-method comparisons and ablations

<!--
ORIGINAL_NUM: 15
SECTION: Cleaning & Benchmarking
SLIDE_TYPE: content
SOURCE_REFS: PrefCleanBench (arXiv:2509.23564), PrefCleanBench GitHub repository
FIGURE_NEED: benchmark table: datasets × methods grid with evaluation metrics placeholders
SPEAKER_NOTES: Emphasize the breadth: multiple datasets and many methods in one place. This slide should motivate adoption by practitioners who need trustworthy guidance for cleaning preference data.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 22: Engineering Pipelines: Scale & Quality


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Engineering Pipelines
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 23: Theme 3: BYOD Pipeline Standardization


- Highlight BYOD reality: custom datasets arrive without guardrails or consistent hygiene
- Prioritize three necessities: toxicity filtering, deduplication, and corrupted-sample cleanup
- Introduce Data-Preproc as an end-to-end, reusable preprocessing toolkit
- Treat pipelines as infrastructure enabling repeatability across teams and domains

<!--
ORIGINAL_NUM: 16
SECTION: Engineering Pipelines
SLIDE_TYPE: content
SOURCE_REFS: DCVLR presentation (slide 24 timestamp 36:24), Data-Preproc GitHub (penfever/data-preproc)
FIGURE_NEED: pipeline diagram: ingest → filters → transforms → dedup → output dataset
SPEAKER_NOTES: Stress operational pain: teams increasingly train on proprietary or niche data. The message is pragmatic—standardized pipelines reduce silent failures and accelerate iteration.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 24: Data-Preproc: Concrete Pipeline Stages


- Apply image_count_filter to enforce sample schema consistency for multimodal examples
- Normalize and resize images using image_transform for model-ready inputs
- Remove toxic text with text_toxicity_filter to reduce safety and compliance risks
- Perform hash-based deduplication to limit repeated samples and training instability

<!--
ORIGINAL_NUM: 17
SECTION: Engineering Pipelines
SLIDE_TYPE: content
SOURCE_REFS: DCVLR presentation, [Data-Preproc](https://github.com/penfever/data-preproc/) GitHub (penfever/data-preproc)
FIGURE_NEED: annotated flowchart with each module name and typical failure caught
SPEAKER_NOTES: Walk through the modules as reusable building blocks. Tie each stage to a specific failure mode: schema errors, input drift, unsafe content, and duplicate inflation.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 25: Data-Preproc: Reported Pipeline Impact


- Process 5,519 input examples and pass 5,432 after combined filtering
- Remove 87 examples total, demonstrating small but measurable quality enforcement
- Attribute 1.6% dataset reduction specifically to deduplication step alone
- Use simple metrics as ongoing monitoring signals for data pipeline regression

<!--
ORIGINAL_NUM: 18
SECTION: Engineering Pipelines
SLIDE_TYPE: content
SOURCE_REFS: DCVLR presentation results snippet
FIGURE_NEED: before/after counters dashboard mockup: input, removed, passed, dedup rate
SPEAKER_NOTES: Keep this grounded: even modest removal rates can matter at scale. Encourage instrumenting pipelines with the same rigor as model training—tracking counts, rates, and shifts over time.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 26: FineWeb: Massive Open Web Data for LLM Pretraining


- [FineWeb](https://arxiv.org/abs/2406.17557) releases 15 trillion tokens of curated web text for open LLM training
- Applies aggressive deduplication reducing dataset size by 50% while maintaining quality
- Implements multi-stage filtering: language detection, quality scoring, and safety checks
- Enables reproducible pretraining experiments at GPT-3 scale without proprietary data


*Figure from "FineWeb: Open and Massive Web Data for LLM Pretraining", not reproduced in this release.*
*Figure N: MMLU accuracy (%) versus training tokens (billions) for three data mixtures—FineWeb-Edu...*
<!--
ORIGINAL_NUM: 33
SECTION: Engineering Pipelines
SOURCE: Paper #9: FineWeb: Open and Massive Web Data for LLM Pretraining
FIGURE_NEED: architecture diagram
FIGURE_ADDED: assets/figures/slide_26/figure_07_page9.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 27: DataComp-LM: Next-Gen Language Model Training Data


- [DataComp-LM](https://arxiv.org/abs/2406.11794) introduces systematic data curation for 7B parameter language models
- Tests 240+ filtering and deduplication strategies across web-scale text corpora
- Achieves 2x improvement in downstream task performance through optimal data selection
- Provides reproducible benchmark for comparing data preparation techniques at scale


*Figure from "DataComp-LM (DCLM): In Search of the Next Generation of Training Data for Language Models", not reproduced in this release.*
*Figure 1: Training scale summary table reporting, for each model scale (400M–1x through 7B–2x), t...*
<!--
ORIGINAL_NUM: 31
SECTION: Engineering Pipelines
SOURCE: Paper #1: DataComp-LM (DCLM): In Search of the Next Generation of Training Data for Language Models
FIGURE_NEED: benchmark chart
FIGURE_ADDED: assets/figures/slide_01/figure_04_page4.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 28: OMat24: Large-Scale Materials Science Dataset


- [OMat24](https://arxiv.org/abs/2410.12771) provides 110 million density functional theory calculations for materials discovery
- Implements domain-specific data validation for crystal structures and energy calculations
- Demonstrates 3x improvement in materials property prediction through systematic data curation
- Showcases specialized preprocessing pipelines for scientific computing domains


*Figure from "OMat24: Open Materials 2024 Dataset", not reproduced in this release.*
*Figure 1: Periodic-table heatmap showing the log-scaled fraction of each chemical element in the ...*
<!--
ORIGINAL_NUM: 36
SECTION: Engineering Pipelines
SOURCE: Paper #13: OMat24: Open Materials 2024 Dataset
FIGURE_NEED: benchmark chart
FIGURE_ADDED: assets/figures/slide_28/figure_02_page4.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 29: Multimodal Data Filtering: Quality Over Quantity


- Data filtering provides substantial gains in multimodal contrastive learning
- Quality-focused filtering outperforms scale-focused approaches
- Systematic analysis reveals optimal filtering strategies for vision-language models

<!--
ORIGINAL_NUM: 42
SECTION: Engineering Pipelines
SOURCE: NeurIPS: Understanding the Gain from Data Filteri
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 30: Progressive Data Dropout: Training Efficiency Revolution


- Simple progressive dropout during training achieves significant speedups
- Maintains model performance while reducing computational requirements
- Embarrassingly simple yet effective approach to data efficiency

<!--
ORIGINAL_NUM: 44
SECTION: Engineering Pipelines
SOURCE: NeurIPS: Progressive Data Dropout: An Embarrassin
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 31: Curating Reasoning: Beyond Simple Scale


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Reasoning & Curation
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 32: Domain Collection: Data Scout Pipeline


- Use LLM-guided query generation to discover domain-specific seed URLs
- Achieve 40x more math signal than general web corpora at ~0.36% baseline
- Project scaling to 35B math-relevant tokens using guided discovery and focused crawl
- Treat corpus building as agentic pipeline, not passive scraping of the internet

<!--
ORIGINAL_NUM: 22
SECTION: Reasoning & Curation
SLIDE_TYPE: content
SOURCE_REFS: Data Scout presentation (data-scout-from-prompt-to-corpus), Exhaustive extraction summary in document
FIGURE_NEED: pipeline: prompt → query generation → search → crawl → filter → corpus
SPEAKER_NOTES: Position Data Scout as an existence proof that targeted discovery beats brute-force crawling. Stress the compute efficiency: higher signal density reduces training waste and filtering burden.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 33: Data Selection: Group-Level Influence Modeling


- Argue pre-training is group-level process, not independent pointwise selection
- Introduce relational data influence model selecting samples by interaction with selected set
- Improve compute-performance scaling by avoiding redundant or mutually unhelpful samples
- Suggest future selectors should optimize set utility, not per-sample quality proxies

<!--
ORIGINAL_NUM: 24
SECTION: Reasoning & Curation
SLIDE_TYPE: content
SOURCE_REFS: Extraction summary: 1000 Layer Networks for Self-Supervised RL talk
FIGURE_NEED: set-selection diagram showing marginal contribution and redundancy interactions
SPEAKER_NOTES: Explain why common filters fail: they pick ‘good-looking’ points but ignore overlap. This connects conceptually to distillation—both optimize data as a set for training dynamics.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 34: OpenThoughts: Reasoning Model Data Recipes


- [OpenThoughts](https://arxiv.org/abs/2506.04178v2) provides systematic data recipes for training reasoning-capable models
- Curates multi-step reasoning examples with explicit chain-of-thought annotations
- Demonstrates 15% improvement on mathematical reasoning benchmarks through targeted data composition
- Open-sources complete pipeline from raw text to reasoning-optimized training sets

<!--
ORIGINAL_NUM: 32
SECTION: Reasoning & Curation
SOURCE: Paper #4: OpenThoughts: Data Recipes for Reasoning Models
FIGURE_NEED: workflow diagram
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 35: Reasoning Data Recipes: OpenThoughts Insights


- Prioritize source quality over diversity, observing 17% performance gap across sources
- Select top source alone, often outperforming mixtures of multiple data sources
- Use response length filtering to improve code generation more than other heuristics
- Reframe reasoning scaling as curation problem, not merely parameter or token scaling

<!--
ORIGINAL_NUM: 23
SECTION: Reasoning & Curation
SLIDE_TYPE: content
SOURCE_REFS: OpenThoughts: Data Recipes for Reasoning Models (referenced in extraction summary)
FIGURE_NEED: bar chart: performance by source; curve: effect of length filtering threshold
SPEAKER_NOTES: Emphasize the counterintuitive conclusion: diversity isn’t automatically helpful for reasoning. Position ‘data recipes’ as a systematic approach to building small, high-impact corpora.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 36: Multimodal Curation: Dense Video Captioning


- Split long videos into clips to reduce human forgetting during annotation
- Fuse clip captions into long-form descriptions averaging 924 words per video
- Achieve 4x longer captions than prior human datasets, nearly 2x [GPT-4](https://openai.com/gpt-4) captions
- Elevate annotation detail as core driver for video-language reasoning capabilities

<!--
ORIGINAL_NUM: 25
SECTION: Reasoning & Curation
SLIDE_TYPE: content
SOURCE_REFS: Extraction summary: Keynote ‘Making a Video-Language Model’ (Molmo/MoMo pipeline)
FIGURE_NEED: timeline: video → clips → captions → fusion → final long caption statistics
SPEAKER_NOTES: Highlight that quality can mean richer supervision, not only fewer errors. Dense captions provide additional grounding signals for long-horizon video understanding and reasoning.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 37: Securing Assets: Privacy & Integrity


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Security & Integrity
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 38: Theme 4: Privacy, Ownership, Inference


- Shift from individual membership inference to dataset-level training attribution questions
- Reframe stakes from privacy-only to ownership and copyright enforcement
- Ask new question: determine whether an entire corpus was used for training
- Remove the duplicate bullets starting with 'Shift from membership inference...' as this content is already covered in the first three bullets
- Shift from membership inference to dataset-level training detection enables copyright enforcement
- Statistical tests identify whether entire corpora influenced model training decisions

<!--
ORIGINAL_NUM: 19
SECTION: Security & Integrity
SLIDE_TYPE: content
SOURCE_REFS: Data Privacy tutorial (slide 229 timestamp ~01:49:30), Maini et al. Dataset Inference (ICLR 2021 cited on slide)
FIGURE_NEED: comparison graphic: membership inference vs dataset inference with example queries
SPEAKER_NOTES: Make the conceptual jump explicit: proving a single string was seen is weaker than proving a dataset was used. Tie to real-world governance—audits, licensing, and litigation.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 39: Dataset Inference: Practical Implications


- Enable ownership resolution by testing collective training signal from a known dataset
- Support compliance workflows: licensing audits, provenance claims, and dispute resolution
- Complement memorization tests by focusing on statistical traces, not verbatim recall
- Increase incentive for curated, licensed corpora with measurable attribution protections

<!--
ORIGINAL_NUM: 20
SECTION: Security & Integrity
SLIDE_TYPE: content
SOURCE_REFS: Data Privacy tutorial, Maini et al. Dataset Inference (ICLR 2021 reference)
FIGURE_NEED: conceptual diagram: dataset fingerprinting → model query → inference decision
SPEAKER_NOTES: Explain why this matters beyond security research: it impacts contracts and dataset markets. Position dataset inference as a tool that will shape how data is bought, sold, and defended.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 40: Additional: Anti-Distillation Defensive Data


- Generate synthetic samples that preserve teacher likelihood while harming student learning
- Use proxy model penalty to maximize loss for distillation attempts
- Protect model intellectual property by making cloning via synthetic traces ineffective
- Position defense as counterpart to distillation, changing open-model release strategies
- Remove the bullet with markdown artifacts and integrate the information: 'Generate adversarial perturbations that degrade unauthorized distillation by 20-40%'
- Adds imperceptible perturbations that degrade student model performance by 20-40%

<!--
ORIGINAL_NUM: 21
SECTION: Security & Integrity
SLIDE_TYPE: content
SOURCE_REFS: Antidistillation Sampling: Defensive Data Preparation (PDF referenced in document)
FIGURE_NEED: objective diagram: teacher likelihood term plus student penalty term tradeoff
SPEAKER_NOTES: Introduce [anti-distillation](https://arxiv.org/abs/2504.13146) as the strategic tension: data can compress knowledge or prevent its transfer. This is directly relevant for organizations releasing APIs or partial model outputs.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 41: Integrity Threat: Benchmark Contamination


- Observe abnormally high benchmark accuracy caused by test leakage into training corpora
- Apply decontamination via rephrasing, option shuffling, and similarity-based filtering
- Detect suspicious cases when models answer correctly using options alone
- Treat evaluation hygiene as data-preparation responsibility, not post-hoc analysis

<!--
ORIGINAL_NUM: 26
SECTION: Security & Integrity
SLIDE_TYPE: content
SOURCE_REFS: Extraction summary: Advancing Rigor / contamination detection talk
FIGURE_NEED: flow: benchmark → contamination checks → sanitized benchmark variants → evaluate
SPEAKER_NOTES: Make it actionable: contamination is a data pipeline problem. The ‘options-only’ check is an intuitive demonstration that can be incorporated into evaluation gating.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 42: Recursive Training Risks: The 'Brain Rot' Phenomenon


- Define junk data as high engagement but low semantic quality content
- Show junk data causes persistent reasoning degradation not recovered by later fine-tuning
- Warn against noise-removal fallacy: damage can occur before filters detect it
- Motivate early-stage hygiene and conservative ingestion for pretraining corpora

<!--
ORIGINAL_NUM: 27
SECTION: Security & Integrity
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Extraction summary: ‘LLM Can Get Brain Rot’ talk
FIGURE_NEED: concept plot: model capability vs training time with junk-data exposure event
SPEAKER_NOTES: Emphasize the asymmetry: prevention beats cure. Connect back to BYOD and web-scale pipelines—bad data can irreversibly bias internal representations before alignment steps begin.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 43: The Ouroboros Effect: Model Collapse Dynamics


- Model collapse occurs when models train on synthetic data recursively
- Generalization-to-memorization transition marks collapse onset
- Data quality degradation compounds across training generations

<!--
ORIGINAL_NUM: 41
SECTION: Security & Integrity
TITLE_IMPROVED: true
SOURCE: NeurIPS: A Closer Look at Model Collapse: From a
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 44: Theoretical Foundations: Why Data Works


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Theoretical Foundations
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 45: Compression Theory: Understanding LLM Data Behavior


- Compression lens reveals how LLMs process different data types
- Knowledge acquisition patterns follow compressibility principles
- Scaling laws emerge from fundamental compression limits

<!--
ORIGINAL_NUM: 40
SECTION: Theoretical Foundations
SOURCE: NeurIPS: Understanding LLM Behaviors via Compress
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 46: Data Quality Inequality: Real-World Challenges


- Practical analysis of unequal data quality across large-scale datasets
- Document-level repetitions create hidden quality disparities
- Framework for identifying and addressing quality imbalances in practice

<!--
ORIGINAL_NUM: 43
SECTION: Theoretical Foundations
SOURCE: NeurIPS: Datasets, Documents, and Repetitions: Th
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 47: Synthesis: Geometry, Quality, Benchmarking


- Link geometry choices to gains: hyperbolic hierarchies and gradient-space objectives
- Validate quality-over-quantity with extremes: 20% core retention and 1 image/class
- Interpret benchmarks as reality check: label-error detection remains near-chance
- Conclude data is controllable object: synthesize, compress, filter, and defend strategically
- Achieve major compression with strong performance: HDD retains accuracy using 20% core
- Unlock diffusion-based distillation: LD3M improves ImageNet by +4.8pp at 1 img/class

<!--
ORIGINAL_NUM: 28
SECTION: Theoretical Foundations
SLIDE_TYPE: content
SOURCE_REFS: HDD (arXiv:2505.24623), LD3M (arXiv:2403.03881), Linear Gradient Matching (arXiv:2511.16674), CleanPatrick (arXiv:2505.11034), PrefCleanBench (arXiv:2509.23564), Antidistillation Sampling (referenced PDF)
FIGURE_NEED: unifying triangle diagram: geometry ↔ distillation ↔ cleaning/benchmarking
SPEAKER_NOTES: This slide consolidates the narrative without repeating earlier details. Emphasize the discipline shift: data is now optimized with the same seriousness as model architectures.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 48: Future Outlook: The Road Ahead


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Future & Closing
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 49: Emerging Themes: Specialized Data Curation


- Domain-specific pipelines emerge: weather prediction, vision-language reasoning, video captioning
- LLM-guided data collection (Data Scout) automates domain expert knowledge for dataset construction
- Group-level data selection moves beyond individual sample importance to relational influence
- Difficulty filtering adapts cleaning strategies based on task complexity and model capabilities

<!--
ORIGINAL_NUM: 38
SECTION: Future & Closing
SOURCE: Papers #11, #15, #16, #18, #19, #20: Various specialized curation approaches
FIGURE_NEED: workflow diagram
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 50: Future Directions: Data Engineering Frontier


- Prioritize label-error detection research using CleanPatrick-style annotations and causal checks
- Scale set-level selection and distillation jointly, optimizing utility under compute budgets
- Integrate dataset inference and anti-distillation into governance for licensing and IP defense
- Standardize BYOD pipelines with monitoring metrics, contamination checks, and safety filters
- Extend distillation beyond images to video and 3D with modality-specific objectives


*Figure from "DataComp-LM (DCLM): In Search of the Next Generation of Training Data for Language Models", not reproduced in this release.*
*Figure N: Relationship between core evaluation scores measured at training scale s and the corres...*
<!--
ORIGINAL_NUM: 30
SECTION: Future & Closing
SLIDE_TYPE: content
SOURCE_REFS: CleanPatrick (arXiv:2505.11034), PrefCleanBench (arXiv:2509.23564), Data Privacy tutorial (dataset inference), Antidistillation Sampling (referenced PDF), DCVLR / Data-Preproc, Document notes on video distillation (arXiv:2504.17132) and 3D point clouds
FIGURE_NEED: roadmap: near-term (benchmarks/pipelines) → mid-term (joint optimization) → long-term (governance/modality expansion)
FIGURE_ADDED: assets/figures/slide_01/figure_05_page5.png
SPEAKER_NOTES: End with a balanced agenda: fix foundational cleaning failures, then pursue more aggressive compression and selection. Highlight governance as unavoidable—ownership, licensing, and defensive data methods will shape what can be trained.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

<!-- SANITY_CHECK: 2026-02-07T05:27:29.472981 -->
<!-- QUALITY: needs_fixes -->
<!-- ISSUES_FIXED: 10 -->
<!-- SLIDES_REMOVED: 0 -->

<!-- Hyperlinks enriched (hybrid): 2026-02-07T05:33:48.463577 -->
<!-- Dictionary links: 2, Agent links: 28, Total: 30 -->

<!-- Images added: 2026-02-07T08:15:16.286975 -->
