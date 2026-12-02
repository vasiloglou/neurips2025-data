# Presenter Script: Data Markets at NeurIPS 2025

<!--
GENERATED: 2026-02-07T08:46:04.046264
TOPIC: 05_data_markets
GENERATOR: generate_presenter_script.py (Pass 6)
SOURCE_SLIDES: 5_draft_slides_with_images.md
TOTAL_SLIDES: 55
TOTAL_TIME: ~47 min
-->

## Timing Summary

| Section | Slides | Count | Est. Time |
|---------|--------|-------|-----------|
| Executive Summary | 1-1 | 1 | ~1 min 0s |
| Aligning Incentives and Pricing | 2-9 | 8 | ~6 min 30s |
| Scaling Valuation to LLMs | 10-17 | 8 | ~7 min 15s |
| Valuing Distributions and Context | 18-23 | 6 | ~5 min 15s |
| Engineering Trust and Dynamics | 24-30 | 7 | ~6 min 15s |
| Governing Collective Data | 31-36 | 6 | ~5 min 15s |
| Operationalizing Data Markets | 37-44 | 8 | ~7 min 15s |
| Exploring Frontier Applications | 45-51 | 7 | ~6 min 15s |
| Future Outlook | 52-53 | 2 | ~1 min 15s |
| Closing | 54-55 | 2 | ~1 min 15s |
| **Total** | **1-55** | **55** | **~47 min** |

---

### [SLIDE 1] Executive Summary: Sustainable Data Markets
**Time:** ~1 min | **Section:** Executive Summary

**SAY:**
> Today I'm presenting work that tackles one of the most pressing challenges in AI: how do we create fair, sustainable data markets that actually incentivize high-quality contributions? Our research introduces three key innovations that work together - Fairshare pricing that prevents the market collapse we've seen when data contributors aren't fairly compensated, time-aware rewards that recognize early contributors are taking bigger risks, and scalable valuation tools that can attribute value across LLM-scale datasets with over 6,500x efficiency gains. What makes this particularly exciting is that we're not just proposing theoretical frameworks - we've built the computational infrastructure to make fair data markets operational at the scale modern AI demands.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Fairshare: Data Pricing via Data Valuation for Large Language Models" (NeurIPS 2025 Research Team) [NeurIPS 2025 Poster]
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions (LoGra/LogIX)" (NeurIPS 2025 Research Team) [NeurIPS 2025 Poster]
- Key insight: Combining fair pricing theory with scalable valuation infrastructure to create sustainable data markets

**TRANSITION:** "Let me start by explaining why current data markets are fundamentally broken and heading toward collapse..."

---

---

### [SLIDE 2] Agenda
**Time:** ~15s | **Section:** Aligning Incentives and Pricing

**SAY:**
> Today we'll journey through seven interconnected themes that collectively define the emerging landscape of data markets. We'll start with the fundamental challenge of aligning incentives and pricing, then scale up to LLM valuation techniques, before exploring the complex dynamics of trust, governance, and real-world implementation.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's begin with the core challenge that underlies all successful data markets..."

---

### [SLIDE 3] Aligning Incentives and Pricing
**Time:** ~15s | **Section:** Aligning Incentives and Pricing

**SAY:**
> The foundation of any sustainable data market rests on a deceptively simple question: how do we ensure that both data sellers and buyers have strong incentives to participate over the long term? Getting this wrong doesn't just hurt individual transactions—it can collapse entire markets.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "To understand why this matters, let's examine what happens when pricing mechanisms go wrong..."

---

### [SLIDE 4] The Failure of Exploitative Pricing Models
**Time:** ~1 min | **Section:** Aligning Incentives and Pricing

**SAY:**
> Current data markets often operate on exploitative pricing that systematically underpays contributors, particularly those from marginalized communities. This creates a vicious cycle: high-quality data providers exit the market, leaving buyers with degraded datasets that ultimately hurt model performance. What looks like short-term cost savings for buyers actually becomes long-term value destruction, as the quality collapse undermines the very purpose of acquiring training data.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Incentivizing Time-Aware Fairness in Data Sharing" (NeurIPS 2025 Research Team, 2025) [NeurIPS 2025 Poster]
- Key insight: Exploitative pricing creates market collapse through quality degradation

**TRANSITION:** "This diagnosis points us toward a fundamental redesign of how we price data contributions..."

---

### [SLIDE 5] Fairshare: Valuation-Grounded Pricing Mechanism
**Time:** ~1 min | **Section:** Aligning Incentives and Pricing

**SAY:**
> The Fairshare mechanism offers a principled solution by directly linking payments to measurable learning contributions. Instead of arbitrary or exploitative pricing, each data point's price reflects its actual value in improving model performance, using rigorous data valuation techniques. This creates genuine alignment—buyers get better performance per dollar spent, while sellers receive fair compensation that incentivizes continued high-quality participation.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Fairshare: Data Pricing via Data Valuation for Large Language Models" (NeurIPS 2025 Research Team, 2025) [NeurIPS 2025 Poster]
- Related papers: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions (LoGra/LogIX)" (NeurIPS 2025 Research Team, 2025) [NeurIPS 2025 Poster]
- Key insight: Attribution-based pricing creates mutual optimization

**TRANSITION:** "But does this theoretical elegance translate to real-world performance gains?"

---

### [SLIDE 6] Fairshare Results on Complex NLP Tasks
**Time:** ~1 min | **Section:** Aligning Incentives and Pricing

**SAY:**
> The empirical results are compelling: Fairshare simultaneously increases seller earnings and improves buyer performance-per-dollar across demanding tasks like mathematical reasoning, medical diagnosis, and physical reasoning. These aren't toy problems—these are the kinds of complex NLP challenges where data quality genuinely matters for LLM training. The mechanism sustains stable supply of high-quality data while delivering enhanced long-term welfare compared to exploitative baselines.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Fairshare: Data Pricing via Data Valuation for Large Language Models" (NeurIPS 2025 Research Team, 2025) [NeurIPS 2025 Poster]
- Related papers: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions (LoGra/LogIX)" (NeurIPS 2025 Research Team, 2025) [NeurIPS 2025 Poster]
- Key insight: Mutual gains validated on realistic LLM training scenarios

**TRANSITION:** "However, even fair valuation faces a subtle but critical challenge around timing..."

---

### [SLIDE 7] Early Contributors Face Higher Risk
**Time:** ~1 min | **Section:** Aligning Incentives and Pricing

**SAY:**
> Here's a fairness puzzle that pure contribution-based pricing misses: early contributors take on substantially higher risk, joining markets before it's clear whether they'll succeed, while later participants can free-ride on established market signals. When late joiners arrive after target accuracy becomes achievable, they benefit from reduced uncertainty while potentially making equal contributions. This creates a tension between rewarding contribution value and acknowledging the time-based risk differential.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Incentivizing Time-Aware Fairness in Data Sharing" (NeurIPS 2025 Research Team, 2025) [NeurIPS 2025 Poster]
- Key insight: Temporal dynamics create fairness tensions beyond pure contribution measurement

**TRANSITION:** "This insight demands a more sophisticated approach to incentive design..."

---

### [SLIDE 8] Time-Aware Incentive Properties and Constraints
**Time:** ~1 min | **Section:** Aligning Incentives and Pricing

**SAY:**
> Designing time-aware incentives requires balancing competing principles: we need time-based monotonicity so earlier joiners receive meaningfully higher compensation, but we can't break the fundamental fairness link between contribution and reward. The challenge is avoiding naive time weighting that would violate equal-contribution expectations, while still creating sufficient reward gaps to discourage strategic delay. These constraints define a narrow but achievable design space for temporal fairness.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Incentivizing Time-Aware Fairness in Data Sharing" (NeurIPS 2025 Research Team, 2025) [NeurIPS 2025 Poster]
- Key insight: Formal constraints enable principled temporal incentive design

**TRANSITION:** "The solution involves carefully parameterized reward schemes that thread this needle..."

---

### [SLIDE 9] Two Parameterized Time-Aware Reward Schemes
**Time:** ~1 min | **Section:** Aligning Incentives and Pricing

**SAY:**
> The paper introduces two parameterized approaches that simultaneously satisfy all these incentive properties—balancing early participation rewards against contribution-based fairness through tunable parameters. These schemes stabilize supply even when data value shifts over time and participation is sequential, creating sustainable markets that recognize both contribution quality and timing risk. This framework provides the theoretical foundation for markets that can adapt to dynamic, real-world conditions.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Incentivizing Time-Aware Fairness in Data Sharing" (NeurIPS 2025 Research Team, 2025) [NeurIPS 2025 Poster]
- Key insight: Parameterized schemes enable flexible temporal fairness implementation

**TRANSITION:** "With these incentive foundations established, our next challenge is scaling these valuation techniques to the massive computational demands of modern LLMs..."

---

### [SLIDE 10] Scaling Valuation to LLMs
**Time:** ~15s | **Section:** Scaling Valuation to LLMs

**SAY:**
> Now that we've established the economic foundations, let's tackle the elephant in the room: how do we actually make data valuation work at the scale of modern language models? This isn't just a theoretical challenge—it's a computational reality check that determines whether data markets can exist in practice.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Bridge from incentive alignment to computational scalability
- Sets up technical deep dive into Shapley valuation methods

**TRANSITION:** "Our starting point is the gold standard of fair allocation: Shapley values..."

---

### [SLIDE 11] Shapley Value as Allocation Baseline
**Time:** ~1 min | **Section:** Scaling Valuation to LLMs

**SAY:**
> The Shapley value gives us something precious in data markets: a principled way to divide the gains from machine learning fairly among all contributors. Originally from cooperative game theory, Ghorbani and Zou's 2019 work showed how to apply this to data valuation by computing each dataset's average marginal contribution across all possible subsets. Even when we can't compute exact Shapley values—which we'll see is almost always—this framework gives us a clear target for what fair attribution should look like.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Data Shapley: Equitable Valuation of Data for Machine Learning" (Amirata Ghorbani, James Zou, 2019) [ICML 2019]
- arXiv: https://arxiv.org/abs/1904.02868
- Foundational work for multiple NeurIPS 2025 extensions
- Key insight: Provides mathematically principled foundation for fair data attribution

**TRANSITION:** "What makes Shapley values so compelling are their mathematical guarantees..."

---

### [SLIDE 12] Shapley Axioms That Markets Care About
**Time:** ~1 min | **Section:** Scaling Valuation to LLMs

**SAY:**
> These aren't just abstract mathematical properties—they're the pillars that make data markets trustworthy. Efficiency ensures every dollar of value created gets distributed, so there's no money left on the table. Symmetry means if two contributors provide equally valuable data, they get paid equally—no favoritism. The null-player principle is crucial: if your data doesn't help or actually hurts the model, you get nothing. And additivity means the valuation behaves predictably when we combine datasets or tasks, which is essential for market operators managing complex multi-source deals.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Data Shapley: Equitable Valuation of Data for Machine Learning" (Amirata Ghorbani, James Zou, 2019) [ICML 2019]
- Core mathematical axioms: efficiency, symmetry, null-player, additivity
- Key insight: Axioms translate directly to market fairness requirements

**TRANSITION:** "But here's the catch that kept data markets theoretical for so long..."

---

### [SLIDE 13] The Scalability Bottleneck: Shapley's Computational Cost
**Time:** ~1 min | **Section:** Scaling Valuation to LLMs

**SAY:**
> Exact Shapley computation requires evaluating every possible subset of your data—that's 2 to the n combinations. For a dataset with just 50 examples, you're looking at over a quadrillion subsets. For the billion-token datasets we use to train LLMs, exact computation is literally impossible. This is why data markets remained academic until recently: the math was beautiful, but the computation was intractable. The breakthrough came from treating Shapley as a target to approximate, not a computation to complete exactly.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Data Shapley: Equitable Valuation of Data for Machine Learning" (Amirata Ghorbani, James Zou, 2019) [ICML 2019]
- Computational complexity: exponential in dataset size
- Key insight: Approximation strategies become necessary, not optional, at scale

**TRANSITION:** "The solution lies in influence functions and clever gradient-based approximations..."

---

### [SLIDE 14] Scaling Data Valuation to LLMs
**Time:** ~1 min | **Section:** Scaling Valuation to LLMs

**SAY:**
> Influence functions offer a gradient-based path forward—instead of retraining on exponentially many subsets, we can estimate how each training example would change the model through gradient computations. But even this hits scaling walls with LLMs. The LoGra method introduced this year uses gradient projection to make influence computation feasible on models like GPT, reducing both memory requirements and computation time. This isn't just an engineering optimization—the projection is theoretically grounded, which matters when these valuations determine real payments.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions (LoGra/LogIX)" (NeurIPS 2025 Research Team) [NeurIPS 2025]
- arXiv: https://arxiv.org/abs/2405.13954
- Key insight: Gradient projection enables practical influence function computation at LLM scale

**TRANSITION:** "But even our mathematical foundations need updating for real-world data..."

---

### [SLIDE 15] Asymmetric Data Shapley: Structure-Aware Valuation
**Time:** ~1 min | **Section:** Scaling Valuation to LLMs

**SAY:**
> Traditional Shapley values assume all data points are interchangeable players—but real datasets have structure. Some examples are duplicates, others are part of coherent sequences, and many exhibit complex dependencies. Asymmetric Data Shapley recognizes these relationships, moving beyond the symmetry axiom to handle heterogeneous contributors more fairly. This matters enormously in practice: without structure-awareness, you might severely undervalue a contributor who provides perfectly complementary data, or overpay for redundant information.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Asymmetric Data Shapley: Incorporating Structural Dependencies" (NeurIPS 2025 Research Team) [NeurIPS 2025]
- arXiv: https://arxiv.org/abs/2411.00388
- Key insight: Challenges symmetry axiom to handle real-world data dependencies

**TRANSITION:** "Making these methods practical requires more than just theoretical advances..."

---

### [SLIDE 16] LogIX: Utilizing Training Gradients for Efficient Valuation
**Time:** ~1 min | **Section:** Scaling Valuation to LLMs

**SAY:**
> LogIX transforms data valuation from a bespoke research procedure into something you can integrate into existing training workflows with minimal code changes. This dramatically lowers adoption barriers—market operators don't need specialized expertise to run continuous valuations, and the attribution becomes a routine capability rather than a one-off analysis. When disputes arise or pricing needs updating, the infrastructure is already there to provide standardized, repeatable answers.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions (LoGra/LogIX)" (NeurIPS 2025 Research Team) [NeurIPS 2025]
- Focus on practical integration and workflow optimization
- Key insight: Reduces valuation from research artifact to routine capability

**TRANSITION:** "The performance numbers show this isn't just theoretical progress..."

---

### [SLIDE 17] LoGra/LogIX Performance and Scale Metrics
**Time:** ~1 min | **Section:** Scaling Valuation to LLMs

**SAY:**
> These aren't incremental improvements—we're talking about 6,500 times faster throughput and 5x memory reduction compared to naive influence function approaches. This enables valuation on Llama3-8B with billion-token datasets, which crosses the threshold into practical utility for real data markets. More importantly, the efficiency enables the recurring audits that markets need: regular pricing updates, ongoing seller payments, and continuous quality control. We've moved from proof-of-concept to production-ready infrastructure.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions (LoGra/LogIX)" (NeurIPS 2025 Research Team) [NeurIPS 2025]
- Specific metrics: 6,500x throughput, 5x memory reduction, Llama3-8B scale
- Key insight: Performance enables operational deployment, not just research validation

**TRANSITION:** "But individual data points aren't the only thing we need to value—let's explore how to evaluate entire distributions and contextual factors..."

---

### [SLIDE 18] Valuing Distributions and Context
**Time:** ~15s | **Section:** Valuing Distributions and Context

**SAY:**
> Now we move from scaling challenges to a fundamental shift in how we think about data valuation. Instead of pricing individual datasets, we're seeing the field evolve toward valuing the underlying distributions and the contextual role data plays in different systems.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "This shift starts with recognizing that buyers rarely see complete datasets before purchase..."

---

### [SLIDE 19] Value Distributions, Not Datasets
**Time:** ~1 min | **Section:** Valuing Distributions and Context

**SAY:**
> The key insight here is that data markets operate under information asymmetry - buyers typically only see small preview samples before making procurement decisions. Recent work from NeurIPS 2024 on Data Distribution Valuation tackles this head-on by shifting focus from valuing discrete datasets to valuing their generating distributions. This enables meaningful vendor comparisons even when you only have access to limited preview data, which is exactly how real procurement workflows actually operate in practice.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Data Distribution Valuation" (NeurIPS 2024, foundational for 2025 work) [NeurIPS 2024]
- GitHub: https://github.com/XinyiYS/Data_Distribution_Valuation
- Key insight: Enables vendor comparison from preview samples rather than full datasets

**TRANSITION:** "The technical foundation for this approach relies on measuring distributional divergence..."

---

### [SLIDE 20] MMD-Based Vendor Comparison from Previews
**Time:** ~1 min | **Section:** Valuing Distributions and Context

**SAY:**
> The technical breakthrough comes from applying Maximum Mean Discrepancy to quantify how distributional differences impact downstream utility. Using the Huber characterization, researchers can formalize heterogeneity assumptions and derive actionable vendor selection policies. What's particularly elegant is that this works with just preview data - you don't need full dataset access, which dramatically improves privacy and reduces the barrier to market participation.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Data Distribution Valuation" (NeurIPS 2024, foundational for 2025 work) [NeurIPS 2024]
- GitHub: https://github.com/XinyiYS/Data_Distribution_Valuation
- Key insight: MMD enables vendor comparison without full data transfer

**TRANSITION:** "Another approach to scalable valuation sidesteps expensive retraining entirely..."

---

### [SLIDE 21] Compression-Based Data Valuation: Beyond Shapley
**Time:** ~1 min | **Section:** Valuing Distributions and Context

**SAY:**
> Compression-based valuation, presented at this year's NeurIPS workshop on data privacy, offers a completely different angle. Instead of expensive model retraining, you measure data uniqueness through compression algorithms - essentially asking how many "bits" of information each data source contributes. This scales beautifully because compression is computationally cheap, and it provides interpretable attribution through compression ratios, making it perfect for real-time valuation in streaming data markets.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Compression-Based Data Valuation for Attribution" (Pratyush et al.) [NeurIPS 2025 Workshop (Data Privacy, Memorization & Legal Implications)]
- Key insight: Uses compression ratios to measure data uniqueness without model retraining

**TRANSITION:** "But valuation isn't just about training data - it's also transforming how we think about context selection..."

---

### [SLIDE 22] Data Selection for Retrieval Systems
**Time:** ~1 min | **Section:** Valuing Distributions and Context

**SAY:**
> This creates an entirely new valuation paradigm beyond dataset pricing. In retrieval-augmented generation systems, data value manifests through retrieval effectiveness rather than training contribution. Influence functions can guide optimal context selection, essentially creating a live market for contextual information where the value proposition is immediate utility rather than long-term model improvement.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Data value in RAG systems differs from training data value

**TRANSITION:** "Let's look at how these distribution-based approaches perform in practice..."

---

### [SLIDE 23] Distribution Valuation: Demonstrated Use Cases
**Time:** ~1 min | **Section:** Valuing Distributions and Context

**SAY:**
> The empirical validation is compelling across high-stakes domains. The distribution valuation approach has been demonstrated on network intrusion detection and credit card fraud detection - exactly the kind of shifting, imbalanced data environments where traditional valuation methods struggle. What's particularly impressive is the sample efficiency gains: by working with preview samples rather than requiring full data transfers, you can make effective procurement decisions with orders of magnitude less data movement.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Data Distribution Valuation" (NeurIPS 2024, foundational for 2025 work) [NeurIPS 2024]
- Key insight: Validated on network intrusion and fraud detection with improved sample efficiency

**TRANSITION:** "Of course, having sophisticated valuation methods means nothing if participants don't trust the market mechanisms themselves..."

---

### [SLIDE 24] Engineering Trust and Dynamics
**Time:** ~15s | **Section:** Engineering Trust and Dynamics

**SAY:**
> Now that we understand how to value data in context, we face a fundamental challenge: how do we build trust in these markets? Without trust between buyers and sellers, even the most sophisticated valuation methods will fail to create functioning marketplaces.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start by examining what each type of participant needs to feel confident in these transactions..."

---

### [SLIDE 25] Foundations of Market Trust: Participant Requirements
**Time:** ~1 min | **Section:** Engineering Trust and Dynamics

**SAY:**
> Trust in data markets requires addressing the distinct needs of buyers and sellers simultaneously. Buyers need assurance about data quality through verifiable signals and reproducible evaluation artifacts, while sellers need attribution trails that guarantee proper payment and dispute resolution. The key insight here is that transaction integrity depends on auditable records that link data access directly to valuation outcomes, creating a paper trail that benefits everyone involved.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "While these requirements seem straightforward, implementing them at scale requires sophisticated cryptographic approaches..."

---

### [SLIDE 26] Cryptographic Trust: Verifiable Data Attribution
**Time:** ~1 min | **Section:** Engineering Trust and Dynamics

**SAY:**
> Zero-knowledge proofs represent a breakthrough for data market trust, allowing us to verify data contributions without revealing sensitive content or proprietary model details. This eliminates the need for trusted third parties entirely—a crucial advantage when dealing with valuable datasets. Recent advances in efficient proof systems now make this approach practical even for large datasets and complex ML pipelines, fundamentally changing what's possible in secure data exchange.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Beyond cryptographic guarantees, we also need statistical foundations to ensure participants share data truthfully..."

---

### [SLIDE 27] Statistical Foundations for Truthful Data Sharing
**Time:** ~1 min | **Section:** Engineering Trust and Dynamics

**SAY:**
> The Cramér-von Mises test provides the statistical rigor needed to detect when participants try to manipulate data quality—giving us mathematical tools to enforce honest behavior. What's particularly exciting is how this bridges classical statistics with modern mechanism design, providing theoretical guarantees for incentive compatibility that ensure participants benefit more from truthful sharing than from gaming the system.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "These statistical foundations enable us to design smarter auction mechanisms that leverage machine learning predictions..."

---

### [SLIDE 28] Prediction-Enhanced Auction Mechanisms
**Time:** ~1 min | **Section:** Engineering Trust and Dynamics

**SAY:**
> Machine learning can dramatically improve auction efficiency in data procurement by predicting bidder behavior and market conditions. The frugality improvements we've observed reduce unnecessary payments while maintaining strong participation incentives. Interestingly, insights from facility location problems directly apply here, helping us design distributed marketplaces that minimize transaction costs and maximize accessibility for participants across different geographic regions.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "From the buyer's perspective, these sophisticated auctions require equally sophisticated bidding strategies..."

---

### [SLIDE 29] Buyer Strategy Optimization in Data Auctions
**Time:** ~1 min | **Section:** Engineering Trust and Dynamics

**SAY:**
> Reinforcement learning-based bidding strategies are proving highly effective for data consumers, particularly in federated learning contexts where auction mechanisms have immediate practical applications. These RL agents can dynamically adapt their strategies based on changing market conditions and competitor behavior, leading to significantly better outcomes for buyers who would otherwise struggle with the complexity of multi-round data auctions.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The presence of multiple sophisticated buyers creates interesting market dynamics that benefit everyone..."

---

### [SLIDE 30] Market Liquidity Effects: Multi-Buyer Dynamics
**Time:** ~1 min | **Section:** Engineering Trust and Dynamics

**SAY:**
> When multiple buyers compete for data, we see positive externalities emerge through enhanced learning opportunities and improved price discovery. Market thickness reduces information asymmetries between participants, while online mechanisms can leverage buyer diversity to improve overall efficiency. This creates a virtuous cycle where more participants lead to better value realization for everyone—a key insight for scaling these markets beyond small pilot programs.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "While engineering trust and market dynamics is crucial, we also need robust governance frameworks to manage collective data resources effectively..."

---

### [SLIDE 31] Governing Collective Data
**Time:** ~15s | **Section:** Governing Collective Data

**SAY:**
> So far we've explored individual incentives and trust mechanisms, but the reality is that most valuable data today is inherently collective. When communities, workers, or creators contribute data together, we need governance frameworks that go beyond bilateral contracts to address group decision-making, shared ownership, and collective bargaining power.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Transition from individual to collective data governance
- Sets up legal, worker, and community perspectives

**TRANSITION:** "Let's start with the legal landscape that's reshaping how we think about collective data rights..."

---

### [SLIDE 32] Legal Context: Copyright Risks and Market Harm
**Time:** ~1 min | **Section:** Governing Collective Data

**SAY:**
> The legal foundation for collective data governance is rapidly evolving, particularly around copyright. Feder Cooper and Gratz's analysis shows that courts are increasingly focused on market harm rather than direct copying - when AI systems flood markets with generated content that displaces human creators, that's actionable harm even without traditional infringement. Meanwhile, Zainab Tufekci's keynote highlighted what she calls "incentive collapse" - when creators can't monetize their work because AI undercuts demand, they simply stop creating publicly, which ultimately impoverishes the data ecosystem for everyone.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Copyright and Market Harm in Generative AI" (A. Feder Cooper, Joe Gratz, 2025) [NeurIPS 2025 Workshop on Data Privacy, Memorization & Legal Implications]
- Paper: "The Incentive Collapse: Copyright in the Age of GenAI" (Zainab Tufekci, 2025) [NeurIPS 2025 Keynote]
- Key insight: Legal frameworks must balance fair use with creator compensation to prevent market collapse

**TRANSITION:** "This legal context is particularly urgent for gig workers, who generate massive amounts of valuable behavioral data but have little control over it..."

---

### [SLIDE 33] Worker-Centric Data Collection for Gig Economy
**Time:** ~1 min | **Section:** Governing Collective Data

**SAY:**
> Saif Savage's work on worker-centric data collection demonstrates how gig workers can flip the power dynamic by collecting their own performance and behavioral data. Instead of platforms having monopoly control over algorithmic decision-making data, workers build their own accountability systems and create alternative revenue streams. This isn't just about privacy - it's about economic power, giving workers ownership of the very data that determines their algorithmic treatment and compensation.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Worker-Centric Data Collection for Gig Economy Accountability" (Saif Savage, 2025) [NeurIPS 2025 Workshop on AI for Collective Action for Workers]
- Key insight: Worker data ownership shifts power dynamics and enables accountability
- Related to labor organizing and platform accountability

**TRANSITION:** "But individual worker action alone isn't enough - we need frameworks for how multiple communities can make collective decisions about data sharing..."

---

### [SLIDE 34] Multi-Community Collective Data Decisions
**Time:** ~1 min | **Section:** Governing Collective Data

**SAY:**
> The Algorithmic Collective Action workshop revealed that real-world data decisions happen across heterogeneous communities with different domains, styles, and contribution goals. Aivodji and colleagues introduced "conscious data contribution" - where users leverage data portability rights to intentionally decide what to share and where. This shifts us from thinking about passive data extraction to active community strategy, where groups can collectively bargain by moving their data and choosing their participation based on aligned values.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Conscious Data Contribution: A Framework for Ethical Data Migration" (Ulrich Aivodji et al., 2025) [NeurIPS 2025 Workshop Panel]
- Workshop: Algorithmic Collective Action (NeurIPS 2025)
- Key insight: Data portability enables strategic community-level decision making

**TRANSITION:** "The surprising finding is that this kind of cooperation actually benefits even purely self-interested communities..."

---

### [SLIDE 35] When Cooperation Benefits Self-Interested Communities
**Time:** ~1 min | **Section:** Governing Collective Data

**SAY:**
> The game-theoretic analysis from the Algorithmic Collective Action workshop showed something counterintuitive - all reference communities experienced positive benefits when collaborating with other communities, even when acting purely in self-interest. Joint distillation across diverse datasets improved outcomes without requiring any altruistic assumptions. This suggests that market designs can create win-win scenarios where communities benefit from sharing interoperable datasets, as long as the incentive structures correctly align self-interest with collective benefit.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Algorithmic Collective Action (Workshop Proceedings)" (Multiple contributors, 2025) [NeurIPS 2025 Workshop]
- Key insight: Cooperation emerges naturally when incentives align, even under pure self-interest
- Game-theoretic foundations for multi-community data markets

**TRANSITION:** "These insights point toward specific design principles for governing collective data action..."

---

### [SLIDE 36] Design Implications: Governance for Collective Action
**Time:** ~1 min | **Section:** Governing Collective Data

**SAY:**
> Translating these insights into practice requires four key governance mechanisms. First, group-based contracts that support community-level consent and withdrawal rights, not just individual permissions. Second, internal allocation mechanisms that distribute rewards across community members using principled valuation methods. Third, technical interoperability that enables cross-community collaboration while preserving attribution and provenance. And finally, anti-free-riding mechanisms that link access privileges to either reciprocal contribution or negotiated compensation, ensuring sustainable participation incentives.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Algorithmic Collective Action (Workshop Proceedings)" (Multiple contributors, 2025) [NeurIPS 2025 Workshop]
- Key insight: Collective data governance requires new contract structures, allocation rules, and technical infrastructure
- Design principles for scalable community data markets

**TRANSITION:** "With these governance frameworks in mind, let's turn to the practical question of how to operationalize data markets in real systems..."

---

### [SLIDE 37] Operationalizing Data Markets
**Time:** ~15s | **Section:** Operationalizing Data Markets

**SAY:**
> Now that we've explored the governance of collective data, let's turn to the practical challenge of actually building and operating data markets. This means moving from theory to implementation - creating real systems that participants can use today.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start by examining the fundamental business models available in the data economy..."

---

### [SLIDE 38] Value Creation Options in Data Economy
**Time:** ~1 min | **Section:** Operationalizing Data Markets

**SAY:**
> Organizations entering the data economy face four primary value creation strategies. You can build platforms that facilitate recurring transactions through marketplaces and APIs - think of this as the "Airbnb for data" model. Alternatively, you can develop proprietary datasets or models as defensible assets that competitors can't easily replicate. Many companies are finding success in the tools and services layer, providing annotation, curation, and infrastructure that enables markets to function. Finally, there's the product approach - packaging curated datasets with measurable quality metrics and clear provenance signals.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Business model framework for data markets
- Platform vs. asset vs. tooling strategies

**TRANSITION:** "Once you've chosen your value creation model, the critical question becomes how to actually capture that value..."

---

### [SLIDE 39] Value Capture Mechanisms for Data Markets
**Time:** ~1 min | **Section:** Operationalizing Data Markets

**SAY:**
> Value capture in data markets operates differently than traditional software licensing. You can monetize through sophisticated licensing that defines not just access rights but specific usage constraints - crucial when the same dataset might train competing models. Platform operators often charge commission fees for matchmaking, escrow services, and compliance monitoring. Increasingly, we're seeing performance-based models where payments are tied to measurable improvements in model accuracy or efficiency. Subscription models work well for evolving datasets that require ongoing maintenance and updates, while vertical integration - controlling the entire stack from data to application - can maximize capture but requires significant investment.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Revenue model frameworks for data markets
- Performance-based compensation mechanisms

**TRANSITION:** "These value capture mechanisms need to align with your overall data strategy across the entire AI stack..."

---

### [SLIDE 40] Data Strategy: Interplay of Data-Model-App
**Time:** ~1 min | **Section:** Operationalizing Data Markets

**SAY:**
> The most successful data strategies recognize that competitive advantage emerges from the interplay between data, models, and applications - not from optimizing any single layer in isolation. As foundation models become increasingly commoditized, proprietary data often becomes the key differentiator. The strategic question is where defensibility and switching costs are strongest in your particular market. Your market design should align with your product goals: if you're accelerating research, you need different incentives than if you're building enterprise tooling or consumer platforms.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Strategic framework for data-model-application stack
- Competitive positioning in AI markets

**TRANSITION:** "Implementing these strategies requires robust infrastructure for dataset management and discovery..."

---

### [SLIDE 41] Standardized Dataset Infrastructure Needs
**Time:** ~1 min | **Section:** Operationalizing Data Markets

**SAY:**
> Effective data markets depend on standardized infrastructure that solves practical operational challenges. We need hosting platforms that provide secure access and long-term availability guarantees - nobody wants to build on datasets that might disappear. Machine-readable metadata enables automated discovery and compliance checking, reducing friction for both buyers and sellers. Automated review tools can enforce quality standards and documentation requirements at scale. Perhaps most importantly, reproducibility tooling helps verify benchmark claims and maintain dataset integrity over time, building the trust essential for market function.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Infrastructure requirements for data markets
- Quality assurance and compliance mechanisms

**TRANSITION:** "These infrastructure pieces come together in what we call our market design blueprint..."

---

### [SLIDE 42] Market Design Blueprint: End-to-End Workflow
**Time:** ~1 min | **Section:** Operationalizing Data Markets

**SAY:**
> Our end-to-end workflow starts with ingesting datasets into standardized hosting with comprehensive metadata and automated quality checks. The breakthrough is using distribution valuation to evaluate vendors before purchase - you can assess data value from previews without exposing your full procurement budget or requirements. Once you've made purchases, scalable attribution using LogIX enables Fairshare-style pricing that fairly compensates contributors based on their actual impact. Time-aware reward modifiers ensure that early contributors, who take higher risks, receive appropriate compensation for enabling the entire ecosystem.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Fairshare: Data Pricing via Data Valuation for Large Language Models" (NeurIPS 2025 Research Team) [NeurIPS 2025 Poster] https://arxiv.org/abs/2502.00198
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions (LoGra/LogIX)" (NeurIPS 2025 Research Team) [NeurIPS 2025 Poster] https://openreview.net/forum?id=xeFZUrJSH7
- End-to-end technical implementation

**TRANSITION:** "For market operators, this translates into specific policies and mechanisms that need to be implemented..."

---

### [SLIDE 43] Operator Checklist: Policies and Mechanisms
**Time:** ~1 min | **Section:** Operationalizing Data Markets

**SAY:**
> Market operators need concrete policies to ensure fair and transparent operations. This means implementing valuation-based pricing with clear audit trails and regular recalculation schedules - participants need to understand and trust how prices are determined. Preview and sampling policies must balance enabling distribution valuation with preventing data leakage. Publishing time-aware reward parameters upfront prevents strategic delay behavior where participants might game the timing of their contributions. For community-contributed data, you need coalition tooling that handles consent management, data portability, and transparent governance of payouts.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Fairshare: Data Pricing via Data Valuation for Large Language Models" (NeurIPS 2025 Research Team) [NeurIPS 2025 Poster]
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions (LoGra/LogIX)" (NeurIPS 2025 Research Team) [NeurIPS 2025 Poster]
- Operational governance frameworks

**TRANSITION:** "Finally, let's consider practical guidance for the actual market participants - both sellers and buyers..."

---

### [SLIDE 44] Participant Guidance: Sellers and Buyers
**Time:** ~1 min | **Section:** Operationalizing Data Markets

**SAY:**
> For data sellers, the key is quantifying your contribution using Shapley-like valuations or influence-based signals to strengthen your negotiation position - you want concrete evidence of your data's impact. Timing matters: early contributions carry higher risk but also higher reward potential. Buyers should leverage distribution valuation from previews to compare vendors before committing procurement budgets - this prevents expensive mistakes and enables more informed purchasing decisions. Both sides benefit from adopting scalable valuation pipelines that can monitor data degradation and changing market conditions over time.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Data Shapley: Equitable Valuation of Data for Machine Learning" (Amirata Ghorbani, James Zou) [ICML 2019] https://arxiv.org/abs/1904.02868
- Paper: "Data Distribution Valuation" (NeurIPS 2024) https://github.com/XinyiYS/Data_Distribution_Valuation
- Strategic guidance for market participants

**TRANSITION:** "These operational frameworks enable us to move beyond current data markets into exploring truly frontier applications of these principles..."

---

### [SLIDE 45] Exploring Frontier Applications
**Time:** ~15s | **Section:** Exploring Frontier Applications

**SAY:**
> Now that we've covered the operational foundations of data markets, let's explore some cutting-edge applications that are already being deployed in industry and emerging from this year's research. These examples showcase how data market principles are solving real problems across diverse domains, from Amazon's logistics networks to mathematical proof verification.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with one of the most impressive industrial deployments we heard about this week..."

---

### [SLIDE 46] Industrial Dynamic Pricing: Amazon's RL-Driven Approach
**Time:** ~1 min | **Section:** Exploring Frontier Applications

**SAY:**
> Amazon presented their internal marketplace for middle mile transportation, where they coordinate 60,000 small carriers using reinforcement learning-driven pricing. This isn't theoretical – it's handling real-time pricing optimization across multiple dimensions including capacity constraints, demand fluctuations, and route logistics. The system demonstrates how data markets can achieve operational scale while balancing utilization efficiency with revenue optimization, essentially creating a dynamic auction for trucking capacity that responds to market conditions in real-time.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Amazon's Middle Mile Transportation: RL-Driven Dynamic Pricing" (Phil Kaminsky et al., 2025) [NeurIPS 2025 Industrial Talk (ML x OR Workshop)]
- Key insight: Massive internal marketplace coordinating 60,000+ carriers with RL-based pricing
- Workshop/session: ML x OR Workshop (Speaker: Phil Kaminsky et al.)

**TRANSITION:** "Moving from logistics to creative industries, we see entirely different challenges around data attribution..."

---

### [SLIDE 47] Sector-Specific Implementation: Creative Industries
**Time:** ~1 min | **Section:** Exploring Frontier Applications

**SAY:**
> Creative content markets present unique challenges for data valuation, particularly around attribution mechanisms that must track both the original generation of content and its derivative use in training datasets. As we move beyond the traditional streaming era, new business models are emerging that require sophisticated approaches to capturing data value for content creators. The key insight from recent AI agent architecture research is that we need systems that can balance creative autonomy with fair compensation – ensuring that creators whose work contributes to training data receive appropriate recognition and remuneration.

**CONTEXT** (not spoken -- for presenter reference):
- Related papers: AI agent architectures research (arXiv:2307.15818)
- Key insight: Attribution mechanisms must handle both generation and derivative use
- Related sessions: MMU-RAGent competition, AI4NextG workshop

**TRANSITION:** "Sometimes the most effective incentives aren't monetary at all, as we learned from evaluation market research..."

---

### [SLIDE 48] Non-Monetary Incentives in AI Evaluation Markets
**Time:** ~1 min | **Section:** Exploring Frontier Applications

**SAY:**
> Tiana Cernak's research revealed a counter-intuitive finding: traditional cash-for-labeling models actually fail with high-quality evaluators because experts value their time too highly for typical payment rates. Instead, reputation-based systems using recognition, attribution, and community status can create sustainable evaluation markets when monetary budgets are constrained. This approach leverages career and academic advancement incentives to motivate high-quality evaluation contributions, essentially creating a prestige economy around AI evaluation work.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Non-Monetary Incentives in AI Evaluation Markets" (Tiana Cernak, 2025) [NeurIPS 2025 Workshop (Incentives and Collective Action in AI Evaluation)]
- Key insight: Cash-for-labeling fails with experts; prestige-based systems work better
- Workshop/session: Incentives and Collective Action in AI Evaluation (Speaker: Tiana Cernak)

**TRANSITION:** "For even more specialized domains like formal verification, bounty markets are creating new possibilities..."

---

### [SLIDE 49] VeriLib: Verification Bounties for Formal Proofs
**Time:** ~1 min | **Section:** Exploring Frontier Applications

**SAY:**
> Max Tegmark's team introduced VeriLib, which creates a global marketplace for mathematical truth through verification bounties. The key innovation is using machine-checkable specifications that allow the platform to automatically validate proof submissions and instantly pay contributors worldwide. This approach is scaling formal methods through crowdsourced verification while maintaining quality through economic incentives, effectively bridging the gap between academic formal verification research and commercial reliability requirements.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "VeriLib: Verification Bounties for Formal Proofs" (Max Tegmark et al., 2025) [NeurIPS 2025 Workshop (MATH-AI)]
- Key insight: Machine-checkable proofs enable instant automated verification and payment
- Workshop/session: MATH-AI Workshop (Speaker: Max Tegmark et al.)

**TRANSITION:** "Understanding the true economics of quality evaluation requires examining the hidden costs of benchmark creation..."

---

### [SLIDE 50] Benchmark Creation Economics: The Hidden Costs
**Time:** ~1 min | **Section:** Exploring Frontier Applications

**SAY:**
> Deepak Nathani provided concrete numbers that shocked many of us: the GPQA benchmark with just 546 questions cost approximately $120,000 to create, valuing expert labor at around $200 per question. This research documents the true costs including expert time, annotation quality control, and ongoing maintenance expenses that are typically invisible in academic settings. The work establishes frameworks for sustainable funding models and incentive systems that encourage rigorous evaluation rather than metric gaming – a critical foundation for trustworthy AI assessment.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Benchmark Creation Economics: The Cost of Truth" (Deepak Nathani, 2025) [NeurIPS 2025 Workshop (Automating Algorithmic Discovery for AI Research)]
- Key insight: GPQA benchmark cost ~$120K for 546 questions (~$200/question)
- Workshop/session: Automating Algorithmic Discovery for AI Research (Speaker: Deepak Nathani)

**TRANSITION:** "Finally, let's look at how energy considerations are reshaping compute markets themselves..."

---

### [SLIDE 51] Energy-Aware Pricing: Power-Based GPU Markets
**Time:** ~1 min | **Section:** Exploring Frontier Applications

**SAY:**
> An industry panel including Tejas proposed a fundamental shift in cloud computing: pricing GPU hours based on power budget requests rather than just time. This approach would incentivize users to optimize for "performance per watt," naturally aligning economic incentives with sustainability goals through market mechanisms rather than requiring regulatory intervention. The system enables carbon-aware scheduling by differentially pricing renewable versus grid energy, creating a market-driven path toward more sustainable AI development.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Power-Based GPU Pricing for Energy Efficiency" (Industry Panel including Tejas, 2025) [NeurIPS 2025 Workshop (Energy and Power as First-Class ML Design Metrics)]
- Key insight: Power-based pricing incentivizes performance-per-watt optimization
- Workshop/session: Energy and Power as First-Class ML Design Metrics (Speaker: Tejas, Cooper Ellsworth, Bhargava Gopireddy, and others)

**TRANSITION:** "These frontier applications point toward exciting possibilities, but also raise important questions about the future direction of data markets..."

---

### [SLIDE 52] Future Outlook
**Time:** ~15s | **Section:** Future Outlook

**SAY:**
> So where do we go from here? We've seen remarkable progress in data markets this year, from theoretical breakthroughs in fair compensation to practical systems handling billion-parameter models. But the gap between research innovation and market deployment remains substantial, and that's where our biggest opportunities lie.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me walk you through the specific research-to-market gaps that I believe will define the next wave of data market innovation..."

---

### [SLIDE 53] Future Directions: Research-to-Market Gaps
**Time:** ~1 min | **Section:** Future Outlook

**SAY:**
> The path to operational data markets requires bridging several critical gaps. First, we need standardized valuation auditing—right now, pricing disputes between data providers and AI companies have no systematic resolution mechanism. Second, we must scale the theoretical advances we've seen this year: Fairshare gives us provably fair compensation schemes, while LoGra and LogIX demonstrate influence functions can work at GPT scale, but we need these integrated with structure-aware Shapley methods for real-world dependent datasets. Beyond the algorithms, we're missing the market infrastructure entirely—dynamic contracts that combine royalties with time-aware bonuses, richer metadata supporting consent and portability, and honestly, basic legal frameworks that can handle cross-border data transactions at scale.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Fairshare: Data Pricing via Data Valuation for Large Language Models" ((NeurIPS 2025 Research Team), 2025) [NeurIPS 2025 Poster]
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions (LoGra/LogIX)" ((NeurIPS 2025 Research Team), 2025) [NeurIPS 2025 Poster]
- Key insight: Theoretical advances need infrastructure and legal frameworks for market deployment

**TRANSITION:** "These challenges are significant, but they also represent the roadmap for transforming data markets from academic curiosity to economic reality..."

---

### [SLIDE 54] Key Takeaways
**Time:** ~15s | **Section:** Closing

**SAY:**
> As we wrap up our exploration of data markets, let me highlight the most significant developments emerging from NeurIPS 2025 that are fundamentally changing how we think about data valuation and exchange in the age of foundation models.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The research community has delivered some truly groundbreaking results this year that I want to emphasize..."

---

### [SLIDE 55] Key Takeaways: NeurIPS 2025 Signals
**Time:** ~1 min | **Section:** Closing

**SAY:**
> This year's NeurIPS showcases truly transformative advances in data markets. The Fairshare framework proves we can align market incentives properly—improving both earnings for data providers and performance-per-dollar for buyers simultaneously. Meanwhile, the LoGra and LogIX systems crack the computational barrier that's held back LLM-scale attribution, delivering 6,500 times faster throughput while using 5 times less GPU memory. Perhaps most importantly, we now have time-aware reward mechanisms that prevent the waiting games that have plagued sequential data markets, and MMD-based valuation that lets buyers select vendors from tiny preview samples.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Fairshare: Data Pricing via Data Valuation for Large Language Models" (NeurIPS 2025 Research Team) [NeurIPS 2025 Poster]
- Paper: "What is Your Data Worth to GPT? LLM-Scale Data Valuation with Influence Functions" (NeurIPS 2025 Research Team) [NeurIPS 2025 Poster]
- Key insight: Multiple breakthrough papers solve fundamental scalability and incentive alignment problems in data markets

**TRANSITION:** "These advances collectively signal that data markets are ready to move from research prototypes to real-world deployment..."
