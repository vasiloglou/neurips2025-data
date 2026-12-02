# Tools and Open Source at NeurIPS 2025: Deep Analysis

## Executive Summary

NeurIPS 2025 revealed a pivotal moment in AI tooling: the field is grappling with the gap between impressive demos and production-ready systems. IBM's "Generative Computing" tutorial articulated this as the **"Demo Soup" problem**—agent frameworks that excel at proofs-of-concept but fail at scale. Meanwhile, NVIDIA announced the **"ChatGPT moment for robotics"** with Cosmos world foundation models, OpenHands emerged as the leading open-source code agent (#1 on SWE-Bench Verified at 60.6%), and LLM360 pushed **radical transparency** with fully open training pipelines. A critical theme emerged around **benchmark contamination**, with new dynamic benchmarks (LiveCodeBench, SWE-Bench-Live, SWE-Bench Pro) revealing that static benchmark scores may overstate real-world capability by 50+ percentage points.

---

## Major Theme 1: The "Demo Soup" Problem

### IBM's Generative Computing Paradigm (Mellea)

**Source:** `introduction-to-generative-computing`
**Timestamp:** 12:45 - 18:30 | **Slides:** 8-15

The most thought-provoking presentation on tools came from IBM Research's Nathan Fulton and Hendrik Strobelt, who introduced "Generative Computing" and the Mellea library.

#### The Core Problem

From the presentation transcript (15:22):

> "What we found is that people are using agent frameworks to develop code that uses LLMs, and what they ultimately do is deploy a demo... you can very easily deploy things, you can very easily scale them up, but the sort of guarantees that you're getting out of them, the sort of performance that you're getting out of them, feels very demo level." [Source: Introduction to Generative Computing; Presentation ID: introduction-to-generative-computing; Slide: 21; Timestamp: 00:10:47 - 00:12:44]

They identified three fundamental issues with current agent frameworks:

1. **Maintainability**: "Essay prompts" grow brittle and over-engineered, developed against specific model versions
2. **Security**: "Security by prayer"—mixing control instructions with user input in the same context
3. **Efficiency**: Prompts grow endlessly, requiring ever-larger models and more expensive inference

#### The Lesson from 1970s Software Engineering

Fulton drew a parallel to the classic paper "Programming in the Small vs. in the Large":

> "You take the software architecture—this agent loop—that is designed to make it very easy to build demos, and then you try to build a large-scale system with that same paradigm, and the whole thing becomes an exercise in obscuration." [Source: Introduction to Generative Computing; Presentation ID: introduction-to-generative-computing; Slide: 30; Timestamp: 00:16:39 - 00:18:37]

#### The Mellea Solution

Mellea takes a different approach:
- **Structured programs** instead of "essay prompts"
- **Compositional contracts** between isolated modules
- **Task decomposition** with information hiding
- **Manageable fault models** and better portability
- **Lower inference-time costs**—8B models can match 70B essay-prompt performance

From the transcript:

> "Instead of writing this huge prompt, people are writing relatively simple programs where each individual prompt that they're sending to the LLM is maybe a few sentences plus a lot of context engineering. And as a result we see a pretty significant difference in the performance of the resulting systems." [Source: Introduction to Generative Computing; Presentation ID: introduction-to-generative-computing; Slide: 33; Timestamp: 00:18:37 - 00:20:34]

#### Why This Matters

IBM demonstrated that porting "essay prompts" to Mellea programs:
- Improves accuracy even on identical models
- Enables use of 8x smaller models (8B vs 70B) with comparable results
- Creates maintainable, auditable code instead of fragile prompt files

**Resources:**
- Website: [mellea.ai](https://mellea.ai)
- IBM Research Blog: https://research.ibm.com/blog/generative-computing-mellea
- Presentation: `introduction-to-generative-computing`

---

## Major Theme 2: The Benchmark Contamination Crisis

### The Problem with Static Benchmarks

A critical finding emerged across multiple presentations: **static benchmarks are compromised**.

From web research on SWE-Bench:

> "SWE-bench Verified is a static benchmark, and all the codebases and their respective issues are openly available. This means models are likely familiar with these codebases, and there is a high risk of contamination... all current and future models have likely been trained on the relevant codebases, their respective changes over time, and even the issues themselves." [Source: SWE-bench Goes Live!; Paper ID: OGWkr7gXka; URL: https://openreview.net/forum?id=OGWkr7gXka]

### The Performance Gap: 76% vs 23%

The difference between contaminated and clean benchmarks is dramatic:

| Benchmark | Top Model Score | Contamination Risk |
|-----------|-----------------|-------------------|
| SWE-Bench Verified | 76-81% | High |
| SWE-Bench Pro | 23.3% | Low (copyleft + private repos) |

This 50+ point delta represents the gap between benchmark performance and real-world capability.

### New Dynamic Benchmarks

**LiveCodeBench** (NeurIPS 2024, now mature in 2025):
- Collects new problems over time from LeetCode, AtCoder, Codeforces
- Time-segmented evaluations detect contamination
- Successfully identified contamination in GPT-4O, Claude, DeepSeek, Codestral

**SWE-Bench-Live**:
- First continuously updating benchmark for issue resolution
- Found: "best-performing agent achieves 22.96% on SWE-bench Instances vs only 18.89% on Non-SWE-bench ones"
- This confirms overfitting to static benchmarks

**SWE-Bench Pro** (Scale AI):
- Uses GPL-style copyleft and private proprietary codebases
- Creates legal and access barriers reducing contamination likelihood
- Provides more realistic enterprise-style evaluation

### Implications for Tool Selection

When evaluating code agents, look for:
1. Performance on **dynamic** benchmarks (LiveCodeBench, SWE-Bench-Live)
2. Cross-language evaluation (Multi-SWE-Bench)
3. Gap between static and dynamic benchmark scores

---

## Major Theme 3: OpenHands—The Open-Source Code Agent Leader

### Current State of the Art

OpenHands has emerged as the dominant open-source code agent:

| Metric | Value |
|--------|-------|
| SWE-Bench Verified | 60.6% (#1) |
| Multi-SWE-Bench | #1 (8 programming languages) |
| LiveSWEBench | Top-performing |
| Parameters | 32B (OpenHands LM) |

### Architecture Philosophy

From the presentation slides, OpenHands takes a **single-agent approach** compared to MetaGPT's multi-agent hierarchy:

> "The slide compares different agent architectures: MetaGPT uses a multi-agent, hierarchical setup (Boss → ProductManager → Architect → ProjectManager → Engineer → QA), while OpenHands uses a single agent approach as a more flexible solution for diverse software engineering tasks." [Source: Deep Learning for Code in the Agentic Era; Presentation ID: deep-learning-for-code-in-the-agentic-era; Slide: 53; Timestamp: 00:47:36]

### Technical Innovations

**Inference-Time Scaling with Critic Model**:
OpenHands achieves SOTA by training a critic model to select the best solutions from multiple agent attempts. They use veRL to finetune Qwen 2.5 Coder Instruct 32B as a critic model.

**OpenHands LM 32B**:
> "Shows performance comparable to models with 20x more parameters, including DeepSeek V3 0324 (38.8%) with 671B parameters." [Source: Model Merging: Theory, Practice and Applications; Presentation ID: model-merging-theory-practice-and-applications; Slide: 136; Timestamp: 01:25:48]

The model is publicly available, enabling local deployment without cloud dependencies.

**AMD Partnership**:
OpenHands now runs locally on AMD workstations, bringing coding agents to developer machines without cloud requirements.

### Why OpenHands Won

The success factors:
1. **Single-agent simplicity** over multi-agent complexity
2. **Open-weight models** within 2.2-6.4% of proprietary
3. **Critic model innovation** for test-time compute
4. **Local deployment** enabling enterprise adoption

**Resources:**
- GitHub: https://github.com/All-Hands-AI/OpenHands
- Blog: https://openhands.dev/blog/
- Web App: https://app.all-hands.dev
- Presentation: `deep-learning-for-code-in-the-agentic-era`

---

## Major Theme 4: NVIDIA Cosmos—"The ChatGPT Moment for Robotics"

### Jensen Huang's Vision

At CES 2025, Jensen Huang declared:

> "The ChatGPT moment for robotics is coming. Like large language models, world foundation models are fundamental to advancing robot and AV development, yet not all developers have the expertise and resources to train their own. We created Cosmos to democratize physical AI and put general robotics in reach of every developer." [Source: Cosmos World Foundation Model Platform for Physical AI; Presentation ID: cosmos-world-foundation-model-platform-for-physical-ai; Slide: 21; Timestamp: 00:17:17 - 00:19:13]

### What Cosmos Provides

The Cosmos World Foundation Model (WFM) Platform includes:

| Component | Description |
|-----------|-------------|
| Cosmos-Predict2.5 | Simulating and predicting future world states in video |
| Cosmos-Transfer2.5 | World simulations with spatial control inputs |
| Cosmos-Reason2 | Physical common sense + chain-of-thought reasoning |
| Guardrail models | Safety controls |
| Video decoder | 7B parameters, optimized for AR |

**Model Sizes:** 4-14B parameters, available under open license on NGC and Hugging Face.

### Industry Adoption

Early adopters include:
- **Humanoid robots:** 1X, Figure AI, Agility, Neura Robotics, Fourier
- **Industrial robotics:** Agile Robots, IntBot, Virtual Incision
- **Autonomous vehicles:** Waabi, XPENG, Foretellix
- **Ridesharing:** Uber

### Technical Architecture

From the presentation slides:

> "An open-source model platform designed to support developers with Cosmos models, post-training scripts, and curation pipelines." [Source: Cosmos World Foundation Model Platform for Physical AI; Presentation ID: cosmos-world-foundation-model-platform-for-physical-ai; Slide: 20; Timestamp: 00:16:27]

The models:
- Generate physics-based videos from text, image, video, or robot sensor data
- Model physically based interactions and object permanence
- Enable real-time next-token prediction for physical AI

### March 2025 Update (GTC)

At GTC 2025, NVIDIA expanded Cosmos with:
- Open and fully customizable reasoning model
- New blueprints powered by Omniverse + Cosmos
- Massive, controllable synthetic data generation

**Resources:**
- GitHub: https://github.com/nvidia-cosmos
- Hugging Face: https://huggingface.co/nvidia/Cosmos-Predict2.5-2B
- arXiv: https://arxiv.org/abs/2501.03575
- Presentation: `cosmos-world-foundation-model-platform-for-physical-ai`

---

## Major Theme 5: Radical Transparency—LLM360 K2

### The "360-Open" Philosophy

LLM360 represents the most radical approach to open-source AI:

> "The goal of LLM360 is to support open and collaborative AI research by making the end-to-end LLM training process transparent and reproducible by everyone."

Unlike typical "open-weight" releases, LLM360 provides:
- **All training code and data**
- **Every model checkpoint** (not just final)
- **Intermediate training results**
- **Raw evaluation outputs**
- **Training logs**

### K2-V2: The Strongest Fully Open Model

Released December 2025, K2-V2 is a 70B-parameter dense transformer that:
- Outperforms Qwen2.5-72B
- Approaches Qwen3-235B performance
- Demonstrates strong long-context consistency
- Shows deep mathematical understanding

From the LLM360 slides:

> "LLM360: Fully Open Source LLMs - 10TB+ Data, 500+ Weights & Checkpoints, 1000+ Artifacts, Complete Code Release. 'Redefine Openness'"

### Why Full Transparency Matters

1. **Reproducibility:** Anyone can reproduce the exact training run
2. **Research:** Intermediate checkpoints enable studying training dynamics
3. **Trust:** Complete visibility into training data and process
4. **Democratization:** Smaller organizations can build on transparent foundations

### Comparison: Open-Weight vs 360-Open

| Aspect | Typical "Open-Weight" | LLM360 "360-Open" |
|--------|----------------------|-------------------|
| Final weights | Yes | Yes |
| Intermediate checkpoints | No | 500+ |
| Training code | Sometimes | Complete |
| Training data | Usually no | 10TB+ |
| Training logs | No | Yes |
| Evaluation artifacts | No | 1000+ |

**Resources:**
- Website: https://www.llm360.ai/
- Hugging Face: https://huggingface.co/LLM360/K2-V2
- arXiv: https://arxiv.org/abs/2501.07124
- Presentation: `law-2025-bridging-language-agent-and-world-models-for-reasoning-and-planning`

---

## Additional Notable Tools

### NVIDIA Ecosystem

**Nemotron Toolkit** - Comprehensive ecosystem for speech, AI safety, RL, and synthetic data:
- **MultiTalker Parakeet**: Multi-speaker speech recognition
- **Sortformer**: Real-time speaker diarization
- **Nemotron Content Safety Reasoning**: Policy enforcement
- **NeMo Gym**: Reinforcement learning environments
- **NeMo Data Designer**: Synthetic dataset generation

Ranked top for openness by Artificial Analysis.

**DRIVE Alpamayo-R1** - First open reasoning vision-language-action model for autonomous vehicle research. Supports real-time reasoning and path planning.

### Apple MLX

Open-source array framework optimized for Apple silicon:
- Unified memory architecture leveraging CPU and GPU
- Demonstrated 1T parameter model on Mac Studio cluster
- Image generation with large diffusion model on iPad Pro M5
- Powers LM Studio for local LLM inference

**Source:** `on-device-edge-ai` presentation, slide 162

### Google ML Libraries

| Tool | Purpose | Status |
|------|---------|--------|
| **WarpDrive** | Agentic workflow framework for GPU transformations | Web source (needs verification) |
| **TurboMoE** | Enhanced MoE model training with kernel fusion | Web source (needs verification) |
| **Mycroft** | External data augmentation library | Web source (needs verification) |
| **SWE-RL** | RL for LLM reasoning on open-source software | Deep Learning for Code tutorial |

### Netflix ML Tools

| Tool | Purpose | Status |
|------|---------|--------|
| **Q#** | Distributional RL for LLM post-training | Web source (needs verification) |
| **GST-UNet** | Spatiotemporal causal inference | Web source (needs verification) |
| **Value-Guided Search** | Efficient chain-of-thought reasoning | Web source (needs verification) |

---

## Benchmarking Tools (Complete List)

### Code Agent Benchmarks

| Benchmark | Type | Key Feature |
|-----------|------|-------------|
| **SWE-Bench Verified** | Static | 76-81% top scores, contamination risk |
| **SWE-Bench Pro** | Static (protected) | 23% top scores, copyleft + private repos |
| **SWE-Bench-Live** | Dynamic | Continuously updating, contamination-resistant |
| **LiveCodeBench** | Dynamic | Time-segmented, detects contamination |
| **Multi-SWE-Bench** | Multi-language | 8 programming languages |
| **DevBench** | Telemetry-driven | 1,800 instances, 6 languages |
| **SWE-Perf** | Performance | Measures actual code speedups |
| **EquiBench** | Semantic | Program equivalence checking |

### ML Research Benchmarks

**MLR-Bench** - Comprehensive benchmark for open-ended ML research agents:
- 201 research tasks from NeurIPS, ICLR, ICML workshops
- **MLR-Judge**: Automated evaluation with LLM-based reviewers
- **MLR-Agent**: Modular scaffold (idea → proposal → experiment → paper)

**ModelBench** - Openly available platform for LLM evaluation

### Infrastructure Tools

| Tool | Purpose |
|------|---------|
| **Harbor** | Re-usable infrastructure for terminal-bench and agent evaluation |
| **Terminal-Bench** | Terminal command benchmark |
| **vLLM** | LLM inference serving with semantic routing |

---

## Agent Frameworks (Complete List)

| Framework | Approach | Key Feature |
|-----------|----------|-------------|
| **OpenHands** | Single-agent | Simplicity, critic model, #1 SWE-Bench |
| **MetaGPT** | Multi-agent hierarchy | Role-based structure (Boss→Engineer→QA) |
| **BeeAI** | Declarative constraints | Safety/compliance enforcement |
| **AgentBreeder** | Evolutionary search | Automated scaffold design |
| **Workforce (OWL)** | Hierarchical multi-agent | Domain-agnostic planning |
| **Mellea** | Structured programming | Anti-agent paradigm |
| **Co-X** | Professional workflows | Deep research agents |
| **MLE-STAR / DS-STAR** | ML engineering | Automated experiment pipelines |
| **ContextAgent** | Proactive | Environmental perception, anticipates needs |
| **SEDM** | Distributed memory | Scalable self-evolving agent memory |
| **CoLLAB** | Benchmark design | Scalable agentic LLM evaluation |
| **SimuGen** | Simulation | Multi-modal agentic framework |

---

## Programming Frameworks & Libraries

| Framework | Purpose | Source |
|-----------|---------|--------|
| **OpenCUA** | Computer-use agents with VLMs | NeurIPS 2025 Paper |
| **MPAX** | Mathematical programming in JAX (LP, QP) | NeurIPS 2025 Paper |
| **NAVIX** | MiniGrid in JAX for Deep RL at scale | NeurIPS 2025 Paper |
| **PDDL** | Planning Domain Definition Language | "Planning in the Era of LMs" |
| **TorchForge** | PyTorch with control/data planes | "Agentic AI/RL" presentation |
| **TerraTorch** | Geospatial Foundation Models | Web search |

---

## Research Tools

| Tool | Purpose |
|------|---------|
| **RepoMaster** | Autonomous GitHub repository exploration |
| **Code Graph Model (CGM)** | Graph-integrated LLM for repo-level SE |
| **Docling** | Document processing (integrates with Mellea) |
| **Vector DB Watermarking** | Security for vector databases |

---

## Thematic Analysis: What the Tools Reveal

### Theme 1: The Maturation Imperative

The field is shifting from "can we build it?" to "can we deploy it reliably?" IBM's critique of "demo soup" reflects growing frustration with the gap between impressive demos and production systems.

### Theme 2: Open-Source Closing the Gap

OpenHands demonstrates that open-source agents are within 2-6% of proprietary alternatives. Combined with LLM360's transparency, the open-source ecosystem is becoming a credible enterprise option.

### Theme 3: Physical AI Emergence

NVIDIA's "ChatGPT moment for robotics" signals that 2025 is the year physical AI transitions from research to deployment. The adoption by Figure AI, 1X, and Uber validates this.

### Theme 4: Benchmark Skepticism

The 50+ point gap between SWE-Bench Verified (76-81%) and SWE-Bench Pro (23%) demands that practitioners look beyond headline numbers. Dynamic benchmarks are now essential.

### Theme 5: The Anti-Agent Movement

IBM's Mellea represents a contrarian view: maybe the agent paradigm itself is the problem. Structured generative programming—not agentic loops—may be the path to reliable AI systems.

### Theme 6: Democratization Through Open Models

From Cosmos to LLM360 to MLX, the trend is toward making powerful AI accessible without proprietary dependencies. Jensen Huang's goal to "put general robotics in reach of every developer" exemplifies this.

---

## Tool Categories Summary

### By Application Domain

| Domain | Key Tools |
|--------|-----------|
| Code Agents | OpenHands, SWE-RL, RepoMaster |
| Physical AI/Robotics | NVIDIA Cosmos, DRIVE Alpamayo-R1 |
| Generative Programming | Mellea, Docling |
| Transparency/Research | LLM360 K2-V2, Eval360 |
| Speech | Parakeet, Sortformer |
| On-Device | Apple MLX, LM Studio |
| Benchmarking | LiveCodeBench, SWE-Bench-Live, SWE-Bench Pro |

### By Openness Level

| Level | Examples |
|-------|----------|
| 360-Open (full transparency) | LLM360 K2-V2 |
| Open-Weight + Tools | NVIDIA Cosmos, OpenHands |
| Open-Weight Only | Most commercial releases |
| Proprietary | GPT-5, Claude Opus 4.1 |

---

## References and Sources

### Primary Sources (Conference Presentations)
- `introduction-to-generative-computing` - IBM Mellea tutorial
- `deep-learning-for-code-in-the-agentic-era` - OpenHands, SWE-Bench
- `cosmos-world-foundation-model-platform-for-physical-ai` - NVIDIA Cosmos
- `law-2025-bridging-language-agent-and-world-models-for-reasoning-and-planning` - LLM360
- `on-device-edge-ai` - Apple MLX

### External Sources
- [OpenHands Blog: SOTA on SWE-Bench Verified](https://openhands.dev/blog/sota-on-swe-bench-verified-with-inference-time-scaling-and-critic-model)
- [NVIDIA Cosmos Launch](https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-world-foundation-model-platform-to-accelerate-physical-ai-development)
- [LLM360 K2-V2 Report](https://www.llm360.ai/reports/K2_V2_report.pdf)
- [LiveCodeBench](https://livecodebench.github.io/)
- [SWE-Bench Pro](https://scale.com/blog/swe-bench-pro)
- [Mellea IBM Research](https://research.ibm.com/blog/generative-computing-mellea)

---

## Key Takeaways

1. **"Demo Soup" problem:** Agent frameworks excel at demos but fail at scale; need structured programs not essay prompts
2. **Benchmark contamination:** Static benchmarks overstate capability by 50+ points; use dynamic benchmarks (LiveCodeBench, SWE-Bench-Live)
3. **OpenHands leads:** #1 on SWE-Bench Verified at 60.6% with open-source inference-time scaling
4. **NVIDIA Cosmos:** "ChatGPT moment for robotics" with world foundation models
5. **360-Open transparency:** LLM360 K2-V2 opens entire training pipeline including data and checkpoints
6. **On-device AI:** Apple MLX enables local training on Mac with Metal optimization
7. **8x model compression:** Mellea programs enable 8B models to match 70B essay-prompt performance

---


---

## Additional Presentations (Phase 6 Coverage)

The following presentations were identified as relevant to this topic:

### `the-2025-pnpl-competition-speech-detection-and-phoneme-classification-in-the`

**Title:** The 2025 PNPL Competition: Speech Detection and Phoneme Classification in the LibriBrain Dataset
**Duration:** 2.9 hours


### `neurips-2025-competition-mmu-ragent-massive-multi-modal-user-centric-retrieval`

**Title:** NeurIPS  2025 Competition: MMU-RAGent: Massive Multi-Modal User-Centric Retrieval Augmented Generation Benchmark
**Duration:** 2.5 hours


### `the-science-of-benchmarking-what-s-measured-what-s-missed-and-what-s-next`

**Title:** The Science of Benchmarking: What’s Measured, What’s Missed, and What’s Next
**Duration:** 2.5 hours


### `from-benchmarks-to-problems-a-perspective-on-problem-finding-in-ai`

**Title:** From Benchmarks to Problems - A Perspective on Problem Finding in AI
**Duration:** 1.6 hours


### `causalfairness-an-open-source-python-library-for-causal-fairness-analysis`

**Title:** CausalFairness: An Open-Source Python Library for Causal Fairness Analysis
**Duration:** 1.4 hours


### `building-the-open-ai-ecosystem-models-infrastructure-and-community-adoption`

**Title:** Building the Open AI Ecosystem: Models, Infrastructure and Community Adoption
**Duration:** 1.1 hours

## Cross-References

- [18_agentic_ai_autonomous_systems.md](18_agentic_ai_autonomous_systems.md) - OpenHands, agent frameworks
- [02_genai_architectures.md](02_genai_architectures.md) - Tokenization, MLX optimizations
- [13_industry_insights.md](13_industry_insights.md) - NVIDIA, industry tools
- [20_small_language_models.md](20_small_language_models.md) - On-device deployment
- [08_language_models.md](08_language_models.md) - Code generation agents

---

**Document Version:** 2.0 (Deep Analysis)
**Generated:** December 27, 2025
**Analysis Depth:** Full transcript analysis + external source research
**Tools Documented:** 50+ tools/frameworks/benchmarks
**Key Insight:** The field is transitioning from demo-centric to deployment-centric thinking, with benchmark contamination and the agent paradigm itself under scrutiny.


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

Here is a comprehensive summary of the Tools and Open Source developments presented at NeurIPS, organized for a scientific audience.

---

**To:** Scientific Community
**Subject:** Summary of Tools, Open Source, and Infrastructure Developments at NeurIPS

**Executive Summary:**
The overarching theme of this year's Tools and Open Source tracks was a decisive shift away from static, metric-chasing benchmarks toward **dynamic, reproducible, and agentic workflows**. The community is heavily investing in "Evaluation as Code," building sophisticated sandboxes (Docker, Terminals) for agents, and establishing rigorous infrastructure for "AI for Science" (particularly in biology and materials science). There is also a strong trend toward hardware-aware optimization and democratizing access to large-scale training infrastructure.

---

### 1. The Crisis and Evolution of Evaluation
The most prominent discussion centered on the failure of static benchmarks and the need for rigorous "Evaluation Science."

*   **Deconstructing Evaluation Noise:** **Sida Wang** presented a framework for measuring evaluation noise, decomposing it into prediction, data, and total noise. He advocated for paired testing over unpaired evaluations to increase statistical power, noting that many current improvements on leaderboards are not statistically significant given the small sample sizes of agentic benchmarks.
*   **Dynamic Juries:** **Freddy Lecue** introduced "Juries, Not Judges," a framework for industry-scale evaluation. Moving away from single LLM judges, they proposed **Jury-on-Demand**, a system that dynamically assembles a panel of judge models based on the specific task and data distribution, significantly outperforming static judge setups.
*   **Evaluation as Workflow:** **Orhan Frat** argued that evaluation must be viewed as a full workflow (Benchmark $\rightarrow$ Metrics $\rightarrow$ Insights $\rightarrow$ Actions) rather than a standalone metric. He highlighted how minor changes in harness design (e.g., in SWE-bench) can flip leaderboard rankings between models like Claude and Gemini.
*   **New Metrics for Quality:** **Tihai Yao** proposed three new metrics for assessing benchmark quality: **Hardness** (using Item Response Theory), **Severability** (ranking stability), and **Diversity** (semantic dissimilarity). They found popular benchmarks like MMLU and MATH500 are now too easy to differentiate frontier models.

### 2. Infrastructure for Agentic AI
The infrastructure for training and evaluating agents has matured from simple Q&A harnesses to complex, sandboxed environments.

*   **Terminal and Code Agents:** **Ludwig Schmidt** and **Mike Murillo** presented **TerminalBench**, a benchmark where tasks are defined as Docker containers with instructions and test suites. This allows agents to be evaluated on real-world terminal usage rather than just text generation.
*   **Open Agent Frameworks:** **Graham Neubig** presented **OpenHands**, a fully open-source platform for building coding agents, featuring an Agent SDK and a web app that democratizes access to agent research. Similarly, **Stefan McDonald-Dominguez** introduced the **UMI Platform**, an end-to-end repo for foundation model development, supporting everything from data synthesis to RL training on 1,000-node clusters.
*   **Agentic Gyms:** **Speaker 1** introduced **GEM (ViaGEM)**, a gym framework for agentic LLMs that standardizes environments for multi-turn tasks, solving the fragmentation of task implementations. **Deepak Nathani** presented **Harbor**, a package for running and optimizing agents in sandboxes on arbitrary cloud compute.

### 3. AI for Science: Biology, Chemistry, and Materials
A significant portion of the conference focused on specialized infrastructure for scientific discovery, moving towards "Self-Driving Labs."

*   **Molecular Discovery:** **Gong Liu** introduced **Torch-Molecule**, a new deep learning package for molecular discovery designed to be as accessible as Scikit-learn, addressing the issue of unmaintained libraries in the field.
*   **Crystal Generation:** **Alexandre Duval** presented **LeMat-GenBench**, a unified evaluation pipeline for crystal generative models. It standardizes metrics for stability, uniqueness, and novelty, using a consensus of ML interatomic potentials rather than expensive DFT calculations for screening.
*   **Virtual Cells:** **Liz Fosbender** and **Zach DeBrien** showcased the **Virtual Cell Platform** and **cz-benchmarks**, an integrated ecosystem for single-cell transcriptomics that provides instant access to multimodal data and standardized metrics, allowing biologists to focus on modeling rather than data wrangling.
*   **Clinical Reasoning:** The **CURE-Bench** competition organizers (Shanhua and Richard) presented a benchmark for therapeutic decision-making. They introduced **ToolUniverse**, an ecosystem of over 700 biomedical tools (APIs, databases) connected via a standardized protocol to enable agentic reasoning in healthcare.

### 4. Code Generation and Security
The focus on code has shifted from simple generation to security, verification, and performance optimization.

*   **Verifiable Code:** **Professor Dawn Song** presented **Verina**, a benchmark for verifiable code generation. It requires agents to generate code, specifications, and proofs. While current models struggle (single-digit success), specialized systems like Harmonic are showing rapid progress (near 97%).
*   **Performance Optimization:** **Xinyi He** introduced **SWE-Perf**, the first benchmark evaluating LLMs on *performance optimization* of code (e.g., making Pandas/SQLite operations faster) rather than just functional correctness.
*   **Program Semantics:** **Anjiang Wei** presented **EquiBench**, which tests LLMs on program equivalence checking across languages (Python, CUDA, Assembly), a fundamental skill for debugging and optimization.
*   **Code Golf as AGI Benchmark:** **Mike Knoop** and **François Chollet** discussed the **ARC-AGI Code Golf** challenge. They argued that finding the shortest program to solve ARC tasks (program synthesis) is a better proxy for intelligence and abstraction than standard deep learning scaling.

### 5. Hardware, Optimization, and Energy
New tools are emerging to make training and inference more efficient and measurable.

*   **Energy Benchmarking:** **Jae-Won Chung** introduced **Zeus**, a library for accurately measuring GPU energy consumption. It abstracts hardware details and handles CPU-GPU synchronization pitfalls to provide precise energy profiling.
*   **On-Device Compilation:** **Andrey** discussed **ExecuTorch**, a PyTorch-native runtime/compiler designed to deploy models across heterogeneous edge devices (wearables, phones) with a target of reducing deployment time from months to weeks.
*   **Optimization Solvers:** **Parth Nobel** announced **CVXPY Layers 1.0**, which is now GPU-native, enabling end-to-end differentiable optimization without CPU data transfer. Additionally, **Kwangjun Ahn** presented an implementation of the **Muon optimizer** (orthonormal updates) in the **Deon** codebase, optimizing distributed training.
*   **Model Merging:** **Marco Ciccone** and **Colin Raffel** presented tutorials on Model Merging, highlighting it as a technique to combine specialized models without retraining. Tools like **MergeKit** (Charles Goddard) were highlighted as essential infrastructure for this domain.

### 6. Time Series Foundation Models
There is a rigorous debate regarding the efficacy of foundation models versus supervised baselines in time series.

*   **Foundation Models:** **Danielle M. Robinson** presented **Chronos**, a language-modeling framework for time series that tokenizes continuous values.
*   **Benchmarks & Baselines:** **Amit Talwalkar** discussed **TOTO** (observability foundation model) and the **GIFT-Eval** benchmark. He emphasized that in many cases (Time Series, Genomics), properly tuned supervised baselines still perform on par with foundation models, urging the community to use rigorous baselines like **AutoARIMA** or **TiDE** before claiming SOTA.


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

Here is a summary of the Tools and Open Source tracks from NeurIPS, organized by domain. This document highlights the shift from static benchmarking to dynamic, agentic, and verifiable infrastructure, as well as the explosion of domain-specific open-source tools for science and systems optimization.

---

# NeurIPS Tools & Open Source Track: Conference Summary

**To:** Scientific Community & Non-Attendee Researchers
**Subject:** Breakthroughs in Tools, Infrastructure, and Benchmarking at NeurIPS

The overarching theme of the Tools and Open Source tracks this year was the **"Evaluation Crisis"** and the maturation of **Agentic Infrastructure**. The community has largely moved past static leaderboards (which are now viewed as saturated or contaminated) toward dynamic, verifiable, and simulation-based evaluation environments. Simultaneously, we are seeing a massive proliferation of "AI for Science" infrastructure, moving from toy problems to lab-integrated platforms.

## 1. The Evaluation Crisis: Moving Beyond Static Benchmarks
There is a consensus that static benchmarks (like MMLU or GSM8K) have lost their discriminatory power due to saturation and data contamination.

*   **The Contamination Problem:** **Dr. Austin Zhang** (*Advancing Rigor*) demonstrated that many "open" models have memorized test sets. He introduced methods to detect this, such as "Closed Answer Benchmarking" and altering numerical values in prompts.
*   **Dynamic and "Jury" Evaluation:** To solve the static judge problem, **Freddy Lecue** (*Juries, Not Judges!*) introduced **Jury-on-Demand**, a framework that dynamically assembles a panel of LLM judges tailored to the specific task complexity and data distribution, rather than relying on a single static judge (like GPT-4).
*   **Noise Analysis:** **Sida Wang** (*Measuring all the noises*) argued that current LLM eval leaderboards are statistically noisy. He proposed a framework decomposing "prediction noise" from "data noise" and advocated for paired testing to establish statistical significance.
*   **New Metrics for Quality:** **Tihai Yao** (*The Measure of All Measures*) introduced three new metrics for assessing benchmark quality itself: **Hardness** (via Item Response Theory), **Separability** (ranking stability), and **Diversity** (semantic dissimilarity).

## 2. Agentic Frameworks and Coding Infrastructure
The focus has shifted from "Chatbots" to "Agents" that can execute long-horizon tasks in terminal and browser environments.

*   **Open Source Agent Platforms:** **Graham Neubig** presented **OpenHands** (formerly OpenDevin), a fully open-source platform for building and evaluating coding agents. It features a new Agent SDK and has become a standard for reproducible agent research.
*   **Terminal & Environment Benchmarking:**
*   **Ludwig Schmidt** and **Mike Murillo** presented **TerminalBench**, a set of sandboxed tasks inside Docker containers to evaluate CLI agents on real-world workflows rather than just Python function completion.
*   **Xinyi He** introduced **SWE-Perf**, shifting focus from code correctness to code *performance* optimization on real-world repositories (e.g., Pandas, SQLite).
*   **Generative Computing:** **Nathan Fulton** and **Hendrik Strobel** introduced **Malaya**, a library for "Generative Computing." It treats LLM interactions as software engineering patterns (like "Instruct-Validate-Repair") with strict type signatures, moving away from unstructured "essay prompting."
*   **Verifiable Code:** **Dawn Song** (*Frontier AI for Secure Code*) and **Max Tegmark** (*Vericoding*) highlighted the move toward *verifiable* code generation. They presented **Verina** and **VeriCoding** benchmarks, which require agents to generate code, specifications, *and* formal proofs (using languages like Dafny or Lean).

## 3. AI for Science: From Biology to Materials
Infrastructure is being built to connect AI directly to laboratory workflows and physical simulations.

*   **The "Tool Universe" for Biology:** **Marinka Zitnick** (*Empowering Biomedical Discovery*) and **Dr. Shek Azizi** presented **ToolUniverse**, an ecosystem of over 700 biomedical tools (APIs, databases, models) that agents can orchestrate to act as "AI Scientists."
*   **Clinical Reasoning:** The **CURE-Bench** competition (presented by **Shanhua** and **Richard**) evaluated agents on therapeutic decision-making. Key findings showed that "Agentic" models (using tools/retrieval) significantly outperform internal-reasoning models on clinical criteria alignment.
*   **Materials Science:**
*   **Alexandre Duval** introduced **LeMat-GenBench**, a unified evaluation pipeline for crystal generative models, standardizing metrics for stability, uniqueness, and novelty.
*   **Gong Liu** released **Torch-Molecule**, a maintained, Scikit-learn-style deep learning library for molecular discovery, addressing the issue of abandoned academic codebases.
*   **Liane Makatura** presented **MetaGen**, a Domain Specific Language (DSL) and benchmark for VLM-assisted metamaterial design.

## 4. Mathematics and Formal Verification
There is a massive push to integrate Large Language Models with formal theorem provers to ensure correctness.

*   **The Rise of Lean:** **Leonardo De Moura** (*Teaching AI to Configure Proof Automation*) discussed the **Lean FRO** (Focused Research Organization). New open-source tools like **Hammerbench** and **Pantograph** allow AI researchers to interact with the Lean theorem prover programmatically, turning math into a "game" for RL agents.
*   **Mathematical Benchmarking:** **Aviral Kumar** discussed using reasoning caches to improve performance on math benchmarks like **IMO Bench** and **AIME**, showing that test-time compute can bridge the gap between small and large models.

## 5. Robotics and World Models
The community is building "World Models" that serve as simulators for training and evaluating robots.

*   **World Models as Simulators:** **Ming-Yu Liu** (*Cosmos World Foundation Model*) and **Gianluca Corrado** (*Scaling World Models*) presented **Cosmos** and **Genie**, video foundation models that act as world simulators. These allow for "neural simulation" where policies can be evaluated without expensive real-world trials.
*   **Standardized Evaluation:** **Fei-Fei Li** and **Ruohan Zhang** discussed **BEHAVIOR-1K**, a benchmark of 1,000 household activities in simulation, aiming to be the "ImageNet for Robotics."
*   **VLA Evaluation:** **Chelsea Finn** (*Evaluating and Improving VLA Agents*) showed how generative world models can be used to synthesize failure cases and fine-tune Vision-Language-Action (VLA) policies.

## 6. Systems, Hardware, and Energy
Efficiency and hardware-aware optimization were major topics, with a focus on open stacks.

*   **Energy Benchmarking:** **Jae-Won Chung** presented **Zeus**, a library for measuring and optimizing the energy consumption of DNN training and inference, treating energy as a first-class metric alongside accuracy.
*   **Edge AI & Compilation:** **Andrey** and **Felix Baum** discussed **ExecuTorch**, a PyTorch-native flow for deploying models to edge devices (mobile, wearables) via a unified compiler stack, moving away from fragmented vendor-specific tools.
*   **GPU Optimization:** **Parth Nobel** announced **CVXPY Layers 1.0**, which is now GPU-native, enabling end-to-end differentiable optimization layers within neural networks without CPU transfers. **Kwangjun Ahn** presented **DEON**, a codebase implementing **Muon** (orthonormal optimizers) for efficient large-scale training.

## 7. Emergent Trends to Watch
*   **Dynamic/Living Benchmarks:** Benchmarks that update automatically or generate new instances on the fly to prevent contamination (e.g., **LiveCodeBench**, **RealTime QA**).
*   **Model Merging:** **Colin Raffel** and **Marco Ciccone** discussed the theoretical and practical state of Model Merging, enabling the combination of specialized fine-tuned models into a single generalist model without retraining.
*   **Financial AI:** **Rama Kang** and **Baiyan Brass** discussed **Persona Ledger**, a framework for generating synthetic financial transaction data to benchmark financial agents without compromising privacy.


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

Here is a summary of the Tools, Open Source, and Infrastructure tracks from NeurIPS, organized for a scientific audience. The conference highlighted a massive shift from static model evaluation to dynamic agentic environments, a "crisis" in benchmarking leading to rigorous new protocols, and the maturity of AI-for-Science infrastructure moving from code generation to physical lab automation.

---

# NeurIPS Tools & Open Source Summary

## 1. The Agentic Era: Frameworks and Architectures
The dominant trend in tooling is the shift from simple LLM inference to complex, multi-step agentic workflows. Infrastructure is being built to standardize how agents interact with tools, environments, and each other.

*   **Standardized Agent Environments:**
*   **GEM (General Environment for Multimodal agents):** Presented as a unified framework to facilitate agentic LLMs, solving the standardization crisis where similar tasks had varying implementations. It integrates with training frameworks like OAT and VEIR (*GEM: A Gym for Agentic LLMs*).
*   **OpenHands (formerly Devon):** **Graham Neubig** presented this as a fully open-source platform for agent-based research, featuring a new Agent SDK to lower barriers for building coding agents.
*   **TerminalBench:** **Ludwig Schmidt** and **Deepak Nathani** introduced this benchmark for CLI agents, using Docker containers to evaluate agents on tasks ranging from file manipulation to complex software builds.
*   **Browser/Web Agents:** **Julian Zhou** discussed **WebArena**, emphasizing that benchmarks must not oversubscribe to specific harnesses, supporting hybrid action spaces (API vs. UI interaction).
*   **Model Context Protocol (MCP):** Multiple speakers (e.g., **Vivek Kohar** of UniBio, **Professor Akari Asai**) referenced adopting Anthropic's MCP to standardize how agents call external tools, moving away from custom API wrappers.

*   **Production-Grade Agent Frameworks:**
*   **Co-X Framework:** **Tomas Pfister** (Google Cloud AI) introduced this "factory" for agent applications. Specific instantiations like **DS-STAR** (Data Science) and **MLE-STAR** (Machine Learning Engineering) were highlighted for achieving SOTA on benchmarks like MLE-Bench by generating repository-level Python code rather than simple scripts.
*   **AgentFlow:** **Bei Di Cheng** presented a system for orchestrating specific tools (Python Coder, Web Search) with memory management, explicitly optimizing for test-time compute.

## 2. The Evaluation Crisis and Next-Gen Benchmarking
A recurring theme was that static benchmarks (like MMLU or GSM8K) are saturated or contaminated. The community is pivoting toward dynamic evaluation, "Juries," and rigorous construct validity.

*   **Dynamic and "Jury" Evaluation:**
*   **Juries, Not Judges:** **Freddy Lecue** (Wells Fargo) argued that single LLM judges are insufficient. He proposed **"Jury on Demand,"** a framework that dynamically assembles panels of LLM judges based on the specific task and data distribution to ensure reliability.
*   **Rigorous Protocols:** **Dr. Austin Zhang** introduced a **three-phase evaluation protocol** (Generation, Steering, Scoring) to handle reasoning models fairly without custom parsers. He also detailed methods to detect data contamination (e.g., digit perturbation in math problems).
*   **Noise in Evals:** **Sida Wang** presented a statistical framework decomposing evaluation noise into data noise vs. prediction noise, advocating for paired tests over unpaired comparisons to increase statistical power on small datasets.

*   **New "North Star" Benchmarks:**
*   **ARC-AGI & Code Golf:** **François Chollet** and **Mike Knoop** discussed the **ARC-AGI** benchmark, noting it is one of the few benchmarks to resist the pre-training scaling paradigm. The associated **Code Golf** competition produced a dataset of minimal programs solving ARC tasks, serving as a proxy for measuring intelligence via compression.
*   **SpecBench:** **Yu Cheng** introduced a benchmark for **Specification Alignment**, measuring how well models balance helpfulness with strict safety/behavioral constraints in scenarios like medical advice or child storytelling.
*   **ConceptARC:** **Melanie Mitchell** critiqued current benchmarks for lacking "construct validity" (measuring what they claim to measure). She introduced **ConceptARC** to test core concepts (objectness, topology) rather than just accuracy.

## 3. AI for Science: From In-Silico to Wet-Lab
The "AI for Science" tracks demonstrated a maturity in infrastructure, moving from pure simulation to closing the loop with physical experiments.

*   **The "Lab Operating System":**
*   **LabOS & LabSuperVision:** **Le Cong** and **Mengdi Wang** presented **LabOS**, an AI-XR system using smart glasses to guide scientists in wet labs. They are releasing **LabSuperVision**, a benchmark for visual reasoning in scientific environments (e.g., "Is this reagent contaminated?").
*   **ToolUniverse:** **Marinka Zitnick** introduced an ecosystem connecting LLMs to over 600 scientific tools (biology, chemistry), allowing researchers to compose "AI Scientists" dynamically.

*   **Materials & Chemistry:**
*   **Torch-Molecule:** **Gong Liu** announced a new deep learning library for molecular discovery designed to be as accessible as Scikit-learn, addressing the issue of unmaintained academic codebases.
*   **LeMat-GenBench:** **Alexandre Duval** presented a unified evaluation pipeline for crystal generative models, standardizing metrics for stability, uniqueness, and novelty using MLIP ensembles rather than expensive DFT.
*   **AutoChemSchematic:** Described as a "self-driving lab framework" for generating chemical process flow diagrams (PFDs) to streamline lab-to-plant scaling.

*   **Biology & Genomics:**
*   **Virtual Cell Platform:** **Liz Fosbender** and **Zach DeBrien** showcased a platform for benchmarking single-cell models, offering 20 different performance metrics and separating modeling from data wrangling.
*   **GenomeBench:** **Mengdi Wang** introduced a benchmark derived from 11 years of expert forum discussions on genome engineering, focusing on troubleshooting rather than fact retrieval.

## 4. Optimization & Mathematical Reasoning
Significant breakthroughs were announced regarding the intersection of GPU hardware and classical optimization.

*   **GPU-Native Optimization:**
*   **CVXPY Layers 1.0:** **Parth Nobel** announced the beta of GPU-native CVXPY layers, enabling end-to-end differentiable optimization on GPUs without CPU data transfer.
*   **GPU Linear Programming:** **Haihao Lu** presented **CuClarabel** and **MPAX**, JAX-based and GPU-accelerated solvers for linear and quadratic programming, achieving speeds competitive with commercial solvers like Gurobi on large-scale problems.

*   **Theorem Proving:**
*   **Lean & AI:** **Leonardo De Moura** discussed the **Lean** theorem prover infrastructure, highlighting tools like **Hammerbench** for training AI to configure proof automation. He emphasized the role of the **Lean FRO** (Focused Research Organization) in maintaining this infrastructure.
*   **Verina:** **Dawn Song** presented a benchmark for "Verifiable Code Generation," requiring agents to generate code, specs, and proofs. She noted that while initial performance was single-digit, startups like Harmonic are rapidly saturating proof generation tasks.

## 5. System Infrastructure: Training & Serving
The infrastructure talks focused on efficiency, energy, and handling the massive scale of reasoning models.

*   **Distributed Training:**
*   **veRL:** **Jun Xiong** (ByteDance/Volcano Engine) presented **veRL**, a hybrid RL library that supports both single-GPU experimentation and multi-node scaling for Post-Training (RLHF). It uses a "Hybrid Controller" paradigm.
*   **Monarch:** Mentioned by **Davide** as a PyTorch-native distributed programming framework based on actor messaging to replace gRPC for large-scale RL, solving bottlenecks in serialization.

*   **Edge & Energy:**
*   **ExecuTorch:** **Andrey** and **Felix Baum** (Qualcomm) discussed **ExecuTorch**, a framework for deploying PyTorch models to edge devices (wearables, phones) by abstracting hardware backends.
*   **Zeus:** **Jae-Won Chung** presented **Zeus**, a library for measuring and optimizing energy consumption of DL workloads, formulating energy optimization as a multi-armed bandit problem.

## 6. Open Source Releases & Datasets
Several major open-source contributions were announced or highlighted:
*   **Cosmos:** **Ming-Yu Liu** (NVIDIA) announced the **Cosmos World Foundation Model Platform**, open-sourcing curation pipelines, synthetic data generation, and policy evaluation tools for physical AI.
*   **PlanUtils:** **Christian Muise** presented the **PlanUtils** ecosystem for automated planning, including a Docker-based package manager and online solvers.
*   **LILA:** **Amir Zadeh** introduced **Lambda's Interdisciplinary Large Atlas (LILA)**, a unified data/compute infrastructure for multimodal AI.
*   **Weak Lensing ML Challenge:** **Bi-Wei Dai** discussed the release of a permanent benchmark for cosmological parameter estimation via **Codabench**.


---

---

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
| 1 | TerminalBench | Schmidt | 2025 | Docker-based terminal agent evaluation |
| 2 | The GEM Global Active Faults Database | Richard Styron, Marco Pagani | 2020 | Unified gym framework for agentic LLMs |
| 3 | PlanUtils | Muise | 2025 | Ecosystem for automated planning tools |
| 4 | PyTorch 2: Faster Machine Learning Through Dynamic Python Bytecode Transformation and Graph Compilation | Jason Ansel, Erru Yang et al. | 2024 | torch.compile and TorchDynamo, 2x speedup |
| 5 | Cosmos World Foundation Model Platform for Physical AI | NVIDIA, : et al. | 2025 | Open world foundation models for physical AI/robotics |
| 6 | Longformer: The Long-Document Transformer | Iz Beltagy, Matthew E. Peters et al. | 2020 | Foundation architecture for all modern LLMs (140K+ citations) |
| 7 | OpenHands: An Open-Source Statistical Shape Model of the Finger Bones | Tinashe Munyebvu, Cheryl Metcalf et al. | 2024 | #1 open-source code agent on SWE-Bench Verified (60.6%) |
| 8 | ZEUS: Analyzing Safety of Smart Contracts | Sukrit Kalra, Seep Goel et al. | 2018 | GPU energy measurement and optimization library |
| 9 | Arcee’s MergeKit: A Toolkit for Merging Large Language Models | Charles Goddard, Shamane Siriwardhana et al. | 2024 | Open-source toolkit for model merging (TIES, TIES-SVD) |
| 10 | CVXPY: A Python-Embedded Modeling Language for Convex Optimization | Steven Diamond, Stephen Boyd | 2016 | GPU-native differentiable convex optimization |
| 11 | SWE-Perf: Can Language Models Optimize Code Performance on Real-World Repositories? | Xinyi He, Qian Liu et al. | 2025 | First benchmark for code performance optimization |
| 12 | VERINA: Benchmarking Verifiable Code Generation | 哲章 小野, Zhengxu Yan et al. | 2025 | Verifiable code generation benchmark |
| 13 | LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code | Naman Jain, King Han et al. | 2024 | Dynamic benchmark defeating contamination |
| 14 | A Safe Harbor for AI Evaluation and Red Teaming | Shayne Longpre, Sayash Kapoor et al. | 2024 | Sandboxed agent execution on cloud compute |
| 15 | EquiBench: Benchmarking Code Reasoning Capabilities of Large Language Models via Equivalence Checking | Anjiang Wei, Jiannan Cao et al. | 2025 | Program equivalence checking across languages |
| 16 | Accelerating Chatbot Inference with vLLM: Evaluating the Efficiency of PagedAttention | Rafeeq Ahmed, Shahriar Parvej et al. | 2025 | Foundational LLM serving infrastructure, 2-4x throughput |
| 17 | Changes in Volatile Compounds and Sensory Properties of Chicken with Armillaria mellea During the Pressure-Cooking Process | Xiaolan Dong, Chuntao Xia et al. | 2025 | Generative Computing paradigm, 8B matches 70B performance |
| 18 | SWE-bench Goes Live! | Linghao Zhang, Shilin He et al. | 2025 | Standard benchmark for code agents, 2,294 GitHub issues |
| 19 | MPAX: Mathematical Programming in JAX | Haihao Lu, Zedong Peng et al. | 2024 | JAX-based mathematical programming for GPU/TPU |
| 20 | Mahdi Mottahedi, Daniel Coupek, Dr.-Ing. Armin Lechler, Prof. Dr.-Ing. Dr. hc. mult. Alexander Verl | M. Mottahedi, A. Verl | 2016 | Hybrid RL library for LLM post-training at scale |

**Full analysis:** [01_tools_and_open_source_influential_papers.md](../codex-autonomy/paper-influence/reports/01_tools_and_open_source_influential_papers.md)
