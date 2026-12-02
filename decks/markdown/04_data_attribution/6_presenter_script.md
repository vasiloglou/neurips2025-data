# Presenter Script: Data Attribution at NeurIPS 2025

<!--
GENERATED: 2026-02-07T08:41:39.258839
TOPIC: 04_data_attribution
GENERATOR: generate_presenter_script.py (Pass 6)
SOURCE_SLIDES: 5_draft_slides_with_images.md
TOTAL_SLIDES: 55
TOTAL_TIME: ~43 min
-->

## Timing Summary

| Section | Slides | Count | Est. Time |
|---------|--------|-------|-----------|
| Opening | 1-1 | 1 | ~1 min 0s |
| Scaling Attribution | 2-16 | 15 | ~11 min 15s |
| Trust & Evaluation | 17-24 | 8 | ~5 min 45s |
| Security & Forensics | 25-33 | 9 | ~7 min 30s |
| Industry Applications | 34-44 | 11 | ~9 min 30s |
| Future Frontiers | 45-52 | 8 | ~6 min 30s |
| Closing | 53-54 | 2 | ~1 min 15s |
| Uncategorized | 55-55 | 1 | ~1 min 0s |
| **Total** | **1-55** | **55** | **~43 min** |

---

### [SLIDE 1] Executive Summary: Attribution Goes Production
**Time:** ~1 min | **Section:** Opening

**SAY:**
> Welcome everyone to our deep dive into data attribution – a field that's finally ready for prime time. This year marks a watershed moment where attribution has broken through its computational barriers and entered the realm of practical deployment. We're seeing speedups that range from 2,500 times to an astounding 400,000 times faster than previous methods, bringing us tantalizingly close to real-time attribution during model deployment. Perhaps most impressively, LoGra has demonstrated that influence functions can now scale to massive models like Llama3-8B trained on billion-token datasets – something that seemed impossible just two years ago. But this isn't just about computational breakthroughs; we're also seeing attribution emerge as a legal necessity, particularly in creative AI where compensation disputes and provenance questions are becoming everyday realities rather than theoretical concerns.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions (LoGra)" (Sang Keun Choe, Hwijeen Ahn, Juhan Bae, Kewen Zhao, Minkyu Kim, Olga Russakovsky, 2025) [NeurIPS 2025 Poster]
- Related papers: #6 DATE-LM: Benchmarking Data Attribution Evaluation for Large Language Models
- Key insight: Attribution has crossed the threshold from research curiosity to production necessity

**TRANSITION:** "To understand how we got here, let's first examine the scaling breakthroughs that made this transformation possible..."

---

---

### [SLIDE 2] Agenda
**Time:** ~15s | **Section:** Scaling Attribution

**SAY:**
> Today's journey through data attribution covers five critical areas that are transforming how we understand and manage training data. We'll start with scaling attribution to production systems, then explore verification and trust benchmarks, examine data supply chain security, discuss industry operationalization, and finally dive into emerging theoretical frontiers.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's begin with the fundamental challenge of making attribution practical at scale..."

---

### [SLIDE 3] Scaling Attribution to Production
**Time:** ~15s | **Section:** Scaling Attribution

**SAY:**
> The biggest barrier to real-world attribution adoption isn't accuracy—it's speed. Current methods that take hours per query simply can't support interactive workflows or real-time applications that modern AI systems demand.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "This scalability challenge has sparked three major research themes, starting with generative attribution..."

---

### [SLIDE 4] Theme 1: Scalable Generative Attribution
**Time:** ~15s | **Section:** Scaling Attribution

**SAY:**
> The first breakthrough theme redefines what we mean by scalable attribution—shifting from hours-per-example recomputation to seconds-per-query responses. This isn't just about faster algorithms; it's about enabling provenance APIs and automated compensation workflows that can actually run in production environments alongside text-to-image generation.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Enhancing Training Data Attribution with Representational Optimization" (Sun et al., 2025) [NeurIPS Spotlight]
- Paper: "Large-Scale Training Data Attribution for Music Generative Models via Unlearning" (Choi et al., 2025) [NeurIPS Creative AI Workshop]
- Key insight: Production attribution requires seconds-per-query latency, not hours-per-example accuracy

**TRANSITION:** "The FastGDA approach demonstrates just how dramatic these speedups can be..."

---

### [SLIDE 5] FastGDA: Accelerating Attribution via Unlearning Distillation
**Time:** ~1 min | **Section:** Scaling Attribution

**SAY:**
> FastGDA achieves something remarkable—distilling slow unlearning-based attribution into an embedding space that enables FAISS-style nearest-neighbor lookups. The results speak for themselves: 2,500 to 400,000 times faster than traditional methods, delivering Stable Diffusion attribution results in seconds rather than hours. This transforms attribution from a research curiosity into a deployable service that can run alongside production image generation systems.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Large-Scale Training Data Attribution for Music Generative Models via Unlearning" (Choi et al., 2025) [NeurIPS Creative AI Workshop]
- Related technique: FAISS indexing for fast retrieval
- Key metrics: 2,500x–400,000x speedup improvements
- Application: Real-time Stable Diffusion attribution

**TRANSITION:** "But achieving this speed required some surprising insights about multimodal features..."

---

### [SLIDE 6] FastGDA: Multimodal Feature Lessons
**Time:** ~1 min | **Section:** Scaling Attribution

**SAY:**
> One of FastGDA's most important discoveries is that text features are absolutely necessary for high-fidelity Stable Diffusion attribution. While image-only embeddings improve with tuning, they remain fundamentally weaker than combining text and image representations. This tells us something profound: attribution scores correlate more strongly with text similarity than pixel-level visual features, reshaping how we think about influence in multimodal generation.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Fast Data Attribution for Text-to-Image Models" (Wang et al., 2025) [NeurIPS Poster]
- Paper: "Enhancing Training Data Attribution with Representational Optimization" (Sun et al., 2025) [NeurIPS Spotlight]
- Key insight: Text features essential for attribution fidelity in multimodal models
- Technical finding: Text+image embeddings outperform image-only approaches

**TRANSITION:** "These technical advances unlock entirely new categories of production use cases..."

---

### [SLIDE 7] Theme 1 Impact: Production Use-Cases
**Time:** ~1 min | **Section:** Scaling Attribution

**SAY:**
> With seconds-per-query attribution, we can finally support real-time provenance checks at user query time, enable scalable contributor compensation systems, and provide practical attribution APIs for platforms hosting text-to-image generation. Perhaps most importantly, these speedups reduce operational costs enough to run attribution continuously in production—transforming it from an occasional audit tool into ongoing infrastructure.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Fast Data Attribution for Text-to-Image Models" (Wang et al., 2025) [NeurIPS Poster]
- Paper: "DATE-LM: Benchmarking Data Attribution Evaluation for Large Language Models" (2025) [NeurIPS Poster]
- Applications: Real-time provenance, compensation systems, attribution APIs
- Key benefit: Continuous production deployment feasibility

**TRANSITION:** "The second theme tackles the unique challenges of large language model attribution..."

---

### [SLIDE 8] Theme 2: Efficient LLM Attribution
**Time:** ~15s | **Section:** Scaling Attribution

**SAY:**
> For large language models, there's a significant accuracy gap between rigorous influence functions and fast generic embedding retrieval. The solution lies in task-aligned representations that bridge speed and fidelity, particularly for group-wise influence analysis needed for dataset-level auditing workflows.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions" (Choe et al., 2025) [NeurIPS Poster]
- Paper: "The Fragile Truth of Saliency: Improving LLM Input Attribution via Attention Bias Optimization" (Zhang et al., 2025) [NeurIPS]
- Challenge: Accuracy gap between influence functions and generic retrieval
- Solution focus: Task-aligned representations for group-wise influence

**TRANSITION:** "AirRep provides an elegant solution to this speed-accuracy tradeoff..."

---

### [SLIDE 9] AirRep: Task-Aligned Attribution Encoder
**Time:** ~1 min | **Section:** Scaling Attribution

**SAY:**
> Rather than relying on generic embeddings, AirRep trains an attribution-specific encoder with attention-based pooling to estimate group-wise influence accurately. The results are compelling—matching gradient-based attribution quality while achieving roughly 100x faster inference. Crucially, it avoids manual labeling by automatically constructing influence-ranked training subsets, making it practical to deploy without extensive human annotation.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Enhancing Training Data Attribution with Representational Optimization" (Sun et al., 2025) [NeurIPS Spotlight]
- GitHub: sunnweiwei/AirRep
- Key metrics: ~100x speedup while matching gradient-based quality
- Innovation: Attention-based pooling for group-wise influence
- Advantage: No manual labels required

**TRANSITION:** "The training approach behind AirRep is particularly clever..."

---

### [SLIDE 10] AirRep Training: Ranking Without Labels
**Time:** ~1 min | **Section:** Scaling Attribution

**SAY:**
> AirRep's training strategy constructs subsets labeled by measured prediction changes on target tasks, then optimizes a ranking objective to order examples by influence strength. This aligns the representation geometry specifically to attribution rather than generic semantic similarity, enabling the learned embeddings to generalize across tasks while maintaining attribution-relevant structure.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Enhancing Training Data Attribution with Representational Optimization" (Sun et al., 2025) [NeurIPS Spotlight]
- arXiv: 2505.18513
- Training approach: Ranking objective based on measured prediction changes
- Key insight: Attribution-specific geometry vs. generic semantic similarity
- Benefit: Task-relevant embeddings that generalize

**TRANSITION:** "When we compare AirRep to existing alternatives, the practical benefits become clear..."

---

### [SLIDE 11] AirRep vs Alternatives: Practical Tradeoffs
**Time:** ~1 min | **Section:** Scaling Attribution

**SAY:**
> The attribution landscape presents a classic accuracy-speed tradeoff: influence functions provide accurate baselines but are operationally too slow, while generic retrieval is fast but often attribution-misaligned. AirRep occupies the sweet spot—delivering near-influence-function quality with two orders-of-magnitude efficiency gains. This enables repeated audits and interactive workflows that can actually run at LLM serving time.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Enhancing Training Data Attribution with Representational Optimization" (Sun et al., 2025) [NeurIPS Spotlight]
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions" (Choe et al., 2025) [NeurIPS Poster]
- Performance: Near-IF quality with 100x+ efficiency gains
- Comparison: IF (accurate, slow) vs. generic retrieval (fast, misaligned)
- Enablement: Interactive workflows at serving time

**TRANSITION:** "These efficiency gains unlock critical audit capabilities for LLM deployment..."

---

### [SLIDE 12] Theme 2 Impact: LLM Audit Readiness
**Time:** ~1 min | **Section:** Scaling Attribution

**SAY:**
> Fast LLM attribution enables three critical audit capabilities: filtering toxicity and bias by retrieving influential harmful training passages, tracing factual claims by surfacing likely training sources, and improving data selection by prioritizing high-impact examples. Most importantly, it operationalizes attribution as a service that integrates directly into evaluation and governance workflows rather than remaining a separate research tool.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions" (Choe et al., 2025) [NeurIPS Poster]
- Applications: Toxicity filtering, factual tracing, data selection improvement
- Integration: Attribution-as-a-service for evaluation and governance
- Key benefit: Moves from research tool to operational infrastructure

**TRANSITION:** "The third theme pushes influence functions themselves to unprecedented scale..."

---

### [SLIDE 13] Theme 3: Influence Functions at Scale
**Time:** ~15s | **Section:** Scaling Attribution

**SAY:**
> While influence functions provide the most principled attribution approach, they've been historically intractable for LLM-scale datasets. Recent work introduces gradient compression and projection as practical scaling mechanisms, framing data valuation as a prerequisite for pricing, curation, and compensation in the modern AI data economy.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Distributional Training Data Attribution: What do Influence Functions Sample?" (Takeshita et al., 2025) [NeurIPS Spotlight]
- Challenge: IF intractability at LLM scale
- Solutions: Gradient compression and projection techniques
- Applications: Data pricing, curation, compensation workflows

**TRANSITION:** "LoGra demonstrates how gradient projection makes this tractable..."

---

### [SLIDE 14] LoGra: Gradient Projection for IFs
**Time:** ~1 min | **Section:** Scaling Attribution

**SAY:**
> LoGra projects high-dimensional per-example gradients into lower-dimensional subspaces, with the damping term acting as spectral gradient sparsification for improved numerical stability. The initialization uses a PCA-derived scheme grounded in theoretical derivations, retaining competitive valuation accuracy against far more expensive baselines. This makes influence functions practical for datasets that were previously completely out of reach.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Distributional Training Data Attribution: What do Influence Functions Sample?" (Takeshita et al., 2025) [NeurIPS Spotlight]
- arXiv: 2506.12965
- Technique: Gradient projection to lower-dimensional subspaces
- Innovation: PCA-derived initialization with theoretical grounding
- Benefit: Competitive accuracy with dramatically reduced cost

**TRANSITION:** "The performance improvements are substantial across multiple metrics..."

---

### [SLIDE 15] LoGra Results: Throughput and Memory
**Time:** ~1 min | **Section:** Scaling Attribution

**SAY:**
> LoGra delivers remarkable efficiency gains: up to 6,500x throughput improvement on Llama3-8B-Instruct workloads, 5x reduction in GPU memory usage, and the ability to scale influence computation to billion-token datasets without prohibitive storage costs. These improvements enable practical repeated valuation across training snapshots and dataset shards—turning influence functions from a theoretical tool into production infrastructure.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions" (Choe et al., 2025) [NeurIPS Poster]
- Metrics: 6,500x throughput improvement, 5x memory reduction
- Scale: 1B-token dataset capability
- Applications: Repeated valuation across snapshots and shards

**TRANSITION:** "To accelerate adoption, LogIX provides the software infrastructure teams need..."

---

### [SLIDE 16] LogIX: Deriving Data Valuation from Training Dynamics
**Time:** ~1 min | **Section:** Scaling Attribution

**SAY:**
> LogIX transforms existing training code into valuation workflows with minimal engineering overhead, reusing training infrastructure and checkpoints to standardize data valuation outputs for ranking, pruning, and pricing operations. By lowering the barrier for teams without attribution experts, LogIX accelerates the transition from research prototypes to production systems that organizations can actually deploy and maintain.

**CONTEXT** (not spoken -- for presenter reference):
- Software: LogIX (github.com/logix-project/logix)
- Paper: "DATE-LM: Benchmarking Data Attribution Evaluation for Large Language Models" (2025) [NeurIPS Poster]
- Benefits: Minimal engineering overhead, reuses existing infrastructure
- Applications: Ranking, pruning, pricing operations
- Goal: Lower adoption barriers for non-attribution experts

**TRANSITION:** "With production-scale attribution now feasible, our next challenge is ensuring these fast methods actually provide trustworthy results..."

---

### [SLIDE 17] Verifying and Benchmarking Trust
**Time:** ~15s | **Section:** Trust & Evaluation

**SAY:**
> Now that we've seen attribution methods scale to massive datasets, the critical question becomes: how do we know if these methods actually work? This brings us to two fundamental challenges in building trust around data attribution systems.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The first challenge is establishing standardized ways to evaluate attribution quality..."

---

### [SLIDE 18] Theme 7: Benchmarks and Evaluation
**Time:** ~15s | **Section:** Trust & Evaluation

**SAY:**
> One major barrier to progress has been the fragmentation in how we evaluate attribution methods—different papers use different tasks, different metrics, and different datasets, making it nearly impossible to compare approaches. The new DATE-LM benchmark aims to solve this by providing a unified evaluation framework grounded in real-world LLM applications.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Enhancing Training Data Attribution with Representational Optimization (AirRep)" (Weiwei Sun, et al., 2025) [NeurIPS 2025 Spotlight]
- Paper: "DATE-LM: Benchmarking Data Attribution Evaluation for Large Language Models" (NeurIPS 2025 Authors) [NeurIPS 2025 Poster]
- Key insight: Evaluation fragmentation prevents meaningful comparison between attribution methods

**TRANSITION:** "Let me show you what DATE-LM actually measures..."

---

### [SLIDE 19] DATE-LM Tasks: What Gets Measured
**Time:** ~1 min | **Section:** Trust & Evaluation

**SAY:**
> DATE-LM evaluates attribution across four key applications that matter in practice. First, training data selection—can attribution methods actually identify the most valuable examples for improving model performance? Second, safety filtering—when a model generates toxic or biased content, can we trace it back to problematic training instances? Third, factual attribution—this is crucial for things like scientific claims where we need to verify the source of model knowledge. The benchmark compares everything from classical influence functions to new LLM-tailored methods against simple retrieval baselines, giving us a clear picture of what actually works.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions (LoGra)" (Sang Keun Choe, Hwijeen Ahn, Juhan Bae, Kewen Zhao, Minkyu Kim, Olga Russakovsky) [NeurIPS 2025 Poster]
- Related benchmark: DATE-LM framework for systematic attribution evaluation
- Key insight: Real-world attribution needs span data curation, safety, and factual verification

**TRANSITION:** "The results from this systematic comparison reveal some surprising insights..."

---

### [SLIDE 20] DATE-LM: Attribution Method Comparison
**Time:** ~1 min | **Section:** Trust & Evaluation

**SAY:**
> What's fascinating about the DATE-LM results is that there's no single winner across all tasks. Influence functions might excel at data selection for question answering, but retrieval-based methods could dominate for code generation tasks. This task-dependence is actually a feature, not a bug—it means practitioners can now make informed decisions about which attribution method to deploy based on their specific use case, rather than hoping one-size-fits-all solutions will work.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "DATE-LM: Benchmarking Data Attribution Evaluation for Large Language Models" (NeurIPS 2025 Authors) [NeurIPS 2025 Poster]
- arXiv: 2507.09424
- OpenReview: e2cD5xuHix
- Key insight: Attribution method performance varies significantly by task, requiring context-specific selection

**TRANSITION:** "But standardized evaluation is only half the trust equation—the other half is verification..."

---

### [SLIDE 21] Theme 6: Trust via PAC Verification
**Time:** ~15s | **Section:** Trust & Evaluation

**SAY:**
> Here's a fundamental problem: if I'm a small company and Google claims their attribution analysis shows my data is worth ten million dollars, how can I verify that without retraining GPT myself? This compute asymmetry is a major barrier to trust in data markets, which is why we're seeing exciting work on PAC verification that enables trust without requiring equal computational resources.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Efficiently Verifiable Proofs of Data Attribution" (NeurIPS 2025 Authors) [NeurIPS 2025]
- arXiv: 2508.10866
- OpenReview: 6X5NGHe35l
- Key insight: Compute asymmetry prevents small parties from trusting attribution claims from large model developers

**TRANSITION:** "The technical breakthrough here lies in the mathematical guarantees..."

---

### [SLIDE 22] PAC Verification: Guarantees and Costs
**Time:** ~1 min | **Section:** Trust & Evaluation

**SAY:**
> PAC verification provides two crucial guarantees: completeness means that honest attribution claims will always be accepted by the verifier, while soundness ensures that cheating provers get caught with high probability. The key breakthrough is that verification cost scales as one over epsilon squared—independent of training dataset size. So whether you're verifying attribution on a million examples or a trillion examples, the verification work remains constant. This makes trustless attribution exchanges feasible for the first time.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Efficiently Verifiable Proofs of Data Attribution" (NeurIPS 2025 Authors) [NeurIPS 2025]
- Technical detail: O(1/ε²) verification complexity independent of dataset size
- Application area: Data markets and compliance audits
- Key insight: Mathematical guarantees enable trust without symmetric computational resources

**TRANSITION:** "This opens up entirely new possibilities for attribution in high-stakes scenarios..."

---

### [SLIDE 23] PAC Attribution: Trust Without Recomputation
**Time:** ~1 min | **Section:** Trust & Evaluation

**SAY:**
> Think about the implications: third-party auditors can now verify attribution claims without ever touching the original model, verification time is logarithmic relative to full computation, and we can generate cryptographic-grade evidence for legal proceedings. This isn't just academic theory—we're talking about enabling independent verification of copyright claims, regulatory compliance checks, and fair compensation in data markets where billions of dollars are at stake.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Efficiently Verifiable Proofs of Data Attribution" (NeurIPS 2025 Authors) [NeurIPS 2025]
- Related session: Paper presentation on verifiable attribution proofs
- Application domains: Legal workflows, regulatory compliance, data markets
- Key insight: Logarithmic verification enables practical third-party auditing

**TRANSITION:** "And we're even seeing moves toward fully cryptographic solutions..."

---

### [SLIDE 24] Cryptographic Attribution: Zero-Knowledge Proofs
**Time:** ~1 min | **Section:** Trust & Evaluation

**SAY:**
> The ultimate vision is moving beyond trust entirely through cryptographically verifiable attribution proofs. Zero-knowledge protocols let companies prove their attribution claims while keeping their training data and model weights completely private. Some groups are even exploring blockchain integration for immutable attribution records—imagine a world where every model output comes with a cryptographic proof of its training data sources, permanently recorded and independently verifiable.

**CONTEXT** (not spoken -- for presenter reference):
- Related session: Paper on "Efficiently Verifiable Proofs of Data Attribution"
- Technical approaches: Zero-knowledge proofs, blockchain integration
- Key insight: Cryptographic methods enable privacy-preserving attribution verification
- Future direction: Immutable attribution records for full transparency

**TRANSITION:** "This brings us to our final section on security and forensics, where attribution becomes a powerful tool for detecting and preventing misuse..."

---

### [SLIDE 25] Securing the Data Supply Chain
**Time:** ~15s | **Section:** Security & Forensics

**SAY:**
> Moving from evaluation to enforcement, we now enter the critical domain of security and forensics in data attribution. As AI systems become infrastructure, securing the data supply chain isn't just about compliance—it's about maintaining the integrity of the entire AI ecosystem.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The legal stakes couldn't be higher, and recent research reveals troubling gaps in our attribution foundations..."

---

### [SLIDE 26] Theme 8: The Legal Imperative for Robust Attribution
**Time:** ~15s | **Section:** Security & Forensics

**SAY:**
> Zhang and colleagues at NeurIPS 2025 have documented a sobering reality: our saliency methods are fundamentally fragile, especially in long-context reasoning where legal cases often live. This fragility undermines the reliability of input attribution just when we need courtroom-grade evidence. We're seeing a crucial shift from simple membership inference to comprehensive dataset inference—the difference between asking "was this text seen during training?" versus "was this entire dataset used?"

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "The Fragile Truth of Saliency: Improving LLM Input Attribution via Attention Bias Optimization" (Zhang et al., 2025) [NeurIPS 2025]
- Key insight: Saliency methods fail in long-context scenarios, undermining legal reliability

**TRANSITION:** "Let's examine how dataset detection is providing the foundation for legally defensible attribution..."

---

### [SLIDE 27] Dataset Detection: Foundation for Attribution
**Time:** ~1 min | **Section:** Security & Forensics

**SAY:**
> Pratyush Maini's team has developed LLM Dataset Inference methods that can definitively detect whether specific datasets were used during training—not just whether individual samples were memorized. Meanwhile, the EM-MIA work by Gyu-Hwan Kim and colleagues uses expectation maximization to dramatically improve membership inference accuracy. These advances achieve remarkably high precision in detecting copyrighted or sensitive training datasets, providing the legal foundation that attribution claims desperately need. This isn't just academic progress—it's the evidence base that can hold up in court.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "LLM Dataset Inference: Did You Train on My Dataset?" (Pratyush Maini, et al.) [NeurIPS 2025 Workshop]
- Paper: "Detecting Training Data of Large Language Models via Expectation Maximization (EM-MIA)" (Gyu-Hwan Kim, et al.) [NeurIPS 2025]
- Key insight: Dataset-level detection provides stronger legal evidence than sample-level inference

**TRANSITION:** "Building on this foundation, EnTruth takes us into active forensic investigation..."

---

### [SLIDE 28] Theme 11: Unauthorized Data Detection
**Time:** ~1 min | **Section:** Security & Forensics

**SAY:**
> EnTruth represents a new paradigm in AI forensics, providing systematic methods to detect unauthorized dataset usage after the fact. Unlike attribution methods that explain model behavior, EnTruth focuses specifically on identifying copyright violations and data misuse. This forensic capability enables post-hoc verification of training data legitimacy—crucial when dealing with models where the training process wasn't transparent from the start. It's the difference between understanding influence and proving theft.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content focusing on EnTruth forensic methods
- Key insight: Forensic detection complements attribution by focusing on unauthorized usage

**TRANSITION:** "Beyond detecting unauthorized data, we can now fingerprint the very training procedures themselves..."

---

### [SLIDE 29] Model Fingerprinting: Training Seed Attribution
**Time:** ~1 min | **Section:** Security & Forensics

**SAY:**
> Model fingerprinting has evolved to identify specific training seeds from model behavior patterns—imagine being able to determine not just what data was used, but the exact random initialization and training procedure. This level of forensic analysis enables unprecedented model provenance tracking, critical for intellectual property protection and detecting unauthorized model derivatives. When models are stolen or fine-tuned without permission, fingerprinting provides the digital DNA evidence to prove the connection.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content on model fingerprinting techniques
- Key insight: Training seed attribution provides forensic-level model provenance tracking

**TRANSITION:** "The relationship between what models memorize and what we can attribute reveals another crucial forensic dimension..."

---

### [SLIDE 30] Memorization vs Attribution: Complementary Insights
**Time:** ~1 min | **Section:** Security & Forensics

**SAY:**
> Pratyush Maini's probabilistic extraction work reveals a fascinating duality: we can now measure exactly how much training content models memorize and connect this directly to attribution reliability and legal exposure. The sweet spot—or danger zone—lies in training examples that show both high attribution scores and high memorization risk. This creates a powerful framework for data filtering, where we balance attribution utility against memorization liability, essentially quantifying the legal risk of each training sample.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Probabilistic Extraction: Measuring Memorization in LLMs" (Pratyush Maini, et al.) [NeurIPS 2025 Workshop]
- Key insight: High attribution + high memorization = high legal risk

**TRANSITION:** "These insights come together in a comprehensive forensics pipeline that's changing how we think about AI auditing..."

---

### [SLIDE 31] The Forensics Pipeline: From Detection to Verified Attribution
**Time:** ~1 min | **Section:** Security & Forensics

**SAY:**
> We now have the building blocks for a complete forensics pipeline that moves through three critical stages: detecting training data usage, attributing specific influence, and providing verifiable claims. This combines the dataset inference methods from Maini's work with the verifiable proofs framework and EM-MIA's improved detection accuracy. The result is end-to-end transparency that supports both legal proceedings and commercial workflows requiring complete provenance documentation. It's the infrastructure for trustworthy AI in high-stakes applications.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Efficiently Verifiable Proofs of Data Attribution" (NeurIPS 2025 Authors) [NeurIPS 2025]
- Paper: "LLM Dataset Inference: Did You Train on My Dataset?" (Pratyush Maini, et al.) [NeurIPS 2025 Workshop]
- Paper: "Detecting Training Data of Large Language Models via Expectation Maximization (EM-MIA)" (Gyu-Hwan Kim, et al.) [NeurIPS 2025]
- Key insight: Three-stage pipeline enables complete AI auditing workflow

**TRANSITION:** "Complementing detection methods, watermarking provides a proactive verification layer..."

---

### [SLIDE 32] Theme 9: Watermarking for Attribution Verification
**Time:** ~1 min | **Section:** Security & Forensics

**SAY:**
> SAEMark introduces a fascinating approach to attribution verification through personalized watermarking across multiple languages, using sparse autoencoders for controllable watermark injection. Unlike post-hoc attribution methods, watermarks are embedded during training, creating an unforgeable signature that complements traditional attribution techniques. This proactive approach means that future AI systems can be designed with built-in attribution verification, rather than relying solely on forensic analysis after deployment.

**CONTEXT** (not spoken -- for presenter reference):
- Tool: SAEMark (https://github.com/saemark/saemark)
- Key insight: Proactive watermarking complements post-hoc attribution methods

**TRANSITION:** "However, these powerful attribution and detection capabilities come with their own security implications..."

---

### [SLIDE 33] Theme 10: Security Implications of Attribution
**Time:** ~1 min | **Section:** Security & Forensics

**SAY:**
> The same techniques that enable attribution create new attack vectors that we must carefully consider. Membership inference attacks can reveal sensitive information about training data exposure, while dataset inference attacks—ironically, the same methods providing legal evidence—can potentially reconstruct proprietary training sets. This creates a fundamental tension: attribution methods must balance transparency requirements with privacy protection, ensuring that the cure doesn't become worse than the disease.

**CONTEXT** (not spoken -- for presenter reference):
- Related session: "LLM Dataset Inference: Did You Train on My Dataset?"
- Key insight: Attribution techniques create new privacy and security risks

**TRANSITION:** "These security considerations become especially critical as attribution moves from research labs into real-world industry applications..."

---

### [SLIDE 34] Operationalizing Attribution in Industry
**Time:** ~15s | **Section:** Industry Applications

**SAY:**
> Moving from security applications, we now turn to how attribution is being deployed in real industry settings. The gap between research innovations and production systems remains significant, but we're seeing concrete progress in making attribution work at scale for business-critical applications.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with one of the most immediate commercial applications - data valuation workflows."

---

### [SLIDE 35] Theme 3 Impact: Data Valuation Workflows
**Time:** ~1 min | **Section:** Industry Applications

**SAY:**
> Data valuation represents perhaps the most commercially viable attribution application today. Companies are using influence functions to rank training data by marginal utility, enabling targeted dataset pruning and strategic refresh cycles. The work by Choe and colleagues on "What is Your Data Worth to GPT?" demonstrates this at LLM scale, showing how we can quantify contributor value for compensation in data partnerships and marketplaces. Beyond individual sample ranking, we're seeing attribution used to detect low-value or harmful data sources by aggregating influence patterns across domains, creating continuous valuation systems that evolve with both models and datasets.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions (LoGra)" (Sang Keun Choe et al., 2025) [NeurIPS 2025 Poster]
- Key insight: Attribution enables economic models for data partnerships and automated dataset optimization

**TRANSITION:** "This economic framing becomes even more critical when we consider creative domains like music generation."

---

### [SLIDE 36] Theme 5: Creative AI and Music
**Time:** ~15s | **Section:** Industry Applications

**SAY:**
> The music industry presents unique attribution challenges that are driving innovation in both technical methods and legal frameworks. Unlike discrete data like text or images, continuous media like audio makes ground truth attribution inherently difficult, pushing researchers toward unlearning and counterfactual retraining as practical influence estimators.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Large-Scale Training Data Attribution for Music Generative Models via Unlearning" (Woosung Choi et al., 2025) [NeurIPS 2025 Creative AI Workshop]
- Key insight: Continuous media requires different attribution approaches than discrete data

**TRANSITION:** "The urgency here isn't just technical - it's becoming an economic necessity."

---

### [SLIDE 37] Music Attribution Becomes Economic Necessity
**Time:** ~1 min | **Section:** Industry Applications

**SAY:**
> As one industry report notes, "AI-generated music raises questions about authorship, attribution, and compensation" - and these aren't theoretical questions anymore. Platforms hosting AI-generated tracks are facing immediate enforcement pressure, making them natural points for implementing attribution systems. The key insight is connecting attribution outputs directly to royalty splits and takedown dispute resolution - turning technical influence measures into actionable business processes that can handle the scale of modern music platforms.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Large-Scale Training Data Attribution for Music Generative Models via Unlearning" (Woosung Choi et al., 2025) [NeurIPS 2025 Creative AI Workshop]
- Key insight: Attribution becomes foundational infrastructure for creative industry economics

**TRANSITION:** "So how do we actually implement music attribution at scale?"

---

### [SLIDE 38] Music Attribution: Unlearning-Based Method
**Time:** ~1 min | **Section:** Industry Applications

**SAY:**
> The breakthrough from Choi and colleagues demonstrates unlearning as a practical approximation for counterfactual removal without the prohibitive cost of full retraining. Their method measures loss changes on generated audio after unlearning specific training tracks, and they've shown feasibility at scale on roughly 115,000 music samples. Interestingly, their results show that unlearning and similarity-based methods correlate but reveal different influence patterns - suggesting these approaches capture complementary aspects of training data impact.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Large-Scale Training Data Attribution for Music Generative Models via Unlearning" (Woosung Choi et al., 2025) [NeurIPS 2025 Creative AI Workshop]
- Key insight: Unlearning provides scalable approximation with 115k sample validation

**TRANSITION:** "While unlearning provides practical approximations, the gold standard remains counterfactual retraining."

---

### [SLIDE 39] Music Gold Standard: Counterfactual Retraining
**Time:** ~1 min | **Section:** Industry Applications

**SAY:**
> Counterfactual retraining - literally retraining models with and without specific samples - provides the most direct measure of influence on generative model behavior. By comparing outputs from these parallel training runs, we get unambiguous influence measurements. Of course, the computational cost is prohibitive for routine production use, which is precisely why unlearning approximations matter so much. But as a benchmark reference for validating faster methods, counterfactual retraining establishes ground truth that the industry desperately needs.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Large-Scale Training Data Attribution for Music Generative Models via Unlearning" (Woosung Choi et al., 2025) [NeurIPS 2025 Creative AI Workshop]
- Key insight: Computational cost limits production use but provides validation benchmark

**TRANSITION:** "Beyond attribution, we're also seeing interesting work on preventing problematic outputs before they occur."

---

### [SLIDE 40] Memorization Mitigation: Attraction Basin
**Time:** ~1 min | **Section:** Industry Applications

**SAY:**
> This work on diffusion attraction basins represents a proactive approach to the memorization problem. Instead of just detecting when a model has memorized training samples, this technique uses constrained generation within attraction basins to avoid generating memorized content in the first place. It's a perfect complement to attribution - while attribution tells us what happened, attraction basin methods prevent memorization-triggering trajectories during inference. For creative platforms facing compliance requirements, this kind of preventive approach could be just as valuable as post-hoc attribution analysis.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Proactive memorization prevention complements post-hoc attribution

**TRANSITION:** "These technical advances are happening against a backdrop of evolving legal requirements."

---

### [SLIDE 41] Legal Framework: Data Consent and Attribution
**Time:** ~1 min | **Section:** Industry Applications

**SAY:**
> The legal landscape is shifting rapidly around web-scraped datasets and consent mechanisms. Data owners increasingly need technical tools to enforce opt-out decisions, and attribution is becoming the foundation for respecting data ownership rights. This isn't just about compliance - it's about building sustainable relationships between AI companies and content creators. Without robust attribution systems, the entire ecosystem of data partnerships and licensing agreements becomes unworkable at scale.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Attribution enables sustainable creator-platform relationships beyond just compliance

**TRANSITION:** "So what does attribution actually look like in production systems?"

---

### [SLIDE 42] Attribution in Production: Architecture Patterns
**Time:** ~1 min | **Section:** Industry Applications

**SAY:**
> We're seeing consistent patterns emerge for production attribution deployments. The most successful approaches deploy attribution as a microservice alongside model serving infrastructure, combining fast retrieval-based attribution with periodic validation using influence functions. For high-stakes applications, teams are integrating verifiable proofs - building on recent NeurIPS work on efficiently verifiable attribution proofs - to support legal disputes and regulatory compliance. The goal is real-time provenance APIs that can power automated compensation workflows without becoming a bottleneck for model inference.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Efficiently Verifiable Proofs of Data Attribution" (NeurIPS 2025 Authors, 2025) [NeurIPS 2025]
- Key insight: Microservice architecture enables real-time attribution without inference bottlenecks

**TRANSITION:** "This production focus highlights the broader challenge of bridging research and deployment."

---

### [SLIDE 43] Bridging Attribution Research and Production Deployment
**Time:** ~1 min | **Section:** Industry Applications

**SAY:**
> There's still a significant gap between attribution research novelty and production deployment needs. The field is moving toward standardized evaluation through benchmarks while enabling method specialization for different use cases. Success requires supporting diverse stakeholders - researchers need reproducible benchmarks, platforms need scalable infrastructure, creators need fair compensation mechanisms, and regulators need auditable systems. Attribution infrastructure is becoming the foundation for AI transparency and governance more broadly, which means we need solutions that work across all these different requirements.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Attribution infrastructure serves as foundation for broader AI governance

**TRANSITION:** "Looking ahead, we're also seeing attribution move beyond post-hoc analysis toward real-time monitoring."

---

### [SLIDE 44] Real-Time Attribution: Monitoring Alignment During Inference
**Time:** ~1 min | **Section:** Industry Applications

**SAY:**
> Perhaps the most exciting development is using attribution to detect misalignment during the model reasoning process itself. Instead of just analyzing outputs after generation, we can monitor influence patterns during inference and intervene before harmful outputs are produced. This real-time monitoring complements traditional post-hoc attribution analysis, creating systems that are both transparent and actively safe. It represents a fundamental shift from attribution as an audit tool to attribution as an active component of model behavior.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Real-time attribution transforms from audit tool to active safety component

**TRANSITION:** "These production applications point toward the future directions and open challenges that our field must address - which brings us to our final section on future frontiers."

---

### [SLIDE 45] Exploring Theoretical Frontiers
**Time:** ~15s | **Section:** Future Frontiers

**SAY:**
> As we look toward the future of data attribution, several exciting theoretical frontiers are emerging that promise to reshape how we understand influence and responsibility in machine learning. These developments span from fundamental security challenges to entirely new paradigms for thinking about stochastic training processes.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with one of the most pressing challenges - maintaining attribution reliability under adversarial conditions..."

---

### [SLIDE 46] Security: Attribution Under Adversarial Conditions
**Time:** ~1 min | **Section:** Future Frontiers

**SAY:**
> One critical frontier is securing attribution systems against adversarial manipulation. We're seeing breakthrough work on watermarking techniques that can detect when training data has been poisoned, with some methods now providing provable guarantees for attribution robustness against sophisticated attacks. This isn't just an academic exercise - as attribution systems move into production for high-stakes applications like content moderation and financial decision-making, maintaining trust under adversarial conditions becomes absolutely essential for real-world deployment.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Focus on security and robustness guarantees
- Production deployment considerations

**TRANSITION:** "But perhaps the most fundamental theoretical shift comes from reconsidering how randomness affects our attribution calculations..."

---

### [SLIDE 47] Theme 4: Stochasticity and d-TDA
**Time:** ~15s | **Section:** Future Frontiers

**SAY:**
> The breakthrough work by Takeshita and colleagues on distributional training data attribution, or d-TDA, identifies something we've been missing all along - the randomness in initialization and batch sampling isn't noise to ignore, but a crucial variable that fundamentally changes how we should think about influence. Rather than asking "what's the influence of this data point," d-TDA asks "what's the distribution of influences across multiple possible training runs?"

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Distributional Training Data Attribution: What do Influence Functions Sample?" (Shota Takeshita, et al., NeurIPS 2025 Spotlight)
- arXiv: 2506.12965
- Key insight: Stochasticity as fundamental rather than incidental

**TRANSITION:** "This distributional perspective completely reframes our theoretical understanding of influence functions..."

---

### [SLIDE 48] d-TDA: Redefining Influence as Distributional Analysis
**Time:** ~1 min | **Section:** Future Frontiers

**SAY:**
> What's remarkable about the d-TDA framework is that it shows traditional influence functions actually emerge as a limiting case of this broader distributional analysis. This finally removes those restrictive convexity assumptions that never quite made sense for deep learning, and explains why influence methods have been empirically successful despite training on non-convex objectives. By connecting attribution estimates to sampling behavior across stochastic training runs, d-TDA provides the theoretical foundation that the field has been seeking for years.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Distributional Training Data Attribution: What do Influence Functions Sample?" (Shota Takeshita, et al., NeurIPS 2025 Spotlight)
- Key insight: Influence functions as special case of distributional framework
- Theoretical justification for empirical success

**TRANSITION:** "The practical applications of this distributional thinking are already showing impressive results..."

---

### [SLIDE 49] d-TDA Applications: Pruning and Diffusion
**Time:** ~1 min | **Section:** Future Frontiers

**SAY:**
> The d-TDA approach is already improving data pruning decisions by accounting for variance across training runs, leading to more reliable identification of influential examples in vision transformers compared to single-run methods. Perhaps most excitingly, it's enabling attribution analysis for diffusion models where training noise has always been a major challenge. This uncertainty-aware approach means we can finally attach confidence intervals to our attribution claims - crucial for any governance application where we need to know not just what's influential, but how certain we are about that assessment.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Distributional Training Data Attribution: What do Influence Functions Sample?" (Shota Takeshita, et al., NeurIPS 2025 Spotlight)
- Applications: Vision transformers, diffusion models, data pruning
- Key advantage: Uncertainty quantification

**TRANSITION:** "Moving beyond supervised learning, we're also seeing attribution methods extend into entirely new domains..."

---

### [SLIDE 50] Beyond Supervised Learning: RL Attribution
**Time:** ~1 min | **Section:** Future Frontiers

**SAY:**
> Reinforcement learning presents fascinating new challenges for attribution, where we need to track dynamic influence during policy learning and understand which past experiences shaped specific decisions. This temporal attribution becomes critical for safety-critical applications - imagine an autonomous vehicle making a questionable decision, and being able to trace that back to specific training episodes that influenced that behavior. The online nature of RL learning requires completely new theoretical frameworks that can handle the sequential, interactive nature of experience collection.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Application domains: Autonomous systems, robotics
- Challenge: Temporal and sequential nature of RL

**TRANSITION:** "We're also expanding our scope from individual data points to understanding group-level influences..."

---

### [SLIDE 51] Group Attribution: Beyond Individual Data Points
**Time:** ~1 min | **Section:** Future Frontiers

**SAY:**
> Sometimes asking about individual data points misses the forest for the trees. Group Shapley values are providing faithful attribution for entire data clusters and cohorts, which is essential for scenarios like dataset subset valuation or federated learning contexts where participants contribute entire data collections. This group-level perspective is particularly valuable for understanding bias and fairness issues, where the influence of demographic groups or data sources becomes the key question rather than individual examples.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Methods: Group Shapley values
- Applications: Federated learning, bias analysis, dataset valuation

**TRANSITION:** "Perhaps most provocatively, we're developing methods that work in reverse - starting from models and reconstructing their training provenance..."

---

### [SLIDE 52] Forensic Attribution: Reverse-Engineering Training Data
**Time:** ~1 min | **Section:** Future Frontiers

**SAY:**
> Forensic attribution flips the traditional problem on its head - given only black-box access to a deployed model, can we reconstruct evidence of its training provenance? Techniques like palimpsestic inference can detect specific training data in deployed models, while model archaeology aims to reconstruct entire training histories. The legal implications are profound - these methods are already being considered as evidence-gathering tools for copyright disputes, where proving that a model was trained on protected content could determine the outcome of major litigation.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Methods: Palimpsestic inference, model archaeology
- Applications: Copyright disputes, legal evidence

**TRANSITION:** "As we've seen these exciting frontiers emerging, it's time to wrap up with some final thoughts on where this field is heading..."

---

### [SLIDE 53] Key Takeaways
**Time:** ~15s | **Section:** Closing

**SAY:**
> As we wrap up this comprehensive tour of data attribution in 2025, I want to leave you with four critical insights that define where our field stands today. These aren't just academic observations—they represent fundamental shifts in how we understand, implement, and deploy attribution methods in real-world systems.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Summary of major conference themes
- Preparation for final takeaways

**TRANSITION:** "Let me be specific about what NeurIPS 2025 has definitively proven to our community..."

---

### [SLIDE 54] Key Takeaways: What NeurIPS 2025 Proved
**Time:** ~1 min | **Section:** Closing

**SAY:**
> First, we've definitively confirmed that the speed-accuracy tradeoff is collapsing through breakthrough techniques like distillation, task-aligned retrieval, and LoGra projection—Peter Wang's work on fast text-to-image attribution and Weiwei Sun's AirRep system both demonstrate this beautifully. Second, attribution is no longer just a research curiosity—it's evolving into critical economic infrastructure for fair compensation and data valuation at scale. Third, and this is crucial, we must adopt rigorous verification protocols now to prevent compute-rich actors from simply dictating what counts as attribution truth. Finally, our unified benchmarks have shown us that method selection should be task-driven, not based on misleading one-size-fits-all claims that dominated earlier work.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Fast Data Attribution for Text-to-Image Models" (Peter Wang, et al., 2025) [NeurIPS 2025 Poster]
- Paper: "Enhancing Training Data Attribution with Representational Optimization (AirRep)" (Weiwei Sun, et al., 2025) [NeurIPS 2025 Spotlight]
- Key insight: Four major paradigm shifts proven at NeurIPS 2025

**TRANSITION:** "These insights set the stage for the practical considerations and future work that will define our field's next chapter..."

---

### [SLIDE 55] Future Directions: Toward Fair AI Economics
**Time:** ~1 min | **Section:** Uncategorized

**SAY:**
> As we look ahead, the field of data attribution stands at a critical juncture where technical innovation must meet practical deployment needs. The DATE-LM benchmark we've seen today represents just the beginning of what needs to be a comprehensive framework for attribution evaluation. We need standardized reporting that includes uncertainty quantification and verifiable proofs, because in real-world applications, attribution without confidence bounds is like a GPS without accuracy indicators. Perhaps most importantly, as AI systems become increasingly agentic and autonomous, we must integrate attribution directly into multi-step reasoning chains to prevent what I call "provenance drift" - where the source of information gets lost as models chain together multiple inference steps.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "DATE-LM: Benchmarking Data Attribution Evaluation for Large Language Models" (NeurIPS 2025 Authors, 2025) [NeurIPS 2025 Poster]
- Key insight: Current benchmarks are insufficient for real-world deployment needs
- arXiv: 2507.09424
- Focus areas: standardization, agentic systems, creative domains, regulatory compliance

**TRANSITION:** "These future directions point us toward a world where data attribution becomes not just a technical capability, but a cornerstone of responsible AI deployment."

---
