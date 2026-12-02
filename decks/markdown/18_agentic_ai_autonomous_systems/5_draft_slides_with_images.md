# 18 Agentic Ai Autonomous Systems at NeurIPS 2025

<!--
REFLOW_PASS: 2026-02-07T05:13:54.676025
GENERATED: 2026-02-07T04:15:21.514136
TOPIC: 18_agentic_ai_autonomous_systems
GENERATOR: enrich_hyperlinks_hybrid.py (Pass 4.5)
-->

---


COHERENCE_SCORE: 5

---

## Slide 1: Executive Summary: The Agentic Shift


- Paradigm shift from static LLM wrappers to dynamic, self-organizing autonomous agents
- Emergence of Model Context Protocol (MCP) as the orchestration standard
- Small specialized models + MoE now outperform giant LLMs on domain tasks
- Verification crisis: Traditional QA fails for non-deterministic agent behaviors

<!--
ORIGINAL_NUM: 1
SECTION: Opening
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25, Executive Summary
FIGURE_NEED: Timeline showing evolution from Chatbots to Agents to Swarms
SPEAKER_NOTES: NeurIPS 2025 marks the transition from models that predict to agents that act. We are seeing the end of 'bigger is better' and the rise of specialized, orchestrated systems.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 2: Agenda


- Architecting Autonomous Agents
- Orchestrating Agent Networks
- Simulating Reality: World Models
- Specialized Agent Frontiers
- Mapping the Research Landscape
- Rethinking Evaluation & QA
- The Future of Agency
- Strategic Takeaways

<!--
SLIDE_TYPE: agenda
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 3: Architecting Autonomous Agents


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Agent Architecture
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 4: Foundations of Agent Architecture


- From Static Models to Task-Level Autonomy
- Intelligent Self-Organization
- Metacognition and Role Adaptation

<!--
ORIGINAL_NUM: 2
SECTION: Agent Architecture
TITLE_IMPROVED: true
SLIDE_TYPE: section
SOURCE_REFS: AI4NextG @ NeurIPS'25
SPEAKER_NOTES: We begin by analyzing how the fundamental architecture of AI systems is changing from static pipelines to dynamic loops.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 5: Defining Task-Level Autonomous Agents


- Maintain persistent goals, memory, and internal state across multiple steps
- Select subgoals and tools based on real-time environment feedback
- Continually replan rather than executing fixed templates
- Closed-loop decision making driven by the agent, not the pipeline


*Figure from [A-MEM: Agentic Memory for LLM Agents](https://openreview.net/forum?id=FiM0M8gcct), not reproduced in this release.*
*Figure 1: Comparison between (a) a traditional LLM memory system, where the agent directly reads ...*
<!--
ORIGINAL_NUM: 3
SECTION: Agent Architecture
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25 Slide 21
FIGURE_NEED: Diagram contrasting linear pipeline vs. closed-loop agent cycle
FIGURE_ADDED: assets/figures/slide_05/figure_01_page2.png
SPEAKER_NOTES: The key differentiator is the loop. Agents don't just follow a script; they perceive, reason, act, and then perceive again to adjust their plan.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 6: Core Pillars: Perception, Memory, Planning, & Action


- **Reflection:** LLM critiques its own answer to improve accuracy
- **Tool Use:** [MCP protocol](https://www.anthropic.com/news/model-context-protocol) orchestration for function calls and APIs
- **Planning:** Decomposing complex objectives into sequential sub-tasks
- **Multiagent:** Collaboration and coordination among specialized units
- **Tool Use:** Capability to execute function calls and API orchestration
- **Planning:** Decomposing complex objectives into sequential sub-tasks
- **Multiagent:** Collaboration and coordination among specialized units
- **Reflection:** LLM reviews outputs (Self-critique)
- **Tool Use:** MCP protocol orchestration (Function calls)


*Figure from [A-MEM: Agentic Memory for LLM Agents](https://openreview.net/forum?id=FiM0M8gcct), not reproduced in this release.*
*Figure N: Memory retrieval and update pipeline for an LLM agent. A memory buffer is organized int...*
<!--
ORIGINAL_NUM: 10
SECTION: Agent Architecture
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25 Slide 486
FIGURE_NEED: Four-quadrant diagram illustrating the pillars
FIGURE_ADDED: assets/figures/slide_05/figure_02_page4.png
SPEAKER_NOTES: These four pillars—Reflection, Tool Use, Planning, and Multiagent—are the functional requirements for any modern agentic system.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 7: Theme 3: Core Agentic Capabilities


- The Four Pillars
- The Verification Challenge
- Planning and Tool Use

<!--
ORIGINAL_NUM: 9
SECTION: Agent Architecture
SLIDE_TYPE: section
SOURCE_REFS: AI4NextG @ NeurIPS'25
SPEAKER_NOTES: What actually makes an agent 'agentic'? We break down the four fundamental capabilities and the difficulty in testing them.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 8: Planning: Beyond Simple Chains


- Move from linear [Chain-of-Thought](https://arxiv.org/abs/2201.11903) to [Tree/Graph of Thoughts](https://arxiv.org/abs/2305.10601)
- Hierarchical planning: High-level strategy + low-level execution
- Dynamic replanning when sub-tasks fail or environment changes
- Integration of 'World Models' to simulate plan outcomes before acting


*Figure from "Dreamer v3: Mastering Diverse Domains through World Models", not reproduced in this release.*
*Figure N: Overview of a recurrent latent-variable video model with discrete stochastic states. (L...*
<!--
ORIGINAL_NUM: 12
SECTION: Agent Architecture
SLIDE_TYPE: content
SOURCE_REFS: Tree of Thoughts paper, AI4NextG @ NeurIPS'25
FIGURE_NEED: Tree structure showing branching decision paths
FIGURE_ADDED: assets/figures/slide_08/figure_04_page3.png
SPEAKER_NOTES: Planning is no longer just a prompt trick. It's an architectural component where the agent simulates potential futures before committing to an action.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 9: Theme 5: Memory Management


- A-MEM System
- Autonomous Evolution
- Long-term Context

<!--
ORIGINAL_NUM: 17
SECTION: Agent Architecture
SLIDE_TYPE: section
SOURCE_REFS: A-Mem Paper
SPEAKER_NOTES: Agents need to remember. We look at A-MEM, a breakthrough in how agents manage their own history.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 10: A-MEM: Agentic Memory System


- Enables autonomous generation of contextual descriptions
- Dynamically establishes connections between memory fragments
- Equips agents with long-term interaction capabilities
- Removes need for predetermined, hard-coded memory operations


*Figure from [A-MEM: Agentic Memory for LLM Agents](https://openreview.net/forum?id=FiM0M8gcct), not reproduced in this release.*
*Figure N: Performance as a function of k (10–50) across five settings—(a) Multi Hop, (b) Temporal...*
<!--
ORIGINAL_NUM: 18
SECTION: Agent Architecture
SLIDE_TYPE: content
SOURCE_REFS: OpenReview: [A-Mem](https://openreview.net/pdf?id=FiM0M8gcct)
FIGURE_NEED: Schematic of A-MEM architecture
FIGURE_ADDED: assets/figures/slide_05/figure_03_page8.png
SPEAKER_NOTES: A-MEM allows the agent to decide *what* to remember and *how* to index it, rather than a human engineer defining the database schema.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 11: Intelligent Memory Evolution


- Memories evolve based on new experiences and feedback
- System prunes irrelevant data to maintain context efficiency
- Supports 'learning' from past mistakes without model retraining
- Critical for persistent agents operating over days or weeks

<!--
ORIGINAL_NUM: 19
SECTION: Agent Architecture
SLIDE_TYPE: content
SOURCE_REFS: OpenReview: A-Mem
FIGURE_NEED: Cycle diagram: Experience -> Memory Update -> Improved Action
SPEAKER_NOTES: This is how agents get 'smarter' without training. They curate their own context window to include only the most relevant past lessons.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 12: Metacognition in Agentic Systems


- Agents exhibit self-awareness regarding their own capabilities
- Ability to critique own outputs and refine strategies (Reflection)
- Development of shared representations and norms within agent groups
- Dynamic adjustment of interaction dynamics based on self-assessment


*Figure from "AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation", not reproduced in this release.*
*Figure N: Conceptual diagram of a conversable agent and multi-agent conversation setting. The lef...*
<!--
ORIGINAL_NUM: 5
SECTION: Agent Architecture
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25 Slide 23, Slide 486
FIGURE_NEED: Iconography representing 'thinking about thinking'
FIGURE_ADDED: assets/figures/slide_05/figure_01_page1.png
SPEAKER_NOTES: Metacognition allows an agent to realize 'I don't know how to do this, I need to create a tool or ask for help,' rather than hallucinating an answer.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 13: Intelligent Self-Organization


- Agents autonomously create, refine, or retire roles and capabilities
- Division of labor arises without external scripting or hard-coding
- Groups form, dissolve, and reorganize based on task incentives
- Adaptation of communication protocols to fit specific collaboration patterns


*Figure from "AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation", not reproduced in this release.*
*Figure N: Schematic overview of a multi-component system illustrating module/node blocks and mess...*
<!--
ORIGINAL_NUM: 4
SECTION: Agent Architecture
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25 Slide 23
FIGURE_NEED: Flowchart of dynamic role assignment
FIGURE_ADDED: assets/figures/slide_05/figure_05_page6.png
SPEAKER_NOTES: This is a major leap: agents that structure their own teams. We are moving away from hard-coded 'manager' and 'worker' roles to fluid hierarchies.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 14: Orchestrating Agent Networks


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Multi-Agent Systems
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 15: Theme 2: Multi-Agent Systems


- Loosely Orchestrated Systems
- Emergent Coordination
- Network Effects

<!--
ORIGINAL_NUM: 6
SECTION: Multi-Agent Systems
SLIDE_TYPE: section
SOURCE_REFS: AI4NextG @ NeurIPS'25
SPEAKER_NOTES: Single agents are powerful, but multi-agent systems introduce complexity and emergent intelligence.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 16: Loosely Orchestrated Multi-Agent Systems


- Interaction occurs through message passing or shared environments
- Coordination emerges from local policies rather than a central controller
- Collective behavior exceeds the sum of individual control logic
- Reduces bottleneck of a single 'master' orchestrator


*Figure from "AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation", not reproduced in this release.*
*Figure N: High-level schematic of the ALFWorld Executor and its bidirectional interfaces with ups...*
<!--
ORIGINAL_NUM: 7
SECTION: Multi-Agent Systems
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25 Slide 21
FIGURE_NEED: Diagram of decentralized mesh network vs. hub-and-spoke
FIGURE_ADDED: assets/figures/slide_05/figure_06_page6.png
SPEAKER_NOTES: We are moving away from a single 'God mode' LLM controlling everything to a mesh of specialized agents interacting locally.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 17: Self-Organizing Agent Networks


- Shift from 'models that act' to 'networks that adapt'
- Agents innovate and empower one another through communication
- System resilience increases as agents can replace failed nodes
- Enables handling of tasks too complex for any single context window

<!--
ORIGINAL_NUM: 8
SECTION: Multi-Agent Systems
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25 Slide 63
FIGURE_NEED: Network graph showing nodes connecting and disconnecting
SPEAKER_NOTES: The network itself becomes the intelligence. This mirrors biological systems where the swarm solves problems the individual cannot.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 18: Theme 4: Frameworks & Protocols


- Model Context Protocol (MCP)
- Small Models + MoE
- Design Complexity

<!--
ORIGINAL_NUM: 13
SECTION: Multi-Agent Systems
SLIDE_TYPE: section
SOURCE_REFS: ARLET Workshop, AI4Mat Workshop
SPEAKER_NOTES: How are we building these things? We look at the emerging standards and the shift in model sizing.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 19: Model Context Protocol (MCP)


- De facto standard for agent orchestration and tool connection
- Enables standardized planning, critiquing, and self-correction
- Decouples the agent's reasoning engine from its tools/context
- Dominated workshop discussions as the interoperability layer

<!--
ORIGINAL_NUM: 14
SECTION: Multi-Agent Systems
SLIDE_TYPE: content
SOURCE_REFS: ARLET Workshop Slide 456
FIGURE_NEED: Architecture diagram of MCP connecting Agent to Tools
SPEAKER_NOTES: MCP is becoming the USB of AI agents. It allows any model to connect to any context or tool without custom integration code.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 20: Efficiency Strategy: Small Models & Mixture of Experts


- The 'bigger is better' era is fading for domain tasks
- Compact expert models + Mixture of Experts (MoE) outperform giants
- Reduced latency and cost enable higher agent loop frequency
- Specialization allows for better adherence to specific protocols


*Figure from "Toolformer: Language Models Can Teach Themselves to Use Tools", not reproduced in this release.*
*Figure 1: Performance scaling with model size on (left) LAMA, (middle) math benchmarks, and (righ...*
<!--
ORIGINAL_NUM: 15
SECTION: Multi-Agent Systems
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: ARLET Workshop
FIGURE_NEED: Bar chart comparing Giant LLM vs. Small MoE on domain tasks
FIGURE_ADDED: assets/figures/slide_20/figure_04_page9.png
SPEAKER_NOTES: For agents, speed and specificity matter more than general knowledge. A small model that follows instructions perfectly is better than a genius model that gets distracted.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 21: Agent Design Complexity


- Designing agents requires significant manual engineering effort
- Building blocks include memory, tools, planning, and profiles
- No 'one-size-fits-all' architecture exists yet
- High friction in assembling functional, reliable agent systems

<!--
ORIGINAL_NUM: 16
SECTION: Multi-Agent Systems
SLIDE_TYPE: content
SOURCE_REFS: AI4Mat Workshop Slide 369
FIGURE_NEED: Puzzle piece graphic showing disparate agent components
SPEAKER_NOTES: Despite the hype, building these agents is hard work. It's currently a craft involving manual assembly of many disparate components.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 22: Simulating Reality: World Models


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: World Models
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 23: Theme 7: Embodied World Models


- Passive to Active Prediction
- Generalist World Models
- Sim-to-Real Transfer

<!--
ORIGINAL_NUM: 23
SECTION: World Models
SLIDE_TYPE: section
SOURCE_REFS: Embodied World Models Workshop
SPEAKER_NOTES: This was a massive 9-hour topic. It covers how agents understand and simulate the physical world.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 24: Beyond Passive Prediction


- Transition from predicting the next token to predicting future states
- World models enable reasoning about physical consequences
- Integration of Generative Modeling, RL, Vision, and Robotics
- Goal: Active, goal-driven interaction rather than passive observation


*Figure from "Dreamer v3: Mastering Diverse Domains through World Models", not reproduced in this release.*
*Figure N: Percentage of agents that have acquired (left) an iron ingot, (middle) an iron pickaxe,...*
<!--
ORIGINAL_NUM: 24
SECTION: World Models
SLIDE_TYPE: content
SOURCE_REFS: Embodied World Models Workshop Slide 1070
FIGURE_NEED: Contrast: Video Player (Passive) vs. Game Engine (Active)
FIGURE_ADDED: assets/figures/slide_08/figure_06_page8.png
SPEAKER_NOTES: A world model isn't just a video generator. It's a physics engine that the agent can use to test hypotheses about the real world.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 25: Ingredients of Generalist World Models


- **Diverse Data:** Massive ingestion of multimodal inputs
- **Scalable Architectures:** Transformers capable of consuming 4D data
- **General Objective:** Predicting the future as the universal proxy
- Repurposable for new problems without parameter updates

<!--
ORIGINAL_NUM: 25
SECTION: World Models
SLIDE_TYPE: content
SOURCE_REFS: Embodied World Models Workshop Slide 302
FIGURE_NEED: Funnel diagram: Data + Arch + Objective = World Model
SPEAKER_NOTES: The hypothesis is that if you can perfectly predict the future based on current actions, you understand the physics of the world.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 26: World Model as Human-Like Common Sense


- Encodes knowledge of objectness, gravity, and cause-and-effect
- Provides 'situated reasoning' (e.g., understanding 'pick *that* up')
- Includes social understanding and agency modeling
- Better described as 'Common Sense' than just a physics simulator

<!--
ORIGINAL_NUM: 26
SECTION: World Models
SLIDE_TYPE: content
SOURCE_REFS: LAW 2025 Presentation Slide 386
FIGURE_NEED: Brain graphic mapping 'World Model' to 'Common Sense'
SPEAKER_NOTES: We often think of world models as physics simulators, but they are actually encoding the 'common sense' rules of reality that are usually implicit.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 27: 4D Embodied World Models


- Simulate physical interactions in virtual environments over time
- Leverage visual-linguistic models to evaluate progress
- [SORA](https://openai.com/sora/)/VEO-class video models used for planning and simulation
- Enables 'mental rehearsal' of complex physical tasks

<!--
ORIGINAL_NUM: 27
SECTION: World Models
SLIDE_TYPE: content
SOURCE_REFS: Embodied World Models Workshop Slide 930
FIGURE_NEED: 3D/4D simulation visualization
SPEAKER_NOTES: Agents are now using video generation models to 'dream' a task before they actually move the robot arm.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 28: Real-Time World Models for Training


- Enable unlimited rich simulation environments for RL agents
- Removes the bottleneck of real-world data collection
- Allows training on dangerous or rare edge cases safely
- Synthetic data pipelines now power RL, finance, and robotics

<!--
ORIGINAL_NUM: 28
SECTION: World Models
SLIDE_TYPE: content
SOURCE_REFS: LAW 2025 Slide 267, Embodied World Models Slide 1010
FIGURE_NEED: Loop: Agent -> World Model -> Synthetic Experience -> Agent
SPEAKER_NOTES: We can't train robots in the real world—it's too slow and they break things. Real-time world models provide the 'Matrix' for agents to learn in.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 29: The Sim-to-Real Challenge


- Aligning simulation physics with real-world unpredictability
- Ensuring robust generalization to long-horizon tasks
- Generalist robot policies trained on mixed synthetic + real datasets
- Key focus: Trajectory consistency and scene semantics

<!--
ORIGINAL_NUM: 29
SECTION: World Models
SLIDE_TYPE: content
SOURCE_REFS: Embodied World Models Workshop
FIGURE_NEED: Split screen: Simulation vs. Real World execution
SPEAKER_NOTES: The 'Sim-to-Real gap' is the biggest hurdle. If the simulation is slightly off, the robot fails in reality. Mixing real and synthetic data is the current solution.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 30: Applications: Robotics & Driving


- **Robotic Manipulation:** Scene semantics and precise control
- **Autonomous Driving:** Scaling world models for safety validation
- **Open World Games:** Serving as testbeds for embodied agents
- Video models evaluating progress toward physical goals

<!--
ORIGINAL_NUM: 30
SECTION: World Models
SLIDE_TYPE: content
SOURCE_REFS: Embodied World Models Workshop Slide 1064
FIGURE_NEED: Images of robot arm, self-driving car, and video game agent
SPEAKER_NOTES: These are the three main verticals consuming world models right now. Games are the sandbox, driving is the scale test, and robotics is the precision test.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 31: Specialized Agent Frontiers


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Specialized Domains
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 32: Theme 6: Code Generation Agents


- [OpenHands](https://github.com/All-Hands-AI/OpenHands) & [SWE-Agent](https://github.com/princeton-nlp/SWE-agent)
- Deep Learning for Code
- Agent-Computer Interfaces

<!--
ORIGINAL_NUM: 20
SECTION: Specialized Domains
SLIDE_TYPE: section
SOURCE_REFS: Deep Learning for Code Workshop
SPEAKER_NOTES: Coding is the killer app for agents. We examine the leading frameworks and the shift to autonomous software engineering.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 33: Leading Code Agent Frameworks


- **[OpenHands](https://github.com/All-Hands-AI/OpenHands) (2024):** Open-source platform for generalist coding agents
- **[SWE-Agent](https://github.com/princeton-nlp/SWE-agent) (2024):** Specialized in software engineering and bug fixing
- **[Claude](https://anthropic.com) Coding Agent:** High-performance proprietary solution
- **GitHub [Copilot](https://github.com/features/copilot):** Moving from completion to agentic orchestration
- **[SWE-Agent](https://github.com/princeton-nlp/SWE-agent):** Specialized in software engineering and bug fixing
- **[Claude](https://anthropic.com) Coding Agent:** High-performance proprietary solution
- **GitHub [Copilot](https://github.com/features/copilot):** Moving from completion to agentic orchestration
- **[SWE-agent](https://github.com/princeton-nlp/SWE-agent) (2024):** Agent-Computer Interfaces for SE
- **[OpenHands](https://github.com/All-Hands-AI/OpenHands) (2024):** Open platform for generalist agents


*Figure from "OpenHands: An Open Platform for AI Software Developers as Generalist Agents", not reproduced in this release.*
*Figure 1: Composite screenshot illustrating an LLM-assisted workflow for GitHub activity analysis...*
<!--
ORIGINAL_NUM: 21
SECTION: Specialized Domains
SLIDE_TYPE: content
SOURCE_REFS: Deep Learning for Code Workshop Slide 5
FIGURE_NEED: Logos of major frameworks
FIGURE_ADDED: assets/figures/slide_33/figure_01_page2.png
SPEAKER_NOTES: The landscape is consolidating around these key players. OpenHands and SWE-Agent represent the open-source frontier.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 34: Deep Learning for Code (DL4C)


- Shift from code completion to full repository-level autonomy
- Focus on '[Agent-Computer Interfaces](https://arxiv.org/abs/2405.15793)' (ACI) over human UI
- Agents navigate file systems, run tests, and interpret errors
- Integration of linter/compiler feedback loops into generation


*Figure from "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering", not reproduced in this release.*
*Figure 1: Example of a code-editing interaction. (a) Observation from a file viewer showing a Pyt...*
<!--
ORIGINAL_NUM: 22
SECTION: Specialized Domains
SLIDE_TYPE: content
SOURCE_REFS: Deep Learning for Code Workshop
FIGURE_NEED: Screenshot of an agent interacting with a terminal
FIGURE_ADDED: assets/figures/slide_33/figure_05_page4.png
SPEAKER_NOTES: We aren't just generating text anymore. These agents use the computer like a human developer does—running terminals, checking logs, and editing files.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 35: Theme 9: AI Scientists


- Automated Discovery
- Hypothesis Generation
- Current Limitations

<!--
ORIGINAL_NUM: 37
SECTION: Specialized Domains
SLIDE_TYPE: section
SOURCE_REFS: AI4NextG @ NeurIPS'25
SPEAKER_NOTES: Can agents do science? Yes, but with caveats.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 36: AI for Scientific Discovery


- Agents propose hypotheses, design experiments, and run analyses
- Systems like '[AI Scientist](https://github.com/SakanaAI/AI-Scientist)' and 'Co-Scientist' show promise
- Capable of interpreting results and iterating on experiments
- Potential to accelerate discovery in materials and biology

<!--
ORIGINAL_NUM: 38
SECTION: Specialized Domains
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25 Slide 30
FIGURE_NEED: Cycle: Hypothesis -> Experiment -> Analysis -> Result
SPEAKER_NOTES: We are seeing the first 'AI Scientists' that can run the full scientific loop, albeit in simulation or with connected labs.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 37: Limitations of AI Scientists


- Operate within narrow, human-specified problem scopes
- Insufficient coverage of vast, sparse hypothesis spaces
- Struggle to assess significance without fixed context
- Currently act as assistants rather than independent investigators

<!--
ORIGINAL_NUM: 39
SECTION: Specialized Domains
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25
FIGURE_NEED: Venn diagram: AI Capability vs. Scientific Complexity
SPEAKER_NOTES: They are great at optimizing within a box, but they can't yet find the box. They lack the intuition to know what is 'interesting'.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 38: Mapping the Research Landscape


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Research Landscape
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 39: Influential Papers & Research


- Foundational Papers
- World Model Research
- Agent Frameworks

<!--
ORIGINAL_NUM: 40
SECTION: Research Landscape
SLIDE_TYPE: section
SOURCE_REFS: Influential Papers Report
SPEAKER_NOTES: A quick tour of the specific papers driving these innovations.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 40: Foundational Agent Papers


- **[ReAct](https://arxiv.org/abs/2210.03629) (2023):** Synergizing Reasoning and Acting
- **[Chain-of-Thought](https://arxiv.org/abs/2201.11903) (2022):** Eliciting reasoning in LLMs
- **[Toolformer](https://arxiv.org/abs/2302.04761) (2023):** Self-taught tool usage
- **[Tree of Thoughts](https://arxiv.org/abs/2305.10601) (2023):** Deliberate problem solving


*Figure from "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models", not reproduced in this release.*
*Figure N: Small-multiple line plots comparing standard prompting (black) and chain-of-thought pro...*
<!--
ORIGINAL_NUM: 41
SECTION: Research Landscape
SLIDE_TYPE: content
SOURCE_REFS: Influential Papers Rank 1, 2, 5, 6
FIGURE_NEED: Timeline of paper releases
FIGURE_ADDED: assets/figures/slide_40/figure_04_page5.png
SPEAKER_NOTES: These four papers form the intellectual bedrock of modern agentic AI. ReAct and CoT specifically are used in almost every system.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 41: World Model Breakthroughs


- **[Genie 2](https://deepmind.google/discover/blog/genie-2-a-large-scale-foundation-world-model/):** Large-scale foundation world model
- **[Cosmos](https://developer.nvidia.com/cosmos):** Platform for physical AI (NVIDIA)
- **[Dreamer v3](https://arxiv.org/abs/2301.04104):** Mastering diverse domains through world models
- Focus on consistency, physics, and long-horizon prediction

<!--
ORIGINAL_NUM: 42
SECTION: Research Landscape
SLIDE_TYPE: content
SOURCE_REFS: Influential Papers Rank 7, 8, 9
FIGURE_NEED: Collage of paper abstracts/figures
SPEAKER_NOTES: Genie and Cosmos represent the industrial scaling of world models, while Dreamer v3 provides the algorithmic foundation.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 42: Comparative Analysis


- Cross-framework agent capability analysis and performance comparisons
- Different architectural approaches and their specialized use cases
- Standardized metrics for evaluating agent effectiveness across domains
- Framework Focus
- Evaluation Metrics

<!--
ORIGINAL_NUM: 44
SECTION: Research Landscape
SLIDE_TYPE: section
SOURCE_REFS: Comparative Tables
SPEAKER_NOTES: Let's compare the options side-by-side.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 43: Rethinking Evaluation & QA


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Evaluation & Challenges
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 44: Theme 8: Evaluation & Benchmarks


- Benchmark Saturation
- MLGym-Bench
- Cost vs. Performance

<!--
ORIGINAL_NUM: 31
SECTION: Evaluation & Challenges
SLIDE_TYPE: section
SOURCE_REFS: Workshop on Scaling Environments for Agents
SPEAKER_NOTES: How do we know if any of this works? The old tests are broken.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 45: Benchmark Proliferation and Saturation


- Benchmark submissions increased 84.8% in 2024 (1820 total)
- Frontier models achieve ~90% accuracy on standard sets (MLU, Maxima 500)
- Existing metrics fail to differentiate between top-tier models
- Urgent need for harder, open-ended evaluation environments

<!--
ORIGINAL_NUM: 32
SECTION: Evaluation & Challenges
SLIDE_TYPE: content
SOURCE_REFS: Evaluating the Evolving LLM Lifecycle Slide 388
FIGURE_NEED: Line graph showing benchmark score saturation near 100%
SPEAKER_NOTES: We have 'taught to the test' so well that the tests are useless. 90% accuracy means the benchmark is solved, not that the model is perfect.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 46: MLGym-Bench: Open-Ended Evaluation


- Flexible benchmark supporting code, CSVs, and diverse artifacts
- Evaluates across Data Science, NLP, Vision, and RL
- Designed specifically for agentic workflows, not just QA
- Supports integration of custom environments

<!--
ORIGINAL_NUM: 33
SECTION: Evaluation & Challenges
SLIDE_TYPE: content
SOURCE_REFS: Workshop on Scaling Environments for Agents Slide 330
FIGURE_NEED: Logo or schematic of [MLGym-Bench](https://github.com/stanfordnlp/dspy)
SPEAKER_NOTES: MLGym is the response to saturation. It's not a test; it's a gym. It tests the ability to learn and adapt, not just recall.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 47: Comparing Agent Benchmarks


- **[MLGym-Bench](https://github.com/stanfordnlp/dspy):** Fully open-ended, supports RL and flexible artifacts
- **[SWE-Bench](https://github.com/princeton-nlp/SWE-bench):** Focused on software engineering, lacks RL support
- **[MLE-Bench](https://github.com/openai/mle-bench):** Partial open-endedness, limited artifact support
- **[ScienceAgentBench](https://github.com/OSU-NLP-Group/ScienceAgentBench):** Restricted to scientific reasoning tasks


*Figure from "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?", not reproduced in this release.*
*Figure 1: Model performance on SWE-bench and SWE-bench Lite. Top: aggregate results (% Resolved a...*
<!--
ORIGINAL_NUM: 34
SECTION: Evaluation & Challenges
SLIDE_TYPE: content
SOURCE_REFS: Workshop on Scaling Environments for Agents Slide 356
FIGURE_NEED: Comparison matrix (Checkmarks/X's)
FIGURE_ADDED: assets/figures/slide_47/figure_04_page6.png
SPEAKER_NOTES: MLGym stands out because it combines open-endedness with RL support, which is crucial for autonomous agents.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 48: Task Diversity in MLGym


- **Data Science:** Regression (e.g., House Price Prediction)
- **Computer Vision:** Image Classification (e.g., CIFAR-10)
- **NLP:** Self-supervised Language Modeling
- **Games:** Reinforcement Learning policies (e.g., Atari)
- **Game Theory:** Algorithmic reasoning (e.g., Prisoner's Dilemma)

<!--
ORIGINAL_NUM: 35
SECTION: Evaluation & Challenges
SLIDE_TYPE: content
SOURCE_REFS: Workshop on Scaling Environments for Agents Slide 357
FIGURE_NEED: Icons representing the 5 domains
SPEAKER_NOTES: A true generalist agent should be able to handle all of these. MLGym tests the breadth of capability.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 49: Challenges & Bottlenecks


- Manual engineering effort required for effective agent design
- Long-horizon task execution with error accumulation challenges
- Non-deterministic behavior conflicts with enterprise predictability needs
- Long Horizons
- Determinism

<!--
ORIGINAL_NUM: 47
SECTION: Evaluation & Challenges
SLIDE_TYPE: section
SOURCE_REFS: AI4Mat Workshop
SPEAKER_NOTES: It's not all solved. These are the hard problems remaining.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 50: The Trust Gap: Verification & Determinism


- Agentic AI behavior is non-deterministic and open-ended
- Traditional unit testing and QA processes fail to capture validity
- Requires domain expert scoring rather than simple pass/fail metrics
- Evaluation must assess the *process*, not just the final output

<!--
ORIGINAL_NUM: 11
SECTION: Evaluation & Challenges
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25 Timestamp 06:47:13
FIGURE_NEED: Comparison: Deterministic Unit Test vs. Expert Evaluation Loop
SPEAKER_NOTES: You can't just write a unit test for an agent that replans. We are seeing a return to 'human-in-the-loop' evaluation because the software is now probabilistic.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 51: The Determinism Trade-off


- Agentic systems are inherently probabilistic and non-deterministic
- Creates conflict with enterprise requirements for predictability
- Debugging is difficult when errors are not reproducible
- Shift from 'Bug Fixing' to 'Behavior Shaping'

<!--
ORIGINAL_NUM: 50
SECTION: Evaluation & Challenges
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25
FIGURE_NEED: Balance scale: Creativity vs. Reliability
SPEAKER_NOTES: You can't have a creative problem solver that is also 100% predictable. We have to learn to manage probabilistic software.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 52: The Long-Horizon Challenge


- Error accumulation in multi-step tasks remains high
- Context window limits struggle with days-long operations
- Difficulty in maintaining goal coherence over thousands of steps
- Requires robust state management and periodic summarization

<!--
ORIGINAL_NUM: 49
SECTION: Evaluation & Challenges
SLIDE_TYPE: content
SOURCE_REFS: Evaluating Agentic Systems
FIGURE_NEED: Graph showing success rate dropping over time/steps
SPEAKER_NOTES: Agents are great at 5-step tasks. They are terrible at 500-step tasks. One small error cascades into total failure.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 53: The Manual Effort Bottleneck


- Designing effective agents currently requires heavy manual tuning
- Prompt engineering, tool definition, and flow control are brittle
- Lack of automated 'Architecture Search' for agents
- Significant friction in adapting agents to new domains

<!--
ORIGINAL_NUM: 48
SECTION: Evaluation & Challenges
SLIDE_TYPE: content
SOURCE_REFS: AI4Mat Workshop Slide 369
FIGURE_NEED: Graphic of a person struggling with tangled wires
SPEAKER_NOTES: We are still hand-wiring the brains of these agents. We need to move toward meta-learning where agents design themselves.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 54: Performance vs. Cost Trade-offs


- Evaluation now tracks API cost alongside accuracy (AUP@4)
- High performance often correlates with exponential cost increases
- Benchmarks must penalize inefficient, brute-force solutions
- Critical for deploying economically viable agents

<!--
ORIGINAL_NUM: 36
SECTION: Evaluation & Challenges
SLIDE_TYPE: content
SOURCE_REFS: Workshop on Scaling Environments for Agents Slide 382
FIGURE_NEED: Scatter plot: Accuracy (Y-axis) vs. Cost (X-axis)
SPEAKER_NOTES: It's easy to get high accuracy if you spend $100 per query. The real challenge is getting high accuracy efficiently.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 55: The Future of Agency


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Future Outlook
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 56: Future Directions


- Evolution from individual agents to self-organizing network intelligence
- New paradigms for human oversight and collaboration with agent systems
- Standardization protocols for agent interoperability and coordination
- Human-Agent Collaboration
- Standardization

<!--
ORIGINAL_NUM: 51
SECTION: Future Outlook
SLIDE_TYPE: section
SOURCE_REFS: AI4NextG @ NeurIPS'25
SPEAKER_NOTES: Where is this all going in 2026 and beyond?
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 57: Future: From Models to Networks


- AI will move beyond individual models to self-organizing networks
- Agents will communicate, trade, and specialize autonomously
- Emergence of an 'Economy of Agents' with distinct roles
- Network intelligence will surpass individual node intelligence

<!--
ORIGINAL_NUM: 52
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25 Slide 63
FIGURE_NEED: Network visualization of a digital economy
SPEAKER_NOTES: The future isn't a bigger brain; it's a better society of brains. Agents will form their own economies and supply chains.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 58: Future: Human-Agent Collaboration


- Shift from 'Human-in-the-loop' to 'Human-on-the-loop'
- Agents handle execution; humans handle intent and oversight
- New interfaces for monitoring and steering agent swarms
- Co-evolution of human workflows and agent capabilities

<!--
ORIGINAL_NUM: 53
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25
FIGURE_NEED: Diagram of Human setting goals -> Agents executing -> Human reviewing
SPEAKER_NOTES: Humans won't disappear, but we will move up the abstraction ladder. We become the managers, agents become the workforce.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 59: Future: Standardization & Protocols


- [MCP](https://www.anthropic.com/news/model-context-protocol) is just the beginning of agent interoperability
- Need for standard protocols for agent identity and reputation
- Development of 'Agent DNS' for service discovery
- Security standards for authorization in multi-agent systems

<!--
ORIGINAL_NUM: 54
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: ARLET Workshop
FIGURE_NEED: Stack diagram of future Agent Protocol Suite
SPEAKER_NOTES: Just as the web needed HTTP and HTML, the agentic web needs its own stack of protocols for identity, payment, and trust.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 60: Future: Addressing the Quality Assurance Gap


- Development of 'Agent-on-Agent' evaluation frameworks
- Formal verification methods for probabilistic systems
- Standardized 'Driver's Tests' for autonomous agents
- Regulatory frameworks for liability in autonomous actions

<!--
ORIGINAL_NUM: 55
SECTION: Future Outlook
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: AI4NextG @ NeurIPS'25
FIGURE_NEED: Icon of a robot grading another robot
SPEAKER_NOTES: We will eventually use trusted agents to test untrusted agents. It's the only way to scale QA to match the speed of development.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 61: Strategic Takeaways


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Closing
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 62: Key Takeaways


- Key insights from the agentic AI transformation and architectural shifts
- Strategic implications for organizations adopting autonomous agent systems
- Strategic Implications

<!--
ORIGINAL_NUM: 56
SECTION: Closing
SLIDE_TYPE: section
SOURCE_REFS: Executive Summary
SPEAKER_NOTES: Wrapping up the presentation with the most critical points.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 63: Takeaway 1: The Architecture Shift


- **Static to Dynamic:** Self-organizing networks replace monolithic models
- **Small + Smart:** MoE and specialized models beat giant LLMs
- **Memory Matters:** [A-MEM](https://openreview.net/pdf?id=FiM0M8gcct) enables true long-term autonomy
- **Emergent Coordination:** Division of labor without scripting


*Figure from "OpenHands: An Open Platform for AI Software Developers as Generalist Agents", not reproduced in this release.*
*Figure 1: Overview of the agent interaction architecture and event-stream abstraction. User input...*
<!--
ORIGINAL_NUM: 57
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Key Takeaways
FIGURE_NEED: Summary icons
FIGURE_ADDED: assets/figures/slide_33/figure_02_page3.png
SPEAKER_NOTES: If you remember nothing else: The era of the static, giant model is ending. The era of the dynamic, specialized agent network is beginning.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 64: Takeaway 2: The Ecosystem Shift


- **[MCP](https://www.anthropic.com/news/model-context-protocol) Dominates:** The standard for orchestration is here
- **Code Agents Mature:** [OpenHands](https://github.com/All-Hands-AI/OpenHands) and [SWE-Agent](https://github.com/princeton-nlp/SWE-agent) are production-ready
- **Robotics + Synthetic:** World models bridge the sim-to-real gap
- **Verification Crisis:** New metrics are urgently needed


*Figure from "OpenHands: An Open Platform for AI Software Developers as Generalist Agents", not reproduced in this release.*
*Figure N: Code listing defining a minimal agent loop. The `MinimalAgent` class initializes a syst...*
<!--
ORIGINAL_NUM: 58
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Key Takeaways
FIGURE_NEED: Summary icons
FIGURE_ADDED: assets/figures/slide_33/figure_04_page4.png
SPEAKER_NOTES: The ecosystem is maturing rapidly. We have standards (MCP), tools (OpenHands), and a clear bottleneck (Verification).
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 65: Strategic Recommendations


- Invest in **Agentic Workflows** over larger models
- Adopt **[MCP](https://www.anthropic.com/news/model-context-protocol)** for all internal tool integrations
- Implement **Domain Expert Scoring** for QA immediately
- Focus on **Data Quality** for world model training

<!--
ORIGINAL_NUM: 59
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: Synthesis of Analysis
FIGURE_NEED: Checklist graphic
SPEAKER_NOTES: Actionable advice: Stop buying bigger GPUs and start building better workflows. Adopt MCP today. Fix your QA process.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 66: Final Thought


- "AI must move beyond models that act—to networks of agents that self-organize, adapt, innovate, communicate, empower..."

<!--
ORIGINAL_NUM: 60
SECTION: Closing
SLIDE_TYPE: quote
SOURCE_REFS: AI4NextG @ NeurIPS'25 Slide 63
FIGURE_NEED: Inspirational background image of connected nodes
SPEAKER_NOTES: We leave you with this vision. The goal is not a better chatbot, but a self-organizing network of intelligence.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

<!-- SANITY_CHECK: 2026-02-07T05:31:36.576773 -->
<!-- QUALITY: needs_fixes -->
<!-- ISSUES_FIXED: 6 -->
<!-- SLIDES_REMOVED: 0 -->

<!-- Hyperlinks enriched (hybrid): 2026-02-07T05:40:41.649661 -->
<!-- Dictionary links: 15, Agent links: 21, Total: 36 -->

<!-- Images added: 2026-02-07T08:21:54.035852 -->
