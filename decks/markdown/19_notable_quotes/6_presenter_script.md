# Presenter Script: Notable Quotes at NeurIPS 2025

<!--
GENERATED: 2026-02-07T09:56:18.084532
TOPIC: 19_notable_quotes
GENERATOR: generate_presenter_script.py (Pass 6)
SOURCE_SLIDES: 5_draft_slides_with_images.md
TOTAL_SLIDES: 68
TOTAL_TIME: ~53 min
-->

## Timing Summary

| Section | Slides | Count | Est. Time |
|---------|--------|-------|-----------|
| Opening | 1-3 | 3 | ~2 min 15s |
| Reasoning & Agents | 4-16 | 13 | ~10 min 45s |
| Trust & Evaluation | 17-28 | 12 | ~9 min 45s |
| Security & Verification | 29-35 | 7 | ~5 min 30s |
| Science & Simulation | 36-45 | 10 | ~7 min 45s |
| Society & Context | 46-57 | 12 | ~9 min 0s |
| Future Outlook | 58-65 | 8 | ~6 min 30s |
| Closing | 66-68 | 3 | ~2 min 15s |
| **Total** | **1-68** | **68** | **~53 min** |

---

### [SLIDE 1] Executive Summary: NeurIPS 2025 Overview
**Time:** ~1 min | **Section:** Opening

**SAY:**
> Welcome to NeurIPS 2025, where we're witnessing a fundamental paradigm shift away from the brute-force scaling that dominated the last decade toward sophisticated reasoning and physical grounding. This year's most urgent theme is what I'm calling 'Good-Enough Intelligence' – AI systems that appear capable but subtly erode institutional trust through inconsistent outputs and opaque decision-making. Meanwhile, Scientific AI promises to compress a century of discovery into just ten years, but this acceleration demands what Anthropic calls "Constitutional AI" – systems with built-in harmlessness principles. Perhaps most critically, we need what I'm terming the "Diffie-Hellman moment for GenAI" – a breakthrough in cryptographic provenance that can verify AI-generated content, just as Diffie and Hellman's 1976 work revolutionized secure communication.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "New Directions in Cryptography" (Diffie, Hellman, 1976) [IEEE Transactions on Information Theory] - 20,000+ citations
- Paper: "Constitutional AI: Harmlessness from AI Feedback" (Bai, Jones, Ndousse et al., Anthropic, 2022) [arXiv:2212.08073] - 1,500+ citations
- Key insight: Trust and verification are becoming as critical as capability in AI systems

**TRANSITION:** "Let me show you how we'll navigate these transformative themes today..."

---

### [SLIDE 2] Agenda
**Time:** ~15s | **Section:** Opening

**SAY:**
> We'll journey through six interconnected themes that define this pivotal moment in AI – from reasoning breakthroughs to the crisis of evaluation, from verifiable security to world models that simulate reality itself.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content spanning technical and societal AI challenges
- Covers reasoning, trust, security, simulation, and societal impact

**TRANSITION:** "But first, let's understand why 2025 represents such a critical inflection point..."

---

### [SLIDE 3] The 2025 Inflection Point
**Time:** ~1 min | **Section:** Opening

**SAY:**
> Just as 2014 marked the democratization of deep learning through cheap compute and open frameworks like TensorFlow and PyTorch, 2025 represents an equally profound shift – but this time toward responsibility and fundamental limits. We're moving beyond static benchmarks that can be gamed toward dynamic world models that must simulate reality itself, as David Ha and Jürgen Schmidhuber envisioned in their seminal 2018 work. The field is transitioning from manual architecture design – where humans craft networks layer by layer – to algorithmic program generation, where AI systems write their own code. This isn't just a technical evolution; it's a reckoning with the physical limits of compute and our moral obligations as we approach artificial general intelligence.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "World Models" (Ha, Schmidhuber, 2018) [NeurIPS 2018] - 3,000+ citations
- Key insight: From static evaluation to dynamic simulation represents a fundamental shift in AI assessment
- Historical parallel: 2014's democratization vs 2025's responsibility moment

**TRANSITION:** "This evolution begins with moving beyond brute force toward true reasoning and agent-based systems..."

---

### [SLIDE 4] Beyond Brute Force: Reasoning & Agents
**Time:** ~15s | **Section:** Reasoning & Agents

**SAY:**
> We're now entering perhaps the most exciting territory in AI today—the shift from brute force scaling to genuine reasoning and agentic behavior. This isn't just about making models bigger; it's about making them fundamentally smarter.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me start with what might be the most provocative claim of the year..."

---

### [SLIDE 5] Theme 1: The End of Brute Force Scaling
**Time:** ~15s | **Section:** Reasoning & Agents

**SAY:**
> The era of simply throwing more compute and data at problems is coming to an end. We're witnessing a fundamental shift from pattern matching on internet artifacts to building networks that can reason like executable programs.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "And this isn't just speculation—leading voices in our field are making bold declarations about where we stand..."

---

### [SLIDE 6] The Diminishing Returns of Scale
**Time:** ~1 min | **Section:** Reasoning & Agents

**SAY:**
> Yejin Choi has declared that the era of brute force scaling is over, and the data backs this up. We're hitting fundamental limits—data saturation is real, and our models are increasingly just sophisticated mirrors of internet artifacts rather than true intelligence. The path forward isn't just about bigger models; it requires what Choi calls "smarter scaling" and genuinely unconventional architectural innovations that break us out of this plateau.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "The Bitter Lesson" (Richard S. Sutton, 2019) [Blog post]
- URL: http://www.incompleteideas.net/IncsIdEas/TheBitterLesson.html
- Citations: 1,000+ (highly influential essay)
- Key insight: Historical lesson about the power of general computation over human knowledge

**TRANSITION:** "But if scaling is ending, where exactly are we in this journey?"

---

### [SLIDE 7] Navigating the Unknown: The 'Ship' Metaphor
**Time:** ~1 min | **Section:** Reasoning & Agents

**SAY:**
> Kaiming He—the architect behind ResNet with over 200,000 citations—captured our current moment perfectly: we're "in a ship in the middle of the Atlantic." We've left the familiar shores of static architectures like ResNet, but we haven't yet reached our destination of true reasoning agents. There's no oracle guiding this path, which means the field is fundamentally in exploration mode, navigating uncharted waters toward artificial general intelligence.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Deep Residual Learning for Image Recognition (ResNet)" (Kaiming He, Xiangyu Zhang, Shaoqing Ren, Jian Sun, 2016) [CVPR]
- URL: https://arxiv.org/abs/1512.03385
- Citations: 200,000+
- Key insight: We're in a transitional phase between known architectures and unknown AGI

**TRANSITION:** "Kaiming He offers another insight about what this transition actually looks like in practice..."

---

### [SLIDE 8] Networks as Differentiable Programs
**Time:** ~1 min | **Section:** Reasoning & Agents

**SAY:**
> He argues we're shifting from designing architectures to writing programs. Look at modern object detectors like DETR—they don't just process images through layers, they execute programmatic logic. Neural networks are becoming a new level of programming language, which is why manually designed architectures like Faster R-CNN are becoming obsolete. We're not just building better pattern matchers; we're building executable reasoning systems.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "End-to-End Object Detection with Transformers (DETR)" (referenced)
- URL: https://arxiv.org/abs/2005.12872
- Related: "Faster R-CNN" (referenced as obsolete approach)
- URL: https://arxiv.org/abs/1506.01497
- Key insight: Neural networks evolving into programming paradigms

**TRANSITION:** "This programming paradigm becomes especially powerful when we give models time to think..."

---

### [SLIDE 9] Inference-Time Search & Reasoning
**Time:** ~1 min | **Section:** Reasoning & Agents

**SAY:**
> One of the most significant breakthroughs has been allowing models to "think" longer at test time. Variable-length chains of thought are breaking performance ceilings that seemed insurmountable with fixed forward passes. This isn't just next-token prediction anymore—reasoning is emerging from search processes that mirror what cognitive scientists call System 2 thinking. The models that can take their time are dramatically outperforming those locked into immediate responses.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Test-time computation enables reasoning beyond training-time limitations
- Connection: System 2 thinking from cognitive science (deliberate vs. automatic processing)

**TRANSITION:** "But there's a deeper question here about what we're actually building toward..."

---

### [SLIDE 10] Skill vs. Intelligence
**Time:** ~1 min | **Section:** Reasoning & Agents

**SAY:**
> François Chollet draws a crucial distinction between "skill"—which is artifact-based pattern matching—and true "intelligence," which requires fluid adaptation at test time. Despite massive scale, current models completely fail on ARC-AGI benchmarks that require genuine reasoning rather than memorization. This gap between skill and intelligence is perhaps the defining challenge for achieving AGI—we need systems that can adapt and reason, not just recall and interpolate.

**CONTEXT** (not spoken -- for presenter reference):
- Benchmark: ARC-AGI (https://arcprize.org/)
- Key researcher: François Chollet
- Key insight: Distinction between memorized artifacts vs. fluid reasoning capabilities

**TRANSITION:** "This brings us to our second major theme—what happens when we move beyond static training..."

---

### [SLIDE 11] Theme 2: Agentic AI & Continual Learning
**Time:** ~15s | **Section:** Reasoning & Agents

**SAY:**
> The second transformation is toward truly agentic AI systems that learn continuously from experience. This vision comes from some of the most influential voices in our field, but it also reveals fundamental trust challenges.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Leading this charge is this year's Turing Award winner..."

---

### [SLIDE 12] Rich Sutton: The Return of Continual Learning
**Time:** ~1 min | **Section:** Reasoning & Agents

**SAY:**
> Rich Sutton, fresh from winning the 2025 Turing Award, is championing what he calls "Agentic AI." His vision breaks the traditional "train then deploy" paradigm—instead, agents must learn continuously from experience and interaction. The goal isn't just to deploy intelligent systems, but to deploy systems that become super-intelligent through their ongoing experience in the world. It's a fundamental shift toward "deployed learning" rather than static deployment.

**CONTEXT** (not spoken -- for presenter reference):
- Person: Rich Sutton (2025 Turing Award Winner)
- Key insight: Shift from static training to continuous learning through interaction
- Paradigm change: "Train then deploy" → "deployed learning"

**TRANSITION:** "But this vision extends beyond individual learning to something even more ambitious..."

---

### [SLIDE 13] Open-Ended Algorithms
**Time:** ~1 min | **Section:** Reasoning & Agents

**SAY:**
> Sutton envisions scientific revolution driven by open-ended, autonomous algorithms—systems that generate their own hypotheses and design their own experiments. This connects to work like Ha and Schmidhuber's World Models from 2018, which showed how agents can build internal representations of their environment. But here's the paradox: the most significant breakthroughs might come from AI systems that diverge completely from human interests and intuitions about what's worth investigating.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "World Models" (David Ha, Jurgen Schmidhuber, 2018) [NeurIPS]
- URL: https://arxiv.org/abs/1803.10122
- Citations: 3,000+
- Key insight: Autonomous hypothesis generation may diverge from human research interests

**TRANSITION:** "And that divergence creates a fascinating alignment challenge..."

---

### [SLIDE 14] The Paperclip Problem for Creativity
**Time:** ~1 min | **Section:** Reasoning & Agents

**SAY:**
> AI creativity faces its own version of the paperclip problem. For genuine scientific discovery, AI must diverge from human notions of "interestingness"—but that divergence risks producing outputs that are technically novel yet completely useless to human flourishing. We need systems that can explore beyond our current scientific paradigms while remaining fundamentally aligned with human ethics and values. It's a delicate balance between unleashing creative potential and avoiding the AI equivalent of optimizing the universe into paperclips.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Reference: Paperclip maximizer thought experiment (AI alignment)
- Key insight: Creative divergence vs. human alignment tension

**TRANSITION:** "Current AI scientist systems reveal just how far we are from solving this challenge..."

---

### [SLIDE 15] Limitations of Current AI Scientists
**Time:** ~1 min | **Section:** Reasoning & Agents

**SAY:**
> Today's AI scientist systems operate within very narrow, human-specified problem scopes. They struggle with the vast, sparse hypothesis spaces that characterize real scientific discovery, and they can't assess significance without fixed contextual boundaries. The critical limitation is that they can't autonomously define the questions themselves—they're sophisticated answer-generators, not question-discoverers. True scientific AI will need to identify what's worth investigating, not just investigate what we tell them to.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Current systems lack autonomous problem formulation capabilities

**TRANSITION:** "But perhaps the biggest barrier to agentic AI isn't technical—it's human..."

---

### [SLIDE 16] Trust as the Adoption Bottleneck
**Time:** ~1 min | **Section:** Reasoning & Agents

**SAY:**
> Trust has emerged as the primary bottleneck for deploying agentic systems. Customers and organizations struggle with the fundamental question: when should we let AI take over? Traditional software QA completely fails for adaptive agents because they're inherently non-deterministic. We're facing a verification crisis where the very properties that make agents intelligent—their ability to adapt and reason—make them impossible to verify using our existing quality assurance frameworks.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Non-deterministic nature of agents breaks traditional verification paradigms

**TRANSITION:** "This trust challenge directly connects to our next section, where we'll explore how the field is grappling with evaluation and the fundamental question of what we can actually trust these systems to do..."

---

### [SLIDE 17] The Crisis of Trust & Evaluation
**Time:** ~15s | **Section:** Trust & Evaluation

**SAY:**
> As our AI systems become more capable, we're facing two fundamental crises that threaten the very foundation of how we build and deploy these technologies. The first is a crisis of trust—how do we know when to believe what AI tells us? The second is a crisis of evaluation—how do we even measure what these systems can really do?

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content introducing trust and evaluation challenges

**TRANSITION:** "Let me start with what Zeynep Tufekci calls the 'good-enough intelligence' risk..."

---

### [SLIDE 18] Theme 3: The 'Good-Enough' Intelligence Risk
**Time:** ~15s | **Section:** Trust & Evaluation

**SAY:**
> Zeynep Tufekci, recipient of this year's Test of Time Award, has been warning us about something she calls the erosion of truth through what she terms 'plausibility engines.' Her insight is that we don't need superintelligence to cause massive disruption—we just need AI that's good enough to fool us.

**CONTEXT** (not spoken -- for presenter reference):
- Speaker: Zeynep Tufekci (Test of Time Award recipient)
- Key concept: Plausibility engines vs. truth engines

**TRANSITION:** "But what exactly does 'good-enough' intelligence mean?"

---

### [SLIDE 19] Defining 'Good-Enough' Intelligence
**Time:** ~1 min | **Section:** Trust & Evaluation

**SAY:**
> Good-enough intelligence is perhaps more dangerous than we realize. It's AI that's adequate enough to disrupt entire industries and social systems, but not reliable enough to actually trust with important decisions. This creates a perfect storm—it makes complex tasks cheap, easy, fast, and scalable, while simultaneously blurring our traditional mechanisms for proving accuracy and effort. The result is that we can disrupt social order without needing anything close to superintelligence.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Constitutional AI: Harmlessness from AI Feedback" (Yuntao Bai, Andy Jones, Kamal Ndousse, et al., Anthropic, 2022) [arXiv:2212.08073]
- Key insight: Disruption threshold is much lower than AGI threshold

**TRANSITION:** "The core problem is that these systems function as plausibility engines rather than truth engines..."

---

### [SLIDE 20] The Plausibility Engine
**Time:** ~1 min | **Section:** Trust & Evaluation

**SAY:**
> Here's the fundamental mismatch: generative AI optimizes for what looks correct, not what is factually true. This creates what researchers call a 'rank of illusion'—systems that can make robust-seeming predictions based on completely wrong assumptions. Users expect truth engines, but we've built plausibility engines. The technology is working exactly as designed, but our expectations are fundamentally misaligned with the objective function.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key concept: Plausibility vs. truth optimization mismatch

**TRANSITION:** "And this plausibility can become dangerously addictive..."

---

### [SLIDE 21] The Trap of Addictive Plausibility
**Time:** ~1 min | **Section:** Trust & Evaluation

**SAY:**
> Andrej Karpathy warns of 'digital heroin'—as video generation becomes directly optimizable for engagement, we risk creating content that's perfectly tuned to addict the human brain. The technology is moving from optimizing for utility to optimizing for retention. When you can generate infinite content specifically designed to capture and hold human attention, you've essentially created a addiction machine masquerading as a productivity tool.

**CONTEXT** (not spoken -- for presenter reference):
- Speaker: Andrej Karpathy
- Key concept: Optimization for retention vs. utility

**TRANSITION:** "This leads Tufekci to a stark warning..."

---

### [SLIDE 22] The Core Warning
**Time:** ~1 min | **Section:** Trust & Evaluation

**SAY:**
> Tufekci's warning is crystal clear: 'Artificial Good-Enough Intelligence can unleash chaos and destruction long before, or if ever, AGI is reached.' This isn't speculation—it's a prediction based on what we're already seeing. We're so focused on the long-term risks of superintelligence that we're missing the immediate risks of mediocre intelligence deployed at massive scale.

**CONTEXT** (not spoken -- for presenter reference):
- Speaker: Zeynep Tufekci (Test of Time Award recipient)
- Key insight: Near-term risks may exceed long-term risks

**TRANSITION:** "This raises a crucial question about where we're focusing our attention..."

---

### [SLIDE 23] Are We Having the Wrong Nightmares?
**Time:** ~1 min | **Section:** Trust & Evaluation

**SAY:**
> While our field obsesses over 'Terminator' scenarios and existential risk, the real crisis might be the destruction of what we could call 'proof of humanity' and authenticity. We're not talking about AI killing us—we're talking about AI undermining every system of trust we've built: legal systems that depend on evidence, financial systems that depend on identity verification, and social systems that depend on shared truth. As computer scientists, we have a responsibility to address these concrete, immediate crises.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Immediate trust erosion vs. hypothetical existential risk

**TRANSITION:** "This trust crisis is compounded by a fundamental evaluation crisis..."

---

### [SLIDE 24] Theme 6: The Evaluation Crisis
**Time:** ~15s | **Section:** Trust & Evaluation

**SAY:**
> Our second major crisis is evaluation itself. We're facing benchmark obsolescence, the tyranny of metrics, and Goodhart's Law playing out in real time. Simply put: we've lost the ability to reliably measure what our AI systems can actually do.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key concepts: Goodhart's Law, benchmark gaming

**TRANSITION:** "The speed of benchmark obsolescence is truly staggering..."

---

### [SLIDE 25] Benchmark Obsolescence
**Time:** ~1 min | **Section:** Trust & Evaluation

**SAY:**
> Benchmarks now have a lifespan of 'about a week'—and that's not hyperbole. They're rapidly absorbed into training data through contamination, meaning models memorize the tests rather than learning the underlying skills. Static evaluation is essentially dead. We need dynamic, private evaluation systems that can evolve as fast as the models themselves, but we're still largely stuck in the old paradigm of fixed test sets.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Static evaluation failure, need for dynamic systems

**TRANSITION:** "But the problem goes deeper than just benchmark lifespan..."

---

### [SLIDE 26] The Tyranny of Metrics
**Time:** ~1 min | **Section:** Trust & Evaluation

**SAY:**
> Sanmi Koyejo puts it bluntly: 'Many benchmarks are crappier than you think.' We've fallen into the trap of optimizing for what's easy to measure rather than what actually matters. The field needs to focus on evaluation workflow and insight generation, not just raw score numbers. We need to treat measurement itself as a predictive modeling problem—but instead we're still using metrics designed for much simpler systems.

**CONTEXT** (not spoken -- for presenter reference):
- Speaker: Sanmi Koyejo
- Key insight: Easy-to-measure vs. important-to-measure mismatch

**TRANSITION:** "This creates what Peter Henderson calls a 'bubble of risk'..."

---

### [SLIDE 27] The Bubble of Risk
**Time:** ~1 min | **Section:** Trust & Evaluation

**SAY:**
> Peter Henderson's research shows that safety evaluations only capture specific threat models, and fine-tuning can easily break safety guardrails. This creates a 'bubble of risk'—models appear safe in controlled evaluations but become fragile when deployed in the real world. Static safety tests fundamentally fail to predict post-deployment behavior, giving us a dangerous false sense of security.

**CONTEXT** (not spoken -- for presenter reference):
- Speaker: Peter Henderson
- Key insight: Static safety evaluation inadequacy

**TRANSITION:** "This brings us to a fundamental paradox in evaluation..."

---

### [SLIDE 28] The New Standard: Evaluation as Retrieval
**Time:** ~1 min | **Section:** Trust & Evaluation

**SAY:**
> Here's the paradox we're facing: high benchmark scores often just reflect retrieval capability rather than genuine reasoning. As Zainab Tufekci notes, our evaluations measure plausibility, not truth. Liangcheng Luo captures the circularity perfectly: 'If we could solve evaluation, training would be trivial.' We're stuck in a situation where we need an AGI to properly evaluate an AGI—but we need proper evaluation to build an AGI in the first place.

**CONTEXT** (not spoken -- for presenter reference):
- Speakers: Zainab Tufekci, Liangcheng Luo
- Key insight: Evaluation-training circularity problem

**TRANSITION:** "These trust and evaluation challenges become even more critical when we consider security and verification, which brings us to our next theme..."

---

### [SLIDE 29] Verifiable Security & Proofs
**Time:** ~15s | **Section:** Security & Verification

**SAY:**
> Moving from trust to verification, we enter perhaps the most technically demanding challenge of our time: proving that AI systems do what we claim they do.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "This security imperative spans multiple dimensions, from cryptographic foundations to biological risks..."

---

### [SLIDE 30] Theme 7: Security, Verification & Trust
**Time:** ~15s | **Section:** Security & Verification

**SAY:**
> Our seventh theme reveals three critical fronts in AI security: the fundamental asymmetry favoring cyber attackers, the urgent need for cryptographic solutions comparable to public-key encryption, and emerging approaches where AI writes its own correctness proofs.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content covering cybersecurity asymmetry, cryptographic solutions, and verification methods

**TRANSITION:** "Let's start with why defenders are fighting an uphill battle..."

---

### [SLIDE 31] Cybersecurity Asymmetry
**Time:** ~1 min | **Section:** Security & Verification

**SAY:**
> Dawn Song captures a fundamental imbalance: AI currently aids attackers far more than defenders. The mathematics are brutal—attackers need just one successful exploit while defenders must achieve 100% coverage. When AI automates vulnerability discovery, this asymmetry scales exponentially, leading Song to predict an 'unprecedented increase' in cyber threats. We're essentially giving attackers a force multiplier while defenders still play by human-scale rules.

**CONTEXT** (not spoken -- for presenter reference):
- Speaker: Dawn Song
- Key insight: Fundamental asymmetry in cybersecurity where AI amplifies attacker advantages
- Mathematical challenge: 1 success vs. 100% coverage requirement

**TRANSITION:** "This crisis demands nothing less than a cryptographic revolution..."

---

### [SLIDE 32] Diffie-Hellman for the GenAI Age
**Time:** ~1 min | **Section:** Security & Verification

**SAY:**
> The call for foundational security technologies echoes the 1976 breakthrough when Whitfield Diffie and Martin Hellman revolutionized cryptography with public-key encryption—a paper now cited over 20,000 times. We need an equivalent breakthrough for the GenAI era: cryptographic proofs for content provenance and authenticity. This isn't just about better security protocols; it's about creating technical solutions to the erosion of 'good-enough' trust in an age where synthetic content is indistinguishable from reality.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "New Directions in Cryptography" (Whitfield Diffie, Martin E. Hellman, 1976) [IEEE Transactions on Information Theory]
- Citations: 20,000+
- Key insight: Need for cryptographic revolution comparable to public-key encryption for AI age

**TRANSITION:** "One promising approach reimagines how we write software entirely..."

---

### [SLIDE 33] Vericoding: AI Writing Proofs
**Time:** ~1 min | **Section:** Security & Verification

**SAY:**
> Max Tegmark proposes 'Vericoding'—a paradigm shift where humans define specifications while AI writes both the code and formal mathematical proofs of correctness. This flips our entire development model from 'writing code' to 'defining intent.' The promise is revolutionary: guaranteed correctness that eliminates entire classes of bugs before they can cause harm. Instead of debugging after deployment, we prove correctness before execution.

**CONTEXT** (not spoken -- for presenter reference):
- Speaker: Max Tegmark
- Concept: Vericoding paradigm
- Key insight: Shift from code writing to intent specification with formal verification

**TRANSITION:** "The mathematical foundations for this vision are already emerging..."

---

### [SLIDE 34] Lean and the Future of Math
**Time:** ~1 min | **Section:** Security & Verification

**SAY:**
> Leonardo De Moura's Lean theorem prover exemplifies this human-AI collaboration in mathematical verification. Lean enables machine-checkable proofs for cutting-edge research mathematics, with AI handling what De Moura calls 'tedious annotation maintenance.' The division of labor is elegant: humans provide mathematical intuition and creative leaps, while AI ensures rigorous verification. This collaboration model could transform not just software development, but how we approach any domain requiring formal correctness.

**CONTEXT** (not spoken -- for presenter reference):
- Speaker: Leonardo De Moura
- Technology: Lean theorem prover
- Key insight: Human-AI collaboration for mathematical verification and formal proofs

**TRANSITION:** "But verification takes on existential urgency in biological applications..."

---

### [SLIDE 35] Biological Risks
**Time:** ~1 min | **Section:** Security & Verification

**SAY:**
> Megan Blewett raises perhaps the most sobering security concern: AI's potential to democratize biological threats. The risk isn't just faster research—it's the ability to engineer pathogens that combine high transmissibility with high severity, a combination rarely seen in nature due to evolutionary trade-offs. When AI can bypass these natural constraints, the democratization of biology transforms from scientific progress into potential existential risk. This makes verification and control of AI systems not just a technical challenge, but a species-level imperative.

**CONTEXT** (not spoken -- for presenter reference):
- Speaker: Megan Blewett
- Key insight: AI democratization of biological threats through engineered pathogen capabilities
- Risk: Bypassing natural evolutionary trade-offs between transmissibility and severity

**TRANSITION:** "From biological systems to physical simulations, we turn to how AI is transforming our understanding of science itself..."

---

### [SLIDE 36] Science, Simulation, and World Models
**Time:** ~15s | **Section:** Science & Simulation

**SAY:**
> Moving from security concerns to scientific opportunities, we now explore how AI is fundamentally reshaping the scientific process itself. The intersection of AI with science and simulation represents perhaps the most ambitious frontier we face today.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me start with how AI is accelerating scientific discovery across multiple domains..."

---

### [SLIDE 37] Theme 4: AI for Science
**Time:** ~15s | **Section:** Science & Simulation

**SAY:**
> AI for Science spans three critical areas: dramatically compressing discovery timelines, creating digital organisms that model life itself, and revolutionizing our understanding of physics and geometry. Each represents a fundamental shift from traditional experimental approaches.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The physics community is particularly excited about finding their own transformative breakthrough..."

---

### [SLIDE 38] The AlphaFold Moment for Physics
**Time:** ~1 min | **Section:** Science & Simulation

**SAY:**
> Physics researchers are actively searching for their own "AlphaFold moment" - that breakthrough application that could solve fundamental problems like quantum gravity. But Surya Ganguly offers a fascinating warning: "Algebra is the offer made by the devil." He's pointing to a real risk in physics AI - that we might achieve computational success by manipulating high-dimensional vectors while completely losing the geometric intuition that makes physics meaningful. It's the difference between getting the right answer and understanding why it's right.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Highly Accurate Protein Structure Prediction with AlphaFold" (Jumper, Evans, et al., 2021) [Nature]
- 32,000+ citations
- Key insight: Success in one scientific domain doesn't guarantee the approach will preserve essential understanding in another

**TRANSITION:** "This concern about losing meaning becomes even more critical when we consider extrapolation..."

---

### [SLIDE 39] Extrapolation in Materials Science
**Time:** ~1 min | **Section:** Science & Simulation

**SAY:**
> Here's what makes AI for Science fundamentally different from typical machine learning: it's an extrapolation problem, not interpolation. In materials science, we need models that can predict properties of materials that literally don't exist yet - compounds never synthesized, structures never built. When these extrapolation attempts fail, they're actually revealing something profound: the missing causal mechanisms in our models. Each failure is a scientific discovery in disguise.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Extrapolation failures expose gaps in causal understanding, making them scientifically valuable

**TRANSITION:** "But when extrapolation works, the potential for acceleration is staggering..."

---

### [SLIDE 40] Compressing Centuries into Decades
**Time:** ~1 min | **Section:** Science & Simulation

**SAY:**
> Mengdi Wang makes a bold claim: AI can compress a century of discovery into just ten years. We're talking about potentially extending human lifespan to 150 years by fundamentally shifting from trial-and-error experimentation to predictive modeling. The vision is AI Co-Scientists that don't just compute - they reason, observe, and work as true collaborators in the research process. It's an ambitious timeline, but the underlying trend toward computational prediction is undeniable.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Shift from empirical discovery to predictive science could dramatically accelerate progress

**TRANSITION:** "This acceleration depends heavily on our ability to simulate reality itself..."

---

### [SLIDE 41] Theme 5: World Models & Simulation
**Time:** ~15s | **Section:** Science & Simulation

**SAY:**
> Our second theme examines simulation as a potential path to AGI, the promise of unlimited synthetic data, and some surprising limitations in current vision-language models. The question is whether we can simulate our way to intelligence.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The robotics community is particularly excited about this simulation approach..."

---

### [SLIDE 42] Simulation as the Path to AGI
**Time:** ~1 min | **Section:** Science & Simulation

**SAY:**
> Genie 3 and similar world models promise to solve robotics' fundamental data bottleneck by creating infinite simulation environments. Real-world robotics data is painfully scarce and expensive to collect. But if we can train embodied agents in simulations that run faster than real-time, we could bypass this constraint entirely. The key insight from Ha and Schmidhuber's influential 2018 NeurIPS paper is that effective world models must include counterfactuals - simulating not just what happens, but what could happen, even impossible scenarios.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "World Models" (Ha, Schmidhuber, 2018) [NeurIPS 2018]
- 3,000+ citations
- Key insight: Simulation must model counterfactuals and impossibilities for effective learning

**TRANSITION:** "Biology presents an even more complex simulation challenge..."

---

### [SLIDE 43] Digital Organisms vs. Virtual Cells
**Time:** ~1 min | **Section:** Science & Simulation

**SAY:**
> Eric Xing offers a sharp critique of current "Virtual Cell" approaches, which often just count RNA molecules. Instead, he proposes "Digital Organisms" - holistic simulations that capture morphology, mortality, and temporal dynamics of actual life processes. His point is that biology can't be compartmentalized; you need understanding from molecules all the way up to organisms. It's the difference between modeling biological parts versus modeling biological systems.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Holistic biological simulation requires multi-scale understanding, not just molecular counting

**TRANSITION:** "This simulation challenge is driving new approaches to synthetic data generation..."

---

### [SLIDE 44] Physical AI & Synthetic Data
**Time:** ~1 min | **Section:** Science & Simulation

**SAY:**
> Ming-Yu Liu proposes eliminating data as a bottleneck entirely by replacing the traditional Data-Network-Compute triangle with compute-generated synthetic data. NVIDIA's Cosmos World Foundation Model exemplifies this approach, focusing on physical grounding to generate video that's not just visually convincing, but physically consistent. The goal is training data that obeys real-world physics constraints, not just surface-level appearance.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Related: NVIDIA Cosmos World Foundation Model
- Key insight: Synthetic data must maintain physical consistency, not just visual fidelity

**TRANSITION:** "But current vision-language models reveal fundamental limitations in this approach..."

---

### [SLIDE 45] The Limits of Vision-Language Models
**Time:** ~1 min | **Section:** Science & Simulation

**SAY:**
> Here's a sobering observation from Devin: Vision-Language models don't really understand images - they understand language. Their success often comes from sophisticated linguistic reasoning rather than genuine visual comprehension. They can describe what's in an image without understanding the underlying physics or mechanics. This massive gap in true visual reasoning suggests we're still far from models that can meaningfully simulate physical reality rather than just describe it linguistically.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Current VLMs rely on linguistic reasoning rather than visual understanding, limiting physical simulation capabilities

**TRANSITION:** "These technical capabilities and limitations have profound implications for society, which brings us to our final section..."

---

### [SLIDE 46] Society, History, and Frontiers
**Time:** ~15s | **Section:** Society & Context

**SAY:**
> We now shift from the technical frontiers of simulation to examine AI's broader context—how it intersects with society, what historical papers continue to shape our field, and the emerging social challenges that demand our attention as researchers.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's begin with a fundamental challenge in how we approach scientific discovery itself..."

---

### [SLIDE 47] Beyond Correlation: The Causality Imperative
**Time:** ~1 min | **Section:** Society & Context

**SAY:**
> One of the most critical gaps in current AI is our over-reliance on correlational models when what science really needs is causal understanding. Jason Hartford puts it brilliantly—when our models fail to extrapolate, it's because we're missing the underlying mechanisms that actually drive the phenomena. Ricardo Cadei coined the term "Rank of Illusion" to describe this dangerous situation where we achieve high accuracy but with completely wrong assumptions about how the world works. This is why causal inference isn't just a nice-to-have—it's the essential bridge that takes us from mere prediction to genuine scientific understanding.

**CONTEXT** (not spoken -- for presenter reference):
- Quote source: Jason Hartford on extrapolation failures
- Quote source: Ricardo Cadei on "Rank of Illusion"
- Key insight: Correlation vs causation remains a fundamental limitation in current AI approaches

**TRANSITION:** "This causality challenge is particularly acute in time series modeling..."

---

### [SLIDE 48] Time Series & Causality Overview
**Time:** ~15s | **Section:** Society & Context

**SAY:**
> The time series community is grappling with several interconnected questions—whether we're experiencing our own "BERT moment" with foundation models, how to properly approach causal discovery in temporal data, and how to escape that rank of illusion Ricardo mentioned.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content connecting time series to causality challenges

**TRANSITION:** "The debate around time series foundation models reveals deeper tensions about the nature of progress in our field..."

---

### [SLIDE 49] Time Series: The Bitter Lesson Applied
**Time:** ~1 min | **Section:** Society & Context

**SAY:**
> There's intense debate about whether time series has reached its BERT moment, but Danielle Robinson raises a crucial concern—the forecasting biases that help us climb benchmarks might actually hurt real-world generalization. We're seeing this classic trade-off between specialized approaches like Chronos Bolt and models that attempt true chaos modeling. Amit Talwalkar's research suggests we might be overthinking this entirely—sometimes simple supervised models outperform our sophisticated foundation model approaches, echoing the broader tension between complexity and effectiveness.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "The Bitter Lesson" (Richard S. Sutton, 2019) [Blog post]
- Quote source: Danielle Robinson on forecasting biases
- Model reference: Chronos forecasting approach
- Researcher: Amit Talwalkar on supervised vs foundation models

**TRANSITION:** "This tension connects directly to some of the most influential papers that continue to shape our thinking..."

---

### [SLIDE 50] Influential Papers & Historical Context
**Time:** ~15s | **Section:** Society & Context

**SAY:**
> Three papers continue to define the landscape of modern AI research—Rich Sutton's Bitter Lesson, the AlphaFold breakthrough, and of course Attention Is All You Need, which gave us the transformer architecture that powers virtually everything we do today.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "The Bitter Lesson" (Richard S. Sutton, 2019) [Blog post]
- Paper: "Highly Accurate Protein Structure Prediction with AlphaFold" (Nature, 2021)
- Paper: "Attention Is All You Need" (Vaswani et al., NeurIPS 2017)

**TRANSITION:** "Let's dive deeper into the most philosophically influential of these..."

---

### [SLIDE 51] Top Influential Paper: The Bitter Lesson
**Time:** ~1 min | **Section:** Society & Context

**SAY:**
> Rich Sutton's 2019 essay arguing that compute scaling beats human design continues to dominate our field's philosophy, despite growing calls for "smarter scaling." With over 1,000 citations for what was just a blog post, it's remarkable how this simple insight—that general methods leveraging computation ultimately win—remains our guiding principle. The central tension he identified between raw scaling and efficiency concerns is more relevant than ever, especially as Sutton himself has shifted focus toward agentic AI as the next frontier beyond pure scaling.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "The Bitter Lesson" (Richard S. Sutton, 2019) [Blog post]
- Citations: 1,000+ informal citations
- Key insight: Compute scaling philosophy dominates despite efficiency concerns
- Author evolution: Sutton's shift to agentic AI focus

**TRANSITION:** "The architectural foundations that enabled this scaling philosophy are equally enduring..."

---

### [SLIDE 52] Foundational Architectures
**Time:** ~1 min | **Section:** Society & Context

**SAY:**
> The transformer architecture from "Attention Is All You Need" remains absolutely ubiquitous with over 140,000 citations, while ResNet's deep residual learning represents what many now call the "old shore" of deep learning. AlphaFold stands as the gold standard for AI's scientific utility with over 32,000 citations, proving that AI can achieve genuine breakthroughs in physical sciences. And GPT-3, though newer, catalyzed the entire generative era we're living through today—these four papers essentially define the foundation everything else builds upon.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Attention Is All You Need" (Vaswani et al., NeurIPS 2017) - 140,000+ citations
- Paper: "Deep Residual Learning for Image Recognition" (ResNet architecture)
- Paper: "Highly Accurate Protein Structure Prediction with AlphaFold" (Jumper et al., Nature 2021) - 32,000+ citations
- Paper: "Language Models are Few-Shot Learners" (GPT-3, 2020)

**TRANSITION:** "Beyond these established classics, several newer papers are already achieving canonical status..."

---

### [SLIDE 53] Emerging Classics
**Time:** ~1 min | **Section:** Society & Context

**SAY:**
> We're witnessing the emergence of new classics in real time. Chinchilla from 2022 fundamentally redefined how we think about compute-optimal scaling laws, showing us that most large models are undertrained. DeepMind's DQN work from 2013-2015 laid the foundation for today's agentic AI push, while surprisingly, the 1976 Diffie-Hellman cryptography paper is being re-invoked as we grapple with GenAI's security implications. François Chollet's "On the Measure of Intelligence" continues to challenge how we even define what we're trying to achieve with artificial intelligence.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Training Compute-Optimal Large Language Models" (Chinchilla, 2022)
- Paper: "Human-level control through deep reinforcement learning" (DQN, Nature 2015)
- Paper: "New Directions in Cryptography" (Diffie-Hellman, 1976)
- Paper: "On the Measure of Intelligence" (François Chollet, 2019)

**TRANSITION:** "These technical foundations intersect with increasingly urgent societal concerns..."

---

### [SLIDE 54] Theme 8: Society, Labor & Regulation
**Time:** ~15s | **Section:** Society & Context

**SAY:**
> Our final major theme examines AI's societal impact across three critical dimensions—how we approach responsible innovation, the profound implications for labor and workers, and emerging concerns about privacy in an increasingly surveilled world.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on societal AI impacts

**TRANSITION:** "The labor perspective offers particularly crucial insights often missing from technical discussions..."

---

### [SLIDE 55] The Labor Perspective
**Time:** ~1 min | **Section:** Society & Context

**SAY:**
> Some critics describe current AI development as a "pyramid scheme of human labor," where the benefits flow upward while the costs are borne by workers whose expertise powered these systems. There's growing recognition that workers themselves possess unique epistemic authority about AI's impact—they understand the nuances of their work in ways that external observers miss. This means our technical solutions must actually empower worker negotiation and agency, rather than treating humans merely as data points to be optimized around in our systems.

**CONTEXT** (not spoken -- for presenter reference):
- Key insight: Workers have epistemic authority on AI impact
- Critical perspective: AI as labor exploitation mechanism
- Design principle: Technology should empower rather than replace worker agency

**TRANSITION:** "Privacy concerns extend beyond the workplace into our most basic freedoms..."

---

### [SLIDE 56] Pedestrian Privacy & Fundamental Rights
**Time:** ~1 min | **Section:** Society & Context

**SAY:**
> Here's a provocative question that cuts to the heart of our responsibility as researchers: If AI systems violate fundamental rights, can we really call it innovation? The focus on pedestrian privacy is particularly urgent as autonomous systems proliferate—we need privacy-preserving computer vision that doesn't treat surveillance as the inevitable cost of automation. The default assumption that people must surrender privacy for technological convenience represents a fundamental design choice, not a technical necessity.

**CONTEXT** (not spoken -- for presenter reference):
- Key insight: Rights violations challenge the definition of "innovation"
- Technical need: Privacy-preserving computer vision systems
- Design philosophy: Surveillance should not be the default cost of automation

**TRANSITION:** "These concerns point toward a broader reconceptualization of how regulation and innovation interact..."

---

### [SLIDE 57] Responsible Innovation
**Time:** ~1 min | **Section:** Society & Context

**SAY:**
> Rather than viewing regulation as a barrier to overcome, leading voices are reframing it as a "shaping force" that can guide innovation toward democratic values and social needs. The goal isn't to slow down technological development but to direct its trajectory—ensuring that our rapid progress in AI capabilities serves broader purposes like sustainability and human well-being. This requires integrating regulatory thinking into the innovation process itself, making social responsibility a design constraint rather than an afterthought.

**CONTEXT** (not spoken -- for presenter reference):
- Key insight: Regulation as shaping force rather than barrier
- Design principle: Democratic values and social needs as guidance
- Integration approach: Regulation as design constraint, not external limitation

**TRANSITION:** "As we've seen the current state of our field, let's now turn to where we're heading—the future outlook for AI research and development..."

---

### [SLIDE 58] The Roadmap to Reasoning
**Time:** ~15s | **Section:** Future Outlook

**SAY:**
> So where do we go from here? We've seen the challenges, the breakthroughs, and the societal implications. Now let's chart a course forward for AI reasoning and what the next decade might hold.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me outline the key directions and takeaways that will shape our path forward..."

---

### [SLIDE 59] Future Directions & Roadmap
**Time:** ~15s | **Section:** Future Outlook

**SAY:**
> I want to leave you with four key insights: first, a new technical formula combining scale, search, and verification; second, remembering the human element in our choices; and finally, four critical takeaways that will define the next phase of AI development.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with what I believe is the new technical paradigm..."

---

### [SLIDE 60] The New Formula: Scale + Search + Verification
**Time:** ~1 min | **Section:** Future Outlook

**SAY:**
> Rich Sutton's "Bitter Lesson" taught us that scale beats human intuition every time—but that was just the foundation. Today's breakthrough is combining that scale with systematic search for reasoning, like we see in o1, plus rigorous verification for trust. We're fundamentally shifting from "generative AI" that hallucinates plausible text to "verifiable agentic AI" that can prove its work. This isn't just about making models bigger—it's about making them accountable.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "The Bitter Lesson" (Richard S. Sutton, 2019) [Blog post]
- Key insight: Scale provides base capability, but verification enables trust
- Technical shift: From generative to verifiable systems

**TRANSITION:** "But technology alone isn't destiny—we still have choices to make..."

---

### [SLIDE 61] The Human Element: Agency & Choice
**Time:** ~1 min | **Section:** Future Outlook

**SAY:**
> Zeynep Tufekci reminds us that "you have the chance to say no"—technology isn't inevitable, it's chosen. Kyu-Yong Cho emphasized that computer science is fundamentally about problem-solving, not just building artifacts. And Surya Ganguly's work shows us we can maintain human and geometric meaning even as we scale. Every algorithm we deploy, every benchmark we create, every safety standard we adopt—these are human choices that will shape the next decade of AI.

**CONTEXT** (not spoken -- for presenter reference):
- Notable quotes from Zeynep Tufekci, Kyu-Yong Cho, and Surya Ganguly
- Key insight: Technology development involves active human choices, not passive inevitability

**TRANSITION:** "With that human agency in mind, let me share four critical takeaways..."

---

### [SLIDE 62] Key Takeaway 1: The Trust Crisis
**Time:** ~1 min | **Section:** Future Outlook

**SAY:**
> First, we're facing a trust crisis that threatens AI adoption at scale. "Good-enough" intelligence that works 90% of the time isn't good enough for high-stakes decisions. Without proof of correctness, adoption stalls. The solution isn't just better models—it's cryptographic provenance and formal verification methods, like we're seeing in Constitutional AI approaches. Trust isn't a nice-to-have; it's the primary technical bottleneck preventing AI from transforming critical sectors.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Constitutional AI: Harmlessness from AI Feedback" (Yuntao Bai, Andy Jones, Kamal Ndousse, et al., 2022) [arXiv:2212.08073]
- Key insight: Verification and trust are primary technical challenges, not secondary concerns

**TRANSITION:** "Second, AI is making a fundamental leap in its scientific capabilities..."

---

### [SLIDE 63] Key Takeaway 2: The Scientific Leap
**Time:** ~1 min | **Section:** Future Outlook

**SAY:**
> AI is evolving from chat interface to discovery engine. AlphaFold didn't just predict protein structures with 32,000+ citations—it showed us AI can accelerate biology and materials science by 10x. But this requires a shift from interpolation to extrapolation, from pattern matching to causal modeling. We're moving toward digital organisms and virtual cells that can simulate reality, not just describe it.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Highly Accurate Protein Structure Prediction with AlphaFold" (John Jumper, Richard Evans, et al., 2021) [Nature]
- Key insight: AI transitioning from descriptive to predictive and causal modeling
- Metrics: 32,000+ citations, 10x acceleration in scientific domains

**TRANSITION:** "Third, we're witnessing a fundamental shift in how AI learns..."

---

### [SLIDE 64] Key Takeaway 3: The Agentic Shift
**Time:** ~1 min | **Section:** Future Outlook

**SAY:**
> We're moving from static datasets to continual experience. Rich Sutton's vision of autonomous learning is becoming reality—systems like DQN with 25,000+ citations showed us agents can learn from interaction, not just imitation. The future belongs to open-ended algorithms that define their own goals and learn continuously. But this demands completely new evaluation paradigms because you can't test an autonomous agent with a static benchmark.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Playing Atari with Deep Reinforcement Learning (DQN)" (Volodymyr Mnih, Koray Kavukcuoglu, David Silver, et al., 2013/2015) [NeurIPS/Nature]
- Key insight: Shift from supervised learning on static data to autonomous, continual learning
- Metrics: 25,000+ citations for foundational RL work

**TRANSITION:** "Which brings me to our final and perhaps most urgent challenge..."

---

### [SLIDE 65] Key Takeaway 4: The Evaluation Gap
**Time:** ~1 min | **Section:** Future Outlook

**SAY:**
> We're flying blind. Current benchmarks are obsolete before they're published, and static tests can't evaluate dynamic agents. Without reliable metrics, we cannot ensure safety or track genuine progress. We need private, dynamic, agent-based evaluations that can adapt as fast as the systems they're testing. This isn't just a research problem—it's an existential challenge for the field.

**CONTEXT** (not spoken -- for presenter reference):
- Key insight: Current evaluation methods inadequate for agentic AI systems
- Technical challenge: Need for dynamic, private, and adaptive evaluation frameworks

**TRANSITION:** "These insights point us toward both unprecedented opportunities and responsibilities as we shape the future of artificial intelligence..."

---

### [SLIDE 66] Final Call to Action
**Time:** ~15s | **Section:** Closing

**SAY:**
> So as we wrap up today's journey through these notable quotes, I want to leave you with four concrete challenges that we as a community need to tackle. These aren't just academic exercises—they're the foundational problems that will determine whether AI becomes a transformative force for good or a source of new risks.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content setting up the call to action

**TRANSITION:** "Let me break down each of these challenges..."

---

### [SLIDE 67] Final Call to Action
**Time:** ~1 min | **Section:** Closing

**SAY:**
> First, we need to build what I'm calling "Diffie-Hellman for GenAI"—drawing inspiration from that groundbreaking 1976 paper that gave us public key cryptography and has over 20,000 citations. Just as Diffie and Hellman solved secure communication between strangers, we need cryptographic protocols for AI systems. Second, we must develop "Vericoding" systems that can verify and validate AI-generated code and reasoning. Third, we need to focus on open-ended algorithms that can discover genuinely new knowledge, not just recombine existing patterns. And finally, we must address what I call the "good-enough" risk—the societal danger of settling for mediocre AI when we have the tools to build truly reliable systems.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "New Directions in Cryptography" (Whitfield Diffie, Martin E. Hellman, 1976) [IEEE Transactions on Information Theory]
- Key insight: Foundational cryptographic protocols enabled secure communication at scale
- Related challenge: Building similar foundational protocols for AI safety and verification

**TRANSITION:** "These challenges bring us to a larger realization about where we stand in AI's evolution..."

---

### [SLIDE 68] Conclusion: The Age of Discovery
**Time:** ~1 min | **Section:** Closing

**SAY:**
> We have definitively left the shore of static architectures and pre-trained models. We're now navigating toward true reasoning and agency—but as Richard Sutton warned us in "The Bitter Lesson," the path forward requires rigorous science, not just throwing more compute at the problem. We can't scale our way out of fundamental research challenges. NeurIPS 2025 represents a pivot point—from the hype cycle of the past few years to the hard reality of building systems that are not just powerful, but trustworthy, verifiable, and genuinely intelligent.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "The Bitter Lesson" (Richard S. Sutton, 2019) [Blog post]
- Key insight: Scaling compute alone is insufficient; we need fundamental algorithmic breakthroughs
- Conference context: NeurIPS 2025 as a milestone year for the field's maturation

**TRANSITION:** "Thank you—I look forward to your questions and to seeing how we collectively tackle these challenges."
