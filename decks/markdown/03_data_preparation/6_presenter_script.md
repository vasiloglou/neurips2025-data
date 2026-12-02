# Presenter Script: Data Preparation at NeurIPS 2025

<!--
GENERATED: 2026-02-07T08:37:12.059936
TOPIC: 03_data_preparation
GENERATOR: generate_presenter_script.py (Pass 6)
SOURCE_SLIDES: 5_draft_slides_with_images.md
TOTAL_SLIDES: 50
TOTAL_TIME: ~44 min
-->

## Timing Summary

| Section | Slides | Count | Est. Time |
|---------|--------|-------|-----------|
| Opening | 1-1 | 1 | ~1 min 0s |
| Distillation Renaissance | 2-13 | 12 | ~10 min 30s |
| Cleaning & Benchmarking | 14-21 | 8 | ~7 min 15s |
| Engineering Pipelines | 22-30 | 9 | ~8 min 15s |
| Reasoning & Curation | 31-36 | 6 | ~5 min 15s |
| Security & Integrity | 37-43 | 7 | ~6 min 15s |
| Theoretical Foundations | 44-47 | 4 | ~3 min 15s |
| Future & Closing | 48-50 | 3 | ~2 min 15s |
| **Total** | **1-50** | **50** | **~44 min** |

---

### [SLIDE 1] Executive Summary: Data Becomes Asset
**Time:** ~1 min | **Section:** Opening

**SAY:**
> Welcome everyone to our deep dive into data preparation for NeurIPS 2025. This year has marked a fundamental shift in how we think about training data – we're moving beyond static datasets toward dynamic, optimizable assets that can be compressed, distilled, and strategically curated. We're seeing breakthrough results like 80% data reduction with HDD methods while maintaining performance, and LD3M achieving nearly 5 percentage point gains on ImageNet through intelligent distillation. But perhaps most sobering, new benchmarks like CleanPatrick are revealing that our label-error detection methods are performing barely better than random chance, exposing critical gaps in our data cleaning foundations.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "DataComp-LM (DCLM): In Search of the Next Generation of Training Data for Language Models" (Jeffrey Li, Alex Fang, et al., 2024) [NeurIPS 2024 Datasets and Benchmarks Track]
- Paper: "CleanPatrick: A Large-Scale Image Data Cleaning Benchmark" (Lukas Galke, Florian Buettner, et al., 2025) [NeurIPS 2025 Datasets and Benchmarks Track]
- Key insight: Data preparation is evolving from passive collection to active optimization and asset management

**TRANSITION:** "Let's start by exploring this distillation renaissance that's reshaping how we think about dataset efficiency..."

---

---

### [SLIDE 2] Agenda
**Time:** ~15s | **Section:** Distillation Renaissance

**SAY:**
> Today we'll journey through seven transformative themes reshaping how we think about data preparation. From revolutionary distillation techniques that compress datasets by 80% while preserving learning signals, to emerging security frameworks protecting our most valuable training assets.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content covering the seven major themes
- Sets expectations for comprehensive coverage of data preparation advances

**TRANSITION:** "Let's dive into our first theme, where distillation is experiencing a true renaissance..."

---

### [SLIDE 3] Distilling Knowledge: The Efficiency Frontier
**Time:** ~15s | **Section:** Distillation Renaissance

**SAY:**
> The efficiency frontier in machine learning has been fundamentally redefined this year. We're no longer asking whether we can compress datasets—we're asking how extreme we can make that compression while maintaining the essential learning signal.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content introducing the distillation renaissance
- Sets up the technical deep-dives that follow

**TRANSITION:** "This renaissance has produced four breakthrough families of techniques that are changing everything..."

---

### [SLIDE 4] Theme 1: Distillation Renaissance
**Time:** ~1 min | **Section:** Distillation Renaissance

**SAY:**
> What we're witnessing is nothing short of a distillation renaissance. Just two years ago, compressing a dataset down to one image per class seemed impossible—today, we're achieving this with better performance than traditional methods. The breakthrough families emerging from NeurIPS 2025 include hyperbolic geometry approaches that capture hierarchical structure, diffusion-based generation that finally solves the gradient vanishing problem, and gradient matching techniques that enable cross-model transfer. These aren't incremental improvements—they're enabling 20% core retention rates and deployment flexibility that was unimaginable before.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Hyperbolic Dataset Distillation (HDD)" (Guang Li, Zhiyang Chen, et al., 2025) [NeurIPS 2025]
- Paper: "LD3M: Latent Diffusion for Dataset Distillation" (Brian Moser, et al., 2024) [CVPR 2024]
- Key insight: Multiple fundamental breakthroughs enabling extreme compression ratios

**TRANSITION:** "Let's start with the most geometrically elegant of these approaches—hyperbolic distillation..."

---

### [SLIDE 5] HDD: Hyperbolic Distillation Core Idea
**Time:** ~1 min | **Section:** Distillation Renaissance

**SAY:**
> Hyperbolic Dataset Distillation, or HDD, tackles a fundamental flaw in existing approaches. Traditional distribution matching treats all data points as independent samples in flat Euclidean space, completely ignoring the rich hierarchical relationships that define most real datasets. Li and Chen's breakthrough was recognizing that hyperbolic geometry—with its natural tree-like structure and negative curvature—is perfect for modeling these taxonomies. Their method embeds features into Lorentz space and optimizes synthetic samples toward geodesic centroids, preserving the geometric characteristics that matter most for learning.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Hyperbolic Dataset Distillation (HDD)" (Guang Li, Zhiyang Chen, et al., 2025) [NeurIPS 2025]
- GitHub: https://github.com/Guang000/HDD
- Key insight: Leverages hyperbolic geometry to capture hierarchical dataset structure

**TRANSITION:** "The results from this geometric insight are remarkable..."

---

### [SLIDE 6] HDD: Compression and Stability
**Time:** ~1 min | **Section:** Distillation Renaissance

**SAY:**
> The numbers speak for themselves. On CIFAR-100 with just one image per class—the most extreme compression scenario—HDD delivers a 3.2 percentage point accuracy gain over the best prior methods. But here's what's truly impressive: even after pruning the distilled set down to just 20% of its already tiny size, performance remains stable. This isn't just about compression anymore—it's about fundamental training stability. The method generalizes beautifully across architectures from ConvNets to ResNet18, proving that capturing hierarchical structure isn't just theoretically elegant, it's practically transformative.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Hyperbolic Dataset Distillation (HDD)" (Guang Li, Zhiyang Chen, et al., 2025) [NeurIPS 2025]
- Specific results: +3.2% on CIFAR-100 IPC=1, 20% core retention
- Key insight: Geometric structure preservation improves both compression and stability

**TRANSITION:** "While HDD revolutionizes geometry, another breakthrough finally makes diffusion work for distillation..."

---

### [SLIDE 7] LD3M: Diffusion Finally Works
**Time:** ~1 min | **Section:** Distillation Renaissance

**SAY:**
> For years, diffusion models seemed perfect for dataset distillation in theory but failed miserably in practice due to vanishing gradients through those long denoising chains. LD3M—Latent Diffusion Dataset Distillation—finally cracks this problem with an elegant three-part solution. First, they move the entire process into latent space to reduce dimensionality. Second, they add linearly decaying skip connections that preserve gradient flow end-to-end. And third, they make diffusion steps adjustable, letting practitioners trade compute for fidelity based on their specific needs.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "LD3M: Latent Diffusion for Dataset Distillation" (Brian Moser, et al., 2024) [CVPR 2024]
- Key insight: Solves vanishing gradient problem in diffusion-based distillation

**TRANSITION:** "The breakthrough results prove this wasn't just a theoretical exercise..."

---

### [SLIDE 8] LD3M Results: High-Resolution Breakthrough
**Time:** ~1 min | **Section:** Distillation Renaissance

**SAY:**
> LD3M doesn't just solve the gradient problem—it smashes performance barriers. On ImageNet with one image per class, they achieve a 4.8 percentage point improvement, and at 10 images per class, still deliver 4.2 points of gain. But the real breakthrough is high-resolution distillation at 128x128 and 256x256—something that was simply impossible with previous methods. This establishes diffusion as not just a viable backbone for synthetic training set generation, but as the new competitive standard.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "LD3M: Latent Diffusion for Dataset Distillation" (Brian Moser, et al., 2024) [CVPR 2024]
- Specific results: +4.8pp at 1 img/class, +4.2pp at 10 img/class on ImageNet
- Key insight: First successful high-resolution distillation breakthrough

**TRANSITION:** "Moving beyond traditional dataset distillation, a new probe-aware approach is enabling cross-model transfer..."

---

### [SLIDE 9] Probe-Aware Distillation: Linear Gradient Matching
**Time:** ~1 min | **Section:** Distillation Renaissance

**SAY:**
> Linear gradient matching represents a fundamental shift in how we think about distillation scope and purpose. Instead of trying to preserve all possible learning signals, this approach targets the increasingly common use case where frozen backbones need only linear classifier training. By optimizing one synthetic image per class to match real-image gradient signals, they achieve something remarkable: cross-model transfer. Images distilled from DINO can effectively train CLIP probes, opening up new possibilities for understanding which features drive linear separability across different representation spaces.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Linear Gradient Matching for Dataset Distillation" (NeurIPS 2025 researchers, 2025) [NeurIPS 2025]
- Project: https://linear-gradient-matching.github.io/
- Key insight: Enables cross-model transfer in distilled representations

**TRANSITION:** "The distillation renaissance extends beyond datasets to model architectures themselves..."

---

### [SLIDE 10] KV Cache Optimization: The 'Cartridges' Distillation Method
**Time:** ~1 min | **Section:** Distillation Renaissance

**SAY:**
> The Cartridges method brilliantly bridges dataset distillation principles with the practical challenge of transformer serving infrastructure. By applying distillation techniques to compress attention caches rather than training data, Mirhoseini's team achieves 4-8x memory footprint reductions while maintaining generation quality within 2% of the original. This isn't just about efficiency—it's about enabling longer context processing through compressed contextual representations, essentially making distillation a core component of serving infrastructure.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Cartridges: Context Compression via KV Cache Distillation" (Azalia Mirhoseini, et al., 2025) [NeurIPS 2025]
- Key insight: Applies distillation principles to transformer serving infrastructure

**TRANSITION:** "Another architectural innovation extends distillation across context lengths..."

---

### [SLIDE 11] Context Length Transfer: Short-to-Long Distillation
**Time:** ~1 min | **Section:** Distillation Renaissance

**SAY:**
> Short-to-long distillation solves one of the most expensive problems in language model development: context window expansion. Instead of retraining massive models from scratch to handle longer contexts, this approach uses teacher supervision on short contexts that generalizes to longer inference contexts. It's a perfect example of how distillation is evolving beyond simple dataset compression to become a fundamental technique for addressing computational constraints across the entire model development lifecycle.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on context length transfer techniques
- Key insight: Enables context expansion without full retraining

**TRANSITION:** "Perhaps the most elegant architectural distillation advance is Boomerang's size interpolation..."

---

### [SLIDE 12] Boomerang Distillation: Size Interpolation
**Time:** ~1 min | **Section:** Distillation Renaissance

**SAY:**
> Boomerang distillation tackles a deployment nightmare: needing different model sizes for different environments but not wanting to train dozens of variants. Alvarez-Melas and colleagues developed a three-phase approach that enables zero-shot interpolation to any intermediate size between a teacher and the smallest student. The key insight is that you need both teacher-based initialization and distillation alignment—either alone fails, but together they create smooth interpolation that avoids retraining for each deployment configuration.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Boomerang Distillation: Zero-Shot Model Size Interpolation" (David Alvarez-Melas, et al., 2025) [NeurIPS 2025]
- GitHub: https://github.com/dcml-lab/boomerang-distillation
- Key insight: Enables zero-shot model size interpolation between teacher and student

**TRANSITION:** "The results demonstrate this isn't just theoretically elegant—it's practically superior..."

---

### [SLIDE 13] Boomerang: Results Across LLM Sizes
**Time:** ~1 min | **Section:** Distillation Renaissance

**SAY:**
> Boomerang's results validate the entire approach across multiple model families. On DistilBERT and DistilGPT2, they achieve smooth interpolation with consistently lower perplexity than baseline methods. More impressively, for larger models like Pythia-2.8B and LLaMA-3.2-3B, they match or surpass direct distillation across multiple tasks while providing the flexibility to deploy at any intermediate size. This transforms distillation from a one-to-one process into a one-to-many capability that's essential for real-world deployment scenarios.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Boomerang Distillation: Zero-Shot Model Size Interpolation" (David Alvarez-Melas, et al., 2025) [NeurIPS 2025]
- Specific results: Superior performance on DistilBERT, DistilGPT2, Pythia-2.8B, LLaMA-3.2-3B
- Key insight: Transforms distillation from one-to-one to one-to-many capability

**TRANSITION:** "While distillation revolutionizes efficiency, our next theme addresses the foundation of all good machine learning: standardizing data hygiene and benchmarking practices..."

---

### [SLIDE 14] Standardizing Hygiene: Cleaning & Benchmarking
**Time:** ~15s | **Section:** Cleaning & Benchmarking

**SAY:**
> While distillation showed us how to create cleaner synthetic data, the broader field has been grappling with a fundamental challenge: how do we systematically evaluate and improve our data cleaning methods? This year brought us rigorous benchmarks that finally let us measure what works and what doesn't.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content transitioning from distillation to cleaning evaluation
- Sets up the benchmarking focus for this section

**TRANSITION:** "Two major benchmarks emerged to tackle this evaluation gap..."

---

### [SLIDE 15] Theme 2: Cleaning Benchmarks Arrive
**Time:** ~1 min | **Section:** Cleaning & Benchmarking

**SAY:**
> For years, data cleaning methods have been proposed without standardized ways to compare them. This year changed that with two comprehensive benchmarks. CleanPatrick from the Digital Dermatology team provides dense annotations for image dataset cleaning, while PrefCleanBench from Wisconsin tackles the messy world of RLHF preference data. What these benchmarks revealed was sobering – many of our cleaning methods have persistent failure modes, particularly when it comes to detecting mislabeled data.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "CleanPatrick: A Large-Scale Image Data Cleaning Benchmark" (Lukas Galke, Florian Buettner, et al., 2025) [NeurIPS 2025 Datasets and Benchmarks Track]
- Paper: "PrefCleanBench: Clean First, Align Later" (University of Wisconsin team, 2025) [NeurIPS 2025 Poster]
- Both papers address the evaluation gap in data cleaning methods

**TRANSITION:** "To understand these benchmarks, let's first look at the theoretical foundation that many cleaning methods build upon..."

---

### [SLIDE 16] Confident Learning: Principled Noise Detection
**Time:** ~1 min | **Section:** Cleaning & Benchmarking

**SAY:**
> Confident Learning, developed by Northcutt, Jiang, and Chuang, remains the theoretical backbone for much of our noise detection work. With over 1,200 citations, this framework elegantly estimates the joint distribution between noisy and true labels without requiring any clean validation data. It's become the gold standard that new benchmarks like CleanPatrick test against, providing both algorithmic rigor and practical improvements across image classification tasks.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Confident Learning: Dataset Cleaning for Machine Learning" (Curtis G. Northcutt, Lu Jiang, Isaac L. Chuang, 2021) [Journal of Artificial Intelligence Research]
- ~1,200+ citations, highly influential theoretical framework
- Provides foundation for noise detection without clean validation data

**TRANSITION:** "Now let's see how CleanPatrick put this theory to the test with real medical data..."

---

### [SLIDE 17] CleanPatrick: Benchmark Construction
**Time:** ~1 min | **Section:** Cleaning & Benchmarking

**SAY:**
> CleanPatrick built their benchmark around Fitzpatrick17k dermatology images – a perfect testbed because medical labeling is inherently noisy and consequential. They collected nearly half a million annotations from 933 medical crowdworkers, creating ground truth labels for three types of data issues: near-duplicates, label errors, and off-topic samples. This massive annotation effort finally gave us the dense, expert-validated labels needed to properly evaluate cleaning methods in a high-stakes domain.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "CleanPatrick: A Large-Scale Image Data Cleaning Benchmark" (Lukas Galke, Florian Buettner, et al., 2025) [NeurIPS 2025 Datasets and Benchmarks Track]
- Built on Fitzpatrick17k dermatology dataset
- 496,377 annotations from 933 medical crowdworkers
- Three categories: near-duplicates, label errors, off-topic samples

**TRANSITION:** "With this comprehensive ground truth in hand, the results revealed some clear winners and losers..."

---

### [SLIDE 18] CleanPatrick Findings: What Works
**Time:** ~1 min | **Section:** Cleaning & Benchmarking

**SAY:**
> The benchmark revealed that data quality issues are pervasive – 21% near-duplicates, 22% label errors, and 4% off-topic samples in this medical dataset. The good news? Self-supervised representations excel at finding near-duplicates, and classical anomaly detection reliably flags off-topic images. But here's the concerning part: label errors, which make up over a fifth of the data, remain the dominant unsolved challenge despite decades of research in this area.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "CleanPatrick: A Large-Scale Image Data Cleaning Benchmark" (Lukas Galke, Florian Buettner, et al., 2025) [NeurIPS 2025 Datasets and Benchmarks Track]
- Issue prevalence: 21% near-duplicates, 22% label errors, 4% off-topic
- Self-supervised methods work well for duplicates and off-topic detection
- Label errors identified as the main unsolved challenge

**TRANSITION:** "Just how bad is the label error problem? The numbers are startling..."

---

### [SLIDE 19] CleanPatrick: Label Errors Near Chance
**Time:** ~1 min | **Section:** Cleaning & Benchmarking

**SAY:**
> Despite testing every major approach – Confident Learning, NoiseRank, SelfClean, even classical methods like perceptual hashing – label error detection performed at near-chance levels across the board. This is a humbling result for our field. Even with state-of-the-art representations and sophisticated algorithms, we still can't reliably identify mislabeled images. It's a stark reminder that while we've made progress on duplicates and outliers, the core challenge of distinguishing correct from incorrect labels remains largely unsolved.

**CONTEXT** (not spoken -- for presenter reference):
- Paper references Confident Learning (Curtis G. Northcutt, Lu Jiang, Isaac L. Chuang, 2021) and other methods
- Near-chance performance across all evaluated label error detection methods
- Methods tested: Confident Learning, NoiseRank, SelfClean, perceptual hashing, SSIM
- Highlights that mislabeled image identification remains an open problem

**TRANSITION:** "While images proved challenging, preference data presents its own unique cleaning challenges..."

---

### [SLIDE 20] PrefCleanBench: Why Preferences Need Cleaning
**Time:** ~1 min | **Section:** Cleaning & Benchmarking

**SAY:**
> RLHF has transformed how we train language models, but preference labels come with their own flavor of noise – they're inconsistent, subjective, and sometimes even adversarial. The Wisconsin team recognized that while many preference cleaning methods had been proposed, we lacked systematic evaluation protocols. PrefCleanBench addresses this by separating cleaning evaluation from model training choices, giving us clean insights into what actually works for preference data alignment.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "PrefCleanBench: Clean First, Align Later" (University of Wisconsin team, 2025) [NeurIPS 2025 Poster]
- Focus on RLHF preference data cleaning challenges
- Addresses lack of systematic evaluation for preference cleaning methods
- Separates cleaning evaluation from model training confounds

**TRANSITION:** "Their comprehensive evaluation protocol tested 13 different methods across multiple datasets..."

---

### [SLIDE 21] PrefCleanBench: Coverage and Protocol
**Time:** ~1 min | **Section:** Cleaning & Benchmarking

**SAY:**
> PrefCleanBench evaluated 13 preference cleaning methods – including LLM_Judge, RwGap, Voting, InsTag, and IFD – under a unified experimental protocol across four major datasets: AnthropicHH, UltraFeedback, PKU-SafeRLHF, and HelpSteer2. This systematic approach finally gives us reproducible baselines for method-to-method comparisons, moving preference data cleaning from ad-hoc approaches to principled evaluation. It's the kind of rigorous benchmarking that will accelerate progress in RLHF data quality.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "PrefCleanBench: Clean First, Align Later" (University of Wisconsin team, 2025) [NeurIPS 2025 Poster]
- 13 methods evaluated: LLM_Judge, RwGap, Voting, InsTag, IFD, and others
- 4 datasets: AnthropicHH, UltraFeedback, PKU-SafeRLHF, HelpSteer2
- Provides reproducible baselines for preference cleaning evaluation

**TRANSITION:** "With these benchmarks establishing what works for cleaning, the next challenge becomes implementing these methods at scale – which brings us to engineering pipelines..."

---

### [SLIDE 22] Engineering Pipelines: Scale & Quality
**Time:** ~15s | **Section:** Engineering Pipelines

**SAY:**
> Moving from cleaning individual datasets to building systematic infrastructure, we need pipelines that can handle the messy reality of modern data preparation at scale. The challenge isn't just processing data once—it's creating repeatable, reliable systems that maintain quality across diverse datasets and teams.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me start with the fundamental challenge every team faces: what happens when you bring your own data..."

---

### [SLIDE 23] Theme 3: BYOD Pipeline Standardization
**Time:** ~1 min | **Section:** Engineering Pipelines

**SAY:**
> The reality is that most teams work in a "bring your own data" environment—custom datasets arrive without any guardrails or consistent hygiene standards. The Penn Fever team's Data-Preproc toolkit addresses this by focusing on three essential preprocessing steps: toxicity filtering, deduplication, and corrupted sample cleanup. Rather than reinventing these wheels for every project, they've created reusable pipeline infrastructure that enables repeatability across different teams and domains.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Data-Preproc: Open-Source Preprocessing Pipeline for VLMs" (Penn Fever team, 2025) [NeurIPS 2025 / DCVLR Workshop]
- GitHub: https://github.com/penfever/data-preproc/
- Key insight: Infrastructure approach to standardizing custom dataset preprocessing

**TRANSITION:** "Let's look at the concrete stages this pipeline implements..."

---

### [SLIDE 24] Data-Preproc: Concrete Pipeline Stages
**Time:** ~1 min | **Section:** Engineering Pipelines

**SAY:**
> Data-Preproc breaks down preprocessing into four key stages that address common multimodal data issues. The image_count_filter ensures schema consistency across samples, while image_transform handles normalization and resizing for model-ready inputs. For safety, text_toxicity_filter removes problematic content to reduce compliance risks, and hash-based deduplication eliminates repeated samples that can cause training instability. Each stage is modular and configurable for different use cases.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Data-Preproc: Open-Source Preprocessing Pipeline for VLMs" (Penn Fever team, 2025) [NeurIPS 2025 / DCVLR Workshop]
- Focus: Multimodal vision-language model preprocessing
- Key insight: Modular approach to common preprocessing challenges

**TRANSITION:** "The impact of these systematic filters becomes clear when we look at the numbers..."

---

### [SLIDE 25] Data-Preproc: Reported Pipeline Impact
**Time:** ~1 min | **Section:** Engineering Pipelines

**SAY:**
> In practice, Data-Preproc processed 5,519 input examples and passed 5,432 after combined filtering—removing 87 examples total. While this represents a small 1.6% dataset reduction, with deduplication being the primary filter, these simple metrics serve as ongoing monitoring signals for data pipeline health. The key insight isn't the dramatic filtering rate, but having measurable quality enforcement that teams can track and tune over time.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Data-Preproc: Open-Source Preprocessing Pipeline for VLMs" (Penn Fever team, 2025) [NeurIPS 2025 / DCVLR Workshop]
- Metrics: 5,519 → 5,432 examples (1.6% reduction)
- Key insight: Lightweight but systematic quality monitoring approach

**TRANSITION:** "While Data-Preproc handles custom datasets, let's see how this scales to truly massive web data..."

---

### [SLIDE 26] FineWeb: Massive Open Web Data for LLM Pretraining
**Time:** ~1 min | **Section:** Engineering Pipelines

**SAY:**
> Hugging Face's FineWeb demonstrates pipeline engineering at web scale—15 trillion tokens of curated text for open LLM training. Their aggressive deduplication alone reduces the dataset size by 50% while maintaining quality, combined with multi-stage filtering for language detection, quality scoring, and safety checks. This enables reproducible pretraining experiments at GPT-3 scale without relying on proprietary data sources.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "FineWeb: Open and Massive Web Data for LLM Pretraining" (Guilherme Penedo, Hynek Kydlicek, et al., Hugging Face, 2024) [arXiv 2024]
- URL: https://arxiv.org/abs/2406.17557
- Dataset: https://huggingface.co/datasets/HuggingFaceFW/fineweb
- Citations: ~180-220
- Key insight: Industrial-scale open preprocessing for LLM training

**TRANSITION:** "Building on this web-scale approach, DataComp-LM takes a more systematic view of data curation strategies..."

---

### [SLIDE 27] DataComp-LM: Next-Gen Language Model Training Data
**Time:** ~1 min | **Section:** Engineering Pipelines

**SAY:**
> DataComp-LM from the MLFoundations team introduces systematic experimentation for data curation, testing over 240 different filtering and deduplication strategies across web-scale text corpora for 7B parameter language models. Their systematic approach achieves a 2x improvement in downstream task performance through optimal data selection, while providing a reproducible benchmark that lets teams compare data preparation techniques at scale.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "DataComp-LM (DCLM): In Search of the Next Generation of Training Data for Language Models" (Jeffrey Li, Alex Fang, Georgios Smyrnis, Maor Ivgi, Matt Jordan, et al., 2024) [NeurIPS 2024 Datasets and Benchmarks Track]
- URL: https://arxiv.org/abs/2406.11794
- GitHub: https://github.com/mlfoundations/dclm
- Citations: ~250+
- Key insight: Systematic evaluation of data curation strategies

**TRANSITION:** "These approaches aren't limited to text—let's see how specialized domains like materials science handle data preparation..."

---

### [SLIDE 28] OMat24: Large-Scale Materials Science Dataset
**Time:** ~1 min | **Section:** Engineering Pipelines

**SAY:**
> Meta's OMat24 dataset showcases domain-specific pipeline engineering with 110 million density functional theory calculations for materials discovery. They implement specialized data validation for crystal structures and energy calculations, achieving a 3x improvement in materials property prediction through systematic curation. This demonstrates how preprocessing pipelines must adapt to scientific computing domains with their own validation requirements and quality metrics.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "OMat24: Open Materials 2024 Dataset" (Meta FAIR team, 2024-2025) [NeurIPS 2025 / AI4Mat workshop]
- URL: https://arxiv.org/abs/2410.12771
- Citations: ~30-50
- Key insight: Domain-specific preprocessing for scientific computing applications

**TRANSITION:** "Beyond domain-specific approaches, recent work shows that smart filtering strategies can dramatically impact multimodal learning..."

---

### [SLIDE 29] Multimodal Data Filtering: Quality Over Quantity
**Time:** ~1 min | **Section:** Engineering Pipelines

**SAY:**
> Recent analysis of multimodal contrastive learning reveals a fundamental insight: quality-focused filtering consistently outperforms scale-focused approaches. Rather than simply collecting more vision-language pairs, systematic filtering provides substantial gains by carefully selecting high-quality examples. This systematic analysis helps teams optimize filtering strategies specifically for multimodal foundation models.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Even more surprising is how simple techniques can revolutionize training efficiency..."

---

### [SLIDE 30] Progressive Data Dropout: Training Efficiency Revolution
**Time:** ~1 min | **Section:** Engineering Pipelines

**SAY:**
> Sometimes the most effective solutions are embarrassingly simple—progressive data dropout during training achieves significant computational speedups while maintaining model performance. By gradually reducing data usage as training progresses, teams can dramatically cut computational requirements without sacrificing final model quality. It's a reminder that sophisticated pipeline engineering sometimes means knowing when to use less data, not more.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "These pipeline approaches handle the mechanics of data preparation, but our final section explores the deeper challenge of reasoning about what data we actually need..."

---

### [SLIDE 31] Curating Reasoning: Beyond Simple Scale
**Time:** ~15s | **Section:** Reasoning & Curation

**SAY:**
> Moving beyond the engineering pipelines we just discussed, let's dive into one of the most challenging frontiers in data preparation: curating data for reasoning capabilities. Unlike traditional scaling approaches that simply throw more compute and data at the problem, effective reasoning requires fundamentally different curation strategies.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Transition from engineering focus to reasoning-specific challenges
- Sets up the specialized techniques needed for reasoning data

**TRANSITION:** "Let me start with how we can systematically discover domain-specific reasoning data..."

---

### [SLIDE 32] Domain Collection: Data Scout Pipeline
**Time:** ~1 min | **Section:** Reasoning & Curation

**SAY:**
> The Data Scout pipeline from Chirag and colleagues represents a paradigm shift in how we think about domain-specific data collection. Rather than passively scraping the internet, they use LLM-guided query generation to actively discover high-quality seed URLs for mathematics content. The results are striking - they achieve 40x more mathematical signal than general web corpora while maintaining only 0.36% of the baseline size, and they project this can scale to 35 billion math-relevant tokens. This agentic approach to corpus building is fundamentally changing how we source specialized training data.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Data Scout: LLM-Guided Domain-Specific Data Collection" (Chirag, et al., 2025) [NeurIPS 2025 Presentation]
- Key metrics: 40x improvement, 0.36% baseline, 35B token projection
- Key insight: Treating data collection as agentic pipeline rather than passive scraping

**TRANSITION:** "But finding the right data sources is only half the battle - we also need smarter selection strategies..."

---

### [SLIDE 33] Data Selection: Group-Level Influence Modeling
**Time:** ~1 min | **Section:** Reasoning & Curation

**SAY:**
> The team at 1000 Layer Networks is pioneering a crucial insight: pre-training isn't about selecting individual samples independently, but about optimizing groups of data that work well together. Their relational data influence model selects samples based on how they interact with the already-selected set, actively avoiding redundant or mutually unhelpful combinations. This group-level thinking improves compute-performance scaling and suggests we should be optimizing for set utility rather than just per-sample quality scores.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Group-Level Data Selection via Relational Data Influence" (1000 Layer Networks researchers, 2025) [NeurIPS 2025]
- Key insight: Group-level optimization vs. independent pointwise selection
- Focus on sample interactions and set utility

**TRANSITION:** "This philosophy of thoughtful curation over naive scaling is beautifully demonstrated in the OpenThoughts project..."

---

### [SLIDE 34] OpenThoughts: Reasoning Model Data Recipes
**Time:** ~1 min | **Section:** Reasoning & Curation

**SAY:**
> Ryan Marten, Nikki Muennighoff and their team have open-sourced what might be the most comprehensive study of reasoning data recipes to date. OpenThoughts provides systematic pipelines for curating multi-step reasoning examples with explicit chain-of-thought annotations, and they're seeing 15% improvements on mathematical reasoning benchmarks through targeted data composition. What's particularly valuable is that they've open-sourced the complete pipeline from raw text to reasoning-optimized training sets, giving the community a reproducible foundation to build upon.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "OpenThoughts: Data Recipes for Reasoning Models" (Ryan Marten, Nikki Muennighoff, et al., 2024) [arXiv / NeurIPS 2025]
- URL: https://arxiv.org/abs/2506.04178v2
- GitHub: https://github.com/open-thoughts/open-thoughts
- Key metric: 15% improvement on mathematical reasoning benchmarks

**TRANSITION:** "The specific insights from OpenThoughts are particularly revealing about what actually works in reasoning data..."

---

### [SLIDE 35] Reasoning Data Recipes: OpenThoughts Insights
**Time:** ~1 min | **Section:** Reasoning & Curation

**SAY:**
> The OpenThoughts findings challenge several common assumptions about data mixing. They discovered that source quality trumps diversity, with a 17% performance gap across different sources, and often the top source alone outperforms carefully crafted mixtures. For code generation specifically, response length filtering proved more effective than other heuristics. Perhaps most importantly, they're reframing reasoning as fundamentally a curation problem rather than just throwing more parameters or tokens at the challenge.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "OpenThoughts: Data Recipes for Reasoning Models" (Ryan Marten, Nikki Muennighoff, et al., 2024) [arXiv / NeurIPS 2025]
- Key metrics: 17% performance gap between sources, single-source often beats mixtures
- Key insight: Quality over diversity, reasoning as curation problem

**TRANSITION:** "These curation principles extend beyond text to multimodal reasoning as well..."

---

### [SLIDE 36] Multimodal Curation: Dense Video Captioning
**Time:** ~1 min | **Section:** Reasoning & Curation

**SAY:**
> Ranjit Krishna's team has tackled a fundamental challenge in video understanding through their MoMo pipeline. By splitting long videos into manageable clips to reduce human cognitive load during annotation, then fusing these descriptions into comprehensive narratives, they're generating captions that average 924 words per video - that's 4x longer than previous human datasets and nearly double what GPT-4 produces. This attention to annotation detail is proving to be a core driver for video-language reasoning capabilities, showing that thoughtful human curation remains irreplaceable even in our age of synthetic data.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "MoMo: Dense Video Captioning Pipeline" (Ranjit Krishna, et al., 2025) [NeurIPS 2025 / What Makes a Good Video workshop]
- Key metrics: 924 words average, 4x longer than human datasets, 2x longer than GPT-4
- Key insight: Annotation detail drives video-language reasoning capabilities

**TRANSITION:** "While these curation techniques help us build better datasets, they also introduce new security and integrity challenges that we need to address..."

---

### [SLIDE 37] Securing Assets: Privacy & Integrity
**Time:** ~15s | **Section:** Security & Integrity

**SAY:**
> Moving from curation to security, we now face a fundamental shift in how we think about data preparation. It's no longer just about quality—it's about protecting both the assets we create and the systems we build from them.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "This protection starts with reframing some of our most basic assumptions about privacy and ownership..."

---

### [SLIDE 38] Theme 4: Privacy, Ownership, Inference
**Time:** ~1 min | **Section:** Security & Integrity

**SAY:**
> The privacy landscape has fundamentally changed. We're moving beyond asking "was this individual record used in training?" to something much more powerful: "was this entire dataset used to train your model?" This shift reframes the stakes from privacy violations to ownership disputes and copyright enforcement, opening entirely new possibilities for dataset creators to prove their intellectual property was used without permission.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Dataset-level attribution enables ownership enforcement beyond individual privacy

**TRANSITION:** "This dataset-level inference capability has immediate practical implications for the industry..."

---

### [SLIDE 39] Dataset Inference: Practical Implications
**Time:** ~1 min | **Section:** Security & Integrity

**SAY:**
> Dataset inference transforms abstract ownership questions into concrete business workflows. Companies can now test whether their proprietary corpora left measurable traces in competitor models, supporting licensing audits and dispute resolution. Unlike memorization tests that look for verbatim recall, these methods detect statistical signatures—meaning even heavily processed or transformed data can still be traced back to its source.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Statistical traces enable ownership resolution beyond memorization detection

**TRANSITION:** "But this isn't just about detecting unauthorized use—it's also about preventing it through defensive strategies..."

---

### [SLIDE 40] Additional: Anti-Distillation Defensive Data
**Time:** ~1 min | **Section:** Security & Integrity

**SAY:**
> Kolter's team at Carnegie Mellon introduced a fascinating defensive approach: synthetic samples that look normal to the teacher model but actively harm student learning during distillation attempts. By maximizing the proxy model penalty, these samples make model cloning ineffective while preserving the original model's performance. This fundamentally changes the economics of open-model releases—you can share your model while making it much harder to steal.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Antidistillation Sampling: Defensive Data Preparation" (Zico Kolter, et al., 2025) [NeurIPS 2025]
- Key insight: Synthetic data can actively defend against model distillation while preserving teacher performance

**TRANSITION:** "Beyond protecting models, we also need to protect our evaluation systems from contamination..."

---

### [SLIDE 41] Integrity Threat: Benchmark Contamination
**Time:** ~1 min | **Section:** Security & Integrity

**SAY:**
> Benchmark contamination has become epidemic—models achieving suspiciously high scores because test questions leaked into training data. The solution requires treating evaluation hygiene as a data preparation responsibility, not something you fix after the fact. Decontamination techniques like rephrasing questions and shuffling options help, but the real insight is detecting models that answer correctly using only the multiple choice options, ignoring the actual question entirely.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Evaluation integrity must be addressed during data preparation, not post-hoc

**TRANSITION:** "Contamination isn't the only way training data can degrade model performance—sometimes the damage is more subtle..."

---

### [SLIDE 42] Recursive Training Risks: The 'Brain Rot' Phenomenon
**Time:** ~1 min | **Section:** Security & Integrity

**SAY:**
> We're seeing a troubling pattern: high-engagement but low-quality content causing persistent reasoning degradation that fine-tuning can't fix. This "brain rot" phenomenon reveals a critical timing issue—once junk data damages the model during pretraining, the harm is often irreversible. This challenges the common assumption that you can always clean up noise later, emphasizing the need for conservative ingestion policies from the start.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Quality damage during pretraining can be irreversible despite later fine-tuning efforts

**TRANSITION:** "This leads us to perhaps the most fundamental threat: what happens when models train on their own outputs..."

---

### [SLIDE 43] The Ouroboros Effect: Model Collapse Dynamics
**Time:** ~1 min | **Section:** Security & Integrity

**SAY:**
> Model collapse—the ouroboros eating its own tail—occurs when models recursively train on synthetic data from previous generations. We see a clear transition from generalization to memorization as the collapse begins, with data quality degrading exponentially across training generations. This isn't just a theoretical concern; as synthetic content floods the internet, preventing this recursive poisoning becomes essential for maintaining model capabilities.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Recursive training on synthetic data leads to exponential quality degradation

**TRANSITION:** "These practical security challenges point to deeper theoretical questions about how data preparation affects learning itself..."

---

### [SLIDE 44] Theoretical Foundations: Why Data Works
**Time:** ~15s | **Section:** Theoretical Foundations

**SAY:**
> Now that we've established the practical security concerns around data, let's step back and ask a fundamental question: why does data preparation actually work? What are the theoretical principles that govern how models learn from data, and how can we use these insights to prepare better datasets?

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The answer starts with a surprising connection to information theory and compression..."

---

### [SLIDE 45] Compression Theory: Understanding LLM Data Behavior
**Time:** ~1 min | **Section:** Theoretical Foundations

**SAY:**
> Here's a powerful lens for understanding data preparation: think of large language models as compression algorithms. When we view LLMs through this compression framework, we start to see clear patterns in how they acquire knowledge—they naturally prioritize data that's compressible in meaningful ways. This explains why scaling laws aren't arbitrary mathematical relationships, but actually emerge from fundamental limits on how much information can be compressed and learned efficiently.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Compression theory provides theoretical foundation for understanding LLM learning patterns

**TRANSITION:** "But this theoretical understanding reveals a practical problem we see constantly in real datasets..."

---

### [SLIDE 46] Data Quality Inequality: Real-World Challenges
**Time:** ~1 min | **Section:** Theoretical Foundations

**SAY:**
> The reality is that large-scale datasets suffer from massive quality inequality—not just obvious noise, but subtle patterns like document-level repetitions that create hidden disparities in effective training signal. What looks like a million diverse examples might actually contain the same information repeated thousands of times. We need systematic frameworks to detect these quality imbalances because they fundamentally distort how models learn and what they prioritize during training.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Quality inequality in datasets creates hidden training biases

**TRANSITION:** "So how do we synthesize all these theoretical insights into practical improvements?"

---

### [SLIDE 47] Synthesis: Geometry, Quality, Benchmarking
**Time:** ~1 min | **Section:** Theoretical Foundations

**SAY:**
> Let me tie together the key theoretical breakthroughs we're seeing. First, geometric innovations like hyperbolic dataset distillation are delivering concrete gains by matching data structure to learning objectives. Second, we're proving that quality truly dominates quantity—retaining just 20% of core data or even 1 image per class can maintain performance. Third, tools like CleanPatrick are revealing that our benchmarking itself needs fixing, with label-error detection barely above chance. The big picture is that data is becoming a controllable, engineerable object that we can synthesize, compress, filter, and defend strategically.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Hyperbolic Dataset Distillation (HDD)" (Guang Li, Zhiyang Chen, et al., 2025) [NeurIPS 2025]
- Paper: "CleanPatrick: A Large-Scale Image Data Cleaning Benchmark" (Lukas Galke, Florian Buettner, et al., 2025) [NeurIPS 2025]
- Key insight: Data preparation is transitioning from art to engineering discipline

**TRANSITION:** "These theoretical foundations point us toward an exciting future where data preparation becomes as principled as model architecture design..."

---

### [SLIDE 48] Future Outlook: The Road Ahead
**Time:** ~15s | **Section:** Future & Closing

**SAY:**
> As we look toward the future of data preparation, we're witnessing a fundamental shift from one-size-fits-all approaches to highly specialized, intelligent curation systems. The next generation of data engineering will be defined by automation, precision, and domain expertise baked directly into our pipelines.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me highlight four emerging themes that are reshaping how we think about specialized data curation..."

---

### [SLIDE 49] Emerging Themes: Specialized Data Curation
**Time:** ~1 min | **Section:** Future & Closing

**SAY:**
> We're seeing exciting domain-specific breakthroughs across the board. Chirag's Data Scout system is automating the collection of specialized datasets by leveraging LLMs to capture domain expert knowledge directly. Meanwhile, researchers are moving beyond individual sample importance to group-level data selection, where the relational influence between samples matters as much as their individual quality. Perhaps most intriguingly, difficulty filtering is becoming adaptive - systems like those developed for vision-language reasoning can now adjust their cleaning strategies based on both task complexity and model capabilities.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Data Scout: LLM-Guided Domain-Specific Data Collection" (Chirag, et al., 2025) [NeurIPS 2025 Presentation]
- Paper: "Group-Level Data Selection via Relational Data Influence" (1000 Layer Networks researchers, 2025) [NeurIPS 2025]
- Paper: "Difficulty Filtering for Vision-Language Reasoning Data" (Yosab Shin, et al., 2025) [NeurIPS 2025 / DCVLR Competition Winner]
- Related papers: Prismatic Synthesis, MoMo video captioning, Rain-Biased Sampling
- Key insight: Domain specialization is replacing generic data preparation approaches

**TRANSITION:** "These emerging themes point toward five critical research directions that will define the next decade of data engineering..."

---

### [SLIDE 50] Future Directions: Data Engineering Frontier
**Time:** ~1 min | **Section:** Future & Closing

**SAY:**
> Looking ahead, I see five critical research frontiers. First, we desperately need better label-error detection research - building on approaches like CleanPatrick-style annotations. Second, scaling joint selection and distillation under compute budgets will be essential as datasets grow exponentially. Third, we must integrate defensive techniques like Kolter's antidistillation sampling directly into our governance frameworks for IP protection. Fourth, standardizing BYOD pipelines with built-in monitoring and contamination checks is no longer optional. And finally, extending distillation techniques beyond current limitations will unlock entirely new possibilities for data efficiency.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "DataComp-LM (DCLM): In Search of the Next Generation of Training Data for Language Models" (Jeffrey Li, Alex Fang, et al., 2024) [NeurIPS 2024 Datasets and Benchmarks Track]
- Paper: "Antidistillation Sampling: Defensive Data Preparation" (Zico Kolter, et al., 2025) [NeurIPS 2025]
- Key insight: Five research frontiers will define the next decade of data preparation
- Workshop/session: Lock-LLM Workshop (antidistillation focus)

**TRANSITION:** "As we wrap up today's journey through the data preparation landscape, let me leave you with some final thoughts on where this field is heading..."
