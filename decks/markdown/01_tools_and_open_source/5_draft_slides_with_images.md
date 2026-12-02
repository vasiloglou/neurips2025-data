# 01 Tools And Open Source at NeurIPS 2025

<!--
REFLOW_PASS: 2026-02-07T04:33:14.972802
GENERATED: 2026-02-07T03:44:13.822369
TOPIC: 01_tools_and_open_source
GENERATOR: enrich_hyperlinks_hybrid.py (Pass 4.5)
-->

---


COHERENCE_SCORE: 9

---

## Slide 1: Tools and Open Source at NeurIPS 2025


- Deep analysis of the transition from demos to production systems
- Evaluation of the 'Demo Soup' crisis in agent frameworks
- Breakthroughs in Physical AI, Code Agents, and Radical Transparency
- Comprehensive review of 50+ new tools and benchmarks


*Figure from "OpenHands: An Open Platform for AI Software Developers as Generalist Agents", not reproduced in this release.*
*Figure N: Screenshot of an AI-assisted analysis pipeline for the All-Hands-AI/OpenHands GitHub re...*
<!--
ORIGINAL_NUM: 1
SECTION: Opening Context
SLIDE_TYPE: section
SOURCE_REFS: Executive Summary
FIGURE_NEED: Title slide with NeurIPS 2025 branding and icons for Code, Robotics, and Open Source
FIGURE_ADDED: assets/figures/slide_03/figure_01_page2.png
SPEAKER_NOTES: Welcome. This presentation covers the critical shift in AI tooling observed at NeurIPS 2025, moving from impressive proofs-of-concept to reliable, production-grade systems.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 2: Agenda


- The Maturation Imperative
- Structuring Generative Compute
- Rethinking Model Evaluation
- Scaling Autonomous Coding
- Simulating Physical Reality
- Accelerating Scientific Discovery
- Optimizing Production Systems
- Exploring Cognitive Frontiers

<!--
SLIDE_TYPE: agenda
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 3: Executive Summary: From Hype to Reliability


- Field grappling with gap between demos and production reliability
- Static benchmarks ([SWE-Bench](https://github.com/princeton-nlp/SWE-bench) Verified) overstate capability by 50+ points
- Open-source agents ([OpenHands](https://github.com/All-Hands-AI/OpenHands)) now rival proprietary models
- Physical AI enters deployment phase with [NVIDIA Cosmos](https://developer.nvidia.com/cosmos)


*Figure from "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?", not reproduced in this release.*
*Figure 1: Schematic overview of an LLM-assisted repair workflow. Given an issue description and a...*
<!--
ORIGINAL_NUM: 2
SECTION: Opening Context
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Executive Summary, Major Theme 1
FIGURE_NEED: Comparison chart showing 'Demo Capability' vs 'Production Reliability'
FIGURE_ADDED: assets/figures/slide_03/figure_01_page1.png
SPEAKER_NOTES: The headline from NeurIPS is that while demos are easier than ever, production reliability remains elusive. We see a massive gap between benchmark scores and real-world utility.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 4: Key Theme: The 'Demo Soup' Problem


- Agent frameworks excel at proofs-of-concept but fail at scale
- Current 'essay prompts' are brittle and hard to maintain
- Security risks arise from mixing control instructions with user input
- Inference costs balloon with endless prompt growth

<!--
ORIGINAL_NUM: 3
SECTION: Opening Context
SLIDE_TYPE: content
SOURCE_REFS: introduction-to-generative-computing, IBM Mellea
FIGURE_NEED: Visual metaphor of 'spaghetti code' applied to prompt engineering
SPEAKER_NOTES: IBM Research coined the term 'Demo Soup.' It describes the messy, unmaintainable state of current agent frameworks that mix logic and data in giant text prompts.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 5: Key Theme: Benchmark Contamination Crisis


- Static benchmarks are compromised by training data leakage
- Top models score 76-81% on public [SWE-Bench](https://github.com/princeton-nlp/SWE-bench) Verified
- Same models drop to ~23% on private [SWE-Bench](https://github.com/princeton-nlp/SWE-bench) Pro
- Shift required toward dynamic, time-segmented evaluation


*Figure from "LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code", not reproduced in this release.*
*Figure N: PASS@1 performance comparison across models on four tasks—code generation, self-repair,...*
<!--
ORIGINAL_NUM: 4
SECTION: Opening Context
SLIDE_TYPE: content
SOURCE_REFS: SWE-bench Goes Live!, Major Theme 2
FIGURE_NEED: Bar chart showing the 76% vs 23% performance drop
FIGURE_ADDED: assets/figures/slide_05/figure_06_page12.png
SPEAKER_NOTES: The most alarming finding is the contamination crisis. When models are tested on private, unseen code, performance drops by over 50 percentage points.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 6: Structuring Generative Compute


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Agent Architecture
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 7: Theme 1: Solving 'Demo Soup' with Generative Computing


- [IBM Research](https://research.ibm.com/blog/generative-computing-mellea)'s critique of current agent architectures
- The [Mellea](https://research.ibm.com/blog/generative-computing-mellea) library solution
- Moving from prompts to structured programs

<!--
ORIGINAL_NUM: 5
SECTION: Agent Architecture
SLIDE_TYPE: section
SOURCE_REFS: introduction-to-generative-computing
FIGURE_NEED: Section divider with code/structure iconography
SPEAKER_NOTES: Let's dive deeper into the 'Demo Soup' problem and IBM's proposed solution: Generative Computing.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 8: Agent Bottlenecks: Context, Planning, & Reliability


- - Maintainability: Prompts are over-engineered and model-specific
- Security: 'Security by prayer' mixes instructions and data
- Efficiency: Requires massive models (70B+) for basic tasks
- **Security:** 'Security by prayer' mixes instructions and data
- **Efficiency:** Requires massive models (70B+) for basic tasks

<!--
ORIGINAL_NUM: 6
SECTION: Agent Architecture
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: introduction-to-generative-computing, Slide 21
FIGURE_NEED: Triangle diagram labeled Maintainability, Security, Efficiency
SPEAKER_NOTES: IBM identifies three fatal flaws. The most critical is 'security by prayer'—hoping the model distinguishes between your instructions and the user's input.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 9: Mellea: Structured Generative Programming


- Replaces 'essay prompts' with structured programs
- Enforces compositional contracts between modules
- Utilizes task decomposition with information hiding
- Treats LLM interactions as typed function calls

<!--
ORIGINAL_NUM: 7
SECTION: Agent Architecture
SLIDE_TYPE: content
SOURCE_REFS: introduction-to-generative-computing, [mellea](https://research.ibm.com/blog/generative-computing-mellea).ai
FIGURE_NEED: Code snippet comparison: Giant Prompt vs. Mellea Function
SPEAKER_NOTES: Mellea isn't just another agent framework. It treats LLMs as components in a standard software engineering pipeline, enforcing types and contracts.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 10: Mellea Performance Impact


- 8B models ([Mellea](https://research.ibm.com/blog/generative-computing-mellea)) match 70B models (Essay Prompts)
- Significant reduction in inference latency and cost
- Improves accuracy on identical models via structure
- Creates auditable code artifacts instead of prompt logs

<!--
ORIGINAL_NUM: 8
SECTION: Agent Architecture
SLIDE_TYPE: content
SOURCE_REFS: introduction-to-generative-computing, Slide 33
FIGURE_NEED: Performance graph: 8B Mellea bar equal to 70B Standard bar
SPEAKER_NOTES: The results are striking. By structuring the logic in code rather than text, an 8-billion parameter model can match the performance of a 70-billion parameter model.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 11: The Lesson from Software Engineering


- "You take the software architecture... designed to make it very easy to build demos, and then you try to build a large-scale system... and the whole thing becomes an exercise in obscuration."

<!--
ORIGINAL_NUM: 9
SECTION: Agent Architecture
SLIDE_TYPE: quote
SOURCE_REFS: Nathan Fulton, introduction-to-generative-computing
FIGURE_NEED: None
SPEAKER_NOTES: Nathan Fulton draws a parallel to the 1970s 'Programming in the Small vs. Large.' What works for a script doesn't work for a system.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 12: Rethinking Model Evaluation


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Evaluation Methodology
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 13: Theme 2: The Benchmark Crisis


- Static benchmarks are dead
- The rise of dynamic evaluation
- Measuring evaluation noise

<!--
ORIGINAL_NUM: 10
SECTION: Evaluation Methodology
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 2
FIGURE_NEED: Section divider with 'Warning' or 'Caution' iconography
SPEAKER_NOTES: Next, we examine why you can no longer trust the leaderboard numbers you see on Twitter or Hugging Face.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 14: Static Benchmarks: The Contamination Problem


- Models trained on open GitHub repositories memorize issues
- [SWE-Bench](https://github.com/princeton-nlp/SWE-bench) Verified issues are publicly accessible
- High risk that models have 'seen the test set'
- Result: Artificial inflation of capabilities

<!--
ORIGINAL_NUM: 11
SECTION: Evaluation Methodology
SLIDE_TYPE: content
SOURCE_REFS: SWE-bench Goes Live!, Advancing Rigor
FIGURE_NEED: Venn diagram showing overlap between 'Training Data' and 'Test Data'
SPEAKER_NOTES: Because models are trained on the entire internet, including GitHub, they have likely seen the exact bugs they are being asked to fix in static benchmarks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 15: SWE-Bench Pro: Quantifying the Performance Gap


- - [SWE-Bench](https://github.com/princeton-nlp/SWE-bench) Verified: 76-81% (Public Repos)
- [SWE-Bench](https://github.com/princeton-nlp/SWE-bench) Pro: ~23% (Private/Copyleft Repos)
- **[SWE-Bench](https://github.com/princeton-nlp/SWE-bench) Pro:** ~23% (Private/Copyleft Repos)
- Uses private proprietary codebases for evaluation
- Represents true enterprise coding capability


*Figure from "LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code", not reproduced in this release.*
*Figure N: LiveCodeBench results across models. Left: radar plot comparing category-wise performan...*
<!--
ORIGINAL_NUM: 12
SECTION: Evaluation Methodology
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: [SWE-Bench Pro](https://scale.com/blog/swe-bench-pro), Scale AI
FIGURE_NEED: Side-by-side metric comparison highlighting the gap
FIGURE_ADDED: assets/figures/slide_05/figure_02_page3.png
SPEAKER_NOTES: This is the most important metric in the deck. The 50-point drop when moving to private repos proves that current models are overfitting to public benchmarks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 16: Solution: LiveCodeBench


- Collects problems from LeetCode/AtCoder *after* model training cutoff
- Time-segmented evaluation detects contamination
- Identified contamination in GPT-4o and DeepSeek
- Prevents memorization by using fresh data


*Figure from "LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code", not reproduced in this release.*
*Figure 1: Overview of a program-synthesis and verification workflow for an array-frequency task. ...*
<!--
ORIGINAL_NUM: 13
SECTION: Evaluation Methodology
SLIDE_TYPE: content
SOURCE_REFS: [LiveCodeBench](https://livecodebench.github.io/), NeurIPS 2024/2025
FIGURE_NEED: Timeline graphic showing 'Training Cutoff' vs 'Problem Release Date'
FIGURE_ADDED: assets/figures/slide_05/figure_03_page6.png
SPEAKER_NOTES: LiveCodeBench solves this by only testing models on problems released *after* the model was trained. It's the only way to ensure zero contamination.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 17: Solution: SWE-Bench-Live


- Continuously updates with new GitHub issues
- Found 22.96% score on old instances vs 18.89% on new ones
- Confirms overfitting to static snapshots
- Essential for long-term agent monitoring

<!--
ORIGINAL_NUM: 14
SECTION: Evaluation Methodology
SLIDE_TYPE: content
SOURCE_REFS: SWE-Bench-Live, Major Theme 2
FIGURE_NEED: Line graph showing performance degradation on newer issues
SPEAKER_NOTES: SWE-Bench-Live takes this further by continuously scraping GitHub. We see performance drop on newer issues, confirming the overfitting hypothesis.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 18: Juries, Not Judges


- Single LLM judges (e.g., [GPT-4](https://openai.com/gpt-4)) are insufficient
- - Jury-on-Demand: Dynamically assembles judge panels
- Panel selection based on task complexity and data distribution
- Significantly outperforms static judge setups

<!--
ORIGINAL_NUM: 16
SECTION: Evaluation Methodology
SLIDE_TYPE: content
SOURCE_REFS: Freddy Lecue, [Juries, Not Judges](https://neurips.cc/virtual/2025/session/juries-not-judges-industry-scale-evaluation-of-trustworthy-ai-via-dynamic-llm)!
FIGURE_NEED: Diagram: Task Input -> Dynamic Selector -> Panel of 3 Models
SPEAKER_NOTES: Instead of relying on one 'God model' to judge everything, we need dynamic juries that adapt to the specific difficulty of the task at hand.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 19: Measuring Evaluation Noise


- Current leaderboards lack statistical significance
- Noise decomposed into: Prediction, Data, and Total Noise
- Paired testing required for valid comparisons
- Small sample sizes in agent benchmarks amplify noise

<!--
ORIGINAL_NUM: 15
SECTION: Evaluation Methodology
SLIDE_TYPE: content
SOURCE_REFS: Sida Wang, Measuring all the noises
FIGURE_NEED: Statistical distribution curve showing overlap between models
SPEAKER_NOTES: Sida Wang's research shows that many 'wins' on leaderboards are just statistical noise. Without paired testing, small differences are meaningless.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 20: New Metrics for Benchmark Quality


- - Hardness: Measured via Item Response Theory
- Severability: Stability of model rankings
- Diversity: Semantic dissimilarity of questions
- **Severability:** Stability of model rankings
- **Diversity:** Semantic dissimilarity of questions
- Finding: MMLU and MATH500 are now too easy/saturated

<!--
ORIGINAL_NUM: 17
SECTION: Evaluation Methodology
SLIDE_TYPE: content
SOURCE_REFS: Tihai Yao, The Measure of All Measures
FIGURE_NEED: Radar chart showing benchmark quality across the 3 metrics
SPEAKER_NOTES: We are now evaluating the benchmarks themselves. Tihai Yao's work suggests standard benchmarks like MMLU have lost their discriminatory power.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 21: Scaling Autonomous Coding


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Coding Agents
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 22: Theme 3: Code Agents & OpenHands


- The rise of open-source coding agents
- [OpenHands](https://github.com/All-Hands-AI/OpenHands) architecture and performance
- New paradigms in code evaluation

<!--
ORIGINAL_NUM: 18
SECTION: Coding Agents
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 3
FIGURE_NEED: Section divider with coding terminal visuals
SPEAKER_NOTES: Moving to tools: OpenHands has emerged as the definitive open-source leader for code generation agents.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 23: OpenHands: The Open Source Leader


- - #1 on [SWE-Bench](https://github.com/princeton-nlp/SWE-bench) Verified: 60.6% accuracy
- #1 on Multi-[SWE-Bench](https://github.com/princeton-nlp/SWE-bench): Top across 8 languages
- **#1 on Multi-[SWE-Bench](https://github.com/princeton-nlp/SWE-bench):** Top across 8 languages
- Fully open-source platform (formerly OpenDevin)
- Includes Agent SDK and web application

<!--
ORIGINAL_NUM: 19
SECTION: Coding Agents
SLIDE_TYPE: content
SOURCE_REFS: [OpenHands](https://github.com/All-Hands-AI/OpenHands), deep-learning-for-code-in-the-agentic-era
FIGURE_NEED: Logo of OpenHands and badge showing '#1 SWE-Bench'
SPEAKER_NOTES: OpenHands is not just a model; it's a platform. It currently holds the top spot among open-source systems on the verified benchmark.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 24: OpenHands Architecture Philosophy


- - Single-Agent Approach: Flexible, unified solver
- Contrasts with MetaGPT's rigid multi-agent hierarchy
- Avoids complexity of 'Boss -> Manager -> Engineer' chains
- Proves simpler architectures often generalize better

<!--
ORIGINAL_NUM: 20
SECTION: Coding Agents
SLIDE_TYPE: content
SOURCE_REFS: deep-learning-for-code-in-the-agentic-era, Slide 53
FIGURE_NEED: Diagram contrasting Single Agent loop vs. Multi-Agent Hierarchy
SPEAKER_NOTES: Interestingly, OpenHands wins by being simpler. It rejects the complex role-playing hierarchies of MetaGPT in favor of a robust single-agent loop.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 25: Scaling Intelligence: The Shift to Inference-Time Compute


- - Uses Critic Model to select best solutions
- Finetuned Qwen 2.5 Coder Instruct 32B as critic
- Selects from multiple agent attempts (Best-of-N)
- Achieves SOTA without massive parameter counts

<!--
ORIGINAL_NUM: 21
SECTION: Coding Agents
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: OpenHands Blog, Model Merging Presentation
FIGURE_NEED: Flowchart: Generate N solutions -> Critic evaluates -> Select Best
SPEAKER_NOTES: The secret sauce is inference-time scaling. They generate multiple solutions and use a specialized 'critic' model to pick the winner.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 26: TerminalBench: Sandboxed Evaluation


- Evaluates agents on real terminal usage (Docker)
- Tasks defined as containers with test suites
- Moves beyond text generation to environment manipulation
- Tests file operations, git workflows, and builds


*Figure from "TerminalBench: Benchmarking Language Models as Terminal Agents", not reproduced in this release.*
*Figure N: Resolution rate (percentage) across evaluated models and agent/tooling setups. Horizont...*
<!--
ORIGINAL_NUM: 22
SECTION: Coding Agents
SLIDE_TYPE: content
SOURCE_REFS: Ludwig Schmidt, [TerminalBench](https://arxiv.org/abs/2601.11868)
FIGURE_NEED: Screenshot of a terminal interface or Docker logo
FIGURE_ADDED: assets/figures/slide_26/figure_01_page3.png
SPEAKER_NOTES: Code isn't just text; it's action. TerminalBench evaluates agents inside Docker containers, testing their ability to actually use the command line.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 27: SWE-Perf: Performance Optimization


- First benchmark for code *performance* (speed/memory)
- Evaluates optimization of Pandas/SQLite operations
- Moves beyond functional correctness
- Critical for enterprise cost reduction


*Figure from "SWE-Perf: Benchmarking LLMs on Code Performance Optimization", not reproduced in this release.*
*Figure N: Performance improvement (\u0394 performance, %) across repository groups (xarray, sklea...*
<!--
ORIGINAL_NUM: 23
SECTION: Coding Agents
SLIDE_TYPE: content
SOURCE_REFS: Xinyi He, [SWE-Perf](https://arxiv.org/abs/2507.12415v1)
FIGURE_NEED: Speedometer icon indicating 'Faster Code'
FIGURE_ADDED: assets/figures/slide_27/figure_04_page10.png
SPEAKER_NOTES: SWE-Perf asks a new question: Can the agent make the code faster? This is the first benchmark to measure optimization rather than just correctness.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 28: Verifiable Code Generation


- - [Verina](https://arxiv.org/abs/2505.23135) Benchmark: Requires code + specs + proofs
- Current models struggle (single-digit success)
- Specialized systems (Harmonic) showing rapid progress
- Shift toward formally verified software (Dafny/Lean)


*Figure from "Verina: A Unified Platform for Evaluating Verifiable Code Generation", not reproduced in this release.*
*Figure N: Formal specification (pre- and postconditions) and theorem statement for a function `re...*
<!--
ORIGINAL_NUM: 24
SECTION: Coding Agents
SLIDE_TYPE: content
SOURCE_REFS: Dawn Song, Verina
FIGURE_NEED: Diagram: Code + Proof = Verified Artifact
FIGURE_ADDED: assets/figures/slide_28/figure_01_page4.png
SPEAKER_NOTES: Security demands verification. Verina tests if an agent can write the code AND the mathematical proof that the code is correct.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 29: Simulating Physical Reality


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Physical AI
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 30: Theme 4: Physical AI & NVIDIA Cosmos


- - The 'ChatGPT Moment' for Robotics
- [World Foundation Models](https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-world-foundation-model-platform-to-accelerate-physical-ai-development)
- Simulation as the new training ground
- Democratizes physical AI for all developers
- World Foundation Models
- Simulation as the new training ground
- "The ChatGPT moment for robotics is coming"
- Democratizes physical AI for all developers
- Provides World Foundation Models (WFM)


*Figure from "Cosmos World Foundation Model Platform for Physical AI", not reproduced in this release.*
*Figure N: Qualitative frame sequences demonstrating model behavior across training stages and tas...*
<!--
ORIGINAL_NUM: 25
SECTION: Physical AI
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 4
FIGURE_NEED: Section divider with robot/simulation imagery
FIGURE_ADDED: assets/figures/slide_30/figure_01_page2.png
SPEAKER_NOTES: 2025 is the year of Physical AI. NVIDIA's Cosmos platform aims to do for robotics what GPT did for text.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 31: BEHAVIOR-1K: ImageNet for Robotics


- Benchmark of 1,000 household activities in simulation
- Standardized evaluation for physical agents
- Aims to solve the fragmentation of robot benchmarks
- Focuses on long-horizon, complex tasks

<!--
ORIGINAL_NUM: 30
SECTION: Physical AI
SLIDE_TYPE: content
SOURCE_REFS: Fei-Fei Li, Ruohan Zhang
FIGURE_NEED: Grid of images showing various household robot tasks
SPEAKER_NOTES: To measure progress, we need a standard. BEHAVIOR-1K attempts to be the 'ImageNet' for robotics, covering 1,000 diverse household tasks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 32: Cosmos Platform Components


- - [Cosmos](https://developer.nvidia.com/cosmos)-Predict2.5: Simulates future world states
- [Cosmos](https://developer.nvidia.com/cosmos)-Transfer2.5: Spatial control inputs
- [Cosmos](https://developer.nvidia.com/cosmos)-Reason2: Physical common sense/reasoning
- Guardrails: Safety controls for physical action
- **[Cosmos](https://developer.nvidia.com/cosmos)-Transfer2.5:** Spatial control inputs
- **[Cosmos](https://developer.nvidia.com/cosmos)-Reason2:** Physical common sense/reasoning
- **Guardrails:** Safety controls for physical action


*Figure from "Cosmos World Foundation Model Platform for Physical AI", not reproduced in this release.*
*Figure N: Block-diagram overview of a causal 3D spatiotemporal processing pipeline, showing a seq...*
<!--
ORIGINAL_NUM: 27
SECTION: Physical AI
SLIDE_TYPE: content
SOURCE_REFS: Cosmos Presentation, Slide 21
FIGURE_NEED: Architecture stack diagram of Cosmos components
FIGURE_ADDED: assets/figures/slide_30/figure_11_page14.png
SPEAKER_NOTES: The platform is modular. It includes prediction models for simulation, transfer models for control, and reasoning models for planning.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 33: World Foundation Models


- Generate physics-based videos from text/sensor data
- Model object permanence and physical interactions
- Enable real-time next-token prediction for reality
- Available sizes: 4B to 14B parameters


*Figure from "Cosmos World Foundation Model Platform for Physical AI", not reproduced in this release.*
*Figure N: Quantitative evaluation of continuous (CV) and discrete (DV) video tokenizers on the DA...*
<!--
ORIGINAL_NUM: 28
SECTION: Physical AI
SLIDE_TYPE: content
SOURCE_REFS: Cosmos Presentation, Slide 20
FIGURE_NEED: Visual of video generation predicting next frames
FIGURE_ADDED: assets/figures/slide_30/figure_14_page16.png
SPEAKER_NOTES: These models understand physics. They can predict what happens next in a video, effectively simulating reality for the robot to learn in.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 34: Industry Adoption


- - Humanoids: 1X, Figure AI, Agility Robotics
- Industrial: Agile Robots, IntBot
- Autonomous Vehicles: Waabi, XPENG, Uber
- **Industrial:** Agile Robots, IntBot
- **Autonomous Vehicles:** Waabi, XPENG, Uber
- Validates transition from research to deployment

<!--
ORIGINAL_NUM: 29
SECTION: Physical AI
SLIDE_TYPE: content
SOURCE_REFS: Cosmos Presentation, Industry Adoption
FIGURE_NEED: Logos of partner companies (Figure, Uber, etc.)
SPEAKER_NOTES: This isn't theoretical. Major players in humanoids and autonomous vehicles are already building on top of the Cosmos platform.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 35: Accelerating Scientific Discovery


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Open Science
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 36: Theme 5: Radical Transparency (LLM360)


- Redefining 'Open Source' in AI
- The [K2-V2](https://huggingface.co/LLM360/K2-V2) Model Release
- Reproducibility as a core value

<!--
ORIGINAL_NUM: 31
SECTION: Open Science
SLIDE_TYPE: section
SOURCE_REFS: Major Theme 5
FIGURE_NEED: Section divider with 'Open Lock' or 'Glass Box' imagery
SPEAKER_NOTES: In a world of 'open weights' but closed data, LLM360 is pushing for radical transparency.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 37: Why Full Transparency Matters


- - Reproducibility: Verify exact training dynamics
- Research: Study how capabilities emerge over time
- Trust: Complete visibility into data sources
- Democratization: Enables smaller labs to build on top
- **Research:** Study how capabilities emerge over time
- **Trust:** Complete visibility into data sources
- **Democratization:** Enables smaller labs to build on top

<!--
ORIGINAL_NUM: 34
SECTION: Open Science
SLIDE_TYPE: content
SOURCE_REFS: LLM360, Major Theme 5
FIGURE_NEED: Icon set: Microscope (Research), Handshake (Trust), People (Democratization)
SPEAKER_NOTES: Transparency allows researchers to study *how* models learn, not just what they learned. It's essential for the science of AI.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 38: LLM360: A Blueprint for Reproducible AI


- Releases **all** training code and 10TB+ of data
- Provides 500+ intermediate checkpoints
- Includes training logs and raw evaluation outputs
- Goal: Full reproducibility of the training run

<!--
ORIGINAL_NUM: 32
SECTION: Open Science
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: LLM360, law-2025-bridging-language-agent-and-world-models
FIGURE_NEED: List comparison: 'What they release' vs 'What we release'
SPEAKER_NOTES: Most 'open' models just give you the final weights. LLM360 gives you the data, the logs, the code, and every checkpoint along the way.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 39: K2-V2: Fully Open, High Performance


- 70B-parameter dense transformer
- Outperforms Qwen2.5-72B on key metrics
- Strong long-context consistency
- Deep mathematical understanding

<!--
ORIGINAL_NUM: 33
SECTION: Open Science
SLIDE_TYPE: content
SOURCE_REFS: LLM360 [K2-V2](https://huggingface.co/LLM360/K2-V2) Report
FIGURE_NEED: Performance chart comparing K2-V2 to Qwen2.5
SPEAKER_NOTES: This isn't a toy model. K2-V2 is a 70B parameter beast that rivals the best open-weight models while being fully transparent.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 40: Theme 6: AI for Science


- From code generation to lab automation
- The 'Lab Operating System'
- Biology, Chemistry, and Materials infrastructure

<!--
ORIGINAL_NUM: 35
SECTION: Open Science
SLIDE_TYPE: section
SOURCE_REFS: Exhaustive Extraction - AI for Science
FIGURE_NEED: Section divider with DNA/Molecule/Lab imagery
SPEAKER_NOTES: AI is moving into the wet lab. We are seeing the emergence of 'Self-Driving Labs' powered by specialized AI infrastructure.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 41: ToolUniverse: The Biomedical Ecosystem


- Ecosystem of 700+ biomedical tools (APIs, databases)
- Connects LLMs to specialized scientific utilities
- Enables dynamic composition of 'AI Scientists'
- Standardized protocol for tool orchestration

<!--
ORIGINAL_NUM: 36
SECTION: Open Science
SLIDE_TYPE: content
SOURCE_REFS: Marinka Zitnick, ToolUniverse
FIGURE_NEED: Network diagram connecting 'Agent' to various 'Bio Tools'
SPEAKER_NOTES: ToolUniverse is like an App Store for biological agents. It gives LLMs access to 700+ specialized tools to perform actual science.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 42: LabOS & LabSuperVision


- - LabOS: AI-XR system using smart glasses for scientists
- LabSuperVision: Benchmark for visual reasoning in labs
- Guides wet-lab workflows via augmented reality
- **LabSuperVision:** Benchmark for visual reasoning in labs
- Detects issues like reagent contamination visually

<!--
ORIGINAL_NUM: 37
SECTION: Open Science
SLIDE_TYPE: content
SOURCE_REFS: Le Cong, Mengdi Wang
FIGURE_NEED: Concept image of scientist wearing AR glasses in a lab
SPEAKER_NOTES: LabOS puts AI on your face. It uses smart glasses to guide scientists through experiments and visually detect errors in real-time.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 43: Virtual Cell Platform


- Integrated ecosystem for single-cell transcriptomics
- Provides instant access to multimodal cell data
- Separates modeling from data wrangling
- Includes 20+ standardized performance metrics

<!--
ORIGINAL_NUM: 40
SECTION: Open Science
SLIDE_TYPE: content
SOURCE_REFS: Liz Fosbender, Virtual Cell Platform
FIGURE_NEED: Dashboard screenshot of cell data visualization
SPEAKER_NOTES: Biologists spend too much time wrangling data. The Virtual Cell Platform handles the data engineering so researchers can focus on the modeling.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 44: Torch-Molecule


- Deep learning library for molecular discovery
- Designed for Scikit-learn like accessibility
- Addresses issue of unmaintained academic code
- Standardizes molecular graph learning

<!--
ORIGINAL_NUM: 39
SECTION: Open Science
SLIDE_TYPE: content
SOURCE_REFS: Gong Liu, Torch-Molecule
FIGURE_NEED: Code snippet showing simple molecule loading
SPEAKER_NOTES: Torch-Molecule aims to be the Scikit-learn of chemistry—reliable, maintained, and easy to use for molecular discovery.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 45: Materials: LeMat-GenBench


- Unified evaluation for crystal generative models
- Standardizes metrics: Stability, Uniqueness, Novelty
- Uses ML interatomic potentials (faster than DFT)
- Accelerates discovery of new materials

<!--
ORIGINAL_NUM: 38
SECTION: Open Science
SLIDE_TYPE: content
SOURCE_REFS: Alexandre Duval, LeMat-GenBench
FIGURE_NEED: Crystal structure visualization
SPEAKER_NOTES: In materials science, LeMat-GenBench provides a standard way to evaluate if a generated crystal structure is actually stable and novel.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 46: CURE-Bench: Clinical Reasoning


- Benchmark for therapeutic decision-making
- Finding: Agentic models (with tools) outperform pure LLMs
- Evaluates alignment with clinical criteria
- Critical for safe medical AI deployment

<!--
ORIGINAL_NUM: 41
SECTION: Open Science
SLIDE_TYPE: content
SOURCE_REFS: [CURE-Bench](https://neurips.cc/virtual/2025/session/cure-bench-competition-on-reasoning-models-for-drug-decision-making-in) Competition
FIGURE_NEED: Bar chart: 'Pure LLM' vs 'Agentic LLM' in clinical accuracy
SPEAKER_NOTES: CURE-Bench proves that in medicine, you need tools. Agents that can look up medical data outperform those that rely solely on memorized knowledge.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 47: Optimizing Production Systems


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Infrastructure & Domains
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 48: Theme 7: Infrastructure & Optimization


- Energy efficiency
- Edge deployment
- Distributed training


*Figure from "Zeus: Understanding and Optimizing GPU Energy Consumption of DNN Training", not reproduced in this release.*
*Figure N: Normalized energy usage (lower is better) across multiple workloads/configurations comp...*
<!--
ORIGINAL_NUM: 42
SECTION: Infrastructure & Domains
SLIDE_TYPE: section
SOURCE_REFS: Exhaustive Extraction - Hardware
FIGURE_NEED: Section divider with chip/server rack imagery
FIGURE_ADDED: assets/figures/slide_49/figure_01_page2.png
SPEAKER_NOTES: Now we look at the plumbing. How do we train these models efficiently and deploy them everywhere?
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 49: Zeus: Energy Benchmarking


- Library for measuring GPU energy consumption
- Abstracts hardware details for precise profiling
- Treats energy as a first-class optimization metric
- Formulates energy optimization as a bandit problem


*Figure from "Zeus: Understanding and Optimizing GPU Energy Consumption of DNN Training", not reproduced in this release.*
*Figure 10: Comparison of normalized energy (ETA) and training time (TTA) across multiple workload...*
<!--
ORIGINAL_NUM: 43
SECTION: Infrastructure & Domains
SLIDE_TYPE: content
SOURCE_REFS: Jae-Won Chung, [Zeus](https://arxiv.org/abs/2208.06102)
FIGURE_NEED: Graph showing Energy vs. Accuracy trade-off
FIGURE_ADDED: assets/figures/slide_49/figure_07_page11.png
SPEAKER_NOTES: AI consumes massive power. Zeus allows developers to measure and optimize energy usage just like they optimize for accuracy or latency.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 50: Apple MLX: On-Device Power


- Array framework optimized for Apple Silicon
- Unified memory leverages CPU and GPU together
- Demonstrated 1T parameter model on Mac Studio cluster
- Powers local inference tools like [LM Studio](https://lmstudio.ai/)

<!--
ORIGINAL_NUM: 47
SECTION: Infrastructure & Domains
SLIDE_TYPE: content
SOURCE_REFS: Apple MLX, on-device-edge-ai
FIGURE_NEED: Apple Silicon chip diagram showing Unified Memory
SPEAKER_NOTES: Apple's MLX is a game changer for local AI. It allows massive models to run on Macs by efficiently using unified memory.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 51: ExecuTorch: Edge Deployment


- [PyTorch](https://pytorch.org)-native runtime for edge devices
- Deploys to wearables, phones, and embedded systems
- Reduces deployment time from months to weeks
- Unified compiler stack for heterogeneous backends

<!--
ORIGINAL_NUM: 44
SECTION: Infrastructure & Domains
SLIDE_TYPE: content
SOURCE_REFS: Andrey, ExecuTorch
FIGURE_NEED: Diagram: PyTorch Model -> ExecuTorch -> Phone/Watch/VR
SPEAKER_NOTES: ExecuTorch brings PyTorch to the edge. It streamlines the nightmare of deploying models to diverse hardware like phones and watches.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 52: CVXPY Layers 1.0: GPU Optimization


- Now fully GPU-native (beta)
- Enables end-to-end differentiable optimization
- Eliminates costly CPU-GPU data transfers
- Integrates convex optimization layers into Neural Nets

<!--
ORIGINAL_NUM: 45
SECTION: Infrastructure & Domains
SLIDE_TYPE: content
SOURCE_REFS: Parth Nobel, [CVXPY Layers](https://www.cvxpy.org/)
FIGURE_NEED: Performance comparison: CPU vs GPU optimization speed
SPEAKER_NOTES: Optimization layers used to require slow CPU transfers. CVXPY Layers 1.0 keeps everything on the GPU, unlocking massive speedups.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 53: veRL: Hybrid RL Library


- Supports single-GPU to multi-node scaling
- Designed for Post-Training (RLHF) workflows
- Uses 'Hybrid Controller' paradigm
- Developed by ByteDance/Volcano Engine

<!--
ORIGINAL_NUM: 46
SECTION: Infrastructure & Domains
SLIDE_TYPE: content
SOURCE_REFS: Jun Xiong, [veRL](https://github.com/volcengine/verl)
FIGURE_NEED: Architecture diagram of veRL scaling
SPEAKER_NOTES: veRL is the engine for RLHF. It scales from a single researcher's GPU to a massive cluster, essential for training modern chat models.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 54: Theme 8: Specialized Domains


- Math & Theorem Proving
- Time Series Analysis
- Financial & Speech AI

<!--
ORIGINAL_NUM: 48
SECTION: Infrastructure & Domains
SLIDE_TYPE: section
SOURCE_REFS: Exhaustive Extraction
FIGURE_NEED: Section divider with math symbols and charts
SPEAKER_NOTES: Beyond general purpose models, we see deep specialization in math, time series, and finance.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 55: Math & Theorem Proving


- - Lean FRO: Focused Research Org for Lean prover
- Hammerbench: Trains AI to configure proof automation
- Pantograph: Interface for AI-Lean interaction
- **Hammerbench:** Trains AI to configure proof automation
- **Pantograph:** Interface for AI-Lean interaction
- Turning math proofs into a 'game' for RL agents

<!--
ORIGINAL_NUM: 49
SECTION: Infrastructure & Domains
SLIDE_TYPE: content
SOURCE_REFS: Leonardo De Moura, Lean FRO
FIGURE_NEED: Screenshot of Lean interface or proof tree
SPEAKER_NOTES: We are gamifying mathematics. Tools like Hammerbench allow AI agents to interact with the Lean theorem prover, learning to solve complex proofs.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 56: Time Series: Foundation vs. Baselines


- - Chronos: Tokenizes continuous values for language modeling
- Counterpoint: Supervised baselines often win
- TOTO/GIFT-Eval: Benchmarks for rigorous comparison
- **Counterpoint:** Supervised baselines often win
- **TOTO/GIFT-Eval:** Benchmarks for rigorous comparison
- Recommendation: Use AutoARIMA/TiDE before claiming SOTA

<!--
ORIGINAL_NUM: 50
SECTION: Infrastructure & Domains
SLIDE_TYPE: content
SOURCE_REFS: Danielle M. Robinson, Amit Talwalkar
FIGURE_NEED: Chart comparing Chronos vs. AutoARIMA
SPEAKER_NOTES: There's a debate in time series. While foundation models like Chronos are exciting, rigorous benchmarks show that classic baselines are still very hard to beat.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 57: Financial AI: Persona Ledger


- Framework for synthetic financial transaction data
- Benchmarks financial agents without privacy risks
- Simulates diverse spending personas
- Enables safe development of fintech agents

<!--
ORIGINAL_NUM: 51
SECTION: Infrastructure & Domains
SLIDE_TYPE: content
SOURCE_REFS: Rama Kang, Persona Ledger
FIGURE_NEED: Visualization of transaction graph
SPEAKER_NOTES: You can't train on real bank data due to privacy. Persona Ledger generates realistic synthetic financial data to train and test fintech agents safely.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 58: SpecBench: Specification Alignment


- Measures alignment with strict constraints
- Balances helpfulness with safety/behavioral rules
- Critical for regulated industries (Medical/Legal)
- Tests ability to follow complex 'System Prompts'

<!--
ORIGINAL_NUM: 53
SECTION: Infrastructure & Domains
SLIDE_TYPE: content
SOURCE_REFS: Yu Cheng, SpecBench
FIGURE_NEED: Scale balancing 'Helpfulness' and 'Constraints'
SPEAKER_NOTES: SpecBench tests if a model can follow the rules. It's crucial for deploying agents in regulated industries where safety constraints are non-negotiable.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 59: NVIDIA Nemotron Ecosystem


- - [Parakeet](https://github.com/NVIDIA/NeMo): Multi-speaker speech recognition
- [Sortformer](https://arxiv.org/abs/2409.06656): Real-time speaker diarization
- NeMo Gym: RL environments for speech
- **[Sortformer](https://arxiv.org/abs/2409.06656):** Real-time speaker diarization
- **NeMo Gym:** RL environments for speech
- Ranked top for openness by Artificial Analysis

<!--
ORIGINAL_NUM: 52
SECTION: Infrastructure & Domains
SLIDE_TYPE: content
SOURCE_REFS: NVIDIA Ecosystem, Nemotron
FIGURE_NEED: Icon set for Speech, Diarization, and RL
SPEAKER_NOTES: NVIDIA's Nemotron is a comprehensive suite for speech AI, offering state-of-the-art tools for recognition and speaker separation.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 60: Exploring Cognitive Frontiers


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Emerging Concepts
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 61: Theme 9: Emerging Tools & Concepts


- Google & Netflix contributions
- ARC-AGI & Code Golf
- Automated Planning

<!--
ORIGINAL_NUM: 54
SECTION: Emerging Concepts
SLIDE_TYPE: section
SOURCE_REFS: Additional Notable Tools
FIGURE_NEED: Section divider with 'Future' or 'Horizon' imagery
SPEAKER_NOTES: Finally, we look at some emerging tools and high-level concepts that challenge our current thinking.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 62: Google & Netflix ML Tools


- - Google [WarpDrive](https://github.com/salesforce/warp-drive): Agentic workflow for GPU transforms
- Google TurboMoE: Kernel fusion for MoE training
- Netflix Q#: Distributional RL for post-training
- Netflix GST-UNet: Spatiotemporal causal inference
- **Google TurboMoE:** Kernel fusion for MoE training
- **Netflix Q#:** Distributional RL for post-training
- **Netflix GST-UNet:** Spatiotemporal causal inference

<!--
ORIGINAL_NUM: 55
SECTION: Emerging Concepts
SLIDE_TYPE: content
SOURCE_REFS: Google ML Libraries, Netflix ML Tools
FIGURE_NEED: Logos of Google and Netflix with tool names
SPEAKER_NOTES: Tech giants continue to open source their internal tools. Google's TurboMoE and Netflix's Q# are pushing the boundaries of efficiency and RL.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 63: PlanUtils: Automated Planning


- Ecosystem for automated planning tools (PDDL)
- Includes Docker-based package manager
- Provides online solvers for planning problems
- Bridges classical planning with modern AI

<!--
ORIGINAL_NUM: 58
SECTION: Emerging Concepts
SLIDE_TYPE: content
SOURCE_REFS: Christian Muise, [PlanUtils](https://github.com/AI-Planning/planutils)
FIGURE_NEED: Screenshot of PlanUtils package manager
SPEAKER_NOTES: PlanUtils brings classical planning into the modern era. It provides a package manager for PDDL tools, making automated planning accessible.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 64: ARC-AGI: Testing for General Reasoning, Not Memorization


- - [ARC-AGI](https://neurips.cc/virtual/2025/session/the-2025-google-code-golf-championship): Resists pre-training scaling laws
- Code Golf: Finding shortest programs to solve tasks
- **Code Golf:** Finding shortest programs to solve tasks
- Measures intelligence via compression/abstraction
- Alternative to standard 'more data' paradigm

<!--
ORIGINAL_NUM: 56
SECTION: Emerging Concepts
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: François Chollet, Mike Knoop
FIGURE_NEED: Visual of an ARC puzzle grid
SPEAKER_NOTES: ARC-AGI remains the ultimate challenge. The Code Golf approach suggests that intelligence is about finding concise programs, not just memorizing patterns.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 65: ConceptARC: Construct Validity


- Critiques benchmarks for lacking 'construct validity'
- Tests core concepts (objectness, topology)
- Ensures models understand *concepts*, not just correlations
- Moves beyond simple accuracy metrics

<!--
ORIGINAL_NUM: 57
SECTION: Emerging Concepts
SLIDE_TYPE: content
SOURCE_REFS: Melanie Mitchell, ConceptARC
FIGURE_NEED: Diagram showing 'Concept' vs 'Correlation'
SPEAKER_NOTES: Melanie Mitchell asks: Does the model actually understand 'objectness'? ConceptARC tests for deep conceptual understanding rather than surface-level statistics.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 66: Strategic Outlook


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Closing
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 67: Conclusion: The Shift to Reliability


- - From Demos to Systems: [Mellea](https://research.ibm.com/blog/generative-computing-mellea) & [OpenHands](https://github.com/All-Hands-AI/OpenHands) lead the way
- From Static to Dynamic: [LiveCodeBench](https://livecodebench.github.io/) & [SWE-Bench](https://github.com/princeton-nlp/SWE-bench)-Live
- From Chat to Physics: [NVIDIA Cosmos](https://developer.nvidia.com/cosmos) & Robotics
- From Open Weights to Open Science: [LLM360](https://www.llm360.ai/)
- **From Static to Dynamic:** [LiveCodeBench](https://livecodebench.github.io/) & [SWE-Bench](https://github.com/princeton-nlp/SWE-bench)-Live
- **From Chat to Physics:** [NVIDIA Cosmos](https://developer.nvidia.com/cosmos) & Robotics
- **From Open Weights to Open Science:** [LLM360](https://www.llm360.ai/)

<!--
ORIGINAL_NUM: 59
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Key Takeaways
FIGURE_NEED: Summary graphic connecting the 4 key shifts
SPEAKER_NOTES: To summarize: We are moving from demos to systems, from static to dynamic evaluation, from chat to physics, and towards true open science.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 68: Future Directions: 2025-2026


- - Expect widespread adoption of Dynamic Benchmarks
- Physical AI will transition to real-world deployment
- Agentic IDEs ([OpenHands](https://github.com/All-Hands-AI/OpenHands)) will replace standard coding
- Verifiable Code will become a security requirement
- **Physical AI** will transition to real-world deployment
- **Agentic IDEs** ([OpenHands](https://github.com/All-Hands-AI/OpenHands)) will replace standard coding
- **Verifiable Code** will become a security requirement

<!--
ORIGINAL_NUM: 60
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Thematic Analysis
FIGURE_NEED: Timeline arrow pointing to '2026'
SPEAKER_NOTES: Looking ahead, expect dynamic benchmarks to become the standard, physical AI to enter our daily lives, and verifiable code to become mandatory for security.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

<!-- SANITY_CHECK: 2026-02-07T05:26:37.778149 -->
<!-- QUALITY: needs_fixes -->
<!-- ISSUES_FIXED: 20 -->
<!-- SLIDES_REMOVED: 0 -->

<!-- Hyperlinks enriched (hybrid): 2026-02-07T05:32:41.205069 -->
<!-- Dictionary links: 39, Agent links: 18, Total: 57 -->

<!-- Images added: 2026-02-07T08:13:33.017545 -->
