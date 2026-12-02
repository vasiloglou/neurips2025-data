# Presenter Script: Tabular Models at NeurIPS 2025

<!--
GENERATED: 2026-02-07T08:55:15.464370
TOPIC: 07_tabular_models
GENERATOR: generate_presenter_script.py (Pass 6)
SOURCE_SLIDES: 5_draft_slides_with_images.md
TOTAL_SLIDES: 53
TOTAL_TIME: ~47 min
-->

## Timing Summary

| Section | Slides | Count | Est. Time |
|---------|--------|-------|-----------|
| Opening | 1-1 | 1 | ~1 min 0s |
| Tabular Foundation Models | 2-12 | 11 | ~9 min 30s |
| Relational Foundation Models | 13-22 | 10 | ~9 min 15s |
| Agents & Text-to-SQL | 23-27 | 5 | ~4 min 15s |
| Architectural Convergence | 28-38 | 11 | ~10 min 15s |
| Production & Applications | 39-50 | 12 | ~11 min 15s |
| Closing | 51-53 | 3 | ~2 min 15s |
| **Total** | **1-53** | **53** | **~47 min** |

---

### [SLIDE 1] Executive Summary: Structured Modeling Leap
**Time:** ~1 min | **Section:** Opening

**SAY:**
> Welcome everyone to our deep dive into tabular models at NeurIPS 2025. This year has been absolutely transformative for structured data learning, and I want to start by highlighting the breakthrough moments that are reshaping how we think about tabular AI. We're seeing TabPFN, published in Nature just this year, consistently outperform gradient-boosted trees on datasets up to 10,000 rows - that's a fundamental shift away from traditional tree-based dominance. Meanwhile, TabPFN-2.5 is pushing the boundaries even further, extending in-context learning capabilities toward 50,000 rows and 2,000 features, which brings us into enterprise-scale territory for the first time.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Accurate predictions on small data with a tabular foundation model (TabPFN)" (Noah Hollmann, Samuel Muller, Katharina Eggensperger, Frank Hutter, 2025) [Nature, Volume 637]
- Paper: "TabPFN v2: Divide-and-Conquer for Scalable Inference" (Prior Labs, 2025) [NeurIPS 2025 Poster]
- Key insight: Foundation models are finally competitive with traditional tabular methods at meaningful scales
- Citation impact: TabPFN already has 1,000+ citations despite being very recent

**TRANSITION:** "Let me walk you through the technical architecture that makes these advances possible..."

---

---

### [SLIDE 2] Agenda
**Time:** ~15s | **Section:** Tabular Foundation Models

**SAY:**
> Today we'll explore how foundation models are revolutionizing tabular data analysis across five key dimensions. We'll trace the journey from early interpretable architectures to today's scaling breakthroughs, examine how these models handle real-world heterogeneity, and look ahead to the convergence of tabular and graph learning paradigms.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content covering the talk structure
- Five main sections spanning foundation models to future outlook
- Focus on practical deployment and theoretical advances

**TRANSITION:** "Let's begin with how deep learning first challenged the dominance of traditional tabular methods..."

---

### [SLIDE 3] Revolutionizing Tabular Learning
**Time:** ~15s | **Section:** Tabular Foundation Models

**SAY:**
> For over a decade, gradient boosting dominated tabular machine learning with virtually no serious competition from deep learning approaches. This changed dramatically in 2025 when foundation models finally cracked the code on structured data prediction.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content introducing the paradigm shift
- Historical context of gradient boosting dominance
- Setting up the foundation model breakthrough narrative

**TRANSITION:** "This revolution began with early attempts to make deep learning interpretable for tabular data..."

---

### [SLIDE 4] TabNet: Interpretable Deep Tabular Learning
**Time:** ~1 min | **Section:** Tabular Foundation Models

**SAY:**
> TabNet from Google Cloud AI was among the first serious attempts to challenge gradient boosting with deep learning. By introducing sequential attention mechanisms, it achieved competitive performance while providing the feature importance that practitioners demanded. What made TabNet special was its sparse feature selection at each decision step, proving that neural networks could be both powerful and explainable on structured data. This work laid critical groundwork by demonstrating that deep learning could match traditional methods when designed thoughtfully for tabular domains.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "TabNet: Attentive Interpretable Tabular Learning" (Sercan Arik, Tomas Pfister, 2021) [AAAI]
- 3,500+ citations showing significant impact
- Key insight: Sequential attention enables interpretable tabular predictions
- URL: https://arxiv.org/abs/1908.07442

**TRANSITION:** "But it wasn't until 2025 that we saw a model truly surpass gradient boosting consistently..."

---

### [SLIDE 5] TabPFN: Ending GBT Dominance
**Time:** ~1 min | **Section:** Tabular Foundation Models

**SAY:**
> The breakthrough came with TabPFN, published in Nature in 2025 by Hollmann and colleagues. This transformer-based foundation model achieved something unprecedented: consistent wins over XGBoost and other gradient boosting methods on datasets up to 10,000 rows. What's remarkable is that TabPFN targets exactly the small-data regimes where boosted trees had been unbeatable for nearly a decade. By leveraging transformer in-context learning, it eliminates the need for per-dataset retraining, positioning itself as the first tabular foundation model with broad state-of-the-art claims.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Accurate predictions on small data with a tabular foundation model" (Noah Hollmann, Samuel Muller, Katharina Eggensperger, Frank Hutter, 2025) [Nature]
- Reference: "XGBoost: A Scalable Tree Boosting System" (Tianqi Chen, Carlos Guestrin, 2016) [KDD]
- 1,000+ citations despite being recent
- Key insight: First foundation model to consistently outperform gradient boosting

**TRANSITION:** "The secret behind TabPFN's success lies in how it handles in-context learning for tabular data..."

---

### [SLIDE 6] ICL for Tables: Core Mechanism
**Time:** ~1 min | **Section:** Tabular Foundation Models

**SAY:**
> TabPFN's core innovation is treating tabular prediction as an in-context learning problem. Unlike traditional approaches that require gradient-based training on each new dataset, TabPFN uses both training and test rows jointly in its context window to predict labels. This inference-time adaptation treats each dataset as a task described implicitly by examples, enabling rapid deployment when labels are scarce or business requirements change frequently. It's essentially few-shot learning for structured data, borrowing the most powerful ideas from large language models.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Accurate predictions on small data with a tabular foundation model" (Noah Hollmann et al., 2025) [Nature]
- Related: "TabPFN v2: Divide-and-Conquer for Scalable Inference" (Prior Labs, 2025) [NeurIPS]
- Key insight: In-context learning eliminates per-dataset retraining
- Analogous to few-shot learning in language models

**TRANSITION:** "But this raises a fundamental question about where the training signal comes from..."

---

### [SLIDE 7] The Role of Synthetic Priors in Tabular Pretraining
**Time:** ~1 min | **Section:** Tabular Foundation Models

**SAY:**
> TabPFN's training relies heavily on synthetic data generation to create diverse pseudo-tasks at scale. This approach provides cheap supervision across many artificial distributions and feature interactions, but it comes with a critical limitation: synthetic generators inevitably miss real-world quirks and domain-specific patterns. The University of Toronto's TabDPT work highlighted this gap, showing that purely synthetic pretraining leaves significant performance on the table. This observation has motivated hybrid approaches that incorporate real datasets during pretraining to capture signals that no generator can replicate.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "TabDPT: Real Data Pre-Training for Tabular Foundation Models" (Layer6 AI, University of Toronto, 2025) [NeurIPS]
- Key insight: Synthetic priors miss real-world distribution complexities
- GitHub: https://github.com/layer6ai-labs/TabDPT-training
- ~30 citations as new work

**TRANSITION:** "The next major challenge was scaling these models beyond toy datasets..."

---

### [SLIDE 8] TabPFN v2: Heterogeneity Handling
**Time:** ~1 min | **Section:** Tabular Foundation Models

**SAY:**
> TabPFN v2 addressed the critical challenge of heterogeneous schemas across real-world datasets. Enterprise tables rarely share the same column structure, yet the model needed to maintain strong in-context learning without parameter updates during inference. The solution involved pre-trained priors that could adapt to diverse feature sets, combined with divide-and-conquer inference to manage computational constraints. Importantly, the model can also function as a feature extractor, yielding separable representations for downstream tasks beyond direct prediction.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "TabPFN v2: Divide-and-Conquer for Scalable Inference" (Prior Labs, 2025) [NeurIPS]
- ~50 citations as new work
- Key insight: Handling heterogeneous schemas without parameter updates
- URL: https://openreview.net/forum?id=lQYNmlTwtc

**TRANSITION:** "However, the fundamental bottleneck remained the transformer's quadratic scaling..."

---

### [SLIDE 9] The Context Window Bottleneck: Quadratic Scaling Limits
**Time:** ~1 min | **Section:** Tabular Foundation Models

**SAY:**
> The transformer architecture creates a quadratic computational blow-up in both the number of rows and features, severely limiting naive implementations to relatively small tables. TabPFN v2 tackled this by sub-sampling rows and features multiple times, then ensembling predictions from these sub-tables using greedy selection strategies. While elegant, this approach highlights a fundamental tension: tabular foundation models need architectural innovations beyond standard transformers to handle enterprise-scale datasets without sacrificing the in-context learning that makes them powerful.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "TabPFN v2: Divide-and-Conquer for Scalable Inference" (Prior Labs, 2025) [NeurIPS]
- Technical report: https://storage.googleapis.com/prior-labs-tabpfn-public/reports/TabPFN_2_5_tech_report.pdf
- Key insight: Quadratic scaling requires sub-sampling and ensembling strategies
- Fundamental architectural limitation of transformers for tabular data

**TRANSITION:** "Despite these constraints, the latest iteration has achieved impressive scaling milestones..."

---

### [SLIDE 10] TabPFN-2.5: Real-World Scaling
**Time:** ~1 min | **Section:** Tabular Foundation Models

**SAY:**
> TabPFN-2.5 represents a significant scaling breakthrough, handling up to 50,000 samples and 2,000 columns in a single context window. This 5x increase in rows and 4x increase in features opens the door to many more enterprise applications. What's particularly impressive is that the model maintains strong performance even on benchmarks with 100,000 training samples, well beyond the small-data regime where the original TabPFN was designed to excel. This suggests that the in-context learning paradigm may have broader applicability than initially anticipated.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Accurate predictions on small data with a tabular foundation model" (Noah Hollmann et al., 2025) [Nature]
- Related: "TabPFN v2: Divide-and-Conquer for Scalable Inference" (Prior Labs, 2025) [NeurIPS]
- Scaling: 50K samples, 2K features (5x and 4x improvements)
- Key insight: In-context learning scales beyond small-data regimes

**TRANSITION:** "Meanwhile, parallel work explored how real data pretraining could improve these synthetic foundations..."

---

### [SLIDE 11] TabDPT: Real Data Pretraining
**Time:** ~1 min | **Section:** Tabular Foundation Models

**SAY:**
> TabDPT from the University of Toronto took a different approach, combining retrieval-based in-context learning with self-supervised representation learning on real tabular datasets. By incorporating actual enterprise data rather than relying purely on synthetic generation, TabDPT captures distributional signals that artificial generators simply cannot replicate. The result is faster training convergence and better generalization to unseen datasets. Importantly, the team open-sourced both inference and training code, enabling reproducible scaling experiments across the research community.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "TabDPT: Real Data Pre-Training for Tabular Foundation Models" (Layer6 AI, University of Toronto, 2025) [NeurIPS]
- ~30 citations as new work
- GitHub: https://github.com/layer6ai-labs/TabDPT-training
- Key insight: Real data pretraining captures signals missing from synthetic approaches

**TRANSITION:** "This real-data approach also revealed something fascinating about scaling laws..."

---

### [SLIDE 12] TabDPT Scaling Laws: Power Laws
**Time:** ~1 min | **Section:** Tabular Foundation Models

**SAY:**
> Perhaps most intriguingly, TabDPT demonstrates power-law scaling behavior analogous to what we've seen in large language models. As both model size and dataset size increase, performance improvements follow predictable mathematical relationships validated across CTR23 regression and CC18 classification benchmarks. This suggests that the scaling laws governing language models may apply more broadly to structured data domains. For practitioners, this implies predictable returns on investment for both compute resources and dataset curation efforts, fundamentally changing how we think about tabular model development.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "TabPFN v2: Divide-and-Conquer for Scalable Inference" (Prior Labs, 2025) [NeurIPS]
- Benchmarks: CTR23 regression, CC18 classification
- Key insight: Power-law scaling similar to language models
- Implications for compute and data investment strategies

**TRANSITION:** "These foundation model advances now converge with exciting developments in relational data structures..."

---

### [SLIDE 13] Unifying Relational Structure
**Time:** ~15s | **Section:** Relational Foundation Models

**SAY:**
> Moving from single-table foundation models to relational data, we need to fundamentally rethink how we represent and learn from structured databases. The key insight is that relational databases aren't just collections of tables—they're rich graphs where foreign keys create meaningful connections that carry critical predictive signal.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "To build effective models on this relational structure, we need unified frameworks that can handle the complexity..."

---

### [SLIDE 14] Message Passing Neural Networks: Unifying Framework
**Time:** ~1 min | **Section:** Relational Foundation Models

**SAY:**
> The foundational work by Gilmer and colleagues in 2017 gave us Message Passing Neural Networks, which decompose graph learning into three clean components: message, update, and readout functions. This framework has been transformative because it provides a unified lens for understanding all graph neural network variants, from simple aggregation schemes to complex attention mechanisms. More importantly for our purposes, MPNN establishes the theoretical foundation we need to analyze expressivity and design principled architectures for relational data.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Message Passing Neural Networks" (Justin Gilmer, Samuel S. Schoenholz, Patrick F. Riley, Oriol Vinyals, George E. Dahl, 2017) [ICML 2017]
- Citations: 8,000+
- Key insight: Unified framework enabling systematic comparison and design of graph architectures

**TRANSITION:** "Building on this foundation, attention mechanisms have become particularly powerful for relational learning..."

---

### [SLIDE 15] Graph Attention Networks: Foundation Architecture
**Time:** ~1 min | **Section:** Relational Foundation Models

**SAY:**
> Graph Attention Networks by Velickovic and colleagues revolutionized how we think about neighborhood aggregation by replacing fixed schemes with learned attention coefficients. What makes GATs particularly compelling for relational data is that they can adaptively weight different relationships—so a foreign key to a customer table might get different attention than a link to product metadata. With over 18,000 citations, GATs have become the architectural backbone for most modern graph transformers, achieving state-of-the-art results without requiring any prior knowledge of the graph structure.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Graph Attention Networks" (Petar Velickovic, Guillem Cucurull, Arantxa Casanova, Adriana Romero, Pietro Lio, Yoshua Bengio, 2018) [ICLR 2018]
- Citations: 18,000+
- Key insight: Adaptive neighborhood weighting enables learning without graph structure knowledge

**TRANSITION:** "But real enterprise databases present unique challenges that go beyond traditional graph learning..."

---

### [SLIDE 16] Relational Heterogeneity: What Must Be Modeled
**Time:** ~1 min | **Section:** Relational Foundation Models

**SAY:**
> The work from Leskovec's team at Stanford highlights a critical challenge: real databases are incredibly heterogeneous. You have tables representing completely different entity types—customers, products, transactions—connected by various foreign key relationships, and each table contains columns spanning text, images, numeric data, and time series. The key insight is that we need to unify these heterogeneous encoders into rich node representations while preserving the relational structure, because traditional approaches that flatten everything into single tables lose crucial relational signal.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Relational Foundation Models: Deep Learning on Relational Databases" (Jure Leskovec et al., Stanford, Kumo AI) [NeurIPS 2025 Workshop]
- Key insight: Heterogeneous modalities require unified encoding without losing relational structure

**TRANSITION:** "Recent work has shown just how much performance we can gain by properly modeling this heterogeneity..."

---

### [SLIDE 17] REL-GNN: Composite Message Passing Gains
**Time:** ~1 min | **Section:** Relational Foundation Models

**SAY:**
> The REL-GNN work from Stanford's SNAP lab demonstrates the power of composite message passing across relation types, achieving up to 25% improvement over traditional approaches and outperforming heterogeneous GNN baselines by 11-25% across datasets. What's particularly impressive is that these gains come from explicitly modeling database structure as heterogeneous graphs rather than treating all relationships uniformly. This suggests that the relational inductive bias—understanding how different table relationships should influence learning—is crucial for achieving state-of-the-art performance on relational tasks.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "REL-GNN: Composite Message Passing for Relational Data" (Stanford SNAP Lab) [Referenced at NeurIPS 2025]
- Performance: Up to 25% improvement on relational datasets
- Key insight: Composite message passing captures database structure better than uniform approaches

**TRANSITION:** "Beyond pairwise relationships, we're also seeing advances in modeling higher-order interactions..."

---

### [SLIDE 18] Hypergraph Neural Networks: Beyond Pairwise Relations
**Time:** ~1 min | **Section:** Relational Foundation Models

**SAY:**
> Traditional graph neural networks assume pairwise relationships, but real relational databases often have complex many-to-many relationships and higher-order dependencies. Recent work on implicit hypergraph neural networks provides stability guarantees while capturing these higher-order interactions that go beyond simple edges. What's particularly valuable is that these models come with provable convergence and generalization bounds, giving us theoretical confidence in their behavior on complex relational structures that traditional GNNs might struggle with.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content: Implicit hypergraph neural networks with stability guarantees
- Key insight: Higher-order interactions with theoretical guarantees for complex relational structures

**TRANSITION:** "This push toward richer interactions is part of a broader trend in making GNNs more expressive..."

---

### [SLIDE 19] Higher-Order GNNs: Richer Interactions
**Time:** ~1 min | **Section:** Relational Foundation Models

**SAY:**
> Higher-order GNNs represent a fundamental trade-off in relational learning: we can achieve much richer expressivity by modeling multi-hop interactions and k-tuple relationships, which is particularly valuable for tasks requiring structural reasoning about motifs and substructures. However, this comes at significant computational cost. The interesting question is whether these specialized higher-order architectures will complement foundation model approaches, or whether foundation models will eventually subsume these capabilities through scale and pretraining.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content: Multi-hop and k-tuple interactions beyond pairwise edges
- Key insight: Computational cost vs. accuracy trade-off for structural reasoning tasks

**TRANSITION:** "Speaking of foundation model approaches, transformers are also being adapted for relational data..."

---

### [SLIDE 20] Relational Transformer: No-Update Prediction
**Time:** ~1 min | **Section:** Relational Foundation Models

**SAY:**
> Relational transformers bring the power of attention mechanisms directly to relational data, with the compelling property that they can make predictions without explicit parameter updates—essentially performing in-context learning across database schemas. This approach supports reasoning across tables and relations without manual feature joining, and critically, enables versatile deployment across varying database schemas and tasks without architecture redesign. It's a step toward the kind of flexible, general-purpose relational reasoning we need for real-world deployment.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content: Multiple attention mechanisms for relational data prediction
- Key insight: In-context generalization without manual feature engineering

**TRANSITION:** "This flexibility opens up exciting possibilities for zero-shot generalization..."

---

### [SLIDE 21] Zero-Shot Relational Generalization
**Time:** ~1 min | **Section:** Relational Foundation Models

**SAY:**
> The ultimate goal is zero-shot generalization to completely unseen databases and tasks after pretraining. Imagine "talk-to-your-data" workflows where users can pose natural language predictive queries and get answers through iterative prediction as questions evolve. This would dramatically reduce integration time for analytics and machine learning over enterprise databases, moving from months of custom pipeline development to immediate deployment. We're still early in this journey, but the foundation is being laid for this level of generalization.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content: Zero-shot generalization across databases and tasks
- Key insight: Natural language interface reducing integration time for enterprise databases

**TRANSITION:** "This vision represents a fundamental shift in how we think about relational learning..."

---

### [SLIDE 22] The Vision: Towards Task-Agnostic Relational Learning
**Time:** ~1 min | **Section:** Relational Foundation Models

**SAY:**
> The Stanford team's vision is ambitious but compelling: pre-trained relational models that replace most bespoke GNN pipelines, enabling rapid adaptation across databases without per-task architecture redesign. This aligns with their prediction of "the end of task-specific GNNs" for relational workloads, supporting instead interactive, general-purpose learning over structured enterprise schemas. It's a bold claim, but given the trajectory we've seen with language models, this kind of unification through scale and pretraining may well be the future of relational machine learning.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Relational Foundation Models: Deep Learning on Relational Databases" (Jure Leskovec et al., Stanford, Kumo AI) [NeurIPS 2025 Workshop]
- Key insight: Vision of task-agnostic models replacing bespoke GNN pipelines

**TRANSITION:** "While these foundation models handle structured relational data, there's another crucial interface layer we need to consider: how users actually interact with and query this data through natural language..."

---

### [SLIDE 23] Orchestrating Data Agents
**Time:** ~15s | **Section:** Agents & Text-to-SQL

**SAY:**
> Moving from foundation models to practical applications, we're now seeing the emergence of sophisticated data agents that can orchestrate complex database interactions. These systems represent a fundamental shift from static query generation to dynamic, multi-step reasoning processes.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "The most visible application of this orchestration approach has been in text-to-SQL systems, which have undergone a dramatic transformation..."

---

### [SLIDE 24] Text-to-SQL: Shift to Large Models
**Time:** ~1 min | **Section:** Agents & Text-to-SQL

**SAY:**
> The text-to-SQL landscape has fundamentally transformed over the past few years. We've moved from earlier specialized architectures like IRNet and Bridge to powerful pretrained systems like RESD-SQL, and now we're in an era dominated by large-model approaches including DIN-SQL and CHESS. What's particularly exciting is how these systems are reframing the entire problem—instead of treating SQL generation as a single-pass decoding task, we're seeing it reimagined as a planning-plus-verification process that leverages stronger priors and more robust reasoning procedures.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Paradigm shift from single-pass generation to planning-verification frameworks

**TRANSITION:** "One of the most sophisticated examples of this planning approach is SQL-of-Thought, which takes multi-agent coordination to new levels..."

---

### [SLIDE 25] SQL-of-Thought: Multi-Agent Text-to-SQL
**Time:** ~1 min | **Section:** Agents & Text-to-SQL

**SAY:**
> SQL-of-Thought exemplifies this new paradigm by decomposing the entire text-to-SQL pipeline into specialized stages: schema linking, planning, generation, and correction. By coordinating these specialized agents, the system dramatically reduces end-to-end SQL generation errors through what they call taxonomy-guided dynamic error modification using in-context learning. The results are impressive—their multi-agent framework achieves 91.59% execution accuracy on the Spider benchmark, demonstrating that collaborative reasoning can significantly outperform monolithic approaches.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key metric: 91.59% execution accuracy on Spider benchmark

**TRANSITION:** "This multi-agent approach reflects a broader trend we're seeing across the field..."

---

### [SLIDE 26] Multi-Agent Architectures in Text-to-SQL
**Time:** ~1 min | **Section:** Agents & Text-to-SQL

**SAY:**
> The success of SQL-of-Thought isn't isolated—we're seeing agent-inspired frameworks with specialized expert modules become the dominant architecture for complex query decomposition. These systems achieve substantial performance gains through multi-expert coordination, where different agents handle different aspects of the reasoning process. This mirrors trends we're seeing across AI systems more broadly, and there's actually an entire industry session here at NeurIPS on multi-agent systems that explores these patterns in greater depth.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Related sessions: Multi-Agent Systems in Industry: From Research to Real-World Impact (Speakers: Jinseung, Thomas Pfister)

**TRANSITION:** "But the real test of these systems comes when we deploy them as natural language interfaces for end users..."

---

### [SLIDE 27] The Last Mile: Natural Language Data Interfaces
**Time:** ~1 min | **Section:** Agents & Text-to-SQL

**SAY:**
> This brings us to what I call the "last mile" problem—creating natural language data interfaces that actually work in practice. The goal is to enable iterative natural language querying with predictive answers over databases, dramatically shortening analytics cycles by reducing manual SQL authoring and debugging. What makes this particularly challenging is the need for a continuous feedback loop where execution results guide subsequent user questions, which raises the stakes enormously for correctness, provenance, and execution-safe query generation.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Iterative querying requires robust feedback loops and safety guarantees

**TRANSITION:** "These agent-based approaches are actually part of a larger convergence happening in tabular model architectures..."

---

### [SLIDE 28] Converging Graph Architectures
**Time:** ~15s | **Section:** Architectural Convergence

**SAY:**
> We've seen how tabular data naturally connects to graphs and text - now let's explore how the architectures themselves are converging. The boundary between graph neural networks and transformers is blurring as researchers discover deeper theoretical connections.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with how modern approaches are bringing semantic understanding to tabular learning..."

---

### [SLIDE 29] ConTextTab: Semantics-Aware Tabular Learning
**Time:** ~1 min | **Section:** Architectural Convergence

**SAY:**
> ConTextTab represents a fundamental shift toward semantics-aware tabular learning. Rather than treating all columns equally, it uses specialized embeddings for different tabular modalities and metadata, training on large-scale real-world tables to achieve semantic robustness. What's particularly impressive is how it achieves competitive state-of-the-art results across benchmarks while excelling on CARTE, especially on meaning-rich tables where column semantics truly drive predictive performance.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Specialized embeddings for tabular modalities improve semantic understanding

**TRANSITION:** "This semantic awareness connects to deeper theoretical work unifying different architectures..."

---

### [SLIDE 30] Unifying GNNs and Transformers via Spectral Theory
**Time:** ~1 min | **Section:** Architectural Convergence

**SAY:**
> Here's where theory meets practice beautifully - researchers have shown that properly tuned classical GNNs can actually match or exceed state-of-the-art graph transformers. The key insight is reinterpreting transformers as global-aware graph filters with band-pass characteristics. This spectral lens allows us to achieve linear complexity by reformulating attention through the graph spectrum, and more importantly, it guides hybrid designs where we can select the right inductive bias and efficiency trade-offs per task.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Spectral theory provides unified view of GNNs and transformers

**TRANSITION:** "This theoretical foundation enables practical advances like linear-time graph transformers..."

---

### [SLIDE 31] UGCFormer: Linear-Time Graph Transformer
**Time:** ~1 min | **Section:** Architectural Convergence

**SAY:**
> UGCFormer tackles the quadratic complexity problem head-on with its universal graph cross-attention transformer that achieves linear computational complexity. The innovation lies in its dual cross-attention module that learns both topology and node attribute representations while avoiding the quadratic attention bottleneck over all nodes. This makes it possible to scale to much larger graphs while providing a unified framework for diverse graph tasks and input feature types.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Linear complexity through dual cross-attention avoids quadratic bottleneck

**TRANSITION:** "Another approach to scaling uses compositional decomposition of graphs..."

---

### [SLIDE 32] Subgraphformer: Compositional Graph Learning
**Time:** ~1 min | **Section:** Architectural Convergence

**SAY:**
> Subgraphformer from ICML 2024 takes a compositional approach, applying transformers to subgraph representations rather than entire graphs. By decomposing graphs into meaningful substructures before applying attention mechanisms, it achieves significantly better performance on tasks requiring motif and pattern recognition. This elegantly bridges local graph structure with global transformer reasoning capabilities, showing how architectural choices can enhance expressivity.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Subgraphformer: Compositional Graph Transformers" (Bar-Shalom, Beatrice, Hagaimaron, 2024) [ICML 2024]
- URL: https://arxiv.org/abs/2402.08450
- Key insight: Compositional decomposition improves pattern recognition

**TRANSITION:** "Speaking of expressivity, let's look at the theoretical limits of what graph networks can achieve..."

---

### [SLIDE 33] PPGN: Provably Powerful Graph Networks
**Time:** ~1 min | **Section:** Architectural Convergence

**SAY:**
> PPGN from NeurIPS 2019 represents a theoretical milestone - it achieves maximum expressivity for graph neural networks by proving equivalence to the 2-WL graph isomorphism test through higher-order tensors. With over 500 citations, this work by Maron and colleagues not only demonstrates concrete gains on graph classification benchmarks requiring structural reasoning, but establishes the upper bounds for what standard message passing can achieve.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "PPGN: Provably Powerful Graph Networks" (Haggai Maron, Heli Ben-Hamu, Hadar Serviansky, Yaron Lipman, 2019) [NeurIPS 2019]
- URL: https://arxiv.org/abs/1905.11136
- Citations: 500+
- Key insight: Maximum theoretical expressivity through higher-order tensors

**TRANSITION:** "Beyond expressivity, topology itself provides another lens for understanding graphs..."

---

### [SLIDE 34] Persistent Homology for Graph Understanding
**Time:** ~1 min | **Section:** Architectural Convergence

**SAY:**
> RePHINE represents an exciting frontier, integrating topological data analysis with graph neural networks through persistent homology. This approach captures persistent topological features that standard GNNs completely miss, improving performance on tasks requiring global structural understanding. What makes this work particularly valuable is how it provides a rigorous mathematical foundation for topology-aware graph representation learning.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "RePHINE: Persistent Homology for Graph Neural Networks" (Vikas Garg et al., 2025) [NeurIPS 2025 Workshop]
- URL: https://arxiv.org/abs/2311.06152
- Key insight: Persistent homology captures global structural features missed by standard GNNs

**TRANSITION:** "Geometry provides yet another powerful perspective on graph learning..."

---

### [SLIDE 35] Riemannian Graph Foundation Models
**Time:** ~1 min | **Section:** Architectural Convergence

**SAY:**
> RiemannGFM pushes the boundaries by extending graph foundation models to non-Euclidean geometric spaces. By working in Riemannian geometry, it captures hierarchical and curved relationships in graph-structured data that flat embeddings cannot represent. The results on biological and social network tasks demonstrate how geometric inductive bias can dramatically improve performance on complex relational structures.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "RiemannGFM: Graph Foundation Models with Riemannian Geometry" (Philip S. Yu et al., 2025) [NeurIPS 2025 Workshop]
- Citations: ~30
- Key insight: Non-Euclidean geometry captures hierarchical relationships

**TRANSITION:** "These architectural advances raise important questions about scalability and generalization..."

---

### [SLIDE 36] Graph Transformer Transferability to Larger Graphs
**Time:** ~1 min | **Section:** Architectural Convergence

**SAY:**
> A crucial practical question is whether transformers trained on small graphs can generalize to larger ones. Recent theoretical work proves this is indeed possible under mild conditions, achieving scalable generalization comparable to GNNs. This reduces our reliance on training directly on massive graphs for deployment and motivates curriculum learning strategies that progress from small to large graph regimes.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Theoretical guarantees for small-to-large graph generalization

**TRANSITION:** "This scalability insight connects to recent work on scaling generative approaches..."

---

### [SLIDE 37] G²PM: Generative Pretraining at Scale
**Time:** ~1 min | **Section:** Architectural Convergence

**SAY:**
> G²PM demonstrates that generative graph learning scales favorably, reaching 60 million parameters on ogbn-arxiv while continuing to improve with model size. This is particularly significant because prior generative methods plateau around 3 million parameters. The released implementation supports replication and extension, suggesting we're entering a new era of large-scale generative graph models.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Favorable scaling behavior up to 60M parameters breaks previous plateaus

**TRANSITION:** "Scaling also benefits from synthetic data generation techniques..."

---

### [SLIDE 38] Synthetic Graph Data Generation for Scaling
**Time:** ~1 min | **Section:** Architectural Convergence

**SAY:**
> Finally, diffusion models are enabling synthetic graph data generation that addresses data scarcity in specialized domains. Through cross-domain transfer learning and synthetic data augmentation, we can now tackle relational domains where real data is limited or sensitive. This closes our architectural convergence discussion by showing how generative approaches complement the discriminative models we've explored.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Synthetic data generation addresses scarcity in specialized relational domains

**TRANSITION:** "These architectural advances are now making their way into production systems and real-world applications..."

---

### [SLIDE 39] Operationalizing Relational AI
**Time:** ~15s | **Section:** Production & Applications

**SAY:**
> Now we shift from theoretical advances to real-world deployment. The question isn't just whether these models work in the lab, but whether they can scale to production systems handling millions of entities and relationships.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let's start with one of the most critical challenges for production deployment..."

---

### [SLIDE 40] Uncertainty-Aware Tabular Foundation Models
**Time:** ~1 min | **Section:** Production & Applications

**SAY:**
> When you're using AI to discover new drugs or make financial decisions, you need to know when the model is confident versus when it's essentially guessing. Uncertainty quantification transforms tabular foundation models from black boxes into reliable decision-support systems. This isn't just about better predictions—it's about enabling automated model selection where the system can route queries to the most confident predictor, which is absolutely critical in high-stakes domains like pharmaceutical research.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Uncertainty quantification enables reliable automated decision-making in critical domains

**TRANSITION:** "But even with uncertainty estimates, models can fail when the real world doesn't match training assumptions..."

---

### [SLIDE 41] Tabular Model Robustness: Meta-Feature Distribution Shifts
**Time:** ~1 min | **Section:** Production & Applications

**SAY:**
> Here's a sobering reality check: your carefully tuned tabular model might completely break when deployed, not because of bugs, but because real-world data distributions shift in subtle ways. This work introduces meta-feature based evaluation that actually predicts when and how badly your model will degrade under realistic distribution shifts. Think of it as stress-testing your tabular models before they encounter the messy, evolving data landscapes of production environments.

**CONTEXT** (not spoken -- for presenter reference):
- Related papers: TabDPT: Real Data Pre-Training for Tabular Foundation Models
- Key insight: Meta-feature analysis enables proactive robustness assessment for production deployment

**TRANSITION:** "Speaking of production-scale challenges, Google's TF-GNN represents one of the largest deployments of graph learning infrastructure..."

---

### [SLIDE 42] TF-GNN: Production-Scale Graph Infrastructure
**Time:** ~1 min | **Section:** Production & Applications

**SAY:**
> TF-GNN isn't just another research framework—it's the infrastructure powering graph learning across Maps, YouTube, and Google Cloud, handling billions of nodes and edges in production. What makes this significant is that it provides end-to-end graph learning infrastructure that bridges the notorious gap between research prototypes and scalable serving systems. This kind of battle-tested infrastructure dramatically lowers the barrier for teams wanting to integrate graph-structured data into neural models at scale.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "TF-GNN" [ArXiv 2207.03522]
- Key insight: Production-scale graph infrastructure enables real-world deployment across major Google products

**TRANSITION:** "But having infrastructure is only valuable if we can properly evaluate what we're building on it..."

---

### [SLIDE 43] RELBench: Realistic Relational Evaluation
**Time:** ~1 min | **Section:** Production & Applications

**SAY:**
> RELBench tackles a fundamental problem in relational learning: most evaluations use toy datasets that tell us nothing about real-world performance. This benchmark suite spans multiple actual relational databases with standardized splits, finally enabling honest comparisons of zero-shot and few-shot relational learning claims. It's designed to expose the generalization gaps that only become apparent when models encounter diverse database schemas, which is exactly what happens in production environments.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Standardized realistic benchmarks expose true generalization capabilities across diverse database schemas

**TRANSITION:** "This push toward realistic evaluation extends beyond databases to the applications themselves..."

---

### [SLIDE 44] Applications and Benchmark Modernization
**Time:** ~1 min | **Section:** Production & Applications

**SAY:**
> We're seeing graph learning move into serious industrial applications—from hardware circuit design to SAT solving with real combinatorial structure. The GraphBench initiative is pushing us beyond the academic comfort zone of QM9 and ZINC datasets toward benchmarks that actually matter. The key insight here is anchoring our evaluation in meaningful applications rather than convenient proxies, which prevents the field from optimizing for metrics that don't translate to real-world impact.

**CONTEXT** (not spoken -- for presenter reference):
- Benchmark: GraphBench for realistic graph evaluation
- Key insight: Application-anchored benchmarks prevent academic overfitting to irrelevant metrics

**TRANSITION:** "One domain where this application focus is particularly crucial is the life sciences..."

---

### [SLIDE 45] Species-Aware Biological Graph Networks
**Time:** ~1 min | **Section:** Production & Applications

**SAY:**
> CentaurGNN represents a sophisticated approach to biological graph networks that actually understands species-specific differences—crucial when you're trying to transfer drug discovery insights from mouse models to human patients. This work from Fauna Bio demonstrates how domain expertise can be systematically incorporated into graph architectures, enabling more reliable cross-species transfer learning for genomic and proteomic applications. It's a perfect example of how specialized graph neural network design can unlock real biological insights.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "CentaurGNN: Species-Aware Graph Neural Networks" (Dr. Linda Goodman, Fauna Bio) [NeurIPS 2025 Workshop]
- Workshop: AI Virtual Cells and Instruments
- Key insight: Domain-specific graph architectures enable reliable cross-species biological transfer learning

**TRANSITION:** "But even specialized models hit knowledge limits that require external augmentation..."

---

### [SLIDE 46] Graph RAG: Augmenting Foundation Models with Retrieved Knowledge
**Time:** ~1 min | **Section:** Production & Applications

**SAY:**
> RAG4GFM addresses a fundamental limitation of graph foundation models: they can't know everything, especially about rapidly evolving domains like scientific literature or financial networks. This work develops graph-specific retrieval mechanisms that augment foundation models with external knowledge at inference time, creating a scalable approach for keeping models current without expensive retraining. It's retrieval-augmented generation specifically designed for the structural complexities of graph data.

**CONTEXT** (not spoken -- for presenter reference):
- Presentation: "RAG4GFM: Bridging Knowledge Gaps in Graph Foundation Models through Graph Retrieval Augmented Generation" (Buruj Armgaan, Peter Blom, Florian Chen)
- Key insight: Graph-specific RAG enables scalable knowledge augmentation without model retraining

**TRANSITION:** "Knowledge augmentation is one approach to model transparency, but some applications demand interpretability from the ground up..."

---

### [SLIDE 47] XNNTab: Fully Interpretable Neural Tabular Models
**Time:** ~1 min | **Section:** Production & Applications

**SAY:**
> XNNTab tackles the interpretability challenge head-on by using sparse autoencoders to learn dictionaries of monosemantic features—meaning each learned feature corresponds to a single, human-understandable concept. This isn't post-hoc explanation; it's end-to-end interpretability built into the model architecture. For compliance-driven domains like healthcare or finance, this approach maintains competitive predictive performance while exposing the actual decision logic in human-readable terms.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Sparse autoencoders enable true end-to-end interpretability rather than post-hoc explanations

**TRANSITION:** "Interpretability challenges are even more complex when we move to graph neural networks..."

---

### [SLIDE 48] GNN Interpretability: From Black Box to Natural Language
**Time:** ~1 min | **Section:** Production & Applications

**SAY:**
> GnnXemplar bridges one of the biggest gaps in graph neural network deployment: explaining decisions in natural language that domain experts can actually understand and validate. The exemplar-based approach provides both local explanations for specific predictions and global insights into model behavior patterns. This is particularly critical for deploying graph models in high-stakes relational domains where stakeholders need to understand not just what the model decided, but why.

**CONTEXT** (not spoken -- for presenter reference):
- Presentation: "GnnXemplar: Exemplars to Explanations - Natural Language Rules for Global GNN Interpretability"
- Key insight: Natural language explanations bridge local and global interpretability for graph models

**TRANSITION:** "Beyond traditional prediction tasks, we're seeing tabular foundation models tackle entirely new problem domains..."

---

### [SLIDE 49] NPE-PFN: Bayesian Inference with TabPFN
**Time:** ~1 min | **Section:** Production & Applications

**SAY:**
> This represents a fascinating repurposing of TabPFN—taking Hollmann and Hutter's tabular foundation model and transforming it into an autoregressive density estimator for simulation-based inference. NPE-PFN reduces simulation requirements by orders of magnitude compared to competing methods while preserving posterior approximation quality. It's a perfect example of how foundation models can extend far beyond their original supervised learning objectives into sophisticated probabilistic inference tasks.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Accurate predictions on small data with a tabular foundation model (TabPFN)" (Noah Hollmann, Samuel Muller, Katharina Eggensperger, Frank Hutter) [Nature, Volume 637, 2025]
- Key insight: Foundation models can be repurposed for simulation-based Bayesian inference with dramatic efficiency gains

**TRANSITION:** "Finally, as these models move into sensitive applications, privacy considerations become paramount..."

---

### [SLIDE 50] Privacy-Preserving Relational Learning
**Time:** ~1 min | **Section:** Production & Applications

**SAY:**
> Entity-level differential privacy in relational models isn't just a nice-to-have—it's often a legal requirement for deployment in healthcare, finance, and other regulated industries. This research quantifies the fundamental trade-offs between privacy guarantees and model performance, providing the analysis framework needed for responsible deployment of relational foundation models. Understanding these trade-offs upfront is essential for building systems that can actually be used in privacy-sensitive applications.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content
- Key insight: Quantified privacy-performance trade-offs enable responsible deployment in regulated domains

**TRANSITION:** "These production considerations bring us to our final thoughts on where tabular models are heading..."

---

### [SLIDE 51] Future Outlook
**Time:** ~15s | **Section:** Closing

**SAY:**
> As we look ahead, the tabular modeling landscape is experiencing a fundamental shift from traditional tree-based methods to foundation models. The convergence of better pretraining strategies, scalable architectures, and standardized benchmarks is creating unprecedented opportunities for both research and industry applications.

**CONTEXT** (not spoken -- for presenter reference):
- General thematic content

**TRANSITION:** "Let me crystallize the key insights that are reshaping how we approach tabular data..."

---

### [SLIDE 52] Key Takeaways from NeurIPS 2025
**Time:** ~1 min | **Section:** Closing

**SAY:**
> Four critical developments are redefining tabular modeling this year. First, TabPFN's Nature publication definitively shows foundation models outperform gradient boosting on datasets up to 10,000 rows—that's a massive shift in our baseline expectations. Second, TabDPT demonstrates that pretraining on real tabular data, not just synthetic distributions, accelerates convergence and improves generalization across diverse domains. Third, we're seeing predictable scaling laws emerge, giving us power-law relationships that help plan computational investments with confidence. Finally, the integration of relational database structures as graphs is opening entirely new architectural possibilities for enterprise applications.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "Accurate predictions on small data with a tabular foundation model (TabPFN)" (Hollmann et al., 2025) [Nature]
- Paper: "TabDPT: Real Data Pre-Training for Tabular Foundation Models" (Layer6 AI, 2025) [NeurIPS 2025]
- Key insight: Foundation models are replacing GBTs as the default tabular baseline for medium-sized datasets

**TRANSITION:** "These breakthroughs point toward several critical research directions we need to pursue..."

---

### [SLIDE 53] Future Directions: Scaling, Safety, Usability
**Time:** ~1 min | **Section:** Closing

**SAY:**
> The path forward requires tackling three fundamental challenges. We desperately need linear or subquadratic attention mechanisms—current transformer architectures hit memory walls too quickly for the massive relational datasets we're seeing in practice. TabPFN v2's divide-and-conquer approach is promising, but we need more systematic solutions. Evaluation standardization through RELBench and GraphBench will finally give us apples-to-apples comparisons across different modeling approaches. Perhaps most importantly, we're moving beyond pure numerical tables toward semantically-aware systems that understand column meanings, handle mixed data types, and provide execution safety for agentic SQL systems that can actually be deployed in production environments.

**CONTEXT** (not spoken -- for presenter reference):
- Paper: "TabPFN v2: Divide-and-Conquer for Scalable Inference" (Prior Labs, 2025) [NeurIPS 2025]
- Paper: "Relational Foundation Models: Deep Learning on Relational Databases" (Leskovec et al., 2025) [NeurIPS 2025 Workshop]
- Related benchmarks: RELBench (Stanford), GraphBench
- Key insight: Scaling bottlenecks and safety concerns are the primary barriers to production deployment

**TRANSITION:** "These developments collectively signal that tabular AI is entering a new era of capability and practical impact..."
