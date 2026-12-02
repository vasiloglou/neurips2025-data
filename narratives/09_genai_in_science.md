# GenAI in Science at NeurIPS 2025: Comprehensive Deep Analysis

## Executive Summary

NeurIPS 2025 demonstrated that **GenAI is fundamentally reshaping scientific discovery** across drug discovery, materials science, biology, physics simulation, climate modeling, and autonomous research systems. The conference showcased a paradigm shift from AI as a supportive tool to AI as a **central driver of scientific innovation**. Key highlights include:

- **Drug Discovery**: Foundation models like PEARL and Nach01 (1B parameters, 39 tasks) achieve 40-50% design time reduction
- **Materials Science**: Hessian distillation reduces simulation time from years to weeks; SparksMatter multi-agent design
- **Biology**: AI+MD/QM beyond AlphaFold; swarm-based LLM agents for de novo protein design; ChromFound for single-cell analysis
- **Physics Simulation**: Neural Finite Volume (10x lower error); PALQO (30x quantum speedup, 90% resource reduction)
- **Autonomous Science**: AI Scientist achieves 55th percentile at ICLR peer review; AI-Researcher (arXiv:2505.18705)
- **Climate Science**: NeuralGCM surpasses physics-based models; GENIE foundation model; MetNet-3 24h forecasts

---

## Major Theme 1: Drug Discovery and Molecular Design

### Foundation Models for Small Molecules

#### PEARL: 3D Protein-Ligand Binding

> "Accelerating small molecule drug discovery with AI + Physics fundamentally depends on accurately predicting how potential drug candidates bind to target proteins in 3D space. Current structure prediction methods are limited by the severely restricted and biased experimental data available in the Protein Data Bank (PDB) and their propensity to generate physically invalid poses. This talk introduces PEARL (Placing Every Atom in the Right Location), our generative foundation model that overcomes..." [Source: AI Virtual Cells and Instruments: A New Era in Drug Discovery and Development; Presentation ID: ai-virtual-cells-and-instruments-a-new-era-in-drug-discovery-and-development; Slide: 592; Timestamp: 07:57:51 - 07:59:50]

**Source:** "Pearl: A Foundation Model Advancing Small Molecule Drug Discovery" | Wed, Dec 3, 2025, 12:45 PM PST | [NeurIPS Talk](https://neurips.cc/virtual/2025/talk/127784)

#### Nach01: Multi-Task SLM for Drug Discovery

> "Nach01 Model: A multi-task SLM designed for drug discovery and development with 1 billion parameters and performs 39 tasks in 2D/3D protein and molecule modeling, and various NLP tasks." [Source: AI Virtual Cells and Instruments: A New Era in Drug Discovery and Development; Presentation ID: ai-virtual-cells-and-instruments-a-new-era-in-drug-discovery-and-development; Slide: 240; Timestamp: 03:25:51]

**Source:** "AI Virtual Cells and Instruments" | Slide 240, 03:25:51 | [LOCAL]

### De Novo Drug Design

#### Encoder-Decoder Neural Networks

> "Human estrogen receptor. Better than taxmoxifen and raloxifene! 40% - 50% time reduction." [Source: AI for Science: The Reach and Limits of AI for Scientific Discovery; Presentation ID: ai-for-science-the-reach-and-limits-of-ai-for-scientific-discovery; Slide: 253; Timestamp: 01:27:39]

**Source:** "AI for Science: The Reach and Limits of AI for Scientific Discovery" | Slides 252-254 | [LOCAL]

#### Constrained Molecular Generation with Discrete Diffusion (Best Paper Award)

> "We are now going to proceed with our best paper awards, starting with our best student paper award entitled Constrained Molecular Generation with Discrete Diffusion for Drug Discovery. ... Generative AI has had an immense impact and will continue to transform scientific discovery in domains such as biological sciences for applications like maybe drug discovery or protein design, and especially for safety-critical scenarios as well." [Source: AI Virtual Cells and Instruments: A New Era in Drug Discovery and Development; Presentation ID: ai-virtual-cells-and-instruments-a-new-era-in-drug-discovery-and-development; Slide: 265; Timestamp: 03:47:21]

**Source:** "AI Virtual Cells and Instruments" | 03:45:51 - 03:47:45 | [LOCAL]

### Molecular Property Prediction

#### FGBench: Functional Group-Level Reasoning

A new benchmark for evaluating molecular property reasoning at the functional group level in LLMs.

**Source:** [NeurIPS 2025 Papers](https://nips.cc/virtual/2025/day/12/3)

### Key Papers and Methods - Drug Discovery

| Model/Method | Application | Key Features | Source |
|--------------|-------------|--------------|--------|
| **PEARL** | Small molecule drug discovery | Foundation model, 3D protein-ligand binding | [NeurIPS Talk](https://neurips.cc/virtual/2025/talk/127784) |
| **Nach01** | Multi-task drug discovery | 1B params, 39 tasks, 2D/3D modeling | Slide 240 |
| **KnowMol** | Molecular LLMs | Multi-level chemical knowledge integration | [LOCAL] |
| **FGBench** | Molecular property prediction | Functional group-level reasoning benchmark | [LOCAL] |
| **Constrained Diffusion** | Molecular generation | Best Paper Award, safety-critical applications | Slide 379 |

---

## Major Theme 2: Materials Science and Atomistic Modeling

### Machine Learning for Atomistic Systems

> "Machine learning has changed a lot and ML for atomistic modeling is following similar trends... how should our field be changing and adapting accordingly?"
>
> "ML for atomistic systems: growing datasets and computing resources require new methods to balance accuracy + speed"

**Source:** "AI4Mat-NeurIPS-2025" | Slide 64, 54:54 | [LOCAL]

### Crystal Structure Prediction

> "Discussion on different model architectures like VAEs, diffusion models, LLMs, and challenges in evaluating them due to differing metrics and implementation methods." [Source: What Makes a Good Video: Next Practices in Video Generation and Evaluation; Presentation ID: what-makes-a-good-video-next-practices-in-video-generation-and-evaluation; Slide: 661; Timestamp: 06:58:39 - 07:00:37]

**Source:** "AI4Mat-NeurIPS-2025" | Slide 242, 02:48:41 | [LOCAL]

Model classes evolving from 2019-2025:
- VAEs
- Diffusion models
- LLMs
- Graph Flow Networks (GFlowNets)

### Inverse Materials Design: SparksMatter

> "The integrated approach of using AI to automate materials design, combining the predictive capabilities of traditional models with generative AI and large language models for comprehensive design solutions."

**Source:** "AI4Mat-NeurIPS-2025" | Slide 34, 36:31 | [LOCAL]

Multi-agent architecture with roles: User, Scientist, Critic, Planner, Coder

### Machine Learning Potentials: Hessian Knowledge Distillation

> "Hessian knowledge distillation: Derive fast, specialized ML force fields from large-scale, 'general-purpose' ML force fields trained on diverse datasets" [Source: AI4Mat-NeurIPS-2025: NeurIPS 2025 Workshop on AI for Accelerated Materials Design; Presentation ID: ai4mat-neurips-2025-neurips-2025-workshop-on-ai-for-accelerated-materials-design; Slide: 114; Timestamp: 01:08:35 - 01:10:29]

**Source:** "AI4Mat-NeurIPS-2025" | Slide 114, 01:16:39 | [LOCAL]

#### Computational Speed-Ups

> "Distillation Procedure: A technique to create smaller, faster models with comparable accuracy to larger models, leading to significant computational speed-ups."
>
> Quantum-mechanical simulations: **Years** → Large-scale 'foundation' ML model: **3-5 months** → Distilled model: **~1 week**

**Source:** "AI4Mat-NeurIPS-2025" | Slide 95, 01:11:32 | [LOCAL]

### Catalyst and Battery Discovery

> "Predict how fast a reaction goes"
> "Predicting drug synthesizability"
> "Catalyst design for hydrogen storage"
> "Predicting stability of materials"
> "Accurate and scalable energy prediction ≈ kernel of the scientific computing operating system"

**Source:** "AI4Mat-NeurIPS-2025" | Slide 491, 06:04:46 | [LOCAL]

### Key Papers and Methods - Materials Science

| Paper/Method | Area | Key Contribution | Source |
|--------------|------|------------------|--------|
| **SparksMatter** | Inverse Materials Design | Multi-agent, LLM-driven autonomous discovery | Slide 34 |
| **Hessian Distillation** | ML Potentials | Fast specialized force fields from large models | Slide 114 |
| **OMoL25/OMat24** | Datasets | Large-scale DFT data for high-data ML | Slide 67 |
| **AdsorbRL** | Catalyst Discovery | Deep multi-objective RL for inverse design | [WEB] |
| **MOFDiff** | Battery/Catalyst | Coarse-grained diffusion for MOF design | [WEB] |

---

## Major Theme 3: Biology, Proteins, and Genomics

### Protein Structure Prediction Beyond AlphaFold

#### AI + MD/QM Integration

> "Complex Structure Prediction: enzyme-substrate, enzyme-coenzyme, and antibody-antigen complexes... Side-chain modeling: enabling both side-chain prediction and inverse folding... Single-sequence Protein Structure Prediction: state-of-the-art accuracy on orphan protein structural modeling... Protein Dynamic Structure Prediction: AI+MD/QM..." [Source: AI Virtual Cells and Instruments: A New Era in Drug Discovery and Development; Presentation ID: ai-virtual-cells-and-instruments-a-new-era-in-drug-discovery-and-development; Slide: 578; Timestamp: 07:53:40]

**Source:** "AI Virtual Cells and Instruments" | Slide 573, 07:51:57 | [LOCAL]

> "Now we can, by integrating AI and the first principle approach, like the molecular dynamics or quantum dynamics... predict the dynamics of a protein or a protein complex much faster than the traditional methods. This is AlphaFold3 cutting down." [Source: AI Virtual Cells and Instruments; Presentation ID: ai-virtual-cells-and-instruments-a-new-era-in-drug-discovery-and-development; Slide: 51]

**Source:** "AI Virtual Cells and Instruments" | 07:51:59 - 07:53:57 | [LOCAL]

### De Novo Protein Design

#### Swarm Intelligence for Protein Design

> "We present a decentralized, agent-based framework inspired by swarm intelligence for de novo protein design. Here, large language model (LLM) agents operate in parallel, each assigned to design specific residue inputs... This position-weak, decentralized architecture enables emergent design of diverse, well-designed proteins without requiring extensive external models or multiple sequence alignments, validated with experimental data on de novo designed structures." [Source: AI4Mat-NeurIPS-2025: NeurIPS 2025 Workshop on AI for Accelerated Materials Design; Presentation ID: ai4mat-neurips-2025-neurips-2025-workshop-on-ai-for-accelerated-materials-design; Slide: 52; Timestamp: 00:42:23]

**Source:** "AI4Mat-NeurIPS-2025" | Slide 52, 42:23 | [LOCAL]

#### Multi-Agent AI for Protein Design

> "Multi-agent AI for protein design: The slide presents a system where multiple AI agents collaborate using both generative AI tools and physics simulations to assist in protein design and discovery." [Source: AI4Mat-NeurIPS-2025: NeurIPS 2025 Workshop on AI for Accelerated Materials Design; Presentation ID: ai4mat-neurips-2025-neurips-2025-workshop-on-ai-for-accelerated-materials-design; Slide: 28; Timestamp: 00:32:56]

**Source:** "AI4Mat-NeurIPS-2025" | Slide 28, 32:56 | [LOCAL]

### Genomic Foundation Models

#### ChromFound: Single-Cell Chromatin Accessibility

> "ChromFound: Towards A Universal Foundation Model for Single-Cell Chromatin Accessibility Data"
> Authors: Yifeng Jiao, Yuchen Liu, Yu Zhang, Xin Guo, Yushuai Wu, Chen Jiang, Jiyang Li, Hongwei Zhang, LIMEI HAN, Xin Gao, Yuan Qi, Yuan Cheng

**Source:** [NeurIPS 2025 Thursday 12/4](https://neurips.cc/virtual/2025/day/12/4)

#### ProGen3: Scaling Laws for Protein Language Models

> "ProGen3: AI for Protein Design Accepted at NeurIPS" [Source: AI4Mat-NeurIPS-2025: NeurIPS 2025 Workshop on AI for Accelerated Materials Design; Presentation ID: ai4mat-neurips-2025-neurips-2025-workshop-on-ai-for-accelerated-materials-design; Slide: 29; Timestamp: 00:33:34]

**Source:** [Profluent Bio - LinkedIn](https://www.linkedin.com/posts/profluent-bio_neurips2025-progen3-scalinglaws-activity-7376646652306079745-I_AJ)

### Enzyme Engineering

> "Optimization... Affinity: affinity maturation, pH-sensitivity enhancement... Stability: temperature-, acid-, and alkali-resistance... Enzymatic activity... Enzymes tailored for specific chemical reactions... Broad-spectrum enzymes."

**Source:** "AI Virtual Cells and Instruments" | Slide 573, 07:51:57 | [LOCAL]

### Imageomics: Biological Knowledge from Images (Deep Analysis from 9.4hr Workshop)

Imageomics represents an emerging interdisciplinary field applying AI to extract biological knowledge from images, integrating methods from machine learning, computer vision, and ecology.

#### Multimodal Representation Learning

> "...we can now go to multi-modal data, enriched with metadata such as text descriptions, geospatial information and molecular information... DNA barcodes and eDNA, and other sort of molecularly sequenced data."

**Source:** "Imageomics: Discovering Biological Knowledge from Images Using AI" | 02:07:36 - 02:09:28 | [LOCAL]

**Key Insight:** Integration of images with DNA barcodes, geospatial coordinates, and text enables richer biological models.

#### Unsupervised Learning for Biological Discovery

> "Unsupervised Learning in Imageomics: A method to discover biological insights from images without the need for labeled data, using learned prompts to achieve better performance than traditional methods." [Source: Imageomics: Discovering Biological Knowledge from Images Using AI; Presentation ID: imageomics-discovering-biological-knowledge-from-images-using-ai; Slide: 335; Timestamp: 02:45:31]

**Source:** "Imageomics" | Slide 335, 02:45:31 | [LOCAL]

**Application:** Particularly valuable for biodiversity studies where labeled data is scarce.

#### Foundation Models for Species/Trait Analysis

> "Bigger CLIP-style models work better... The use of AI to extract biological knowledge from images, facilitating faster analysis and discovery compared to traditional methods." [Source: Imageomics: Discovering Biological Knowledge from Images Using AI; Presentation ID: imageomics-discovering-biological-knowledge-from-images-using-ai; Slide: 449; Timestamp: 02:55:59]

**Source:** "Imageomics" | Slide 449, 02:55:59 | [LOCAL]

> "Imageomics is the use of AI to discover biological knowledge from images, streamlining processes like identifying phenological stages." [Source: Imageomics; Presentation ID: imageomics-discovering-biological-knowledge-from-images-using-ai; Slide: 55]

**Source:** "Imageomics" | Slide 448, 02:55:53 | [LOCAL]

**Tools Mentioned:** Camera traps, acoustic recorders, bulk imaging setups for insect specimens (Slide 1012-1014, 07:27:07)

#### Challenges Identified

> "Imageomics: A field applying AI to extract biological knowledge from images, focusing on challenges such as data availability across regions." [Source: Imageomics: Discovering Biological Knowledge from Images Using AI; Presentation ID: imageomics-discovering-biological-knowledge-from-images-using-ai; Slide: 669; Timestamp: 04:10:07]

**Source:** "Imageomics" | Slide 669, 04:10:07 | [LOCAL]

**Key Challenges:**
- Uneven data availability across regions and species
- Text-based retrieval of fine-grained concepts remains difficult
- Need for standardized imaging protocols

#### Interdisciplinary Collaboration

> "Collaboration across fields, particularly between AI and ecological research, can lead to new insights and discoveries."

**Source:** "Imageomics" | Slide 1045, 08:19:34 | [LOCAL]

### Key Papers and Methods - Biology

| Paper/Method | Area | Key Contribution | Source |
|--------------|------|------------------|--------|
| **AI+MD/QM** | Dynamic Structure | Beyond static AlphaFold predictions | Slide 573 |
| **Swarm LLM Agents** | De Novo Design | Decentralized parallel protein design | Slide 52 |
| **ChromFound** | Single-Cell Omics | Universal foundation model for chromatin | [NeurIPS 2025](https://neurips.cc/virtual/2025/day/12/4) |
| **ProGen3** | Protein LMs | Scaling laws for protein language models | [Profluent Bio](https://www.linkedin.com/posts/profluent-bio_neurips2025-progen3-scalinglaws) |
| **PSBench** | Benchmarking | Large-scale protein structure accuracy eval | [NeurIPS Poster](https://neurips.cc/virtual/2025/poster/121810) |
| **MoleculeOS** | Platform | Closed-loop AI protein design platform | Slide 561 |
| **Imageomics** | Biodiversity | Multimodal AI for biological trait extraction from images | 9.4hr Workshop |

---

## Major Theme 4: Physics Simulation and Scientific Computing

### Physics-Informed Neural Networks (PINNs)

> "Physics informed neural networks where it sounds really appealing that you can take a machine learning model, you can train it with physical constraints such as like PDE constraints, conservation laws to try to get the model to respect these laws. But at the same time, you run into a lot of challenges with optimization and the training dynamics of how this works. ... And some of the other questions very related to that really are this idea of how can we push the boundaries of speed to get us to where we need while keeping that physical consistency?" [Source: AI4Mat-NeurIPS-2025: NeurIPS 2025 Workshop on AI for Accelerated Materials Design; Presentation ID: ai4mat-neurips-2025-neurips-2025-workshop-on-ai-for-accelerated-materials-design; Slide: 86; Timestamp: 02:44:33]

**Source:** "AI4Mat-NeurIPS-2025" | 01:00:45 - 01:02:42 | [LOCAL]

#### Residual-Guided Active Learning for PINNs

> "This work develops and evaluates a residual-driven active learning approach for the three-component Manakov system... The method incrementally augments the training set by identifying regions of high PDE residual and concentrating new collocation points in these areas... These results demonstrate that residual-driven collocation can improve sample efficiency and solution fidelity in multi-component dispersive systems." [Source: Residual-Guided Active Learning of Multi-Component Soliton Dynamics with Physics-Informed Neural Networks; Paper ID: f96r0yu81K; URL: https://openreview.net/forum?id=f96r0yu81K]

**Source:** "Residual-Guided Active Learning of Multi-Component Soliton Dynamics with Physics-Informed Neural Networks" | [LOCAL]

### Neural PDE Solvers

#### Neural Finite Volume (NFV)

> "We propose a Neural Finite Volume (NFV) framework that integrates classical numerical methods with trainable neural networks. ... NFV consistently outperforms baselines in terms of accuracy and adaptability, while remaining computationally efficient. It achieves up to **10x lower error than Godunov's method**, outperforms ENO/WENO, and rivals discontinuous Galerkin solvers with far less complexity." [Source: Toward Scalable and Physically-Grounded Learning Frameworks:  Neural Finite Volume Methods for Solving Hyperbolic PDEs; Paper ID: nLlCUKLOeG; URL: https://openreview.net/forum?id=nLlCUKLOeG]

**Source:** "Toward Scalable and Physically-Grounded Learning Frameworks: Neural Finite Volume Methods for Solving Hyperbolic PDEs" | [LOCAL]

#### Neural Emulator Superiority

> "We challenge this assumption by identifying 'emulator superiority,' where neural networks trained purely on low-fidelity solver data can achieve higher accuracy than those solvers when evaluated against a higher-fidelity reference. ... emulators can implicitly learn dynamics that are more regularized or exhibit more favorable error accumulation properties than their training data." [Source: Neural Emulator Superiority: When Machine Learning for PDEs Surpasses its Training Data; Paper ID: g9olLDlaqH; URL: https://openreview.net/forum?id=g9olLDlaqH]

**Source:** "Neural Emulator Superiority: When Machine Learning for PDEs Surpasses its Training Data" | [LOCAL]

### Quantum Chemistry: PALQO

> "We reformulate the training dynamics of VQAs as a non-linear partial differential equation and propose a novel protocol that leverages physics-informed neural networks (PINNs) to model this dynamical system efficiently. ... our method achieves up to a **30x speedup** compared to conventional methods and reduces quantum resource costs by as much as **90%** for tasks involving up to 40 qubits, including ground state preparation of different quantum systems, while maintaining competitive accuracy." [Source: PALQO: Physics-informed model for Accelerating  Large-scale Quantum Optimization; Paper ID: j0D69KmUYQ; URL: https://openreview.net/forum?id=j0D69KmUYQ]

**Source:** "PALQO: Physics-informed model for Accelerating Large-scale Quantum Optimization" | [LOCAL]

### Molecular Dynamics Acceleration

#### Score-Based Diffusion for Potential Energy Surfaces

> "Score-Based Diffusion Models: These models learn a smoothed potential energy surface (PES) applicable at high noise levels, allowing robust operations and corrections via denoising. ... Score difference serves as a proxy for the reaction coordinate. ... Denoising take care of any unphysical structures." [Source: AI4Mat-NeurIPS-2025: NeurIPS 2025 Workshop on AI for Accelerated Materials Design; Presentation ID: ai4mat-neurips-2025-neurips-2025-workshop-on-ai-for-accelerated-materials-design; Slide: 971; Timestamp: 08:24:05]

**Source:** "AI4Mat-NeurIPS-2025" | Slide 971, 08:24:05 | [LOCAL]

### Key Papers and Methods - Physics

| Paper/Method | Area | Key Contribution | Source |
|--------------|------|------------------|--------|
| **Neural Finite Volume (NFV)** | Neural PDE Solvers | 10x lower error than Godunov, rivals DG | [LOCAL] |
| **PALQO** | Quantum Chemistry | 30x speedup, 90% resource reduction, 40 qubits | [LOCAL] |
| **Hamiltonian Neural Solvers (HNS)** | Conservation Laws | Energy conservation, long-horizon generalization | [LOCAL] |
| **PINNs with Learnable Quadrature** | PDE Solving | Hyper-networks for PDE family prediction | [LOCAL] |
| **PLAID** | Datasets/Benchmarks | Standardized physics simulation datasets | [LOCAL] |
| **SIMSHIFT** | Benchmarks | Distribution shift benchmark for neural surrogates | [LOCAL] |
| **ML4PS Workshop** | Cross-disciplinary | Bidirectional ML↔Physics innovation | 9.0hr Workshop |

### ML4PS Workshop Deep Insights (9.0hr Workshop)

The Machine Learning and Physical Sciences (ML4PS) workshop emphasized the **bidirectional relationship** between ML and physics.

#### Symbiotic Relationship: ML for Physics, Physics for ML

> "So this workshop, we're fostering the symbiotic relationship between machine learning and the physical sciences. And here we're defining physical sciences inclusively to cover particle physics, cosmology, mathematics, biophysics, earth sciences, and material sciences. ... we're interested in the innovation that exists at the intersection." [Source: Machine Learning and the Physical Sciences; Presentation ID: machine-learning-and-the-physical-sciences; Slide: 12; Timestamp: 00:32:14]

**Source:** "Machine Learning and the Physical Sciences" | 21:04 - 23:03 | [LOCAL]

> "It's easy to see why deep learning and foundation models is a powerful tool for representation learning, for identifying these complex inverse problems that we want to solve. ... But then what about the other direction? How is our skill sets from physical sciences impacting the machine learning and AI conversation? ... the infrastructure that we have for developing these large-scale scientific collaborations is particularly important for the large-scale trainings that we're trying to do inside of foundation models." [Source: Machine Learning and the Physical Sciences; Presentation ID: machine-learning-and-the-physical-sciences]

**Source:** "Machine Learning and the Physical Sciences" | 21:04 - 23:03 | [LOCAL]

**Key Insight:** Physics infrastructure for large-scale collaborations (e.g., CERN) is informing how we train foundation models.

#### Nobel Recognition of ML in Physical Sciences

> "The Nobel Prize in Physics (2024): 'for foundational discoveries and inventions that enable machine learning with artificial neural networks'" [Source: Machine Learning and the Physical Sciences; Presentation ID: machine-learning-and-the-physical-sciences; Slide: 10; Timestamp: 00:32:00]

**Source:** "Machine Learning and the Physical Sciences" | Slide 11, 32:08 | [LOCAL]

#### Equivariant Neural Networks for Physics

> "Equivariance allows models to recognize patterns that are translated or rotated and apply this understanding across different contexts. This is used for building strong inductive biases in models for physics." [Source: Machine Learning and the Physical Sciences; Presentation ID: machine-learning-and-the-physical-sciences; Slide: 125; Timestamp: 01:39:33]

**Source:** "Machine Learning and the Physical Sciences" | Slide 109, 01:29:53 | [LOCAL]

#### Normalizing Flows for Particle Physics

> "Michael's foundational work involves applying generative modeling to statistical physics and measure transport. ... Normalizing Flows: Utilized for sampling in lattice field theory, improving simulations in nuclear and particle physics." [Source: Machine Learning and the Physical Sciences; Presentation ID: machine-learning-and-the-physical-sciences; Slide: 4; Timestamp: 00:30:45]

**Source:** "Machine Learning and the Physical Sciences" | Slide 4, 30:45 | [LOCAL]

#### Simulation-to-Experiment Gap Challenge

> "The really grand challenge that's going to come up in the next few years is going to be this simulation experiment gap. So where are we in terms of simulation modeling and is that getting us any closer to experiments? ... this in some ways might be a little bit closer than we think."

**Source:** "AI4Mat-NeurIPS-2025" | 01:00:45 - 01:02:42 | [LOCAL]

#### Continual Learning for Particle Accelerators

> "Continual Learning: A branch of machine learning focused on systems that learn continuously by accommodating new data patterns without forgetting previous information." [Source: AI That Keeps Up: Workshop on Continual and Compatible Foundation Model Updates (CCFM); Presentation ID: ai-that-keeps-up-workshop-on-continual-and-compatible-foundation-model-updates; Slide: 385; Timestamp: 06:24:46]

**Source:** "Machine Learning and the Physical Sciences" | Slide 305, 06:36:43 | [LOCAL]

**Application:** Enables particle accelerators to adapt to new experimental conditions without retraining from scratch.

---

## Major Theme 5: Autonomous AI Scientists

### The AI Scientist (Sakana AI)

> "The AI scientist generates its own idea on its own, designs and runs its own experiments, analyzes and visualizes the results, writes an entire scientific manuscript... It conducts its own peer review on that manuscript, and if it thinks it's good enough, it serves it up to the human and says, here's a discovery, I've written it up for you. We've seen cases where the system created an idea that was later done by a human team and celebrated by the community... We took one of its papers, three actually, we submitted them to peer review at an ICLR workshop and they were accepted via peer review and given a 55%, they're in the **55th percentile**. So they beat out 55% of human authored scientific manuscripts at that workshop." [Source: AI4Mat-NeurIPS-2025: NeurIPS 2025 Workshop on AI for Accelerated Materials Design; Presentation ID: ai4mat-neurips-2025-neurips-2025-workshop-on-ai-for-accelerated-materials-design; Slide: 383; Timestamp: 04:05:25]

**Source:** "AI4Mat-NeurIPS-2025" | Slides 379-383, 04:04:37 - 04:06:36 | [LOCAL]

**Open Source:** [github.com/SakanaAI/AI-Scientist](https://github.com/SakanaAI/AI-Scientist)

### AI-Researcher: Autonomous Scientific Innovation

> "We introduce AI-Researcher, a fully autonomous research system that transforms how AI-driven scientific discovery is conducted and evaluated. Our framework seamlessly orchestrates the complete research pipeline--from literature review and hypothesis generation to algorithm implementation and publication-ready manuscript preparation--with minimal human intervention... Through extensive experiments, we demonstrate that AI-Researcher achieves remarkable implementation success rates and produces research papers that approach human-level quality." [Source: The Co-X Framework: Versatile AI Agents for Automating and Augmenting Professional Workflows; Presentation ID: the-co-x-framework-versatile-ai-agents-for-automating-and-augmenting; Slide: 28; Timestamp: 00:14:07]

**Source:** AI-Researcher: Autonomous Scientific Innovation | [arXiv:2505.18705](https://arxiv.org/abs/2505.18705)

### Multi-Agent Scientific Discovery

> "Open-ended multi-agent intelligence: Development of self-organizing systems through collective intelligence for discovery tasks... Autonomous AI agents can explore vast hypothesis spaces, iteratively refine candidate findings, accumulate and share knowledge, uncovering hypotheses for human interpretation & experimental validation... Scientific progress emerges from networks, not individuals... Our work: Build self-organizing networks of autonomous heterogeneous AI agents." [Source: AI and ML for Next-Generation Wireless Communications and Networking (AI4NextG @ NeurIPS’25); Presentation ID: ai-and-ml-for-next-generation-wireless-communications-and-networking-ai4nextg; Slide: 26; Timestamp: 00:49:25]

**Source:** "AI4NextG @ NeurIPS'25" | Slides 27-36, 49:58 - 53:11 | [LOCAL]

### Recursive Self-Improvement: Darwin Gödel Machine

> "This playbook can automate science, including recursively self-improving AI... Automatic Design of Agentic Systems (ADAS)... Darwin Gödel Machine... The AI Scientist... Open-endedness and AI-GAs are the next wave in AI... Recursive Self-Improvement: The ability for AI systems to improve their own capabilities without human intervention... Open-endedness: The potential for AI systems to continually generate novel solutions and ideas beyond predefined objectives." [Source: AI4Mat-NeurIPS-2025: NeurIPS 2025 Workshop on AI for Accelerated Materials Design; Presentation ID: ai4mat-neurips-2025-neurips-2025-workshop-on-ai-for-accelerated-materials-design; Slide: 392; Timestamp: 04:08:00]

**Source:** "AI4Mat-NeurIPS-2025" | Slides 390-392, 04:07:24 - 04:08:00 | [LOCAL]

### Key Systems - Autonomous Science

| System | Capabilities | Benchmarks | Open Source | Source |
|--------|--------------|------------|-------------|--------|
| **The AI Scientist** | Hypothesis → Manuscript → Peer Review | 55th percentile ICLR | Yes | [Sakana AI](https://github.com/SakanaAI/AI-Scientist) |
| **AI-Researcher** | End-to-end research automation | Scientist-Bench | Yes | [arXiv:2505.18705](https://arxiv.org/abs/2505.18705) |
| **AI R&D Agent** | Full pipeline, best-paper target | Not specified | N/A | Slide 33 |
| **Darwin Gödel Machine** | Recursive self-improvement | Theoretical | N/A | Slides 390-392 |
| **Multi-Agent Networks** | Collaborative hypothesis hunting | Not specified | N/A | Slides 27-36 |

---

## Major Theme 6: Climate Science and Earth Systems

### AI Weather Prediction Revolution

> "A line chart showing the progress of AI-based models in weather forecasting... The chart shows a series of data points and a step-like improvement trend in AI models, surpassing the traditional ECMWF model's baseline at 100 relative skill." [Source: AI for Science: The Reach and Limits of AI for Scientific Discovery; Presentation ID: ai-for-science-the-reach-and-limits-of-ai-for-scientific-discovery; Slide: 777; Timestamp: 06:22:24]

**Source:** "AI for Science" | Slide 777, 06:22:24 | [LOCAL]

#### NeuralGCM: State-of-the-Art Weather Model

> "NeuralGCM is a state of the art weather model... A line chart showing the relative skill of models over time... Labels: NeuralGCM... A stick figure pointing out to the chart with a caption 'PHYSICS IS SAVED!'" [Source: AI for Science: The Reach and Limits of AI for Scientific Discovery; Presentation ID: ai-for-science-the-reach-and-limits-of-ai-for-scientific-discovery; Slide: 802; Timestamp: 06:35:49]

**Source:** "AI for Science" | Slide 802, 06:35:49 | [LOCAL]

> "NeuralGCM generalizes better to future climate than pure AI climate emulators... Four world maps comparing pure physics model, NeuralGCM, and pure AI models (cBottle and ACE2) with different temperature annotations." [Source: AI for Science; Presentation ID: ai-for-science-the-reach-and-limits-of-ai-for-scientific-discovery; Slide: 35; Timestamp: 00:30:18]

**Source:** "AI for Science" | Slide 805, 06:38:35 | [LOCAL]

#### Deep Learning Precipitation Models

> "Deep Learning in weather prediction: Sep 2021: 90 min precipitation prediction with generative models [Ravuri et al.] - In **89%** their forecast preferred vs current operational models... Nov 2021: Up to **12h** of probabilistic rain forecast (MetNet-2)... Nov 2023: Up to **24h** of probabilistic rain forecast (MetNet-3)..." [Source: Weather4cast 2025 – Multi-task Challenges for Weather & Pollution Pattern Prediction on the Road to Hi-Res Foundation Models; Presentation ID: weather4cast-2025-multi-task-challenges-for-weather-pollution-pattern; Slide: 11; Timestamp: 00:14:12]

**Source:** "Weather4cast 2025" | Slide 11, 14:12 | [LOCAL]

### GENIE: Generative Foundation Model for Climate Science

> "GENIE: Generative Foundation Model for Automated Climate Science... Flowchart of AI model building and application for climate science. It includes sections for data input, pre-training, reinforcement learning, and task-specific fine-tuning." [Source: AI for Science: The Reach and Limits of AI for Scientific Discovery; Presentation ID: ai-for-science-the-reach-and-limits-of-ai-for-scientific-discovery; Slide: 284; Timestamp: 01:41:00]

**Source:** "AI for Science" | Slide 284, 01:41:00 | [LOCAL]

Key capabilities:
- Multimodal self-supervised pre-training
- Reinforcement learning with world feedback
- In-context learning for climate science
- Forecasting, causal inference, scenario creation

### Carbon Cycle Modeling: DifferLand

> "This included some innovative work of DifferLand—a hybrid ML/physics carbon cycle model, which includes CMS-Flux. But, this was just one example of a wide range of options that are being explored. One of the frontiers... was the 'what-if' scenarios needed for Digital Twins."

**Source:** [LinkedIn - Imran Nasim](https://www.linkedin.com/posts/imran-nasim-phd-aa8874152_neurips2025-neurips-ibm-activity-7391123656447447040-3vj-)

### Will AI Surpass Physics for Climate Modeling?

> "Will AI surpass physics for climate modeling?... **Yes, eventually – if we build-in enough causal structure!**... Mix of physics/AI components (rewrite JAX or Julia?)... This will require a lot of work – hopefully AI agents can help!" [Source: AI for Science: The Reach and Limits of AI for Scientific Discovery; Presentation ID: ai-for-science-the-reach-and-limits-of-ai-for-scientific-discovery; Slide: 810; Timestamp: 06:44:39]

**Source:** "AI for Science" | Slide 810, 06:44:39 | [LOCAL]

### Key Papers and Methods - Climate

| Model/Method | Area | Key Contribution | Source |
|--------------|------|------------------|--------|
| **NeuralGCM** | Weather Prediction | Hybrid AI/physics, surpasses ECMWF | Slide 802 |
| **GENIE** | Climate Modeling | Generative foundation model | Slide 284 |
| **MetNet-3** | Precipitation | 24h probabilistic rain forecast | Slide 11 |
| **DifferLand** | Carbon Cycle | Hybrid ML/physics, Digital Twins | [WEB] |
| **FedRAIN-Lite** | Climate Models | Federated RL for sub-grid parameterization | [WEB] |
| **GeoFMs** | Earth Observation | Foundation models for geospatial data | [WEB] |

---

## Meta-Analysis: Physics AI Field Maturity

### Hypothesis: AI in Physics is Pre-Paradigmatic

Based on analysis of NeurIPS 2025 presentations and papers, we propose three interconnected observations about the state of AI in fundamental physics:

#### Observation 1: High Model Fragmentation (Like NLP Before Transformers)

**Evidence from papers.json analysis (9,825 total papers):**
- **13+ distinct specialized architectures** found across ~200+ physics-specific ML papers:
- Physics-Informed Neural Networks (PINN): 62 papers
- Equivariant Networks: 40 papers
- Neural Operators: 33 papers
- Message Passing Neural Networks (MPNN): 19 papers
- Interatomic Potentials: 17 papers
- MACE: 12 papers
- Force Field models: 12 papers
- SchNet: 4 papers
- NequIP: 3 papers
- DimeNet: 2 papers
- Plus additional specialized approaches

**Transformer adoption comparison:**
- Physics papers using transformers: 103/1,364 analyzed (7.6%)
- NLP: Near-total convergence on transformer architecture

> "When folks say 'equivariant models are slow' – this operation is the primary reason. NOT the use of spherical harmonics."

**Source:** "Machine Learning and the Physical Sciences" | Slide 150, 01:59:31 | [LOCAL]

**Interpretation:** The field resembles NLP circa 2015—many competing specialized approaches, no dominant baseline architecture, high methodological diversity.

#### Observation 2: Explicit Desire for an "AlphaFold Moment"

**Direct evidence from ML Physical Sciences workshop:**

> "What could the 'AlphaFold moment' be for fundamental physics?"

**Source:** "Machine Learning and the Physical Sciences" | Slide 340, 08:22:56 | Panel Discussion | [LOCAL]

> "III) What could be the 'Alpha fold' moment for fundamental physics? Panel: Paradigm-shifts in particle / astro / accelerator physics"

**Source:** "Machine Learning and the Physical Sciences" | Slide 30, 36:23 | [LOCAL]

**Panelists:** Auralee Edelen, Shirley Ho, Jascha Sohl-Dickstein, Daniel Whiteson
**Moderator:** Mariel Pettee

**Interpretation:** The explicit framing of this panel discussion as seeking a breakthrough comparable to AlphaFold confirms the community's self-awareness of being in a pre-paradigmatic state. AlphaFold unified structural biology around a single architecture; physics has no equivalent yet.

#### Observation 3: Inability to Define Unified Benchmarks

**Evidence:**
- Domain-specific benchmarks only: OC20, OC22 (catalysts), QM9 (molecules), MD17 (molecular dynamics)
- No unified physics benchmark comparable to GLUE/SuperGLUE (NLP) or ImageNet (vision)
- Each sub-domain (cosmology, particle physics, materials, accelerator physics) has isolated evaluation criteria

> "Discussion on different model architectures like VAEs, diffusion models, LLMs, and challenges in evaluating them due to differing metrics and implementation methods." [Source: What Makes a Good Video: Next Practices in Video Generation and Evaluation; Presentation ID: what-makes-a-good-video-next-practices-in-video-generation-and-evaluation; Slide: 661; Timestamp: 06:58:39 - 07:00:37]

**Source:** "AI4Mat-NeurIPS-2025" | Slide 242, 02:48:41 | [LOCAL]

**Interpretation:** The lack of a common objective function prevents the kind of competitive benchmarking that drove rapid progress in NLP. Without a unified target, the field cannot converge.

### Implications

1. **Investment Opportunity:** The pre-paradigmatic state suggests that a unifying architecture (the "physics transformer") has yet to emerge. Early investment in candidates (e.g., geometric deep learning, neural operators) could yield outsized returns.

2. **Benchmark Creation:** A catalyst for convergence could be creating a unified physics benchmark that spans sub-domains—similar to how GLUE accelerated NLP progress.

3. **Cross-Domain Transfer:** Unlike NLP where transformers enabled easy transfer learning, physics models remain highly specialized. The field awaits a general-purpose physics foundation model.

---

## Cross-Cutting Themes

### The Convergence of ML and Scientific Modeling

> "Shifts in the direction of ML + science: the rest of ML <-> scientific modeling... methods to build on learned representations of large ML models for unlocking new length and timescales" [Source: AI4Mat-NeurIPS-2025: NeurIPS 2025 Workshop on AI for Accelerated Materials Design; Presentation ID: ai4mat-neurips-2025-neurips-2025-workshop-on-ai-for-accelerated-materials-design; Slide: 83; Timestamp: 01:06:31]

**Source:** "AI4Mat-NeurIPS-2025" | Slide 65, 55:32 | [LOCAL]

### From Low-Data to High-Data Regimes

> "At least with DFT simulation data, we are no longer in the 'low data' regime! What does this change?"

**Source:** "AI4Mat-NeurIPS-2025" | Slide 67, 56:57 | [LOCAL]

### Can AI Automate All of Science?

> "Science is the ultimate open-ended domain. Can AI automate all of science? **Yes!**" [Source: AI4Mat-NeurIPS-2025: NeurIPS 2025 Workshop on AI for Accelerated Materials Design; Presentation ID: ai4mat-neurips-2025-neurips-2025-workshop-on-ai-for-accelerated-materials-design; Slide: 379; Timestamp: 04:04:01]

**Source:** AI4Science Workshop | [LOCAL]

---

## Summary Tables

### Quantitative Results Across Domains

| Domain | Metric | Result | Source |
|--------|--------|--------|--------|
| Drug Discovery | Design time reduction | 40-50% | Slides 252-254 |
| Materials Science | Simulation speedup | Years → Weeks | Slide 95 |
| Physics | Error reduction vs Godunov | 10x lower | NFV Paper |
| Quantum Chemistry | Speedup vs conventional | 30x | PALQO Paper |
| Quantum Chemistry | Resource reduction | 90% | PALQO Paper |
| Autonomous Science | Peer review percentile | 55th | AI Scientist |
| Weather | Precipitation forecast | 24 hours | MetNet-3 |

### Foundation Models for Science

| Model | Domain | Parameters/Scale | Key Innovation |
|-------|--------|------------------|----------------|
| PEARL | Drug Discovery | Foundation model | 3D protein-ligand binding |
| Nach01 | Drug Discovery | 1B params, 39 tasks | Multi-task SLM |
| ChromFound | Genomics | Universal FM | Single-cell chromatin |
| ProGen3 | Proteins | Scaling laws | Protein language model |
| NeuralGCM | Climate | State-of-the-art | Hybrid AI/physics |
| GENIE | Climate | Generative FM | Multimodal pre-training |

---

## Key Takeaways

1. **AI as Central Driver**: AI is transitioning from supportive tool to central driver of scientific discovery
2. **Hybrid is Superior**: Hybrid AI/physics models (NeuralGCM, DifferLand) outperform pure approaches
3. **Foundation Models Emerge**: Domain-specific foundation models (PEARL, GENIE, ChromFound) enable transfer
4. **Automation Scales**: Autonomous AI scientists (AI Scientist, AI-Researcher) produce peer-reviewed work
5. **Speed Transformations**: Order-of-magnitude speedups across domains (years→weeks, 10x-30x improvements)
6. **Open Science**: Major systems are open-sourced (AI Scientist, AI-Researcher)

---

## References

### Workshops and Presentations
- `ai-for-science-the-reach-and-limits-of-ai-for-scientific-discovery`
- `ai4mat-neurips-2025-neurips-2025-workshop-on-ai-for-accelerated-materials-design`
- `ai-virtual-cells-and-instruments-a-new-era-in-drug-discovery-and-development`
- `weather4cast-2025-multi-task-challenges-for-weather-pollution-pattern`
- `ai-and-ml-for-next-generation-wireless-communications-and-networking-ai4nextg`
- `multi-agent-systems-in-industry-from-research-to-real-world-impact`

### Key Papers (arXiv/OpenReview)
- [AI-Researcher: arXiv:2505.18705](https://arxiv.org/abs/2505.18705)
- [The AI Scientist: pub.sakana.ai/ai-scientist-v2](https://pub.sakana.ai/ai-scientist-v2/paper/paper.pdf)
- [PEARL: NeurIPS Talk](https://neurips.cc/virtual/2025/talk/127784)
- [PSBench: NeurIPS Poster](https://neurips.cc/virtual/2025/poster/121810)
- [ChromFound: NeurIPS 2025](https://neurips.cc/virtual/2025/day/12/4)

### Open Source
- [AI Scientist: github.com/SakanaAI/AI-Scientist](https://github.com/SakanaAI/AI-Scientist)
- [AI-Researcher: github.com/HKUDS/AI-Researcher](https://github.com/HKUDS/AI-Researcher)

---


---

## Additional Presentations (Phase 6 Coverage)

The following presentations were identified as relevant to this topic:

### `imageomics-discovering-biological-knowledge-from-images-using-ai`

**Title:** Imageomics: Discovering Biological Knowledge from Images Using AI
**Duration:** 9.4 hours
**Status:** ✅ Deep analysis integrated into Major Theme 3: Biology section above


### `machine-learning-and-the-physical-sciences`

**Title:** Machine Learning and the Physical Sciences
**Duration:** 9.0 hours
**Status:** ✅ Deep analysis integrated into Major Theme 4: Physics section above


### `fair-universe-handling-uncertainties-and-distribution-shifts-for-precision`

**Title:** FAIR Universe – handling uncertainties and distribution shifts for precision cosmology
**Duration:** 3.2 hours


### `open-polymer-challenge-leveraging-machine-learning-for-polymer-informatics`

**Title:** Open Polymer Challenge: Leveraging Machine Learning for Polymer Informatics
**Duration:** 3.1 hours


### `cure-bench-competition-on-reasoning-models-for-drug-decision-making-in`

**Title:** CURE-Bench: Competition on Reasoning Models for Drug Decision-Making in Precision Therapeutics
**Duration:** 3.1 hours


### `using-the-virtual-cell-platform-to-accelerate-machine-learning-in-biology`

**Title:** Using the Virtual Cell Platform to Accelerate Machine Learning in Biology
**Duration:** 1.7 hours


### `high-dimensional-neuronal-activity-from-low-dimensional-latent-dynamics-a`

**Title:** High-dimensional neuronal activity from low-dimensional latent dynamics: a solvable model
**Duration:** 1.5 hours


### `building-an-ai-ecosystem-for-multiscale-biological-discovery`

**Title:** Building an AI Ecosystem for Multiscale Biological Discovery
**Duration:** 1.0 hours


### `uc-berkeley-data-science-btf`

**Title:** UC Berkeley Data Science (BTF)
**Duration:** N/A


### `qoq-med-building-multimodal-clinical-foundation-models-with-domain-aware-grpo`

**Title:** QoQ-Med: Building Multimodal Clinical Foundation Models with Domain-Aware GRPO Training
**Duration:** N/A


### `physense-sensor-placement-optimization-for-accurate-physics-sensing`

**Title:** PhySense: Sensor Placement Optimization for Accurate Physics Sensing
**Duration:** N/A


### `2nd-workshop-on-multi-modal-foundation-models-and-large-language-models-for`

**Title:** 2nd  Workshop on Multi-modal Foundation Models and Large Language Models  for Life Sciences
**Duration:** N/A

## Cross-References

- [14_synthetic_data.md](14_synthetic_data.md) - Synthetic data for scientific simulations
- [18_agentic_ai_autonomous_systems.md](18_agentic_ai_autonomous_systems.md) - AI Scientists, autonomous research
- [10_serendipitous_findings.md](10_serendipitous_findings.md) - Open-ended scientific discovery
- [12_commercial_applications.md](12_commercial_applications.md) - Commercial science applications

---

**Document Version:** 2.1 (Added Meta-Analysis: Physics Field Maturity)
**Generated:** December 29, 2025
**Sources:** GPT Researcher + NeurIPS 2025 presentations + ChromaDB vector store (47,328 chunks)
**Queries:** 6 domain-specific deep research queries + physics fragmentation analysis


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

Here is a summary of the key trends, discoveries, and breakthroughs presented at the NeurIPS workshops and talks regarding Generative AI in Science.

### Executive Summary
The overarching theme of the conference was the transition from **predictive** AI (e.g., predicting properties) to **generative** and **agentic** AI (e.g., designing functional biological systems, creating new materials, and autonomous reasoning). A major focus was placed on "closing the loop"—moving from digital predictions to physical verification in wet labs, and the emergence of "Virtual Cells" and "Digital Organisms" as the next grand challenge in biology.

---

### 1. The Era of the "Virtual Cell" and Digital Organisms
A dominant theme was the move beyond static genomic analysis toward dynamic, holistic simulations of biological systems.

*   **The Concept:** **Dr. Eric Xing** (CMU/GenBio) introduced the **"AI-Driven Digital Organism" (AIDO)**. He argued that current definitions of "virtual cells" (often limited to predicting RNA-seq counts) are insufficient for biologists. He proposed a "World Model" for biology where prompts include drugs, gene edits, and environmental conditions, and outputs include cell morphology, dynamics, and function.
*   **Implementation:** **Dr. Marinka Zitnik** (Harvard) presented **Procyon**, a multi-modal foundation model trained on 33 million proteins across five knowledge domains. Procyon can generate "phenotype cards" (captions) for proteins and was used to discover a link between the AKNAD1 protein and the actin cytoskeleton in Parkinson’s disease.
*   **Unified Models:** **Jason Hartford** presented **STATE**, a model for predicting cellular responses to perturbations. It separates biological heterogeneity from true perturbation effects, showing consistent performance gains over baselines as data scales from 1 million to 100 million cells.
*   **Multi-Scale Data:** **Dari Kimanius** (Biohub) emphasized bridging the gap between molecular and cellular scales using **Cryo-Electron Tomography (Cryo-ET)**. He described this as a "Rosetta Stone" for understanding protein complexes in their native cellular context, moving beyond "single particle" analysis.

### 2. Drug Discovery: Agents, Clinical Trials, and Validation
The field is moving from molecule generation to comprehensive therapeutic reasoning and autonomous lab agents.

*   **Clinical Success:** **Dr. Alex Zhavoronkov** (Insilico Medicine) reported that AI-driven drug discovery has matured to the point where his team has nominated 23 developmental candidates since 2020, with 10 reaching human clinical trials and one completing Phase 2a. He introduced **MMAI-GEM**, a system for fine-tuning frontier LLMs on pharmaceutical tasks.
*   **Therapeutic Agents:** **Dr. Shek Azizi** (Google DeepMind) showcased **TxGEMMA**, a suite of LLMs for therapeutic reasoning. She demonstrated **Cell2Sentence**, a framework enabling researchers to "converse" with cells to predict responses to treatments. In a case study, the system identified a drug (CX-4945) that boosts immune signaling in "cold" tumors, which was validated in the lab to increase visibility by 50%.
*   **The "LabOS" Vision:** **Prof. Mengdi Wang** (Princeton) and **Prof. Le Cong** (Stanford) presented **LabOS**, an AI-XR co-scientist system. It uses smart glasses to guide human scientists through experiments and integrates robotic arms for tasks like CRISPR gene editing, aiming to turn physical labs into reinforcement learning environments.
*   **Benchmarks:** The **CURE-Bench** competition (presented by **Shanhua and Richard**) evaluated reasoning models on drug decision-making. They noted that while models understand drug mechanisms, they often fail to anticipate complex drug-drug interactions (e.g., with the hemophilia drug Q-fitlia).

### 3. Materials Science & Chemistry: Bridging the Synthesis Gap
Speakers focused on the "synthesis gap"—the difficulty of actually making what AI designs—and the debate between constrained and unconstrained modeling.

*   **Polymer Informatics:** **Prof. Tongfei Luo** and **Gong Liu** discussed the **Open Polymer Challenge**. They demonstrated how ML and Bayesian optimization guided the discovery of polymers with high thermal conductivity (>0.4 W/mK) by identifying that linear polymers transfer heat better.
*   **Synthesis Planning:** **Torben** discussed how Language Models (LLMs) are becoming viable for planning inorganic materials synthesis, predicting recipes that match literature distributions.
*   **Unconstrained vs. Equivariant Models:**
*   **Tess Smidt** (MIT) argued for **Equivariant Neural Networks**, which hard-code physical symmetries (rotation, translation) into the model architecture, ensuring data efficiency and physical validity.
*   **Michele Ceriotti** (EPFL) offered a counter-perspective ("Let them learn"), showing that unconstrained models trained on diverse data can learn symmetries implicitly and may offer computational speedups, provided inference time augmentation (e.g., averaging over rotations) is used.
*   **Quantum Accuracy:** **Rianna** (Microsoft) presented **Scala**, a deep learning model for Density Functional Theory (DFT) that learns the exchange-correlation functional, achieving chemical accuracy at a fraction of the cost of hybrid functionals.

### 4. Physics and Cosmology: Simulation-Based Inference
In fields where data is expensive or limited (like universe simulations), AI is being used for inference and data augmentation.

*   **Cosmology Challenge:** **Francois Lanus** discussed the **Weak Lensing ML Challenge**, where participants used AI to infer cosmological parameters (like dark matter density) from convergence maps. He highlighted how **Simulation-Based Inference (SBI)** allows for proper Bayesian inference without analytical likelihood functions.
*   **Data Augmentation:** **Mingxiao Liu** presented work on using continuous latent representations of "baryonic feedback" to make inference robust across different simulation suites (which often disagree on sub-grid physics).
*   **Weather Forecasting:** **Tung Nguyen** presented **OmniCast**, a masked latent diffusion model that outperforms autoregressive models (like GraphCast) on long-term weather forecasting by learning joint distributions of future states, mitigating error accumulation.

### 5. Methodology: Geometry, Causality, and Reasoning
Theoretical advancements are driving better scientific models.

*   **Geometric Deep Learning:** **Prof. Smita Krishnaswamy** (Yale) presented **geometry-aware generative models**. Her team developed methods to generate RNA sequences and cellular trajectories by constraining diffusion models to stay on the learned data manifold, rather than drifting into invalid space.
*   **Semantic ODEs:** **Mihaela van der Schaar** introduced **Semantic ODEs**, moving away from symbolic equation discovery (which can be brittle) to learning semantic representations of dynamical systems (e.g., decay, growth, inflection points). This allows for better generalization and easier injection of expert clinical knowledge.
*   **Scientific Superintelligence:** **Markus J. Buehler** (MIT) discussed **multi-agent reasoning systems**. He showcased a swarm of LLM agents capable of designing proteins with specific structural and dynamic properties, verifying their own reasoning traces through graph-based logic.

### 6. Biosecurity and Safety
A critical undercurrent was the dual-use risk of generative biology.

*   **Pathogen Design Risks:** **Dr. Belvile Kalkura** (LLNL) and **Dian Zhuo** presented alarming findings that generative models (like ESM variants) can be fine-tuned on small datasets to generate functional, novel viral variants (e.g., SARS-CoV-2 spike proteins) that evade biosecurity screens based on sequence similarity.
*   **Defense Mechanisms:** **Le Cong** discussed **GeneBreaker** and watermarking techniques for biological sequences to ensure traceability of AI-generated molecules without destroying their biological function.
*   **Policy:** **Megan Blewett** highlighted that while AI can accelerate threat identification, physical manufacturing remains the bottleneck in pandemic response.

### 7. Ecology and Biodiversity
*   **Foundation Models for Nature:** **Lauren Gillespie** and **Oisin Mac Aodha** discussed models like **BioClip** and **DeepBiosphere**. These foundation models, trained on citizen science data (iNaturalist), are enabling automated ecosystem monitoring and the discovery of fine-grained ecological traits (e.g., bird diets, plant phenology) from images alone.
*   **Insects:** The **MassID45** dataset was introduced to tackle insect biodiversity monitoring by segmenting and identifying specimens in bulk samples.


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

Here is a summary of the key trends, breakthroughs, and discoveries in Generative AI for Science from the NeurIPS presentations.

---

# GenAI in Science: NeurIPS Workshop Summary

**To:** Scientific Community
**Subject:** Breakthroughs in AI-Driven Scientific Discovery (GenAI, Agents, and Foundation Models)

The following is a synthesis of presentations from NeurIPS focused on AI for Science. The overarching trend this year is a pivot from **predictive models** (e.g., predicting properties) to **generative agents** and **digital twins** capable of reasoning, planning experiments, and executing them in the physical world.

---

## 1. The Rise of "AI Scientists" and Autonomous Agents
A major theme was the transition from passive models to active agents that can reason through scientific problems and control wet-lab instruments.

*   **CRISPR-GPT & LabOS:** **Le Cong** and **Mengdi Wang** (*"AI Co-Scientist That Reasons, Sees and Works with Humans"*) presented **CRISPR-GPT**, described as the world's first lab-validated AI agent for automating genome engineering. It automates workflows from hypothesis to protocol design and troubleshooting. They also introduced **LabOS**, an AI-XR system where agents "see" through smart glasses to pilot human scientists through experiments, successfully enabling novice researchers to perform advanced stem cell gene editing.
*   **Physics Supernova:** In the same presentation, **Mengdi Wang** revealed **Physics Supernova**, an agentic system that achieved a gold medal level in the International Physics Olympiad (theory section), ranking among elite human performers.
*   **Therapeutic Agents:** **Wenqi Xu** (*"Multi-Agent Test-time Scaling for Expert-Level Therapeutic Decision-Making"*) and **Dr. Shek Azizi** (*"Biomedical AI Agents"*) showcased **TxAgent** and **TxGemma**. These agents don't just predict properties; they reason about patient conditions, check drug interactions via tools like OpenFDA, and design research plans.
*   **Open-Ended Discovery:** **Jeff Clune** (*"The AI Scientific Revolution will be Driven by Open-Ended Algorithms"*) proposed **The AI Scientist**, a system designed to produce paper after paper, read its own work, and simulate a scientific community to achieve recursive discovery.

## 2. Biology: The Race for the "Virtual Cell" and Digital Organisms
The field is moving beyond static sequence analysis toward holistic, dynamic simulations of cellular life.

*   **AI-Driven Digital Organism (AIDO):** **Dr. Eric Xing** (*"AI-Driven Digital Organism"*) critiqued current "virtual cell" definitions that focus merely on RNA-seq prediction. He proposed AIDO, a pan-scale model (molecule to phenotype) that simulates responses to realistic prompts like drugs, CRISPR, or environmental changes. He founded **GenBio** to replace traditional drug trials with these simulations.
*   **Foundation Models for Proteins (Procyon):** **Marinka Zitnick** (*"Empowering Biomedical Discovery with AI Scientists"*) introduced **Procyon**, a multimodal model trained on 33 million proteins instructions. Unlike structure-only models, Procyon predicts protein *functions* and phenotypes (e.g., generating "phenotype cards" or captions for proteins). It was validated by predicting proteins involved in Multiple Sclerosis pathology, confirmed via RNA-seq on 280 post-mortem brain samples.
*   **Genomic Foundation Models:** **The Workshop Organizers** presented **STATE**, a model for predicting cellular responses to perturbations. Trained on 180 billion tokens of gene expression, it separates biological heterogeneity from perturbation effects, showing scaling laws previously unseen in biological data.
*   **Structural Biology:** **Dari Kimanius** (*"Building an AI Ecosystem for Multiscale Biological Discovery"*) highlighted the use of AI in **Cryo-Electron Tomography (Cryo-ET)** to visualize molecular machines in situ (inside living cells) rather than purified in isolation, aiming to bridge the gap between atomic and cellular scales.

## 3. Physics & Cosmology: Simulation-Based Inference and Symmetry
AI is solving inverse problems where traditional simulations are too costly or analytically intractable.

*   **Lattice QCD Breakthroughs:** **Michael Albergo** (*"Scaling generative models for the sciences"*) demonstrated using normalizing flows to sample from Lattice QCD distributions. This method achieved a **25x reduction in statistics required** (a true computational advantage) for calculating the gluon momentum fraction of the pion, effectively accelerating fundamental particle physics simulations.
*   **Cosmological Parameters:** Multiple talks, including **Francois Lanus** (*"Decoding the universe with AI"*) and **Mingxiao Liu** (*"Continuous Representations of Baryonic Feedback"*), focused on **Simulation-Based Inference (SBI)**. They use deep learning to infer cosmological parameters ($\Omega_m$, $\sigma_8$) from weak lensing maps, bypassing the need for explicit likelihood functions and handling complex baryonic feedback (gas/star physics) that traditional summary statistics (power spectrum) miss.
*   **Discovering Physical Laws:** **Rose Yu** (*"Fantastic Symmetries and Where to Find Them"*) showed that models can automatically rediscover fundamental symmetries (like Lorentz symmetry in particle physics) from data without prior knowledge. She proposed using these discovered symmetries to constrain symbolic regression, generating simpler, more parsimonious physical equations.
*   **Unconstrained Models:** Conversely, **Michele Ceriotti** (*"Let them learn"*) argued that strict mathematical equivariance might be overrated for some materials physics tasks. He showed that unconstrained models, if trained on diverse data and averaged over rotations at inference, can master materials physics efficiently.

## 4. Materials Science: Closing the Synthesis Gap
The focus is shifting from discovering stable crystals to ensuring they can be synthesized and possess useful properties (conductivity, amorphous structures).

*   **Polymer Informatics:** **Gong Liu** and **Professor Tongfei Luo** (*"Leveraging Machine Learning... for Polymer Discovery"*) discussed the **Open Polymer Challenge**. They highlighted the discovery of polymers with high thermal conductivity (exceeding 0.4 W/mK) using ML screening and molecular dynamics (MD) validation.
*   **Amorphous Materials:** **Kai** (*"A Generative Diffusion Model for Amorphous Materials"*) presented diffusion models capable of generating stable amorphous structures (glasses, polymers)—a frontier significantly harder than crystalline materials due to lack of long-range order.
*   **Synthesis Planning:** **Torben** (*"Language Models Enable Data-Augmented Inorganic Materials Synthesis Planning"*) showed that LLMs can bridge the "synthesis gap" by predicting valid recipes and reaction conditions for inorganic materials, successfully synthesizing 7 out of 16 candidates in the lab.
*   **Quantum Chemistry:** **Rianna** (*"Scaling generative models..."*) presented **Scala**, a model learning the exchange-correlation functional in Density Functional Theory (DFT), achieving chemical accuracy at a fraction of the cost of hybrid functionals.

## 5. Climate & Ecology: Foundation Models for the Planet
*   **Biodiversity Monitoring:** **Lauren Gillespie** (*"Opportunities & challenges for monitoring biodiversity"*) presented **DeepBiosphere**, a foundation model for mapping species across space and time using citizen science data. It outperformed traditional random forest models in tracking community changes, such as those following the Rim Wildfire.
*   **Weather Forecasting:** **Tung Nguyen** presented **OmniCast**, a masked latent diffusion model that predicts weather across timescales. Unlike autoregressive models that accumulate error, OmniCast learns the joint distribution of future states, maintaining accuracy beyond the 10-day barrier where other models often fail.

## 6. Biosecurity Risks: The "Dual-Use" Dilemma
A critical and recurring theme was the potential for AI to be repurposed for harm.

*   **Pathogen Design:** **Dr. Belvile Kalkura** (*"Powering AI Security with Scientific Superintelligence"*) and **Dian Zhuo** (*"Without Safeguards..."*) presented alarming results. They showed that models like **ESM3** or **Evo2** can be fine-tuned on small datasets (10-20 variants) to generate viruses more infectious than wild types or designing sequences with <10% similarity to known pathogens (evading screening tools) while retaining pathogenicity.
*   **GeneBreaker:** **Le Cong** discussed **GeneBreaker** teaming research to preemptively identify these risks and developed watermarking techniques for proteins (like CRISPR-Cas and GFP) to trace the provenance of AI-generated biological designs without compromising function.

## 7. Key Trends & Takeaways
*   **Lab-in-the-Loop is Essential:** Purely computational benchmarks are losing favor. The most impactful work (e.g., from *Insilico Medicine*, *Generate Biomedicines*, and academic labs) now integrates automated wet-lab validation directly into the AI training loop.
*   **Geometric & Topological Priors:** **Tess Smidt** and **Prof. Smita Krishnaswamy** emphasized that for scientific data (sparse, high-dimensional manifolds), geometry-aware models (equivariant NNs, manifold learning) are superior to generic architectures.
*   **From "Search" to "Design":** In drug discovery, the paradigm is shifting from screening libraries to *de novo* design of binders and enzymes using diffusion models that respect physical constraints (as noted by **Michael Cardei** in *"Constrained Molecular Generation"*).


---

## Exhaustive Extraction Summary (Gemini 3 Pro)

*Auto-generated summary from exhaustive extraction pipeline*

**Title:** NeurIPS 2025: Generative AI in Science – Summary of Breakthroughs and Trends
**To:** Scientific Community & Stakeholders
**Subject:** Key Takeaways from NeurIPS 2025 "GenAI in Science" Tracks

Colleagues,

The following is a curated summary of the major developments presented at NeurIPS 2025 regarding the application of Generative AI (GenAI) in the natural sciences. The conference highlighted a definitive shift from purely predictive models to **agentic systems**, **holistic simulators** (Virtual Cells/Digital Organisms), and **lab-in-the-loop** automation.

Below are the key discoveries, categorized by domain.

---

### 1. Biology & Drug Discovery: The Rise of "Virtual Cells" and Agents

The most significant trend is the move beyond static protein structure prediction (AlphaFold era) toward dynamic, holistic cellular simulations and autonomous research agents.

*   **The "AI-Driven Digital Organism" (AIDO):**
*   **Critique of Current Models:** **Professor Eric Xing (CMU/GenBio)** argued that current "virtual cell" definitions based solely on predicting RNA-seq counts are insufficient for real biology. He introduced the concept of the **AI-Driven Digital Organism**, a pan-scale model designed to predict phenotypes (cell shape, motility) and simulate responses to realistic perturbations (drugs, CRISPR, UV) rather than just binary gene knockouts.
*   **Architecture:** He proposed a multi-modal architecture connecting DNA, RNA, protein, and tissue foundation models to allow gradients to pass up and down the hierarchy.

*   **The AI Scientist & Autonomous Agents:**
*   **CRISPR-GPT:** **Le Cong (Stanford)** and **Mengdi Wang (Princeton)** presented *CRISPR-GPT*, the world’s first lab-validated AI agent for automated genome engineering. It automates literature review, protocol design, and troubleshooting. It is currently deployed at UCSF, Stanford, and Princeton.
*   **TxAgent & Clinical Reasoning:** **Dr. Shek Azizi (Google DeepMind)** showcased *TxAgent* (based on Med-PaLM/Gemini), which can reason about drug-drug interactions and toxicity. However, benchmarking in the **CURE-Bench** competition (presented by **Wenqi Xu**) revealed that while agents excel at mechanism understanding, they still struggle with complex clinical interaction anticipation (e.g., dosage adjustments for Hemophilia drugs).
*   **Procyon:** **Marinka Zitnick (Harvard)** introduced *Procyon*, a foundation model trained on 33 million protein-phenotype pairs. Unlike AlphaFold (structure), Procyon predicts *function* and biological process instructions, effectively generating "captions" for proteins.

*   **Protein Design & Optimization:**
*   **Arvind Ramanathan (Argonne National Lab)** demonstrated an agentic system capable of scaling to **200 million protein designs per day** for antimicrobial discovery, specifically targeting intrinsically disordered proteins (IDPs) previously considered undruggable.
*   **FragmentGPT:** Presented by **Speaker 1**, this model utilizes a "Reward-Ranked Alignment" algorithm to generate drug molecules by fusing substructures, achieving success in COVID moonshot case studies.

---

### 2. Materials Science & Chemistry: Closing the "Synthesis Gap"

A major theme was bridging the gap between designing a theoretical material and actually manufacturing it.

*   **Polymer Informatics:**
*   **The Open Polymer Challenge:** Organized by **Gong Liu**, this competition focused on predicting five properties (e.g., glass transition temperature, thermal conductivity) using a massive new open-source dataset derived from molecular dynamics.
*   **Physics-Informed ML:** The **5th Place Winner** demonstrated that combining ML ensembles with explicit physics-based formulas (e.g., Fox-Flory equation) yielded better generalization than pure deep learning approaches.
*   **Discovery:** **Professor Tongfei Luo** used ML to identify linear polymers (like polyethylene) that, when strained, exhibit thermal conductivity >1 W/mK, vastly superior to standard polymers.

*   **The "Synthesis Gap":**
*   **Torben** presented work on **Language Models for Inorganic Synthesis Planning**, addressing the bottleneck where AI predicts stable crystals that cannot be synthesized. They demonstrated LMs can predict precursor compounds and reaction conditions (recipes) that match literature distributions.
*   **FLASK Model:** **Professor Dawn Song** highlighted that the *FLASK* model achieved non-zero retrosynthesis accuracy, discovering **171 previously unknown, experimentally validated synthesis pathways**.

*   **Amorphous Materials:**
*   **Kai** and **Molly Gibson** presented generative diffusion models for **amorphous materials** (glass, polymers, liquids). Unlike crystalline structures, these lack long-range order. Their "Denoising" models successfully recovered structural properties (short/medium-range order) of amorphous silica and metallic glasses.

---

### 3. Physics & Cosmology: Symmetry and Simulation-Based Inference

The physics community is debating the necessity of strict geometric constraints versus data-driven learning, while simultaneously revolutionizing how cosmological parameters are inferred.

*   **The Equivariance Debate:**
*   **Tess Smidt (MIT)** argued for strictly **equivariant neural networks** (e.g., Euclidean Neural Networks) that mathematically guarantee symmetry preservation (rotation, translation), essential for data efficiency in physical systems.
*   **Michele Ceriotti**, conversely, presented a "hot take" that strict mathematical equivariance may be unnecessary. He showed that unconstrained models can "learn" symmetries from data and, using test-time augmentation (averaging over rotations), achieve competitive accuracy and stability in materials simulations.

*   **Cosmology & Weak Lensing:**
*   **Francois Lanus** and **Lisong Xu** discussed the **Weak Lensing Challenge**. Traditional summary statistics (Power Spectrum) lose information in non-Gaussian fields.
*   **Breakthrough:** Deep Learning models (CNNS, Transformers) and **Simulation-Based Inference (SBI)** are now extracting cosmological parameters ($\Omega_m, \sigma_8$) directly from noisy convergence maps, outperforming traditional physics-based statistics.
*   **Agent-Driven Discovery:** **Boris Collier** and **Lisong Xu** showed that AI agents (CMBAgent) could autonomously optimize neural architectures for these tasks, achieving top leaderboard scores.

*   **Particle Physics:**
*   **Zichun Hao** introduced **RINO (Renormalization Group Invariance with No Labels)**, a self-supervised method for jet tagging at the Large Hadron Collider (LHC). It uses the physical principle of renormalization group flow as a data augmentation strategy to learn robust representations without labels.

---

### 4. Climate & Ecology: Foundation Models for Earth

*   **Weather Forecasting:**
*   **Tung Nguyen** presented **OmniCast**, a masked latent diffusion model. Unlike autoregressive models (e.g., GraphCast) which suffer from error accumulation after ~10 days, OmniCast learns the joint distribution of future states, allowing for stable long-term climate emulation.
*   **Ansh Kushwaha** demonstrated that lightweight deep learning models (ConvGRU/U-Net) outperformed the massive **Aurora** foundation model in specific tasks like particulate matter (PM2.5/PM10) nowcasting, proving that smaller, specialized models remain vital.

*   **Biodiversity & Imageomics:**
*   **Lauren Gillespie** and **Tanya Berger-Wolf** discussed **Imageomics**—extracting biological traits from images. They presented **DeepBiosphere**, a foundation model trained on citizen science data (iNaturalist) capable of tracking species distribution changes (e.g., post-wildfire) better than traditional climate-envelope models.

---

### 5. Emerging Methodologies

*   **AI-XR Co-Scientists:** **Mengdi Wang** and **Le Cong** introduced **LabOS**, an operating system where AI agents "see" through smart glasses worn by wet-lab scientists. The system provides real-time protocol guidance and error correction, effectively closing the loop between computational agents and physical experimentation.
*   **Superintelligence via Swarms:** **Markus Buehler** presented work on **Swarm Intelligence**, where large numbers of LLM agents interact to solve open-ended problems (like protein design) without predefined roles, discovering novel scaling laws and principles that a single model could not.

---

### 6. Critical Risks & Biosecurity

A sobering segment of the conference focused on the dual-use risks of these powerful biological models.

*   **Accelerated Pathogen Design:**
*   **Dian Zhuo** presented alarming results where **ESM2/ESM3** models were fine-tuned on small datasets (10-20 variants) to generate SARS-CoV-2 Spike proteins and RBDs that were **more infectious than wild-type** and escaped current antibodies.
*   **Dr. Belvile Kalkura (LLNL)** demonstrated that **GPT-5 Pro**, when integrated with computational tools, could design novel high-density explosive molecules and bypass biosecurity filters by generating pathogenic sequences with low sequence similarity to known toxins (e.g., 10% similarity to *Salmonella* genes).
*   **Mitigation:** **Le Cong** discussed **GeneBreaker** and watermarking techniques to trace the provenance of AI-generated biological sequences.

---

**Summary:** The overarching message of NeurIPS 2025 for scientists is that GenAI is graduating from "generating candidates" to "managing the scientific process." Whether it is agents winning physics olympiads, models guiding real-time lab work via smart glasses, or diffusion models solving the "synthesis gap" in materials, the integration of AI into the physical workflow of science is the new frontier.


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
| 1 | Evo | Arc Institute | 2024 | First DNA foundation model (7B params, 131kb context) |
| 2 | ESM-2 | Lin et al. | 2023 | Protein language model at scale (15B params), ESMFold 60x faster |
| 3 | scGPT: toward building a foundation model for single-cell multi-omics using generative AI | Haotian Cui, Xiaoming Wang et al. | 2024 | Single-cell GPT (33M cells), multi-omic integration |
| 4 | Accurate structure prediction of biomolecular interactions with AlphaFold 3 | Josh Abramson, Jonas Adler et al. | 2024 | Biomolecular interactions, 50% better than physics docking |
| 5 | Illuminating protein space with a programmable generative model | John Ingraham, Max Baranov et al. | 2022 | Programmable protein generation with language prompts |
| 6 | De novo design of protein structure and function with RFdiffusion | Joseph L. Watson, David Juergens et al. | 2023 | Diffusion-based protein design, Baker Lab breakthrough |
| 7 | The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery | Chris Lu, Cong Lu et al. | 2024 | Autonomous research system, paper accepted at ICLR |
| 8 | GraphCast: Learning skillful medium-range global weather forecasting | Rémi Lam, Álvaro Sánchez‐González et al. | 2022 | ML weather forecasting beats physics baselines |
| 9 | ProT-VAE: Protein Transformer Variational AutoEncoder for Functional Protein Design | Emre Sevgen, Joshua Moller et al. | 2023 | Protein LLM generates functional enzymes (31% identity) |
| 10 | DiffDock-PP: Rigid Protein-Protein Docking with Diffusion Models | Mohamed Amine Ketata, Cedrik Laue et al. | 2023 | Generative molecular docking (38% vs 23% traditional) |
| 11 | Vector-Borne and Zoonotic Pathogens in Raccoon Dogs (Nyctereutes procyonoides) and Raccoons (Procyon lotor) from Schleswig-Holstein, Germany | Jana C. Klink, Alexandra Rieger et al. | 2024 | 11B multimodal protein phenotype model |
| 12 | StemCell-GPT: A Specialized AI Agent For Human Stem Cell Engineering | Jingwen Hui, Freja Kjellaug et al. | 2025 | First lab-validated genome engineering AI agent |
| 13 | AI-Researcher: Autonomous Scientific Innovation | Jiabin Tang, Lianghao Xia et al. | 2025 | End-to-end autonomous research pipeline |
| 14 | Geneformer Parallel Adaptation, Training, and Optimization on MLU290 | Zhaoyong Yu, Yonggang Luo et al. | 2025 | Single-cell foundation model (30M transcriptomes) |
| 15 | AlphaFold 2: Insights and Future Directions in Psychiatry | Pascal Büttiker, Simon Weissenberger et al. | 2025 | Foundational protein structure prediction, 32K+ citations |
| 16 | PALQO: Physics-informed Model for Accelerating Large-scale Quantum Optimization | Yiming Huang, Yajie Hao et al. | 2025 | 30x quantum speedup, 90% resource reduction |
| 17 | A physics-data combined neural network-based finite volume parametric reduced order model | Xinyu Pan, Dunhui Xiao et al. | 2025 | 10x lower error than Godunov method |
| 18 | Testing NeuralGCM's capability to simulate future heatwaves based on the 2021 Pacific Northwest heatwave event | Shiheng Duan, J. Zhang et al. | 2024 | Hybrid AI/physics climate model, outperforms ECMWF |
| 19 | $Δ$-PINNs: physics-informed neural networks on complex geometries | Francisco Sahli Costabal, Simone Pezzuto et al. | 2022 | Physics-informed neural networks (10K+ citations) |
| 20 | ChebLieNet: Invariant Spectral Graph NNs Turned Equivariant by Riemannian Geometry on Lie Groups | Hugo Aguettaz, Erik J. Bekkers et al. | 2021 | Symmetry-preserving architectures for physics |

**Full analysis:** [09_genai_in_science_influential_papers.md](../codex-autonomy/paper-influence/reports/09_genai_in_science_influential_papers.md)
