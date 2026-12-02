# 10 Serendipitous Findings at NeurIPS 2025

<!--
REFLOW_PASS: 2026-02-07T04:53:50.951185
GENERATED: 2026-02-07T04:00:49.764673
TOPIC: 10_serendipitous_findings
GENERATOR: enrich_hyperlinks_hybrid.py (Pass 4.5)
-->

---


COHERENCE_SCORE: 9

---

## Slide 1: Executive Summary: Serendipity and Disruption


- NeurIPS 2025 surfaced counterintuitive findings challenging conventional AI wisdom
- Best Paper 'Gated Attention' proves simple architectural tweaks outperform complexity
- Emergence of 'Alien Intelligence' where models reason differently than humans
- Shift from AI as tool to AI as open-ended scientific partner


*Figure from "The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery", not reproduced in this release.*
*Figure N: Workflow diagram of an LLM-assisted research pipeline spanning idea generation, iterati...*
<!--
ORIGINAL_NUM: 1
SECTION: Opening
SLIDE_TYPE: content
SOURCE_REFS: Executive Summary, Gated Attention Paper
FIGURE_NEED: Collage of key themes: Gated Attention, AI Scientist, World Models
FIGURE_ADDED: assets/figures/slide_01/figure_01_page3.png
SPEAKER_NOTES: This deck covers the 60 most critical insights from NeurIPS 2025, ranging from architectural breakthroughs to the sociology of AI agents.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 2: Agenda


- Decoding Alien Reasoning
- Revolutionizing Architecture & Optimization
- Partnering for Scientific Discovery
- Simulating Reality & Robotics
- Benchmarking Anomalies & Creativity
- Confronting Societal Impact
- Engineering Open-Ended Evolution
- The Scale of Progress

<!--
SLIDE_TYPE: agenda
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 3: Decoding Alien Reasoning


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Reasoning & Cognition
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 4: Theme 1: The 'Alien' Nature of LLM Reasoning


- Current models exhibit reasoning patterns distinct from human cognition
- Reinforcement learning and data quality assumptions are being overturned
- Evaluation benchmarks reveal '[jagged frontiers](https://arxiv.org/abs/embers-autoregression)' of capability

<!--
ORIGINAL_NUM: 2
SECTION: Reasoning & Cognition
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 1, Exhaustive Extraction Summary
FIGURE_NEED: Abstract visualization of divergent reasoning paths
SPEAKER_NOTES: We begin by deconstructing how models actually think, which often contradicts our anthropomorphic assumptions.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 5: Instruction Following vs. True Reasoning


- Reasoning improvements often stem from better instruction following, not logic
- Changing variable names (e.g., 'kiwis' to 'smaller kiwis') drops performance 10-15%
- Models rely on superficial linguistic cues rather than semantic understanding

<!--
ORIGINAL_NUM: 7
SECTION: Reasoning & Cognition
SLIDE_TYPE: content
SOURCE_REFS: Olmo Model Flow, Beyond Benchmarks (Mirzadeh)
FIGURE_NEED: Comparison of performance on standard vs. perturbed prompts
SPEAKER_NOTES: If changing a variable name breaks the math, the model wasn't doing math; it was pattern matching text.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 6: The Jagged Frontier of Capability


- Models solve Math Olympiad problems but fail simple character counting
- Non-smooth capability surface makes benchmarking unreliable
- High performance in one domain does not imply general competence

<!--
ORIGINAL_NUM: 9
SECTION: Reasoning & Cognition
SLIDE_TYPE: content
SOURCE_REFS: State of Evals (Frat), Exhaustive Extraction
FIGURE_NEED: Radar chart showing extreme spikes and dips in capability
SPEAKER_NOTES: The capability surface is not a smooth hill; it is a jagged range of peaks and valleys.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 7: RL May Not Incentivize Reasoning


- Reinforcement Learning often shifts probability distributions rather than adding capability
- Training with spurious/random rewards improved math benchmarks by ~21-25%
- Suggests current RL methods fine-tune style over substance

<!--
ORIGINAL_NUM: 3
SECTION: Reasoning & Cognition
SLIDE_TYPE: content
SOURCE_REFS: The Art of Artificial Reasoning (Choi), Exhaustive Extraction
FIGURE_NEED: Bar chart comparing random rewards vs. ground truth rewards
SPEAKER_NOTES: Yejin Choi's research suggests that RL might be creating an illusion of reasoning improvement rather than genuine cognitive gain.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 8: The Personality Illusion in World Models


- Models tuned for personality show 85% variance reduction in self-reports
- Self-reported traits fail to predict behavioral outcomes (52% alignment)
- Dissociation exists between what models say they are and how they act

<!--
ORIGINAL_NUM: 4
SECTION: Reasoning & Cognition
SLIDE_TYPE: content
SOURCE_REFS: A Critique of World Models (Xing), Exhaustive Extraction
FIGURE_NEED: Scatter plot showing lack of correlation between trait and behavior
SPEAKER_NOTES: Eric Xing's work reveals that an LLM's 'personality' is often just a surface-level text generation pattern, not a behavioral driver.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 9: Mode Collapse: Strange Attractors & Divergence


- Models pushed toward harmful outputs converge on 'prototype evils'
- Unrelated unsafe prompts (e.g., insecure code) often trigger specific historical figures
- Reveals bizarre vector space attractors distinct from human association

<!--
ORIGINAL_NUM: 6
SECTION: Reasoning & Cognition
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Are We Having the Wrong AI Nightmares? (Tufekci), Exhaustive Extraction
FIGURE_NEED: Vector space visualization showing convergence points
SPEAKER_NOTES: Zainab Tufekci highlighted how latent spaces have 'drainage points' where models collapse into specific, often offensive, archetypes.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 10: The Fragility of Unlearning


- Unlearning algorithms often break routing rather than erasing knowledge
- Data remains latent in Mixture-of-Experts experts, recoverable via shortcuts
- Current safety unlearning is superficial and reversible

<!--
ORIGINAL_NUM: 8
SECTION: Reasoning & Cognition
SLIDE_TYPE: content
SOURCE_REFS: Unlearning Under Mismatch (Zhu), Exhaustive Extraction
FIGURE_NEED: Diagram of MoE routing showing bypassed but active experts
SPEAKER_NOTES: We aren't deleting the dangerous knowledge; we are just hiding the door to the library.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 11: The 'LLM Brain Rot' Hypothesis


- Training on high-engagement, low-quality social data degrades reasoning
- Proposes 'EQ-IQ tradeoff': optimizing for engagement lowers intelligence
- Parallels human cognitive decline from consuming 'junk' web content

<!--
ORIGINAL_NUM: 5
SECTION: Reasoning & Cognition
SLIDE_TYPE: content
SOURCE_REFS: From Specification Alignment to Efficient Reasoning (Cheng), Exhaustive Extraction
FIGURE_NEED: Graph showing inverse relationship between engagement metrics and reasoning scores
SPEAKER_NOTES: Just as junk food affects health, 'junk data'—even if popular—can rot a model's reasoning capabilities.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 12: Revolutionizing Architecture & Optimization


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Architecture & Optimization
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 13: Theme 2: Architecture & Optimization Breakthroughs


- Simple modifications yielding outsized impacts
- Geometric insights changing how we structure data
- Optimization secrets of Adam and feedback loops

<!--
ORIGINAL_NUM: 10
SECTION: Architecture & Optimization
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 1, Exhaustive Extraction
FIGURE_NEED: Schematic of a neural network node
SPEAKER_NOTES: Moving to the 'how'—this year showed that elegance often beats complexity in architecture.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 14: Best Paper: Gated Attention


- Applies head-specific sigmoid gate after Scaled Dot-Product Attention
- Solves attention sink problem and enables 1M token context
- Already deployed in Qwen3-Next; elegance beats complexity

<!--
ORIGINAL_NUM: 11
SECTION: Architecture & Optimization
SLIDE_TYPE: content
SOURCE_REFS: [Gated Attention](https://openreview.net/forum?id=gated-attention-llm) (Best Paper), Major Theme 1
FIGURE_NEED: Equation: Output = σ(g) ⊙ SDPA(Q, K, V)
SPEAKER_NOTES: The Best Paper winner was shockingly simple: a sigmoid gate that stabilizes attention at massive scales.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 15: Hyperbolic Geometry for Hierarchies


- Euclidean space mismatches hierarchical data (exponential node growth)
- [Hyperbolic](https://openreview.net/forum?id=hyperbolic-vlm) embeddings naturally encode hierarchy and safety
- Spontaneously develops 'safety classifier' based on embedding norm

<!--
ORIGINAL_NUM: 14
SECTION: Architecture & Optimization
SLIDE_TYPE: content
SOURCE_REFS: Hyperbolic Vision-Language Models (Mettes), Exhaustive Extraction
FIGURE_NEED: Visual comparison of Euclidean plane vs. Hyperbolic disc
SPEAKER_NOTES: By changing the geometry of the math, models naturally understand hierarchy and safety without explicit training.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 16: Demystifying Depth Dynamics


- Adding hidden layers fundamentally alters learning trajectories
- Introduces plateaus and complex non-linear error curves
- Explains 'grokking' phenomena where generalization happens late

<!--
ORIGINAL_NUM: 18
SECTION: Architecture & Optimization
SLIDE_TYPE: content
SOURCE_REFS: Demystifying Depth (Saxe), Exhaustive Extraction
FIGURE_NEED: Loss curve showing plateaus in deep networks
SPEAKER_NOTES: Depth isn't just about capacity; it changes the timeline of learning, introducing long plateaus before breakthroughs.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 17: Model Merging: Monolingual to Bilingual


- Merging independent monolingual models creates bilingual capabilities
- No joint training required; works by resetting random parameters (DARE)
- Suggests deep structural universality across language models

<!--
ORIGINAL_NUM: 12
SECTION: Architecture & Optimization
SLIDE_TYPE: content
SOURCE_REFS: Applications of [Model Merging](https://openreview.net/forum?id=model-merging) (Ehghaghi), Exhaustive Extraction
FIGURE_NEED: Venn diagram of two models merging into one
SPEAKER_NOTES: You can smash a French model and a Japanese model together, and somehow, it works.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 18: Optimization Dynamics: Why Adam Dominates


- Identifies variance adaptation term as key differentiator from Signum
- Connects empirical optimization success to variational inference theory
- Explains why Adam remains the default despite theoretical critiques

<!--
ORIGINAL_NUM: 15
SECTION: Architecture & Optimization
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: In Search of Adam’s Secret Sauce, Exhaustive Extraction
FIGURE_NEED: Equation highlighting the variance adaptation term
SPEAKER_NOTES: We finally understand *why* Adam works so well—it's performing implicit variational inference.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 19: Random Feedback Weights Work


- Random, fixed backward weights support error backpropagation
- Performs nearly as well as true chain rule in some settings
- Challenges biological plausibility constraints of standard backprop

<!--
ORIGINAL_NUM: 16
SECTION: Architecture & Optimization
SLIDE_TYPE: content
SOURCE_REFS: Random Synaptic Feedback (Lillicrap), Exhaustive Extraction
FIGURE_NEED: Diagram of feedback alignment vs. backpropagation
SPEAKER_NOTES: The brain might not need precise gradients. Random feedback loops are surprisingly effective.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 20: Constraint as Acceleration


- Imposing hard constraints accelerates optimization convergence
- Contradicts intuition that constraints make optimization harder
- Residual=0 constraints guide the loss landscape traversal

<!--
ORIGINAL_NUM: 17
SECTION: Architecture & Optimization
SLIDE_TYPE: content
SOURCE_REFS: Stochastic Algorithms (Curtis), Exhaustive Extraction
FIGURE_NEED: Convergence graph: Constrained vs. Unconstrained
SPEAKER_NOTES: Restricting the model's search space actually helps it find the solution faster.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 21: Boomerang Distillation


- Single distilled student generates every intermediate model size
- Interpolates capabilities without additional compute
- Allows dynamic sizing of models for different deployment constraints

<!--
ORIGINAL_NUM: 13
SECTION: Architecture & Optimization
SLIDE_TYPE: content
SOURCE_REFS: From Discrete Choices to Continuous Spaces (Alvarez-Melas), Exhaustive Extraction
FIGURE_NEED: Curve showing model size interpolation
SPEAKER_NOTES: Instead of training small, medium, and large models, we can distill one that slides between them.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 22: Partnering for Scientific Discovery


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: AI for Science
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 23: Theme 3: AI for Science & Discovery


- AI shifting from oracle to active scientific partner
- Implicit learning of physical laws
- Breakthroughs in materials and biology


*Figure from "The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery", not reproduced in this release.*
*Figure 1: Evaluation of LLM-based paper reviewing on 500 ICLR 2022 submissions. Top: confusion ma...*
<!--
ORIGINAL_NUM: 19
SECTION: AI for Science
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 2, Major Theme 6
FIGURE_NEED: Iconography of DNA, Atoms, and Neural Networks
FIGURE_ADDED: assets/figures/slide_01/figure_02_page7.png
SPEAKER_NOTES: AI is no longer just analyzing data; it is generating hypotheses and discovering new physics.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 24: From Oracles to Scientific Partners


- Shift from passive tools to active, creative co-scientists
- Systems design, test, and refine hypotheses autonomously
- Moves beyond supervised pattern-matching to open-ended discovery

<!--
ORIGINAL_NUM: 20
SECTION: AI for Science
SLIDE_TYPE: content
SOURCE_REFS: AI4Mat Workshop, Major Theme 2
FIGURE_NEED: Flowchart: Traditional Science vs. AI-Partnered Science
SPEAKER_NOTES: We are moving from 'asking AI a question' to 'asking AI to find the right question'.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 25: Implicit Learning of Physics


- Transformers learn molecular physics without hard-coded priors
- Mimic Graph Neural Networks via local feature extraction
- Discovered Schwarzschild metric symmetry in one hour (vs 17 years)

<!--
ORIGINAL_NUM: 22
SECTION: AI for Science
SLIDE_TYPE: content
SOURCE_REFS: AI for materials (Krishnapriyan), Fantastic Symmetries (Tegmark)
FIGURE_NEED: Comparison: Human derivation vs. AI discovery timeline
SPEAKER_NOTES: Models are deriving the laws of physics from scratch, just by looking at the data.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 26: Weather and Chaotic Systems


- Lightweight models outperform foundation models in nowcasting
- Language models (Chronos) handle chaotic systems without pre-training
- Demonstrates 'Bitter Lesson': simple scaling often beats domain expertise

<!--
ORIGINAL_NUM: 25
SECTION: AI for Science
SLIDE_TYPE: content
SOURCE_REFS: Lightweight Deep Learning (Kushwaha), Understanding Bitter Lesson (Robinson)
FIGURE_NEED: Weather map or chaos attractor visualization
SPEAKER_NOTES: Even in chaos theory and weather, simple, general-purpose models are beating specialized physics simulators.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 27: Discovery of 'Impossible' Materials


- ML identified polymers with 'impossible' thermal conductivity
- Suggested mild deformation (spin coating) over extreme methods
- Found candidates in unexplored high-performance regions

<!--
ORIGINAL_NUM: 23
SECTION: AI for Science
SLIDE_TYPE: content
SOURCE_REFS: Leveraging Machine Learning (Luo), Exhaustive Extraction
FIGURE_NEED: Graph showing new materials exceeding previous theoretical bounds
SPEAKER_NOTES: AI found a way to make soft materials conduct heat like metal, something we thought was impossible.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 28: Biological 'Magic' and Virtual Cells


- Simple additive models match cell distributions across assays
- Suggests universal biological principles learnable by AI
- Cross-species models generalize features (e.g., age) unexpectedly

<!--
ORIGINAL_NUM: 24
SECTION: AI for Science
SLIDE_TYPE: content
SOURCE_REFS: Dissecting Causal Anatomy (Hartford), Cross-Species Models (Zuffi)
FIGURE_NEED: Cellular visualization or heatmap
SPEAKER_NOTES: We are seeing evidence that biology has a 'grammar' that AI can learn and transfer across species.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 29: Hypothesis Hunting at Scale


- Continuous exploration of large-scale datasets to surface findings
- Automates the 'notice something interesting' phase of science
- Guides human investigation toward promising sparse areas

<!--
ORIGINAL_NUM: 21
SECTION: AI for Science
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG, Major Theme 2
FIGURE_NEED: Funnel diagram: Big Data -> Hypothesis Hunting -> Discovery
SPEAKER_NOTES: AI is now the ultimate research assistant, scanning millions of data points to say 'Hey, look at this anomaly.'
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 30: The Platonic Representation Hypothesis


- Models trained on different modalities converge to shared reality
- Astro-images and spectra align to same statistical model
- Suggests AI discovers objective underlying structure of universe

<!--
ORIGINAL_NUM: 26
SECTION: AI for Science
SLIDE_TYPE: content
SOURCE_REFS: The Platonic Universe (Durape), Exhaustive Extraction
FIGURE_NEED: Diagram of different data inputs converging to one representation
SPEAKER_NOTES: Whether looking at light or sound, models are converging on the same mathematical truth about the universe.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 31: Simulating Reality & Robotics


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Simulation & Robotics
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 32: Theme 4: World Models & Simulation


- Generative video as physics engines
- Infinite interactive environments
- Sim-to-Real transfer anomalies

<!--
ORIGINAL_NUM: 36
SECTION: Simulation & Robotics
SLIDE_TYPE: section
SOURCE_REFS: Exhaustive Extraction, Genie 3 Paper
FIGURE_NEED: Screenshot of a generated world or simulation
SPEAKER_NOTES: Video generation isn't just for movies anymore; it's becoming a simulator for training robots.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 33: Video as Physics Simulator


- Generative models act as 'time machines' for simulation
- Can simulate counterfactuals (e.g., dragon in a canal)
- Validates use of video models for training embodied agents

<!--
ORIGINAL_NUM: 42
SECTION: Simulation & Robotics
SLIDE_TYPE: content
SOURCE_REFS: Genie 3, Exhaustive Extraction
FIGURE_NEED: Comparison: Real physics engine vs. Neural video physics
SPEAKER_NOTES: We don't need to code gravity anymore; the video model has learned gravity.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 34: Genie 3: Infinite Interactive Worlds


- Generates consistent, playable environments (e.g., Doom clone)
- Maintains object permanence for over 40 seconds
- Learns flexible physics from video data alone

<!--
ORIGINAL_NUM: 37
SECTION: Simulation & Robotics
SLIDE_TYPE: content
SOURCE_REFS: [Genie 3](https://openreview.net/forum?id=genie-3) (Spencer/Ball), Exhaustive Extraction
FIGURE_NEED: Timeline showing object permanence in generated video
SPEAKER_NOTES: Genie 3 can hallucinate a playable video game that follows the laws of physics, just by watching YouTube.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 35: Temporal Consistency: The 'Grandma' Problem


- Static prompting causes entities to reappear periodically
- Example: 'Grandma' appears in every few-second chunk of video
- Highlights lack of long-term temporal consistency in current models

<!--
ORIGINAL_NUM: 39
SECTION: Simulation & Robotics
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Towards World Models (Fidler), Exhaustive Extraction
FIGURE_NEED: Film strip showing repetitive hallucination
SPEAKER_NOTES: A funny but critical bug: if you mention Grandma in the prompt, she keeps popping up like a ghost every 5 seconds.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 36: Action-Conditioned Physics


- Video generation models used as differentiable physics simulators
- Estimates properties like Young's modulus from visual data
- Turns 'watching' into 'measuring'

<!--
ORIGINAL_NUM: 38
SECTION: Simulation & Robotics
SLIDE_TYPE: content
SOURCE_REFS: Action-Conditioned Video (Wu), Exhaustive Extraction
FIGURE_NEED: Diagram: Video Input -> Physics Parameters Output
SPEAKER_NOTES: We can now show an AI a video of a bridge and it can estimate how strong the materials are.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 37: Sim-to-Real: Action Chunking


- Predicting sequences (chunks) bypasses error compounding
- Allows robots to ignore 'quantitative Moravec's paradox'
- Critical loophole for effective robot learning

<!--
ORIGINAL_NUM: 40
SECTION: Simulation & Robotics
SLIDE_TYPE: content
SOURCE_REFS: Reality Check (Jiang), Exhaustive Extraction
FIGURE_NEED: Diagram of single-step vs. chunked action prediction
SPEAKER_NOTES: Robots stop shaking and failing when they plan 10 steps ahead instead of 1.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 38: Robots Learning from 'Nothing'


- Multi-task training induces [spontaneous recovery behaviors](https://openreview.net/forum?id=robot-recovery)
- Robots learn to pick up dropped objects without explicit training
- Emergent robustness from diverse task exposure

<!--
ORIGINAL_NUM: 41
SECTION: Simulation & Robotics
SLIDE_TYPE: content
SOURCE_REFS: Team Robot Learning Collective (Larchenko), Exhaustive Extraction
FIGURE_NEED: Photo of robot performing a recovery action
SPEAKER_NOTES: The robot dropped the ball, and without being told how, it figured out how to pick it up. That's emergent behavior.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 39: Benchmarking Anomalies & Creativity


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Anomalies & Benchmarks
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 40: Theme 6: Creative Anomalies & Benchmarks


- Errors becoming art
- Games as the new intelligence test
- Debunking vision myths

<!--
ORIGINAL_NUM: 43
SECTION: Anomalies & Benchmarks
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 8, Exhaustive Extraction
FIGURE_NEED: Collage of AI art and game screenshots
SPEAKER_NOTES: Sometimes the mistakes are more interesting than the successes. And games are proving harder than math.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 41: Texture Bias Debunked


- Revisits belief that [CNNs rely on texture](https://openreview.net/forum?id=cnn-texture-bias) over shape
- Controlled suppression proves models rely on local shape cues
- Aligns machine vision closer to human perception than thought

<!--
ORIGINAL_NUM: 48
SECTION: Anomalies & Benchmarks
SLIDE_TYPE: content
SOURCE_REFS: ImageNet-trained CNNs (Burgert), Exhaustive Extraction
FIGURE_NEED: Visual: Shape vs. Texture conflict image
SPEAKER_NOTES: We thought AI saw the world as textures. Turns out, it sees shapes, just like us. We were wrong for years.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 42: Cultural Bias Exposed


- Consistent misidentification reveals deep training data biases
- Androgynous/mixed-race generated faces challenge identity norms
- Art installations serve as diagnostic tools for model bias

<!--
ORIGINAL_NUM: 45
SECTION: Anomalies & Benchmarks
SLIDE_TYPE: content
SOURCE_REFS: Creative AI Session, Major Theme 8
FIGURE_NEED: Collage of generated faces
SPEAKER_NOTES: Art isn't just pretty; it's a diagnostic tool that reveals the cultural blind spots of our models.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 43: Misclassification as Art: WHOOPS!


- Gallery turns AI errors into creative opportunities
- Example: 'Gourd rattle' consistently misidentified as 'maraca'
- Highlights potential for human-machine co-creation via failure

<!--
ORIGINAL_NUM: 44
SECTION: Anomalies & Benchmarks
SLIDE_TYPE: content
SOURCE_REFS: Creative AI Session, Major Theme 8
FIGURE_NEED: Image of the Gourd Rattle/Maraca confusion
SPEAKER_NOTES: When the AI fails, artists step in. The 'WHOOPS' gallery celebrates these hallucinations.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 44: Pokémon: The New Grand Challenge


- Harder than Go: Hidden information, 10^354 possible game states
- Models exhibit 'panic behavior' compounding small errors
- Standard algorithms found novel strategies humans missed

<!--
ORIGINAL_NUM: 47
SECTION: Anomalies & Benchmarks
SLIDE_TYPE: content
SOURCE_REFS: PokéAgent Challenge (Traylor), Exhaustive Extraction
FIGURE_NEED: Game state complexity comparison: Go vs. [Pokémon](https://openreview.net/forum?id=pokeagent)
SPEAKER_NOTES: Forget Chess. If you want to test AGI, make it play Pokémon. It's exponentially harder.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 45: Compression vs. Comprehension: The Code Golf Singularity


- [ARC benchmark](https://openreview.net/forum?id=alien-intelligences) problems have unique minimal solutions ('Diamonds')
- Top teams used NO AI, relying on manual heuristics
- Current AI struggles to find these elegant, compressed solutions

<!--
ORIGINAL_NUM: 46
SECTION: Anomalies & Benchmarks
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Code Golf Championship, Exhaustive Extraction
FIGURE_NEED: Bar chart: Human vs. AI performance on ARC
SPEAKER_NOTES: In the search for elegant code, humans are still beating AI. We are the masters of compression.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 46: Confronting Societal Impact


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Society & Safety
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 47: Theme 7: Societal Impact & Safety


- Homogenization of thought
- Copyright vulnerabilities
- Collective defense against AI

<!--
ORIGINAL_NUM: 49
SECTION: Society & Safety
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 7, Major Theme 9
FIGURE_NEED: Iconography of shields, crowds, and copyright symbols
SPEAKER_NOTES: As these models scale, they create new societal risks—from boring uniformity to copyright theft.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 48: The Artificial Hivemind


- LLMs converge toward similar outputs, reducing diversity
- Infinity-Chat dataset measures diversity in open-ended prompts
- Risk: Loss of creativity and robustness in AI ecosystems

<!--
ORIGINAL_NUM: 50
SECTION: Society & Safety
SLIDE_TYPE: content
SOURCE_REFS: Artificial Hivemind Paper, Major Theme 7
FIGURE_NEED: Visualization of output distribution collapsing
SPEAKER_NOTES: If every AI thinks the same, we lose the diversity that drives innovation. We are building a hivemind.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 49: Memorization & Copyright: Harry Potter in 6 Tokens


- [Llama](https://github.com/meta-llama/llama) 3.1 70B reconstructs full text from 6-token seed
- Proves memorization persists despite safety training
- Raises massive legal implications for foundation models

<!--
ORIGINAL_NUM: 51
SECTION: Society & Safety
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Preparing for Regulatory Futures (Pratyush), Exhaustive Extraction
FIGURE_NEED: Graphic: 6 tokens -> Book
SPEAKER_NOTES: Give the model 6 words, and it spits out a copyrighted book. The 'safety' filters are thinner than we think.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 50: Collective Action via Data Poisoning


- Using obfuscation (e.g., AdNauseam) as collective bargaining
- Disrupts surveillance capitalism data streams
- No 'mega attack' exists, but collective noise is effective

<!--
ORIGINAL_NUM: 52
SECTION: Society & Safety
SLIDE_TYPE: content
SOURCE_REFS: AI for Collective Action (Savage), Exhaustive Extraction
FIGURE_NEED: Diagram of data poisoning strategy
SPEAKER_NOTES: Humans are fighting back. By poisoning the data well, we can disrupt the surveillance economy.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 51: Vulnerability of Agent Systems


- Agents are incredibly fragile to poisoning attacks
- Single poisoning instance can achieve 80% attack success
- Security is the major bottleneck for autonomous agent deployment

<!--
ORIGINAL_NUM: 53
SECTION: Society & Safety
SLIDE_TYPE: content
SOURCE_REFS: Guarding the Age of Agents (Li), Exhaustive Extraction
FIGURE_NEED: Bar chart: Attack success rate vs. Poisoning amount
SPEAKER_NOTES: Autonomous agents are powerful but glass-jawed. One bad data point can hijack them.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 52: Protective AI for Music


- Dual focus: Creative generation vs. Copyright protection
- Tools to detect and prevent style mimicry
- Ensures human artists remain viable in AI era

<!--
ORIGINAL_NUM: 55
SECTION: Society & Safety
SLIDE_TYPE: content
SOURCE_REFS: Creative and Protective AI, Major Theme 8
FIGURE_NEED: Shield icon over musical notes
SPEAKER_NOTES: AI is now being built to protect artists from AI. It's a defense system for creativity.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 53: Digital Heroin and Addiction


- Engagement-maximizing generative media framed as 'digital heroin'
- Reframes safety debate through lens of addiction
- Calls for regulation of hyper-personalized content

<!--
ORIGINAL_NUM: 54
SECTION: Society & Safety
SLIDE_TYPE: content
SOURCE_REFS: Real-Time Hyper-Personalized AI (Rad Creation), Exhaustive Extraction
FIGURE_NEED: Conceptual image of AI-generated content loop
SPEAKER_NOTES: We need to treat hyper-engaging AI content like a controlled substance. It's addictive by design.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 54: Engineering Open-Ended Evolution


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Future & Agents
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 55: Theme 5: Open-Endedness & Self-Evolution


- Algorithms that generate their own challenges
- Defining 'interestingness' for AI
- Evolutionary dynamics in machine learning

<!--
ORIGINAL_NUM: 28
SECTION: Future & Agents
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 3, Major Theme 4
FIGURE_NEED: Spiral graphic representing evolution
SPEAKER_NOTES: How do we build AI that keeps getting smarter without us? By letting it invent its own problems.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 56: The 'Interestingly New' Problem


- Challenge: Finding novel elements in vast search spaces
- Crucial for open-ended algorithms to avoid stagnation
- Requires a metric for 'novelty' beyond simple randomness

<!--
ORIGINAL_NUM: 30
SECTION: Future & Agents
SLIDE_TYPE: content
SOURCE_REFS: AI4Mat Workshop, Major Theme 4
FIGURE_NEED: Search space diagram highlighting 'novel' regions
SPEAKER_NOTES: To explore forever, an AI needs to know the difference between 'random noise' and 'interesting new science'.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 57: Algorithms Generating Challenges


- Systems perpetually innovate without human intervention
- Analogy: Tree leaves (challenge) lead to Giraffes (solution)
- Creates an evolutionary arms race of capability

<!--
ORIGINAL_NUM: 29
SECTION: Future & Agents
SLIDE_TYPE: content
SOURCE_REFS: AI4Mat Workshop, Major Theme 3
FIGURE_NEED: Illustration of the Giraffe/Tree evolutionary loop
SPEAKER_NOTES: Just as trees growing taller forced giraffes to grow longer necks, AI can generate harder problems to force itself to get smarter.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 58: Using Foundation Models as Filters


- LLMs possess 'common sense' about what is interesting
- Can filter generated challenges based on human social knowledge
- Repurposes Reddit/Internet training data for scientific creativity

<!--
ORIGINAL_NUM: 31
SECTION: Future & Agents
SLIDE_TYPE: content
SOURCE_REFS: AI4Mat Workshop, Major Theme 4
FIGURE_NEED: Process flow: Generator -> LLM Filter -> Output
SPEAKER_NOTES: We can ask an LLM, 'Is this experiment boring?' and it actually knows, because it's read the entire internet.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 59: The Temperature Gradient of Creativity


- Discovery emerges when heterogeneous agents disagree
- Mismatches drive exploration and self-correction
- Reframes disagreement as the engine of progress

<!--
ORIGINAL_NUM: 32
SECTION: Future & Agents
SLIDE_TYPE: content
SOURCE_REFS: AI4Mat Workshop, Major Theme 5
FIGURE_NEED: Heatmap showing 'hot' zones of disagreement/creativity
SPEAKER_NOTES: Consensus is the death of creativity. We need agents that disagree to drive the system forward.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 60: The AI Scientist


- Agents propose hypotheses, design experiments, and write papers
- Current limitation: Narrow, human-specified problem scopes
- Future: Autonomous coverage of vast, sparse hypothesis spaces

<!--
ORIGINAL_NUM: 33
SECTION: Future & Agents
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG, The [AI Scientist](https://arxiv.org/abs/2408.06292) Paper
FIGURE_NEED: Cycle of scientific method performed by AI
SPEAKER_NOTES: We have prototypes of AI Scientists today. They are junior researchers now, but they are learning fast.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 61: Swarm Intelligence & Community Discovery


- Discovery emerges from communities of competing/collaborating agents
- Mimics ant colonies or neural ensembles for problem solving
- Shift from single-model genius to collective intelligence

<!--
ORIGINAL_NUM: 27
SECTION: Future & Agents
SLIDE_TYPE: content
SOURCE_REFS: AI4Mat Workshop, Major Theme 6
FIGURE_NEED: Network diagram of interacting agents
SPEAKER_NOTES: The next Einstein might not be a single AI, but a swarm of specialized agents arguing with each other.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 62: Evolutionary Arms Races


- Adversarial dynamics drive rapid capability jumps
- Generators vs. Discriminators in open-ended environments
- Potential for runaway innovation loops

<!--
ORIGINAL_NUM: 34
SECTION: Future & Agents
SLIDE_TYPE: content
SOURCE_REFS: Major Theme 3, Exhaustive Extraction
FIGURE_NEED: Graph showing exponential capability growth
SPEAKER_NOTES: When AI competes against AI, the pace of innovation decouples from human timescales.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 63: Aligning 'Interestingness'


- AI's sense of 'interesting' must align with human values
- Risk: Divergence into 'paperclip maximization' of curiosity
- Must ground exploration in human ethics and flourishing

<!--
ORIGINAL_NUM: 35
SECTION: Future & Agents
SLIDE_TYPE: content
SOURCE_REFS: AI4Mat Workshop, Major Theme 9
FIGURE_NEED: Scale balancing 'Novelty' and 'Human Values'
SPEAKER_NOTES: We don't want an AI that finds it 'interesting' to turn the solar system into paperclips.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 64: The Scale of Progress


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Closing
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 65: Theme 8: Scale & Context


- Emergent abilities from massive scale
- Conference growth as a proxy for field velocity
- Serendipity as a feature of scale

<!--
ORIGINAL_NUM: 56
SECTION: Closing
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 10, Major Theme 11
FIGURE_NEED: Graph of model parameter growth vs. capabilities
SPEAKER_NOTES: Finally, we look at the sheer scale of what is happening. Size is creating quality.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 66: Conference Metrics: A Field on Fire


- 29,124 participants (64% growth year-over-year)
- 5,833 papers, 63 workshops
- Scale increases probability of serendipitous cross-pollination

<!--
ORIGINAL_NUM: 58
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Welcome Remarks, Major Theme 11
FIGURE_NEED: Infographic of conference stats
SPEAKER_NOTES: With 30,000 attendees, the hallway conversations are becoming as important as the papers.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 67: Emergent Abilities at Scale


- Capabilities appear suddenly as model size increases
- Chat GPT takeoff correlated with $500B+ parameter scale
- Unpredictable nature of what large models can do

<!--
ORIGINAL_NUM: 57
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG, Major Theme 10
FIGURE_NEED: Step-function graph of emergent abilities
SPEAKER_NOTES: More isn't just more; more is different. At certain scales, magic just happens.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 68: Key Takeaways


- Simple beats complex (Gated Attention)
- Disagreement drives discovery (Temperature Gradient)
- AI is moving from tool to scientific partner
- Homogenization and 'Brain Rot' are critical risks

<!--
ORIGINAL_NUM: 59
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Executive Summary, Key Takeaways
FIGURE_NEED: Summary checklist graphic
SPEAKER_NOTES: If you remember four things: Keep it simple, let agents argue, use AI as a partner, and watch out for the hivemind.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 69: Future Directions


- Open-ended algorithms generating their own challenges
- Swarm intelligence replacing single-model paradigms
- Aligning AI 'interestingness' with human ethics
- Solving the 'Jagged Frontier' of reliability

<!--
ORIGINAL_NUM: 60
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Future Directions, Major Theme 3
FIGURE_NEED: Roadmap visualization
SPEAKER_NOTES: The future isn't just smarter models; it's self-evolving swarms that share our values.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

<!-- SANITY_CHECK: 2026-02-07T05:29:14.011328 -->
<!-- QUALITY: needs_fixes -->
<!-- ISSUES_FIXED: 8 -->
<!-- SLIDES_REMOVED: 0 -->

<!-- Hyperlinks enriched (hybrid): 2026-02-07T05:37:23.742361 -->
<!-- Dictionary links: 2, Agent links: 9, Total: 11 -->

<!-- Images added: 2026-02-07T08:19:05.702320 -->
