# 08 Language Models at NeurIPS 2025

<!--
REFLOW_PASS: 2026-02-07T04:49:10.761624
GENERATED: 2026-02-07T03:57:06.239699
TOPIC: 08_language_models
GENERATOR: enrich_hyperlinks_hybrid.py (Pass 4.5)
-->

---


COHERENCE_SCORE: 9

---

## Slide 1: Executive Summary: NeurIPS 2025 Deep Analysis


- Abstract thought proven to be language-agnostic; reasoning localized to o_proj modules
- RL enhances sampling efficiency but fails to improve fundamental reasoning capacity
- Scaling is now multi-dimensional: Architecture, Capabilities, and Test-Time Inference
- Pre-training innovations yield +17 HumanEval and 30% safety gains via data rewriting
- Context extends to 200K tokens with brain-inspired memory and 128K on single GPUs

<!--
ORIGINAL_NUM: 1
SECTION: Opening
SLIDE_TYPE: content
SOURCE_REFS: Foundations of Reasoning, MATH-AI Workshop, Lock-LLM Workshop
FIGURE_NEED: Infographic showing the 6 major advancement areas
SPEAKER_NOTES: NeurIPS 2025 revealed fundamental new understandings. The most provocative finding is that abstract thought is language-agnostic. We also see a sobering result regarding RL's limitations in reasoning.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 2: Agenda


- Unlocking Reasoning & Thought
- Redefining Post-Training & Alignment
- Architecting for Scale & Memory
- Ensuring Reliability & Safety
- Deploying Agents, Code & Science
- Rethinking Evaluation & Future

<!--
SLIDE_TYPE: agenda
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 3: Unlocking Reasoning & Thought


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Reasoning & Thought
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 4: Understanding Reasoning & Thinking Models


- Discovery of language-agnostic 'interlingua'
- Localization of reasoning to specific modules
- The shift to Test-Time Scaling
- New evaluation protocols for 'thinking' tokens

<!--
ORIGINAL_NUM: 2
SECTION: Reasoning & Thought
SLIDE_TYPE: section
SPEAKER_NOTES: We begin with the most significant theoretical shift: understanding how LLMs actually reason and the emergence of 'thinking' models.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 5: Language-Agnostic Abstract Thought


- LLMs encode a shared 'interlingua' facilitating reasoning beyond linguistic boundaries
- Shared neurons and abstract parameter space enable language-independent logic
- Abstract thought emerges independently of the specific training language
- Stethoscope for Networks (SfN) tool developed to probe these internal behaviors


*Figure from "BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding", not reproduced in this release.*
*Figure 1: Schematic of BERT input formatting for single- and sentence-pair tasks, showing a prepe...*
<!--
ORIGINAL_NUM: 3
SECTION: Reasoning & Thought
SLIDE_TYPE: content
SOURCE_REFS: Foundations of Reasoning in Language Models
FIGURE_NEED: Diagram of the 'interlingua' concept connecting different languages
FIGURE_ADDED: assets/figures/slide_05/figure_01_page3.png
SPEAKER_NOTES: A profound discovery: the model isn't just translating; it's forming a conceptual representation that exists independent of the language used to express it.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 6: Localization of Reasoning: The o_proj Module


- Reasoning capabilities are not distributed evenly but localized to specific modules
- The o_proj module identified as the critical center for reasoning operations
- Targeted interventions on o_proj can specifically modulate reasoning performance
- Enables precise editing of reasoning capabilities without affecting language fluency

<!--
ORIGINAL_NUM: 4
SECTION: Reasoning & Thought
SLIDE_TYPE: content
SOURCE_REFS: Foundations of Reasoning in Language Models
FIGURE_NEED: Transformer architecture highlight showing o_proj location
SPEAKER_NOTES: We can now point to where reasoning happens. It's largely in the o_proj module. This localization opens the door for targeted model surgery.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 7: Ring1T: Trillion-Parameter Thinking


- First open-source trillion-parameter 'thinking' model architecture
- Utilizes 'Ring-linear' attention to extend context windows to 128k
- Achieves Silver-medal level performance at the [International Math Olympiad](https://www.imo-official.org/) (IMO)
- Training pipeline: SFT → Reasoning RL → General RL


*Figure from "Attention Is All You Need", not reproduced in this release.*
*Figure N: Transformer encoder–decoder architecture. Input embeddings augmented with positional en...*
<!--
ORIGINAL_NUM: 6
SECTION: Reasoning & Thought
SLIDE_TYPE: content
SOURCE_REFS: Ring-1T, Scaling Knowledge-Enhanced Large Language Models
FIGURE_NEED: Architecture diagram of Ring-linear attention
FIGURE_ADDED: assets/figures/slide_07/figure_01_page3.png
SPEAKER_NOTES: [Ring1T](https://arxiv.org/abs/2504.10867) represents the frontier of open-source reasoning, matching elite human performance in mathematics through massive scale and specialized training.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 8: Test-Time Scaling: The Weaver Framework


- Scaling now includes a second axis: Test-Time Compute (letting models 'think')
- Weaver framework demonstrates self-improvement via verification and repeated sampling
- Smaller models (8B) match 70B performance by utilizing extended inference time
- Shift from 'System 1' rapid response to 'System 2' deliberative processing

<!--
ORIGINAL_NUM: 5
SECTION: Reasoning & Thought
SLIDE_TYPE: content
SOURCE_REFS: Test-Time Scaling, Lock-LLM Workshop
FIGURE_NEED: Graph showing performance vs. inference time
SPEAKER_NOTES: We are moving from pre-training scaling to test-time scaling. An 8B model thinking for longer can outperform a 70B model answering instantly.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 9: The CRASP Theorem: Hard Limits on Reasoning


- Transformers cannot natively generalize on length for parity/arithmetic
- Requires [Chain-of-Thought](https://arxiv.org/abs/2201.11903) (CoT) growing linearly with input size
- Links Transformer learnability to the CRASP formal language
- Explains why 'thinking tokens' are mathematically necessary for reasoning


*Figure from "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models", not reproduced in this release.*
*Figure 1: Illustration of standard prompting versus chain-of-thought prompting for arithmetic wor...*
<!--
ORIGINAL_NUM: 20
SECTION: Reasoning & Thought
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Understanding Architectural Constraints
FIGURE_NEED: Visual representation of CRASP constraints
FIGURE_ADDED: assets/figures/slide_09/figure_01_page1.png
SPEAKER_NOTES: We now have a mathematical proof for why CoT works. Transformers literally cannot solve certain problems without expanding the context linearly.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 10: Universal Evaluation Protocol for Thinking


- Standard next-token probability metrics fail for reasoning models
- Models generate 'thinking tokens' (e.g., <think>) before final answers
- New protocol: Allow free generation of thought traces, then steer for conclusion
- Evaluates the reasoning process validity, not just the final answer accuracy

<!--
ORIGINAL_NUM: 8
SECTION: Reasoning & Thought
SLIDE_TYPE: content
SOURCE_REFS: Advancing Rigor, The Measure of All Measures
FIGURE_NEED: Flowchart of the Universal Evaluation Protocol
SPEAKER_NOTES: You can't evaluate a thinking model like a standard LLM. We need protocols that account for the hidden chain of thought before the answer.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 11: The Reasoning Gap: Capability vs. True Intelligence


- Reasoning models (e.g., O1) show high capability but fragile 'intelligence'
- Models solve complex Tower of Hanoi but fail simple River Crossing variants
- Performance collapses when tasks shift slightly outside training distribution
- Current 'reasoning' often relies on pattern matching rather than robust world models

<!--
ORIGINAL_NUM: 7
SECTION: Reasoning & Thought
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Beyond Benchmarks: Rethinking Reasoning
FIGURE_NEED: Comparison chart: Hanoi success vs. River Crossing failure
SPEAKER_NOTES: Don't confuse capability with intelligence. These models can solve hard problems they've seen, but fail easy ones they haven't, suggesting a lack of true adaptation.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 12: Redefining Post-Training & Alignment


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Post-Training Paradigms
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 13: RL & Post-Training Paradigms


- RL enhances sampling, not reasoning
- RL as Data Synthesis
- Verifiable Rewards (RLVR)
- New Optimizers (Muon)

<!--
ORIGINAL_NUM: 9
SECTION: Post-Training Paradigms
SLIDE_TYPE: section
SPEAKER_NOTES: Reinforcement Learning is evolving. It's no longer just for alignment; it's becoming a tool for data synthesis and capability amplification.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 14: RL as Data Synthesis


- Paradigm shift: Viewing RL primarily as a data synthesis method
- Reasoning as Latent Policy (RLP) inserts reasoning steps during pre-training
- [OpenThoughts](https://github.com/open-thoughts/open-thoughts): Rigorous SFT on high-quality synthetic data outperforms RL
- Key is rewarding information gain during the generation process

<!--
ORIGINAL_NUM: 11
SECTION: Post-Training Paradigms
SLIDE_TYPE: content
SOURCE_REFS: The Art of Artificial Reasoning, OpenThoughts
FIGURE_NEED: Process diagram: RL generating synthetic training data
SPEAKER_NOTES: Yejin Choi argues RL is effectively a way to generate better training data. If you curate that data well enough, SFT can beat RL.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 15: Privileged On-Policy Exploration (POPE)


- Uses human solutions as 'guidance prefixes' during training
- Steers models toward correct reasoning paths on hard problems
- Prevents 'entropy collapse' often seen in standard RL exploration
- Enables extrapolation to problems harder than the model can solve unaided

<!--
ORIGINAL_NUM: 13
SECTION: Post-Training Paradigms
SLIDE_TYPE: content
SOURCE_REFS: Exploration, Extrapolation, and Expansion
FIGURE_NEED: Diagram showing guidance prefixes steering the model
SPEAKER_NOTES: POPE acts like training wheels. We show the model the path during training so it learns to find it alone during inference.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 16: Algorithmic Refinements: Chi-PO and QRPO


- Chi-PO: Theoretically superior to DPO for coverage (Chi-squared divergence)
- QRPO: Uses quantile rewards to regress to KL-regularized objectives
- QRPO consistently tops [AlpacaEval](https://github.com/tatsu-lab/alpaca_eval) 2 and LeetCode benchmarks
- Addresses limitations in DPO's handling of probability distributions

<!--
ORIGINAL_NUM: 15
SECTION: Post-Training Paradigms
SLIDE_TYPE: content
SOURCE_REFS: Reality Check, Quantile Reward Policy Optimization
FIGURE_NEED: Performance bar chart: QRPO vs. DPO vs. SimPO
SPEAKER_NOTES: We are refining the mathematics of alignment. QRPO and Chi-PO fix theoretical flaws in DPO, leading to better coverage and higher benchmark scores.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 17: RL with Verifiable Rewards (RLVR)


- Shift from human preference (RLHF) to verifiable outcomes (RLVR)
- Essential for math and code where ground truth exists
- Enables emergence of complex behaviors SFT cannot capture
- DPO remains efficient, but RLVR is necessary for reasoning tasks


*Figure from "Direct Preference Optimization: Your Language Model is Secretly a Reward Model (DPO)", not reproduced in this release.*
*Figure 1: Conceptual comparison of RLHF and DPO for preference-based language-model alignment. RL...*
<!--
ORIGINAL_NUM: 12
SECTION: Post-Training Paradigms
SLIDE_TYPE: content
SOURCE_REFS: From Specification Alignment to Efficient Reasoning, Building Olmo 3 Think
FIGURE_NEED: Comparison: RLHF (subjective) vs. RLVR (objective)
FIGURE_ADDED: assets/figures/slide_18/figure_01_page2.png
SPEAKER_NOTES: For reasoning, we don't care if a human likes the answer; we care if it executes. RLVR uses code execution and math proofs as the reward signal.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 18: Negative Finding: RL and Reasoning Capacity


- RL enhances sampling efficiency but NOT fundamental reasoning capacity
- Models get better at selecting correct answers, not generating novel reasoning
- Improvement comes from navigating existing latent space, not expanding it
- Implication: RL is not the path to 'smarter' models, just more reliable ones


*Figure from "Direct Preference Optimization: Your Language Model is Secretly a Reward Model (DPO)", not reproduced in this release.*
*Figure N: Performance comparison of preference-optimization and fine-tuning methods on (left) IMD...*
<!--
ORIGINAL_NUM: 10
SECTION: Post-Training Paradigms
SLIDE_TYPE: content
SOURCE_REFS: MATH-AI Workshop, Does Reinforcement Learning Really Incentivize Reasoning
FIGURE_NEED: Chart showing sampling efficiency vs. reasoning score
FIGURE_ADDED: assets/figures/slide_18/figure_03_page7.png
SPEAKER_NOTES: A critical negative result: RL doesn't make the model smarter; it just makes it better at finding the smart answers it already knew how to generate.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 19: Alignment & RLHF


- DPO Efficiency Revolution
- System-Level Alignment
- Robust Reward Optimization
- Personality Homogenization

<!--
ORIGINAL_NUM: 41
SECTION: Post-Training Paradigms
SLIDE_TYPE: section
SPEAKER_NOTES: Alignment is becoming more efficient and robust. We can do more with less data, but we risk creating a homogenized 'hivemind'.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 20: DPO: The Data Efficiency Revolution


- Achieves 3-8% gains using just 10% of [Ultrafeedback](https://github.com/OpenBMB/UltraFeedback) data
- Reveals high redundancy in presumed high-quality datasets
- Iterative [DPO](https://arxiv.org/abs/2305.18290) yields gains with 25% online data
- Proves 'Less is More' for preference alignment

<!--
ORIGINAL_NUM: 42
SECTION: Post-Training Paradigms
SLIDE_TYPE: content
SOURCE_REFS: Less is More: Improving LLM Alignment
FIGURE_NEED: Chart: Performance vs. Data %
SPEAKER_NOTES: We've been using too much data. DPO shows we can get better results with just 10% of the dataset if we select the right examples.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 21: SysDPO: System-Level Alignment


- Extends DPO to joint system-level alignment (Compound AI)
- Tailored for multi-component systems, not just single models
- Variants: SysDPO-Direct and SysDPO-Sampling
- Aligns the entire pipeline, not just the generation engine

<!--
ORIGINAL_NUM: 43
SECTION: Post-Training Paradigms
SLIDE_TYPE: content
SOURCE_REFS: Aligning Compound AI Systems
FIGURE_NEED: Diagram of a compound AI system alignment
SPEAKER_NOTES: AI isn't just a model anymore; it's a system. SysDPO aligns the whole machine, ensuring all parts work together for the user's preference.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 22: POWER: Robust Reward Optimization


- Combines weighted entropy with robust reward maximization
- Outperforms DPO by 13.0 points on [AlpacaEval 2](https://github.com/tatsu-lab/alpaca_eval)
- Uses dynamic labels to handle noisy preference data
- Delivers consistent gains on Arena-Hard benchmarks

<!--
ORIGINAL_NUM: 44
SECTION: Post-Training Paradigms
SLIDE_TYPE: content
SOURCE_REFS: Sail into the Headwind
FIGURE_NEED: Performance comparison: POWER vs. DPO
SPEAKER_NOTES: POWER makes alignment robust. By handling noisy data better, it delivers massive gains on the toughest benchmarks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 23: Architecting for Scale & Memory


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Architecture & Scale
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 24: Scaling & Architecture


- Multi-dimensional scaling laws
- Diffusion for Language (LLaDA)
- Memory Mosaics
- Transformer Constraints

<!--
ORIGINAL_NUM: 16
SECTION: Architecture & Scale
SLIDE_TYPE: section
SPEAKER_NOTES: Scaling is no longer just about parameter count. It's about architecture, capabilities, and inference time.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 25: Muon: Breaking the Optimization Barrier


- Matrix-aware optimizer that ignores weight matrix structure (unlike AdamW)
- Achieves 2x FLOPs efficiency in large-scale training
- Used in training trillion-parameter MOEs (Moonshot AI, Ring-1T)
- Represents the first major challenger to AdamW for large-scale runs

<!--
ORIGINAL_NUM: 14
SECTION: Architecture & Scale
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Efficient Distributed Orthonormal Optimizers
FIGURE_NEED: Efficiency curve: Muon vs. AdamW
SPEAKER_NOTES: AdamW has been king for years. Muon is the first optimizer to seriously challenge it, offering double the efficiency at the trillion-parameter scale.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 26: Multi-Dimensional Scaling


- Architecture: Shift from Dense to Sparse (MoE) and Linear Attention
- Capabilities: Standard → Long Context & Multimodal integration
- Inference: Direct Answer → Test-Time Scaling (Reasoning/RL)
- Efficiency: Focus on 'tokens per watt' rather than just accuracy

<!--
ORIGINAL_NUM: 17
SECTION: Architecture & Scale
SLIDE_TYPE: content
SOURCE_REFS: Lock-LLM Workshop
FIGURE_NEED: 3D axis plot showing the three dimensions of scaling
SPEAKER_NOTES: We are scaling in three directions now. It's not just bigger models; it's sparser architectures, longer contexts, and deeper thinking time.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 27: LLaDA: Diffusion for Language


- Applies masked diffusion processes to text generation
- Improves scalability over autoregressive baselines
- Allows for non-sequential generation and refinement
- Potential to break the serial bottleneck of current LLMs

<!--
ORIGINAL_NUM: 18
SECTION: Architecture & Scale
SLIDE_TYPE: content
SOURCE_REFS: Large Language Diffusion Models
FIGURE_NEED: Conceptual diagram of diffusion process applied to text
SPEAKER_NOTES: Diffusion took over image generation. LLaDA brings that same parallel, iterative refinement process to text, challenging the autoregressive status quo.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 28: Genesys: Evolutionary Architecture Discovery


- Multi-agent system for discovering new LLM architectures
- Uses genetic programming backbone to evolve model structures
- Automates the search for efficient, high-performance topologies
- Moves architecture design from human intuition to automated evolution

<!--
ORIGINAL_NUM: 21
SECTION: Architecture & Scale
SLIDE_TYPE: content
SOURCE_REFS: Language Modeling by Language Models
FIGURE_NEED: Flowchart of the Genesys evolutionary loop
SPEAKER_NOTES: Why design architectures by hand? Genesys uses AI to evolve better AI architectures, automating the research process itself.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 29: Nested Learning & In-Context Emergence


- Explains in-context learning as compression of context flow
- Introduces 'Hope': Self-modifying recurrent architecture
- Continuum Memory System (CMS) updates modules at different rates
- Bridges gap between LLM forgetting and human continual learning

<!--
ORIGINAL_NUM: 27
SECTION: Architecture & Scale
SLIDE_TYPE: content
SOURCE_REFS: [Nested Learning](https://openreview.net/forum?id=nbMeRvNb7A): The Illusion of Deep Learning Architectures
FIGURE_NEED: Diagram of the 'Hope' architecture and CMS
SPEAKER_NOTES: Nested Learning offers a new theoretical framework. It explains how in-context learning emerges and proposes architectures that learn like humans do.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 30: Long Context & Memory


- PaceLLM & Titans
- RAG Acceleration
- Agentic Memory
- The 'Brain Rot' Risk

<!--
ORIGINAL_NUM: 28
SECTION: Architecture & Scale
SLIDE_TYPE: section
SPEAKER_NOTES: Memory is the new frontier. We are extending context to 200K+ and building brain-inspired memory systems.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 31: Titans: Neural Long-Term Memory


- Introduces neural memory module for long-term storage
- Attention acts as short-term memory; Neural module as long-term
- Learns to memorize historical context at test time
- Scales effectively to handle massive context windows

<!--
ORIGINAL_NUM: 30
SECTION: Architecture & Scale
SLIDE_TYPE: content
SOURCE_REFS: [Titans](https://arxiv.org/abs/2501.00663): Learning to Memorize at Test Time
FIGURE_NEED: Architecture diagram: Attention + Neural Memory
SPEAKER_NOTES: Titans splits memory into short-term (attention) and long-term (neural). This hybrid approach allows for scalable, persistent context.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 32: PaceLLM: Brain-Inspired Context


- Mimics prefrontal cortex with Persistent Activity (PA) mechanism
- Cortical Expert (CE) clustering for task-adaptive specialization
- Extends measurable context to 200K tokens
- Achieves +17.5% on ∞-Bench tasks

<!--
ORIGINAL_NUM: 29
SECTION: Architecture & Scale
SLIDE_TYPE: content
SOURCE_REFS: [PaceLLM](https://arxiv.org/abs/2412.15890)
FIGURE_NEED: Brain analogy diagram: Prefrontal cortex vs. PaceLLM
SPEAKER_NOTES: PaceLLM looks to the brain for answers. By mimicking cortical memory mechanisms, it achieves massive gains in long-context understanding.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 33: Memory Mosaics at Scale


- Novel architecture outperforming Transformers on in-context learning
- Achieves >10% gain at 10B parameter scale with less training data
- Utilizes a 'mosaic' of memory modules rather than monolithic attention
- Demonstrates that the Transformer is not the end-state architecture

<!--
ORIGINAL_NUM: 19
SECTION: Architecture & Scale
SLIDE_TYPE: content
SOURCE_REFS: Memory Mosaics at Scale
FIGURE_NEED: Performance graph: Memory Mosaics vs. Transformer
SPEAKER_NOTES: Transformers aren't invincible. Memory Mosaics shows we can beat them on their home turf—in-context learning—with less data.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 34: RetrievalAttention: Efficient Long Context


- Handles 128K tokens on a single NVIDIA RTX4090 (24GB)
- Accesses only 1-3% of data while maintaining accuracy
- Decoding speed of 0.107 seconds per token
- Democratizes long-context processing for consumer hardware

<!--
ORIGINAL_NUM: 32
SECTION: Architecture & Scale
SLIDE_TYPE: content
SOURCE_REFS: [RetrievalAttention](https://github.com/microsoft/RetrievalAttention)
FIGURE_NEED: Hardware spec highlight: 128K on 24GB VRAM
SPEAKER_NOTES: You don't need a data center for long context. RetrievalAttention puts 128k tokens on a single consumer GPU.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 35: REFRAG: 30x RAG Acceleration


- Compresses, senses, and expands context for RAG
- Exploits attention sparsity to speed up decoding
- 30.85× time-to-first-token acceleration
- Extends context size by 16× without perplexity loss

<!--
ORIGINAL_NUM: 31
SECTION: Architecture & Scale
SLIDE_TYPE: content
SOURCE_REFS: [REFRAG](https://arxiv.org/abs/2412.16832): Rethinking RAG based Decoding
FIGURE_NEED: Speedup comparison chart
SPEAKER_NOTES: RAG is slow. REFRAG fixes that. A 30x speedup means we can retrieve and process vastly more information in real-time.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 36: Ensuring Reliability & Safety


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Reliability & Safety
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 37: Pre-Training Innovations


- Safety-Centric Pre-training
- Data Selection & Rewriting
- Continual Pre-training
- Nested Learning

<!--
ORIGINAL_NUM: 22
SECTION: Reliability & Safety
SLIDE_TYPE: section
SPEAKER_NOTES: Pre-training is getting smarter, not just bigger. We are rewriting data, filtering for safety, and selecting for diversity.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 38: Multilingual Data Selection Efficiency


- Model-based filtering identifies diverse, knowledge-rich samples
- Matches [MMLU](https://github.com/hendrycks/test) baseline scores using only 15% of training tokens
- Reduces data requirements by 85% via strategic selection
- Proves data quality dominates data quantity

<!--
ORIGINAL_NUM: 24
SECTION: Reliability & Safety
SLIDE_TYPE: content
SOURCE_REFS: Enhancing Multilingual LLM Pretraining
FIGURE_NEED: Pie chart showing 15% data vs. 100% performance
SPEAKER_NOTES: We can throw away 85% of the data if we keep the right 15%. Strategic selection allows us to match baselines with a fraction of the compute.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 39: Safety-Centric Pre-Training


- Integrates safety filtering, rephrasing, and native refusal into pre-training
- Reduces attack success rates from 38.8% to 8.4%
- No performance degradation on general tasks
- Builds safety in from the start, rather than patching it later

<!--
ORIGINAL_NUM: 23
SECTION: Reliability & Safety
SLIDE_TYPE: content
SOURCE_REFS: Safety Pretraining
FIGURE_NEED: Bar chart comparing attack success rates
SPEAKER_NOTES: Don't wait for RLHF to fix safety. By baking it into pre-training, we drop attack success rates by 30 points without hurting performance.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 40: Continual Pre-Training Strategies


- Replay and gradient alignment enable stable learning at 100B scale
- Prevents catastrophic forgetting during language expansion
- Replaying old examples is more compute-efficient than increasing model size
- Enables 'Life-long Learning' without performance degradation

<!--
ORIGINAL_NUM: 26
SECTION: Reliability & Safety
SLIDE_TYPE: content
SOURCE_REFS: Revisiting Replay and Gradient Alignment
FIGURE_NEED: Learning curve showing stability with replay
SPEAKER_NOTES: To keep learning without forgetting, you have to replay the past. It's a better use of compute than just making the model bigger.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 41: Hallucination & Grounding


- FACT & SPACE Frameworks
- Multi-Model Consensus
- Vision-Language Verification
- Unlearning Vulnerabilities

<!--
ORIGINAL_NUM: 35
SECTION: Reliability & Safety
SLIDE_TYPE: section
SPEAKER_NOTES: Hallucination remains a challenge, but we have new tools: code-text training, subspace editing, and multi-model consensus.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 42: FACT: Code-Text Alternating Training


- Embeds code and natural language in shared semantic space
- Transfers logical consistency of code to NLP tasks
- Reduces inconsistent hallucinations by 2.7%–8.0%
- Improves overall performance by 2.5%–6.1%

<!--
ORIGINAL_NUM: 36
SECTION: Reliability & Safety
SLIDE_TYPE: content
SOURCE_REFS: FACT: Mitigating Inconsistent Hallucinations
FIGURE_NEED: Diagram of the alternating training process
SPEAKER_NOTES: Code is logical. Text is messy. By training on both together, FACT forces the model to apply code-like logic to natural language, reducing hallucinations.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 43: Multi-Model Consensus Detection


- Combines responses from multiple LLMs with different architectures
- Substantially improves hallucination detection and mitigation
- Leverages diversity of training data and schemes
- Often reduces inference costs while boosting reliability

<!--
ORIGINAL_NUM: 38
SECTION: Reliability & Safety
SLIDE_TYPE: content
SOURCE_REFS: Teaming LLMs to Detect and Mitigate Hallucinations
FIGURE_NEED: Diagram of the consensus voting mechanism
SPEAKER_NOTES: Two heads are better than one. By teaming up different models, we can detect hallucinations that a single model would miss.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 44: REVERSE: Vision-Language Verification


- Integrates hallucination-aware training with on-the-fly verification
- Enables VLMs to detect and revise hallucinations during generation
- Outperforms existing methods by 12% on [CHAIR](https://github.com/LisaAnne/Hallucination)-MSCOCO
- Achieves +34% improvement on HaloQuest benchmark

<!--
ORIGINAL_NUM: 39
SECTION: Reliability & Safety
SLIDE_TYPE: content
SOURCE_REFS: Generate, but Verify
FIGURE_NEED: Example of self-correction in image description
SPEAKER_NOTES: Trust but verify. REVERSE lets vision models check their own work, catching hallucinations before they are finalized.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 45: SPACE: Unified Subspace Editing


- Factuality and faithfulness hallucinations share neural subspaces
- Unified framework edits these shared activation subspaces
- Jointly enhances factuality and faithfulness
- Offers a surgical approach to hallucination mitigation

<!--
ORIGINAL_NUM: 37
SECTION: Reliability & Safety
SLIDE_TYPE: content
SOURCE_REFS: One [SPACE](https://arxiv.org/abs/2412.18290) to Rule Them All
FIGURE_NEED: Visualization of activation subspaces
SPEAKER_NOTES: Hallucinations live in specific neural subspaces. SPACE identifies and edits these areas, fixing both factuality and faithfulness simultaneously.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 46: Unlearning Vulnerabilities: Deadlock Attacks


- Current 'unlearning' methods (removing hazardous knowledge) are fragile
- Susceptible to 'Deadlock Attacks' forcing endless generation loops
- Adversarial tokens can trigger denial of service in unlearned models
- Highlights the difficulty of reliably removing knowledge from LLMs

<!--
ORIGINAL_NUM: 40
SECTION: Reliability & Safety
SLIDE_TYPE: content
SOURCE_REFS: Unlearning Under Mismatch
FIGURE_NEED: Diagram of a deadlock attack loop
SPEAKER_NOTES: Trying to make a model 'forget' is dangerous. It can leave scars that attackers exploit to freeze the model entirely.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 47: Safe RLHF-V: Multimodal Safety


- First open-source dataset with dual preference annotations (Helpful/Safe)
- Beaver-Guard-V: Multi-level guardrail system
- Enhances model safety by 34.2% and helpfulness by 34.3%
- Simultaneously improves safety and utility in vision-language models

<!--
ORIGINAL_NUM: 45
SECTION: Reliability & Safety
SLIDE_TYPE: content
SOURCE_REFS: Safe RLHF-V
FIGURE_NEED: Scatter plot showing Safety vs. Helpfulness gains
SPEAKER_NOTES: Usually, safety hurts helpfulness. Safe RLHF-V breaks that trade-off, improving both by over 30% in multimodal models.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 48: Model Collapse: The 'Brain Rot' Hypothesis


- Continual training on 'junk' web text causes cognitive decline
- Manifests as 'thought skipping' and factual errors
- Damage to reasoning and long-context is difficult to reverse
- Highlights critical need for data quality over engagement metrics

<!--
ORIGINAL_NUM: 34
SECTION: Reliability & Safety
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: LLM Can Get 'Brain Rot'!
FIGURE_NEED: Graph showing performance decline over time with junk data
SPEAKER_NOTES: Junk food is bad for your body; junk data is bad for your model. 'Brain Rot' is a real, measurable decline in cognitive function from low-quality training.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 49: Personality Homogenization & Hivemind


- Instruction tuning reduces personality variance by 85%
- Models converge to 'socially desirable' profiles (High Agreeableness)
- Creates an 'Artificial Hivemind' with reduced diversity of thought
- Risk of losing creative or divergent problem-solving capabilities

<!--
ORIGINAL_NUM: 46
SECTION: Reliability & Safety
SLIDE_TYPE: content
SOURCE_REFS: A Critique of World Models, Artificial Hivemind
FIGURE_NEED: Personality trait radar chart: Pre vs. Post tuning
SPEAKER_NOTES: We are training models to be boring. Instruction tuning collapses personality variance, creating a safe but homogenized 'hivemind'.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 50: Deploying Agents, Code & Science


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Agents & Applications
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 51: SwallowCode: Optimizing Pre-Training via Data Rewriting


- Refines Python snippets via syntax validation and style filtering
- Two-stage LLM rewriting process to improve code quality
- Boosts [HumanEval](https://github.com/openai/human-eval) pass@1 by +17.0 and [GSM8K](https://github.com/openai/grade-school-math) by +12.4
- Demonstrates the power of 'Transform-and-Retain' pipelines

<!--
ORIGINAL_NUM: 25
SECTION: Agents & Applications
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Rewriting Pre-Training Data Boosts LLM Performance
FIGURE_NEED: Before/After code snippet example
SPEAKER_NOTES: Don't just train on raw code. Rewrite it first. SwallowCode shows massive gains by cleaning and improving the training data before the model sees it.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 52: Code Generation & Agents


- The Agentic Era
- CodeARC & Inductive Synthesis
- Repository-Level Understanding
- Synthetic Data for Code

<!--
ORIGINAL_NUM: 47
SECTION: Agents & Applications
SLIDE_TYPE: section
SPEAKER_NOTES: Code generation is moving from writing functions to building software. Agents, repository understanding, and inductive synthesis are the new standard.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 53: The Agentic Era of Code


- Shift from function completion to end-to-end tasks
- Key domains: Competitive programming, Github issues, Cyber-security
- Essential skill: Reasoning about program execution (not just syntax)
- Models must act as developers, not just autocomplete tools

<!--
ORIGINAL_NUM: 48
SECTION: Agents & Applications
SLIDE_TYPE: content
SOURCE_REFS: Deep Learning for Code in the Agentic Era
FIGURE_NEED: Timeline: Autocomplete → Function → Agent
SPEAKER_NOTES: The era of autocomplete is over. The era of the AI developer is here. Models are now solving end-to-end engineering tasks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 54: Repository-Level Understanding


- Benchmarks: [SWE-bench](https://github.com/princeton-nlp/SWE-bench), [LiveCodeBench](https://livecodebench.github.io/), Spider 2.0
- Models now reason across entire codebases, not just files
- Requires understanding dependencies, architecture, and context
- Progress from local syntax to global system logic

<!--
ORIGINAL_NUM: 50
SECTION: Agents & Applications
SLIDE_TYPE: content
SOURCE_REFS: Deep Learning for Code in the Agentic Era
FIGURE_NEED: Graphic: Single file vs. Repository graph
SPEAKER_NOTES: Real coding happens in repositories, not snippets. Models are now evaluated on their ability to navigate and understand massive, interconnected codebases.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 55: CodeARC: Inductive Program Synthesis


- Agents interact with hidden target functions to synthesize solutions
- Iterative refinement via query and hypothesis testing
- o3-mini achieves 52.7% success rate (top performer)
- Fine-tuning on synthesis traces yields 31% relative gain

<!--
ORIGINAL_NUM: 49
SECTION: Agents & Applications
SLIDE_TYPE: content
SOURCE_REFS: [CodeARC](https://arxiv.org/abs/2503.23145)
FIGURE_NEED: Process flow: Query → Hypothesize → Refine
SPEAKER_NOTES: CodeARC tests true understanding. The model has to figure out what a hidden function does by poking it, then write the code. o3-mini leads the pack.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 56: Synthetic Data for Code


- Pipeline produces 800k instruction-reasoning-code-test quadruplets
- Reasoning-aware data substitutes for model scaling
- Fine-tuning yields consistent improvements on coding benchmarks
- Solves the data scarcity problem in high-quality code training

<!--
ORIGINAL_NUM: 52
SECTION: Agents & Applications
SLIDE_TYPE: content
SOURCE_REFS: Increasing LLM Coding Capabilities
FIGURE_NEED: Diagram of the quadruplet generation pipeline
SPEAKER_NOTES: We can manufacture coding genius. By generating reasoning-rich synthetic data, we can boost coding performance without needing more human code.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 57: LLM-as-a-Critique for Efficiency


- LLMs possess inherent knowledge of code efficiency
- Critique-based decoding optimizes for execution time and memory
- Achieves 70.6% reduction in average execution time
- 13.6% decrease in maximum memory usage

<!--
ORIGINAL_NUM: 51
SECTION: Agents & Applications
SLIDE_TYPE: content
SOURCE_REFS: LLM-as-a-Critique
FIGURE_NEED: Bar chart: Execution time reduction
SPEAKER_NOTES: Models know how to write fast code, they just need to be asked. Using LLMs to critique their own code leads to massive efficiency gains.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 58: A-Mem: Agentic Memory Evolution


- Creates interconnected knowledge networks via dynamic indexing
- Generates comprehensive notes with structured attributes
- Enables memory evolution: new inputs update historical records
- Designed specifically for autonomous agent persistence

<!--
ORIGINAL_NUM: 33
SECTION: Agents & Applications
SLIDE_TYPE: content
SOURCE_REFS: [A-Mem](https://github.com/agentic-memory/a-mem): Agentic Memory for LLM Agents
FIGURE_NEED: Diagram of memory evolution/updating process
SPEAKER_NOTES: Agents need to remember and learn. A-Mem allows memories to evolve, linking new information to old knowledge dynamically.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 59: Science & Specialized Agents


- Math Olympiads
- Biomedical Agents
- Material Science
- Physics Supernova

<!--
ORIGINAL_NUM: 53
SECTION: Agents & Applications
SLIDE_TYPE: section
SPEAKER_NOTES: AI is entering the lab. From math olympiads to material synthesis, specialized agents are matching or beating human experts.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 60: Mathematical Mastery: IMO Performance


- Frontier models (Ring1T, [Gemini](https://deepmind.google/technologies/gemini/), DeepSeek) reach Silver/Gold medal level
- Success at International Mathematical Olympiad (IMO)
- Demonstrates capacity for novel, multi-step mathematical reasoning
- Marks transition from calculation to true mathematical proof


*Figure from "Scaling Laws for Neural Language Models", not reproduced in this release.*
*Figure N: Sensitivity of Transformer performance to architectural ratios. Left: effect of feed-fo...*
<!--
ORIGINAL_NUM: 54
SECTION: Agents & Applications
SLIDE_TYPE: content
SOURCE_REFS: Ring-1T, Math-AI Workshop
FIGURE_NEED: Medal count/Performance chart at IMO
FIGURE_ADDED: assets/figures/slide_60/figure_01_page8.png
SPEAKER_NOTES: AI can now win math olympiads. This isn't just calculation; it's creative mathematical proof at a gold-medal level.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 61: Material Science & Physics Agents


- Off-the-shelf LLMs predict inorganic material synthesis conditions
- Physics Supernova agent matches elite IPhO 2025 gold medalists
- Generates stable crystals never seen in training data
- Accelerates discovery by mapping parameter spaces via policy sampling

<!--
ORIGINAL_NUM: 56
SECTION: Agents & Applications
SLIDE_TYPE: content
SOURCE_REFS: Language Models Enable Data-Augmented..., Physics Supernova
FIGURE_NEED: Crystal structure visualization
SPEAKER_NOTES: AI is inventing new materials. Agents are predicting synthesis conditions and solving physics problems at an elite human level.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 62: Biomedical Agents: MedGEMMA


- [MedGEMMA](https://huggingface.co/google/medgemma-7b) achieves 91%+ accuracy on medical benchmarks
- Effectively saturates current standard evaluations
- Focus shifting to Cell-to-Sentence (C2S) simulation models
- Enables end-to-end simulation of cellular biology

<!--
ORIGINAL_NUM: 55
SECTION: Agents & Applications
SLIDE_TYPE: content
SOURCE_REFS: Biomedical AI Agents
FIGURE_NEED: Accuracy chart showing 91% saturation
SPEAKER_NOTES: Medical benchmarks are beaten. MedGEMMA is so good we need harder tests. The future is simulating biology itself.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 63: Rethinking Evaluation & Future


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Future Outlook
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 64: Evaluation & Behavior


- Benchmark Saturation
- Metric Validity Crisis

<!--
ORIGINAL_NUM: 57
SECTION: Future Outlook
SLIDE_TYPE: section
SPEAKER_NOTES: Our measuring sticks are broken. Benchmarks are saturated, and old metrics like perplexity don't work for reasoning models.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 65: The Evaluation Crisis


- 14 frontier models have surpassed 90% on standard benchmarks
- Differentiation between top models is becoming impossible
- Perplexity is 'ill-defined' for post-training (RL optimizes behavior, not entropy)
- Urgent need for new, dynamic, and reasoning-focused evaluations

<!--
ORIGINAL_NUM: 58
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: The Measure of All Measures, State of Evals
FIGURE_NEED: Graph showing benchmark saturation at 90%
SPEAKER_NOTES: When everyone gets an A, the test is useless. We've saturated the benchmarks, and perplexity is dead. We need new ways to measure intelligence.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 66: Summary of Key Metrics


- Safety: +30% attack reduction (Safety Pre-training)
- Context: 200K tokens (PaceLLM), 128K on 24GB GPU (RetrievalAttention)
- Code: +17 HumanEval (SwallowCode), 52.7% Synthesis (CodeARC)
- Efficiency: 30x RAG speedup (REFRAG), 85% data reduction (Multilingual)
- Alignment: 3-8% gain with 10% data (DPO)

<!--
ORIGINAL_NUM: 59
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Multiple Sources
FIGURE_NEED: Table summarizing these key stats
SPEAKER_NOTES: Here are the numbers that matter. Massive gains in safety, context, code, and efficiency—all driven by smarter techniques, not just bigger models.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 67: Future Directions & Takeaways


- Reasoning is the new scaling frontier (Test-Time Compute)
- Data quality and selection > Brute force scaling
- Architecture is diversifying (MoE, Linear, Diffusion)
- Safety and Alignment must be integrated, not bolted on
- The 'Agentic Era' demands robust, long-horizon planning capabilities

<!--
ORIGINAL_NUM: 60
SECTION: Future Outlook
SLIDE_TYPE: content
SOURCE_REFS: Executive Summary, Key Takeaways
FIGURE_NEED: Roadmap graphic pointing to 'Reasoning' and 'Agents'
SPEAKER_NOTES: The future is reasoning agents. We are moving from models that talk to models that think and act. The path forward is smarter data, better architectures, and test-time compute.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

<!-- SANITY_CHECK: 2026-02-07T05:28:47.602212 -->
<!-- QUALITY: needs_fixes -->
<!-- ISSUES_FIXED: 11 -->
<!-- SLIDES_REMOVED: 0 -->

<!-- Hyperlinks enriched (hybrid): 2026-02-07T05:36:26.469764 -->
<!-- Dictionary links: 3, Agent links: 21, Total: 24 -->

<!-- Images added: 2026-02-07T08:18:00.785158 -->
