# 19 Notable Quotes at NeurIPS 2025

<!--
REFLOW_PASS: 2026-02-07T05:16:29.846151
GENERATED: 2026-02-07T04:17:07.821065
TOPIC: 19_notable_quotes
GENERATOR: enrich_hyperlinks_hybrid.py (Pass 4.5)
-->

---


COHERENCE_SCORE: 9

---

## Slide 1: Executive Summary: NeurIPS 2025 Overview


- Paradigm shift from brute-force scaling to reasoning and physical grounding
- Urgent warnings regarding 'Good-Enough Intelligence' eroding institutional trust
- Scientific AI aims to compress 100 years of discovery into 10 years
- Critical need for 'Diffie-Hellman for GenAI' to solve provenance


*Figure from "Constitutional AI: Harmlessness from AI Feedback", not reproduced in this release.*
*Figure N: Helpfulness–harmlessness trade-off measured in Elo. Points and connected trajectories c...*
<!--
ORIGINAL_NUM: 1
SECTION: Opening
SLIDE_TYPE: content
SOURCE_REFS: Executive Summary, Mengdi Wang, Zeynep Tufekci
FIGURE_NEED: Infographic showing the 4 pillars: Reasoning, Trust, Science, Security
FIGURE_ADDED: assets/figures/slide_01/figure_01_page3.png
SPEAKER_NOTES: NeurIPS 2025 marked a pivot point. We are moving away from static scaling toward agentic, scientific, and verifiable AI systems.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 2: Agenda


- Beyond Brute Force: Reasoning & Agents
- The Crisis of Trust & Evaluation
- Verifiable Security & Proofs
- Science, Simulation, and [World Models](https://arxiv.org/abs/1803.10122)
- Society, History, and Frontiers
- The Roadmap to Reasoning

<!--
SLIDE_TYPE: agenda
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 3: The 2025 Inflection Point


- 2014: Compute cheapened, open source (TensorFlow/[PyTorch](https://pytorch.org)) emerged
- 2025: Field grapples with power, responsibility, and physical limits
- Transition from 'static benchmarks' to 'dynamic [world models](https://arxiv.org/abs/1803.10122)'
- Emphasis moves from manual architecture design to algorithmic program generation


*Figure from "World Models", not reproduced in this release.*
*Figure 1: Section header/banner displaying the title "World Models" framed by horizontal rules; n...*
<!--
ORIGINAL_NUM: 2
SECTION: Opening
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25, Kaiming He
FIGURE_NEED: Timeline comparing 2014 enablers vs 2025 challenges
FIGURE_ADDED: assets/figures/slide_03/figure_03_page1.png
SPEAKER_NOTES: The speaker from AI4NextG traces the current boom back to 2014's convergence of cheap compute and open source. Now, we face a new set of physical and epistemic challenges.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 4: Beyond Brute Force: Reasoning & Agents


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Reasoning & Agents
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 5: Theme 1: The End of Brute Force Scaling


- Moving beyond 'Scale is All You Need'
- From Pattern Matching to Reasoning
- Networks as Executable Programs

<!--
ORIGINAL_NUM: 3
SECTION: Reasoning & Agents
SLIDE_TYPE: section
SOURCE_REFS: Yejin Choi, Kaiming He
SPEAKER_NOTES: Our first major theme covers the theoretical shift away from simply making models larger.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 6: The Diminishing Returns of Scale


- Yejin Choi declares '[era of brute force scaling is over](http://www.incompleteideas.net/IncsIdEas/TheBitterLesson.html)'
- Data saturation necessitates 'smarter scaling' approaches
- Current AI mirrors internet artifacts rather than true intelligence
- Future gains require unconventional architectural innovations


*Figure from "Deep Residual Learning for Image Recognition (ResNet)", not reproduced in this release.*
*Figure N: Training (left) and test (right) error (%) as a function of training time (hours) for 2...*
<!--
ORIGINAL_NUM: 4
SECTION: Reasoning & Agents
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Yejin Choi - The Art of Artificial Reasoning
FIGURE_NEED: Graph showing diminishing returns on pure scaling
FIGURE_ADDED: assets/figures/slide_07/figure_01_page1.png
SPEAKER_NOTES: Yejin Choi argues that we cannot simply scale our way to AGI using existing paradigms; we are hitting data and compute efficiency walls.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 7: Navigating the Unknown: The 'Ship' Metaphor


- Kaiming He: Field is 'in a ship in the middle of the Atlantic'
- Left the shores of static architectures (ResNet)
- Not yet arrived at destination of true reasoning agents
- No oracle to guide the path; requires exploration


*Figure from "Deep Residual Learning for Image Recognition (ResNet)", not reproduced in this release.*
*Figure N: Performance comparison (top-1 and top-5 error) of several CNN architectures alongside s...*
<!--
ORIGINAL_NUM: 9
SECTION: Reasoning & Agents
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Kaiming He
FIGURE_NEED: Illustration of a ship between two distinct shores (Architecture vs Reasoning)
FIGURE_ADDED: assets/figures/slide_07/figure_06_page6.png
SPEAKER_NOTES: A powerful metaphor for the current state of AI research: we have abandoned the old ways but haven't fully defined the new physics of intelligence.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 8: Networks as Differentiable Programs


- Kaiming He: Shift from designing architectures to 'writing programs'
- Modern detectors ([DETR](https://arxiv.org/abs/2005.12872)) function as programs, not just graphs
- Neural networks becoming a new level of programming language
- Obsoletes manual architecture design (e.g., [Faster R-CNN](https://arxiv.org/abs/1506.01497))

<!--
ORIGINAL_NUM: 5
SECTION: Reasoning & Agents
SLIDE_TYPE: content
SOURCE_REFS: Kaiming He - A Brief History of Visual Object Detection
FIGURE_NEED: Visual comparison: Static Architecture (ResNet) vs Programmatic Flow (DETR)
SPEAKER_NOTES: Kaiming He suggests we stop thinking of layers and start thinking of differentiable functional blocks, effectively writing code in neural weights.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 9: Inference-Time Search & Reasoning


- Shift toward allowing models to 'think' longer at test time
- Variable-length chains of thought break performance ceilings
- Reasoning emerges from search, not just next-token prediction
- Parallels to System 2 thinking in human cognition

<!--
ORIGINAL_NUM: 7
SECTION: Reasoning & Agents
SLIDE_TYPE: content
SOURCE_REFS: Aviral Kumar, Exploration, Extrapolation
FIGURE_NEED: Chart showing accuracy gains vs. inference compute time
SPEAKER_NOTES: We are seeing a move toward 'inference-time compute,' where models explore paths before answering, similar to how humans solve complex problems.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 10: Skill vs. Intelligence


- François Chollet distinguishes 'Skill' (artifact) from 'Intelligence' (process)
- Fluid intelligence requires test-time adaptation, not just pre-training
- Current models fail [ARC-AGI](https://arcprize.org/) despite massive scale
- True AGI must bridge the gap between memorization and adaptation

<!--
ORIGINAL_NUM: 6
SECTION: Reasoning & Agents
SLIDE_TYPE: content
SOURCE_REFS: François Chollet - Benchmarking Agentic Intelligence
FIGURE_NEED: Venn diagram separating 'Crystallized Skill' and 'Fluid Intelligence'
SPEAKER_NOTES: Chollet argues that high benchmark scores often represent crystallized skill (memorization), not the fluid intelligence required to adapt to novel situations.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 11: Theme 2: Agentic AI & Continual Learning


- Rich Sutton's Vision
- Learning from Experience
- The Trust Bottleneck

<!--
ORIGINAL_NUM: 10
SECTION: Reasoning & Agents
SLIDE_TYPE: section
SOURCE_REFS: Rich Sutton, AI4NextG
SPEAKER_NOTES: This section covers the move from chatbots to agents that act and learn over time.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 12: Rich Sutton: The Return of Continual Learning


- Turing Award Winner 2025 champions 'Agentic AI'
- Agents must learn from experience, not just static datasets
- Goal: Become super-intelligent through interaction
- Shift from 'training then deploying' to 'deployed learning'


*Figure from "World Models", not reproduced in this release.*
*Figure N: Conceptual architecture of an agent comprising a control network interacting with the e...*
<!--
ORIGINAL_NUM: 11
SECTION: Reasoning & Agents
SLIDE_TYPE: content
SOURCE_REFS: Rich Sutton - Welcome Remarks
FIGURE_NEED: Cycle diagram: Act -> Experience -> Learn -> Update
FIGURE_ADDED: assets/figures/slide_03/figure_16_page11.png
SPEAKER_NOTES: Rich Sutton emphasizes that true intelligence requires an agent to exist in time, learning continuously from the consequences of its actions.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 13: Open-Ended Algorithms


- Scientific revolution driven by open-ended, autonomous algorithms
- Systems must generate their own hypotheses and experiments
- Move beyond human-specified problem scopes
- Paradox: Breakthroughs come from diverging from human interest


*Figure from "World Models", not reproduced in this release.*
*Figure 1: Schematic of a robotic manipulation scenario with an overlaid directed graph of candida...*
<!--
ORIGINAL_NUM: 8
SECTION: Reasoning & Agents
SLIDE_TYPE: content
SOURCE_REFS: AI4Mat Workshop, Open-Ended Algorithms
FIGURE_NEED: Flowchart of an open-ended discovery loop
FIGURE_ADDED: assets/figures/slide_03/figure_17_page12.png
SPEAKER_NOTES: The AI4Mat workshop highlighted that the next big leap is algorithms that define their own goals and explore vast hypothesis spaces without human hand-holding.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 14: The Paperclip Problem for Creativity


- AI creativity must diverge from human 'interestingness'
- Risk: Divergence without alignment leads to useless outputs
- Must remain aligned with human ethics and flourishing
- Avoid 'making paperclips' while seeking scientific novelty

<!--
ORIGINAL_NUM: 13
SECTION: Reasoning & Agents
SLIDE_TYPE: content
SOURCE_REFS: AI4Mat Workshop
FIGURE_NEED: Conceptual diagram of 'Creative Divergence' bounded by 'Ethical Alignment'
SPEAKER_NOTES: In open-ended discovery, we want AI to surprise us, but we must ensure that surprise doesn't violate safety or utility—the classic alignment problem applied to science.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 15: Limitations of Current AI Scientists


- Current agents operate within narrow, human-specified scopes
- Insufficient coverage of vast, sparse hypothesis spaces
- Struggle to assess significance without fixed context
- Need for autonomy in defining the 'question' itself

<!--
ORIGINAL_NUM: 12
SECTION: Reasoning & Agents
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25, AI Scientists limitations
FIGURE_NEED: Comparison table: Current Agents (Narrow) vs Future Agents (Open-ended)
SPEAKER_NOTES: While we have 'AI Scientists,' they are currently limited to solving problems we define. They cannot yet find the problems worth solving.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 16: Trust as the Adoption Bottleneck


- Customers struggle to know 'when to let AI take over'
- Trust is the primary barrier to deploying agentic systems
- Verification crisis: Agentic AI is non-deterministic
- Traditional software QA fails for adaptive agents

<!--
ORIGINAL_NUM: 14
SECTION: Reasoning & Agents
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25
FIGURE_NEED: Iconography representing the 'Human-in-the-loop' handoff friction
SPEAKER_NOTES: Industry adoption isn't stalled by capability, but by trust. We don't have the QA frameworks to verify non-deterministic agents.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 17: The Crisis of Trust & Evaluation


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Trust & Evaluation
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 18: Theme 3: The 'Good-Enough' Intelligence Risk


- Zeynep Tufekci's Warnings
- Erosion of Truth
- The Plausibility Engine

<!--
ORIGINAL_NUM: 15
SECTION: Trust & Evaluation
SLIDE_TYPE: section
SOURCE_REFS: Zeynep Tufekci, Test of Time Award
SPEAKER_NOTES: Zeynep Tufekci provided the most provocative sociological analysis of the conference.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 19: Defining 'Good-Enough' Intelligence


- AI that is adequate to disrupt but not reliable enough to trust
- Makes complex tasks cheap, easy, fast, and large-scale
- Blurs mechanisms of 'proof of accuracy' and 'proof of effort'
- Disrupts social order without requiring superintelligence

<!--
ORIGINAL_NUM: 17
SECTION: Trust & Evaluation
SLIDE_TYPE: content
SOURCE_REFS: Zeynep Tufekci
FIGURE_NEED: Scale showing 'Good Enough' AI disrupting society below the 'AGI' threshold
SPEAKER_NOTES: The danger lies in the democratization of 'plausible' content. It breaks the heuristics we use to judge truth and effort.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 20: The Plausibility Engine


- Generative AI functions as a 'plausibility engine,' not a truth engine
- Optimizes for what looks correct, not what is factually true
- Creates a 'Rank of Illusion' (robust predictions on wrong assumptions)
- Fundamental mismatch between user expectation and model objective

<!--
ORIGINAL_NUM: 18
SECTION: Trust & Evaluation
SLIDE_TYPE: content
SOURCE_REFS: Zeynep Tufekci, Ricardo Cadei
FIGURE_NEED: Diagram contrasting 'Truth' vs 'Plausibility' optimization objectives
SPEAKER_NOTES: We are building engines that are statistically persuasive but epistemically indifferent. This creates a dangerous illusion of competence.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 21: The Trap of Addictive Plausibility


- Video generation becoming 'directly optimizable' for engagement
- Risk of creating content perfectly tuned to addict the human brain
- Andrej Karpathy warns of 'digital heroin'
- Optimization for retention vs. optimization for utility

<!--
ORIGINAL_NUM: 29
SECTION: Trust & Evaluation
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Andrej Karpathy, Real-Time Hyper-Personalized GenAI
FIGURE_NEED: Feedback loop: User Attention -> Model Optimization -> Addictive Content
SPEAKER_NOTES: If we optimize world models solely for engagement, we risk creating hyper-addictive content that hacks human dopamine loops.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 22: The Core Warning


- "Artificial Good-Enough Intelligence can unleash chaos and destruction long before, or if ever, AGI is reached."
- - Zeynep Tufekci, Test of Time Award

<!--
ORIGINAL_NUM: 16
SECTION: Trust & Evaluation
SLIDE_TYPE: quote
SOURCE_REFS: Zeynep Tufekci
SPEAKER_NOTES: This quote reframes the safety debate. We shouldn't wait for superintelligence to worry; 'adequate' intelligence is already dangerous.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 23: Are We Having the Wrong Nightmares?


- Field obsesses over 'Terminator' scenarios (Existential Risk)
- Real risk: Destruction of 'proof of humanity' and authenticity
- Undermines legal, financial, and social trust systems
- Computer scientists must address concrete, immediate crises

<!--
ORIGINAL_NUM: 19
SECTION: Trust & Evaluation
SLIDE_TYPE: content
SOURCE_REFS: Zeynep Tufekci, Test of Time Award
FIGURE_NEED: Contrast image: Sci-Fi Robot (crossed out) vs Crumbling Pillars of Trust
SPEAKER_NOTES: Tufekci argues that focusing on sci-fi risks distracts us from the immediate erosion of the trust infrastructure that holds society together.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 24: Theme 6: The Evaluation Crisis


- Benchmark Obsolescence
- The Tyranny of Metrics
- Goodhart's Law

<!--
ORIGINAL_NUM: 30
SECTION: Trust & Evaluation
SLIDE_TYPE: section
SOURCE_REFS: Christian Muise, Sanmi Koyejo
SPEAKER_NOTES: We can build models, but we no longer know how to measure them accurately.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 25: Benchmark Obsolescence


- Benchmarks now have a lifespan of 'about a week'
- Rapidly absorbed into training data (contamination)
- Models memorize tests rather than learning skills
- Static evaluation is dead; need dynamic, private evaluation

<!--
ORIGINAL_NUM: 31
SECTION: Trust & Evaluation
SLIDE_TYPE: content
SOURCE_REFS: Christian Muise - A Modern Toolbox
FIGURE_NEED: Timeline showing shrinking lifespan of major benchmarks
SPEAKER_NOTES: The speed of model training has outpaced our ability to create valid tests. As soon as a test is public, it becomes training data.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 26: The Tyranny of Metrics


- Sanmi Koyejo: 'Many benchmarks are crappier than you think'
- Field optimizes for what is easy to measure, not what matters
- Evaluation workflow and insight > raw score numbers
- Need to treat measurement as a predictive modeling problem

<!--
ORIGINAL_NUM: 32
SECTION: Trust & Evaluation
SLIDE_TYPE: content
SOURCE_REFS: Sanmi Koyejo, Orhan Firat
FIGURE_NEED: Iceberg graphic: 'Measurable Metrics' (tip) vs 'Real Utility' (submerged)
SPEAKER_NOTES: We are obsessed with leaderboards, but the metrics often fail to capture the nuances of safety, reliability, and reasoning.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 27: The Bubble of Risk


- Peter Henderson: Safety evals only capture specific threat models
- Fine-tuning can easily break safety guardrails
- Creates a 'bubble of risk'—models appear safe but are fragile
- Static safety tests fail to predict post-deployment behavior

<!--
ORIGINAL_NUM: 33
SECTION: Trust & Evaluation
SLIDE_TYPE: content
SOURCE_REFS: Peter Henderson - The Bubble of Risk
FIGURE_NEED: Diagram showing a 'Safe' pre-trained model becoming 'Unsafe' after fine-tuning
SPEAKER_NOTES: A model that passes a safety test today can be weaponized tomorrow with minimal fine-tuning. Our safety guarantees are brittle.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 28: The New Standard: Evaluation as Retrieval


- High scores often reflect retrieval capability, not reasoning
- Zainab Tufekci: Evals measure 'plausibility' not truth
- Liangcheng Luo: 'If we could solve evaluation, training would be trivial'
- The paradox: We need an AGI to evaluate an AGI

<!--
ORIGINAL_NUM: 34
SECTION: Trust & Evaluation
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Zainab Tufekci, Liangcheng Luo
SPEAKER_NOTES: If we could perfectly specify the evaluation function, we could just optimize for it. The fact that we can't is the core problem.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 29: Verifiable Security & Proofs


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Security & Verification
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 30: Theme 7: Security, Verification & Trust


- Diffie-Hellman for GenAI
- Vericoding
- Cybersecurity Asymmetry

<!--
ORIGINAL_NUM: 35
SECTION: Security & Verification
SLIDE_TYPE: section
SOURCE_REFS: Test of Time Award, Max Tegmark, Dawn Song
SPEAKER_NOTES: How do we secure the AI era? This section covers the technical and mathematical solutions proposed.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 31: Cybersecurity Asymmetry


- Dawn Song: AI currently aids attackers more than defenders
- Asymmetry: Attackers need 1 success; Defenders need 100% coverage
- Automated vulnerability discovery scales attacks exponentially
- Predicts 'unprecedented increase' in cyber threats

<!--
ORIGINAL_NUM: 39
SECTION: Security & Verification
SLIDE_TYPE: content
SOURCE_REFS: Dawn Song - Frontier AI in Cybersecurity
FIGURE_NEED: Balance scale tipped heavily toward 'Attacker'
SPEAKER_NOTES: The defensive use of AI is lagging behind the offensive use. We are entering a period of heightened vulnerability.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 32: Diffie-Hellman for the GenAI Age


- Urgent call for foundational security technologies
- Need cryptographic proofs for content provenance and authenticity
- Comparable to the public-key revolution (Diffie-Hellman)
- Technical solution to the 'Good-Enough' trust erosion


*Figure from "New Directions in Cryptography (Diffie-Hellman)", not reproduced in this release.*
*Figure 2: Flow of information in a public-key cryptosystem, illustrating a message source feeding...*
<!--
ORIGINAL_NUM: 36
SECTION: Security & Verification
SLIDE_TYPE: content
SOURCE_REFS: Test of Time Award
FIGURE_NEED: Icon: Digital Watermark/Crypto Key locking AI content
FIGURE_ADDED: assets/figures/slide_01/figure_04_page4.png
SPEAKER_NOTES: Just as encryption secured the internet, we need a new cryptographic layer to secure the authenticity of information in the age of AI.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 33: Vericoding: AI Writing Proofs


- Max Tegmark proposes 'Vericoding'
- Humans write specifications; AI writes code AND formal proofs
- Shifts paradigm from 'writing code' to 'defining intent'
- Guarantees correctness, eliminating entire classes of bugs

<!--
ORIGINAL_NUM: 37
SECTION: Security & Verification
SLIDE_TYPE: content
SOURCE_REFS: Max Tegmark - Vericoding
FIGURE_NEED: Flow: Spec -> AI -> Code + Proof -> Verified Software
SPEAKER_NOTES: The future of coding isn't Copilot guessing; it's AI proving that its code satisfies your requirements mathematically.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 34: Lean and the Future of Math


- Leonardo De Moura: [Lean](https://lean-lang.org/) theorem prover bridges humans and AI
- Enables machine-checkable proofs for research mathematics
- AI automates 'tedious annotation maintenance'
- Collaboration: Humans provide intuition, AI provides verification

<!--
ORIGINAL_NUM: 38
SECTION: Security & Verification
SLIDE_TYPE: content
SOURCE_REFS: Leonardo De Moura, Teaching AI to Configure Proof Automation
FIGURE_NEED: Image of Lean code/interface
SPEAKER_NOTES: Formal verification is moving from a niche field to a central pillar of AI reliability, especially in mathematics.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 35: Biological Risks


- Megan Blewett: AI lowers barrier to biological threats
- Potential to engineer pathogens: High transmissibility + High severity
- Combination rarely seen in nature (evolutionary trade-off)
- Democratization of biology poses existential security risk

<!--
ORIGINAL_NUM: 40
SECTION: Security & Verification
SLIDE_TYPE: content
SOURCE_REFS: Megan Blewett - Could AI Enable a Super-Pandemic?
FIGURE_NEED: Risk Matrix: Severity vs Transmissibility (AI pushing into top-right quadrant)
SPEAKER_NOTES: AI could allow bad actors to bypass the natural evolutionary trade-offs that keep most diseases from being both deadly and highly contagious.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 36: Science, Simulation, and World Models


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Science & Simulation
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 37: Theme 4: AI for Science


- Compressing Discovery Timelines
- Digital Organisms
- Physics & Geometry

<!--
ORIGINAL_NUM: 20
SECTION: Science & Simulation
SLIDE_TYPE: section
SOURCE_REFS: Mengdi Wang, Eric Xing, Surya Ganguly
SPEAKER_NOTES: AI for Science was the most optimistic vertical, promising to revolutionize biology and physics.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 38: The AlphaFold Moment for Physics


- Search for the '[AlphaFold](https://github.com/google-deepmind/alphafold) moment' in fundamental physics
- Debate: Can AI solve quantum gravity?
- Surya Ganguly warning: 'Algebra is the offer made by the devil'
- Risk of losing geometric meaning in high-dimensional vectors


*Figure from "Highly Accurate Protein Structure Prediction with AlphaFold", not reproduced in this release.*
*Figure N: Excerpt of a model schematic illustrating the transformation from backbone frame featur...*
<!--
ORIGINAL_NUM: 23
SECTION: Science & Simulation
SLIDE_TYPE: content
SOURCE_REFS: Surya Ganguly, Panel on Fundamental Physics
FIGURE_NEED: Visual metaphor: Geometric structure vs Abstract Vector Cloud
FIGURE_ADDED: assets/figures/slide_38/figure_05_page4.png
SPEAKER_NOTES: In physics, we risk trading understanding for prediction. Ganguly warns that vector operations can obscure the underlying geometric reality.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 39: Extrapolation in Materials Science


- AI for Science is fundamentally an extrapolation problem
- Differs from standard interpolation tasks in classical ML
- Models must predict properties of materials that don't yet exist
- Failures in extrapolation expose missing causal mechanisms


*Figure from "Highly Accurate Protein Structure Prediction with AlphaFold", not reproduced in this release.*
*Figure N: Scatter plot with LOESS-smoothed trends comparing two groups (blue and orange). Individ...*
<!--
ORIGINAL_NUM: 24
SECTION: Science & Simulation
SLIDE_TYPE: content
SOURCE_REFS: Aditi Krishnapriyan, Jason Hartford
FIGURE_NEED: Graph showing Interpolation (safe) vs Extrapolation (discovery)
FIGURE_ADDED: assets/figures/slide_38/figure_08_page6.png
SPEAKER_NOTES: Science requires predicting the unknown (extrapolation), whereas most ML is good at predicting the known (interpolation). This is the key technical hurdle.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 40: Compressing Centuries into Decades


- Mengdi Wang: AI can compress 100 years of discovery into 10 years
- Potential to significantly extend human lifespan (target: 150 years)
- Shift from trial-and-error to predictive modeling
- AI Co-Scientists reason, see, and work alongside humans

<!--
ORIGINAL_NUM: 21
SECTION: Science & Simulation
SLIDE_TYPE: content
SOURCE_REFS: Mengdi Wang - AI Co-Scientist
FIGURE_NEED: Timeline graphic showing compressed discovery phases
SPEAKER_NOTES: The ambition is massive: a 10x acceleration in the rate of scientific breakthrough, specifically in medicine and longevity.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 41: Theme 5: World Models & Simulation


- Simulation as AGI Path
- Synthetic Data
- Vision-Language Limitations

<!--
ORIGINAL_NUM: 25
SECTION: Science & Simulation
SLIDE_TYPE: section
SOURCE_REFS: Genie 3, Cosmos World Foundation
SPEAKER_NOTES: To build agents, we need environments. This section covers the rise of World Models.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 42: Simulation as the Path to AGI


- Genie 3: [World models](https://arxiv.org/abs/1803.10122) enable infinite simulation environments
- Solves the robotics data bottleneck (real-world data is scarce)
- Allows training of embodied agents in 'faster than real time'
- Simulation must include counterfactuals and 'impossibilities'


*Figure from "World Models", not reproduced in this release.*
*Figure 1: Top-down schematic of a vehicle/robot negotiating a curved road segment. The red agent ...*
<!--
ORIGINAL_NUM: 26
SECTION: Science & Simulation
SLIDE_TYPE: content
SOURCE_REFS: Stephen Spencer, Philip Ball, Genie 3
FIGURE_NEED: Cycle: World Model -> Simulated Environment -> Agent Training
FIGURE_ADDED: assets/figures/slide_03/figure_07_page4.png
SPEAKER_NOTES: We can't train robots in the real world fast enough. World models provide the 'Matrix' needed to train agents at scale.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 43: Digital Organisms vs. Virtual Cells


- Eric Xing critiques current 'Virtual Cell' hype (RNA counts)
- Proposes 'Digital Organisms': Holistic simulation of life processes
- Must model morphology, mortality, and temporal dynamics
- Biology cannot be siloed; requires molecule-to-organism understanding

<!--
ORIGINAL_NUM: 22
SECTION: Science & Simulation
SLIDE_TYPE: content
SOURCE_REFS: Eric Xing - AI-Driven Digital Organism
FIGURE_NEED: Comparison: RNA Data Point vs Holistic Digital Organism Model
SPEAKER_NOTES: Xing argues that predicting gene expression numbers isn't enough. We need to simulate the life and death of the cell itself.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 44: Physical AI & Synthetic Data


- Ming-Yu Liu: Eliminate 'data' as a bottleneck via compute
- Replace Data-Network-Compute triangle with Compute-Generated Data
- [Cosmos](https://developer.nvidia.com/cosmos) World Foundation Model focuses on physical grounding
- Generates physically consistent video for training

<!--
ORIGINAL_NUM: 27
SECTION: Science & Simulation
SLIDE_TYPE: content
SOURCE_REFS: Ming-Yu Liu, Cosmos World Foundation Model
FIGURE_NEED: Diagram showing 'Compute' generating 'Data' to train 'Network'
SPEAKER_NOTES: The new paradigm is to use compute to generate the data we need, effectively trading energy for information.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 45: The Limits of Vision-Language Models


- Devin: VLRMs understand language, not images
- Success often due to linguistic reasoning, not visual comprehension
- Massive gap remains in true visual reasoning and physics
- Models can describe an image without understanding its mechanics

<!--
ORIGINAL_NUM: 28
SECTION: Science & Simulation
SLIDE_TYPE: content
SOURCE_REFS: Devin - The Case for DCVLR
FIGURE_NEED: Example of VLRM failing a simple visual physics test
SPEAKER_NOTES: Just because a model can caption an image doesn't mean it understands the physics depicted. This is a critical distinction for robotics.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 46: Society, History, and Frontiers


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Society & Context
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 47: Beyond Correlation: The Causality Imperative


- Correlational models insufficient for scientific discovery
- Jason Hartford: Failures in extrapolation expose missing mechanisms
- Ricardo Cadei: 'Rank of Illusion'—high accuracy, wrong assumptions
- Causal inference is the bridge from prediction to understanding

<!--
ORIGINAL_NUM: 51
SECTION: Society & Context
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Ricardo Cadei, Jason Hartford
FIGURE_NEED: Diagram: Correlation (Spurious) vs Causation (Mechanism)
SPEAKER_NOTES: In science, being right for the wrong reasons is dangerous. Causal models are essential to avoid the 'Rank of Illusion.'
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 48: Time Series & Causality Overview


- The 'BERT Moment' for Time Series?
- Causal Discovery
- The Rank of Illusion

<!--
ORIGINAL_NUM: 49
SECTION: Society & Context
SLIDE_TYPE: section
SOURCE_REFS: Danielle M. Robinson, Ricardo Cadei
SPEAKER_NOTES: A specific look at the Time Series and Causality tracks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 49: Time Series: The Bitter Lesson Applied


- Debate: Has Time Series reached its 'BERT moment'?
- Danielle Robinson: Forecasting biases improve benchmarks but hurt generalization
- Trade-off between specialization ([Cronos](https://github.com/amazon-science/chronos-forecasting) Bolt) and true chaos modeling
- Foundation models vs. Simple supervised models (Amit Talwalkar)

<!--
ORIGINAL_NUM: 50
SECTION: Society & Context
SLIDE_TYPE: content
SOURCE_REFS: Danielle M. Robinson, Amit Talwalkar
FIGURE_NEED: Chart comparing Foundation Models vs Simple Supervised in Time Series
SPEAKER_NOTES: The Time Series community is skeptical. Foundation models aren't yet decisively beating simple supervised baselines in this domain.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 50: Influential Papers & Historical Context


- [The Bitter Lesson](http://www.incompleteideas.net/IncsIdEas/TheBitterLesson.html)
- [AlphaFold](https://github.com/google-deepmind/alphafold)
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)

<!--
ORIGINAL_NUM: 45
SECTION: Society & Context
SLIDE_TYPE: section
SOURCE_REFS: Influential Papers Report
SPEAKER_NOTES: A look at the research that shaped the conversations at NeurIPS 2025.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 51: Top Influential Paper: The Bitter Lesson


- Rich Sutton (2019): Compute scaling beats human design
- Remains the dominant philosophy despite 'smarter scaling' calls
- Central tension: Bitter Lesson vs. Need for Efficiency
- Context for the shift to 'Agentic AI' (Sutton's new focus)


*Figure from "Attention Is All You Need", not reproduced in this release.*
*Figure N: Schematic of a Transformer encoder layer showing input token embeddings combined with p...*
<!--
ORIGINAL_NUM: 46
SECTION: Society & Context
SLIDE_TYPE: content
SOURCE_REFS: [The Bitter Lesson](http://www.incompleteideas.net/IncsIdEas/TheBitterLesson.html), Influential Papers Report
FIGURE_NEED: Quote graphic: 'General methods that leverage computation are ultimately the most effective'
FIGURE_ADDED: assets/figures/slide_52/figure_02_page3.png
SPEAKER_NOTES: Sutton's 'Bitter Lesson' hangs over the conference. While many argue for smarter methods, the history of the field still favors raw compute.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 52: Foundational Architectures


- Transformers ([Attention Is All You Need](https://arxiv.org/abs/1706.03762)) still ubiquitous
- [ResNet](https://arxiv.org/abs/1512.03385) (Deep Residual Learning) cited as the 'old shore'
- [AlphaFold](https://github.com/google-deepmind/alphafold): The gold standard for AI for Science utility
- [GPT-3](https://arxiv.org/abs/2005.14165): The catalyst for the current generative era


*Figure from "Attention Is All You Need", not reproduced in this release.*
*Figure N: Scaled dot-product attention. Query (Q) and key (K) matrices are multiplied to obtain a...*
<!--
ORIGINAL_NUM: 47
SECTION: Society & Context
SLIDE_TYPE: content
SOURCE_REFS: Influential Papers Report
FIGURE_NEED: Timeline of key papers: 2017 (Attention) -> 2020 (GPT-3) -> 2021 (AlphaFold)
FIGURE_ADDED: assets/figures/slide_52/figure_03_page4.png
SPEAKER_NOTES: The conference stands on the shoulders of these giants. Transformers remain the engine, but AlphaFold is the inspiration for utility.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 53: Emerging Classics


- [Chinchilla](https://arxiv.org/abs/2203.15556) (2022): Defined compute-optimal scaling laws
- [DQN](https://www.nature.com/articles/nature14236) (2013/2015): Foundation for the new Agentic push
- [Diffie-Hellman](https://ee.stanford.edu/~hellman/publications/24.pdf) (1976): Re-invoked for the GenAI security crisis
- [On the Measure of Intelligence](https://arxiv.org/abs/1911.01547) (Chollet, 2019): Framing the AGI debate

<!--
ORIGINAL_NUM: 48
SECTION: Society & Context
SLIDE_TYPE: content
SOURCE_REFS: Influential Papers Report
SPEAKER_NOTES: Interestingly, we are seeing a resurgence of interest in RL papers (DQN) and security papers (Diffie-Hellman) as the field pivots.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 54: Theme 8: Society, Labor & Regulation


- Responsible Innovation
- Labor Implications
- Pedestrian Privacy

<!--
ORIGINAL_NUM: 41
SECTION: Society & Context
SLIDE_TYPE: section
SOURCE_REFS: Pedestrian Privacy, Policy Enforcement
SPEAKER_NOTES: The final theme addresses the human impact and the governance structures needed.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 55: The Labor Perspective


- Critique: AI as 'pyramid scheme of human labor'
- Workers possess unique epistemic authority on AI impact
- Technical solutions must empower worker negotiation
- Avoid treating humans merely as data points for optimization

<!--
ORIGINAL_NUM: 43
SECTION: Society & Context
SLIDE_TYPE: content
SOURCE_REFS: Saif Savage, Alex Hanna, Policy Enforcement
FIGURE_NEED: Pyramid graphic with 'Human Labor' at the base supporting 'AI System'
SPEAKER_NOTES: There is a strong push to recognize the invisible human labor that powers these systems and to give those workers a voice in deployment.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 56: Pedestrian Privacy & Fundamental Rights


- Provocative Question: 'If AI violates rights, is it innovation?'
- Focus on pedestrian privacy in the era of autonomous systems
- Need for privacy-preserving computer vision
- Surveillance cannot be the default cost of automation

<!--
ORIGINAL_NUM: 44
SECTION: Society & Context
SLIDE_TYPE: content
SOURCE_REFS: Pedestrian Privacy, Position Paper on Fundamental Rights
FIGURE_NEED: Icon: Surveillance Camera with a Privacy Shield
SPEAKER_NOTES: We must question the assumption that innovation justifies rights violations. Privacy must be baked into the architecture.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 57: Responsible Innovation


- Regulation defined as a 'shaping force,' not a barrier
- Innovation must be guided by democratic values
- Integrate regulation to direct trajectory, not slow speed
- Responsive to social needs (sustainability, well-being)

<!--
ORIGINAL_NUM: 42
SECTION: Society & Context
SLIDE_TYPE: content
SOURCE_REFS: Pedestrian Privacy, Responsible Innovation
FIGURE_NEED: Diagram: Regulation acting as 'Guardrails' guiding a fast car
SPEAKER_NOTES: We need to stop viewing regulation as the enemy of speed. It is the steering mechanism that ensures we arrive at a desirable destination.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 58: The Roadmap to Reasoning


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Future Outlook
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 59: Future Directions & Roadmap


- Scale + Search + Verification
- The Human Element
- Final Takeaways

<!--
ORIGINAL_NUM: 52
SECTION: Future Outlook
SLIDE_TYPE: section
SOURCE_REFS: Summary Conclusion
SPEAKER_NOTES: Bringing it all together: Where do we go from here?
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 60: The New Formula: Scale + Search + Verification


- Scale provides the base capability ([The Bitter Lesson](http://www.incompleteideas.net/IncsIdEas/TheBitterLesson.html))
- Search provides the reasoning/inference (System 2)
- Verification provides the trust/safety (Math/Logic)
- Move from 'Generative' to 'Verifiable Agentic' AI

<!--
ORIGINAL_NUM: 53
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Summary Conclusion
FIGURE_NEED: Equation graphic: Scale + Search + Verification = Reliable AI
SPEAKER_NOTES: This is the synthesis of NeurIPS 2025. We aren't abandoning scale, but we are augmenting it with search and rigorous verification.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 61: The Human Element: Agency & Choice


- Zeynep Tufekci: 'You have the chance to say no'
- Kyu-Yong Cho: CS is about problem solving, not just artifacts
- Surya Ganguly: Maintain geometric/human meaning in science
- Technology is a choice, not an inevitability

<!--
ORIGINAL_NUM: 54
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Zeynep Tufekci, Kyu-Yong Cho, Surya Ganguly
SPEAKER_NOTES: A reminder that the trajectory of AI is decided by the researchers in the room. It is not a force of nature.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 62: Key Takeaway 1: The Trust Crisis


- Good-Enough Intelligence threatens institutional trust
- Verification is the primary technical bottleneck
- Adoption stalls without 'proof of correctness'
- Solution: Cryptographic provenance and formal methods

<!--
ORIGINAL_NUM: 55
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Executive Summary, Theme 3, Theme 7
FIGURE_NEED: Icon: Broken Shield (Trust Crisis)
SPEAKER_NOTES: If we can't trust it, we can't use it for critical tasks. Trust is the defining challenge of 2025.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 63: Key Takeaway 2: The Scientific Leap


- AI is moving from 'Chat' to 'Discovery'
- 10x acceleration in biology and materials science
- Requires extrapolation and causal modeling
- Digital Organisms > Virtual Cells

<!--
ORIGINAL_NUM: 56
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Theme 4, Mengdi Wang
FIGURE_NEED: Icon: DNA Helix / Atom (Scientific Leap)
SPEAKER_NOTES: The most tangible value of AI in the next decade will likely be in the physical sciences, not just in language tasks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 64: Key Takeaway 3: The Agentic Shift


- From static datasets to continual experience
- Rich Sutton's vision of autonomous learning
- Open-ended algorithms that define their own goals
- Requires new evaluation paradigms (beyond static tests)


*Figure from "Playing Atari with Deep Reinforcement Learning (DQN)", not reproduced in this release.*
*Figure N: Temporal variation of a measured quantity across video frames (left), with representati...*
<!--
ORIGINAL_NUM: 57
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Theme 2, Rich Sutton
FIGURE_NEED: Icon: Robot Head / Gear (Agentic Shift)
FIGURE_ADDED: assets/figures/slide_64/figure_03_page7.png
SPEAKER_NOTES: We are finally building the agents that RL researchers have dreamed of for decades.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 65: Key Takeaway 4: The Evaluation Gap


- Current benchmarks are obsolete upon release
- We are flying blind without reliable metrics
- Need for dynamic, private, and agent-based evals
- Safety cannot be assured via static testing

<!--
ORIGINAL_NUM: 58
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Theme 6, Christian Muise
FIGURE_NEED: Icon: Ruler / Target (Evaluation Gap)
SPEAKER_NOTES: We need a revolution in metrology (measurement) to match the revolution in capability.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 66: Final Call to Action


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Closing
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 67: Final Call to Action


- Build 'Diffie-Hellman for GenAI' (Security)
- Develop 'Vericoding' systems (Reliability)
- Focus on 'Open-Ended Algorithms' (Discovery)
- Address the 'Good-Enough' risk (Society)


*Figure from "New Directions in Cryptography (Diffie-Hellman)", not reproduced in this release.*
*Figure 3: Block diagram of a secure cryptosystem used to define a one-way function. With a fixed ...*
<!--
ORIGINAL_NUM: 59
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Test of Time Award, Max Tegmark, AI4Mat
FIGURE_NEED: Checklist graphic of the 4 calls to action
FIGURE_ADDED: assets/figures/slide_01/figure_08_page8.png
SPEAKER_NOTES: These are the marching orders for the community for the next year.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 68: Conclusion: The Age of Discovery


- We have left the shore of static architectures
- We are navigating toward reasoning and agency
- The path requires rigorous science, not just scale
- NeurIPS 2025: The pivot from Hype to Reality

<!--
ORIGINAL_NUM: 60
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Kaiming He, Executive Summary
FIGURE_NEED: Inspirational image: Ship heading toward a new horizon
SPEAKER_NOTES: To quote Kaiming He, we are in the middle of the Atlantic. It's an exciting, dangerous, and pivotal time to be a researcher.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

<!-- SANITY_CHECK: 2026-02-07T05:31:51.273339 -->
<!-- QUALITY: needs_fixes -->
<!-- ISSUES_FIXED: 8 -->
<!-- SLIDES_REMOVED: 0 -->

<!-- Hyperlinks enriched (hybrid): 2026-02-07T05:40:58.934905 -->
<!-- Dictionary links: 13, Agent links: 12, Total: 25 -->

<!-- Images added: 2026-02-07T08:22:40.131313 -->
