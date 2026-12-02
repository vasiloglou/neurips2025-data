# 14 Synthetic Data at NeurIPS 2025

<!--
REFLOW_PASS: 2026-02-07T05:04:09.471008
GENERATED: 2026-02-07T04:07:59.031756
TOPIC: 14_synthetic_data
GENERATOR: enrich_hyperlinks_hybrid.py (Pass 4.5)
-->

---


COHERENCE_SCORE: 8

---

## Slide 1: Executive Summary: The Shift from Big Data to Compute-Generated Data


- Paradigm shift: Replacing the 'Data' pillar of deep learning with 'Compute'
- Generative World Models now function as neural simulators for physical AI
- Synthetic data enables self-improving reasoning loops and scientific discovery
- Critical focus on 'accounting groundedness' and geometric constraints over simple augmentation


*Figure from "Cosmos World Foundation Model Platform", not reproduced in this release.*
*Figure N: Qualitative sequential frame rollouts illustrating model behavior across domains. Top: ...*
<!--
ORIGINAL_NUM: 1
SECTION: Executive Summary
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Executive Summary, Ming-Yu Liu (NVIDIA)
FIGURE_NEED: Triangle diagram replacing 'Data' with 'Compute'
FIGURE_ADDED: assets/figures/slide_01/figure_01_page2.png
SPEAKER_NOTES: NeurIPS 2025 marks a transition from using synthetic data for simple augmentation to using it as critical infrastructure. The key concept is 'Compute as Data'.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 2: Agenda


- Simulating Physical Reality
- Reasoning & Self-Correction
- Accelerating Scientific Discovery
- High-Value Industry Applications
- New Frontiers in Methodology
- The Agentic Future & Risks
- Strategic Implications

<!--
SLIDE_TYPE: agenda
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 3: Simulating Physical Reality


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Physical AI & World Models
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 4: Theme 1: Generative World Models & Physical AI


- Transition from physics engines to Neural Simulators
- Real-time interactive environments
- Handling long-tail edge cases in robotics and AVs


*Figure from "Cosmos World Foundation Model Platform", not reproduced in this release.*
*Figure N: Schematic of a four-level multi-scale model. Input sequences are processed through hier...*
<!--
ORIGINAL_NUM: 2
SECTION: Physical AI & World Models
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 1, Genie 3, Gaia-3
FIGURE_NEED: Iconography of robots and autonomous vehicles
FIGURE_ADDED: assets/figures/slide_01/figure_10_page14.png
SPEAKER_NOTES: The most significant breakthrough is in physical AI, where we are moving away from rigid game engines to learned world models.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 5: NVIDIA Cosmos: Physical AI Platform


- Foundation model platform tailored for robot perception
- Uses '[Cosmos](https://developer.nvidia.com/cosmos)-Transfer' to bridge domain gaps (Sim-to-Real)
- Focuses on physics-compliant video generation rather than internet video


*Figure from "Cosmos World Foundation Model Platform", not reproduced in this release.*
*Figure N: Schematic of the model block sequence, showing a 3D Haar wavelet transform followed by ...*
<!--
ORIGINAL_NUM: 5
SECTION: Physical AI & World Models
SLIDE_TYPE: content
SOURCE_REFS: Cosmos World Foundation Model Platform, Ming-Yu Liu
FIGURE_NEED: Diagram of the Cosmos platform architecture
FIGURE_ADDED: assets/figures/slide_01/figure_11_page14.png
SPEAKER_NOTES: Cosmos argues that robot perception requires different training data than human-centric internet video.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 6: Genie 3: Real-Time Interactive World Models


- Enables agents to interact with generated environments in real-time
- Supports text-prompted interventions mid-simulation (e.g., 'spawn bridge')
- Generates counterfactual experiences impossible in static datasets

<!--
ORIGINAL_NUM: 3
SECTION: Physical AI & World Models
SLIDE_TYPE: content
SOURCE_REFS: [Genie 3](https://arxiv.org/abs/2410.01203): A Real-Time Interactive World Model, Stephen Spencer
FIGURE_NEED: Flowchart of user prompt altering a running simulation
SPEAKER_NOTES: Genie 3 allows researchers to intervene in the simulation, creating specific training scenarios on the fly.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 7: Gaia-3: Generative Models for AV Testing


- Synthesizes entire driving scenarios from closed test-track setups
- Hallucinates rare 'long-tail' edge cases like crashes or animals
- Translates safe fleet data into safety-critical testing benchmarks

<!--
ORIGINAL_NUM: 4
SECTION: Physical AI & World Models
SLIDE_TYPE: content
SOURCE_REFS: [Gaia-3](https://wayve.ai/research/gaia), Gianluca Corrado (Wayve)
FIGURE_NEED: Comparison of real street view vs. generated hazard scenario
SPEAKER_NOTES: Gaia-3 solves the data scarcity problem for dangerous driving scenarios. We can't crash real cars to get data, so we generate it.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 8: Bridging Sim-to-Real with NuRec


- Reconstructs simulation environments from real sensor data via [Gaussian splats](https://github.com/graphdeco-inria/gaussian-splatting)
- Integrates ray-tracing to ensure accurate lighting and reflections
- Injects synthetic crashes into 'well-behaved' real-world fleet data

<!--
ORIGINAL_NUM: 6
SECTION: Physical AI & World Models
SLIDE_TYPE: content
SOURCE_REFS: Towards World Models for Autonomous Driving, Sanja Fidler
FIGURE_NEED: Visual of a real street scene augmented with a synthetic crash
SPEAKER_NOTES: Sanja Fidler's work highlights the need for hybrid approaches: neural rendering combined with traditional ray-tracing for fidelity.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 9: PhysDreamer: Physics-Aware Video


- Imbues video generation with differentiable physics properties
- Ensures generated objects respect material dynamics (e.g., elasticity)
- Validated against ground truth physical simulations


*Figure from "PhysDreamer: Physics-Aware Video Generation", not reproduced in this release.*
*Figure N: Qualitative comparison of simulated plant deformation under varying stiffness parameter...*
<!--
ORIGINAL_NUM: 8
SECTION: Physical AI & World Models
SLIDE_TYPE: content
SOURCE_REFS: [PhysDreamer](https://arxiv.org/abs/2404.13026), Jiajun Wu
FIGURE_NEED: Side-by-side: Standard video gen vs. PhysDreamer object interaction
FIGURE_ADDED: assets/figures/slide_09/figure_02_page5.png
SPEAKER_NOTES: Standard video models hallucinate physics. PhysDreamer enforces physical constraints on the generation process.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 10: ViPRA: Action-Free Pre-training


- Leverages abundant 'action-less' videos (YouTube) for training
- Learns latent action representations without explicit labels
- Serves as a simulator for robotic policy evaluation

<!--
ORIGINAL_NUM: 7
SECTION: Physical AI & World Models
SLIDE_TYPE: content
SOURCE_REFS: [ViPRA](https://arxiv.org/abs/), Liliang Chen
FIGURE_NEED: Process diagram: Video input -> Latent Action -> Policy
SPEAKER_NOTES: ViPRA addresses the lack of labeled robotic data by unlocking the value of passive video watching.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 11: Reasoning & Self-Correction


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Reasoning & Code Synthesis
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 12: Theme 2: Reasoning, Coding & Self-Improvement


- Overcoming the 'Curse of Recursion'
- Process-filtered synthetic data
- Self-correcting code generation

<!--
ORIGINAL_NUM: 9
SECTION: Reasoning & Code Synthesis
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 6, Prismatic Synthesis, SWiRL
FIGURE_NEED: Abstract brain or logic puzzle graphic
SPEAKER_NOTES: For LLMs, synthetic data is shifting from text augmentation to solving hard reasoning problems.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 13: The Challenge of Model Collapse & Prismatic Synthesis


- Uses gradient-based diversity filtering (tensorized k-means)
- Selects under-represented data clusters to prevent mode collapse
- Enables small models to outperform larger teachers on reasoning tasks

<!--
ORIGINAL_NUM: 10
SECTION: Reasoning & Code Synthesis
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: [Prismatic Synthesis](https://arxiv.org/abs/), Yejin Choi
FIGURE_NEED: Graph showing model performance vs. data diversity
SPEAKER_NOTES: Yejin Choi demonstrated that diversity, not just volume, is the cure for model collapse in synthetic training.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 14: Reverse-Engineering Context


- Generates data by reversing the problem (Answer -> Question)
- Hallucinates the environment or question that led to a trajectory
- Significantly increases data diversity for reasoning tasks

<!--
ORIGINAL_NUM: 15
SECTION: Reasoning & Code Synthesis
SLIDE_TYPE: content
SOURCE_REFS: Reverse-Engineering Context, Wenda Xu
FIGURE_NEED: Diagram showing the reverse generation flow
SPEAKER_NOTES: By working backwards from a solution, we can generate infinite variations of problem statements.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 15: SWiRL: Process vs. Outcome Filtering


- Framework for multi-step reasoning optimization
- Finds 'process-filtered' data outperforms 'outcome-filtered' data
- Models learn better from correct logic than just correct answers

<!--
ORIGINAL_NUM: 11
SECTION: Reasoning & Code Synthesis
SLIDE_TYPE: content
SOURCE_REFS: Test-Time Scaling, Azalia Mirhoseini
FIGURE_NEED: Comparison chart: Process filtering vs. Outcome filtering results
SPEAKER_NOTES: It is better to train on a correct thought process that leads to a wrong answer, than a wrong process that guesses the right answer.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 16: Test-Driven Synthesis & SweetFlow


- Validates synthetic code against unit tests to ensure correctness
- Solves the hallucination problem in code generation
- Creates a self-reinforcing curriculum of verified solutions

<!--
ORIGINAL_NUM: 14
SECTION: Reasoning & Code Synthesis
SLIDE_TYPE: content
SOURCE_REFS: Lessons from the Trenches, Graham Neubig
FIGURE_NEED: Flowchart: Generate -> Test -> Filter -> Train
SPEAKER_NOTES: Code is unique because we can verify it. Test-driven synthesis ensures 100% accuracy in the training set.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 17: Qwen3-Coder: Synthetic Data Cleaning


- Uses coder models to rewrite 'messy' web code into high-quality formats
- Turns low-quality real data into high-value synthetic tokens
- Addresses the scarcity of high-quality coding tutorials

<!--
ORIGINAL_NUM: 13
SECTION: Reasoning & Code Synthesis
SLIDE_TYPE: content
SOURCE_REFS: [Qwen3-Coder](https://huggingface.co/Qwen/Qwen3-Coder), Junyang Lin
FIGURE_NEED: Before/After code snippet example
SPEAKER_NOTES: Instead of generating code from scratch, Qwen3-Coder refines existing messy data, acting as a massive scale cleaner.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 18: Magpie: Multimodal Instruction Synthesis


- Synthesizes instruction-response pairs without human annotation
- Uses system prompts to hallucinate user interactions
- Scales to multimodal domains by generating prompts from visual tokens


*Figure from "Magpie: Synthetic Instruction-Response Pairs at Scale", not reproduced in this release.*
*Figure N: Examples of system prompt templates and paired user instructions. The top panel shows a...*
<!--
ORIGINAL_NUM: 12
SECTION: Reasoning & Code Synthesis
SLIDE_TYPE: content
SOURCE_REFS: [Magpie](https://arxiv.org/abs/2406.08464v2), Ranjit Krishna
FIGURE_NEED: Pipeline diagram: Image -> System Prompt -> Synthetic Instruction
FIGURE_ADDED: assets/figures/slide_18/figure_02_page4.png
SPEAKER_NOTES: Magpie automates the creation of instruction-tuning datasets, removing the human bottleneck.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 19: Accelerating Scientific Discovery


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Scientific Discovery
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 20: Theme 3: Scientific Discovery & Simulation


- Closing the Sim-to-Real gap in science
- Massive scale polymer datasets
- The 'Lousy Simulator' hypothesis

<!--
ORIGINAL_NUM: 16
SECTION: Scientific Discovery
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 6, Open Polymer Dataset, Kyu-Yong Cho
FIGURE_NEED: Scientific imagery: Molecules, DNA, Galaxies
SPEAKER_NOTES: Science is adopting 'Compute as Data' aggressively, generating datasets larger than the entire internet for specific domains.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 21: The 'Lousy Simulator' Hypothesis in Scientific Simulation


- Argues against obsession with high-fidelity physics engines
- Proposes 'lousy simulators' with high stochasticity and tunable knobs
- Ensures probability mass covers real-world scenarios efficiently

<!--
ORIGINAL_NUM: 21
SECTION: Scientific Discovery
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Q&A with Kyu-Yong Cho, Kyu-Yong Cho
FIGURE_NEED: Probability distribution curve covering real-world data
SPEAKER_NOTES: A provocative idea: a bad simulator with lots of randomness is better for learning than a perfect but rigid simulator.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 22: Standardized Polymer Pipeline


- Automates creation of amorphous polymer structures from SMILES strings
- Uses Molecular Dynamics (MD) to generate thermal conductivity data
- Removes wet-lab bottlenecks for foundation model training

<!--
ORIGINAL_NUM: 18
SECTION: Scientific Discovery
SLIDE_TYPE: content
SOURCE_REFS: Leveraging Machine Learning, Tongfei Luo
FIGURE_NEED: Pipeline: SMILES string -> 3D Structure -> Property Data
SPEAKER_NOTES: Tongfei Luo's team standardized the pipeline, turning chemistry into a computational data factory.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 23: Open Polymer Dataset: Scale Breakthrough


- Contains nearly 6 million Density Functional Theory (DFT) calculations
- 10x larger than all available internet data for this domain
- Aims to train 'scientific superintelligence' for materials

<!--
ORIGINAL_NUM: 17
SECTION: Scientific Discovery
SLIDE_TYPE: content
SOURCE_REFS: Open Polymer Dataset, Dr. Belvile Kalkura
FIGURE_NEED: Bar chart comparing Internet data vs. Open Polymer Dataset size
SPEAKER_NOTES: This dataset proves that for niche scientific domains, we must generate data because it simply doesn't exist online.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 24: The Superconductor Discovery Recipe


- Step 1: Pre-train on large-scale simulation data (790k molecules)
- Step 2: Fine-tune on small experimental datasets
- Standard industry approach for handling the Sim-to-Real gap

<!--
ORIGINAL_NUM: 19
SECTION: Scientific Discovery
SLIDE_TYPE: content
SOURCE_REFS: Inverse Design of Novel Superconductors, Pawan Prakash
FIGURE_NEED: Two-stage training diagram (Pre-train -> Fine-tune)
SPEAKER_NOTES: This two-step recipe is now the gold standard: learn physics from simulation, learn reality from experiments.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 25: Cosmology: Decoding the Universe


- Uses 'Log-Normal Simulations' as cheap analytic approximations
- Applies Optimal Transport Flow-Matching to correct pixel statistics
- Transports cheap synthetic data into realistic distributions

<!--
ORIGINAL_NUM: 20
SECTION: Scientific Discovery
SLIDE_TYPE: content
SOURCE_REFS: Decoding the universe with AI, Francois Lanus
FIGURE_NEED: Visual of galaxy distribution map transformation
SPEAKER_NOTES: Full physics simulations of the universe are too expensive. This method upgrades cheap simulations to high fidelity.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 26: Digital Organisms & Closed Loops


- Simulates DNA-to-protein pathways for closed-loop verification
- Generates rare biological data for downstream training
- Verifies synthetic outputs against real-world experimental biology

<!--
ORIGINAL_NUM: 22
SECTION: Scientific Discovery
SLIDE_TYPE: content
SOURCE_REFS: AI-Driven Digital Organism, Eric Xing
FIGURE_NEED: Cycle diagram: DNA -> Protein -> Verification -> DNA
SPEAKER_NOTES: Eric Xing proposes digital organisms to close the loop between generation and verification in biology.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 27: Virtual Patient Labs in Oncology


- Generates synthetic counterfactuals (e.g., 'What if treatment changed?')
- Optimizes oncology decisions via virtual trials
- Overcomes privacy and ethical limits of real patient data

<!--
ORIGINAL_NUM: 23
SECTION: Scientific Discovery
SLIDE_TYPE: content
SOURCE_REFS: Virtual Patient Labs, Charlotte Bunne
FIGURE_NEED: Medical silhouette with branching treatment paths
SPEAKER_NOTES: We can't experiment on cancer patients. Virtual labs allow us to run infinite 'what-if' scenarios safely.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 28: High-Value Industry Applications


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Industry Applications
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 29: Theme 4: Structured & Relational Data Applications


- GNN-based generation
- Tabular foundation models
- Rule-based vs. Deep generators

<!--
ORIGINAL_NUM: 31
SECTION: Industry Applications
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 2, TabDPT
FIGURE_NEED: Database schema or graph network visualization
SPEAKER_NOTES: Structured data (tables, graphs) is harder to synthesize than images due to strict relational constraints.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 30: TabDPT: Tabular Foundation Models


- Incorporates real data during pre-training phase
- Significantly faster training and better downstream generalization
- Demonstrates foundation model capabilities for tabular domains

<!--
ORIGINAL_NUM: 33
SECTION: Industry Applications
SLIDE_TYPE: content
SOURCE_REFS: [TabDPT](https://arxiv.org/abs/2410.18164v3) Paper, NeurIPS 2025
FIGURE_NEED: Performance chart: TabDPT vs. XGBoost/Other models
SPEAKER_NOTES: TabDPT brings the 'foundation model' concept to spreadsheets and databases.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 31: Comparative Analysis: Rule-Based vs. Deep Generative Models


- Rule-based: Enforces constraints easily but lacks variety
- Deep (GANs/VAEs): Matches marginals but ignores accounting rules
- Hybrid approaches are required for high-fidelity structured data

<!--
ORIGINAL_NUM: 34
SECTION: Industry Applications
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Generative AI in Finance, Slide 304
FIGURE_NEED: Comparison table (Pros/Cons)
SPEAKER_NOTES: We often need a hybrid approach: rules for logic, deep learning for variety.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 32: GNN-Based Relational Generation


- Combines Graph Neural Networks with Latent Diffusion Models
- Generates realistic multi-table relational data
- Preserves complex inter-table correlations and constraints

<!--
ORIGINAL_NUM: 32
SECTION: Industry Applications
SLIDE_TYPE: content
SOURCE_REFS: Relational Data Generation, Paper ID: Z3OtNSwuXX
FIGURE_NEED: Graph structure connecting multiple data tables
SPEAKER_NOTES: GNNs are essential here because they capture the relationships between different tables in a database.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 33: Theme 4: Finance & Economic Simulation


- The 'Accounting Groundedness' challenge
- Generative ledgers and yield curves
- Stress-testing with market twins

<!--
ORIGINAL_NUM: 24
SECTION: Industry Applications
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 7, Persona Ledger, YieldGAN
FIGURE_NEED: Financial charts and ledger graphics
SPEAKER_NOTES: Finance has a unique constraint: synthetic data must mathematically balance. You cannot hallucinate money.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 34: Persona Ledger: Rule-Regulated Data


- Combines LLM creativity with a 'Rule-Regulated World Engine'
- Enforces accounting identities to prevent financial hallucinations
- Generated 30 million transaction events with behavioral diversity

<!--
ORIGINAL_NUM: 25
SECTION: Industry Applications
SLIDE_TYPE: content
SOURCE_REFS: Persona Ledger, Baiyan Brass
FIGURE_NEED: Diagram: LLM (Personas) + Rule Engine (Logic) = Ledger
SPEAKER_NOTES: The Persona Ledger solves the problem of LLMs generating impossible financial transactions.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 35: YieldGAN: Synthetic Yield Curves


- Generates yield curves and volatility surfaces, not raw prices
- Enables simulation of 'market twins' for stress testing
- Validated using portfolio loss distributions as a metric

<!--
ORIGINAL_NUM: 26
SECTION: Industry Applications
SLIDE_TYPE: content
SOURCE_REFS: YieldGAN, Rama Kang
FIGURE_NEED: 3D surface plot of yield curves
SPEAKER_NOTES: YieldGAN focuses on the derivatives market, generating complex surfaces to test tail risks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 36: Tail-Risk Simulation


- Generates specific 'systemic shock' scenarios absent in history
- Projects high-dimensional data into 1D trading strategy 'shadows'
- Critical for validating robustness against black swan events

<!--
ORIGINAL_NUM: 27
SECTION: Industry Applications
SLIDE_TYPE: content
SOURCE_REFS: Harnessing generative models for finance, Rama Kang
FIGURE_NEED: Distribution tail graphic highlighting extreme events
SPEAKER_NOTES: Historical data doesn't contain the next crisis. Synthetic data allows us to invent it and prepare for it.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 37: Theme 5: Diffusion & Visual Synthesis


- State-of-the-art image augmentation
- Privacy-preserving datasets
- Medical imaging applications

<!--
ORIGINAL_NUM: 28
SECTION: Industry Applications
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 1, Stable Diffusion
FIGURE_NEED: Collage of synthetic images
SPEAKER_NOTES: While world models are new, diffusion models remain the workhorse for image augmentation and privacy.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 38: Diffusion for Data Augmentation


- [Stable Diffusion](https://arxiv.org/abs/2406.18361v3) generates training data for low-resource classes
- Improves recognition performance via synthetic augmentation
- Addresses privacy concerns by replacing real faces/identities

<!--
ORIGINAL_NUM: 29
SECTION: Industry Applications
SLIDE_TYPE: content
SOURCE_REFS: AugGen, Creative and Protective AI
FIGURE_NEED: Example of real vs. augmented training set
SPEAKER_NOTES: Diffusion models are now standard infrastructure for boosting dataset size and protecting privacy.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 39: Medical Imaging & Privacy


- Enables cross-institution training without sharing patient data
- Models rare diseases where real data is statistically insignificant
- Supports federated learning by synthesizing local data distributions

<!--
ORIGINAL_NUM: 30
SECTION: Industry Applications
SLIDE_TYPE: content
SOURCE_REFS: Major Theme 7, Medical Imaging
FIGURE_NEED: Medical scan comparison (Real vs. Synthetic)
SPEAKER_NOTES: In medicine, privacy laws often block data sharing. Synthetic data bypasses this, allowing global collaboration.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 40: New Frontiers in Methodology


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Emerging Methodologies
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 41: Theme 7: Synthetic Personas & Social Science


- Nemotron-Personas
- AI Co-Scientists
- Simulating social phenomena

<!--
ORIGINAL_NUM: 35
SECTION: Emerging Methodologies
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 3, Nemotron-Personas
FIGURE_NEED: Icons of diverse user avatars
SPEAKER_NOTES: We are now synthesizing users and populations to test products and social theories.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 42: Nemotron-Personas: Real-World Alignment


- First synthetic personas dataset aligned to real-world distributions
- Ensures synthetic users match actual demographic statistics
- Moves beyond 'diversity' to 'representativeness'

<!--
ORIGINAL_NUM: 36
SECTION: Emerging Methodologies
SLIDE_TYPE: content
SOURCE_REFS: [Nemotron-Personas](https://research.nvidia.com/nemotron), NVIDIA Research
FIGURE_NEED: Demographic distribution chart (Real vs. Synthetic)
SPEAKER_NOTES: It's not enough to be diverse; the synthetic population must match the statistical reality of the target user base.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 43: YuLan-OneSim: Social Simulation


- Code-free platform powered by LLMs to simulate social phenomena
- Replicated Brazilian housing market and cultural dissemination
- Validates LLMs as high-fidelity proxies for human populations

<!--
ORIGINAL_NUM: 37
SECTION: Emerging Methodologies
SLIDE_TYPE: content
SOURCE_REFS: [YuLan-OneSim](https://github.com/RUC-GSAI/YuLan-OneSim), Speaker 2
FIGURE_NEED: Map showing cultural spread or housing data
SPEAKER_NOTES: YuLan-OneSim proves we can model complex macro-social trends using agents.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 44: AI Co-Scientist & Synthetic Surveys


- Generates synthetic survey responses based on demographic data
- Offers cost-effective alternative to human polling
- Enables rapid hypothesis testing for social sciences

<!--
ORIGINAL_NUM: 38
SECTION: Emerging Methodologies
SLIDE_TYPE: content
SOURCE_REFS: AI Co-Scientist, Ming Di
FIGURE_NEED: Survey form being filled by AI icon
SPEAKER_NOTES: Synthetic surveys allow researchers to pilot studies instantly before spending money on real participants.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 45: Theme 8: Methodologies & Algorithms


- Geometric constraints (GRAID)
- Embedding space search
- Overlap scores for validation


*Figure from "GRAID: Geometric Constraints for Synthetic Data Quality", not reproduced in this release.*
*Figure 1: Overview of GRAID (Geometric and Reflective AI-Driven Data Augmentation). Anchor data o...*
<!--
ORIGINAL_NUM: 39
SECTION: Emerging Methodologies
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 4, GRAID
FIGURE_NEED: Geometric shapes/Vector space visualization
FIGURE_ADDED: assets/figures/slide_46/figure_01_page2.png
SPEAKER_NOTES: How do we ensure synthetic data is actually good? We use geometry and rigorous metrics.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 46: GRAID: Geometric Constraints


- Uses geometric constraints in embedding space for content detection
- Searches for 'hard' examples that are perturbations of anchor data
- Ensures synthetic data respects class boundaries and improves decisions


*Figure from "GRAID: Geometric Constraints for Synthetic Data Quality", not reproduced in this release.*
*Figure N: Constraint-guided synthetic data generation pipeline. Anchor data, transformation polic...*
<!--
ORIGINAL_NUM: 40
SECTION: Emerging Methodologies
SLIDE_TYPE: content
SOURCE_REFS: GRAID, Melissa Kazemi Rad
FIGURE_NEED: Diagram of embedding space with boundary constraints
FIGURE_ADDED: assets/figures/slide_46/figure_03_page4.png
SPEAKER_NOTES: GRAID prevents the model from generating useless noise by constraining generation to the decision boundary.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 47: Quality Metrics: Overlap Scores


- Uses overlap scores (CREST) to detect memorization
- Proves models create novel structures vs. regurgitating training data
- Essential for validating scientific discovery models

<!--
ORIGINAL_NUM: 41
SECTION: Emerging Methodologies
SLIDE_TYPE: content
SOURCE_REFS: Molly Gibson, CREST
FIGURE_NEED: Venn diagram showing overlap between Train and Generated sets
SPEAKER_NOTES: If the overlap is too high, the model is just a photocopier. We need it to be an inventor.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 48: The Evaluation Crisis


- Shift from static web benchmarks to simulation-based evaluation
- Synthetic data allows models to memorize static tests
- Dynamic, agentic environments ([ARE platform](https://github.com/microsoft/autogen-are)) are now mandatory

<!--
ORIGINAL_NUM: 42
SECTION: Emerging Methodologies
SLIDE_TYPE: content
SOURCE_REFS: Evaluation Crisis, Gregoire Mialon
FIGURE_NEED: Contrast: Static Checklist vs. Dynamic Simulation
SPEAKER_NOTES: Static benchmarks are dead. We must evaluate models in dynamic, synthetic worlds.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 49: The Agentic Future & Risks


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Future Outlook
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 50: Theme 9: Agentic Orchestration


- End-to-end synthetic pipelines
- Self-improving agents
- The synthetic data flywheel

<!--
ORIGINAL_NUM: 43
SECTION: Future Outlook
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 5, Go-Browse
FIGURE_NEED: Circular flywheel diagram
SPEAKER_NOTES: Agents are now managing the entire data generation pipeline, creating a flywheel effect.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 51: The Virtuous Cycle: The Synthetic Data Flywheel


- Identify data gaps -> Generate synthetic data -> Train -> Evaluate
- Moves beyond supervised pattern-matching to open-ended discovery
- Enables RL-style systems that design and refine hypotheses

<!--
ORIGINAL_NUM: 46
SECTION: Future Outlook
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Synthetic Data Flywheel, AI4Mat Workshop
FIGURE_NEED: Flywheel graphic with the 4 steps
SPEAKER_NOTES: This is the engine of modern AI progress: a closed loop where the model generates the data it needs to improve.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 52: Agentic Pipeline Components


- Data design agents: Define requirements
- Simulation agents: Execute generation
- Quality assurance agents: Validate outputs
- Automates the integration of various AI tools

<!--
ORIGINAL_NUM: 44
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Agentic Orchestration, Major Theme 5
FIGURE_NEED: Flowchart of interacting agents
SPEAKER_NOTES: We have agents managing agents. One designs the data, another generates it, a third checks it.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 53: Go-Browse: Self-Improving Agents


- Agents explore websites to propose tasks and check feasibility
- Generates training trajectories automatically
- Creates a self-reinforcing curriculum for web agents

<!--
ORIGINAL_NUM: 45
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Go-Browse, Graham Neubig
FIGURE_NEED: Loop: Explore -> Propose -> Verify -> Train
SPEAKER_NOTES: Go-Browse shows how agents can teach themselves by exploring the web and creating their own lessons.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 54: Theme 10: Challenges & Limitations


- Bias and geometric skew
- Cost of generation
- Memorization risks

<!--
ORIGINAL_NUM: 47
SECTION: Future Outlook
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 4, Bias and Skew
FIGURE_NEED: Warning icons / Obstacles graphic
SPEAKER_NOTES: Despite the hype, significant challenges remain in bias, cost, and risk.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 55: Memorization Risks


- Models may memorize training data, leading to privacy leaks
- Legal implications for copyright and data handling
- Requires rigorous testing to ensure generalization, not regurgitation

<!--
ORIGINAL_NUM: 50
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Memorization Risks, Data Privacy Presentation
FIGURE_NEED: Lock icon or redacted document visual
SPEAKER_NOTES: We must ensure models aren't just memorizing private data and spitting it out.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 56: Semantic Bias and Geometric Skew


- Synthetic frameworks risk amplifying existing semantic biases
- Geometric skews can lead to unrealistic object relationships
- Manual annotation and review remain costly bottlenecks

<!--
ORIGINAL_NUM: 48
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Bias and Skew, Major Theme 4
FIGURE_NEED: Illustration of skewed data distribution
SPEAKER_NOTES: If the generator is biased, the synthetic data will be biased, potentially amplifying the problem.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 57: Cost of High-Quality Generation


- Prohibitive for low-resource domains (e.g., molecular modeling)
- Fluid dynamics and scientific simulations require massive compute
- High-quality generation is not yet 'cheap' for all fields

<!--
ORIGINAL_NUM: 49
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Cost of Generation, Major Theme 4
FIGURE_NEED: Cost vs. Quality graph
SPEAKER_NOTES: Compute is data, but compute is expensive. This limits access for smaller labs and niche fields.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 58: Theme 11: Privacy & Legal Considerations


- Legal landscape
- Data privacy frameworks
- Copyright implications

<!--
ORIGINAL_NUM: 51
SECTION: Future Outlook
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 8, Legal Landscape
FIGURE_NEED: Gavel or Scales of Justice icon
SPEAKER_NOTES: As synthetic data scales, it intersects with complex legal and privacy frameworks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 59: Legal Landscape & Copyright


- Analysis of legal challenges in AI data handling
- Uncertainty around copyright of synthetic outputs
- Need for clear frameworks on 'derivative' works

<!--
ORIGINAL_NUM: 52
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Legal Landscape, Data Privacy Presentation
FIGURE_NEED: Legal document icon
SPEAKER_NOTES: The law is still catching up. Who owns synthetic data generated from copyrighted inputs?
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 60: Data Privacy Frameworks


- Addressing privacy within generative AI architectures
- Techniques to prevent re-identification of individuals
- Ensuring compliance with GDPR and other regulations

<!--
ORIGINAL_NUM: 53
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Data Privacy in Generative AI, Major Theme 8
FIGURE_NEED: Shield icon protecting data nodes
SPEAKER_NOTES: Privacy must be baked into the architecture, not added as an afterthought.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 61: Strategic Implications


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Closing
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 62: Method Comparison: Visual vs. Structured


- Diffusion: Dominates images/video (SOTA quality, high cost)
- GNN + Diffusion: Best for relational/tabular data
- Rule-based: Essential for constrained domains (Finance)
- Agentic: Best for complex, multi-step pipelines

<!--
ORIGINAL_NUM: 55
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Summary Table: Synthetic Data Methods
FIGURE_NEED: Matrix comparing methods across axes
SPEAKER_NOTES: There is no one-size-fits-all. The method must match the data structure.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 63: Domain Impact Summary


- Robotics: Policy training via simulation
- Finance: Risk modeling and privacy
- Medical: Rare disease data and federated learning
- Science: Discovery via massive synthetic datasets

<!--
ORIGINAL_NUM: 56
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Application Domains Table
FIGURE_NEED: Icons for each industry
SPEAKER_NOTES: Every major industry is being transformed by the ability to generate its own data.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 64: Summary & Future Directions


- - Diffusion models excel for visual data, GNNs for structured data
- Finance and medical domains show highest ROI from synthetic data
- Verification and domain constraints are critical for success
- Domain applications
- Key takeaways

<!--
ORIGINAL_NUM: 54
SECTION: Closing
SLIDE_TYPE: section
SOURCE_REFS: Summary Table, Key Takeaways
FIGURE_NEED: Summary dashboard graphic
SPEAKER_NOTES: Let's summarize the key methods and look at where the field is going.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 65: Key Takeaway 1: Compute is the New Data


- We are replacing data collection with data generation
- Generative World Models are the new simulators
- Scale is now limited by compute, not by available real-world data

<!--
ORIGINAL_NUM: 57
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Key Takeaways, Ming-Yu Liu
FIGURE_NEED: Upward trend line labeled 'Compute'
SPEAKER_NOTES: The most important takeaway: We are trading energy and compute for data.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 66: Key Takeaway 2: Verification is Critical


- Synthetic data requires rigorous filtering (Diversity, Unit Tests)
- Without verification, models suffer from collapse or hallucination
- Hybrid approaches (Real + Synthetic) yield best results

<!--
ORIGINAL_NUM: 58
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Key Takeaways, Yejin Choi
FIGURE_NEED: Checkmark icon / Filter funnel
SPEAKER_NOTES: You cannot just generate blindly. Verification and filtering are the new curation.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 67: Key Takeaway 3: Specialized Architectures


- One model does not fit all (e.g., YieldGAN vs. Stable Diffusion)
- Domain expertise is required to design constraints (Physics, Accounting)
- Foundation models are emerging for tabular and relational data

<!--
ORIGINAL_NUM: 59
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Key Takeaways, Summary Table
FIGURE_NEED: Puzzle pieces fitting together
SPEAKER_NOTES: Domain knowledge is not obsolete; it's encoded into the constraints of the generator.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 68: Future Directions: Self-Improving Systems


- Fastest path to AGI is AI generating its own training data
- Shift from pattern matching to hypothesis testing and discovery
- Agentic orchestration will automate the entire data lifecycle

<!--
ORIGINAL_NUM: 60
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Self-Improving Systems, Future Directions
FIGURE_NEED: Rocket launch or horizon visual
SPEAKER_NOTES: The future is self-improving systems. AI will teach itself using data it generates.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

<!-- SANITY_CHECK: 2026-02-07T05:30:24.635240 -->
<!-- QUALITY: needs_fixes -->
<!-- ISSUES_FIXED: 6 -->
<!-- SLIDES_REMOVED: 0 -->

<!-- Hyperlinks enriched (hybrid): 2026-02-07T05:38:41.635295 -->
<!-- Dictionary links: 2, Agent links: 13, Total: 15 -->

<!-- Images added: 2026-02-07T08:20:18.661731 -->
