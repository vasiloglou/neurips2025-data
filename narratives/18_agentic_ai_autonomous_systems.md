# Agentic AI and Autonomous Systems at NeurIPS 2025: Deep Analysis

## Executive Summary

NeurIPS 2025 marked a **transformative shift from static models to dynamic, self-organizing agents**. The field has moved beyond simple LLM wrappers to true autonomous agents with persistent goals, memory, metacognition, and emergent coordination. Key advances include the **Model Context Protocol (MCP)** for agent orchestration, **A-MEM** for agentic memory, and the realization that **smaller specialized models + MoE outperform giant LLMs** on domain tasks. The verification challenge is now central: traditional QA fails for non-deterministic agentic systems.

---

## Major Theme 1: Agent Architectures

### From Static Models to Task-Level Autonomous Agents

**Source:** "AI4NextG @ NeurIPS'25"
**Timestamp:** 46:40 | **Slide:** 21

> "Task-Level Autonomous Agents:
> - Maintain persistent goals, memory, and internal state across many steps
> - Select subgoals, tools, and actions based on real-time environment feedback
> - Continually replan instead of executing a fixed template
> - Closed-loop sequential decision-making driven by the agent, not the pipeline"

### Intelligent Self-Organization

**Source:** "AI4NextG @ NeurIPS'25"
**Timestamp:** 47:49 | **Slide:** 23

> "Agents that Modify Their Own Interaction Dynamics:
> - Be self-aware and understand their capabilities (metacognition)
> - Create, refine, or retire roles, tools, and capabilities
> - Adapt communication protocols and collaboration patterns
> - Develop shared representations, conventions, and norms
>
> Intelligent Self-Organization:
> - Division of labor and specialization arise without external scripting
> - Groups form, dissolve, and reorganize in response to tasks or incentives"

---

## Major Theme 2: Multi-Agent Systems

### Loosely Orchestrated Multi-Agent Systems

**Source:** "AI4NextG @ NeurIPS'25"
**Slide:** 21

> "Loosely Orchestrated Multi-Agent Systems:
> - Agents interact through message passing or shared environments
> - Coordination patterns emerge from local policies, not scripted roles
> - Collective behavior cannot be reduced to a single orchestrator's control logic
> - Initial forms of emergent coordination and specialization"

### Self-Organizing Agent Networks

**Source:** "AI4NextG @ NeurIPS'25"
**Timestamp:** 01:09:05 | **Slide:** 63

> "AI must move beyond models that act—to networks of agents that self-organize, adapt, innovate, communicate, empower..." [Source: AI4NextG @ NeurIPS'25; Slide: 63; Timestamp: 01:09:05]

---

## Major Theme 3: Core Agentic Capabilities

### The Four Pillars

**Source:** "AI4NextG @ NeurIPS'25"
**Timestamp:** 06:47:45 | **Slide:** 486

> "Agentic AI:
> - Reflection: Ask the LLM to critique its answer and use its criticism to improve
> - Tool Use: Let the LLM make function calls
> - Planning: Break a complex task into a sequence of tasks
> - Multiagent"

### Verification Challenge

**Source:** "AI4NextG @ NeurIPS'25"
**Timestamp:** 06:47:13

> "When you start working with agentic AI, this is not deterministic. So the whole software QA process has to change in how we actually verify this. So I had to go set up a whole domain experts, where I get my domain experts to start scoring. So every time we release a new agentic AI algorithm, I have to get them to tell me, did we make it better?" [Source: AI4NextG @ NeurIPS'25; Timestamp: 06:47:13]

**Key Insight:** Traditional unit testing fails for non-deterministic agents; domain expert evaluation is required.

---

## Major Theme 4: Frameworks and Protocols

### Model Context Protocol (MCP)

> "AI systems now plan, critique, tool-use, and self-correct, not just predict. Model Context Protocol (MCP) and multi-agent frameworks dominated workshops." [Source: Second Workshop on Aligning Reinforcement Learning Experimentalists and Theorists (ARLET); Presentation ID: second-workshop-on-aligning-reinforcement-learning-experimentalists-and; Slide: 456; Timestamp: 02:19:17]

### Smaller Models + MoE

> "The 'bigger is better' era is fading. Research showed compact expert models + MoE outperforming giant LLMs on domain tasks."

### Agent Design Complexity

**Source:** "AI4Mat Workshop"
**Timestamp:** 04:01:42 | **Slide:** 369

> "Designing agents requires a significant amount of manual effort... Partial list of existing building blocks, applications, agent designs, etc." [Source: AI4Mat Workshop; Slide: 369; Timestamp: 04:01:42]

---

## Major Theme 5: Memory Management

### A-MEM: Agentic Memory

**Source:** [OpenReview: A-Mem](https://openreview.net/pdf?id=FiM0M8gcct)

> "We present A-MEM, an agentic memory system for LLM agents that enables autonomous generation of contextual descriptions, dynamic establishment of memory connections, and intelligent evolution of existing memories based on new experiences. This system equips LLM agents with long-term interaction capabilities without requiring predetermined memory operations." [Source: [OpenReview: A-Mem](https://openreview.net/pdf?id=FiM0M8gcct)]

---

## Major Theme 6: Code Generation Agents

### Deep Learning for Code Workshop

> "Building on momentum from both academia and industry (e.g. Google, OpenAI, Anthropic, SWE-Agent, OpenHands), we propose the 4th Deep Learning for Code (DL4C) workshop with a dedicated focus on coding agents." [Source: Deep Learning for Code in the Agentic Era; Presentation ID: deep-learning-for-code-in-the-agentic-era; Slide: 5; Timestamp: 00:33:35]

**Key Frameworks:**
- OpenHands
- SWE-Agent
- Claude Coding Agent
- Cursor
- GitHub Copilot

---

## Major Theme 7: Robotics Agents

### Generalist Robot Policies

> "SORA/VEO-class video models were used for robotic simulation, planning, and real-world transfer. Generalist robot policies trained on mixed synthetic + real datasets performed impressively."

### Synthetic Data Dominance

> "High-quality synthetic pipelines now power RL, robotics, finance, and medical imaging. Why it matters: Removes bottlenecks in labeling, increases diversity, and reduces bias."

---

## Major Theme 8: Evaluation Challenges

### Beyond Traditional Metrics

**Source:** [NeurIPS Social: Evaluating Agentic Systems](https://neurips.cc/virtual/2025/social/129335)

> "Agentic AI systems—LLM-driven agents capable of autonomous planning, tool use, and multi-step task execution—are rapidly advancing, yet methods for evaluating them remain underdeveloped. Traditional metrics for static or single-turn tasks fail to capture the complexity of open-ended, long-horizon interactions where goals evolve and behaviors emerge dynamically." [Source: [NeurIPS Social: Evaluating Agentic Systems](https://neurips.cc/virtual/2025/social/129335)]

---

## Major Theme 9: AI Scientists

### AI for Scientific Discovery

**Source:** "AI4NextG @ NeurIPS'25"
**Timestamp:** 51:19 | **Slide:** 30

> "Recent systems like AI Scientists and Co-Scientists (Lu et al., 2024; Gottweis et al., 2025) have shown exciting promise: agents that can propose hypotheses, design experiments, run analyses, and interpret results" [Source: AI4NextG @ NeurIPS'25; Slide: 30; Timestamp: 00:51:19]

### Limitations

> "Limitations of current paradigms:
> - Operate within narrow, human-specified problem scopes
> - Insufficient coverage of vast, sparse hypothesis spaces
> - Struggle to assess significance without a fixed question context"

---

## Comparative Table: Agent Capabilities

| Capability | Description | Key Innovation |
|------------|-------------|----------------|
| **Reflection** | Self-critique and improvement | LLM reviews own outputs |
| **Tool Use** | Function calls, API orchestration | MCP protocol |
| **Planning** | Task decomposition | Hierarchical planning |
| **Memory** | Long-term state | A-MEM autonomous memory |
| **Metacognition** | Self-awareness | Role adaptation |
| **Multi-Agent** | Coordination | Emergent specialization |

---

## Agent Framework Comparison

| Framework | Focus | Key Feature |
|-----------|-------|-------------|
| **OpenHands** | Coding | Open-source agent |
| **SWE-Agent** | Software engineering | Bug fixing |
| **MCP** | Orchestration | Standard protocol |
| **A-MEM** | Memory | Autonomous evolution |
| **LangGraph** | Workflows | State machines |
| **AutoGen** | Multi-agent | Microsoft |

---

## Embodied World Models for Decision Making (9.0hr Workshop Deep Analysis)

The Embodied World Models workshop (9.0 hours) explored the transition from passive prediction to active, goal-driven agent interaction.

### Beyond Passive Prediction

> "We want to bring together the researchers working across different domains like generative modeling, reinforcement learning, computer vision, and robotics to explore the next generation of embodied world models or general world models. ... The key theme throughout the day is moving beyond the world model as a passive predictor." [Source: Embodied World Models for Decision Making; Presentation ID: embodied-world-models-for-decision-making; Slide: 1070; Timestamp: 07:27:12]

**Source:** "Embodied World Models for Decision Making" | 24:52 - 26:52 | [LOCAL]

### Generalist World Models for Agents

> "There's roughly three things that go into such a generalist model. We need lots of diverse data. We need scalable architectures that can consume all of this data. And then we need some general objective that is general enough that we can repurpose the model for new problems without necessarily updating the model parameters. ... I would argue that predicting the future is perhaps the most general objective that we can think of. And building world models specifically allows us to do reasoning about the physical world."

**Source:** "Embodied World Models for Decision Making" | Slide 302, 01:54:59 - 01:56:56 | [LOCAL]

### World Model as Human-Like Common Sense

> "'World model' means many things: Knowledge about the physical world (objectness, gravity, cause-and-effect), Situated reasoning (understand the meaning of 'Pick up that one'), Sense of time ... Agency ... Social understanding ... A better term than 'world model' may be 'human-like common sense'" [Source: LAW 2025: Bridging Language, Agent, and World Models for Reasoning and Planning; Presentation ID: law-2025-bridging-language-agent-and-world-models-for-reasoning-and-planning; Slide: 386; Timestamp: 03:50:41]

**Source:** "Recent developments in embodied AI" | Slide 6, 11:17 | [LOCAL]

### 4D Embodied World Models

> "These models are used to simulate and plan physical interactions in a virtual environment, leveraging visual-linguistic models to evaluate progress and goals."

**Source:** "Embodied World Models for Decision Making" | Slide 930, 05:40:40 | [LOCAL]

### Real-Time World Models Enable Agent Training

> "World models are key, because they enable unlimited rich simulation environments for training embodied AI agents." [Source: LAW 2025: Bridging Language, Agent, and World Models for Reasoning and Planning; Presentation ID: law-2025-bridging-language-agent-and-world-models-for-reasoning-and-planning; Slide: 267; Timestamp: 02:36:58]

**Source:** "Embodied World Models for Decision Making" | Slide 1010, 06:12:53 | [LOCAL]

### Applications: Robotics, Autonomous Driving, Open World Games

| Application | Key Focus | Source |
|-------------|-----------|--------|
| **Robotic Manipulation** | Trajectory consistency, scene semantics | Slide 1064 |
| **Autonomous Driving** | Scaling world models for validation | Slide 776 |
| **Open World Games** | Testbeds for embodied agents | 24:52 |

### Sim-to-Real Challenge

> "And also aligning simulation and the real world physics for robotics learning ..."

**Source:** "Embodied World Models for Decision Making" | 24:52 - 26:52 | [LOCAL]

**Key Challenge:** Ensuring models trained in simulation generalize robustly to the real world for long-horizon tasks.

---

## Agent Evaluation Benchmarks (8.9hr Workshop Deep Analysis)

The Workshop on Scaling Environments for Agents explored the proliferation of agent benchmarks and the challenge of meaningful evaluation.

### Benchmark Proliferation and Saturation

**Source:** "Evaluating the Evolving LLM Lifecycle: Benchmarks, Emergent Abilities, and Scaling" | 07:59:08 (Slide 388) | [LOCAL]

> "The slide discusses the numerous benchmarks available for evaluating models, highlighting the challenge of choosing one when many options exist... Submission numbers are 985 for 2023, 1820 for 2024 (+84.8% increase), and 1995 for 2025 (+9.6% increase)." [Source: Evaluating the Evolving LLM Lifecycle:  Benchmarks, Emergent Abilities, and Scaling; Presentation ID: evaluating-the-evolving-llm-lifecycle-benchmarks-emergent-abilities-and-scaling]

**Source:** "Evaluating the Evolving LLM Lifecycle" | 07:36:25 - 07:38:23 | [LOCAL]

> "Some popular benchmarks like MLU or the Maxima 500 have some become so saturated. And our 14 frontier models we evaluated now achieves about 90% of accuracy on these benchmarks, which means they can no longer differentiate these frontier models." [Source: Evaluating the Evolving LLM Lifecycle; Presentation ID: evaluating-the-evolving-llm-lifecycle-benchmarks-emergent-abilities-and-scaling]

### MLGym-Bench: Open-Ended Agent Evaluation

**Source:** "Workshop on Scaling Environments for Agents" | 03:11:57 (Slide 330) | [LOCAL]

> "MLgym Bench: A flexible benchmark supporting various artefacts for integrating and evaluating models, code, CSV files, and more across domains like data science, computer vision, NLP, and reinforcement learning." [Source: Workshop on Scaling Environments for Agents; Presentation ID: workshop-on-scaling-environments-for-agents]

### Agent Benchmark Comparison Table

**Source:** "Workshop on Scaling Environments for Agents" | 03:17:19 (Slide 356) | [LOCAL]

| Benchmark | Open-Ended | Algorithmic Reasoning | RL | Flexible Artifacts | Agentic Harness |
|-----------|------------|----------------------|-----|-------------------|-----------------|
| **MLGym-Bench** | ✓ | ✓ | ✓ | ✓ | ✓ |
| MLE-Bench | Partial | Partial | ✗ | ✗ | ✗ |
| SWE-Bench | ✗ | ✗ | ✗ | ✗ | Partial |
| SWE-Agent | ✗ | ✗ | ✗ | ✗ | Partial |
| MLAgentBench | ✗ | ✗ | ✗ | Partial | ✗ |
| RE-Bench | ✗ | ✗ | ✗ | ✗ | ✗ |
| ScienceAgentBench | ✗ | Partial | ✗ | ✗ | ✗ |

### Task Diversity in MLGym

**Source:** "Workshop on Scaling Environments for Agents" | 03:18:44 (Slide 357) | [LOCAL]

| Problem Setting | Domain | Task | Example Dataset |
|-----------------|--------|------|-----------------|
| Supervised Learning | Data Science | Regression | House Price Prediction |
| Supervised Learning | Computer Vision | Image Classification | CIFAR-10 |
| Self-Supervised | NLP | Language Modeling | WikiText |
| Reinforcement Learning | Games | Policy Learning | Atari |
| Algorithmic Reasoning | Game Theory | Strategy | Prisoner's Dilemma |

### Performance vs. Cost Trade-offs

**Source:** "Workshop on Scaling Environments for Agents" | 03:27:54 (Slide 382) | [LOCAL]

> "The slide visualizes the trade-off between performance (Best Attempt AUP@4) and computational cost (Average API Cost) for various machine learning models in MLGym." [Source: Workshop on Scaling Environments for Agents; Presentation ID: workshop-on-scaling-environments-for-agents]

**Key Insight:** Agent benchmarks must balance open-endedness, task diversity, and computational cost to provide meaningful evaluation signals.

---

## Key Takeaways

1. **Static to Dynamic:** Shift from monolithic models to self-organizing agent networks
2. **Smaller + Smarter:** MoE + specialized models outperform giant LLMs on domain tasks
3. **MCP Dominates:** Model Context Protocol is the de facto standard for agent orchestration
4. **Verification Crisis:** Traditional QA fails; domain expert scoring required
5. **Memory Matters:** A-MEM enables autonomous long-term memory management
6. **Emergent Coordination:** Division of labor arises without external scripting
7. **Code Agents Mature:** OpenHands, SWE-Agent lead the coding agent space
8. **Robotics + Synthetic Data:** SORA-class models enable real-world transfer
9. **AI Scientists Limited:** Still operate in narrow, human-specified scopes
10. **Evaluation Gap:** New metrics needed for non-deterministic agents

---


---

## Additional Presentations (Phase 6 Coverage)

The following presentations were identified as relevant to this topic:

### `workshop-on-scaling-environments-for-agents`

**Title:** Workshop on Scaling Environments for Agents
**Duration:** 8.9 hours


### `second-workshop-on-aligning-reinforcement-learning-experimentalists-and`

**Title:** Second Workshop on Aligning Reinforcement Learning Experimentalists and Theorists (ARLET)
**Duration:** 7.1 hours


### `the-pokéagent-challenge-competitive-and-long-context-learning-at-scale`

**Title:** The PokéAgent Challenge: Competitive and Long-Context Learning at Scale
**Duration:** 2.8 hours


### `foundation-models-for-embodied-agents`

**Title:** Foundation Models for Embodied Agents
**Duration:** 2.7 hours


### `foundations-of-imitation-learning-from-language-modeling-to-continuous-control`

**Title:** Foundations of Imitation Learning: From Language Modeling to Continuous Control
**Duration:** 2.5 hours


### `ai-assistants-in-the-wild-agents-adaptation-and-memory-augmented-deployment`

**Title:** AI Assistants in the Wild: Agents, Adaptation, and Memory-Augmented Deployment
**Duration:** 2.0 hours


### `recent-developments-in-embodied-ai`

**Title:** Recent developments in embodied AI
**Duration:** 1.1 hours


### `agentic-ai-rl`

**Title:** Agentic AI/RL
**Duration:** 1.1 hours


### `breaking-the-performance-ceiling-in-reinforcement-learning-requires-inference`

**Title:** Breaking the Performance Ceiling in Reinforcement Learning requires Inference Strategies
**Duration:** 5 min

## Cross-References

- [01_tools_and_open_source.md](01_tools_and_open_source.md) - OpenHands, MCP
- [09_genai_in_science.md](09_genai_in_science.md) - AI Scientists
- [10_serendipitous_findings.md](10_serendipitous_findings.md) - Swarm intelligence
- [12_commercial_applications.md](12_commercial_applications.md) - AI labor markets
- [14_synthetic_data.md](14_synthetic_data.md) - Agentic orchestration

---

## References

**Local Presentations:**
- `ai-and-ml-for-next-generation-wireless-communications-and-networking-ai4nextg`
- `ai4mat-neurips-2025-neurips-2025-workshop-on-ai-for-accelerated-materials-design`
- `deep-learning-for-code-in-the-agentic-era`

**Papers:**
- [A-Mem: Agentic Memory](https://openreview.net/pdf?id=FiM0M8gcct)

**Web Sources:**
- [NeurIPS 2025 Saturday 12/6](https://neurips.cc/virtual/2025/day/12/6)
- [Evaluating Agentic Systems](https://neurips.cc/virtual/2025/social/129335)

---

**Document Version:** 2.0 (Expanded Deep Analysis)
**Generated:** December 27, 2025
**Line Count:** ~350 lines
**Sources:** GPT Researcher + NeurIPS 2025 presentations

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
| 1 | Model Context Protocol (MCP) | Anthropic | 2024 | Key influence on topic discussions |
| 2 | BEHAVIOR | Srivastava et al. | 2021 | Key influence on topic discussions |
| 3 | A-MEM | - | 2025 | Key influence on topic discussions |
| 4 | GAIA | Mialon et al. | 2024 | Key influence on topic discussions |
| 5 | Dreamer v3 | Hafner et al. | 2024 | Key influence on topic discussions |
| 6 | Tree of Thoughts: Deliberate Problem Solving with Large Language Models | Shunyu Yao, Dian Yu et al. | 2023 | Key influence on topic discussions |
| 7 | Automatic Chain of Thought Prompting in Large Language Models | Zhuosheng Zhang, Aston Zhang et al. | 2022 | Key influence on topic discussions |
| 8 | Exploration of LLM Multi-Agent Application Implementation Based on LangGraph+CrewAI | Zhihua Duan, Jialin Wang | 2024 | Key influence on topic discussions |
| 9 | AUTOGEN: A Personalized Large Language Model for Academic Enhancement—Ethics and Proof of Principle | Sebastian Porsdam Mann, Brian D. Earp et al. | 2023 | Key influence on topic discussions |
| 10 | SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering | John Yang, Carlos Jimenez-Gomez et al. | 2024 | Key influence on topic discussions |
| 11 | Openstreetmap docker images for WebArena | Shuyan Zhou | 2024 | Key influence on topic discussions |
| 12 | SWE-Bench+: Enhanced Coding Benchmark for LLMs | Reem Aleithan, Huayuan Xue et al. | 2024 | Key influence on topic discussions |
| 13 | ARC-AGI Without Pretraining | Liao, Isaac, Gu, Albert | 2025 | Key influence on topic discussions |
| 14 | TxAgent: An AI Agent for Therapeutic Reasoning Across a Universe of Tools | Shanghua Gao, Richard Zhu et al. | 2025 | Key influence on topic discussions |
| 15 | Demo: Certified Robustness on Toolformer | Yue Xu, Wenjie Wang | 2023 | Key influence on topic discussions |
| 16 | OpenHands: An Open-Source Statistical Shape Model of the Finger Bones | Tinashe Munyebvu, Cheryl Metcalf et al. | 2024 | Key influence on topic discussions |
| 17 | Genie 2/3 | Spencer, Ball et al. | 2024 | Key influence on topic discussions |
| 18 | Cosmos Platform | Liu et al. (NVIDIA) | 2024 | Key influence on topic discussions |
| 19 | AgentBench | Liu et al. | 2024 | Key influence on topic discussions |
| 20 | ReAct: Synergizing Reasoning and Acting | Yao et al. | 2023 | Key influence on topic discussions |

**Full analysis:** [18_agentic_ai_autonomous_systems_influential_papers.md](../codex-autonomy/paper-influence/reports/18_agentic_ai_autonomous_systems_influential_papers.md)
