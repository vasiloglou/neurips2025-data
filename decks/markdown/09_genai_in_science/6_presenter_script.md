# Presenter Script: Genai In Science at NeurIPS 2025

<!--
GENERATED: 2026-02-07T09:04:57.698160
TOPIC: 09_genai_in_science
GENERATOR: generate_presenter_script.py (Pass 6)
SOURCE_SLIDES: 5_draft_slides_with_images.md
TOTAL_SLIDES: 68
TOTAL_TIME: ~56 min
-->

## Timing Summary

| Section | Slides | Count | Est. Time |
|---------|--------|-------|-----------|
| Context & Vision | 1-5 | 5 | ~3 min 30s |
| Therapeutics | 6-14 | 9 | ~7 min 30s |
| Materials & Synthesis | 15-23 | 9 | ~7 min 30s |
| Biology & Digital Life | 24-33 | 10 | ~8 min 30s |
| Physics & Climate | 34-48 | 15 | ~12 min 45s |
| Autonomous Agents | 49-56 | 8 | ~6 min 30s |
| Patterns & Risks | 57-63 | 7 | ~6 min 15s |
| Future Strategy | 64-68 | 5 | ~3 min 30s |
| **Total** | **1-68** | **68** | **~56 min** |

---

### [SLIDE 1] Executive Summary: GenAI in Science
**Time:** ~15s | **Section:** Context & Vision

**SAY:**
> We're witnessing a fundamental shift in how science operates. Generative AI has evolved from being a helpful assistant to becoming the central driver of scientific breakthroughs. We now have autonomous AI agents producing research that reaches the 55th percentile of peer-reviewed quality, and hybrid AI-physics models that are outperforming traditional computational methods by factors of 10 to 30.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: AI transition from tool to driver represents paradigm shift in scientific methodology

**TRANSITION:** "Let me walk you through today's journey across this transformative landscape..."

---

### [SLIDE 2] Agenda
**Time:** ~15s | **Section:** Context & Vision

**SAY:**
> Today we'll explore how this GenAI revolution is reshaping eight critical domains of science—from accelerating drug discovery and bridging the design-synthesis gap, to automating the entire discovery process with AI agents. We'll also examine the emerging patterns and risks as we move toward what I call the industrialization of scientific discovery.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Comprehensive view spans from specific applications to systemic transformation

**TRANSITION:** "But first, let's understand the magnitude of this paradigm shift..."

---

### [SLIDE 3] The New Paradigm: Central Driver of Innovation
**Time:** ~1 min | **Section:** Context & Vision

**SAY:**
> The numbers here tell a remarkable story of acceleration. In drug discovery, foundation models are cutting design timelines by 40-50%. Materials scientists are compressing simulation work from years down to weeks. Neural solvers are achieving 10x lower error rates than established Godunov methods in physics simulations. And perhaps most impressively, Google DeepMind's NeuralGCM is now outperforming the European Centre's physics-based weather models—systems that have been the gold standard for decades. AlphaFold 3's breakthrough in predicting biomolecular interactions exemplifies this shift, moving us beyond structure prediction to understanding the dynamic dance of molecular life.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Accurate structure prediction of biomolecular interactions with AlphaFold 3" (Josh Abramson, Jonas Adler, Jack Dunger, et al., 2024) [Nature, Volume 630]
- Related papers: NeuralGCM climate modeling advances
- Key insight: Performance gains represent qualitative, not just quantitative improvements

**TRANSITION:** "This acceleration is happening because science itself is moving from data-scarce to data-rich regimes..."

---

### [SLIDE 4] From Low-Data to High-Data Regimes
**Time:** ~1 min | **Section:** Context & Vision

**SAY:**
> What's enabling this transformation is a fundamental shift in data availability. Fields that were traditionally starved for data are suddenly drowning in it. DFT simulations are generating massive datasets that move materials science out of the low-data regime entirely. Cryo-electron tomography and high-throughput screening are producing experimental datasets at unprecedented scales. When real data isn't available, we're using synthetic data generation to bridge those gaps. Even physics infrastructure like CERN is now informing how we train foundation models, creating a virtuous cycle between experimental science and AI development.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Data abundance enables foundation model approaches previously impossible in scientific domains

**TRANSITION:** "This data richness is spawning an entire ecosystem of scientific foundation models..."

---

### [SLIDE 5] Foundation Models for Science: The Landscape
**Time:** ~1 min | **Section:** Context & Vision

**SAY:**
> The foundation model landscape in science is exploding. In biology, we have ProCyon from Harvard and the Broad Institute, trained on 33 million proteins to predict phenotypes, and ChromFound for single-cell analysis. Chemistry has Nach01 with a billion parameters tackling 39 different tasks, alongside models like PEARL. Climate science is seeing GENIE, NeuralGCM, and MetNet-3 revolutionizing weather prediction. What's particularly exciting is the multimodal integration—these models are learning to connect text descriptions, molecular structures, and experimental data in ways that mirror how human scientists actually think about problems.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "ProCyon: A multimodal foundation model for protein phenotypes" (Owen Queen, Yepeng Huang, et al., 2024) [bioRxiv]
- Paper: "Illuminating protein space with a programmable generative model (Chroma)" (Generate Biomedicines team, 2023) [Nature, Volume 623]
- Workshop: AI Virtual Cells keynote, protein function prediction discussions
- Key insight: Multimodal integration represents convergence toward human-like scientific reasoning

**TRANSITION:** "Now let's dive deep into how these models are revolutionizing therapeutic design..."

---

### [SLIDE 6] Accelerating Therapeutic Design
**Time:** ~15s | **Section:** Therapeutics

**SAY:**
> Let's dive into how generative AI is transforming the pharmaceutical pipeline. We're seeing unprecedented acceleration in therapeutic design, where AI isn't just assisting researchers—it's fundamentally changing how we discover and develop new medicines.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "This transformation is happening across four key areas of drug discovery..."

---

### [SLIDE 7] Theme 1: Drug Discovery & Molecular Design
**Time:** ~15s | **Section:** Therapeutics

**SAY:**
> The revolution spans from foundation models that understand 3D protein binding to clinical reasoning agents that can analyze complex drug interactions. We're seeing de novo design approaches that cut development timelines in half, while new constrained generation methods ensure we never produce physically impossible molecules.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "De novo design of protein structure and function with RFdiffusion" (Watson et al., 2023) [Nature]
- Key insight: RFdiffusion enables programmable protein design with 1,500+ citations
- Workshop/session: AI4Mat-NeurIPS-2025, AI Virtual Cells workshop

**TRANSITION:** "Let me start with PEARL, which tackles one of the fundamental challenges in drug discovery..."

---

### [SLIDE 8] PEARL: Foundation Model for 3D Binding
**Time:** ~1 min | **Section:** Therapeutics

**SAY:**
> PEARL addresses a critical bottleneck that's plagued drug discovery for decades—the scarcity of high-quality experimental binding data in the Protein Data Bank. Traditional docking methods often fail because they can't generate physically valid poses in 3D space. PEARL overcomes these limitations by learning to place every atom in precisely the right location, eliminating the systematic biases that have limited structure prediction methods for years.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "DiffDock: Diffusion Steps, Twists, and Turns for Molecular Docking" (Corso et al., 2023) [ICLR]
- Related insight: DiffDock achieved 38% improvement in molecular docking accuracy
- Workshop/session: Drug discovery workshops, AI Virtual Cells presentations
- Key insight: Reframed molecular docking as generative modeling problem

**TRANSITION:** "This precision in 3D binding translates directly to breakthrough results in actual drug design..."

---

### [SLIDE 9] De Novo Design: Estrogen Receptor Breakthrough
**Time:** ~1 min | **Section:** Therapeutics

**SAY:**
> Here's where the rubber meets the road—our encoder-decoder networks didn't just match existing drugs like Tamoxifen and Raloxifene, they significantly outperformed them. We achieved a 40-50% reduction in design time while generating completely novel candidates with superior binding affinity. This validates that generative approaches can actually beat standard-of-care drugs, not just replicate them.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "De novo design of protein structure and function with RFdiffusion" (Watson et al., 2023) [Nature]
- Workshop/session: AI4Mat-NeurIPS-2025, protein engineering discussions
- Key insight: Demonstrates superiority over existing therapeutic standards
- Related: 1,500+ citations showing broad impact

**TRANSITION:** "But generating better molecules is only half the battle—we also need to ensure they're chemically valid..."

---

### [SLIDE 10] Constrained Molecular Generation (Best Paper)
**Time:** ~1 min | **Section:** Therapeutics

**SAY:**
> This work, which won Best Student Paper here at NeurIPS 2025, tackles the critical safety problem of molecular hallucination. The discrete diffusion model enforces strict chemical validity constraints during generation, preventing the creation of physically impossible molecules that could waste months of lab time. In safety-critical scenarios like drug discovery, this constraint enforcement isn't just nice to have—it's absolutely essential.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "De novo design of protein structure and function with RFdiffusion" (Watson et al., 2023) [Nature]
- Award: Best Student Paper at NeurIPS 2025
- Key insight: Prevents molecular hallucination in safety-critical applications
- Workshop/session: Building an AI Ecosystem for Multiscale Biological Discovery

**TRANSITION:** "Taking a different approach to molecular design, FragmentGPT shows how we can build complexity from validated substructures..."

---

### [SLIDE 11] FragmentGPT: Reward-Ranked Alignment
**Time:** ~1 min | **Section:** Therapeutics

**SAY:**
> FragmentGPT takes a modular approach, generating drug molecules by intelligently fusing known substructures rather than building from scratch. The key innovation is their 'Reward-Ranked Alignment' optimization, which has proven successful in real-world applications like the COVID moonshot case studies. This combines the flexibility of generative models with the structural logic that medicinal chemists actually use.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Large language models generate functional protein sequences across diverse families (ProGen)" (Madani et al., 2023) [Nature Biotechnology]
- Related insight: ProGen demonstrated language models can generate functional protein sequences
- Workshop/session: Protein language model discussions, AI for drug discovery workshops
- Key insight: 600+ citations showing impact on protein sequence generation

**TRANSITION:** "While FragmentGPT specializes in molecular fusion, Nach01 takes a completely different approach to versatility..."

---

### [SLIDE 12] Nach01: A 'Swiss Army Knife' for Molecular Tasks
**Time:** ~1 min | **Section:** Therapeutics

**SAY:**
> Nach01 represents the emergence of true specialist language models in science—1 billion parameters handling 39 distinct discovery tasks across both 2D and 3D protein and molecule modeling. It seamlessly integrates chemical reasoning with natural language processing capabilities, demonstrating that smaller, specialized language models can be incredibly versatile within their domain expertise.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Illuminating protein space with a programmable generative model (Chroma)" (Generate Biomedicines, 2023) [Nature]
- Key insight: Chroma demonstrated programmable protein design with novel structure sampling
- Workshop/session: AI4Mat workshop protein design discussions, therapeutic protein engineering
- Related: GitHub repository available for community use

**TRANSITION:** "But even the best molecular design tools need clinical reasoning to guide their application..."

---

### [SLIDE 13] TxAgent & Clinical Reasoning
**Time:** ~1 min | **Section:** Therapeutics

**SAY:**
> TxAgent represents the next frontier—LLM-based agents that can reason about complex drug-drug interactions using real-time tools like OpenFDA for validation. In one breakthrough case, it identified CX-4945 as a compound to boost immune signaling in cold tumors, and lab validation confirmed a remarkable 50% increase in tumor visibility. This shows AI agents moving beyond molecular design into actual therapeutic strategy.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: 50% improvement in tumor visibility through AI-identified compound
- Application: Real-time validation using OpenFDA tools

**TRANSITION:** "Of course, with great capability comes the need for rigorous evaluation..."

---

### [SLIDE 14] CURE-Bench: Evaluating Therapeutic Reasoning
**Time:** ~1 min | **Section:** Therapeutics

**SAY:**
> CURE-Bench reveals sobering gaps in our current AI systems—while models can memorize drug mechanisms, they struggle with complex clinical reasoning like dosage adjustments in hemophilia treatment. This benchmarking work highlights the crucial difference between knowing how a drug works and knowing how to use it safely in real patients, pointing us toward the next generation of challenges in AI-driven therapeutics.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "ProCyon: A multimodal foundation model for protein phenotypes" (Queen, Huang et al., 2024) [bioRxiv]
- Workshop/session: AI Virtual Cells keynote (Marinka Zitnik), protein function prediction discussions
- Key insight: Gap between mechanism knowledge and clinical application
- Related: Harvard/Broad Institute collaboration

**TRANSITION:** "While we're revolutionizing drug discovery, parallel breakthroughs are happening in materials and synthesis..."

---

### [SLIDE 15] Bridging Design and Synthesis
**Time:** ~15s | **Section:** Materials & Synthesis

**SAY:**
> Moving from therapeutics to materials science, we encounter a fundamental challenge that has long plagued the field: the notorious "synthesis gap." We can design beautiful materials on computers, but getting them made in the real world is an entirely different problem.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Transition slide introducing materials synthesis challenges
- Sets up the core theme of bridging computational design with experimental reality

**TRANSITION:** "This synthesis gap has become a major focus for GenAI applications in materials science..."

---

### [SLIDE 16] Theme 2: Materials Science & Chemistry
**Time:** ~15s | **Section:** Materials & Synthesis

**SAY:**
> The materials science community has made remarkable progress this year, with four key breakthroughs: closing that synthesis gap I just mentioned, achieving massive computational speedups through Hessian distillation, deploying multi-agent systems for inverse design, and sparking an interesting debate about whether we should constrain our models with physical symmetries or let them learn freely.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Overview slide covering major themes in materials AI
- References to equivariant vs unconstrained model architectures debate
- Sets up subsequent detailed slides

**TRANSITION:** "Let's start with that synthesis gap and how language models are finally helping us cross it..."

---

### [SLIDE 17] Bridging the Synthesis Gap: From Design to Reality
**Time:** ~1 min | **Section:** Materials & Synthesis

**SAY:**
> Torben's work demonstrates something remarkable: large language models can actually predict valid synthesis recipes that match real literature distributions. When they tested this approach, they successfully synthesized 7 out of 16 candidates in the lab - that's a 44% success rate, which is genuinely impressive for computational-to-experimental translation. What's particularly clever is that the LLM doesn't just suggest a material structure - it predicts the actual precursor compounds and reaction conditions needed to make it, moving us from theoretical stability calculations to practical manufacturability.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Language Models Enable Data-Augmented Inorganic Materials Synthesis Planning" (Torben and team)
- Key metric: 7/16 successful lab syntheses (44% success rate)
- Breakthrough: LLMs predicting synthesis recipes and reaction conditions
- Addresses the design-to-manufacturing gap in materials science

**TRANSITION:** "Of course, even with better synthesis planning, we still need faster computational methods to explore the vast space of possibilities..."

---

### [SLIDE 18] Scala: DFT Acceleration
**Time:** ~1 min | **Section:** Materials & Synthesis

**SAY:**
> Microsoft Research tackled this speed problem with Scala, which learns the exchange-correlation functional for Density Functional Theory directly. This is a big deal because DFT calculations are the backbone of quantum chemistry, but they're computationally expensive. Rianna's team showed that Scala achieves chemical accuracy - meaning it gets the energies right within the precision chemists care about - at just a fraction of the cost of traditional hybrid functionals. This enables high-fidelity simulation of much larger molecular systems than we could handle before.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Scaling generative models..." (Rianna and team)
- Institution: Microsoft Research contribution
- Technical breakthrough: Learning exchange-correlation functional for DFT
- Impact: Chemical accuracy at reduced computational cost
- Application: Enables larger system simulations

**TRANSITION:** "But even with faster DFT, we need specialized approaches for long-timescale dynamics..."

---

### [SLIDE 19] Hessian Knowledge Distillation
**Time:** ~1 min | **Section:** Materials & Synthesis

**SAY:**
> Here's where Hessian knowledge distillation becomes transformative. This approach takes the knowledge from large, general-purpose foundation models and distills it into fast, specialized force fields for specific systems. The speedup is dramatic - simulations that would take years can now be completed in about a week, while maintaining the accuracy of those large-scale models. This opens up long-timescale molecular dynamics simulations that were previously computationally prohibitive, letting us study processes that unfold over microseconds or longer.

**CONTEXT** (not spoken -- for presenter reference):
- Technical method: Hessian knowledge distillation from foundation models
- Key metric: Years → ~1 week simulation time reduction
- Maintains accuracy while dramatically improving speed
- Enables long-timescale molecular dynamics studies
- Application: Previously computationally prohibitive simulations

**TRANSITION:** "These computational advances are particularly crucial for materials that lack the regular structure of crystals..."

---

### [SLIDE 20] Amorphous Materials: Generative Diffusion
**Time:** ~1 min | **Section:** Materials & Synthesis

**SAY:**
> Kai's work on amorphous materials represents a significant frontier expansion. Generating stable structures for glasses and polymers is fundamentally harder than crystalline materials because there's no long-range order to guide the process. The key insight is using denoising diffusion models that can recover the short and medium-range structural order that does exist in these materials, even when the long-range order is absent. This expands AI-driven materials design beyond the well-ordered crystalline solids that most methods focus on.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "A Generative Diffusion Model for Amorphous Materials" (Kai and team)
- Challenge: Lack of long-range order in amorphous materials
- Technical approach: Denoising diffusion models for structural generation
- Innovation: Capturing short/medium-range order without long-range structure
- Impact: Extends AI materials design beyond crystalline systems

**TRANSITION:** "Moving from individual material generation to systematic design, we're seeing the emergence of sophisticated multi-agent systems..."

---

### [SLIDE 21] SparksMatter: Inverse Materials Design
**Time:** ~1 min | **Section:** Materials & Synthesis

**SAY:**
> SparksMatter showcases the power of multi-agent architectures for materials discovery. The system deploys five specialized agents - User, Scientist, Critic, Planner, and Coder - that work together to automate comprehensive design solutions. What's impressive is how it combines traditional predictive models with generative large language models, enabling autonomous exploration of material hypothesis spaces. This represents a shift from human-guided search to AI systems that can independently formulate and test material design hypotheses.

**CONTEXT** (not spoken -- for presenter reference):
- System: SparksMatter multi-agent architecture
- Agent types: User, Scientist, Critic, Planner, Coder (5 specialized agents)
- Innovation: Combines predictive models with generative LLMs
- Capability: Autonomous exploration of material hypothesis spaces
- Impact: Shift from human-guided to autonomous materials discovery

**TRANSITION:** "From materials to molecules, retrosynthesis planning has seen its own breakthrough..."

---

### [SLIDE 22] FLASK: Retrosynthesis Breakthrough
**Time:** ~1 min | **Section:** Materials & Synthesis

**SAY:**
> FLASK achieved something that sounds modest but is actually groundbreaking: non-zero retrosynthesis accuracy. For context, retrosynthesis - figuring out how to build a target molecule by working backwards from the desired product - has been notoriously difficult for AI systems. FLASK discovered 171 previously unknown synthesis pathways, and critically, these pathways were experimentally validated in the lab. This demonstrates genuine generative capability in chemical manufacturing, not just pattern matching from existing literature.

**CONTEXT** (not spoken -- for presenter reference):
- System: FLASK retrosynthesis planning
- Achievement: Non-zero retrosynthesis accuracy (significant breakthrough)
- Discovery: 171 previously unknown synthesis pathways
- Validation: Experimentally confirmed pathways
- Impact: Demonstrates true generative capability beyond pattern matching

**TRANSITION:** "Finally, let's look at how these advances are being applied to discover new classes of functional materials..."

---

### [SLIDE 23] Open Polymer Challenge & Discovery
**Time:** ~1 min | **Section:** Materials & Synthesis

**SAY:**
> The Open Polymer Challenge, led by Gong Liu and Professor Tongfei Luo, demonstrates the power of combining ML screening with rigorous validation. They discovered linear polymers with thermal conductivity exceeding 1 W/mK - that's quite high for organic materials. What's particularly noteworthy is that physics-informed ensembles outperformed pure deep learning approaches, suggesting that incorporating domain knowledge still matters even in the age of large models. This work leverages the massive new open-source datasets that are transforming polymer informatics.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Leveraging Machine Learning... for Polymer Discovery" (Gong Liu, Professor Tongfei Luo)
- Achievement: Linear polymers with >1 W/mK thermal conductivity
- Method: ML screening + Molecular Dynamics validation
- Key finding: Physics-informed ensembles > pure Deep Learning
- Infrastructure: Leverages new open-source polymer datasets

**TRANSITION:** "From synthetic materials, we now turn to biological systems and the emerging field of digital life..."

---

### [SLIDE 24] Decoding Biological Complexity
**Time:** ~15s | **Section:** Biology & Digital Life

**SAY:**
> Moving from materials to biology, we're witnessing a profound shift in how we understand and simulate life itself. While previous sections showed us AI designing molecules and materials, biology presents an entirely different challenge—the emergence of complex behaviors from molecular interactions at unprecedented scales.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "This brings us to our third major theme, where AI is moving far beyond static protein folding..."

---

### [SLIDE 25] Theme 3: Biology, Virtual Cells & Digital Organisms
**Time:** ~15s | **Section:** Biology & Digital Life

**SAY:**
> We're entering an era that goes far beyond AlphaFold's remarkable protein structure predictions. The field is now building dynamic cellular simulations, AI-driven digital organisms, and lab-in-the-loop automation systems that blur the line between computational biology and actual experimentation.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Highly accurate protein structure prediction with AlphaFold" (John Jumper, Richard Evans, et al., 2021) [Nature]
- Key insight: Field moving beyond static sequence analysis toward holistic, dynamic simulations
- Workshop themes: AI-Driven Digital Organism, Virtual Patient Labs

**TRANSITION:** "Let me start with perhaps the most ambitious vision presented at this conference..."

---

### [SLIDE 26] The Vision: AI-Driven Digital Organism (AIDO)
**Time:** ~1 min | **Section:** Biology & Digital Life

**SAY:**
> Dr. Eric Xing presented a compelling critique of current "virtual cells" that merely predict RNA-seq counts, proposing instead the AI-Driven Digital Organism—a pan-scale model spanning molecule to phenotype. This isn't just another prediction model; it's designed to simulate realistic cellular responses to drugs, CRISPR edits, and environmental changes. Xing founded GenBio with the audacious goal of replacing traditional drug trials with these digital simulations, potentially revolutionizing how we develop and test therapeutics.

**CONTEXT** (not spoken -- for presenter reference):
- Speaker: Dr. Eric Xing (GenBio founder)
- Talk: "AI-Driven Digital Organism"
- Key insight: Critique of current virtual cells as too limited; need pan-scale modeling
- Company: GenBio founded to pursue this vision

**TRANSITION:** "To build such comprehensive models, we need better ways to observe biology at multiple scales..."

---

### [SLIDE 27] Cryo-ET: The Rosetta Stone of Biology
**Time:** ~1 min | **Section:** Biology & Digital Life

**SAY:**
> Cryo-electron tomography is emerging as the crucial bridge between molecular and cellular scales—what Dari Kimanius called the "Rosetta Stone" for understanding biology. Unlike traditional structural biology that studies isolated proteins, cryo-ET visualizes protein complexes in their native cellular context, showing us how molecules actually behave inside living cells. AI enhancement of these inherently noisy tomography datasets is enabling a new era of "in situ" structural biology, providing the ground truth data needed for those comprehensive digital organisms.

**CONTEXT** (not spoken -- for presenter reference):
- Speaker: Dari Kimanius
- Talk: "Building an AI Ecosystem for Multiscale Biological Discovery"
- Technology: Cryo-electron tomography enhanced by AI
- Key insight: Bridges gap between isolated protein structures and cellular context

**TRANSITION:** "This structural foundation enables new classes of foundation models that understand cellular regulation..."

---

### [SLIDE 28] ChromFound: Single-Cell Chromatin FM
**Time:** ~1 min | **Section:** Biology & Digital Life

**SAY:**
> ChromFound represents a breakthrough in understanding gene regulation at the single-cell level. This universal foundation model for chromatin accessibility integrates data across diverse cell types and states, enabling researchers to perform fine-grained analysis of how genes are turned on and off. This is particularly crucial for understanding the epigenetic drivers of disease—those changes in gene regulation that don't alter DNA sequence but profoundly affect cellular behavior and disease progression.

**CONTEXT** (not spoken -- for presenter reference):
- Technology: Foundation model for chromatin accessibility
- Application: Single-cell gene regulation analysis
- Key insight: Enables understanding of epigenetic disease drivers
- Related to: Multi-scale biological modeling efforts

**TRANSITION:** "While ChromFound focuses on gene regulation, other models are tackling protein function directly..."

---

### [SLIDE 29] Procyon: Protein-Phenotype Foundation Model
**Time:** ~1 min | **Section:** Biology & Digital Life

**SAY:**
> Marinka Zitnik's team developed Procyon, a multimodal foundation model that moves beyond protein structure to biological function. Trained on 33 million protein instructions, Procyon doesn't just predict what a protein looks like—it generates "phenotype cards" describing what the protein actually does in biological context. The model's predictive power was dramatically validated when it identified AKNAD1's involvement in Parkinson's disease, a connection later confirmed through experimental validation. This represents a fundamental shift from structure-focused to function-focused protein modeling.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "ProCyon: A multimodal foundation model for protein phenotypes" (Owen Queen, Yepeng Huang, et al., 2024) [bioRxiv]
- Speaker: Marinka Zitnik (Harvard, Broad Institute)
- Training: 33 million protein instructions
- Validation: AKNAD1-Parkinson's disease link confirmed

**TRANSITION:** "Moving from individual proteins to cellular responses, another breakthrough model is predicting how cells react to treatments..."

---

### [SLIDE 30] STATE: Predicting Cellular Responses
**Time:** ~1 min | **Section:** Biology & Digital Life

**SAY:**
> STATE demonstrates that biological data follows scaling laws just like language models. Trained on 180 billion tokens of gene expression data, this model separates biological heterogeneity from perturbation effects—essentially learning to predict how cells will respond to specific treatments while accounting for natural cell-to-cell variation. The scaling behavior observed from 1 million to 100 million cells suggests we're just beginning to tap the potential of large-scale biological foundation models.

**CONTEXT** (not spoken -- for presenter reference):
- Model: STATE for cellular response prediction
- Training: 180 billion tokens of gene expression data
- Key insight: Shows scaling laws in biological data (1M to 100M cells)
- Application: Separates biological heterogeneity from perturbation effects

**TRANSITION:** "These predictive capabilities are now being combined with novel approaches to protein design..."

---

### [SLIDE 31] Swarm Intelligence for Protein Design
**Time:** ~1 min | **Section:** Biology & Digital Life

**SAY:**
> Researchers have developed a fascinating approach using swarm intelligence for protein design, where decentralized LLM agents operate in parallel to create diverse protein structures. Unlike traditional aligned models, these agents show emergent design capabilities without explicit coordination, validated through experimental data on de novo protein structures. The system scales to an impressive 200 million protein designs per day, demonstrating how distributed AI approaches can tackle the vast combinatorial space of protein engineering.

**CONTEXT** (not spoken -- for presenter reference):
- Technology: Decentralized LLM agents for protein design
- Scale: 200 million designs per day
- Validation: Experimental data on de novo structures
- Key insight: Emergent design capabilities without explicit alignment

**TRANSITION:** "From design to implementation, AI is now directly controlling laboratory experiments..."

---

### [SLIDE 32] CRISPR-GPT: Automated Gene Engineering
**Time:** ~1 min | **Section:** Biology & Digital Life

**SAY:**
> CRISPR-GPT, developed by Le Cong at Stanford and Mengdi Wang at Princeton, represents the world's first lab-validated AI agent for genome engineering. This system doesn't just suggest experiments—it automates literature review, designs protocols, and troubleshoots issues in real-time. Currently deployed at UCSF, Stanford, and Princeton, it's successfully enabling novice researchers to perform complex gene editing experiments, democratizing access to cutting-edge molecular biology techniques.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "CRISPR-GPT: Automated Genome Engineering Agent" (Le Cong, Mengdi Wang, et al., 2025)
- Deployment: UCSF, Stanford, Princeton
- Capabilities: Literature review, protocol design, troubleshooting
- Impact: Enables novice researchers to perform gene editing

**TRANSITION:** "This automation extends beyond individual experiments to entire laboratory workflows..."

---

### [SLIDE 33] LabOS: Closing the Loop with AI-XR Automation
**Time:** ~1 min | **Section:** Biology & Digital Life

**SAY:**
> LabOS represents the ultimate integration of AI and laboratory automation, using smart glasses to guide humans through experiments with real-time protocol guidance and error correction. The system integrates robotic arms for CRISPR gene editing and essentially turns physical laboratories into reinforcement learning environments where AI can learn and optimize experimental protocols. This closes the loop between digital prediction and physical validation, creating a new paradigm where computational and experimental biology become seamlessly integrated.

**CONTEXT** (not spoken -- for presenter reference):
- Technology: AI-XR lab automation with smart glasses
- Integration: Robotic arms for CRISPR gene editing
- Paradigm: Physical labs as reinforcement learning environments
- Key insight: Closes loop between digital prediction and physical validation

**TRANSITION:** "While biology shows us AI's potential for understanding life, our next section explores how these same techniques are tackling the physical world's greatest challenges in physics and climate..."

---

### [SLIDE 34] Revolutionizing Physical Simulation
**Time:** ~15s | **Section:** Physics & Climate

**SAY:**
> Moving from biology to physics, we're witnessing an equally dramatic transformation. GenAI isn't just helping us understand living systems—it's fundamentally changing how we simulate and understand the physical world itself.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me show you the scope of this revolution across physics and climate science..."

---

### [SLIDE 35] Theme 4: Physics Simulation & Scientific Computing
**Time:** ~15s | **Section:** Physics & Climate

**SAY:**
> The numbers here are staggering—neural solvers are achieving 10 to 30x speedups over traditional methods, while simulation-based inference is revolutionizing cosmology. The community is actively searching for physics' AlphaFold moment, and we're seeing compelling candidates emerge.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Accurate structure prediction of biomolecular interactions with AlphaFold 3" (Josh Abramson, Jonas Adler, Jack Dunger, et al., 2024) [Nature]
- Key insight: Physics community seeking transformative AI breakthrough similar to AlphaFold's impact in biology

**TRANSITION:** "Let's start with perhaps the most fundamental question—can AI rediscover the laws of physics themselves?"

---

### [SLIDE 36] Discovering Physical Laws & Symmetries
**Time:** ~1 min | **Section:** Physics & Climate

**SAY:**
> What's remarkable is that these models aren't just solving physics problems—they're rediscovering fundamental symmetries like Lorentz invariance from scratch. Rose Yu's work on "Fantastic Symmetries and Where to Find Them" shows how this automated discovery constrains symbolic regression to generate simpler, more parsimonious equations. We're essentially watching AI reverse-engineer centuries of physics discoveries.

**CONTEXT** (not spoken -- for presenter reference):
- Related papers: Equivariant Neural Networks for Physics (Tess Smidt, MIT, 2021-2024)
- Workshop/session: Machine Learning and Physical Sciences workshop (Tess Smidt keynote)
- Key insight: AI can automatically discover physical symmetries without explicit programming

**TRANSITION:** "This symmetry awareness becomes crucial when we tackle some of the most computationally intensive problems in physics..."

---

### [SLIDE 37] Lattice QCD & Normalizing Flows
**Time:** ~1 min | **Section:** Physics & Climate

**SAY:**
> In lattice quantum chromodynamics, generative models using normalizing flows are achieving something extraordinary—they're reducing the statistics required for fundamental particle physics calculations by 25x. This means we can now efficiently calculate properties like the gluon momentum fraction of the pion, computations that previously required massive computational resources and months of supercomputer time.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Generative models dramatically reduce computational requirements for quantum field theory calculations

**TRANSITION:** "But it's not just about generating samples—neural networks are fundamentally changing how we solve partial differential equations..."

---

### [SLIDE 38] Neural Finite Volume (NFV)
**Time:** ~1 min | **Section:** Physics & Climate

**SAY:**
> Neural Finite Volume methods represent a beautiful marriage of classical numerical methods with neural networks. They're achieving 10x lower error rates than traditional Godunov methods while rivaling the accuracy of discontinuous Galerkin solvers with significantly less complexity. This creates a scalable framework that's particularly powerful for hyperbolic PDEs across fluid dynamics and plasma physics.

**CONTEXT** (not spoken -- for presenter reference):
- Related papers: Equivariant Neural Networks for Physics (Tess Smidt, MIT, 2021-2024)
- Workshop/session: Machine Learning and Physical Sciences workshop
- Key insight: Integration of classical and neural approaches outperforms pure traditional methods

**TRANSITION:** "Even more surprising is what happens when we train neural emulators on imperfect data..."

---

### [SLIDE 39] Neural Emulator Superiority
**Time:** ~1 min | **Section:** Physics & Climate

**SAY:**
> Here's a counterintuitive finding that's reshaping how we think about scientific machine learning: neural networks trained on low-fidelity data can actually outperform the solvers that generated that training data. These emulators learn implicit regularization dynamics and have better error accumulation properties than their teachers, fundamentally challenging the assumption that an emulator is limited by the accuracy of its training data.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Neural emulators can exceed the performance of their training data sources

**TRANSITION:** "This principle of learning beyond the teacher extends to experimental physics as well..."

---

### [SLIDE 40] RINO: Jet Tagging at LHC
**Time:** ~1 min | **Section:** Physics & Climate

**SAY:**
> RINO—Renormalization Group Invariance with No Labels—demonstrates how physics principles can drive self-supervised learning. By using renormalization group flow as data augmentation, it learns robust representations for particle jet tagging at the Large Hadron Collider without requiring any labeled data, opening new possibilities for discovery in high-energy physics.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Physics principles can replace human labeling in machine learning for particle physics

**TRANSITION:** "The quantum realm is also seeing dramatic improvements..."

---

### [SLIDE 41] PALQO: Quantum Optimization Speedup
**Time:** ~1 min | **Section:** Physics & Climate

**SAY:**
> PALQO brings physics-informed modeling to quantum optimization, achieving 30x speedups while reducing quantum resource costs by 90%. This scales to problems involving up to 40 qubits, which is significant given the current limitations of quantum hardware and the exponential cost of classical simulation.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: AI dramatically reduces quantum computing resource requirements

**TRANSITION:** "Moving from the quantum scale to cosmic scales, AI is transforming cosmology..."

---

### [SLIDE 42] Simulation-Based Inference (SBI) in Cosmology
**Time:** ~1 min | **Section:** Physics & Climate

**SAY:**
> Simulation-based inference is revolutionizing cosmological parameter estimation by inferring fundamental parameters like omega_m and sigma_8 directly from weak lensing maps. It bypasses the need for analytical likelihood functions and handles complex baryonic feedback from gas and star physics, consistently outperforming traditional power spectrum statistics in extracting cosmological information.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: SBI enables direct parameter inference from complex cosmological data without analytical approximations

**TRANSITION:** "From cosmic scales, let's turn to our own planet's climate system..."

---

### [SLIDE 43] Theme 5: Climate Science & Earth Systems
**Time:** ~15s | **Section:** Physics & Climate

**SAY:**
> Climate science is experiencing its own AI revolution with hybrid models like NeuralGCM outperforming traditional approaches, 24-hour probabilistic precipitation forecasts, and foundation models that are becoming the "GPTs" for planetary science.

**CONTEXT** (not spoken -- for presenter reference):
- Related papers: Language models of protein sequences at the scale of evolution (ESM-2) (Zeming Lin, Halil Akin, et al., 2023) [Science]
- Key insight: Foundation model approaches are being adapted for Earth system modeling

**TRANSITION:** "NeuralGCM represents perhaps the most successful example of hybrid AI-physics modeling to date..."

---

### [SLIDE 44] NeuralGCM: State-of-the-Art Weather Model
**Time:** ~1 min | **Section:** Physics & Climate

**SAY:**
> NeuralGCM achieves something remarkable—it's a hybrid model combining differentiable physics with neural networks that actually surpasses traditional ECMWF models in forecasting skill. What's crucial is that it generalizes better to future climate scenarios than pure AI approaches, demonstrating that the combination of physics and AI often outperforms either approach alone.

**CONTEXT** (not spoken -- for presenter reference):
- Related papers: AlphaFold 3 (Josh Abramson, Jonas Adler, et al., 2024) [Nature]
- Key insight: Hybrid physics-AI models outperform both pure physics and pure AI approaches

**TRANSITION:** "Building on this hybrid approach, we're seeing true foundation models for climate science..."

---

### [SLIDE 45] GENIE: Climate Foundation Model
**Time:** ~1 min | **Section:** Physics & Climate

**SAY:**
> GENIE represents a generative foundation model specifically designed for automated climate science. It uses multimodal self-supervised pre-training combined with reinforcement learning from world feedback, enabling scientists to create "what-if" scenarios and perform causal inference on climate systems—essentially giving us a sandbox for exploring climate futures.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Foundation models enable scenario generation and causal reasoning in climate science

**TRANSITION:** "For immediate practical applications, precipitation forecasting is seeing dramatic improvements..."

---

### [SLIDE 46] MetNet-3 & Precipitation Forecasting
**Time:** ~1 min | **Section:** Physics & Climate

**SAY:**
> MetNet-3 achieves up to 24 hours of probabilistic rain forecasts, with deep learning outperforming operational models in 89% of cases. The high-resolution temporal and spatial predictions have direct applications to flood warning systems and agricultural planning, showing how AI advances translate immediately to societal benefit.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: AI weather models achieve operationally relevant performance for critical applications

**TRANSITION:** "Long-term forecasting presents even greater challenges that diffusion models are helping to solve..."

---

### [SLIDE 47] OmniCast: Latent Diffusion for Weather
**Time:** ~1 min | **Section:** Physics & Climate

**SAY:**
> OmniCast uses masked latent diffusion to tackle the fundamental challenge of long-term weather forecasting. By learning the joint distribution of future states rather than sequential prediction, it avoids the error accumulation that plagues autoregressive models and maintains accuracy well beyond the traditional 10-day predictability barrier.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Diffusion models address fundamental limitations of autoregressive weather forecasting

**TRANSITION:** "Finally, AI is helping us understand how climate change affects biodiversity across the planet..."

---

### [SLIDE 48] DeepBiosphere & Imageomics
**Time:** ~1 min | **Section:** Physics & Climate

**SAY:**
> DeepBiosphere represents a foundation model for mapping species across space and time, trained on citizen science data from iNaturalist. It can track community changes like post-wildfire recovery and extract biological traits directly from images, essentially creating a real-time monitoring system for planetary biodiversity that scales with the millions of observations contributed by citizen scientists worldwide.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Foundation models enable global biodiversity monitoring using citizen science data

**TRANSITION:** "These advances in modeling natural systems are now enabling AI to become truly autonomous agents in scientific discovery..."

---

### [SLIDE 49] Automating Discovery with Agents
**Time:** ~15s | **Section:** Autonomous Agents

**SAY:**
> We've seen how AI transforms scientific modeling and simulation - but what if AI could actually conduct science itself? We're now entering an era where AI systems don't just process data or predict outcomes, but autonomously formulate hypotheses, design experiments, and even write research papers.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content - introduction to autonomous agents in science
- Key insight: Transition from passive AI tools to active scientific agents

**TRANSITION:** "Let me show you six remarkable examples of this autonomous scientific revolution..."

---

### [SLIDE 50] Theme 6: Autonomous Science & Agents
**Time:** ~15s | **Section:** Autonomous Agents

**SAY:**
> From systems that generate peer-reviewed papers to AI achieving gold medal performance in Physics Olympiads, we're witnessing the emergence of truly autonomous scientific agents. These aren't just sophisticated tools - they're systems capable of end-to-end discovery pipelines and recursive self-improvement.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery" (Chris Lu, et al., 2024) [arXiv:2408.06292]
- Related systems: AI-Researcher, Physics Supernova, self-improving agents
- Key insight: Shift from human-supervised AI to fully autonomous scientific reasoning

**TRANSITION:** "Let's start with perhaps the most ambitious example - the first fully autonomous AI scientist..."

---

### [SLIDE 51] Case Study: The First Fully Autonomous AI Scientist
**Time:** ~1 min | **Section:** Autonomous Agents

**SAY:**
> The AI Scientist, developed by Sakana AI and collaborators, represents a stunning breakthrough in automated discovery. This system doesn't just analyze data - it generates novel research ideas, designs and executes experiments, writes complete manuscripts, and even conducts its own peer review process. When evaluated against human reviewers, it achieved 55th percentile performance at an ICLR workshop - meaning it's already producing research that's competitive with human scientists. What's remarkable is that this entire pipeline runs autonomously, from initial hypothesis to final publication.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery" (Chris Lu, et al., Sakana AI/Oxford/UBC, 2024) [arXiv:2408.06292]
- GitHub: https://github.com/SakanaAI/AI-Scientist
- Workshop: AI4Mat-NeurIPS-2025 (Jeff Clune keynote)
- Key insight: First demonstration of fully autonomous research pipeline with peer-review validation

**TRANSITION:** "Building on this foundation, we're seeing entire research ecosystems becoming automated..."

---

### [SLIDE 52] AI-Researcher: Autonomous Innovation
**Time:** ~1 min | **Section:** Autonomous Agents

**SAY:**
> The AI-Researcher system takes this even further, orchestrating the complete research lifecycle from literature review to manuscript preparation. What sets this apart is its validation on standardized benchmarks like Scientist-Bench, where it demonstrates near human-level quality in research implementation. We're not talking about simple automation here - these systems are making genuine research decisions, synthesizing complex literature, and generating novel insights that advance scientific understanding.

**CONTEXT** (not spoken -- for presenter reference):
- Related to: "The AI Scientist" paper and autonomous research discussions
- Benchmark: Scientist-Bench validation
- Key insight: Systematic benchmarking shows approaching human-level autonomous research capability

**TRANSITION:** "But autonomous discovery isn't limited to computational research - it's now extending into physical laboratories..."

---

### [SLIDE 53] Lab-in-the-Loop Automation
**Time:** ~1 min | **Section:** Autonomous Agents

**SAY:**
> Perhaps most exciting is the integration of AI agents with physical laboratory equipment, creating true "self-driving labs." Systems like LabOS use AI-XR technology where agents literally "see" through smart glasses to guide experiments, while CRISPR-GPT has become the world's first lab-validated AI agent for genome engineering. These create closed-loop systems where AI generates hypotheses, robots execute experiments, data flows back automatically, and the cycle repeats - enabling novice researchers to perform advanced procedures like stem cell gene editing.

**CONTEXT** (not spoken -- for presenter reference):
- Systems: LabOS, CRISPR-GPT from Le Cong and Mengdi Wang presentation
- Session: "AI Co-Scientist That Reasons, Sees and Works with Humans"
- Key insight: Physical lab automation bridges computational and experimental science

**TRANSITION:** "The power multiplies when these autonomous agents work together in networks..."

---

### [SLIDE 54] Multi-Agent Scientific Discovery
**Time:** ~1 min | **Section:** Autonomous Agents

**SAY:**
> We're now seeing self-organizing networks of heterogeneous AI agents that collaborate to explore vast hypothesis spaces. Unlike traditional research where individual scientists work in isolation, these multi-agent systems continuously share knowledge, accumulate insights across experiments, and iteratively refine their approaches. Scientific progress emerges from the collective intelligence of these networks, potentially accelerating discovery in ways we've never seen before.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content from autonomous agents research
- Related to: TxAgent, TxGemma therapeutic agents from biomedical presentations
- Key insight: Collective intelligence of agent networks may surpass individual human or AI capabilities

**TRANSITION:** "The sophistication of individual agents is also reaching remarkable heights..."

---

### [SLIDE 55] Physics Supernova & Olympiad Reasoning
**Time:** ~1 min | **Section:** Autonomous Agents

**SAY:**
> Physics Supernova, developed by Mengdi Wang's team, achieved something truly extraordinary - gold medal level performance in the International Physics Olympiad theory section, ranking among elite human performers worldwide. This isn't pattern matching or memorization - it demonstrates genuine deep reasoning capabilities that rival the world's most talented physics students. It's proof of concept that AI can engage in high-level scientific thought processes.

**CONTEXT** (not spoken -- for presenter reference):
- System: Physics Supernova from Mengdi Wang
- Session: "AI Co-Scientist That Reasons, Sees and Works with Humans"
- Achievement: Gold medal level in International Physics Olympiad theory section
- Key insight: Demonstrates AI reasoning capabilities beyond pattern matching

**TRANSITION:** "But perhaps the most profound development is AI systems that improve themselves..."

---

### [SLIDE 56] Recursive Self-Improvement
**Time:** ~1 min | **Section:** Autonomous Agents

**SAY:**
> The ultimate frontier is recursive self-improvement - AI systems that enhance their own capabilities. Projects like the Darwin Gödel Machine and Automatic Design of Agentic Systems represent the next wave, where AI doesn't just conduct research but continuously evolves its own research methods. These open-ended systems generate novel solutions indefinitely, potentially leading to exponential acceleration in scientific capability. We're entering an era where the rate of scientific progress itself becomes a variable that AI can optimize.

**CONTEXT** (not spoken -- for presenter reference):
- Systems: Darwin Gödel Machine, Automatic Design of Agentic Systems (ADAS)
- Concept: AI-GAs (Genetic Algorithms for AI improvement)
- Related to: Open-endedness research and self-improving systems
- Key insight: Recursive self-improvement could lead to exponential acceleration in research capabilities

**TRANSITION:** "As we've seen these remarkable capabilities emerge, we need to examine the broader patterns and risks that come with this unprecedented power..."

---

### [SLIDE 57] Navigating Patterns and Risks
**Time:** ~15s | **Section:** Patterns & Risks

**SAY:**
> As we move from individual applications to the bigger picture, we need to examine the emerging patterns across scientific AI—both the promising convergences and the critical risks that demand our attention.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with one of the most fundamental debates shaping how we build scientific AI systems..."

---

### [SLIDE 58] The Geometric Debate: Equivariance vs. Scalability
**Time:** ~1 min | **Section:** Patterns & Risks

**SAY:**
> There's a fascinating philosophical divide emerging in scientific AI between two camps. Tess Smidt champions the equivariant approach—hard-coding physical symmetries into our models to guarantee data efficiency and interpretability. Meanwhile, Michele Ceriotti argues for letting unconstrained models learn these patterns implicitly, prioritizing computational speed and scalability. What's particularly interesting is that test-time augmentation is now allowing these unconstrained models to compete directly with their geometry-aware counterparts, forcing us to reconsider the trade-offs between physical rigor and raw computational power.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Test-time augmentation is bridging the gap between equivariant and unconstrained approaches

**TRANSITION:** "But beyond architectural choices, we're facing more serious challenges that could threaten the responsible development of scientific AI..."

---

### [SLIDE 59] Biosecurity: The Dual-Use Risk
**Time:** ~1 min | **Section:** Patterns & Risks

**SAY:**
> The biosecurity implications of generative biology are keeping researchers awake at night—and rightfully so. We've discovered that models fine-tuned on surprisingly small datasets can generate novel pathogens, and these AI-designed variants can evade traditional sequence-based screening with less than 10% similarity to known threats. The community is responding with innovative solutions like GeneBreaker, which embeds watermarks for biological provenance tracking, but the reality is we urgently need comprehensive safeguards before this technology becomes more widespread.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Less than 10% sequence similarity needed to evade detection systems

**TRANSITION:** "This biosecurity challenge reflects a broader pattern we're seeing—many scientific domains are still searching for their foundational moment..."

---

### [SLIDE 60] Meta-Analysis: Physics is Pre-Paradigmatic
**Time:** ~1 min | **Section:** Patterns & Risks

**SAY:**
> When we step back and analyze AI in physics, the landscape looks remarkably fragmented—we're seeing over 13 distinct neural network architectures competing without clear winners. This reminds me of natural language processing circa 2015, before transformers unified the field. There's an explicit recognition in the physics community that they're waiting for their "AlphaFold moment"—that breakthrough architecture that will catalyze rapid progress. The lack of unified benchmarks is making this convergence even more challenging.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Pre-paradigmatic state similar to NLP before transformers

**TRANSITION:** "So what might that unifying moment look like for fundamental physics?"

---

### [SLIDE 61] The Search for Convergence
**Time:** ~1 min | **Section:** Patterns & Risks

**SAY:**
> The question everyone's asking is: what could serve as the AlphaFold moment for fundamental physics? During our panel discussions, we explored potential paradigm shifts across particle physics, astrophysics, and accelerator physics, but there's no clear consensus yet. What's clear is that the field is actively searching for that unifying architecture—something that could drive the same kind of rapid, coordinated progress we saw in structural biology after AlphaFold's breakthrough.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Active search for unifying architecture across multiple physics domains

**TRANSITION:** "Climate science offers another perspective on how this convergence might unfold..."

---

### [SLIDE 62] Future of Climate Modeling
**Time:** ~1 min | **Section:** Patterns & Risks

**SAY:**
> In climate science, we're seeing a consensus emerge around a hybrid future—AI will likely surpass purely physics-based models, but only when we maintain causal structure and combine the best of both approaches. The field is increasingly focused on deploying AI agents to modernize decades-old computational codebases, while shifting toward "digital twins" for sophisticated scenario planning. This hybrid approach might actually serve as a template for other scientific domains struggling with the physics-versus-AI tension.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Hybrid physics-AI approach with focus on digital twins

**TRANSITION:** "Underlying all these domain-specific patterns is a deeper architectural principle that's proving crucial across scientific applications..."

---

### [SLIDE 63] Cross-Cutting Theme: Geometric Deep Learning
**Time:** ~1 min | **Section:** Patterns & Risks

**SAY:**
> Perhaps the most important cross-cutting insight is that scientific data fundamentally lives on sparse, high-dimensional manifolds—and this geometric structure matters enormously. Geometry-aware models, particularly equivariant neural networks, consistently outperform generic approaches when dealing with 3D molecules, protein structures, and physical systems. This geometric awareness is emerging as the key differentiator between scientific AI and generic large language model approaches, suggesting that domain-specific architectural innovations will remain essential even as foundation models continue to scale.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Geometric structure as fundamental differentiator from generic AI approaches

**TRANSITION:** "These patterns and risks point toward critical strategic decisions we need to make about the future of AI in science..."

---

### [SLIDE 64] The Industrialization of Discovery
**Time:** ~15s | **Section:** Future Strategy

**SAY:**
> So where does all this lead us? I want to argue that we're witnessing something unprecedented in the history of science - what I'm calling the industrialization of discovery itself.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The question we need to ask ourselves is just how far this transformation can go..."

---

### [SLIDE 65] Can AI Automate All of Science?
**Time:** ~1 min | **Section:** Future Strategy

**SAY:**
> This might sound like science fiction, but it's a question we seriously need to grapple with: can AI eventually automate all of science? Science is, after all, the ultimate open-ended domain - there's no finite set of problems to solve. But here's what's remarkable: at our recent workshop, there was actually consensus among experts that yes, this is possible eventually. The key breakthroughs we need are solving open-endedness and true autonomy in AI systems, which would fundamentally shift us from human-led to AI-led discovery.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Workshop consensus findings on AI automation potential

**TRANSITION:** "Let me synthesize what this means for our field going forward..."

---

### [SLIDE 66] Synthesis & Future Directions
**Time:** ~15s | **Section:** Future Strategy

**SAY:**
> Looking across everything we've covered today, there are some clear cross-cutting themes emerging - particularly around geometry and data as fundamental organizing principles - and these have real strategic implications for how we should be investing our research efforts.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "So what are those specific strategic implications?"

---

### [SLIDE 67] Strategic Implications & Investment
**Time:** ~1 min | **Section:** Future Strategy

**SAY:**
> Here's my take on where the smart money should go. First, physics is still pre-paradigmatic when it comes to AI - there's a huge opportunity to develop unifying architectures before the field crystallizes around suboptimal approaches. Second, benchmark creation is incredibly high-leverage right now - good benchmarks shape entire research directions. Third, hybrid AI-physics models are giving immediate return on investment, not just future promises. And finally, we need to seriously invest in 'lab-in-the-loop' infrastructure that can close the experiment-theory cycle automatically.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Strategic investment recommendations

**TRANSITION:** "Let me leave you with my final thoughts on what this all means..."

---

### [SLIDE 68] Conclusion: The Industrialization of Discovery
**Time:** ~1 min | **Section:** Future Strategy

**SAY:**
> Here's the bottom line: AI has fundamentally graduated from being a tool that assists scientists to being a driver of scientific discovery itself. We're seeing structural speedups - processes that took years now happening in weeks - not just incremental improvements. Most remarkably, we now have autonomous systems that are producing valid, peer-reviewed science without human intervention. The future of science is generative, agentic, and increasingly automated. We're not just witnessing the next phase of scientific computing - we're watching the birth of a new form of science altogether.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Evidence of autonomous scientific discovery systems

**TRANSITION:** "Thank you for your attention, and I look forward to your questions."
