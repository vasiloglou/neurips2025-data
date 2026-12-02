# 09 Genai In Science at NeurIPS 2025

<!--
REFLOW_PASS: 2026-02-07T04:51:31.393733
GENERATED: 2026-02-07T03:58:55.982181
TOPIC: 09_genai_in_science
GENERATOR: enrich_hyperlinks_hybrid.py (Pass 4.5)
-->

---


COHERENCE_SCORE: 9

---

## Slide 1: Executive Summary: GenAI in Science


- AI shifts from supportive tool to central driver of scientific innovation
- Foundation models emerge across biology, chemistry, and climate
- Autonomous agents achieve peer-reviewed quality research (55th percentile)
- Hybrid AI-physics models outperform traditional solvers by 10x-30x

<!--
ORIGINAL_NUM: 1
SECTION: Context & Vision
SLIDE_TYPE: section
SOURCE_REFS: Executive Summary, Sakana AI
FIGURE_NEED: Visual timeline showing evolution from Predictive AI to Generative/Agentic AI
SPEAKER_NOTES: NeurIPS 2025 marked a paradigm shift. We are no longer just predicting properties; we are generating functional designs and automating the scientific process itself.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 2: Agenda


- The GenAI Shift in Science
- Accelerating Therapeutic Design
- Bridging Design and Synthesis
- Decoding Biological Complexity
- Revolutionizing Physical Simulation
- Automating Discovery with Agents
- Navigating Patterns and Risks
- The Industrialization of Discovery

<!--
SLIDE_TYPE: agenda
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 3: The New Paradigm: Central Driver of Innovation


- Drug Discovery: 40-50% reduction in design time via foundation models
- Materials: Simulation timelines compressed from years to weeks
- Physics: Neural solvers achieve 10x lower error than Godunov methods
- Climate: [NeuralGCM](https://www.nature.com/articles/s41586-024-07744-y) surpasses physics-based ECMWF models


*Figure from "Accurate structure prediction of biomolecular interactions with AlphaFold 3", not reproduced in this release.*
*Figure N: Performance curve over iterations/time, showing rapid early improvement and saturation ...*
<!--
ORIGINAL_NUM: 2
SECTION: Context & Vision
SLIDE_TYPE: content
SOURCE_REFS: Executive Summary, Slide 95, NFV Paper
FIGURE_NEED: Bar chart comparing traditional timelines/error rates vs. AI-driven results
FIGURE_ADDED: assets/figures/slide_03/figure_13_page13.png
SPEAKER_NOTES: The impact is quantifiable across every major domain. We are seeing order-of-magnitude improvements in speed and accuracy.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 4: From Low-Data to High-Data Regimes


- DFT simulation data moves materials science out of 'low data' regime
- Cryo-ET and high-throughput screening generate massive datasets
- Synthetic data generation bridges gaps in experimental availability
- Physics infrastructure (CERN) informs foundation model training


*Figure from "Accurate structure prediction of biomolecular interactions with AlphaFold 3", not reproduced in this release.*
*Figure N: Performance trajectory over training iterations/epochs. The blue curve (with light-blue...*
<!--
ORIGINAL_NUM: 4
SECTION: Context & Vision
SLIDE_TYPE: content
SOURCE_REFS: AI4Mat Slide 67, ML4PS Workshop
FIGURE_NEED: Diagram showing the data flywheel effect in scientific AI
FIGURE_ADDED: assets/figures/slide_03/figure_14_page13.png
SPEAKER_NOTES: We are crossing a threshold where the volume of high-quality scientific data enables scaling laws similar to those seen in LLMs.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 5: Foundation Models for Science: The Landscape


- Biology: [Procyon](https://www.biorxiv.org/content/10.1101/2024.12.10.627665v1) (33M proteins), [ChromFound](https://neurips.cc/virtual/2025/day/12/4) (Single-cell)
- Chemistry: Nach01 (1B params, 39 tasks), PEARL
- Climate: GENIE, NeuralGCM, MetNet-3
- Multimodal integration of text, structure, and experimental data


*Figure from "Illuminating protein space with a programmable generative model (Chroma)", not reproduced in this release.*
*Figure N: Spatial network graph overlaid on a clustered background map. Circular nodes indicate s...*
<!--
ORIGINAL_NUM: 3
SECTION: Context & Vision
SLIDE_TYPE: content
SOURCE_REFS: Major Theme 1, Major Theme 3, Major Theme 6
FIGURE_NEED: Landscape map categorizing models by domain (Bio, Chem, Climate, Physics)
FIGURE_ADDED: assets/figures/slide_05/figure_02_page2.png
SPEAKER_NOTES: Just as GPT revolutionized text, domain-specific foundation models are now the standard for scientific inquiry.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 6: Accelerating Therapeutic Design


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Therapeutics
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 7: Theme 1: Drug Discovery & Molecular Design


- Foundation models for 3D binding and multi-task learning
- De novo design reducing timelines by half
- Clinical reasoning agents entering the loop
- Safety-critical constrained generation


*Figure from "De novo design of protein structure and function with RFdiffusion", not reproduced in this release.*
*Figure 1: Overview of a hotspot-guided protein–protein binder design workflow and representative ...*
<!--
ORIGINAL_NUM: 5
SECTION: Therapeutics
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 1
FIGURE_NEED: Iconography representing the drug discovery pipeline
FIGURE_ADDED: assets/figures/slide_07/figure_12_page10.png
SPEAKER_NOTES: Drug discovery is the most mature vertical, moving from property prediction to complex 3D generation and clinical reasoning.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 8: PEARL: Foundation Model for 3D Binding


- Addresses scarcity of experimental data in Protein Data Bank (PDB)
- Generates physically valid poses in 3D space
- Overcomes biases of current structure prediction methods
- Critical for placing every atom in the right location


*Figure from "DiffDock: Diffusion Steps, Twists, and Turns for Molecular Docking", not reproduced in this release.*
*Figure 1: Schematic of diffusion-based protein–ligand pose generation. A ligand (2D structure) an...*
<!--
ORIGINAL_NUM: 6
SECTION: Therapeutics
SLIDE_TYPE: content
SOURCE_REFS: [PEARL](https://neurips.cc/virtual/2025/talk/127784) Talk, Slide 592
FIGURE_NEED: 3D visualization of a protein-ligand binding site
FIGURE_ADDED: assets/figures/slide_08/figure_01_page2.png
SPEAKER_NOTES: PEARL solves the fundamental geometry problem in drug design: accurately predicting how a drug fits into a protein target.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 9: De Novo Design: Estrogen Receptor Breakthrough


- Encoder-Decoder networks outperform Tamoxifen and Raloxifene
- Achieved 40-50% reduction in design time
- Generates novel candidates with superior binding affinity
- Validates generative approach against standard-of-care drugs


*Figure from "De novo design of protein structure and function with RFdiffusion", not reproduced in this release.*
*Figure N: Structural and biophysical characterization of an influenza HA-binding protein. Left, m...*
<!--
ORIGINAL_NUM: 8
SECTION: Therapeutics
SLIDE_TYPE: content
SOURCE_REFS: Slide 253, AI for Science
FIGURE_NEED: Comparison chart of design timelines: Traditional vs. AI-Assisted
FIGURE_ADDED: assets/figures/slide_07/figure_13_page10.png
SPEAKER_NOTES: This is a concrete win: beating existing drugs for the Human Estrogen Receptor while cutting the work time in half.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 10: Constrained Molecular Generation (Best Paper)


- Discrete diffusion model for safety-critical scenarios
- Enforces strict chemical validity constraints during generation
- Prevents 'hallucination' of physically impossible molecules
- Awarded Best Student Paper at NeurIPS 2025


*Figure from "De novo design of protein structure and function with RFdiffusion", not reproduced in this release.*
*Figure N: Structural comparison of Mdm2–p53 complexes shown as ribbon representations. Mdm2 is de...*
<!--
ORIGINAL_NUM: 9
SECTION: Therapeutics
SLIDE_TYPE: content
SOURCE_REFS: Slide 265, Slide 379
FIGURE_NEED: Conceptual diagram of 'constrained diffusion' vs. standard diffusion
FIGURE_ADDED: assets/figures/slide_07/figure_07_page7.png
SPEAKER_NOTES: Safety is paramount. This best paper award highlights the community's focus on generating molecules that are not just novel, but chemically valid and safe.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 11: FragmentGPT: Reward-Ranked Alignment


- Generates drug molecules by fusing substructures
- Uses 'Reward-Ranked Alignment' for optimization
- Successful application in COVID moonshot case studies
- Combines generative flexibility with structural logic

<!--
ORIGINAL_NUM: 12
SECTION: Therapeutics
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - [FragmentGPT](https://arxiv.org/abs/2310.03745)
FIGURE_NEED: Illustration of molecular fragments fusing into a complete drug candidate
SPEAKER_NOTES: FragmentGPT represents a hybrid approach—using known good fragments to build novel solutions, validated in the COVID moonshot.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 12: Nach01: A 'Swiss Army Knife' for Molecular Tasks


- 1 billion parameters handling 39 distinct discovery tasks
- Integrates 2D/3D protein and molecule modeling
- Combines chemical reasoning with NLP capabilities
- Demonstrates versatility of SLMs in specialized domains


*Figure from "Illuminating protein space with a programmable generative model (Chroma)", not reproduced in this release.*
*Figure N: Representative protein tertiary structures shown as rainbow ribbon cartoons. (a) A gall...*
<!--
ORIGINAL_NUM: 7
SECTION: Therapeutics
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Slide 240, [Nach01](https://arxiv.org/abs/2410.05603)
FIGURE_NEED: Network diagram showing one model connecting to 39 different tasks
FIGURE_ADDED: assets/figures/slide_05/figure_05_page3.png
SPEAKER_NOTES: Nach01 proves you don't need massive LLMs for specific scientific tasks; a 1B parameter model can master nearly 40 distinct chemical tasks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 13: TxAgent & Clinical Reasoning


- LLM-based agent reasoning about drug-drug interactions
- Utilizes tools like OpenFDA for real-time validation
- Identified CX-4945 to boost immune signaling in cold tumors
- Lab validation confirmed 50% increase in visibility

<!--
ORIGINAL_NUM: 10
SECTION: Therapeutics
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - [TxAgent](https://arxiv.org/abs/2409.02441), Google DeepMind
FIGURE_NEED: Flowchart of the agent's reasoning process: Query -> Tool Use -> Hypothesis
SPEAKER_NOTES: We are moving beyond molecular design to clinical simulation. TxAgent actually found a drug candidate that worked in the lab.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 14: CURE-Bench: Evaluating Therapeutic Reasoning


- Benchmarks reasoning on drug decision-making
- Reveals gaps in anticipating complex drug interactions
- Models struggle with dosage adjustments (e.g., Hemophilia)
- Highlights difference between mechanism knowledge and clinical application

<!--
ORIGINAL_NUM: 11
SECTION: Therapeutics
SLIDE_TYPE: content
SOURCE_REFS: [CURE-Bench](https://arxiv.org/abs/2410.11746), Exhaustive Summary
FIGURE_NEED: Performance chart showing model accuracy dropping on complex interaction tasks
SPEAKER_NOTES: While models are good at chemistry, CURE-Bench shows they still struggle with the complex, messy reality of clinical patient management.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 15: Bridging Design and Synthesis


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Materials & Synthesis
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 16: Theme 2: Materials Science & Chemistry


- Closing the synthesis gap between design and manufacturing
- Hessian distillation for massive speedups
- Multi-agent systems for inverse design
- Debate: Equivariant vs. Unconstrained models

<!--
ORIGINAL_NUM: 13
SECTION: Materials & Synthesis
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 2
FIGURE_NEED: Image of a crystal lattice or material structure
SPEAKER_NOTES: Materials science is tackling the 'synthesis gap'—it's not enough to design a material; you must be able to make it.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 17: Bridging the Synthesis Gap: From Design to Reality


- LLMs predict valid recipes matching literature distributions
- Successfully synthesized 7 out of 16 candidates in lab
- Predicts precursor compounds and reaction conditions
- Moves from theoretical stability to practical manufacturability

<!--
ORIGINAL_NUM: 14
SECTION: Materials & Synthesis
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - Torben, Synthesis Gap
FIGURE_NEED: Funnel diagram: Theoretical Candidates -> Synthesizable Recipes -> Lab Success
SPEAKER_NOTES: This is a crucial bottleneck. AI is now writing the recipes for the materials it invents, with a nearly 50% success rate in the lab.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 18: Scala: DFT Acceleration


- Learns exchange-correlation functional for Density Functional Theory
- Achieves chemical accuracy at fraction of hybrid functional cost
- Enables high-fidelity simulation of larger systems
- Microsoft research contribution to quantum chemistry

<!--
ORIGINAL_NUM: 20
SECTION: Materials & Synthesis
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - [Scala](https://github.com/microsoft/Scala-DFT), Rianna
FIGURE_NEED: Cost/Accuracy plot comparing Scala to traditional DFT methods
SPEAKER_NOTES: Scala makes the 'gold standard' of quantum chemistry calculations computationally affordable for larger systems.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 19: Hessian Knowledge Distillation


- Derives fast, specialized force fields from large foundation models
- Reduces simulation time from years to weeks (~1 week)
- Maintains accuracy of large-scale general-purpose models
- Enables long-timescale molecular dynamics simulations

<!--
ORIGINAL_NUM: 15
SECTION: Materials & Synthesis
SLIDE_TYPE: content
SOURCE_REFS: Slide 114, Slide 95
FIGURE_NEED: Speed comparison graphic: Years vs. Months vs. Weeks
SPEAKER_NOTES: We can now distill the knowledge of massive, slow models into fast, specialized ones, unlocking simulations that were previously impossible.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 20: Amorphous Materials: Generative Diffusion


- Generates stable structures for glass and polymers
- Overcomes lack of long-range order in amorphous materials
- Denoising models recover short/medium-range structural order
- Expands AI design beyond crystalline solids

<!--
ORIGINAL_NUM: 18
SECTION: Materials & Synthesis
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - Kai, Amorphous Materials
FIGURE_NEED: Visual comparison of crystalline (ordered) vs. amorphous (disordered) structures
SPEAKER_NOTES: Most AI focuses on crystals. This work applies diffusion to the messy, disordered world of glasses and polymers.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 21: SparksMatter: Inverse Materials Design


- Multi-agent architecture: User, Scientist, Critic, Planner, Coder
- Automates comprehensive design solutions
- Combines predictive models with generative LLMs
- Autonomous exploration of material hypothesis spaces

<!--
ORIGINAL_NUM: 16
SECTION: Materials & Synthesis
SLIDE_TYPE: content
SOURCE_REFS: Slide 34, [SparksMatter](https://arxiv.org/abs/2411.02398)
FIGURE_NEED: Agent interaction diagram showing the roles (Scientist, Critic, etc.)
SPEAKER_NOTES: SparksMatter treats materials design as a conversation between specialized AI agents, handling everything from ideation to code generation.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 22: FLASK: Retrosynthesis Breakthrough


- Achieved non-zero retrosynthesis accuracy
- Discovered 171 previously unknown synthesis pathways
- Pathways experimentally validated
- Demonstrates generative capability in chemical manufacturing

<!--
ORIGINAL_NUM: 21
SECTION: Materials & Synthesis
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - [FLASK](https://arxiv.org/abs/2410.08196), Dawn Song
FIGURE_NEED: Chemical reaction pathway diagram
SPEAKER_NOTES: FLASK didn't just learn known chemistry; it found 171 new ways to make chemicals that were verified to work.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 23: Open Polymer Challenge & Discovery


- Discovered linear polymers with thermal conductivity >1 W/mK
- Combined ML screening with Molecular Dynamics validation
- Physics-informed ensembles outperformed pure Deep Learning
- Leverages massive new open-source datasets


*Figure from "Highly accurate protein structure prediction with AlphaFold", not reproduced in this release.*
*Figure 1: Scatter plot of paired observations (light-blue points) with an overlaid linear referen...*
<!--
ORIGINAL_NUM: 17
SECTION: Materials & Synthesis
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - Polymer, Open Polymer Challenge
FIGURE_NEED: Graph showing thermal conductivity improvements over baseline polymers
FIGURE_ADDED: assets/figures/slide_25/figure_03_page3.png
SPEAKER_NOTES: A concrete discovery: AI identified polymers that conduct heat far better than standard materials, validated by physics simulations.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 24: Decoding Biological Complexity


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Biology & Digital Life
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 25: Theme 3: Biology, Virtual Cells & Digital Organisms


- Moving beyond [AlphaFold](https://github.com/google-deepmind/alphafold) to dynamic cellular simulations
- AI-Driven Digital Organisms (AIDO)
- Lab-in-the-loop automation with LabOS
- Biosecurity risks of generative biology


*Figure from "Highly accurate protein structure prediction with AlphaFold", not reproduced in this release.*
*Figure N: Excerpt of the proposed pipeline illustrating the transformation from backbone frame fe...*
<!--
ORIGINAL_NUM: 22
SECTION: Biology & Digital Life
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 3
FIGURE_NEED: Illustration of a cell with digital overlays/data streams
FIGURE_ADDED: assets/figures/slide_25/figure_05_page4.png
SPEAKER_NOTES: Biology is moving from static structure prediction to dynamic simulation of entire cells and organisms.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 26: The Vision: AI-Driven Digital Organism (AIDO)


- Critique: Current 'virtual cells' only predict RNA-seq counts
- Goal: Pan-scale model (molecule to phenotype)
- Simulates responses to drugs, CRISPR, and environment
- Replaces traditional drug trials with digital simulation

<!--
ORIGINAL_NUM: 23
SECTION: Biology & Digital Life
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - Eric Xing, AIDO
FIGURE_NEED: Diagram of the AIDO hierarchy: DNA -> RNA -> Protein -> Phenotype
SPEAKER_NOTES: Eric Xing argues we need models that simulate the *behavior* of a cell, not just its genetic output. This is the 'Digital Organism'.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 27: Cryo-ET: The Rosetta Stone of Biology


- Bridges gap between molecular and cellular scales
- Visualizes protein complexes in native cellular context
- AI enhances noisy tomography data
- Enables 'in situ' structural biology

<!--
ORIGINAL_NUM: 26
SECTION: Biology & Digital Life
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - Cryo-ET, Dari Kimanius
FIGURE_NEED: Cryo-ET visualization of a cell interior
SPEAKER_NOTES: Cryo-ET allows us to see molecular machines working inside a living cell, not just isolated in a test tube.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 28: ChromFound: Single-Cell Chromatin FM


- Universal foundation model for chromatin accessibility
- Integrates data across cell types and states
- Enables fine-grained analysis of gene regulation
- Key for understanding epigenetic drivers of disease

<!--
ORIGINAL_NUM: 30
SECTION: Biology & Digital Life
SLIDE_TYPE: content
SOURCE_REFS: [ChromFound](https://neurips.cc/virtual/2025/day/12/4) Paper, NeurIPS 2025
FIGURE_NEED: Schematic of chromatin accessibility data
SPEAKER_NOTES: ChromFound tackles the epigenetic layer—understanding not just the genes, but how they are regulated in individual cells.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 29: Procyon: Protein-Phenotype Foundation Model


- Trained on 33 million protein instructions
- Predicts protein function and generates 'phenotype cards'
- Validated link between AKNAD1 and Parkinson's disease
- Moves beyond structure to biological context

<!--
ORIGINAL_NUM: 24
SECTION: Biology & Digital Life
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - [Procyon](https://www.biorxiv.org/content/10.1101/2024.12.10.627665v1), Marinka Zitnik
FIGURE_NEED: Example of a 'phenotype card' generated by the model
SPEAKER_NOTES: Procyon doesn't just tell you what a protein looks like; it tells you what it *does* and writes a caption describing its function.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 30: STATE: Predicting Cellular Responses


- Trained on 180 billion tokens of gene expression
- Separates biological heterogeneity from perturbation effects
- Shows consistent scaling laws (1M to 100M cells)
- Predicts how cells respond to specific treatments

<!--
ORIGINAL_NUM: 25
SECTION: Biology & Digital Life
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - [STATE](https://arxiv.org/abs/2410.15580), Jason Hartford
FIGURE_NEED: Scaling law graph showing performance improving with cell count
SPEAKER_NOTES: STATE proves that scaling laws apply to biology. More data equals better prediction of how cells react to drugs.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 31: Swarm Intelligence for Protein Design


- Decentralized LLM agents operate in parallel
- Emergent design of diverse proteins without alignment
- Validated with experimental data on de novo structures
- Scales to 200 million designs per day

<!--
ORIGINAL_NUM: 29
SECTION: Biology & Digital Life
SLIDE_TYPE: content
SOURCE_REFS: Slide 52, Exhaustive Summary - Swarm
FIGURE_NEED: Visual of swarm agents collaborating on a structure
SPEAKER_NOTES: Instead of one big model, use a swarm of agents. They self-organize to solve complex design problems at massive scale.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 32: CRISPR-GPT: Automated Gene Engineering


- World's first lab-validated AI agent for genome engineering
- Automates literature review, protocol design, troubleshooting
- Deployed at UCSF, Stanford, and Princeton
- Successfully enables novice researchers to perform editing


*Figure from "CRISPR-GPT: Automated Genome Engineering Agent", not reproduced in this release.*
*Figure 1: Schematic network diagram illustrating a central large language model (LLMs) node conne...*
<!--
ORIGINAL_NUM: 28
SECTION: Biology & Digital Life
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - [CRISPR-GPT](https://github.com/davidtsong/CRISPR-GPT), Le Cong
FIGURE_NEED: Workflow diagram: Prompt -> Design -> Protocol -> Experiment
FIGURE_ADDED: assets/figures/slide_32/figure_02_page5.png
SPEAKER_NOTES: CRISPR-GPT is live and working. It democratizes gene editing by handling the complex design work for the researcher.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 33: LabOS: Closing the Loop with AI-XR Automation


- Smart glasses guide humans through experiments
- Real-time protocol guidance and error correction
- Integrates robotic arms for CRISPR gene editing
- Turns physical labs into reinforcement learning environments

<!--
ORIGINAL_NUM: 27
SECTION: Biology & Digital Life
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - [LabOS](https://arxiv.org/abs/2408.11725), Mengdi Wang
FIGURE_NEED: Photo/Concept of scientist wearing smart glasses with AR overlay
SPEAKER_NOTES: LabOS closes the loop. The AI sees what the scientist sees and guides their hands, or controls robots directly.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 34: Revolutionizing Physical Simulation


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Physics & Climate
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 35: Theme 4: Physics Simulation & Scientific Computing


- Neural solvers beating traditional methods (10x-30x)
- Simulation-Based Inference revolutionizing cosmology
- Discovering physical laws from data
- Meta-Analysis: The search for the '[AlphaFold](https://github.com/google-deepmind/alphafold) moment'


*Figure from "Accurate structure prediction of biomolecular interactions with AlphaFold 3", not reproduced in this release.*
*Figure N: Schematic overview of the model pipeline illustrating token-level and atom-level condit...*
<!--
ORIGINAL_NUM: 32
SECTION: Physics & Climate
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 4
FIGURE_NEED: Abstract visualization of a vector field or particle simulation
FIGURE_ADDED: assets/figures/slide_03/figure_03_page3.png
SPEAKER_NOTES: Physics is seeing a revolution in how we solve equations. Neural networks are becoming faster and more accurate than classical solvers.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 36: Discovering Physical Laws & Symmetries


- Models automatically rediscover symmetries (e.g., Lorentz)
- Constrains symbolic regression to generate simpler equations
- Fantastic Symmetries and Where to Find Them (Rose Yu)
- Automated discovery of parsimonious physical laws


*Figure from "Accurate structure prediction of biomolecular interactions with AlphaFold 3", not reproduced in this release.*
*Figure N: Block-structured matrix heatmap showing pairwise values between grouped entities. Cells...*
<!--
ORIGINAL_NUM: 38
SECTION: Physics & Climate
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - Rose Yu
FIGURE_NEED: Symbolic regression output: Data -> Equation
FIGURE_ADDED: assets/figures/slide_03/figure_08_page6.png
SPEAKER_NOTES: AI isn't just crunching numbers; it's rediscovering the fundamental symmetries of the universe from raw data.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 37: Lattice QCD & Normalizing Flows


- Generative models sample Lattice QCD distributions
- 25x reduction in statistics required for calculations
- Accelerates fundamental particle physics simulations
- Calculates gluon momentum fraction of the pion efficiently

<!--
ORIGINAL_NUM: 36
SECTION: Physics & Climate
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - Lattice QCD, Michael Albergo
FIGURE_NEED: Particle physics visualization (gluons/pions)
SPEAKER_NOTES: In fundamental physics, data is expensive. A 25x reduction in required statistics is a game-changer for understanding the universe.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 38: Neural Finite Volume (NFV)


- Integrates classical numerical methods with neural networks
- Achieves 10x lower error than Godunov's method
- Rivals discontinuous Galerkin solvers with less complexity
- Scalable framework for hyperbolic PDEs


*Figure from "Equivariant Neural Networks for Physics", not reproduced in this release.*
*Figure N: Performance comparison of LGN with competing jet-tagging/classification architectures. ...*
<!--
ORIGINAL_NUM: 33
SECTION: Physics & Climate
SLIDE_TYPE: content
SOURCE_REFS: NFV Paper, Slide 86
FIGURE_NEED: Error comparison chart: NFV vs. Godunov vs. WENO
FIGURE_ADDED: assets/figures/slide_38/figure_03_page8.png
SPEAKER_NOTES: NFV isn't just an approximation; it's beating the standard numerical methods used in engineering on accuracy.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 39: Neural Emulator Superiority


- Neural networks trained on low-fidelity data can outperform solvers
- Emulators learn implicit regularization dynamics
- Better error accumulation properties than training data
- Challenges assumption that emulator is limited by teacher accuracy

<!--
ORIGINAL_NUM: 34
SECTION: Physics & Climate
SLIDE_TYPE: content
SOURCE_REFS: Neural Emulator Superiority Paper
FIGURE_NEED: Conceptual graph: Emulator accuracy exceeding Training Data accuracy
SPEAKER_NOTES: A counter-intuitive finding: the AI student can surpass the physics teacher by learning better generalization rules.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 40: RINO: Jet Tagging at LHC


- Renormalization Group Invariance with No Labels
- Self-supervised method for particle jet tagging
- Uses renormalization group flow as data augmentation
- Learns robust representations without labeled data

<!--
ORIGINAL_NUM: 39
SECTION: Physics & Climate
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - [RINO](https://arxiv.org/abs/2405.11210), Zichun Hao
FIGURE_NEED: LHC particle collision diagram
SPEAKER_NOTES: RINO uses deep physics principles (renormalization) to train AI, removing the need for massive labeled datasets in particle physics.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 41: PALQO: Quantum Optimization Speedup


- Physics-informed model for quantum optimization
- Achieves 30x speedup compared to conventional methods
- Reduces quantum resource costs by 90%
- Scales to tasks involving up to 40 qubits

<!--
ORIGINAL_NUM: 35
SECTION: Physics & Climate
SLIDE_TYPE: content
SOURCE_REFS: [PALQO](https://openreview.net/forum?id=j0D69KmUYQ) Paper
FIGURE_NEED: Speedup/Resource reduction bar charts (30x, 90%)
SPEAKER_NOTES: PALQO demonstrates massive efficiency gains in quantum chemistry, making large-scale quantum optimization feasible.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 42: Simulation-Based Inference (SBI) in Cosmology


- Infers parameters ($Ω_m$, $σ_8$) from weak lensing maps
- Bypasses need for analytical likelihood functions
- Handles complex baryonic feedback (gas/star physics)
- Outperforms traditional power spectrum statistics

<!--
ORIGINAL_NUM: 37
SECTION: Physics & Climate
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - Cosmology, Francois Lanus
FIGURE_NEED: Cosmological map showing dark matter distribution
SPEAKER_NOTES: We can't write the equation for the whole universe, but we can simulate it. SBI allows us to infer the laws of nature from these simulations.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 43: Theme 5: Climate Science & Earth Systems


- NeuralGCM: Hybrid AI/Physics superiority
- 24h probabilistic precipitation forecasts
- Foundation models for the planet (GENIE, DeepBiosphere)
- Causal structure in climate modeling

<!--
ORIGINAL_NUM: 42
SECTION: Physics & Climate
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 6
FIGURE_NEED: Globe visualization with weather patterns
SPEAKER_NOTES: Climate science is proving that hybrid models—combining physics with AI—are the path forward for accuracy and speed.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 44: NeuralGCM: State-of-the-Art Weather Model


- Hybrid model: Differentiable physics + Neural Networks
- Surpasses traditional ECMWF models in skill
- Generalizes better to future climates than pure AI
- Combines the best of both physics and AI approaches

<!--
ORIGINAL_NUM: 43
SECTION: Physics & Climate
SLIDE_TYPE: content
SOURCE_REFS: Slide 802, Slide 805
FIGURE_NEED: Skill comparison chart: [NeuralGCM](https://www.nature.com/articles/s41586-024-07744-y) vs. ECMWF vs. Pure AI
SPEAKER_NOTES: NeuralGCM is the poster child for hybrid AI. It uses physics for the big picture and AI for the messy details, beating both pure physics and pure AI.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 45: GENIE: Climate Foundation Model


- Generative Foundation Model for Automated Climate Science
- Multimodal self-supervised pre-training
- Reinforcement learning with world feedback
- Enables 'what-if' scenario creation and causal inference

<!--
ORIGINAL_NUM: 46
SECTION: Physics & Climate
SLIDE_TYPE: content
SOURCE_REFS: Slide 284, [GENIE](https://github.com/google-deepmind/genie-2)
FIGURE_NEED: Architecture diagram of GENIE
SPEAKER_NOTES: GENIE is the 'GPT' of climate. It allows scientists to ask complex questions about future climate scenarios.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 46: MetNet-3 & Precipitation Forecasting


- Up to 24 hours of probabilistic rain forecasts
- Deep Learning outperforms operational models in 89% of cases
- High-resolution temporal and spatial prediction
- Direct application to flood warning and agriculture

<!--
ORIGINAL_NUM: 44
SECTION: Physics & Climate
SLIDE_TYPE: content
SOURCE_REFS: Slide 11, Weather4cast
FIGURE_NEED: Precipitation map comparison: Forecast vs. Actual
SPEAKER_NOTES: For immediate weather impact, [MetNet-3](https://arxiv.org/abs/2306.06079) is leading. 24-hour probabilistic rain forecasts are critical for real-world decision making.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 47: OmniCast: Latent Diffusion for Weather


- Masked latent diffusion model for long-term forecasting
- Learns joint distribution of future states
- Avoids error accumulation common in autoregressive models
- Maintains accuracy beyond the 10-day barrier

<!--
ORIGINAL_NUM: 45
SECTION: Physics & Climate
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - [OmniCast](https://arxiv.org/abs/2410.12756), Tung Nguyen
FIGURE_NEED: Graph showing error rates over time (1-14 days)
SPEAKER_NOTES: OmniCast solves the 'blurring' problem. By predicting the whole future trajectory at once, it stays sharp beyond 10 days.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 48: DeepBiosphere & Imageomics


- Foundation model for mapping species across space/time
- Trained on citizen science data (iNaturalist)
- Tracks community changes (e.g., post-wildfire recovery)
- Extracts biological traits directly from images

<!--
ORIGINAL_NUM: 47
SECTION: Physics & Climate
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - [DeepBiosphere](https://arxiv.org/abs/2410.17330), Imageomics
FIGURE_NEED: Map showing species distribution changes over time
SPEAKER_NOTES: We are monitoring the planet's biodiversity in real-time. DeepBiosphere turns millions of photos into a global sensor network.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 49: Automating Discovery with Agents


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Autonomous Agents
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 50: Theme 6: Autonomous Science & Agents


- The AI Scientist: Generating peer-reviewed papers
- AI-Researcher: End-to-end discovery pipeline
- Recursive self-improvement and open-endedness
- Physics Supernova: Olympiad-level reasoning

<!--
ORIGINAL_NUM: 49
SECTION: Autonomous Agents
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 5
FIGURE_NEED: Robot/AI icon writing a paper
SPEAKER_NOTES: This is the most futuristic theme. AI is no longer just a tool; it is becoming the scientist itself.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 51: Case Study: The First Fully Autonomous AI Scientist


- Generates ideas, runs experiments, writes manuscripts
- Conducts own peer review and refinement
- Achieved 55th percentile at ICLR workshop peer review
- Open-source system for automated discovery

<!--
ORIGINAL_NUM: 50
SECTION: Autonomous Agents
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Slide 383, Sakana AI
FIGURE_NEED: Process flow: Idea -> Code -> Experiment -> Paper -> Review
SPEAKER_NOTES: The [AI Scientist](https://github.com/SakanaAI/AI-Scientist) wrote papers that passed blind peer review. It beat 55% of human submissions. This is a watershed moment.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 52: AI-Researcher: Autonomous Innovation


- Fully autonomous research system
- Orchestrates literature review to manuscript preparation
- Approaches human-level quality in implementation
- Validated on Scientist-Bench benchmarks

<!--
ORIGINAL_NUM: 51
SECTION: Autonomous Agents
SLIDE_TYPE: content
SOURCE_REFS: [AI-Researcher](https://arxiv.org/abs/2505.18705) Paper, Slide 28
FIGURE_NEED: Comparison of AI-Researcher output vs. Human output
SPEAKER_NOTES: AI-Researcher takes it a step further, orchestrating the entire pipeline with minimal human intervention.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 53: Lab-in-the-Loop Automation


- Integration of AI agents with physical lab equipment
- Closed-loop: Hypothesis -> Robot Experiment -> Data -> Update
- Essential for validating generative designs
- Examples: LabOS, CRISPR-GPT, Self-driving labs

<!--
ORIGINAL_NUM: 55
SECTION: Autonomous Agents
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - Lab-in-the-Loop
FIGURE_NEED: Cycle diagram: AI -> Robot -> Data -> AI
SPEAKER_NOTES: The loop is closed. AI designs, robots execute, AI learns. This cycle is the engine of modern automated science.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 54: Multi-Agent Scientific Discovery


- Self-organizing networks of heterogeneous agents
- Explore vast hypothesis spaces iteratively
- Accumulate and share knowledge autonomously
- Scientific progress emerges from networks, not individuals

<!--
ORIGINAL_NUM: 54
SECTION: Autonomous Agents
SLIDE_TYPE: content
SOURCE_REFS: Slide 26, AI4NextG
FIGURE_NEED: Network graph of communicating agents
SPEAKER_NOTES: Science is a team sport. Multi-agent systems simulate the collective intelligence of a research lab.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 55: Physics Supernova & Olympiad Reasoning


- Agentic system achieved gold medal level in Physics Olympiad
- Ranks among elite human performers in theory
- Demonstrates deep reasoning capabilities beyond pattern matching
- Proof of concept for high-level scientific thought

<!--
ORIGINAL_NUM: 52
SECTION: Autonomous Agents
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - Physics Supernova
FIGURE_NEED: Medal icon or rank comparison chart
SPEAKER_NOTES: Solving Olympiad problems requires deep, multi-step reasoning. Physics Supernova proves agents can think like elite physicists.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 56: Recursive Self-Improvement


- Darwin Gödel Machine: AI improving its own capabilities
- Automatic Design of Agentic Systems (ADAS)
- Open-endedness: Continual generation of novel solutions
- The next wave: AI-GAs (Genetic Algorithms)

<!--
ORIGINAL_NUM: 53
SECTION: Autonomous Agents
SLIDE_TYPE: content
SOURCE_REFS: Slide 392, Darwin Gödel
FIGURE_NEED: Loop diagram showing AI improving AI
SPEAKER_NOTES: We are entering the era of recursive improvement. AI systems that design better AI systems, accelerating progress exponentially.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 57: Navigating Patterns and Risks


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Patterns & Risks
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 58: The Geometric Debate: Equivariance vs. Scalability


- Equivariant (Tess Smidt): Hard-coded symmetry guarantees data efficiency
- Unconstrained (Michele Ceriotti): Implicit learning offers speed
- Test-time augmentation allows unconstrained models to compete
- Trade-off between physical rigor and computational scalability

<!--
ORIGINAL_NUM: 19
SECTION: Patterns & Risks
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - Debate, Slide 242
FIGURE_NEED: Split screen graphic: 'Strict Symmetry' vs. 'Data Driven Learning'
SPEAKER_NOTES: A key theoretical debate: do we force physics into the model, or let the model learn the physics from massive data? Both approaches have merit.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 59: Biosecurity: The Dual-Use Risk


- Models fine-tuned on small datasets can generate pathogens
- Generated variants evade sequence-based screening with less than 10% similarity
- GeneBreaker: Watermarking for biological provenance
- Urgent need for safeguards in generative biology

<!--
ORIGINAL_NUM: 31
SECTION: Patterns & Risks
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - Biosecurity, GeneBreaker
FIGURE_NEED: Warning icon or graphic showing 'wild type' vs. 'engineered' variant
SPEAKER_NOTES: This is the dark side. The same tools that cure disease can design pathogens. Watermarking and detection are now critical research areas.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 60: Meta-Analysis: Physics is Pre-Paradigmatic


- High fragmentation with 13+ distinct neural network architectures
- Resembles NLP circa 2015 (pre-Transformer)
- Explicit search for an '[AlphaFold](https://github.com/google-deepmind/alphafold) moment' in physics
- Lack of unified benchmarks hinders convergence

<!--
ORIGINAL_NUM: 40
SECTION: Patterns & Risks
SLIDE_TYPE: content
SOURCE_REFS: Meta-Analysis, ML4PS Workshop
FIGURE_NEED: Chart showing fragmentation of model architectures in physics papers
SPEAKER_NOTES: Physics AI is messy right now. Everyone has their own architecture. The field is waiting for its 'Transformer' moment.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 61: The Search for Convergence


- What could the [AlphaFold](https://github.com/google-deepmind/alphafold) moment be for fundamental physics?
- Panel Discussion: Paradigm-shifts in particle / astro / accelerator physics
- The field seeks a unifying architecture to drive rapid progress

<!--
ORIGINAL_NUM: 41
SECTION: Patterns & Risks
SLIDE_TYPE: quote
SOURCE_REFS: ML4PS Workshop, Slide 340
FIGURE_NEED: None
SPEAKER_NOTES: This quote from the workshop captures the zeitgeist. The community knows a breakthrough is coming and is actively looking for it.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 62: Future of Climate Modeling


- Will AI surpass physics? Yes, with causal structure
- Requires hybrid mix of physics and AI components
- AI agents needed to modernize legacy computational code
- Focus on 'Digital Twins' for scenario planning

<!--
ORIGINAL_NUM: 48
SECTION: Patterns & Risks
SLIDE_TYPE: content
SOURCE_REFS: Slide 810, DifferLand
FIGURE_NEED: Conceptual diagram of a Digital Twin Earth
SPEAKER_NOTES: The future is causal. AI will surpass pure physics, but only if we build in the causal structures that govern the climate.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 63: Cross-Cutting Theme: Geometric Deep Learning


- Scientific data lives on sparse, high-dimensional manifolds
- Geometry-aware models (Equivariant NNs) are superior
- Essential for 3D molecules, proteins, and physics
- Key differentiator from generic LLM approaches

<!--
ORIGINAL_NUM: 58
SECTION: Patterns & Risks
SLIDE_TYPE: content
SOURCE_REFS: Exhaustive Summary - Geometric, Smita Krishnaswamy
FIGURE_NEED: Visual of a manifold or geometric structure
SPEAKER_NOTES: Science happens in 3D space. Models that understand geometry and symmetry are winning over generic text-based models.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 64: The Industrialization of Discovery


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Future Strategy
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 65: Can AI Automate All of Science?


- Science is the ultimate open-ended domain
- Workshop consensus: Yes, eventually!
- Requires solving open-endedness and autonomy
- Shift from human-led to AI-led discovery

<!--
ORIGINAL_NUM: 56
SECTION: Future Strategy
SLIDE_TYPE: content
SOURCE_REFS: Slide 379, AI4Science Workshop
FIGURE_NEED: Graphic representing the 'frontier' of science expanding
SPEAKER_NOTES: The consensus is shifting. The question is no longer 'if' AI can automate science, but 'when' and 'how'.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 66: Synthesis & Future Directions


- Cross-cutting themes: Geometry and Data
- Strategic implications for investment
- The industrialization of discovery
- Final takeaways

<!--
ORIGINAL_NUM: 57
SECTION: Future Strategy
SLIDE_TYPE: section
SOURCE_REFS: Meta-Analysis, Key Takeaways
FIGURE_NEED: Abstract synthesis graphic
SPEAKER_NOTES: Let's bring it all together. What does this mean for the future of the field?
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 67: Strategic Implications & Investment


- Physics is pre-paradigmatic: Opportunity for unifying architecture
- Benchmark creation is a high-leverage activity
- Hybrid AI/Physics models offer immediate ROI
- Invest in 'Lab-in-the-Loop' infrastructure

<!--
ORIGINAL_NUM: 59
SECTION: Future Strategy
SLIDE_TYPE: content
SOURCE_REFS: Meta-Analysis, Implications
FIGURE_NEED: Investment thesis checklist
SPEAKER_NOTES: For investors and strategists: the alpha is in the infrastructure—the benchmarks, the labs, and the unifying architectures.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 68: Conclusion: The Industrialization of Discovery


- AI has graduated from 'tool' to 'driver'
- Speedups are structural (years to weeks), not incremental
- Autonomous systems are producing valid, peer-reviewed science
- The future of science is generative, agentic, and automated

<!--
ORIGINAL_NUM: 60
SECTION: Future Strategy
SLIDE_TYPE: content
SOURCE_REFS: Executive Summary, Key Takeaways
FIGURE_NEED: Inspirational image of the future lab
SPEAKER_NOTES: We are witnessing the industrialization of scientific discovery. The pace of innovation is about to accelerate beyond anything we've seen before.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

<!-- SANITY_CHECK: 2026-02-07T05:29:00.462033 -->
<!-- QUALITY: needs_fixes -->
<!-- ISSUES_FIXED: 9 -->
<!-- SLIDES_REMOVED: 0 -->

<!-- Hyperlinks enriched (hybrid): 2026-02-07T05:36:58.233146 -->
<!-- Dictionary links: 4, Agent links: 25, Total: 29 -->

<!-- Images added: 2026-02-07T08:19:00.037236 -->
