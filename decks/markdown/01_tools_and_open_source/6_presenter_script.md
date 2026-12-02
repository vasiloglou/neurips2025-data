# Presenter Script: Tools And Open Source at NeurIPS 2025

<!--
GENERATED: 2026-02-07T08:28:34.306499
TOPIC: 01_tools_and_open_source
GENERATOR: generate_presenter_script.py (Pass 6)
SOURCE_SLIDES: 5_draft_slides_with_images.md
TOTAL_SLIDES: 68
TOTAL_TIME: ~53 min
-->

## Timing Summary

| Section | Slides | Count | Est. Time |
|---------|--------|-------|-----------|
| Opening Context | 1-5 | 5 | ~3 min 30s |
| Agent Architecture | 6-11 | 6 | ~4 min 30s |
| Evaluation Methodology | 12-20 | 9 | ~7 min 30s |
| Coding Agents | 21-28 | 8 | ~6 min 30s |
| Physical AI | 29-34 | 6 | ~4 min 30s |
| Open Science | 35-46 | 12 | ~9 min 45s |
| Infrastructure & Domains | 47-59 | 13 | ~10 min 45s |
| Emerging Concepts | 60-65 | 6 | ~4 min 30s |
| Closing | 66-68 | 3 | ~2 min 15s |
| **Total** | **1-68** | **68** | **~53 min** |

---

### [SLIDE 1] Tools and Open Source at NeurIPS 2025
**Time:** ~15s | **Section:** Opening Context

**SAY:**
> Welcome everyone to our deep dive into the current state of AI tools and open source. This year marks a critical inflection point where we're moving beyond flashy demos to tackle the hard problems of production reliability. We've analyzed over 50 new tools and benchmarks to understand where the field is heading and what's actually working at scale.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content covering tools and open source landscape
- Focus on production systems vs. demonstration prototypes
- Comprehensive analysis of emerging tools and evaluation methods

**TRANSITION:** "Let me walk you through what we'll cover in the next 20 minutes..."

---

### [SLIDE 2] Agenda
**Time:** ~15s | **Section:** Opening Context

**SAY:**
> Our journey today spans eight critical areas, from the maturation imperative facing our field to the emerging frontiers in cognitive AI. We'll examine how the community is structuring generative compute, rethinking evaluation, and pushing into physical AI deployment.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content outlining presentation structure
- Eight major topic areas covering technical and methodological advances
- Progression from fundamental issues to emerging applications

**TRANSITION:** "But first, let's establish the big picture of where we stand today..."

---

### [SLIDE 3] Executive Summary: From Hype to Reliability
**Time:** ~1 min | **Section:** Opening Context

**SAY:**
> The headline story of 2024 has been our field's sobering encounter with the reliability gap. While static benchmarks like SWE-Bench Verified suggested we were achieving 76-81% success rates on real-world coding tasks, the reality is far more humbling. Meanwhile, open-source platforms like OpenHands are democratizing access to agent capabilities that now rival proprietary systems, and physical AI is finally moving from labs to deployment with platforms like NVIDIA Cosmos leading the charge.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "OpenHands: An Open Platform for AI Software Developers as Generalist Agents" (Wang et al., 2024) [arXiv:2407.16741]
- Paper: "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?" (Jimenez et al., 2024) [ICLR 2024]
- Related platforms: NVIDIA Cosmos for physical AI deployment
- Key insight: Gap between benchmark performance and production reliability

**TRANSITION:** "This reliability crisis stems from what we're calling the 'Demo Soup' problem..."

---

### [SLIDE 4] Key Theme: The 'Demo Soup' Problem
**Time:** ~1 min | **Section:** Opening Context

**SAY:**
> We've all seen it - agent frameworks that wow audiences in controlled demos but crumble under real-world complexity. The current approach of stringing together increasingly elaborate "essay prompts" creates systems that are brittle, expensive, and surprisingly vulnerable to security exploits. When you mix control instructions directly with user input, you're essentially building a house of cards that grows more unstable with every new capability you add.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content about agent framework limitations
- Technical issues: prompt brittleness, security vulnerabilities, cost scaling
- Architectural problems with current prompt-based approaches

**TRANSITION:** "This architectural fragility intersects with an even deeper problem in how we measure progress..."

---

### [SLIDE 5] Key Theme: Benchmark Contamination Crisis
**Time:** ~1 min | **Section:** Opening Context

**SAY:**
> The contamination crisis in our benchmarks is more severe than most realize. When models score 76-81% on public SWE-Bench Verified but drop to just 23% on the time-segmented SWE-Bench Pro, we're not seeing minor calibration issues - we're seeing fundamental problems with how we evaluate capability. This pattern, confirmed by research like LiveCodeBench's contamination-free evaluation, forces us toward dynamic benchmarks that can't be gamed through training data inclusion.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?" (Jimenez et al., 2024) [ICLR 2024]
- Paper: "LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code" (Jain et al., 2024) [ICML 2024]
- Key metrics: 76-81% vs 23% performance gap between public and private benchmarks
- Key insight: Training data leakage fundamentally compromises static evaluation

**TRANSITION:** "With this context in mind, let's dive into how the community is addressing these challenges, starting with agent architecture..."

---

### [SLIDE 6] Structuring Generative Compute
**Time:** ~15s | **Section:** Agent Architecture

**SAY:**
> As we move beyond simple prompting approaches, the question becomes: how do we architect AI systems that are both powerful and reliable? The current landscape of agent frameworks suffers from what IBM Research calls "demo soup" - architectures that work great for prototypes but fall apart at scale.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content introducing structured approaches to generative AI systems
- Setting up the contrast between current ad-hoc methods and systematic architecture

**TRANSITION:** "Let's examine this critique more closely and see what IBM Research proposes as a solution..."

---

### [SLIDE 7] Theme 1: Solving 'Demo Soup' with Generative Computing
**Time:** ~15s | **Section:** Agent Architecture

**SAY:**
> IBM Research has coined the term "demo soup" to describe the current state of agent architectures - systems built on ad-hoc prompting that work well in demos but become unmaintainable nightmares in production. Their Mellea library represents a fundamental shift from treating LLMs as black boxes we prompt, to structured programs we compose.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Mellea: Generative Computing for Reliable AI Systems" (Nathan Fulton, Hendrik Strobelt, 2025) [NeurIPS 2025 Tutorial]
- IBM Blog: https://research.ibm.com/blog/generative-computing-mellea
- Key insight: Moving from prompts to structured programming paradigms

**TRANSITION:** "But what exactly are the bottlenecks that make current agent architectures so problematic?"

---

### [SLIDE 8] Agent Bottlenecks: Context, Planning, & Reliability
**Time:** ~1 min | **Section:** Agent Architecture

**SAY:**
> The problems with current agent architectures fall into three critical areas. First, maintainability suffers because prompts become over-engineered and model-specific - what works on GPT-4 breaks on Claude. Second, security becomes what IBM calls "security by prayer" because we're mixing instructions and data in the same context window, making prompt injection attacks inevitable. Finally, efficiency tanks because these unstructured approaches require massive 70B+ parameter models just to handle basic reasoning tasks that should be solvable with much smaller models.

**CONTEXT** (not spoken -- for presenter reference):
- General analysis of current agent architecture limitations
- Referenced from IBM Research's critique of existing approaches
- Key insight: Current architectures conflate multiple concerns into monolithic prompt engineering

**TRANSITION:** "Mellea addresses these bottlenecks through a radically different approach to structuring generative computation..."

---

### [SLIDE 9] Mellea: Structured Generative Programming
**Time:** ~1 min | **Section:** Agent Architecture

**SAY:**
> Instead of crafting ever-longer essay prompts, Mellea treats LLM interactions as typed function calls within structured programs. This enforces compositional contracts between modules and uses task decomposition with information hiding - basically applying decades of software engineering wisdom to generative AI. Rather than hoping a single massive prompt will work, you build systems from composable, testable components where each LLM call has a specific, well-defined purpose.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Mellea: Generative Computing for Reliable AI Systems" (Nathan Fulton, Hendrik Strobelt, 2025) [NeurIPS 2025 Tutorial]
- URL: https://mellea.ai
- Key insight: Applying software engineering principles to generative AI architecture

**TRANSITION:** "The performance improvements from this structured approach are quite remarkable..."

---

### [SLIDE 10] Mellea Performance Impact
**Time:** ~1 min | **Section:** Agent Architecture

**SAY:**
> The results speak for themselves: 8B parameter models running on Mellea's structured framework match the performance of 70B models using traditional essay prompts. This isn't just about cost savings - though the inference latency and cost reductions are significant. The structure itself improves accuracy on identical models, and perhaps most importantly for production systems, it creates auditable code artifacts instead of just prompt logs that are impossible to debug or maintain.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Mellea: Generative Computing for Reliable AI Systems" (Nathan Fulton, Hendrik Strobelt, 2025) [NeurIPS 2025 Tutorial]
- Performance metrics: 8B models (Mellea) matching 70B models (essay prompts)
- Key insight: Structure enables both efficiency and reliability improvements

**TRANSITION:** "This mirrors a fundamental lesson we learned decades ago in traditional software engineering..."

---

### [SLIDE 11] The Lesson from Software Engineering
**Time:** ~1 min | **Section:** Agent Architecture

**SAY:**
> This quote perfectly captures the core problem: we've taken software architectures designed to make demos easy to build, and then tried to scale them into production systems. The result is what the quote calls "an exercise in obscuration" - systems that become more complex and less reliable as they grow. The generative AI field is essentially repeating the same architectural mistakes that traditional software engineering solved decades ago through modular design, separation of concerns, and compositional thinking.

**CONTEXT** (not spoken -- for presenter reference):
- General software engineering wisdom applied to AI systems
- Historical parallel between early software development and current AI architecture challenges
- Key insight: Architectural principles transcend specific technologies

**TRANSITION:** "With these architectural foundations in mind, let's turn to how we can properly evaluate whether these structured approaches actually work in practice..."

---

### [SLIDE 12] Rethinking Model Evaluation
**Time:** ~15s | **Section:** Evaluation Methodology

**SAY:**
> Now let's shift gears to our second major theme - evaluation methodology. As we've seen these sophisticated agent architectures emerge, we're facing a fundamental crisis in how we measure their performance, and it's forcing us to completely rethink our evaluation paradigms.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The heart of this crisis lies in our over-reliance on static benchmarks..."

---

### [SLIDE 13] Theme 2: The Benchmark Crisis
**Time:** ~15s | **Section:** Evaluation Methodology

**SAY:**
> We're witnessing the death of static benchmarks as reliable evaluation tools. The field is rapidly moving toward dynamic evaluation methods, and we're finally starting to measure the noise that's been hiding in our evaluation systems all along.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Static evaluation insufficient for modern AI systems

**TRANSITION:** "To understand why static benchmarks are failing us, let's examine the contamination problem..."

---

### [SLIDE 14] Static Benchmarks: The Contamination Problem
**Time:** ~1 min | **Section:** Evaluation Methodology

**SAY:**
> The fundamental issue is data contamination - models trained on massive open GitHub repositories are essentially memorizing the test cases. Take SWE-Bench Verified, where all the issues are publicly accessible on GitHub. There's a high probability that models have literally seen these exact problems during training, leading to artificially inflated performance scores that don't reflect true coding capability. This contamination problem undermines the validity of our most trusted benchmarks.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?" (Carlos E. Jimenez, John Yang, Alexander Wettig, Shunyu Yao, Kexin Pei, Ofir Press, Karthik Narasimhan, 2024) [ICLR 2024]
- Key insight: Public repository training leads to test set memorization

**TRANSITION:** "The extent of this performance inflation becomes clear when we look at SWE-Bench Pro results..."

---

### [SLIDE 15] SWE-Bench Pro: Quantifying the Performance Gap
**Time:** ~1 min | **Section:** Evaluation Methodology

**SAY:**
> Here's the smoking gun - while models achieve 76-81% on SWE-Bench Verified using public repositories, they drop dramatically to just 23% on SWE-Bench Pro, which uses private and copyleft codebases. This massive performance gap reveals the true extent of contamination bias. SWE-Bench Pro gives us our first honest look at enterprise-level coding capability by eliminating the memorization advantage.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?" (Carlos E. Jimenez, John Yang, Alexander Wettig, Shunyu Yao, Kexin Pei, Ofir Press, Karthik Narasimhan, 2024) [ICLR 2024]
- Key insight: 50+ percentage point drop when contamination is eliminated

**TRANSITION:** "Beyond proprietary datasets, we need systematic approaches to prevent contamination..."

---

### [SLIDE 16] Solution: LiveCodeBench
**Time:** ~1 min | **Section:** Evaluation Methodology

**SAY:**
> LiveCodeBench offers an elegant solution by collecting problems from platforms like LeetCode and AtCoder only after a model's training cutoff date. Their time-segmented evaluation approach has already caught contamination in major models including GPT-4o and DeepSeek. By using fresh data that simply didn't exist during training, LiveCodeBench prevents memorization entirely and gives us contamination-free evaluation.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code" (Naman Jain, King Han, Alex Gu, Wen-Ding Li, Fanjia Yan, Tianjun Zhang, Sida Wang, et al., 2024) [ICML 2024]
- Key insight: Time-based data collection prevents contamination

**TRANSITION:** "This temporal approach extends beyond coding challenges to real-world software issues..."

---

### [SLIDE 17] Solution: SWE-Bench-Live
**Time:** ~1 min | **Section:** Evaluation Methodology

**SAY:**
> SWE-Bench-Live takes the temporal approach further by continuously updating with new GitHub issues. Their results confirm our contamination fears - models scored 22.96% on older instances but only 18.89% on fresh ones. This 4-point drop demonstrates clear overfitting to static snapshots and highlights why continuous evaluation is essential for monitoring agent performance over time.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code" (Naman Jain, King Han, Alex Gu, Wen-Ding Li, Fanjia Yan, Tianjun Zhang, Sida Wang, et al., 2024) [ICML 2024]
- Key insight: Continuous benchmarks reveal performance degradation on fresh data

**TRANSITION:** "Even with contamination-free data, we need better evaluation methods than single model judges..."

---

### [SLIDE 18] Juries, Not Judges
**Time:** ~1 min | **Section:** Evaluation Methodology

**SAY:**
> Single LLM judges like GPT-4 are proving insufficient for reliable evaluation. The solution is Jury-on-Demand systems that dynamically assemble panels of judges, selecting evaluators based on task complexity and data distribution characteristics. These jury systems significantly outperform static single-judge setups, giving us more robust and reliable assessment of agent capabilities.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Multi-judge systems improve evaluation reliability

**TRANSITION:** "Beyond better judges, we need to quantify the noise inherent in our evaluation systems..."

---

### [SLIDE 19] Measuring Evaluation Noise
**Time:** ~1 min | **Section:** Evaluation Methodology

**SAY:**
> Current leaderboards completely lack statistical significance testing, which is problematic when noise can be decomposed into prediction variance, data sampling effects, and total system noise. We need paired testing protocols for valid model comparisons, and this is especially critical in agent benchmarks where small sample sizes dramatically amplify noise effects.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Statistical rigor missing from current evaluation practices

**TRANSITION:** "This statistical approach leads us to new quality metrics for benchmarks themselves..."

---

### [SLIDE 20] New Metrics for Benchmark Quality
**Time:** ~1 min | **Section:** Evaluation Methodology

**SAY:**
> We're developing comprehensive metrics to assess benchmark quality itself. Hardness measured via Item Response Theory, Severability for ranking stability, and Diversity for semantic question variety. These metrics have already revealed that popular benchmarks like MMLU and MATH500 are now too easy and saturated, explaining why we see such tight clustering at the top of leaderboards.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Systematic benchmark quality assessment reveals saturation

**TRANSITION:** "With these evaluation foundations established, let's examine how they apply to the emerging landscape of coding agents..."

---

### [SLIDE 21] Scaling Autonomous Coding
**Time:** ~15s | **Section:** Coding Agents

**SAY:**
> Now let's dive into our third major theme: the explosion of autonomous coding agents. We're witnessing a fundamental shift where AI systems aren't just generating code snippets, but acting as full software developers who can navigate complex codebases, run tests, and solve real-world GitHub issues end-to-end.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Transition from code completion to autonomous software development

**TRANSITION:** "The leader in this space has been the open-source OpenHands platform..."

---

### [SLIDE 22] Theme 3: Code Agents & OpenHands
**Time:** ~15s | **Section:** Coding Agents

**SAY:**
> The open-source community has really driven innovation here, with OpenHands emerging as the flagship platform. What makes this particularly exciting is how it's fundamentally changing our evaluation paradigms - we're moving beyond simple code generation to measuring how well agents can manipulate entire development environments.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "OpenHands: An Open Platform for AI Software Developers as Generalist Agents" (Xingyao Wang et al., 2024) [arXiv:2407.16741]
- Key insight: Open-source driving innovation in autonomous coding agents
- GitHub: https://github.com/All-Hands-AI/OpenHands

**TRANSITION:** "Let me show you just how dominant OpenHands has become across multiple benchmarks..."

---

### [SLIDE 23] OpenHands: The Open Source Leader
**Time:** ~1 min | **Section:** Coding Agents

**SAY:**
> OpenHands, formerly known as OpenDevin, has absolutely dominated the coding agent landscape. They've achieved 60.6% accuracy on SWE-Bench Verified, making them number one on what's considered the gold standard for evaluating code agents on real GitHub issues. But what's even more impressive is their performance on Multi-SWE-Bench, where they're leading across eight different programming languages. This isn't just a Python success story - they're showing true multilingual coding competence.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "OpenHands: An Open Platform for AI Software Developers as Generalist Agents" (Xingyao Wang et al., 2024) [arXiv:2407.16741]
- Related papers: #3 "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?" (Carlos E. Jimenez et al., ICLR 2024)
- Key insight: Open-source platform achieving SOTA across multiple language benchmarks

**TRANSITION:** "What's fascinating is how they achieved this through a surprisingly simple architectural approach..."

---

### [SLIDE 24] OpenHands Architecture Philosophy
**Time:** ~1 min | **Section:** Coding Agents

**SAY:**
> OpenHands made a counterintuitive design choice that's paying off beautifully. While other systems like MetaGPT create complex hierarchies with boss agents managing manager agents managing engineer agents, OpenHands went with a single, flexible agent approach. They've proven that simpler architectures often generalize better than these elaborate multi-agent orchestration systems. Sometimes the best solution is the most elegant one.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "OpenHands: An Open Platform for AI Software Developers as Generalist Agents" (Xingyao Wang et al., 2024) [arXiv:2407.16741]
- Key insight: Simple single-agent architecture outperforms complex multi-agent hierarchies

**TRANSITION:** "But simple doesn't mean they're not scaling intelligently - they've embraced the shift to inference-time compute..."

---

### [SLIDE 25] Scaling Intelligence: The Shift to Inference-Time Compute
**Time:** ~1 min | **Section:** Coding Agents

**SAY:**
> OpenHands exemplifies the industry's pivot toward inference-time scaling rather than just throwing more parameters at the problem. They use a finetuned Qwen 2.5 Coder Instruct 32B model as a critic that selects the best solution from multiple agent attempts - essentially a best-of-N approach. This lets them achieve state-of-the-art results without needing massive parameter counts, proving that smart architecture can beat brute force scaling.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on inference-time compute scaling
- Key insight: Critic models and best-of-N selection achieving SOTA without massive parameters

**TRANSITION:** "Of course, evaluating these agents requires entirely new benchmarking approaches, starting with TerminalBench..."

---

### [SLIDE 26] TerminalBench: Sandboxed Evaluation
**Time:** ~1 min | **Section:** Coding Agents

**SAY:**
> TerminalBench represents a crucial evolution in how we evaluate coding agents. Instead of just measuring text generation, it puts agents into real Docker containers and tests whether they can actually manipulate development environments. We're talking about file operations, git workflows, building projects - the messy reality of software development. This sandboxed approach ensures we're measuring real-world capabilities, not just the ability to generate plausible-looking code.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "TerminalBench: Benchmarking Language Models as Terminal Agents" (Ludwig Schmidt et al., NeurIPS 2025 Workshop) [arXiv:2601.11868]
- Key insight: Moving from text generation evaluation to environment manipulation testing

**TRANSITION:** "Another critical dimension we're finally measuring is code performance optimization..."

---

### [SLIDE 27] SWE-Perf: Performance Optimization
**Time:** ~1 min | **Section:** Coding Agents

**SAY:**
> SWE-Perf tackles something that's been surprisingly neglected in our evaluation landscape: can AI actually make code faster and more memory-efficient? This benchmark focuses on optimizing Pandas and SQLite operations - the kind of performance work that can save enterprises serious money in cloud costs. It's a crucial step beyond functional correctness toward the kind of optimization expertise that senior developers bring to production systems.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "SWE-Perf: Benchmarking LLMs on Code Performance Optimization" (Xinyi He et al., NeurIPS 2025 Workshop) [arXiv:2507.12415v1]
- Key insight: First benchmark focused on code performance rather than just functional correctness

**TRANSITION:** "At the cutting edge of evaluation, we're even starting to tackle formally verified code generation..."

---

### [SLIDE 28] Verifiable Code Generation
**Time:** ~1 min | **Section:** Coding Agents

**SAY:**
> The Verina benchmark from Dawn Song's team at UC Berkeley pushes the frontier even further, requiring models to generate not just code, but also specifications and formal proofs. Current models are still struggling here with single-digit success rates, but specialized systems like Harmonic are showing rapid progress. This represents the future of safety-critical software development, where we need mathematical guarantees about code correctness, particularly in languages like Dafny and Lean.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Verina: A Unified Platform for Evaluating Verifiable Code Generation" (Dawn Song et al., NeurIPS 2025 Workshop) [arXiv:2505.23135]
- Key insight: Formal verification evaluation showing current limitations but specialized system progress

**TRANSITION:** "This focus on real-world capability extends beyond software into the physical world, which brings us to our next theme: Physical AI..."

---

### [SLIDE 29] Simulating Physical Reality
**Time:** ~15s | **Section:** Physical AI

**SAY:**
> Moving from coding agents to physical systems, we enter perhaps the most challenging frontier in AI: understanding and simulating the physical world. While we've mastered text and images, modeling the complex dynamics of real-world physics and robotics has remained elusive.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "But 2025 may be the year this changes dramatically..."

---

### [SLIDE 30] Theme 4: Physical AI & NVIDIA Cosmos
**Time:** ~15s | **Section:** Physical AI

**SAY:**
> NVIDIA's Cosmos platform represents what they're calling "the ChatGPT moment for robotics." Just as large language models democratized AI development, world foundation models promise to make physical AI accessible to all developers by turning simulation into the new training ground.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Cosmos World Foundation Model Platform for Physical AI" (NVIDIA Research Team, Ming-Yu Liu et al., 2025) [arXiv:2501.03575]
- Key insight: Simulation-based training could democratize robotics development

**TRANSITION:** "To understand why this matters, we need standardized benchmarks..."

---

### [SLIDE 31] BEHAVIOR-1K: ImageNet for Robotics
**Time:** ~1 min | **Section:** Physical AI

**SAY:**
> Just as ImageNet transformed computer vision, BEHAVIOR-1K aims to be the ImageNet for robotics with a benchmark of 1,000 household activities in simulation. This addresses a critical problem in robotics research: fragmented, incompatible benchmarks that make it impossible to compare different approaches. By focusing on long-horizon, complex tasks like "prepare dinner" or "clean the house," BEHAVIOR-1K pushes beyond simple manipulation toward the kind of embodied intelligence we need for real-world deployment.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Standardized benchmarking could accelerate robotics research like ImageNet did for vision

**TRANSITION:** "The technical foundation enabling this vision lies in Cosmos's modular architecture..."

---

### [SLIDE 32] Cosmos Platform Components
**Time:** ~1 min | **Section:** Physical AI

**SAY:**
> Cosmos breaks down the physical AI challenge into specialized components: Predict2.5 simulates future world states from current observations, Transfer2.5 handles spatial control inputs for precise manipulation, and Reason2 provides physical common sense reasoning. Critically, they've built in safety guardrails from the ground up—because when AI controls physical systems, failure modes can have real-world consequences. This modular approach lets developers mix and match capabilities rather than building everything from scratch.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Cosmos World Foundation Model Platform for Physical AI" (NVIDIA Research Team, Ming-Yu Liu et al., 2025) [arXiv:2501.03575]
- GitHub: https://github.com/nvidia-cosmos
- Key insight: Modular architecture enables specialized physical AI capabilities with built-in safety

**TRANSITION:** "At the heart of this platform are the world foundation models themselves..."

---

### [SLIDE 33] World Foundation Models
**Time:** ~1 min | **Section:** Physical AI

**SAY:**
> These world foundation models generate physics-based videos from text descriptions or sensor data, crucially modeling object permanence and physical interactions that define our reality. Think of it as next-token prediction, but for the physical world—predicting what happens next in real-time based on physics rather than just patterns. Available in sizes from 4B to 14B parameters, they're already accessible on Hugging Face, making this cutting-edge research immediately usable by the broader community.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Cosmos World Foundation Model Platform for Physical AI" (NVIDIA Research Team, Ming-Yu Liu et al., 2025) [arXiv:2501.03575]
- Hugging Face: https://huggingface.co/nvidia/Cosmos-Predict2.5-2B
- Key insight: Physical world prediction as next-token prediction for reality

**TRANSITION:** "The real validation comes from industry adoption..."

---

### [SLIDE 34] Industry Adoption
**Time:** ~1 min | **Section:** Physical AI

**SAY:**
> What's remarkable is the breadth of early adoption: humanoid robotics companies like 1X, Figure AI, and Agility Robotics are integrating Cosmos, alongside industrial players like Agile Robots and IntBot, plus autonomous vehicle companies including Waabi, XPENG, and Uber. This isn't just academic research—we're seeing the transition from research prototypes to real deployment across multiple robotics domains. It suggests we may indeed be approaching that "ChatGPT moment" for physical AI.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Broad industry adoption validates the transition from research to practical deployment

**TRANSITION:** "This brings us to our final theme: how open science is accelerating all of these developments..."

---

### [SLIDE 35] Accelerating Scientific Discovery
**Time:** ~15s | **Section:** Open Science

**SAY:**
> Moving beyond AI tooling for everyday tasks, we're seeing a fundamental shift toward open science infrastructure that's accelerating discovery across disciplines. The next set of papers shows how transparency and collaborative frameworks are reshaping how we build and deploy scientific AI.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with a project that's redefining what 'open source' actually means in the AI era..."

---

### [SLIDE 36] Theme 5: Radical Transparency (LLM360)
**Time:** ~15s | **Section:** Open Science

**SAY:**
> LLM360 is challenging the AI community's definition of "open source" with their K2-V2 model release. While most open models give you final weights, LLM360 believes reproducibility requires releasing everything—the full training trajectory, intermediate checkpoints, and complete data lineage.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Model: K2-V2 available on Hugging Face

**TRANSITION:** "But why does this level of transparency actually matter for the research community?"

---

### [SLIDE 37] Why Full Transparency Matters
**Time:** ~1 min | **Section:** Open Science

**SAY:**
> This radical transparency serves four critical purposes in scientific AI. First, reproducibility—you can verify exact training dynamics rather than just trusting final results. Second, it enables research into how capabilities emerge during training, which is crucial for understanding AI development. Third, it builds trust through complete visibility into data sources and training procedures. And finally, it democratizes AI by enabling smaller research groups to build on top of massive training runs they could never afford to replicate themselves.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Full transparency enables smaller labs to participate in large-scale AI research

**TRANSITION:** "Here's what LLM360's implementation of this philosophy looks like in practice..."

---

### [SLIDE 38] LLM360: A Blueprint for Reproducible AI
**Time:** ~1 min | **Section:** Open Science

**SAY:**
> LLM360 doesn't just release a model—they release an entire training ecosystem. We're talking about over 10 terabytes of training data, more than 500 intermediate checkpoints throughout training, complete training code, logs, and even raw evaluation outputs. Their goal isn't just to share a working model, but to enable full reproducibility of the entire training process from start to finish.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key metrics: 10TB+ data, 500+ checkpoints

**TRANSITION:** "Their latest release, K2-V2, demonstrates that radical transparency doesn't compromise performance..."

---

### [SLIDE 39] K2-V2: Fully Open, High Performance
**Time:** ~1 min | **Section:** Open Science

**SAY:**
> K2-V2 is a 70-billion parameter dense transformer that actually outperforms Qwen2.5-72B on key benchmarks. It shows strong long-context consistency and deep mathematical understanding, proving that you don't need to sacrifice capability for transparency. This challenges the assumption that competitive models require proprietary training methods.

**CONTEXT** (not spoken -- for presenter reference):
- Model: K2-V2, 70B parameters
- Benchmark: Outperforms Qwen2.5-72B
- Key capabilities: Long-context consistency, mathematical reasoning

**TRANSITION:** "Beyond model transparency, we're seeing tools that bring this same openness to scientific domains..."

---

### [SLIDE 40] Theme 6: AI for Science
**Time:** ~15s | **Section:** Open Science

**SAY:**
> The second major theme is AI systems designed specifically for scientific discovery—moving from general code generation to specialized lab automation and what researchers are calling the "Lab Operating System." We're seeing infrastructure emerge across biology, chemistry, and materials science.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Starting with biology, ToolUniverse is building an ecosystem that connects AI to the entire biomedical research pipeline..."

---

### [SLIDE 41] ToolUniverse: The Biomedical Ecosystem
**Time:** ~1 min | **Section:** Open Science

**SAY:**
> ToolUniverse has assembled an ecosystem of over 700 biomedical tools—APIs, databases, and specialized utilities—with a standardized protocol for LLMs to orchestrate them. Rather than training models on biomedical data, they're enabling dynamic composition of "AI Scientists" that can access the same tools human researchers use, but at machine speed and scale.

**CONTEXT** (not spoken -- for presenter reference):
- Platform: ToolUniverse
- Scale: 700+ biomedical tools
- Key insight: Tool orchestration vs. training on biomedical data

**TRANSITION:** "Moving from digital tools to physical labs, LabOS is bringing AI directly into wet-lab workflows..."

---

### [SLIDE 42] LabOS & LabSuperVision
**Time:** ~1 min | **Section:** Open Science

**SAY:**
> LabOS is an AI-XR system that uses smart glasses to guide scientists through wet-lab workflows via augmented reality. Their LabSuperVision benchmark tests visual reasoning in laboratory settings—can AI systems detect issues like reagent contamination or protocol deviations by watching lab work? This represents a shift toward AI as a lab partner rather than just a data analysis tool.

**CONTEXT** (not spoken -- for presenter reference):
- System: LabOS (AI-XR with smart glasses)
- Benchmark: LabSuperVision
- Key capability: Visual reasoning for lab safety and protocols

**TRANSITION:** "For computational biology, Virtual Cell Platform is standardizing how we work with single-cell data..."

---

### [SLIDE 43] Virtual Cell Platform
**Time:** ~1 min | **Section:** Open Science

**SAY:**
> Virtual Cell Platform creates an integrated ecosystem for single-cell transcriptomics that separates the science from the data wrangling. Researchers get instant access to multimodal cell data with over 20 standardized performance metrics, letting them focus on biological insights rather than data preprocessing pipelines. It's democratizing access to cutting-edge single-cell analysis.

**CONTEXT** (not spoken -- for presenter reference):
- Platform: Virtual Cell Platform
- Domain: Single-cell transcriptomics
- Features: 20+ standardized metrics, multimodal data access

**TRANSITION:** "In molecular discovery, Torch-Molecule is addressing a persistent problem in academic software..."

---

### [SLIDE 44] Torch-Molecule
**Time:** ~1 min | **Section:** Open Science

**SAY:**
> Torch-Molecule is a deep learning library for molecular discovery designed with Scikit-learn-like accessibility. It directly addresses the problem of unmaintained academic code by providing production-ready implementations of molecular graph learning methods. The goal is to standardize molecular AI so researchers can build on solid foundations rather than reimplementing basic algorithms.

**CONTEXT** (not spoken -- for presenter reference):
- Library: Torch-Molecule
- Design philosophy: Scikit-learn accessibility
- Problem addressed: Unmaintained academic code in molecular AI

**TRANSITION:** "Moving to materials science, LeMat-GenBench is creating evaluation standards for crystal generation..."

---

### [SLIDE 45] Materials: LeMat-GenBench
**Time:** ~1 min | **Section:** Open Science

**SAY:**
> LeMat-GenBench provides unified evaluation for crystal generative models, standardizing metrics like stability, uniqueness, and novelty. By using machine learning interatomic potentials instead of expensive DFT calculations, they've made materials evaluation orders of magnitude faster. This acceleration is crucial for discovering new materials with specific properties.

**CONTEXT** (not spoken -- for presenter reference):
- Benchmark: LeMat-GenBench
- Domain: Crystal generative models
- Key innovation: ML interatomic potentials vs. DFT for faster evaluation

**TRANSITION:** "Finally, CURE-Bench brings these evaluation principles to clinical reasoning..."

---

### [SLIDE 46] CURE-Bench: Clinical Reasoning
**Time:** ~1 min | **Section:** Open Science

**SAY:**
> CURE-Bench evaluates therapeutic decision-making in AI systems, and their key finding is that agentic models with access to tools significantly outperform pure LLMs on clinical reasoning tasks. They're evaluating alignment with established clinical criteria, which is absolutely critical for any AI system that might influence medical decisions. This work shows that tool use isn't just helpful—it's essential for safe medical AI deployment.

**CONTEXT** (not spoken -- for presenter reference):
- Benchmark: CURE-Bench
- Domain: Clinical therapeutic decision-making
- Key finding: Agentic models with tools outperform pure LLMs

**TRANSITION:** "These open science initiatives are creating the foundation for our next area—the infrastructure and domain-specific tools that make AI deployment practical at scale..."

---

### [SLIDE 47] Optimizing Production Systems
**Time:** ~15s | **Section:** Infrastructure & Domains

**SAY:**
> Now let's shift focus to the critical challenge of making AI systems work efficiently in the real world. Moving from research prototypes to production involves complex optimization problems - balancing energy consumption, deployment constraints, and performance across diverse hardware environments.

**CONTEXT:**
- General thematic content

**TRANSITION:** "Let me break down the key infrastructure challenges we're seeing addressed in this year's tools..."

---

### [SLIDE 48] Theme 7: Infrastructure & Optimization
**Time:** ~15s | **Section:** Infrastructure & Domains

**SAY:**
> Three major themes emerged in infrastructure optimization this year: energy efficiency - because training costs are becoming prohibitive, edge deployment - getting models to run on everything from phones to embedded systems, and distributed training - scaling across multiple machines without losing your sanity.

**CONTEXT:**
- General thematic content covering infrastructure optimization themes

**TRANSITION:** "Starting with energy efficiency, Zeus introduces a fascinating approach to treating power consumption as a first-class metric..."

---

### [SLIDE 49] Zeus: Energy Benchmarking
**Time:** ~1 min | **Section:** Infrastructure & Domains

**SAY:**
> Zeus, from the University of Michigan team, tackles the growing energy crisis in deep learning by making GPU power consumption measurable and optimizable. What's clever here is they've abstracted away all the hardware-specific details for precise profiling, then formulated energy optimization as a multi-armed bandit problem. This means Zeus can automatically find the sweet spot between training speed and energy consumption, which is becoming critical as training costs skyrocket and environmental concerns mount.

**CONTEXT:**
- Paper: "Zeus: Understanding and Optimizing GPU Energy Consumption of DNN Training" (Jae-Won Chung, Yile Gu, Insu Jang, Luoxi Meng, Nikhil Bansal, Mosharaf Chowdhury, 2023) [NSDI 2023]
- 150+ citations on Semantic Scholar
- GitHub: https://github.com/ml-energy/zeus

**TRANSITION:** "While Zeus optimizes energy in data centers, Apple's MLX is revolutionizing on-device efficiency..."

---

### [SLIDE 50] Apple MLX: On-Device Power
**Time:** ~1 min | **Section:** Infrastructure & Domains

**SAY:**
> Apple's MLX framework is making waves by showing that local inference can actually be practical and powerful. Their unified memory architecture cleverly leverages both CPU and GPU together on Apple Silicon, and they've demonstrated running a 1 trillion parameter model on a Mac Studio cluster. What's particularly exciting is how this powers tools like LM Studio, making it dead simple for developers to run large models locally without sending data to the cloud.

**CONTEXT:**
- General thematic content
- Related to PyTorch ecosystem developments
- Key insight: On-device inference becoming viable for large models

**TRANSITION:** "Moving from laptops to even smaller devices, ExecuTorch is tackling the edge deployment challenge..."

---

### [SLIDE 51] ExecuTorch: Edge Deployment
**Time:** ~1 min | **Section:** Infrastructure & Domains

**SAY:**
> ExecuTorch represents PyTorch's serious push into edge computing, creating a native runtime that can deploy to everything from smartwatches to embedded systems. The game-changer here is reducing deployment time from months to weeks through a unified compiler stack that handles all those heterogeneous backends. This matters because edge AI has been notoriously difficult - every device has different constraints and optimization requirements.

**CONTEXT:**
- Related papers: PyTorch 2 (Jason Ansel, Edward Yang, et al., Meta) [ASPLOS 2024]
- Part of broader PyTorch ecosystem developments
- GitHub: https://github.com/pytorch/pytorch

**TRANSITION:** "For applications requiring mathematical optimization on GPUs, CVXPY Layers just made a major leap forward..."

---

### [SLIDE 52] CVXPY Layers 1.0: GPU Optimization
**Time:** ~1 min | **Section:** Infrastructure & Domains

**SAY:**
> CVXPY Layers 1.0 beta just dropped, and it's now fully GPU-native, which is huge for anyone doing optimization within neural networks. Previously, you'd have these costly CPU-GPU data transfers that killed performance, but now you can embed convex optimization layers directly into your neural nets with end-to-end differentiable optimization. This opens up entirely new architectures where you can have principled optimization steps as learnable components.

**CONTEXT:**
- Paper: "CVXPY Layers: GPU-Native Differentiable Convex Optimization" (Parth Nobel, Danny Hsieh, et al.) [NeurIPS 2025 Workshop]
- New 1.0 beta release announced
- GitHub: https://github.com/cvxpy/cvxpy

**TRANSITION:** "Speaking of scaling and optimization, ByteDance's veRL tackles the specific challenges of reinforcement learning at scale..."

---

### [SLIDE 53] veRL: Hybrid RL Library
**Time:** ~1 min | **Section:** Infrastructure & Domains

**SAY:**
> ByteDance's veRL addresses one of the biggest pain points in modern AI - scaling reinforcement learning for post-training and RLHF workflows. Their 'Hybrid Controller' paradigm elegantly handles the complexity of going from single-GPU development to multi-node production, which is exactly what you need when fine-tuning large language models. Given how critical RLHF has become for model alignment, having robust infrastructure like this is essential.

**CONTEXT:**
- Paper: "veRL: Volcano Engine Reinforcement Learning for LLM" (Shengyu Liu, Fangkai Yang, Ziteng Wang, et al., ByteDance/Volcano Engine, 2024) [arXiv:2409.19256]
- 150+ citations on Semantic Scholar
- GitHub: https://github.com/volcengine/verl

**TRANSITION:** "Beyond general infrastructure, we're seeing incredible innovation in specialized domains..."

---

### [SLIDE 54] Theme 8: Specialized Domains
**Time:** ~15s | **Section:** Infrastructure & Domains

**SAY:**
> The diversity in specialized applications this year is remarkable - from mathematical theorem proving where AI agents are learning to configure proof automation, to time series analysis with heated debates about foundation models versus classical methods, to financial AI and speech recognition pushing new boundaries.

**CONTEXT:**
- General thematic content covering specialized domain applications

**TRANSITION:** "Let's start with some fascinating developments in mathematical reasoning and theorem proving..."

---

### [SLIDE 55] Math & Theorem Proving
**Time:** ~1 min | **Section:** Infrastructure & Domains

**SAY:**
> The math and theorem proving space is exploding with tools that are turning formal verification into something resembling a game for RL agents. The Lean Focused Research Organization is driving this ecosystem forward, while Hammerbench specifically trains AI to configure proof automation - essentially learning which mathematical tactics to apply when. Pantograph creates the interface layer that lets AI agents actually interact with Lean provers, making formal mathematics more accessible to machine learning.

**CONTEXT:**
- General thematic content
- Key insight: Formal verification becoming accessible through AI-driven interfaces

**TRANSITION:** "Time series analysis presents a very different set of challenges, with some surprising results about foundation models..."

---

### [SLIDE 56] Time Series: Foundation vs. Baselines
**Time:** ~1 min | **Section:** Infrastructure & Domains

**SAY:**
> Here's where things get interesting and a bit humbling - Chronos pioneered tokenizing continuous time series values for language modeling, but the counterpoint research shows that simple supervised baselines often still win. TOTO and GIFT-Eval provide the rigorous benchmarking we need to settle these debates, and their recommendation is pretty stark: try AutoARIMA or TiDE before claiming you've achieved state-of-the-art. It's a healthy reminder that sometimes the simplest approaches are still the best.

**CONTEXT:**
- General thematic content
- Key insight: Foundation models for time series still competing with classical baselines

**TRANSITION:** "Financial applications require their own specialized considerations, particularly around data privacy..."

---

### [SLIDE 57] Financial AI: Persona Ledger
**Time:** ~1 min | **Section:** Infrastructure & Domains

**SAY:**
> Persona Ledger solves a critical problem in financial AI development - how do you build and test financial agents without access to real transaction data? Their framework generates synthetic financial transaction data with diverse spending personas, letting you benchmark financial agents without any privacy risks. This is exactly what the fintech industry needs to safely develop AI systems that understand financial behavior.

**CONTEXT:**
- General thematic content
- Key insight: Synthetic data generation enabling safe AI development in regulated industries

**TRANSITION:** "Staying in regulated domains, SpecBench tackles the broader challenge of specification alignment..."

---

### [SLIDE 58] SpecBench: Specification Alignment
**Time:** ~1 min | **Section:** Infrastructure & Domains

**SAY:**
> SpecBench addresses something we desperately need better tools for - measuring how well models follow strict constraints while remaining helpful. This balance between utility and safety is critical in regulated industries like medical and legal AI, where you can't just optimize for helpfulness. They're specifically testing the ability to follow complex system prompts with multiple behavioral rules, which is much harder than it sounds.

**CONTEXT:**
- General thematic content
- Key insight: Specification alignment critical for deploying AI in regulated environments

**TRANSITION:** "Finally, NVIDIA's Nemotron ecosystem shows how comprehensive tooling can advance an entire field..."

---

### [SLIDE 59] NVIDIA Nemotron Ecosystem
**Time:** ~1 min | **Section:** Infrastructure & Domains

**SAY:**
> NVIDIA's Nemotron ecosystem demonstrates how comprehensive tooling can accelerate an entire research area. Parakeet handles multi-speaker speech recognition, Sortformer achieves real-time speaker diarization, and NeMo Gym provides RL environments specifically for speech tasks. What's particularly noteworthy is that Artificial Analysis ranked this ecosystem top for openness, showing you can build powerful proprietary tools while still maintaining strong open source principles.

**CONTEXT:**
- General thematic content
- Tools: Parakeet, Sortformer, NeMo Gym
- Key insight: Comprehensive ecosystems accelerating domain-specific research

**TRANSITION:** "These specialized tools bring us to our final theme - the emerging concepts that are reshaping how we think about AI development entirely..."

---

### [SLIDE 60] Exploring Cognitive Frontiers
**Time:** ~15s | **Section:** Emerging Concepts

**SAY:**
> Now let's venture into the most experimental territory of this year's tools landscape. We're moving beyond traditional infrastructure into tools that challenge our fundamental assumptions about intelligence, reasoning, and how we measure AI progress.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "This emerging space spans contributions from major industry players to novel evaluation paradigms..."

---

### [SLIDE 61] Theme 9: Emerging Tools & Concepts
**Time:** ~15s | **Section:** Emerging Concepts

**SAY:**
> Our ninth and final theme captures the bleeding edge - Google and Netflix are pushing specialized ML infrastructure, while the community is developing radically different ways to test AI capabilities through ARC-AGI challenges, code golf competitions, and automated planning systems.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with what the industry giants are contributing to this experimental space..."

---

### [SLIDE 62] Google & Netflix ML Tools
**Time:** ~1 min | **Section:** Emerging Concepts

**SAY:**
> The industry contributions here are fascinatingly specialized. Google's TurboMoE tackles one of the biggest computational bottlenecks in modern AI - they're using kernel fusion to dramatically speed up mixture-of-experts training, which is crucial as models get larger and more modular. Netflix, meanwhile, is solving very different problems - their Q# framework brings distributional reinforcement learning to post-training optimization, while GST-UNet handles spatiotemporal causal inference for their massive streaming infrastructure. These aren't general-purpose tools, but highly targeted solutions to specific scaling challenges.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Focus on specialized ML infrastructure from major tech companies

**TRANSITION:** "But perhaps more intriguing than these industry tools are the academic efforts to rethink planning itself..."

---

### [SLIDE 63] PlanUtils: Automated Planning
**Time:** ~1 min | **Section:** Emerging Concepts

**SAY:**
> PlanUtils, led by Christian Muise and colleagues, represents something quite ambitious - they're building a complete ecosystem around automated planning using PDDL, the Planning Domain Definition Language. What makes this compelling is the Docker-based package manager that lets researchers easily access different planning solvers, and crucially, they provide online solvers so you don't need massive local compute. This bridges the gap between classical symbolic planning - which has decades of solid theory - and modern AI approaches that often ignore this rich foundation.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "PlanUtils: An Ecosystem for Automated Planning Tools" (Christian Muise et al., 2025) [NeurIPS 2025 Workshop (Planning in the Era of Language Models)]
- Key insight: Bridging classical planning with modern AI infrastructure

**TRANSITION:** "This classical-modern bridge is also central to some of the most provocative evaluation frameworks emerging this year..."

---

### [SLIDE 64] ARC-AGI: Testing for General Reasoning, Not Memorization
**Time:** ~1 min | **Section:** Emerging Concepts

**SAY:**
> ARC-AGI is fundamentally challenging the "more data solves everything" paradigm that's dominated the last few years. The key insight is that these tasks actively resist pre-training scaling laws - you can't just throw more parameters or more training data at them. The Code Golf component is particularly elegant: it measures intelligence through compression and abstraction, essentially asking how concisely you can express the solution to novel reasoning problems. This is a direct critique of current benchmarks where models might be succeeding through sophisticated memorization rather than genuine understanding.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Related to Google Code Golf Championship at NeurIPS 2025

**TRANSITION:** "This critique of evaluation methodology gets even more pointed with ConceptARC's focus on construct validity..."

---

### [SLIDE 65] ConceptARC: Construct Validity
**Time:** ~1 min | **Section:** Emerging Concepts

**SAY:**
> ConceptARC tackles what might be the most important methodological question in AI evaluation: are we actually testing what we think we're testing? They argue that most benchmarks lack construct validity - they don't isolate the core concepts like objectness, topology, and spatial reasoning that we claim to measure. Instead of just asking "did the model get the right answer," they're asking "did the model understand the underlying concept, or did it find some spurious correlation?" This pushes us beyond simple accuracy metrics toward much more rigorous assessment of genuine understanding versus sophisticated pattern matching.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Focus on construct validity in AI benchmarking

**TRANSITION:** "These emerging concepts point toward a future where our tools don't just scale existing approaches, but fundamentally rethink how we build and evaluate intelligent systems..."

---

### [SLIDE 66] Strategic Outlook
**Time:** ~15s | **Section:** Closing

**SAY:**
> As we wrap up our survey of tools and open source developments, let's step back and consider the strategic implications of what we've seen. The patterns emerging across these projects point to fundamental shifts in how we'll build and deploy AI systems in the coming years.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "These shifts are crystallizing into four major transformations that define our field's trajectory..."

---

### [SLIDE 67] Conclusion: The Shift to Reliability
**Time:** ~1 min | **Section:** Closing

**SAY:**
> The tools landscape is undergoing four fundamental transformations. We're moving from proof-of-concept demos to production-ready systems, with IBM's Mellea framework pioneering generative computing approaches and OpenHands demonstrating how AI agents can function as practical software developers with over 350 citations in just months. Our evaluation methods are evolving from static benchmarks to dynamic ones like LiveCodeBench and SWE-Bench Live that adapt to prevent gaming. Perhaps most excitingly, we're expanding beyond chat interfaces into physical AI systems, with NVIDIA Cosmos leading world simulation and robotics applications moving from labs to real deployment.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "OpenHands: An Open Platform for AI Software Developers as Generalist Agents" (Xingyao Wang et al., 2024) [arXiv:2407.16741]
- Paper: "Mellea: Generative Computing for Reliable AI Systems" (Nathan Fulton, Hendrik Strobelt, 2025) [NeurIPS 2025 Tutorial]
- Key insight: Field transitioning from experimental tools to production systems with reliability focus

**TRANSITION:** "These transformations set the stage for specific predictions about where we're heading..."

---

### [SLIDE 68] Future Directions: 2025-2026
**Time:** ~1 min | **Section:** Closing

**SAY:**
> Looking ahead to 2025 and 2026, I predict we'll see dynamic benchmarks become the standard as static evaluation proves inadequate for rapidly evolving models. Physical AI will finally transition from research demonstrations to real-world deployments at scale. Agentic IDEs like OpenHands will fundamentally change how we write code, moving beyond auto-complete to full collaborative programming. And as these systems handle more critical infrastructure, verifiable code generation will shift from a nice-to-have feature to an essential security requirement driven by regulatory and enterprise demands.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "OpenHands: An Open Platform for AI Software Developers as Generalist Agents" (Xingyao Wang et al., 2024) [arXiv:2407.16741]
- Key insight: Transition from experimental tools to production requirements with security implications

**TRANSITION:** "These developments represent not just technological progress, but a fundamental evolution in how we conceive of AI as a collaborative partner in building the future."
