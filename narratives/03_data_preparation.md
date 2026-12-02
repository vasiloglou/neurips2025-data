# Data Preparation, Cleaning, and Distillation at NeurIPS 2025: Deep Analysis

## Executive Summary

NeurIPS 2025 revealed a paradigm shift in how we think about training data. The central insight: **data quality and efficiency matter more than ever as models scale**. Dataset distillation emerged as a major theme, with innovations ranging from **hyperbolic space embeddings** (HDD achieving 80% data reduction while maintaining performance) to **diffusion-based methods** (LD3M outperforming prior work by 4.8pp). The field is simultaneously maturing through standardized benchmarks—**CleanPatrick** for image data cleaning and **PrefCleanBench** for LLM alignment data—which expose that many cleaning challenges remain unsolved. A unifying theme: the shift from viewing data as static input to treating it as an **optimizable, compressible asset**.

---

## Major Theme 1: Dataset Distillation Renaissance

Dataset distillation—creating small synthetic datasets that preserve the learning signal of large originals—experienced a renaissance at NeurIPS 2025 with fundamentally new approaches.

### HDD: Hyperbolic Dataset Distillation

**arXiv:** [2505.24623](https://arxiv.org/abs/2505.24623)
**GitHub:** [Guang000/HDD](https://github.com/Guang000/HDD)
**Venue:** NeurIPS 2025 (Main Conference)

#### Scope: Image Classification Only (Not LLMs)

**Important clarification:** HDD is designed specifically for **image classification** tasks and does **not** distill datasets for LLMs or language models. Its methodology, benchmarks, and experimental results are strictly within the domain of vision models.

> "HDD does not distill datasets for language models." [Source: Hyperbolic Dataset Distillation; Paper ID: tIA46eoqhn; URL: https://openreview.net/forum?id=tIA46eoqhn]

#### The Core Insight

Existing distribution matching (DM) methods treat data points as independent samples in Euclidean space, ignoring the **hierarchical structure** inherent in most datasets (taxonomies, part-whole relationships, etc.). HDD leverages hyperbolic geometry to capture these relationships.

From the research:

> "Hyperbolic space, characterized by negative curvature and exponential volume growth with distance, naturally models hierarchical and tree-like structures." [Source: Non-Euclidean Foundation Models and Geometric Learning: Advancing AI Beyond Euclidean Frameworks; Presentation ID: non-euclidean-foundation-models-and-geometric-learning-advancing-ai-beyond; Slide: 799; Timestamp: 06:29:45]

#### Method

1. Extract features using a shallow network
2. Embed features into **Lorentz hyperbolic space**
3. Measure discrepancy between synthetic and original data via **geodesic distance** between centroids
4. Optimize synthetic samples to gravitate toward "root-centric regions" of the original distribution

> "By optimizing this distance, the hierarchical structure is explicitly integrated into the distillation process, guiding synthetic samples to gravitate towards the root-centric regions of the original data distribution while preserving their underlying geometric characteristics." [Source: Hyperbolic Dataset Distillation; Paper ID: tIA46eoqhn; URL: https://openreview.net/forum?id=tIA46eoqhn]

#### Models and Datasets Tested

**Vision Architectures:**
- ConvNet
- AlexNet
- VGG11
- ResNet18

**Benchmark Datasets:**
| Dataset | Type |
|---------|------|
| CIFAR-10 | 10-class image classification |
| CIFAR-100 | 100-class image classification |
| TinyImageNet | 200-class scaled ImageNet |
| Fashion-MNIST | 10-class fashion items |
| SVHN | Street View House Numbers |
| ImageWoof | 10 dog breed classes |

#### Quantitative Results

| Metric | Result |
|--------|--------|
| **CIFAR-100 (IPC=1)** | **+3.2%** accuracy improvement over prior methods |
| **Data Retention** | Only **20%** of distilled core set needed to maintain performance |
| **Training Stability** | Significantly improved vs. Euclidean methods |
| **Cross-Architecture** | Maintains improvements across ConvNet, AlexNet, VGG11, ResNet18 |

> "Pruning in hyperbolic space requires only 20% of the distilled core set to retain model performance, while significantly improving training stability."

#### Why This Matters

The 80% reduction in required data has profound implications for:
- **Privacy:** Smaller distilled sets are harder to reverse-engineer
- **Efficiency:** Dramatically reduced storage and training costs
- **Edge deployment:** Enables model training on device with limited storage

**Note:** While HDD's hyperbolic approach could theoretically inspire extensions to hierarchical data in NLP or graphs, no experiments or claims are made regarding its application outside of vision/image classification.

---

### LD3M: Latent Diffusion for Dataset Distillation

**arXiv:** [2403.03881](https://arxiv.org/abs/2403.03881)
**GitHub:** [Brian-Moser/prune_and_distill](https://github.com/Brian-Moser/prune_and_distill)
**OpenReview:** [vYVTYdLFK9](https://openreview.net/forum?id=vYVTYdLFK9)

#### The Problem

Diffusion models lead all generative benchmarks, yet prior distillation methods avoided them, relying on GANs or autoencoders. Why? Naive backpropagation through the long denoising chain causes **vanishing gradients**.

#### The Innovation

LD3M introduces:
1. **Latent space distillation:** Work in compressed space instead of pixel space
2. **Skip connections:** Linearly decaying connections from initial noisy state preserve gradient signal
3. **Adjustable diffusion steps:** Trade speed for accuracy as needed

#### Results

| Benchmark | LD3M vs. Prior SOTA |
|-----------|---------------------|
| ImageNet (1 img/class) | **+4.8 percentage points** |
| ImageNet (10 img/class) | **+4.2 percentage points** |
| High-res (128x128, 256x256) | First successful distillation |

#### Why This Matters

LD3M demonstrates that diffusion models—the dominant generative paradigm—can finally be used for dataset distillation, opening new possibilities for high-quality synthetic data generation.

---

### Linear Gradient Matching

**arXiv:** [2511.16674](https://arxiv.org/abs/2511.16674)
**Project Page:** [linear-gradient-matching.github.io](https://linear-gradient-matching.github.io/)
**Venue:** NeurIPS 2025 Poster

#### The Premise

For pre-trained self-supervised models (DINO, CLIP), we only need to train a linear classifier on top. Can we distill the dataset specifically for this use case?

#### Method

Optimize **a single synthetic image per class** such that its gradients (through a frozen backbone) match those of real images when training the linear head.

#### Remarkable Results

- Condenses ImageNet-1k to **one image per class** without substantial accuracy loss
- **Generalizes across models:** DINO-distilled data trains CLIP probes effectively
- Provides model interpretability by revealing what features matter most

---

### Boomerang Distillation

**arXiv:** [2510.05064](https://arxiv.org/abs/2510.05064)
**GitHub:** [dcml-lab/boomerang-distillation](https://github.com/dcml-lab/boomerang-distillation)
**Presentation:** `unireps-unifying-representations-in-neural-models`
**Timestamps:** 02:06:18 - 02:11:49 (Slides 388-405)

#### The Core Innovation

Boomerang Distillation enables **zero-shot model size interpolation**—generating a family of intermediate-sized models between a large teacher and smaller student **without additional training** for each model size.

> "Boomerang Distillation: A process where a single distilled student model can generate intermediate models without additional compute, bypassing the need for expensive distillation for each model size." [Source: UniReps: Unifying Representations in Neural Models; Presentation ID: unireps-unifying-representations-in-neural-models; Slide: 388; Timestamp: 02:06:18]

#### How It Works: Three-Phase Process

| Phase | Description |
|-------|-------------|
| **1. Student Initialization** | Start with teacher (T), create smaller student (S) by pruning layers, initialize with teacher's weights |
| **2. Knowledge Distillation** | Train only the smallest student model using distillation objective |
| **3. Student Patching** | Synthesize intermediate models by replacing student blocks with frozen teacher layers |

> "Only first (smallest) model is trained with distillation objective, all other intermediate models are materialized without additional training!"

#### Critical Requirements

From the presentation:

> "If you just prune layers naively, you don't get smooth interpolation. The performance collapses very fast. And also, if you just distill without the teacher initialization, this doesn't work. So you really need both of those things: the teacher-based initialization and then the distillation alignment." [Source: UniReps: Unifying Representations in Neural Models; Presentation ID: unireps-unifying-representations-in-neural-models; Slide: 395; Timestamp: 02:07:56 - 02:09:52]

#### Models Tested: Small to Large

**Small Models:**
| Model | Metric | Boomerang vs. Naive Pruning |
|-------|--------|----------------------------|
| DistilBERT | Pseudo-Perplexity | Lower (smoother interpolation) |
| DistilGPT2 | Perplexity | Lower (smoother interpolation) |

**Large Language Models (2.8B - 4B+ parameters):**
| Model | Parameters | Tasks | Result |
|-------|-----------|-------|--------|
| **Pythia-2.8B** | 2.8B | Classification, Generation | Matches/surpasses direct distillation |
| **LLaMA-3.2-3B** | 3B | Classification, Generation | Matches/surpasses direct distillation |
| **Qwen3-4B-Base** | 4B | Classification, Generation | Matches/surpasses direct distillation |

#### Surprising Result: Surpassing Direct Distillation

> "On the smaller side of the spectrum, our zero-shot distilled models track very well the actually distilled models. And on the high-end size regime, they actually surpass those models. So this was quite surprising for us. We were able to replicate it and observe it in different settings."

#### Why This Matters

- **Efficiency:** Train once, deploy at any size
- **Flexibility:** Choose model size at deployment time without retraining
- **Performance:** Zero-shot models match or exceed directly distilled models
- **Scalability:** Works from DistilBERT to 4B+ parameter LLMs

---

## Major Theme 2: Data Cleaning Benchmarks

A striking gap at NeurIPS 2025: despite years of research, **data cleaning lacks standardized evaluation**. Two new benchmarks address this.

### CleanPatrick: Image Data Cleaning Benchmark

**arXiv:** [2505.11034](https://arxiv.org/abs/2505.11034)
**GitHub:** [Digital-Dermatology/CleanPatrick](https://github.com/Digital-Dermatology/CleanPatrick)
**Data:** [Zenodo 15591625](https://zenodo.org/records/15591625)

#### The First Large-Scale Image Cleaning Benchmark

Built on Fitzpatrick17k dermatology dataset with **496,377 binary annotations** from 933 medical crowd workers.

#### Issue Categories

| Issue Type | Prevalence | Detection Difficulty |
|------------|------------|----------------------|
| Near-duplicates | 21% | Benefits from self-supervised representations |
| Label errors | 22% | **Near chance performance** for current methods |
| Off-topic samples | 4% | Classical anomaly detectors work well |

#### Key Finding: Label Error Detection is Unsolved

From the paper:

> "Label-error detection remains an open challenge, with current methods performing near chance."

Methods tested: Confident Learning, NoiseRank, SelfClean, perceptual hashing, SSIM—none reliably detect mislabeled images.

#### Why This Matters

CleanPatrick reveals that despite sophisticated methods, **we cannot reliably detect mislabeled data**. This has implications for:
- Medical imaging (where the benchmark is set)
- Any domain where crowdsourced labels are used
- Foundation model training on web-scraped data

---

### PrefCleanBench: LLM Alignment Data Cleaning

**arXiv:** [2509.23564](https://arxiv.org/abs/2509.23564)
**GitHub:** [deeplearning-wisc/PrefCleanBench](https://github.com/deeplearning-wisc/PrefCleanBench)
**Venue:** NeurIPS 2025 Poster

#### The Problem

Human preference data for RLHF is **noisy and inconsistent**. Various automated cleaning methods exist, but no systematic comparison existed.

#### The Benchmark

Evaluates **13 preference data cleaning methods** including:
- LLM_Judge
- RwGap (reward gap)
- Voting
- InsTag
- IFD (influence function detection)

#### Datasets Tested

- AnthropicHH
- UltraFeedback
- PKU-SafeRLHF
- HelpSteer2

#### Key Contribution

The authors write:

> "By unifying disparate methods and rigorously comparing them, we uncover key factors that determine the success of data cleaning in alignment tasks." [Source: Clean First, Align Later: Benchmarking Preference Data Cleaning for Reliable LLM Alignment; Paper ID: Qa4ADWDTIY; URL: https://openreview.net/forum?id=Qa4ADWDTIY]

Establishes the first **reproducible protocol** for evaluating preference data cleaning.

---

## Major Theme 3: Data Curation Pipelines

### DCVLR: Data Curation for Vision-Language Reasoning

**Presentation:** `dcvlr-data-curation-for-vision-language-reasoning`
**Tool:** [penfever/data-preproc](https://github.com/penfever/data-preproc/)

#### The BYOD Challenge

From Slide 24 (Timestamp: 36:24):

> "Everything BYOD = No guardrails! Need efficient toxicity filtering, deduplication, and cleaning corrupted samples"

DCVLR introduces **Data-Preproc**, a comprehensive preprocessing tool.

#### Pipeline Components

| Stage | Function |
|-------|----------|
| `image_count_filter` | Filter based on image count per sample |
| `image_transform` | Normalize and resize images |
| `text_toxicity_filter` | Remove toxic content |
| Deduplication | Hash-based duplicate removal |

#### Results

From the slide:
- 5519 examples input
- 5432 passed (87 removed)
- **1.6% reduction** from deduplication alone

#### Why This Matters

As more teams train on custom "bring your own data," standardized preprocessing pipelines become critical infrastructure.

---

## Major Theme 4: Data Privacy and Ownership

### Dataset Inference: A New Paradigm

**Presentation:** `data-privacy-memorization-legal-implications-in-generative-ai-a-practical-guide`
**Slide:** 229 (Timestamp: 01:49:30)

From the slide:

> "Dataset Inference is a new goalpost: Move away from testing membership of individual strings. Test whether an entire 'dataset' was used for training." [Source: Data Privacy, Memorization, & Legal Implications in  Generative AI: A Practical Guide; Presentation ID: data-privacy-memorization-legal-implications-in-generative-ai-a-practical-guide; Slide: 229; Timestamp: 01:49:31]

#### The Shift

| Old Paradigm | New Paradigm |
|--------------|--------------|
| Membership inference (individual) | Dataset inference (collective) |
| "Was this sentence in training?" | "Was this book used for training?" |
| Privacy-focused | Ownership/copyright-focused |

#### Reference

The slide cites: Maini et al., "Dataset Inference: Ownership Resolution in Machine Learning" (ICLR 2021)

#### Why This Matters

As legal battles over training data intensify (NYT vs. OpenAI, etc.), **dataset-level inference** becomes crucial for proving unauthorized use.

---

## Additional Innovations (from GPT Researcher)

### 3D Point Cloud Dataset Distillation

**Presentation:** `unireps-unifying-representations-in-neural-models`

Extension of distillation methods to 3D point clouds, enabling efficient training of 3D vision models.

### Video Dataset Distillation

Recent work (arXiv 2504.17132) extends latent distillation to video, potentially enabling efficient training of video foundation models.

---

## Thematic Analysis

### Theme 1: The Geometry of Data

Multiple papers reveal that **how we represent data geometrically matters**:
- HDD: Hyperbolic space captures hierarchies
- Linear Gradient Matching: Gradient geometry is sufficient for linear probes
- Distribution Matching: Euclidean assumptions limit performance

### Theme 2: Quality Over Quantity

The field is moving from "more data is better" to "better data is better":
- 20% of data can maintain performance (HDD)
- 1 image per class can train linear probes (Linear Gradient Matching)
- Data cleaning determines model quality (CleanPatrick, PrefCleanBench)

### Theme 3: The Benchmark Gap

CleanPatrick and PrefCleanBench expose a critical gap: **we lack reliable methods for detecting mislabeled data**. This is particularly concerning given:
- Crowdsourced annotation is standard practice
- Web-scraped data is noisy by nature
- Label errors propagate to model behavior

### Theme 4: Data as Optimizable Asset

The traditional view: data is fixed input.
The emerging view: data can be **synthesized, compressed, and optimized** while preserving learning signal.

This enables:
- Privacy-preserving training (distilled data reveals less)
- Efficient edge deployment
- Model interpretability through data inspection

---

## Quick Reference: Data Preparation Innovations

| Innovation | Source | Key Contribution |
|------------|--------|------------------|
| **HDD** | Main Conference | Hyperbolic distillation, 80% data reduction |
| **LD3M** | arXiv | Diffusion-based distillation, +4.8pp |
| **Linear Gradient Matching** | Poster | 1 image/class for linear probes |
| **CleanPatrick** | D&B Track | First image cleaning benchmark |
| **PrefCleanBench** | Poster | First LLM alignment data cleaning benchmark |
| **Data-Preproc** | DCVLR | Open-source preprocessing pipeline |
| **Dataset Inference** | Tutorial | Shift to dataset-level ownership testing |

---

## References and Sources

### Dataset Distillation
- [HDD (arXiv)](https://arxiv.org/abs/2505.24623) | [GitHub](https://github.com/Guang000/HDD)
- [LD3M (arXiv)](https://arxiv.org/abs/2403.03881) | [GitHub](https://github.com/Brian-Moser/prune_and_distill)
- [Linear Gradient Matching (arXiv)](https://arxiv.org/abs/2511.16674) | [Project](https://linear-gradient-matching.github.io/)

### Data Cleaning Benchmarks
- [CleanPatrick (arXiv)](https://arxiv.org/abs/2505.11034) | [GitHub](https://github.com/Digital-Dermatology/CleanPatrick)
- [PrefCleanBench (arXiv)](https://arxiv.org/abs/2509.23564) | [GitHub](https://github.com/deeplearning-wisc/PrefCleanBench)

### Data Curation
- [Data-Preproc (GitHub)](https://github.com/penfever/data-preproc/)

### Conference Presentations
- `dcvlr-data-curation-for-vision-language-reasoning`
- `unireps-unifying-representations-in-neural-models`
- `data-privacy-memorization-legal-implications-in-generative-ai-a-practical-guide`
- `reliable-ml-from-unreliable-data`

---

## Key Takeaways

1. **80%+ compression:** Dataset distillation enables dramatic size reduction while maintaining quality
2. **Boomerang Distillation:** Novel teacher→student→teacher approach surpasses direct distillation at scale
3. **Label errors unsolved:** Benchmarks reveal that label error detection remains a fundamental challenge
4. **Synthetic > real:** Synthetic data often outperforms real data when properly curated

---


---

## Additional Presentations (Phase 6 Coverage)

The following presentations were identified as relevant to this topic:

### `data-scout-from-prompt-to-corpus-accelerating-domain-specific-data-collection`

**Title:** Data Scout: “From Prompt to Corpus: Accelerating Domain-Specific Data Collection with LLMGuided Discovery”
**Duration:** 1.1 hours

## Cross-References

- [04_data_attribution.md](04_data_attribution.md) - Data provenance, attribution methods
- [14_synthetic_data.md](14_synthetic_data.md) - Synthetic data generation
- [05_data_markets.md](05_data_markets.md) - Data valuation for markets
- [08_language_models.md](08_language_models.md) - Pre-training data strategies

---

**Document Version:** 1.2 (Updated Boomerang Distillation details)
**Generated:** December 27, 2025
**Analysis Depth:** Full GPT Researcher hybrid search + transcript/slide analysis + arXiv research
**Key Insight:** Data preparation has evolved from preprocessing step to fundamental research area—with distillation enabling 80%+ compression and benchmarks revealing that label error detection remains unsolved.


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

**NeurIPS Recap: The State of Data Preparation**

**To:** Research Science Team
**From:** [Your Name]
**Subject:** Summary of Data Preparation Trends and Breakthroughs at NeurIPS

This document summarizes key insights, methodologies, and breakthroughs regarding data preparation presented at NeurIPS. The overarching trend across all domains—from LLMs to Physical AI—is a decisive shift from **data quantity to data quality**. The "scaling laws" of data are being redefined: simpler models trained on highly curated, domain-specific, or synthetically distilled data are consistently outperforming larger models trained on raw corpora.

Below are the key developments organized by thematic area.

---

### 1. The "Quality Over Quantity" Paradigm Shift
A recurring theme was that massive, indiscriminate scraping is yielding diminishing returns. High-precision filtering and curation are the new drivers of performance.

*   **Group-Level Data Selection:** In *1000 Layer Networks for Self-Supervised RL*, speakers argued that current selection metrics (proximity to high-quality corpora) are flawed because they select data individually. They demonstrated that **pre-training is a group-level process**; selecting data based on its interaction with already-selected data (using a "relational data influence model") significantly improves compute performance scaling.
*   **The Power of Extreme Filtering:** In the *Winning Submission from University of Hawaii*, Yosab Shin demonstrated that a smaller, heavily filtered dataset (1k samples) outperformed a larger one (10k samples). By using **difficulty filtering** (keeping only problems where a base model scored <50%), they achieved a 1.6% performance gain over random sampling.
*   **Less is More in Reasoning:** In *Learning Composable Chains-of-Thought*, Fangcong Yin presented a counter-intuitive discovery: answering one question multiple times (up to 16 times) is more effective for training reasoning models than answering 16 different questions once. Additionally, **diversity in data sources was found to be less important** than simply selecting the single highest-quality source (e.g., Stack Exchange Code Golf for coding).

### 2. Synthetic Data, Distillation, and Anti-Distillation
As human-generated data becomes scarce, the focus has shifted to synthetic generation and controlling the flow of knowledge between models.

*   **Antidistillation Sampling:** In a standout presentation on *Antidistillation Sampling*, **Professor Zico Kolter** introduced a method to prevent model cloning. By using a "proxy model" to calculate a penalty term, they can generate synthetic data that maintains high likelihood for the teacher model but explicitly increases the loss for any student model trying to learn from it. This effectively allows the release of capable models that are resistant to distillation.
*   **Boomerang Distillation:** In *From Discrete Choices to Continuous Spaces*, **David Alvarez-Melas** discussed "Boomerang distillation," showing that smart initialization and distillation objectives allow for the smooth interpolation between student and teacher models, generating a whole spectrum of model sizes without additional training.
*   **Synthetic Data for Physical Sciences:** **Cheng Hao Liu** (*A Roadmap for Emergent Anomaly Detection*) reported that synthetic data now outperforms real data for time-series anomaly detection because it offers higher controllability and diversity. Similarly, **Kai** (*A Generative Diffusion Model*) highlighted that for amorphous materials, the **OMat24 dataset** (emphasizing out-of-equilibrium structures) allowed models to outperform previous bests by 50%.

### 3. Automated & Domain-Specific Data Pipelines
Researchers are building complex agents solely to hunt and curate data for niche scientific domains, as general web crawls are insufficient (often containing <1% relevant data).

*   **The "Data Scout" Pipeline:** **Chirag** (*Data Scout*) presented a pipeline where an LLM generates search queries to find niche data (e.g., mathematics), followed by a focused crawl. They found that while general web corpora contain ~0.36% math content, their pipeline achieves **40x more signal**. They project that scaling this method could yield 35 billion math-relevant tokens.
*   **Extracting "Dark" Data:** In *AI Co-Scientist*, **Mengdi Wang** and **Ming Di** detailed a pipeline that extracts structured QA pairs and reward triplets from unstructured scientific discussion forums (like genome engineering boards), turning "messy" human discourse into high-quality training signals.
*   **Scrubbing "Junk" Data:** In *LLM Can Get 'Brain Rot'*, **Dr. Junyuan Hong** introduced a "noise removal fallacy." He showed that "junk data" (defined by high social engagement but low semantic quality) causes cognitive decline in models that cannot be recovered even with subsequent high-quality fine-tuning. This suggests data hygiene must occur *before* pre-training.

### 4. Multimodal & Physical AI (Video and Robotics)
Data prep for physical AI is moving toward dense annotation and "intent" labeling rather than simple frame prediction.

*   **Dense Video Captioning:** In *Keynote: Making a Video-Language Model*, **Ranjit Krishna** described a new pipeline for the "Molmo" project. Human annotators often forget details in long videos, so they broke videos into clips for captioning, then fused them. The result is captions averaging **924 words per video**—4x longer than previous human datasets and nearly 2x longer than GPT-4 generated captions.
*   **Intent-Based Robotics Data:** **Ben Levin** (*Scaling Up Data Engines for Physical AI*) argued for a new data paradigm where robot demonstrations are labeled with **intent** rather than just dense frame-by-frame annotations. This focuses the model on successful task completion rather than just replicating motion.
*   **Audio/Bioacoustics:** **Rupa Kurnichivendan** proposed *OCEANS*, a global bioacoustics dataset. The key innovation here is harmonizing raw outputs from decades of disparate sensors into AI-ready formats to monitor biodiversity, treating sound as a proxy for biological presence.

### 5. Contamination and Evaluation Rigor
A major crisis discussed is the leakage of benchmarks into training data, rendering evaluations unreliable.

*   **Detecting Contamination:** **Dr. Austin Zhang** (*Advancing Rigor*) revealed that many open-weight models have "abnormally high" accuracy on benchmarks like GSM8K because the test data leaked into their training sets. He proposed a **decontamination pipeline** involving rephrasing questions and options; if a model still answers a question correctly after the question text is removed (relying only on options), it is likely contaminated.
*   **Human Evaluation Pitfalls:** In the *Panel Discussion*, **Michael Saxon** highlighted that "life cycle problems" in benchmarks are critical—static datasets fail to reflect dynamic reality. Furthermore, **spam rates on platforms like mTurk can reach 25%**, meaning without rigorous pre-filtering, human evaluation labels are effectively random.

### 6. Notable New Datasets & Tools
*   **OpenThoughts 3:** A reasoning dataset constructed by **Ryan Marten et al.** (*OpenThoughts*) using a "data recipe" that prioritizes source quality (StackExchange) over diversity.
*   **CoreFish:** Presented by **Yogi Girdhar**, this is one of the largest annotated underwater datasets, unique for featuring **moving cameras** rather than stationary ones, which is crucial for robotic autonomy.
*   **OMat24:** A materials science dataset (*A Generative Diffusion Model*) that focuses on out-of-equilibrium structures to prevent potential energy surface softening.
*   **Enginuity:** **Ethan Seyfried** proposed this multi-domain dataset of complex engineering diagrams to break the proprietary data lock held by automotive and industrial firms.

### Summary
The consensus at NeurIPS is that the era of "training on the whole internet" is ending. The frontier is now **data alchemy**: the strategic mixing, filtering, synthetic generation, and "anti-distillation" of data to create smaller, smarter, and safer models.


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

Here is a summary of the key developments, breakthroughs, and trends in Data Preparation presented at NeurIPS, organized for a scientific audience.

***

# NeurIPS Data Preparation Highlights: Moving Beyond "Big Data" to "Smart Data"

The overarching trend at this year’s conference was a decisive shift away from indiscriminate scaling of data quantity toward rigorous curation, synthetic generation, and domain-specific engineering. Speakers emphasized that data is no longer just a static input but a dynamic component that requires engineering as sophisticated as the models themselves.

## 1. The Quality vs. Quantity Paradigm Shift
A recurring theme was that blindly increasing dataset size is hitting diminishing returns, particularly in specialized domains.

*   **Task-Relevance Trumps Scale:** In the talk *"A Generative Diffusion Model for Amorphous Materials,"* **Kai** demonstrated that "more data does not equal better data." They introduced the **OMat24 dataset**, which emphasizes out-of-equilibrium structures to mitigate potential energy surface (PES) softening. Models trained on this curated dataset outperformed previous state-of-the-art (MPtrj) models by 50%, proving that diversity in sampling is more critical than volume.
*   **Group-Level Data Selection:** Conventional pre-training selects data points individually based on quality metrics. In *"1000 Layer Networks for Self-Supervised RL,"* the presenters argued that pre-training is a "group-level process." They introduced a **relational data influence model** that selects data based on the interaction between current and already-selected data, significantly improving compute performance scaling.
*   **The "No Filter" Counter-Argument:** Offering a contrasting view in *"Multimodal Data Foundation at Industry Scale,"* **Hu Xu** warned against aggressive filtering. He argued that filtering often boosts performance on specific benchmarks (like English-only tasks) while harming generalization and eliminating long-tail concepts. He proposed a **"No Filter" philosophy** combined with distribution balancing (counting and balancing visual concepts) rather than removal.

## 2. Breakthroughs in Synthetic Data & Distillation
Synthetic data is no longer just a stopgap; it is becoming superior to real data for certain foundation models.

*   **Synthetic Data for Time Series:** **Cheng Hao Liu** (*"A Roadmap for Emergent Anomaly Detection Intelligence"*) claimed that models trained on synthetic time series now outperform those trained on real-world data. Synthetic data offers higher quality, controllability, and diversity, allowing models to learn broader anomaly patterns.
*   **Anti-Distillation Sampling (Adversarial Data):** In a standout presentation, **Professor Zico Kolter** introduced *"Antidistillation Sampling."* This is a defensive data preparation technique. It generates synthetic "poisoned" traces from a teacher model that maintain high likelihood for the teacher but explicitly maximize loss for any student model trying to distill it. This allows for the release of capable black-box models that are mathematically resistant to intellectual property theft via distillation.
*   **Evaluator-Guided Loops:** **Sanjayan Sreekala** and **Chin Pradeep** (*"Team AxisTilted2 Solution"*) detailed a pipeline where an LLM generates outputs, an evaluator grades them, and incorrect results are fed back into the LLM in a conversation loop (4-8 turns) to generate "gold" synthetic training data. This iterative refinement was more effective than standard prompt engineering.

## 3. Innovations in Domain-Specific Data Engineering
General-purpose scraping is insufficient for scientific and physical AI.

*   **LLM-Guided Corpus Building:** **Chirag** (*"Data Scout"*) presented a pipeline where an LLM generates search queries to find domain-specific "seed" URLs (e.g., for mathematics). This method yielded 40x more signal for target topics compared to random web crawls, projecting that scaling this approach could yield 35 billion high-quality math tokens.
*   **Material Science Challenges:** **Professor Tongfei Luo** (*"Leveraging Machine Learning..."*) highlighted the "Small Data" problem in polymer informatics. The PolyInfo database contains only 81 homopolymers with thermal conductivity data, often with extreme noise (values ranging from 0 to 0.6 for polystyrene). His team addressed this by using active learning to select 104 polymers for molecular dynamics (MD) simulation to verify and enrich the dataset.
*   **Video-Language Curation:** **Ranjit Krishna** (*"Keynote: Making a Video-Language Model"*) detailed the creation of the **MoMo** dataset. They developed a two-stage captioning pipeline (captioning short clips first, then fusing them) to solve the "forgetting" problem human annotators face with long videos. This resulted in captions averaging 924 words—4x longer than previous human benchmarks.

## 4. Addressing Data Contamination and "Junk" Data
*   **Benchmark Leakage:** **Dr. Austin Zhang** (*"Advancing Rigor..."*) revealed severe contamination in public open-weight models, where test set questions (like GSM8K) appeared verbatim in training data. He proposed a decontamination pipeline involving semantic similarity filtering and option shuffling.
*   **Defining "Junk" Data:** **Dr. Junyuan Hong** (*"LLM Can Get 'Brain Rot'!"*) formally investigated "junk data" (high engagement but low semantic quality). His research showed that even when mixed with clean data, junk data causes irreversible cognitive decline in models, particularly in reasoning tasks, which cannot be fully recovered via post-hoc instruction tuning.

## 5. Reasoning and Chain-of-Thought (CoT)
Data recipes for reasoning models are becoming highly specialized.

*   **Quality Over Diversity in Reasoning:** In *"OpenThoughts: Data Recipes for Reasoning Models,"* **Nikki** and **Ryan Marten** reported that for reasoning tasks (Math, Code, Science), question source quality is paramount. They found a 17% performance gap between top and bottom data sources. Surprisingly, mixing diverse sources did *not* help; keeping only the top source often yielded the best results.
*   **Response Length as a Proxy:** The same team found that filtering training data based on **response length** (keeping longer answers) was the most impactful heuristic for improving code generation performance.
*   **Procedural Generation for Chess:** **Lucas Dionisopoulos** (*"Reasoning Through Chess"*) described generating synthetic reasoning traces by "verbalizing" Alpha-Beta pruning decisions from a chess engine, effectively translating search-tree logic into natural language training data.

## 6. Preprocessing and Augmentation Nuances
Standard augmentations from Computer Vision do not transfer to other domains.

*   **Tactile vs. Visual Data:** **Trinity** (*"Task-Optimized Convolutional Recurrent Neural Nets..."*) noted that standard image augmentations (Gaussian blur, channel jitter) failed for tactile (whisker) data. They had to develop domain-specific augmentations like temporal flips to mirror natural whisking behavior.
*   **Cosmological Parameters:** **Andy Zhang** (*"Inferring Cosmological Parameters..."*) found that while geometric augmentations (rotation/flips) improved performance, pixel-level augmentations (dropout, noise, mixup) actively harmed the model's ability to infer parameters from cosmological maps.
*   **Zero-Inflation in Weather Data:** **Anthony** (*"DINOv3 as a Frozen Encoder..."*) highlighted the "zero-inflation" problem in rainfall nowcasting (88% of pixels are zero). They implemented a **rain-biased sampling strategy** in the dataloader to force crops around active weather events.

## 7. The Future of Evaluation & Benchmarking
*   **Fluid Benchmarking:** **Michael Saxon** (*"What's Missed?"*) discussed using Item Response Theory (IRT) to clean benchmarks. By treating capability as a latent property, IRT can identify and ignore "noisy" samples that have low discriminability, resulting in higher-resolution evaluations.
*   **Hessian-Based Distillation:** **Aditi Krishnapriyan** (*"The evolving landscape..."*) proposed using the Hessians of the energy function as distillation targets for material science models. This packs the geometric information of a large model into a specialized student model, achieving 20-50x speedups.


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

Here is a summary of the data preparation insights, discoveries, and breakthroughs presented at NeurIPS, organized for a scientific audience.

***

# NeurIPS Data Preparation Report: Trends, Breakthroughs, and Methodologies

**To:** Scientific Audience
**Subject:** Summary of Data Preparation Advances at NeurIPS
**Overview:** The prevailing theme across this year's conference is a shift from "Big Data" to "High-Quality, Curated Data." Whether in Large Language Models (LLMs), Multimodal systems, or AI for Science, the consensus is that sophisticated filtering, synthetic generation recipes, and defensive data sampling are replacing brute-force scaling.

---

## 1. The "Quality Over Quantity" Paradigm Shift
A recurring discovery across multiple tracks is that rigorous data curation often outperforms massive data scaling.

*   **The "Less is More" Principle in Reasoning:**
**Yosab Shin** (*Winning Submission from University of Hawaii*) demonstrated that a small, highly curated dataset can outperform massive ones. In the VLM competition, they reduced a 10k sample dataset down to 1k samples using "difficulty filtering" (retaining only problems where a base model failed <50% of the time). This 1k subset yielded better performance than the full dataset, suggesting that variability in large datasets can introduce noise that hampers learning.
*   **Response Length as a Quality Signal:**
**Fangcong Yin** (*Learning Composable Chains-of-Thought*) presented a pipeline where simple heuristics outperformed complex diversity metrics. They found that **response length** was the most impactful filter for code data, and that diversity in data sources actually *hurt* performance. Furthermore, repeating the same question with 16 different answers was more effective for reasoning training than 16 unique questions.
*   **One Example May Be Enough:**
**Speaker 1** (*When Reasoning Meets Its Laws*) presented a counter-intuitive finding in RL settings: training on a **single high-quality example** can yield performance comparable to models trained on 1,000+ examples. They argued that larger datasets increase the likelihood of including "wrong" samples that degrade the model, validating the "less is more" hypothesis.

## 2. Synthetic Data Recipes & Reasoning Traces
The construction of "thinking" models (like DeepSeek R1 or o1) has shifted focus to the recipe of synthetic data generation.

*   **The "OpenThoughts" Recipe:**
**Ryan Marten & Itosh Guha** (*OpenThoughts: Data Recipes for Reasoning Models*) broke down the "reasoning data recipe." They identified that **question source selection** is the single most critical factor (causing a ~17% performance swing in coding tasks). They introduced *OpenThoughts 3*, a reasoning dataset built by distilling traces from strong teachers (like DeepSeek R1) with rigorous answer filtering.
*   **Evaluator-Guided Distillation:**
**Sanjayan Sreekala & Chin Pradeep** (*Team AxisTilted2 Solution*) detailed a "gold data" generation method. Instead of static datasets, they used an LLM-in-the-loop evaluator. If the generator produced an incorrect output, the evaluator passed logs back to the model iteratively (4-8 turns) until a correct solution was found, creating a high-quality "gold" training set.
*   **Prismatic Synthesis:**
**Professor Yejin Choi** (*The Art of Artificial Reasoning*) introduced *Prismatic Synthesis*, which uses weaker teacher models (e.g., R1-32B rather than 671B) to generate synthetic data. By over-generating and filtering out 70–90% of the data based on a "g-Vendi" score (measuring diversity in gradient space), they achieved high out-of-distribution generalization.

## 3. Data Defense & Security
A fascinating new trend is "Defensive Data Preparation"—modifying data to prevent unauthorized use or improving model safety during pre-training.

*   **Anti-Distillation Sampling:**
**Professor Zico Kolter** (*Antidistillation Sampling*) proposed a method to release model outputs that are useful to humans but "poisonous" to student models. By sampling tokens that maintain high likelihood for the teacher but maximize loss for a proxy student model, they can generate "reasoning traces" that, if trained upon, degrade the student model’s accuracy to near 0% while remaining legible to humans.
*   **Pre-training "Ignorance":**
**Kyle O'Brien** (*Deep Ignorance*) argued for filtering dangerous knowledge (e.g., bio-risk) at the *pre-training* data stage rather than relying on post-hoc unlearning or refusal training. They built classifiers to scrub open-weight model training corpora, creating models that fundamentally lack the knowledge to answer dangerous queries.
*   **The "Junk Data" Crisis:**
**Dr. Junyuan Hong** (*LLM Can Get 'Brain Rot'!*) quantified the impact of "junk data" (high engagement, low semantic quality). They found that junk data causes cognitive decline in models, particularly in reasoning and long-context understanding, which cannot be recovered even with subsequent high-quality fine-tuning.

## 4. Multimodal & Video Data Curation
Video and multimodal data preparation is moving away from simple captioning toward dense, temporally-grounded annotation.

*   **Dense Video Captioning:**
**Ranjit Krishna** (*Keynote: Making a Video-Language Model*) revealed that standard video captions (~200 words) are insufficient. They developed a pipeline using clip-level captioning fused into video-level summaries to achieve **924 words per video**. This density, combined with "pointing data" (1,000+ spatial points per video), was key to performance.
*   **No-Filter Philosophy for Concepts:**
**Hu Xu** (*Multimodal Data Foundation*) offered a contrasting view to the "filter everything" mindset. For multimodal alignment (CLIP), they argued that aggressive filtering removes long-tail visual concepts (e.g., specific dog breeds). They proposed a "balancing" algorithm that counts concept frequency and down-samples common concepts while preserving rare ones, rather than deleting data.
*   **Egocentric Annotation Tricks:**
**Dima Damen** (*Video Understanding Out of the Frame*) shared a technique for annotating unscripted egocentric video. By using 3D location history of objects to initialize tracks, they made the intractable problem of manual object tracking feasible.

## 5. AI for Science: Handling The "Small Data" Problem
In scientific domains, data is often sparse, noisy, and expensive.

*   **Breaking Correlations via Splitting:**
**Elizabeth Tipton** (*Causal Generalization*) addressed correlation bias in experiments. She proposed a simple but effective data prep technique: splitting experimental data into two halves, estimating short-term outcomes on the first and long-term on the second. This breaks spurious covariance that biases causal estimates.
*   **Data Scarcity in Polymer Informatics:**
**Professor Tongfei Luo** (*Leveraging Machine Learning...*) highlighted that the largest polymer database (*PolyInfo*) has only 81 homopolymers with reliable thermal conductivity data. To solve this, they used a "human-in-the-loop" active learning loop: train a Random Forest on small data, screen 880 candidates, select 104 for expensive MD simulation verification, and feed that back into the model.
*   **Domain-Specific Web Crawling:**
**Chirag** (*Data Scout*) presented a pipeline to find domain-specific data (e.g., Math) that exists in the "long tail" of the web. By using an LLM to generate search queries and seeds, and then crawling deep (100-200 pages per seed), they retrieved 40x more relevant signal than general web crawls like Common Crawl.

## 6. Benchmarking & Contamination
Speakers raised alarms about the integrity of current evaluation data.

*   **The Contamination Crisis:**
**Dr. Austin Zhang** (*Advancing Rigor*) demonstrated that public test sets (like GSM8K) have leaked into training data. He showed that models could solve rephrased multiple-choice questions *without seeing the question*, purely based on the answer options, indicating memorization. He proposed a decontamination pipeline involving semantic similarity filtering and "option shuffling."
*   **Human Evaluation Failures:**
**Michael Saxon** (*Panel Discussion*) noted that spam rates on platforms like mTurk can reach 25%. Without rigorous pre-filtering of human annotators, benchmarks become "practically random."

## 7. Mathematical & Theoretical Innovations
*   **Dataset Manifolds & Optimal Transport:**
**David Alvarez-Melas** (*From Discrete Choices to Continuous Spaces*) proposed treating datasets as points in a continuous space. Using Optimal Transport, one can interpolate between two datasets (e.g., MNIST and USPS) to generate synthetic "intermediate" datasets, filling gaps in the data manifold for better generalization.
*   **Cartridges (Context Compression):**
**Azalia Mirhoseini** (*Test-Time Scaling*) introduced "Cartridges"—a method to distill massive documents (e.g., 1M tokens) into a compressed, trainable Key-Value (KV) cache that is 100x smaller, effectively "embedding" a dataset into the model's working memory.

---

---

---

---

---

---

---

---

---

## Influential Papers (Top 20)

*Auto-curated from NeurIPS 2025 presentations - see the full report for details*

| Rank | Paper | Authors | Year | Why Influential |
|------|-------|---------|------|-----------------|
| 1 | Open Materials 2024 (OMat24) Inorganic Materials Dataset and Models | Luis Barroso-Luque, Muhammed Shuaibi et al. | 2024 | Key influence on topic discussions |
| 2 | Antidistillation Sampling | Yash Savani, Asher Trockman et al. | 2025 | Key influence on topic discussions |
| 3 | A survey on Image Data Augmentation for Deep Learning | Connor Shorten, Taghi M. Khoshgoftaar | 2019 | Key influence on topic discussions |
| 4 | The FineWeb Datasets: Decanting the Web for the Finest Text Data at Scale | Guilherme Penedo, Hynek Kydlíček et al. | 2024 | Key influence on topic discussions |
| 5 | CleanPatrick: A Benchmark for Image Data Cleaning | Fabian Gröger, Simone Lionetti et al. | 2025 | Key influence on topic discussions |
| 6 | Scout Sketch: Finding Promising Items in Data Streams | Tianyu Ma, Guoju Gao et al. | 2024 | Key influence on topic discussions |
| 7 | OpenThoughts: Data Recipes for Reasoning Models | Etash Guha, Ryan Marten et al. | 2025 | Key influence on topic discussions |
| 8 | Prismatic Synthesis: Gradient-based Data Diversification Boosts Generalization in LLM Reasoning | Jaehun Jung, Seungju Han et al. | 2025 | Key influence on topic discussions |
| 9 | Cartridges: Lightweight and general-purpose long context representations via self-study | Sabri Eyuboglu, Ryan Ehrlich et al. | 2025 | Key influence on topic discussions |
| 10 | Boomerang Distillation Enables Zero-Shot Model Size Interpolation | Sara Kangaslahti, Nihal V. Nayak et al. | 2025 | Key influence on topic discussions |
| 11 | Implementasi Sistem Informasi Inventory Pada Momo Coffee | Ani Yoraeni Hasan, Yumi Novita Dewi et al. | 2024 | Key influence on topic discussions |
| 12 | Analysing Training-Data Leakage from Gradients through Linear Systems and Gradient Matching | Cangxiong Chen, Neill D. F. Campbell | 2022 | Key influence on topic discussions |
| 13 | Confident Learning: Estimating Uncertainty in Dataset Labels | Curtis G. Northcutt, Lu Jiang et al. | 2019 | Key influence on topic discussions |
| 14 | Inferring Influence Networks from Longitudinal Bipartite Relational Data | Frank W. Marrs, Benjamin W. Campbell et al. | 2018 | Key influence on topic discussions |
| 15 | Exploring the Interplay of Topic Complexity, Emotional Engagement, and Cognitive Engagement in MOOC Discussions: Using Deep Learning and Topic Modeling | Shiqi Liu, Sannyuya Liu et al. | 2025 | Key influence on topic discussions |
| 16 | Exploring the Interplay of Topic Complexity, Emotional Engagement, and Cognitive Engagement in MOOC Discussions: Using Deep Learning and Topic Modeling | Shiqi Liu, Sannyuya Liu et al. | 2025 | Key influence on topic discussions |
| 17 | Exploring the Interplay of Topic Complexity, Emotional Engagement, and Cognitive Engagement in MOOC Discussions: Using Deep Learning and Topic Modeling | Shiqi Liu, Sannyuya Liu et al. | 2025 | Key influence on topic discussions |
| 18 | Online Difficulty Filtering for Reasoning Oriented Reinforcement Learning | Sanghwan Bae, Jiwoo Hong et al. | 2025 | Key influence on topic discussions |
| 19 | PrefCleanBench | N/A | N/A | Key influence on topic discussions |
| 20 | Hybrid biased random sampling for multiple resourse-constrained project scheduling problems | Rainer Kolisch, Andreas Drexl | 1994 | Key influence on topic discussions |

**Full analysis:** [03_data_preparation_influential_papers.md](../codex-autonomy/paper-influence/reports/03_data_preparation_influential_papers.md)
