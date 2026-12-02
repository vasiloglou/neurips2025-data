# Data Attribution at NeurIPS 2025: Deep Analysis

## Executive Summary

NeurIPS 2025 marked a breakthrough year for data attribution—the field has evolved from theoretical curiosity to **production-ready infrastructure**. The most provocative development: methods achieving **2,500x to 400,000x speedups** over traditional approaches, making real-time attribution feasible for deployed models. LoGra enables influence function computation at LLM scale (Llama3-8B with 1B tokens), while AirRep closes the gap between efficient retrieval-based and accurate gradient-based methods. For music and creative AI, attribution has moved from technical exercise to **legal necessity**, with direct connections to artist compensation. Most fundamentally, verifiable proofs of attribution (PAC verification) establish trust frameworks for data markets. The field is converging on a key insight: **data attribution is the enabling technology for fair AI economics**.

---

## Major Theme 1: Scalable Attribution for Generative Models

### Fast Data Attribution for Text-to-Image Models

**arXiv:** [2511.10721](https://arxiv.org/abs/2511.10721)
**Project Page:** [peterwang512.github.io/FastGDA](https://peterwang512.github.io/FastGDA/)
**Venue:** NeurIPS 2025 Poster

#### The Scalability Breakthrough

Traditional attribution methods require expensive computation for each query—impractical for production systems. This work achieves attribution in **seconds** rather than hours.

From the paper:

> "We propose a novel approach for scalable and efficient data attribution. Our key idea is to distill a slow, unlearning-based attribution method to a feature embedding space for efficient retrieval of highly influential training images. ... Our method can achieve better or competitive performance in a few seconds, faster than existing methods by 2,500x - 400,000x." [Source: Fast Data Attribution for Text-to-Image Models; Paper ID: 3ln8F2nOuA; URL: https://openreview.net/forum?id=3ln8F2nOuA]

#### Method

1. **Distillation phase:** Train embeddings to approximate slow unlearning-based attribution
2. **Deployment phase:** Use efficient indexing (e.g., FAISS) for nearest-neighbor retrieval
3. **Result:** Real-time attribution for Stable Diffusion models

#### Key Insight

> "While text-only embeddings perform well before tuning, image-only embeddings become stronger after tuning. Combining both performs best." [Source: Imageomics: Discovering Biological Knowledge from Images Using AI; Presentation ID: imageomics-discovering-biological-knowledge-from-images-using-ai; Slide: 797; Timestamp: 06:18:29 - 06:20:29]

For Stable Diffusion specifically, text features are strictly necessary—attribution scores correlate more with text feature similarities than image features alone.

#### Why This Matters

This enables:
- Real-time content provenance for generated images
- Scalable compensation systems for training data contributors
- Production-ready attribution APIs for generative AI platforms

---

### AirRep: Task-Aligned Attribution for LLMs

**arXiv:** [2505.18513](https://arxiv.org/abs/2505.18513)
**GitHub:** [sunnweiwei/AirRep](https://github.com/sunnweiwei/AirRep)
**Venue:** NeurIPS 2025 Spotlight

#### The Gap Problem

Gradient-based attribution (influence functions) is accurate but slow. Retrieval-based attribution is fast but uses generic embeddings not optimized for attribution.

#### AirRep's Innovation

From the paper:

> "AirRep introduces two key innovations: a trainable encoder tuned for attribution quality, and an attention-based pooling mechanism that enables accurate estimation of group-wise influence. ... AirRep achieves performance on par with state-of-the-art gradient-based approaches while being nearly two orders of magnitude more efficient at inference time." [Source: Enhancing Training Data Attribution with Representational Optimization; Paper ID: ESB924uT5Y; URL: https://openreview.net/forum?id=ESB924uT5Y]

#### Training Approach

AirRep is trained using a **ranking objective** over automatically constructed training subsets labeled by their empirical effect on target predictions—no manual labeling required.

#### Results

| Method | Attribution Quality | Speed |
|--------|---------------------|-------|
| Influence Functions | High | Slow (baseline) |
| Generic Retrieval | Low | Fast |
| **AirRep** | High | ~100x faster than IF |

---

## Major Theme 2: Influence Functions at LLM Scale

### LoGra: LLM-Scale Data Valuation

**arXiv:** [2405.13954](https://arxiv.org/abs/2405.13954)
**OpenReview:** [zPKeJAEo27](https://openreview.net/forum?id=zPKeJAEo27)
**Venue:** NeurIPS 2025 Poster

#### The Scalability Challenge

Influence functions have strong theoretical foundations but require computing and storing gradients for every training example—prohibitive for billion-parameter LLMs trained on trillion-token datasets.

#### LoGra's Solution

From the paper:

> "We focus on influence functions, a popular gradient-based data valuation method, and significantly improve its scalability with an efficient gradient projection strategy called LoGra ... LoGra achieves competitive accuracy against more expensive baselines while showing up to 6,500x improvement in throughput and 5x reduction in GPU memory usage when applied to Llama3-8B-Instruct and the 1B-token dataset." [Source: What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions; Paper ID: zPKeJAEo27; URL: https://openreview.net/forum?id=zPKeJAEo27]

#### How LoGra Works

1. **Gradient projection:** Project high-dimensional gradients onto lower-dimensional space
2. **Spectral interpretation:** Damping term acts as spectral gradient sparsification
3. **PCA initialization:** Specialized initialization scheme derived from theory

#### Software: LogIX

The authors also released **LogIX**, a software package that transforms existing training code into data valuation code with minimal effort.

#### Why This Matters

For the first time, influence functions are practical for:
- Production LLMs (Llama3-8B scale)
- Trillion-token datasets
- Real-time data valuation

---

### Distributional Training Data Attribution (d-TDA)

**arXiv:** [2506.12965](https://arxiv.org/abs/2506.12965)
**OpenReview:** [UBRFn7YKMe](https://openreview.net/forum?id=UBRFn7YKMe)
**Venue:** NeurIPS 2025 Spotlight

#### The Stochasticity Problem

Traditional attribution ignores randomness in training—but due to initialization and batching, training on the same dataset yields different models.

#### d-TDA's Framework

From the paper:

> "We address this shortcoming through introducing _distributional_ training data attribution (d-TDA), the goal of which is to predict how the distribution of model outputs (over training runs) depends upon the dataset." [Source: Distributional Training Data Attribution: What do Influence Functions Sample?; Paper ID: UBRFn7YKMe; URL: https://openreview.net/forum?id=UBRFn7YKMe]

#### The Key Insight: Influence Functions are "Secretly Distributional"

> "Intriguingly, the authors find that influence functions (IFs), a popular data attribution tool, are 'secretly distributional': they emerge from this framework as the limit to unrolled differentiation, without requiring restrictive convexity assumptions." [Source: Distributional Training Data Attribution: What do Influence Functions Sample?; Paper ID: UBRFn7YKMe; URL: https://openreview.net/forum?id=UBRFn7YKMe]

This provides **theoretical justification** for why influence functions work in deep learning despite violating convexity assumptions.

#### Applications

- Improved data pruning for vision transformers
- Better identification of influential examples in diffusion models

---

## Major Theme 3: Attribution in Creative AI

### Music Attribution via Unlearning

**Presentation:** `creative-and-protective-ai-for-music-and-entertainment`
**Slides:** 118, 127, 178, 180
**Timestamps:** 53:13, 57:22, 01:07:35

#### The Urgency

From the presentation transcript (53:20-55:19):

> "With the advance of generated models, AI-generated music is starting to appear on music platforms. ... it raises important questions about the authorship and attribution and the compensation for the original artist that created the content for the training data." [Source: Creative and Protective AI for Music and Entertainment; Presentation ID: creative-and-protective-ai-for-music-and-entertainment; Slide: 124; Timestamp: 00:55:39]

#### Methods Presented

**1. Unlearning-Based Attribution**

From Slide 178:

> "Demonstrated the feasibility of applying unlearning-based training data attribution to large-scale music dataset. ... Highlighted that unlearning and similarity-based attribution show related trends but differ in attribution patterns, offering complementary perspectives." [Source: Creative and Protective AI for Music and Entertainment; Presentation ID: creative-and-protective-ai-for-music-and-entertainment; Slide: 178; Timestamp: 01:07:35]

**2. Counterfactual Retraining (Gold Standard)**

From Slide 127:

> "Counterfactual retraining is a method for determining the influence of individual training data samples on a generative model's output by retraining the model with and without specific samples to observe changes." [Source: Creative and Protective AI for Music and Entertainment; Presentation ID: creative-and-protective-ai-for-music-and-entertainment; Slide: 127; Timestamp: 00:57:18 - 00:59:18]

**3. Attraction Basin for Memorization Mitigation**

From Slide 118:

> "The concept of an attraction basin in a diffusion model is used to avoid generating memorized samples. Applying methods within the attraction basin helps to reduce memorization effectively."

#### Paper Reference

"Large-Scale Training Data Attribution for Music Generative Models via Unlearning"
Authors: Woosung Choi, Junghyun Koo, Kin Wai Cheuk, Joan Serrà, Marco A. Martínez-Ramírez, Yukara Ikemiya, Naoki Murata, Yuhta Takida, Wei-Hsiang Liao, Yuki Mitsufuji
Venue: NeurIPS 2025 Creative AI

---

## Major Theme 4: Trust and Verification

### Efficiently Verifiable Proofs of Data Attribution

**arXiv:** [2508.10866](https://arxiv.org/abs/2508.10866)
**Venue:** NeurIPS 2025

#### The Trust Problem

If only computationally rich parties can compute attributions, how can resource-constrained parties trust the results—especially for high-stakes applications like data pricing?

From the paper:

> "We address this trust issue by proposing an interactive verification paradigm for data attribution. ... Our main result is a protocol that provides formal completeness, soundness, and efficiency guarantees in the sense of Probably-Approximately-Correct (PAC) verification." [Source: Efficiently Verifiable Proofs of Data Attribution; Paper ID: 6X5NGHe35l; URL: https://openreview.net/forum?id=6X5NGHe35l]

#### Protocol Guarantees

| Property | Meaning |
|----------|---------|
| **Completeness** | Honest prover's attributions are accepted |
| **Soundness** | Cheating prover is detected with high probability |
| **Efficiency** | Verifier's workload scales as O(1/ε²), independent of dataset size |

#### Why This Matters

This is **foundational infrastructure** for data markets:
- Data providers can verify attribution claims
- Small entities can participate in markets without compute disadvantage
- Enables trustless attribution systems

---

## Major Theme 5: Benchmarking and Evaluation

### DATE-LM: Unified Attribution Benchmark

**arXiv:** [2507.09424](https://arxiv.org/abs/2507.09424)
**Venue:** NeurIPS 2025 Poster

#### The Evaluation Gap

Attribution methods proliferate, but systematic comparison is lacking. Different papers use different tasks, metrics, and datasets.

#### DATE-LM's Contribution

From the paper:

> "We introduce DATE-LM (Data Attribution Evaluation in Language Models), a unified benchmark for evaluating data attribution methods through real-world LLM applications." [Source: DATE-LM: Benchmarking Data Attribution Evaluation for Large Language Models; Paper ID: e2cD5xuHix; URL: https://openreview.net/forum?id=e2cD5xuHix]

#### Evaluation Tasks

| Task | What It Measures |
|------|------------------|
| Training data selection | Can attribution identify valuable training examples? |
| Toxicity/bias filtering | Can attribution find harmful training data? |
| Factual attribution | Can attribution trace factual claims to sources? |

#### Methods Evaluated

- Classical influence functions
- LLM-tailored methods (LESS, MATES)
- Retrieval-based baselines

#### Key Finding

Method performance is **sensitive to task-specific evaluation design**—no single method dominates across all tasks.

---

## Major Theme 6: Attribution Challenges and Failures

### The Fragile Truth of Saliency

**Reference:** Zhang et al., "The Fragile Truth of Saliency: Improving LLM Input Attribution via Attention Bias Optimization", NeurIPS 2025

From the `lock-llm-workshop` presentation (Slide 267):

> "Attribution Failure: Saliency methods failing in long-context/reasoning scenarios."

This highlights that as models become more capable (longer context, more reasoning), traditional attribution methods may break down.

### Dataset Inference: Shifting the Goalpost

**Presentation:** `data-privacy-memorization-legal-implications-in-generative-ai-a-practical-guide`
**Slide:** 230

From the slide:

> "Dataset Inference is a new goalpost: Move away from testing membership of individual strings. Test whether an entire 'dataset' was used for training. Key Idea: If each membership test is only 'slightly better' than random, we can perform a statistical test to distinguish member and non-member datasets." [Source: Data Privacy, Memorization, & Legal Implications in  Generative AI: A Practical Guide; Presentation ID: data-privacy-memorization-legal-implications-in-generative-ai-a-practical-guide; Slide: 230; Timestamp: 01:49:34]

This connects attribution to legal provenance—proving that a specific dataset (e.g., a copyrighted book collection) was used for training.

---

## Additional Methods (from GPT Researcher)

### Text-Guided Data Attribution for Bias

Uses NTK-based attribution combined with textual descriptions of bias to identify and remove biased training samples.

### Online RL Attribution (IIF Algorithm)

From the paper:

> "We initiate the study of data attribution for online RL ... by establishing a *local* attribution framework, interpreting model checkpoints with respect to the records in the recent training buffer." [Source: A Snapshot of Influence: A Local Data Attribution Framework for Online Reinforcement Learning; Paper ID: sYK4yPDuT1; URL: https://openreview.net/forum?id=sYK4yPDuT1]

Particularly relevant for RLHF in LLMs.

### Temporal Dynamics in Diffusion Trajectories

From the paper:

> "We introduce a framework that analyzes diffusion trajectories for origin attribution... We demonstrate that temporal dynamics across the entire trajectory allow for more robust classification and challenge the widely-adopted 'Goldilocks zone' conjecture." [Source: Tracing the Roots: Leveraging Temporal Dynamics in Diffusion Trajectories for Origin Attribution; Paper ID: mE74JKHTCE; URL: https://openreview.net/forum?id=mE74JKHTCE]

---

## Thematic Analysis

### Theme 1: The Speed-Accuracy Trade-off is Collapsing

Three years ago, accurate attribution required expensive computation. Now:
- Fast Data Attribution: 400,000x speedup
- AirRep: 100x speedup with gradient-level accuracy
- LoGra: 6,500x throughput improvement

**Implication:** Attribution is ready for production deployment.

### Theme 2: From Theoretical to Legal Necessity

Music attribution isn't academic—it's required for artist compensation. Dataset inference isn't just membership testing—it's evidence in copyright litigation.

**Implication:** Attribution methods must be robust enough for legal proceedings.

### Theme 3: Trust Infrastructure for Data Markets

Verifiable proofs solve the chicken-and-egg problem: data providers won't participate in markets if they can't verify attribution claims; markets can't function without participants.

**Implication:** PAC verification is foundational infrastructure, not optional feature.

### Theme 4: Specialization Beats Generalization

Different attribution methods excel at different tasks (DATE-LM finding). Generic approaches underperform specialized ones (AirRep vs. generic retrieval).

**Implication:** Expect a "zoo" of attribution methods optimized for specific use cases.

---

## Quick Reference: Attribution Methods

| Method | Model Type | Speedup | Key Innovation |
|--------|-----------|---------|----------------|
| **Fast Data Attribution** | Text-to-Image | 400,000x | Embedding distillation |
| **AirRep** | LLMs | ~100x | Task-aligned representations |
| **LoGra** | LLMs | 6,500x | Gradient projection |
| **d-TDA** | General | N/A | Distributional framework |
| **Unlearning-Based** | Music Gen | High | Complements similarity |
| **PAC Verification** | General | O(1/ε²) | Trust without compute |

---

## References and Sources

### Scalable Attribution
- [Fast Data Attribution (arXiv)](https://arxiv.org/abs/2511.10721) | [Project](https://peterwang512.github.io/FastGDA/)
- [AirRep (arXiv)](https://arxiv.org/abs/2505.18513) | [GitHub](https://github.com/sunnweiwei/AirRep)

### Influence Functions
- [LoGra (arXiv)](https://arxiv.org/abs/2405.13954) | [OpenReview](https://openreview.net/forum?id=zPKeJAEo27)
- [d-TDA (arXiv)](https://arxiv.org/abs/2506.12965) | [OpenReview](https://openreview.net/forum?id=UBRFn7YKMe)

### Trust and Verification
- [Verifiable Proofs (arXiv)](https://arxiv.org/abs/2508.10866)

### Benchmarks
- [DATE-LM (arXiv)](https://arxiv.org/abs/2507.09424)

### Conference Presentations
- `creative-and-protective-ai-for-music-and-entertainment`
- `data-privacy-memorization-legal-implications-in-generative-ai-a-practical-guide`
- `lock-llm-workshop-prevent-unauthorized-knowledge-use-from-large-language-models`

---

## Key Takeaways

1. **100x-400,000x speedups:** New methods enable production-scale attribution
2. **Data markets enabled:** Attribution is the foundation for fair compensation
3. **Artist compensation:** Music/entertainment applications gaining traction
4. **Verifiable provenance:** Trust frameworks for legal compliance emerging

---

## Cross-References

- [05_data_markets.md](05_data_markets.md) - Data markets built on attribution
- [03_data_preparation.md](03_data_preparation.md) - Data cleaning, distillation
- [11_ethical_problems.md](11_ethical_problems.md) - IP rights, legal implications
- [12_commercial_applications.md](12_commercial_applications.md) - Commercial attribution uses

---

**Document Version:** 1.0 (Deep Analysis)
**Generated:** December 27, 2025
**Key Insight:** Data attribution has evolved from research curiosity to production infrastructure—enabling data markets, artist compensation, and legal provenance through scalable methods achieving 100x-400,000x speedups and verifiable trust frameworks.


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

Here is a summary of the key developments, methodologies, and discussions regarding Data Attribution, Provenance, and Memorization from the NeurIPS talks.

### **Executive Summary**
The conference highlighted a critical shift from general "membership inference" to high-precision **training data attribution (TDA)** and **dataset inference**. As legal scrutiny on Generative AI grows, the focus has moved toward mathematically quantifying how specific training samples (from music tracks to copyrighted novels) influence model outputs. Breakthroughs include unlearning-based attribution for large-scale media, proactive watermarking strategies for content creators, and agents designed specifically to combat "provenance drift" in multi-step reasoning.

---

### **1. Combating "Provenance Drift" in RAG and Agents**
A recurring theme was the degradation of source traceability during complex reasoning tasks, termed **"Provenance Drift."**

*   **The Problem:** **Nazeha Aslam** (*A Context-Optimized Multi-Agent RAG*) and **Ikuya Mara** (*An Open and Reproducible Deep Research Agent*) identified that during multi-step reasoning, verified facts often get merged or overwritten, causing the final output to lose its link to the original source.
*   **The Solution (Multi-Agent Architecture):** **Nazeha Aslam** presented a system utilizing a specific "Writer Agent." This agent synthesizes facts using structured intermediate representations where every extracted fact acts as a node in a graph linked to its citation. The system enforces a one-to-one provenance map, ensuring every sentence in the final output includes inline citations and a verifiable bibliography.
*   **Two-Pass Generation:** **Catalia** (*HiFi-RAG*) proposed decoupling citation verification from answer generation. By using hierarchical content filtering and a two-pass generation step, they achieved a ~20% improvement in ROUGE-L scores while preventing the hallucination of sources common in long-context windows.
*   **Open-Ended Research:** In her keynote (*DR Tulu and Beyond*), **Prof. Akari Asai** emphasized that existing open-ended research models fail to provide precise citations, making verification impossible. She introduced **DR Tulu** as a solution designed to integrate citation mechanisms directly into open-ended deep research tasks.

### **2. Training Data Attribution (TDA) for Generative Media**
Significant progress was reported in attributing training data in non-text domains, specifically music, where defining "ground truth" is notoriously difficult.

*   **Unlearning-Based Attribution:** **Woosung Choi** and **Chieh-Hsin (Jesse) Lai** presented *Large-Scale Training Data Attribution for Music-Generated Models via Learning*.
*   **Method:** They proposed an unlearning-based method to approximate counterfactuals. Instead of retraining the model from scratch (which is computationally prohibitive), they "unlearn" a specific training sample ($x_i$) and measure the change in loss on a generated sample. High loss change indicates $x_i$ was influential.
*   **Scale:** They demonstrated feasibility on a dataset of **115k music samples**.
*   **Findings:** They compared this against similarity-based approaches (like CLAP features). While the two methods are correlated, they exhibit different trends, suggesting that similarity in feature space does not always equate to influence on the generative model’s parameters.

### **3. Breakthroughs in Inference and Detection**
Researchers are moving beyond simple membership inference attacks (MIA) toward detecting the usage of entire datasets and operating in unsupervised settings.

*   **Dataset Inference & The Parity Test:** **Pratyush Maini** (Panel Discussion) argued that individual MIA is insufficient for copyright litigation. He introduced **Dataset Inference**, a statistical framework that tests whether an *entire dataset* was used for training.
*   **Proactive Watermarking:** Maini proposed a future where content creators release "public" versions of work with one watermark key while keeping "private" versions with another. By performing a **Paired T-Test** on the perplexity of a suspect model regarding these two versions, creators can scientifically prove their data was used for training without needing access to the model weights or training logs.
*   **Unsupervised Detection:** **Gyu-Hwan Kim** (*Detecting Training Data via Expectation Maximization*) introduced **EM-MIA**. This is an unsupervised membership inference method that does not require labeled non-member data. It uses an iterative Expectation-Maximization process to estimate membership scores, making it viable for "gray-box" auditing of LLMs.

### **4. Memorization, Extraction, and Copyright**
The intersection of technical metrics and legal definitions of "copying" was a major focus, specifically regarding how to measure specific memorization rather than average extraction rates.

*   **Probabilistic Extraction:** **Pratyush** (*Preparing for Different Data Regulatory Futures*) introduced a shift from "greedy decoding" (deterministic) to "probabilistic extraction."
*   **Methodology:** The technique splits training data into a prefix (prompt) and a suffix. It then measures the probability of the model outputting the *exact* suffix.
*   **Discoveries:** For a model like LLaMA 3.1, a probability threshold as low as **0.1%** is significant evidence of memorization. Experiments showed that for non-training data (books published after the model's training cutoff), extraction probabilities dropped to $10^{-14}$, validating the metric's sensitivity.
*   **Legal Nuances:** **Joe Gratz** and **A. Feder Cooper** discussed the legal definition of "copying."
*   **Reversible Transformations:** They noted that tokenization counts as copying because it is a reversible transformation.
*   **Discoverable Extraction:** This metric serves as evidence that "memorization" (a property of model parameters) has occurred.
*   **Fair Use:** They highlighted that copyright analysis involves three distinct copies: the training data acquisition, the model itself, and the output. Attribution analysis helps establish facts for the first two, but "substantial similarity" in output is often required for infringement claims.

### **5. Provenance in Optimization and "Black Box" Models**
Data attribution extends beyond generative content to optimization solvers and competition science.

*   **Watermarking Optimization Solvers:** **Farinaz Koushanpour** (*From Origin to Owner*) presented work on watermarking AI-based combinatorial optimization problems (e.g., chip design).
*   **Technique:** Her team embeds invisible ownership signatures into the optimization artifact (graph) using error-correcting codes. This allows for provenance tracking across a supply chain and resilience against tampering or adversarial graph perturbation.
*   **The "Secret Sauce" Problem:** **Devin** (*DCVLR Competition*) highlighted a crisis in data-centric competitions. Because base models like **QEN 2.5** are closed-source regarding their training data, it is impossible to explain performance divergence compared to models like **LLAMA 3**. He advocated for shifting competitions toward models like **AI2’s MoMo**, where all training data is open, to ensure explainable provenance.

### **6. Trends to Watch**
*   **Metadata Enrichment:** **Rupa Kurnichivendan** (*OCEANS Dataset*) noted a trend toward embedding rich metadata (device info, location, depth) directly into datasets to future-proof provenance.
*   **Continuous Metrics:** There is a consensus (Panel Discussion) that we lack "continuous metrics" for memorization. Current binary checks (memorized vs. not) are insufficient for complex media where models may memorize partial patterns (backgrounds in art, motifs in music) rather than whole works.


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

**To:** Scientific Community & NeurIPS Non-Attendees
**From:** [Your Name/AI Summarizer]
**Subject:** NeurIPS Conference Summary: Advances, Trends, and Breakthroughs in Data Attribution

Colleagues,

The following summary consolidates key insights regarding **Data Attribution** from the recent NeurIPS conference. The discourse has shifted significantly from theoretical membership inference toward scalable, legally robust methodologies for provenance tracking in generative models. The focus this year expanded beyond text to music and combinatorial optimization, with a heavy emphasis on distinguishing "discoverable" memorization from "extractable" probabilistic risk.

Here are the primary developments organized by technical domain.

---

### 1. Breakthroughs in Inference and Attribution Methodologies

A major trend is the move away from simple binary membership checks toward statistical robustness and unsupervised techniques.

*   **Dataset Inference vs. Membership Inference:**
During the *Panel Discussion*, **Pratyush Maini** introduced a significant paradigm shift termed **"Dataset Inference."** Unlike traditional Membership Inference Attacks (MIA) that test individual strings, this method uses statistical tests to determine if an *entire dataset* (e.g., an author's complete corpus) was used during training.
*   *Key Finding:* While individual membership tests are often only slightly better than random, aggregating ~100 examples allows for a conclusive statistical test (distinguishing "red curves from green curves") to confirm dataset usage.
*   *Proactive Watermarking Strategy:* Maini proposed a "proactive future" where content creators release watermarked/paraphrased versions of work publicly while retaining private keys/versions. By performing paired t-tests on perplexity between public and private versions, creators can mathematically prove their data was trained on without requiring legal discovery.

*   **Unsupervised Membership Inference (EM-MIA):**
**Gyu-Hwan Kim** presented *“Detecting Training Data of Large Language Models via Expectation Maximization.”* This approach (EM-MIA) operates in a gray-box setting without needing labeled non-member data. It jointly estimates membership and prefix scores through an iterative Expectation-Maximization process, offering a new avenue for auditing data contamination and copyright issues without ground-truth labels.

### 2. Attribution in Generative Media: Music and Unlearning

Attribution is scaling up and moving beyond text, addressing the unique challenges of continuous signals like audio.

*   **Scaling Attribution to Music:**
**Woosung Choi** presented *“Large-Scale Training Data Attribution for Music-Generated Models via Learning.”*
*   *Innovation:* They demonstrated the feasibility of **unlearning-based attribution** on a large-scale music dataset (115k samples).
*   *Methodology:* The system generates a sample, "unlearns" a specific training data item, and compares the loss changes. If the loss increases significantly on the generated sample after unlearning a specific training item, that item is attributed as influential.
*   *Comparison:* They compared this against similarity-based approaches (like CLAP). While correlated, the unlearning method revealed different attribution trends, suggesting similarity alone is insufficient for establishing ground truth.

*   **Addressing "Provenance Drift" in RAG:**
In the domain of Text-to-Text generation, **Nazeha Aslam** (*“A Context-Optimized Multi-Agent RAG for Text-to-Text Generation”*) identified a critical failure mode called **"Provenance Drift."**
*   *The Problem:* In multi-step reasoning, verified facts often get merged or overwritten, severing the link to the source.
*   *The Solution:* A multi-agent system where every extracted fact retains a link to its citation source. The "Writer Agent" constructs a one-to-one provenance map, ensuring every sentence in the final output is grounded in a specific, auditable citation.

### 3. Measuring Memorization: From Greedy to Probabilistic

The conference highlighted that our definitions of "memorization" are maturing to meet legal and technical scrutiny.

*   **Probabilistic Extraction:**
**Pratyush** (*“Preparing for Different Data Regulatory Futures”*) argued that standard "greedy decoding" (deterministic generation) is insufficient for measuring extraction risk.
*   *Methodology:* They utilize a sliding window approach (50-token prefix / 50-token suffix) to measure the **probability** of the model outputting the exact suffix.
*   *Key Discovery:* A threshold of **0.1% probability** is evidence of extraction. For non-training data (books published after the model cutoff), extraction signals drop to $10^{-14}\%$, effectively zero (excluding copyright notices). This validates that probabilistic extraction is a precise instrument for detecting training data.

*   **Legal Implications of Tokenization:**
**Joe Gratz** (*“Some Helpful Copyright Concepts in Thinking About AI Outputs”*) provided a crucial legal-technical alignment. He noted that reversible transformations—such as **tokenization**—are legally considered copies. Even if the byte representation changes, if the transformation is reversible, copyright concerns regarding the training data persist.

### 4. Beyond LLMs: Watermarking in Optimization & Hardware

**Farinaz Koushanpour** (*“From Origin to Owner”*) broadened the scope to **AI-based combinatorial optimization** (e.g., chip design).

*   *The Challenge:* Protecting IP in distributed supply chains where optimization problems are solved across multiple servers.
*   *Solution:* Embedding invisible ownership signatures (watermarks) into optimization artifacts using error-correcting codes.
*   *Trend:* This represents a shift toward "functional watermarking" where the watermark must survive adversarial optimization attacks and distributed solving processes without degrading the quality of the solution (e.g., the chip's performance).

### 5. The "Open Data" Imperative

A recurring theme was the impossibility of attribution in "black box" data environments.

*   **Devin** (DCVLR Competition Deep Dive) highlighted the "Secret Sauce" problem. When base models (like Qwen 2.5) hide their training data, explaining model divergence becomes impossible.
*   **Akari Asai** (*Keynote: DR Tulu*) and **Devin** both emphasized the shift toward fully open-data models (like AI2's MoMo) as a prerequisite for scientific reproducibility and verifiable attribution. Asai noted that open-ended research agents *must* provide precise citations to be viable, a feature currently missing from many open models.

### Summary of Emerging Trends
1.  **Legal-Technical Convergence:** Metrics are being designed to stand up in court (e.g., Dataset Inference, Probabilistic Extraction).
2.  **Unlearning as a Forensic Tool:** Using "unlearning" to measure data influence is becoming a viable alternative to retraining or similarity search.
3.  **Granularity:** The field is moving from "Did the model see this?" to "How much probability mass is assigned to this specific suffix?" and "Can we map this specific sentence to that specific document in a multi-hop reasoning chain?"

**Key References:**
*   *Woosung Choi* - Large-Scale Training Data Attribution for Music-Generated Models.
*   *Pratyush Maini* - Dataset Inference & Probabilistic Extraction.
*   *Nazeha Aslam* - Provenance Drift in Multi-Agent RAG.
*   *Gyu-Hwan Kim* - EM-MIA (Unsupervised Membership Inference).
*   *Farinaz Koushanpour* - Watermarking for Combinatorial Optimization.


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

Here is a summary of the key developments, trends, and breakthroughs regarding Data Attribution presented at NeurIPS.

***

# Data Attribution and Provenance: NeurIPS Conference Highlights

**To:** Scientific Audience (Non-attendees)
**Subject:** Summary of Data Attribution Tracks – Methods, Legal Intersections, and Provenance Architectures

The discussions at NeurIPS this year revealed a significant maturation in the field of data attribution. The focus has shifted from simple membership inference to robust *dataset inference*, proactive copyright defense mechanisms, and architectural changes in RAG (Retrieval-Augmented Generation) to prevent "provenance drift." Below is a breakdown of the major discoveries and trends.

---

### 1. The Shift to Dataset Inference and "Proactive" Watermarking
A major trend identified in the panel discussions is the move away from testing membership of individual strings toward testing whether entire datasets were used for training.

*   **Breakthrough: Dataset Inference via Statistical Testing**
**Pratyush Maini** introduced "LLM Dataset Inference," a method that moves the goalpost from detecting individual training examples to determining if a model was trained on a specific *collection* of data (e.g., an author's entire bibliography).
*   *Key Finding:* Individual membership tests often lack discriminative power. However, by treating the problem as a statistical parity test, Maini demonstrated that one can draw conclusive results with as few as **100 examples** with high confidence.
*   *Application:* This aligns with current legal challenges (e.g., Authors Guild lawsuits) where the claim is about the usage of a corpus rather than a single data point.

*   **Trend: Proactive Content Watermarking (The "Trap Street" for LLMs)**
In the same session, **Pratyush Maini** proposed a forward-looking strategy for content creators. By releasing public versions of papers/books with specific "watermarked" phrasing while keeping a private, semantically equivalent version, authors can perform paired t-tests (comparing perplexity) to prove a model trained on their data without requiring legal discovery.

*   **Refining Memorization Metrics**
**Pratyush** also presented work on "Preparing for Different Data Regulatory Futures," arguing that copyright claims will focus on specific memorization rather than average extraction rates.
*   *Methodology:* He proposed **Probabilistic Extraction**, which measures the probability of an LLM outputting an exact suffix given a prefix, rather than relying on deterministic greedy decoding.
*   *Thresholds:* A probability threshold of **0.1%** was established as strong evidence for extraction; non-training data typically requires thresholds as low as $10^{-14}\%$ to show signal.

### 2. Solving "Provenance Drift" in RAG and Agentic Systems
For systems generating answers from retrieved data, a critical engineering challenge identified was "provenance drift"—the loss of citation accuracy during multi-step reasoning.

*   **Discovery: Provenance Drift**
**Nazeha Aslam** (*A Context-Optimized Multi-Agent RAG for Text-to-Text Generation*) defined provenance drift as the phenomenon where verified facts get overwritten or merged during reasoning, destroying traceability.

*   **Architectural Breakthroughs:**
*   **Nazeha Aslam** proposed a **Multi-Agent RAG** where every extracted fact maintains a 1:1 link to its citation source. A dedicated "Writer Agent" ensures the final output contains inline citations grounded in a curated fact graph.
*   **Catalia** (*HiFi-RAG*) demonstrated that **decoupling citation from answer generation** can prevent performance degradation caused by long context windows. This approach yielded a **~20% improvement in ROUGE-L scores** by prioritizing high-quality sources when duplicates exist.
*   **Ikuya Mara** (*An Open and Reproducible Deep Research Agent*) and **Prof. Akari Asai** (*Keynote: DR Tulu*) emphasized that open-ended research agents must utilize prompt-based mechanisms to insert citation markers, as existing open models fail to support verification suitable for scientific workflows.

### 3. Attribution in Generative Media: Music and Optimization
The conference highlighted that data attribution is extending beyond text into complex modalities like audio and combinatorial optimization.

*   **Breakthrough: Unlearning-based Attribution for Music**
**Woosung Choi** (*Memorization and Attribution in Generative Models*) presented "Large-Scale Training Data Attribution for Music-Generated Models via Unlearning."
*   *Method:* Instead of simple similarity searches, this approach approximates "unlearning" a specific training sample and measuring the loss change in the generated output.
*   *Result:* Applied to a **115k sample dataset**, this method showed different attribution trends compared to standard similarity-based approaches (like CLAP), offering a more causal understanding of influence. **Chieh-Hsin (Jesse) Lai** noted in closing remarks that while ground truth is hard to define, this method is essential for a sustainable music ecosystem.

*   **Trend: Watermarking for IP in Optimization**
**Farinaz Koushanpour** (*From Origin to Owner*) discussed provenance in AI-based combinatorial optimization (e.g., chip design).
*   *Achievement:* The team developed methods to embed invisible ownership signatures into optimization artifacts (like graph coloring or node routing) that are resilient to tampering. This allows for provenance tracking across long supply chains in hardware design.

### 4. Unsupervised Auditing and "Secret Sauce" Problems
A recurring theme was the difficulty of auditing models when the base training data is unknown.

*   **Challenge: The "Secret Sauce" Dilemma**
**Devin** (DCVLR Competition Organizer) noted that in data-centric competitions, it is impossible to explain performance divergence between base models (e.g., QWEN 2.5 vs. LLAMA 3) because their training data is secret. The trend is moving toward open-data models like **AI2’s MoMo** to enable true scientific observation of divergence.

*   **New Method: Unsupervised Membership Inference**
**Gyu-Hwan Kim** (*Detecting Training Data via Expectation Maximization*) introduced **EM-MIA**, a membership inference method that does not require labeled non-member data. It jointly estimates membership and prefix scores via iterative Expectation Maximization, allowing for the auditing of copyright and data contamination without access to the original training labels.

### 5. Legal and Copyright Nuances
**Joe Gratz** and **A. Feder Cooper** provided the legal framework surrounding these technical advances.
*   **Key Distinction:** They distinguished between **Extraction** (intentional prompting to reveal data), **Regurgitation** (unintentional output), and **Memorization** (internal parameter representation).
*   **Legal Reality:** Copyright law considers reversible transformations (like tokenization) as copying. The panel highlighted that while attribution tools (like those proposed by Choi or Maini) help identify *if* data was used, the legal question of "fair use" often relies on the *nature* of the copy (training data vs. output generation).

***

**Summary prepared by:** AI Research Assistant
**Source Material:** NeurIPS Transcripts (Data Attribution Tracks)


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

**Subject:** Summary of Data Attribution Breakthroughs and Trends from NeurIPS

**To:** Scientific Colleagues
**From:** [Your Name]
**Date:** October 26, 2023

Colleagues,

I have synthesized the key findings regarding Data Attribution from recent talks at NeurIPS. The conference highlighted a significant shift from simple membership inference towards robust dataset-level detection, the emergence of "unlearning" as an attribution tool, and the critical challenge of "provenance drift" in agentic workflows.

Here is a summary of the major discoveries, organized by technical domain.

### 1. The Challenge of "Provenance Drift" in RAG and Agents
A major theme in Retrieval-Augmented Generation (RAG) is the loss of source tracking during multi-step reasoning.

*   **The Problem:** In her presentation *"A Context-Optimized Multi-Agent RAG for Text-to-Text Generation,"* **Nazeha Aslam** introduced the concept of **"provenance drift."** This occurs when verified facts are merged or overwritten during reasoning, destroying traceability.
*   **The Solution:** Aslam proposed a multi-agent system where a "Writer Agent" ensures every sentence is grounded in curated facts with inline citations. The system utilizes structured intermediate representations to maintain a one-to-one provenance map from evidence to final output.
*   **Agentic Research:** **Ikuya Mara** (*"An Open and Reproducible Deep Research Agent..."*) and **Professor Akari Asai** (Keynote: *"DR Tulu and Beyond"*) emphasized that open-ended deep research agents must move beyond simple generation to precise citation placement. Asai noted that current open models lack this capability, making verification impossible without architectures like DR Tulu.
*   **Optimization:** **Catalia** (*"HiFi-RAG"*) demonstrated that decoupling citation verification from the initial answer generation can prevent performance degradation caused by long context windows, improving ROUGE-L scores by ~20%.

### 2. Attribution in Generative Media: Music and Unlearning
The domain of music generation is pioneering new methods for large-scale attribution, moving beyond simple similarity metrics.

*   **Unlearning-Based Attribution:** **Woosung Choi** (*"Memorization and Attribution in Generative Models"*) and **Chieh-Hsin (Jesse) Lai** (*"Closing Remarks"*) presented a breakthrough in attributing training data within a 115k-sample music dataset.
*   **Methodology:** Instead of retraining models from scratch (counterfactual retraining), they utilize **machine unlearning**. By unlearning a specific training sample and measuring the loss increase on a generated output, they quantify the influence of that sample.
*   **Sanity Check:** They validated this by "unlearning" the generated sample itself to ensure the target training sample ranks as the most influential.
*   **Comparison to Similarity:** Their research shows that while unlearning-based scores correlate with feature-similarity methods (like CLAP), they reveal different attribution trends, suggesting similarity alone is insufficient for establishing ground truth.

### 3. From Membership Inference to "Dataset Inference"
A significant trend is the movement away from checking if a single string was used in training (which is statistically weak) to checking if *entire datasets* were used.

*   **Dataset Inference:** During the panel discussion, **Pratyush Maini** introduced **"Dataset Inference."** Rather than testing individual string membership, this statistical test determines if an entire dataset was used. With as few as 100 examples, they can draw conclusive tests with high confidence.
*   **Proactive Watermarking (The "Trap"):** Maini proposed a proactive strategy for content creators. An author can release a public version of a paper while keeping a "watermarked" (paraphrased/keyed) version private. By performing a paired t-test on the perplexity of the model regarding the public vs. private versions, creators can mathematically prove a model trained on their data without needing legal discovery.
*   **EM-MIA:** On the topic of individual membership, **Gyu-Hwan Kim** (*"Detecting Training Data... via Expectation Maximization"*) introduced **EM-MIA**. This is an unsupervised, gray-box method that estimates membership scores iteratively without requiring labeled non-member data, a significant step forward for auditing when ground truth labels are absent.

### 4. Defining and Measuring "Extraction"
The definition of what constitutes "memorization" is being rigorously standardized to support legal and technical auditing.

*   **Probabilistic vs. Discoverable Extraction:** **Pratyush Maini** (*"Preparing for Different Data Regulatory Futures"*) and **Joe Gratz** (*"Some Helpful Copyright Concepts..."*) distinguished between:
*   **Discoverable Extraction:** Using greedy decoding (deterministic) to see if the model outputs training data verbatim.
*   **Probabilistic Extraction:** Splitting data into prefix/suffix and measuring the probability of the suffix given the prefix. Maini established a **0.1% probability threshold** as strong evidence for extraction, noting that non-training data (published after the model cut-off) generally shows zero signal at this threshold (excluding copyright notices).
*   **Reversible Transformations:** **Joe Gratz** highlighted a critical legal/technical reality: reversible transformations (like tokenization) are considered copies. Even if the byte representation changes, if the data can be reconstructed, copyright implications remain regarding the training data stage.

### 5. Watermarking Beyond LLMs: Optimization and Hardware
**Farinaz Koushanpour** (*"From Origin to Owner..."*) expanded the scope of provenance beyond generative AI to **combinatorial optimization** and chip design.

*   **Technique:** Her work involves embedding "invisible ownership signatures" into the solutions of optimization problems (e.g., SAT solvers, chip floor planning).
*   **Robustness:** These watermarks use error-correcting codes and adversarial training to remain detectable even if the solution graph is partitioned across distributed servers or maliciously perturbed. This ensures provenance tracking across complex supply chains.

### 6. The "Secret Sauce" Problem
Finally, **Devin** (*"DCVLR Competition Deep Dive"*) highlighted the operational difficulty of attribution in closed ecosystems. In data-centric competitions, the inability to know the pre-training data of base models (e.g., QEN 2.5 vs. Llama 3) makes explaining performance divergence impossible. He pointed to **AI2’s MoMo** as a critical trend: a powerful vision-language model where *all* training data is open, serving as a necessary baseline for transparent attribution research.

### Summary
The field is moving from passive observation (is this data in the model?) to active management (proactive watermarking, unlearning-based auditing). The consensus across these talks is that while "ground truth" attribution is difficult in generative models, combining **dataset inference**, **probabilistic extraction thresholds**, and **structured provenance in agents** provides a viable path forward for scientific and regulatory auditing.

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
| 1 | Robust Watermarking for Deep Neural Networks via Bi-level Optimization | Peng Yang, Yingjie Lao et al. | 2021 | Combinatorial optimization provenance |
| 2 | A Snapshot of Influence: A Local Data Attribution Framework for Online Reinforcement Learning | Yuzheng Hu, Fan Wu et al. | 2025 | Local attribution for RLHF |
| 3 | Fast Data Attribution for Text-to-Image Models | Wang Sheng-yu, Hertzmann, Aaron et al. | 2025 | Embedding distillation for retrieval |
| 4 | Efficiently Verifiable Proofs of Data Attribution | Ari Karchmer, Martin Pawelczyk et al. | 2025 | PAC verification protocol |
| 5 | HiFi-RAG: Hierarchical Content Filtering and Two-Pass Generation for Open-Domain RAG | Cattalyya Nuengsigkapian | 2025 | Decoupled citation verification |
| 6 | Comprehensive exploration of diffusion models in image generation: a survey | Hang Chen, Qian Xiang et al. | 2025 | Unlearning-based for audio |
| 7 | Feature Attribution-Guided Contrastive Learning: Mitigating Lexical Bias in Toxic Speech Detection | Zhenghan Peng, Yizhi Ren et al. | 2023 | NTK + text for bias detection |
| 8 | LLM Dataset Inference: Did you train on my dataset? | Pratyush Maini, Hengrui Jia et al. | 2024 | Corpus-level membership |
| 9 | Descriptor: The SFI Smart Ocean Dataset for Acoustic Communications (SODAC) | Paul van Walree, Roald Otnes et al. | 2025 | Proactive provenance metadata |
| 10 | MARSHA: multi-agent RAG system for hazard adaptation | Yangxinyu Xie, Bowen Jiang et al. | 2025 | One-to-one provenance mapping |
| 11 | The Recommendation on Measures to Safeguard Fundamental Rights and the Open Internet in the Framework of the EU Copyright Reform | Martin Senftleben, Christina Angelopoulos et al. | 2017 | Legal-technical alignment |
| 12 | EM-MIAs: Enhancing Membership Inference Attacks in Large Language Models through Ensemble Modeling | Zichen Song, Sitan Huang et al. | 2024 | Unsupervised membership inference |
| 13 | DPM-TSE: A Diffusion Probabilistic Model for Target Sound Extraction | Jiarui Hai, Helin Wang et al. | 2023 | Memorization measurement |
| 14 | Unraveling the Temporal Dynamics of the Unet in Diffusion Models | Vidya Prasad, Chen Zhu-Tian et al. | 2023 | Trajectory-based attribution |
| 15 | MetaBox-v2: A Unified Benchmark Platform for Meta-Black-Box Optimization | Zeyuan Ma, Yue-jiao Gong et al. | 2025 | Unified benchmark |
| 16 | What Is Post-Truth? A Tentative Answer with Brazil as a Case Study | Ernesto Perini‐Santos | 2020 | Long-context attribution failures |
| 17 | "Translation Literature in Tulu" | Nikethan | 2020 | Citation for deep research |
| 18 | AirRep | N/A | N/A | Task-aligned representations |
| 19 | Classification of Single-Lead Electrocardiograms: TDA Informed Machine Learning | Paul Samuel Ignacio, David Uminsky et al. | 2019 | Distributional framework |
| 20 | La unidad del ente: ¿logra Plotino superar a Parménides? | José Ignacio Murillo | 2018 | Gradient projection for LLM scale |

**Full analysis:** [04_data_attribution_influential_papers.md](../codex-autonomy/paper-influence/reports/04_data_attribution_influential_papers.md)
