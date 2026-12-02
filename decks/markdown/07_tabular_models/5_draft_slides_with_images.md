# 07 Tabular Models at NeurIPS 2025

<!--
REFLOW_PASS: 2026-02-07T04:46:34.193304
GENERATED: 2026-02-07T03:38:26.367784
TOPIC: 07_tabular_models
GENERATOR: enrich_hyperlinks_hybrid.py (Pass 4.5)
-->

---


COHERENCE_SCORE: 4

---

## Slide 1: Executive Summary: Structured Modeling Leap


- TabPFN surpasses gradient-boosted trees on tables up to 10,000 rows
- TabPFN-2.5 extends in-context learning toward 50,000 rows and 2,000 features
- TabDPT proves real-data pretraining improves generalization with power-law scaling
- REL-GNN boosts relational learning performance by up to 25% versus prior hetero-GNNs
- [SQL-of-Thought](https://openreview.net/forum?id=NBDa9012jE) reaches 91.59% Spider execution accuracy via multi-agent correction


*Figure from "Accurate predictions on small data with a tabular foundation model (TabPFN)", not reproduced in this release.*
*Figure N: Normalized average performance (ROC AUC for classification and negative RMSE for regres...*
<!--
ORIGINAL_NUM: 1
SECTION: Opening
SLIDE_TYPE: content
SOURCE_REFS: TabPFN Nature 2025, TabPFN-2.5 Technical Report, TabDPT NeurIPS 2025, New Perspectives in Graph Machine Learning (REL-GNN, TabPFN), SQL-of-Thought OpenReview NeurIPS 2025
FIGURE_NEED: one-slide landscape map linking tabular FMs, relational GNNs, graph transformers, Text-to-SQL
FIGURE_ADDED: assets/figures/slide_01/figure_05_page14.png
SPEAKER_NOTES: NeurIPS 2025 marked a step-change: foundation-style models moved from prototypes to winning on core structured benchmarks. Emphasize the three pillars: tabular FMs, relational/graph modeling, and agentic database interaction.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 2: Agenda


- Revolutionizing Tabular Learning
- Unifying Relational Structure
- Orchestrating Data Agents
- Converging Graph Architectures
- Operationalizing Relational AI
- Future Outlook

<!--
SLIDE_TYPE: agenda
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 3: Revolutionizing Tabular Learning


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Tabular Foundation Models
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 4: TabNet: Interpretable Deep Tabular Learning


- [TabNet](https://arxiv.org/abs/1908.07442) introduces sequential attention for interpretable tabular predictions
- Achieves competitive performance with gradient boosting while providing feature importance
- Uses sparse feature selection at each decision step for explainable reasoning
- Demonstrates that deep learning can match traditional methods on structured data


*Figure from "TabNet: Attentive Interpretable Tabular Learning", not reproduced in this release.*
*Figure 1: Schematic of an iterative feature-selection and input-processing pipeline for tabular i...*
<!--
ORIGINAL_NUM: 31
SECTION: Tabular Foundation Models
SOURCE: Paper #10: TabNet (Google Cloud AI)
FIGURE_NEED: architecture diagram
FIGURE_ADDED: assets/figures/slide_04/figure_01_page2.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 5: TabPFN: Ending GBT Dominance


- Demonstrate consistent wins over boosted trees on datasets up to 10k rows
- Target small-data regimes where tabular models historically favored GBTs
- Leverage transformer in-context learning instead of per-dataset retraining
- Position as first tabular foundation model with broad SOTA claims


*Figure from "Accurate predictions on small data with a tabular foundation model (TabPFN)", not reproduced in this release.*
*Figure N: Normalized ROC AUC versus average end-to-end training and inference time for multiple t...*
<!--
ORIGINAL_NUM: 2
SECTION: Tabular Foundation Models
SLIDE_TYPE: content
SOURCE_REFS: [TabPFN](https://www.nature.com/articles/s41586-024-08328-6) Nature 2025, New Perspectives in Graph Machine Learning (Slide 909)
FIGURE_NEED: benchmark bar chart: TabPFN vs XGBoost/LightGBM across small-data tasks
FIGURE_ADDED: assets/figures/slide_01/figure_06_page15.png
SPEAKER_NOTES: Frame the breakthrough historically: GBTs dominated tabular ML for nearly a decade. TabPFN changes the default baseline for many small-to-mid tabular problems.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 6: ICL for Tables: Core Mechanism


- Use training and test rows jointly in context to predict labels
- Avoid gradient-based finetuning by performing inference-time adaptation
- Treat each dataset as a task described implicitly by examples
- Enable rapid deployment when labels are scarce or tasks change frequently


*Figure from "Accurate predictions on small data with a tabular foundation model (TabPFN)", not reproduced in this release.*
*Figure N: SHAP dependence plots for three features (credit_amount, age, and duration) across thre...*
<!--
ORIGINAL_NUM: 5
SECTION: Tabular Foundation Models
SLIDE_TYPE: content
SOURCE_REFS: New Perspectives in Graph Machine Learning (Slide 909–910)
FIGURE_NEED: illustration of context window containing train rows plus a query row
FIGURE_ADDED: assets/figures/slide_01/figure_07_page16.png
SPEAKER_NOTES: Define in-context learning in tabular terms: examples are the prompt. This slide grounds later scaling and divide-and-conquer techniques.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 7: The Role of Synthetic Priors in Tabular Pretraining


- Generate artificial tables to cover diverse distributions and feature interactions
- Provide cheap supervision signal for many pseudo-tasks at scale
- Miss real-world quirks that synthetic generators fail to replicate
- Motivate hybrid approaches incorporating real datasets during pretraining


*Figure from "TabDPT: Real Data Pre-Training for Tabular Foundation Models", not reproduced in this release.*
*Figure N: (a) Ablation study showing the reduction in predictive performance under different trai...*
<!--
ORIGINAL_NUM: 6
SECTION: Tabular Foundation Models
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: New Perspectives in Graph Machine Learning (Slide 910), TabDPT NeurIPS 2025
FIGURE_NEED: comparison graphic: synthetic table patterns versus real dataset artifacts
FIGURE_ADDED: assets/figures/slide_07/figure_05_page8.png
SPEAKER_NOTES: Synthetic data made TabPFN possible, but it is not the full solution. Set up why TabDPT’s real-data component changes generalization and training efficiency.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 8: TabPFN v2: Heterogeneity Handling


- Address heterogeneous schemas across downstream datasets using pre-trained priors
- Achieve strong in-context learning without parameter updates during inference
- Apply divide-and-conquer inference to reduce quadratic scaling constraints
- Convert model into feature extractor yielding separable representations

<!--
ORIGINAL_NUM: 3
SECTION: Tabular Foundation Models
SLIDE_TYPE: content
SOURCE_REFS: [TabPFN v2](https://openreview.net/forum?id=lQYNmlTwtc) NeurIPS 2025 Poster (lQYNmlTwtc)
FIGURE_NEED: pipeline diagram: sub-sample rows/features → multiple TabPFN runs → ensemble selection
SPEAKER_NOTES: Stress that heterogeneity is the central barrier for tabular pretraining. v2’s key contribution is practical inference across varied tables while remaining retraining-free.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 9: The Context Window Bottleneck: Quadratic Scaling Limits


- Explain quadratic blow-up in both number of rows and features
- Limit naive TFMs to relatively small tables without architectural changes
- Sub-sample rows and features multiple times to manage computation
- Ensemble sub-table predictions using greedy selection for robust final outputs

<!--
ORIGINAL_NUM: 7
SECTION: Tabular Foundation Models
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: New Perspectives in Graph Machine Learning (Slide 913), TabPFN v2 Poster (lQYNmlTwtc)
FIGURE_NEED: complexity plot showing quadratic cost and reduced cost with sub-sampling ensembles
SPEAKER_NOTES: Make scaling concrete: quadratic attention costs create hard caps. Divide-and-conquer plus ensembling is the pragmatic bridge until linear-time methods mature.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 10: TabPFN-2.5: Real-World Scaling


- Scale context to 50,000 samples, enabling broader practical deployment scenarios
- Expand feature handling to 2,000 columns, covering wider enterprise tables
- Report strong results even on benchmarks with 100,000 training samples
- Quantify scaling gain as 5x rows and 4x features over v2

<!--
ORIGINAL_NUM: 4
SECTION: Tabular Foundation Models
SLIDE_TYPE: content
SOURCE_REFS: [TabPFN-2.5](https://storage.googleapis.com/prior-labs-tabpfn-public/reports/TabPFN_2_5_tech_report.pdf) Technical Report
FIGURE_NEED: table comparing v2 versus 2.5 row/feature limits and performance deltas
SPEAKER_NOTES: The story here is feasibility: tabular transformers were blocked by quadratic costs. TabPFN-2.5 pushes limits far enough to matter for many real datasets.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 11: TabDPT: Real Data Pretraining


- Combine retrieval-based in-context learning with self-supervised representation learning
- Incorporate real tabular data to capture signal absent from synthetic generators
- Deliver faster training convergence and better generalization to unseen datasets
- Provide open-source inference and training code for reproducible scaling experiments

<!--
ORIGINAL_NUM: 8
SECTION: Tabular Foundation Models
SLIDE_TYPE: content
SOURCE_REFS: [TabDPT](https://www.cs.toronto.edu/~mvolkovs/NeurIPS2025_TabDPT.pdf) NeurIPS 2025, TabDPT GitHub repositories
FIGURE_NEED: training schematic: retrieval + SSL pretraining → downstream ICL evaluation
SPEAKER_NOTES: TabDPT shifts the field from synthetic-only priors to data-driven pretraining. Highlight the practical contribution: open source enables broader community validation.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 12: TabDPT Scaling Laws: Power Laws


- Show consistent gains as both model size and data size increase
- Fit improvements to power-law behavior analogous to LLM scaling trends
- Validate on CTR23 regression and CC18 classification benchmark suites
- Imply predictable returns for compute and dataset investment decisions

<!--
ORIGINAL_NUM: 9
SECTION: Tabular Foundation Models
SLIDE_TYPE: content
SOURCE_REFS: TabDPT NeurIPS 2025
FIGURE_NEED: log-log scaling plot: performance versus model/data size with power-law fits
SPEAKER_NOTES: This slide is about predictability: tabular FMs appear to scale smoothly. That suggests an emerging engineering playbook similar to language-model scaling.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 13: Unifying Relational Structure


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Relational Foundation Models
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 14: Message Passing Neural Networks: Unifying Framework


- [MPNN](https://arxiv.org/abs/1704.01212) provides unified framework for graph neural network variants
- Decompose graph learning into message, update, and readout functions
- Enable systematic comparison and design of graph architectures
- Establish theoretical foundation for expressivity analysis of graph networks


*Figure from "Graph Attention Networks (GAT)", not reproduced in this release.*
*Figure N: Schematic of an attention-based neighborhood aggregation. Left: computation of attentio...*
<!--
ORIGINAL_NUM: 33
SECTION: Relational Foundation Models
SOURCE: Paper #13: MPNN (Google Research)
FIGURE_NEED: framework diagram
FIGURE_ADDED: assets/figures/slide_15/figure_01_page4.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 15: Graph Attention Networks: Foundation Architecture


- [Graph Attention Networks](https://arxiv.org/abs/1710.10903) enable adaptive neighborhood weighting via attention mechanisms
- Replace fixed aggregation with learned attention coefficients for each neighbor
- Achieve state-of-the-art on node classification without requiring graph structure knowledge
- Form architectural basis for many subsequent graph transformer developments


*Figure from "Graph Attention Networks (GAT)", not reproduced in this release.*
*Figure N: Community-structured network visualization using a force-directed layout. Nodes represe...*
<!--
ORIGINAL_NUM: 32
SECTION: Relational Foundation Models
SOURCE: Paper #11: GAT (Petar Velickovic et al.)
FIGURE_NEED: attention mechanism diagram
FIGURE_ADDED: assets/figures/slide_15/figure_02_page9.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 16: Relational Heterogeneity: What Must Be Modeled


- Represent tables as node types and foreign keys as edge types
- Encode columns spanning text, images, numeric, and time-series modalities
- Unify heterogeneous encoders into one rich node representation
- Avoid losing signal when flattening relational data into single tables


*Figure from "Relational Foundation Models: Deep Learning on Relational Databases", not reproduced in this release.*
*Figure 7: Entity–relationship diagram of the Stack Exchange database schema, showing core tables ...*
<!--
ORIGINAL_NUM: 12
SECTION: Relational Foundation Models
SLIDE_TYPE: content
SOURCE_REFS: New Perspectives in Graph Machine Learning (Slide 733)
FIGURE_NEED: database-to-heterogeneous-graph conversion illustration with multi-modal columns
FIGURE_ADDED: assets/figures/slide_16/figure_09_page13.png
SPEAKER_NOTES: This slide defines the problem REL-GNN and relational transformers solve. The core challenge is fusing modality-specific features while respecting schema structure.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 17: REL-GNN: Composite Message Passing Gains


- Achieve state-of-the-art on most relational tasks with up to 25% improvement
- Outperform traditional hetero-GNN baselines by roughly 11–25% across datasets
- Compose messages across relation types to better capture database structure
- Target relational databases as heterogeneous graphs for unified learning


*Figure from "Relational Foundation Models: Deep Learning on Relational Databases", not reproduced in this release.*
*Figure N: Layered conceptual stack for relational learning with graph neural networks (GNNs), sho...*
<!--
ORIGINAL_NUM: 11
SECTION: Relational Foundation Models
SLIDE_TYPE: content
SOURCE_REFS: REL-GNN NeurIPS 2025 Paper, New Perspectives in Graph Machine Learning (Slide 732)
FIGURE_NEED: relational graph diagram with composite message passing across edge types
FIGURE_ADDED: assets/figures/slide_16/figure_10_page15.png
SPEAKER_NOTES: REL-GNN is the headline relational modeling win: large, consistent improvements across tasks. Emphasize that the relational view unlocks better inductive bias than table-by-table modeling.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 18: Hypergraph Neural Networks: Beyond Pairwise Relations


- Implicit [hypergraph neural networks](https://arxiv.org/abs/2311.06152) with stability guarantees
- Captures higher-order interactions beyond traditional graph edges
- Provable convergence and generalization bounds for complex relational structures

<!--
ORIGINAL_NUM: 47
SECTION: Relational Foundation Models
SOURCE: NeurIPS: Implicit Hypergraph Neural Networks: A S
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 19: Higher-Order GNNs: Richer Interactions


- Model multi-hop and k-tuple interactions beyond simple pairwise edges
- Improve expressivity for motifs, substructures, and complex relational patterns
- Trade computational cost for accuracy on tasks needing structural reasoning
- Complement foundation approaches where higher-order bias remains beneficial

<!--
ORIGINAL_NUM: 14
SECTION: Relational Foundation Models
SLIDE_TYPE: content
SOURCE_REFS: New Perspectives in Graph Machine Learning (Slide 1022)
FIGURE_NEED: diagram contrasting standard message passing with k-tuple/higher-order interactions
SPEAKER_NOTES: Higher-order methods remain relevant even as transformers grow. The key message is targeted expressivity: some domains need explicit modeling of complex substructures.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 20: Relational Transformer: No-Update Prediction


- Apply multiple attention mechanisms to relational data for prediction
- Operate without explicit parameter updates, aligning with in-context generalization
- Support reasoning across tables and relations without manual feature joining
- Enable versatile deployment across varying database schemas and tasks

<!--
ORIGINAL_NUM: 20
SECTION: Relational Foundation Models
SLIDE_TYPE: content
SOURCE_REFS: New Perspectives in Graph Machine Learning (Slide 785)
FIGURE_NEED: architecture diagram: relational schema inputs → multi-attention blocks → predictions
SPEAKER_NOTES: Connect relational transformers to the in-context paradigm: predictions can be made without finetuning. This reduces operational burden when databases and tasks change frequently.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 21: Zero-Shot Relational Generalization


- Generalize to unseen databases and unseen tasks after pretraining
- Enable “talk-to-your-data” workflows with natural language predictive queries
- Return answers by executing predictions iteratively as user questions evolve
- Reduce integration time for analytics and ML over enterprise databases

<!--
ORIGINAL_NUM: 21
SECTION: Relational Foundation Models
SLIDE_TYPE: content
SOURCE_REFS: New Perspectives in Graph Machine Learning (Slide 812)
FIGURE_NEED: user-to-database loop diagram: NL question → model → query/prediction → answer → follow-up
SPEAKER_NOTES: The emphasis is interactive usability: models become interfaces, not just batch predictors. Highlight the operational implication—less per-database customization.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 22: The Vision: Towards Task-Agnostic Relational Learning


- Argue for pre-trained relational models replacing many bespoke GNN pipelines
- Enable rapid adaptation across databases without per-task architecture redesign
- Align with vision of “end of task-specific GNNs” for relational workloads
- Support interactive, general-purpose learning over structured enterprise schemas

<!--
ORIGINAL_NUM: 13
SECTION: Relational Foundation Models
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: New Perspectives in Graph Machine Learning (Jure Leskovec talk, Slide 19)
FIGURE_NEED: before/after diagram: many task-specific models versus one relational foundation model
SPEAKER_NOTES: Position this as a strategic shift: organizations want one model family for many relational tasks. Relational foundation models mirror how LLMs replaced many NLP pipelines.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 23: Orchestrating Data Agents


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Agents & Text-to-SQL
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 24: Text-to-SQL: Shift to Large Models


- Trace evolution from IRNet and Bridge to pretrained systems like RESD-SQL
- Highlight current era dominated by large-model approaches including DIN-SQL and CHESS
- Improve robustness through stronger priors and better reasoning procedures
- Reframe Text2SQL as planning-plus-verification rather than single-pass decoding

<!--
ORIGINAL_NUM: 24
SECTION: Agents & Text-to-SQL
SLIDE_TYPE: content
SOURCE_REFS: Text-to-SQL survey OpenReview (dHAPEcxyLv)
FIGURE_NEED: timeline graphic of Text-to-SQL methods across model generations
SPEAKER_NOTES: Situate SQL-of-Thought within a broader transition: large pretrained models changed the baseline. The key shift is procedural reasoning and verification rather than pure generation.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 25: SQL-of-Thought: Multi-Agent Text-to-SQL


- Decompose Text2SQL into schema linking, planning, generation, and correction stages
- Coordinate specialized agents to reduce end-to-end SQL generation errors
- Introduce taxonomy-guided dynamic error modification using in-context learning
- Remove the duplicate bullet, keep only: 'Multi-agent framework achieves 91.59% execution accuracy on [Spider](https://yale-lily.github.io/spider) benchmark, combining planning agents, SQL generation, and error correction in iterative loops'
- Multi-agent framework achieves 91.59% execution accuracy on Spider benchmark
- Combines planning agents, SQL generation, and error correction in iterative loops

<!--
ORIGINAL_NUM: 23
SECTION: Agents & Text-to-SQL
SLIDE_TYPE: content
SOURCE_REFS: [SQL-of-Thought](https://openreview.net/forum?id=NBDa9012jE) OpenReview NeurIPS 2025
FIGURE_NEED: agent pipeline diagram with feedback loop for guided correction
SPEAKER_NOTES: This slide captures the core architectural novelty: multi-agent decomposition plus a guided correction loop. Emphasize the metric—91.59% execution accuracy is state-of-the-art level.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 26: Multi-Agent Architectures in Text-to-SQL


- Agent-inspired frameworks with specialized expert modules
- Collaborative reasoning for complex query decomposition
- Performance gains through multi-expert coordination

<!--
ORIGINAL_NUM: 45
SECTION: Agents & Text-to-SQL
SOURCE: NeurIPS: AGENTIQL: An Agent-Inspired Multi-Expert
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 27: The Last Mile: Natural Language Data Interfaces


- Enable iterative natural language querying with predictive answers over databases
- Shorten analytics cycles by reducing manual SQL authoring and debugging
- Create continuous loop where execution results guide subsequent user questions
- Raise importance of correctness, provenance, and execution-safe query generation

<!--
ORIGINAL_NUM: 25
SECTION: Agents & Text-to-SQL
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: New Perspectives in Graph Machine Learning (Slide 812)
FIGURE_NEED: human-in-the-loop interaction flow with execution feedback and safety checks
SPEAKER_NOTES: Focus on product implications rather than model internals. Interactive interfaces increase user leverage but require guardrails for correctness and safe execution.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 28: Converging Graph Architectures


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Architectural Convergence
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 29: ConTextTab: Semantics-Aware Tabular Learning


- Use specialized embeddings to represent different tabular modalities and metadata
- Train on large-scale real-world tables to improve semantic robustness
- Achieve competitive SOTA across benchmarks while excelling on CARTE
- Elevate meaning-rich tables where column semantics drive predictive performance

<!--
ORIGINAL_NUM: 10
SECTION: Architectural Convergence
SLIDE_TYPE: content
SOURCE_REFS: ConTextTab NeurIPS 2025 Paper, ConTextTab GitHub
FIGURE_NEED: embedding diagram showing modality-specific encoders feeding a unified transformer
SPEAKER_NOTES: ConTextTab addresses a gap: many enterprise tables require semantic understanding, not only numeric pattern matching. CARTE results indicate strong gains on language-heavy columns.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 30: Unifying GNNs and Transformers via Spectral Theory


- Show tuned classical GNNs can match or exceed SOTA graph transformers
- Reinterpret transformer as global-aware graph filter with band-pass characteristics
- Achieve linear complexity by reformulating attention through graph spectrum lens
- Guide hybrid designs selecting inductive bias and efficiency per task

<!--
ORIGINAL_NUM: 19
SECTION: Architectural Convergence
TITLE_IMPROVED: true
SLIDE_TYPE: content
SOURCE_REFS: Bridging GNNs and Transformers NeurIPS 2025 Paper
FIGURE_NEED: spectral filter visualization comparing GNN low-pass and transformer band-pass behavior
SPEAKER_NOTES: Avoid framing as a winner-takes-all competition. The key is understanding: spectral interpretation explains when transformers help and how to make them efficient.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 31: UGCFormer: Linear-Time Graph Transformer


- Introduce universal graph cross-attention transformer with linear computational complexity
- Learn topology and node attribute representations via dual cross-attention module
- Scale to larger graphs by avoiding quadratic attention over all nodes
- Provide unified framework for diverse graph tasks and input feature types

<!--
ORIGINAL_NUM: 16
SECTION: Architectural Convergence
SLIDE_TYPE: content
SOURCE_REFS: UGCFormer NeurIPS 2025 Paper
FIGURE_NEED: module diagram of Dual Cross-attention (DCA) with linearized computation path
SPEAKER_NOTES: UGCFormer targets the central blocker for graph transformers: attention cost. The dual cross-attention design explicitly couples structure and attributes without quadratic blowups.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 32: Subgraphformer: Compositional Graph Learning


- [Subgraphformer](https://arxiv.org/abs/2402.08450) applies transformers to subgraph representations for improved expressivity
- Decomposes graphs into meaningful substructures before applying attention mechanisms
- Achieves better performance on tasks requiring motif and pattern recognition
- Bridges local graph structure with global transformer reasoning capabilities


*Figure from "Subgraphformer: Compositional Graph Transformers", not reproduced in this release.*
*Figure N: Overview of the proposed model pipeline. The method constructs a product graph, augment...*
<!--
ORIGINAL_NUM: 36
SECTION: Architectural Convergence
SOURCE: Paper #19: Subgraphformer
FIGURE_NEED: subgraph decomposition diagram
FIGURE_ADDED: assets/figures/slide_32/figure_02_page5.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 33: PPGN: Provably Powerful Graph Networks


- [PPGN](https://arxiv.org/abs/1905.11136) achieves maximum theoretical expressivity for graph neural networks
- Prove equivalence to 2-WL graph isomorphism test through higher-order tensors
- Demonstrate concrete gains on graph classification benchmarks requiring structural reasoning
- Establish upper bounds for what standard message passing can achieve


*Figure from "PPGN: Provably Powerful Graph Networks", not reproduced in this release.*
*Figure N: Schematic of a multi-branch MLP fusion module. The input feature X is processed by thre...*
<!--
ORIGINAL_NUM: 34
SECTION: Architectural Convergence
SOURCE: Paper #14: PPGN (Weizmann Institute)
FIGURE_NEED: expressivity comparison chart
FIGURE_ADDED: assets/figures/slide_33/figure_01_page6.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 34: Persistent Homology for Graph Understanding


- [RePHINE](https://arxiv.org/abs/2311.06152) integrates topological data analysis with graph neural networks
- Captures persistent topological features that standard GNNs miss
- Improves performance on tasks requiring global structural understanding
- Provides mathematical foundation for topology-aware graph representation learning


*Figure from "RePHINE: Persistent Homology for Graph Neural Networks", not reproduced in this release.*
*Figure 1: Summary of the paper’s theoretical contributions, organized by topic (vertex-level filt...*
<!--
ORIGINAL_NUM: 38
SECTION: Architectural Convergence
SOURCE: Paper #18: RePHINE
FIGURE_NEED: topological feature extraction diagram
FIGURE_ADDED: assets/figures/slide_34/figure_01_page2.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 35: Riemannian Graph Foundation Models


- RiemannGFM extends graph foundation models to non-Euclidean geometric spaces
- Captures hierarchical and curved relationships in graph-structured data
- Demonstrates improved performance on biological and social network tasks
- Provides geometric inductive bias for complex relational structures


*Figure from "RiemannGFM: Graph Foundation Models with Riemannian Geometry", not reproduced in this release.*
*Figure 1: Overview of a geometry-aware learning pipeline combining bundle convolution on graphs w...*
<!--
ORIGINAL_NUM: 39
SECTION: Architectural Convergence
SOURCE: Paper #15: RiemannGFM
FIGURE_NEED: geometric embedding space visualization
FIGURE_ADDED: assets/figures/slide_35/figure_01_page3.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 36: Graph Transformer Transferability to Larger Graphs


- Prove transformers trained on small graphs generalize to larger graphs
- Assume mild conditions to achieve scalable generalization comparable to GNNs
- Reduce reliance on training directly on massive graphs for deployment
- Motivate curriculum strategies from small to large graph regimes

<!--
ORIGINAL_NUM: 18
SECTION: Architectural Convergence
SLIDE_TYPE: content
SOURCE_REFS: Graph Transformers transferability NeurIPS 2025 Paper
FIGURE_NEED: conceptual plot: train on small graphs → test on larger graphs with stable performance
SPEAKER_NOTES: This slide addresses a practical fear: training only on small graphs might not transfer. The claim is reassuring—under assumptions, transformers can scale similarly to GNNs.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 37: G²PM: Generative Pretraining at Scale


- Scale generative graph pattern learning up to 60M parameters on ogbn-arxiv
- Outperform prior generative methods that plateau around roughly 3M parameters
- Continue improving with model size, indicating favorable scaling behavior
- Release implementation to support replication and extension by researchers

<!--
ORIGINAL_NUM: 17
SECTION: Architectural Convergence
SLIDE_TYPE: content
SOURCE_REFS: G²PM NeurIPS 2025 Paper, G²PM GitHub
FIGURE_NEED: scaling curve: performance versus parameters comparing G²PM to plateauing baselines
SPEAKER_NOTES: G²PM provides evidence that graph generative pretraining can scale like other foundation paradigms. Stress the empirical result: improvements continue at much larger parameter counts.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 38: Synthetic Graph Data Generation for Scaling


- Diffusion models for generating synthetic graph training data
- Cross-domain transfer learning through synthetic data augmentation
- Addressing data scarcity in specialized relational domains

<!--
ORIGINAL_NUM: 44
SECTION: Architectural Convergence
SOURCE: NeurIPS: Cross-Domain Graph Data Scaling: A Showc
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 39: Operationalizing Relational AI


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Production & Applications
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 40: Uncertainty-Aware Tabular Foundation Models


- Uncertainty quantification for foundation model reliability
- Model selection guided by prediction confidence
- Critical for high-stakes domains like drug discovery

<!--
ORIGINAL_NUM: 46
SECTION: Production & Applications
SOURCE: NeurIPS: Uncertainty-Guided Model Selection for T
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 41: Tabular Model Robustness: Meta-Feature Distribution Shifts


- Meta-feature based evaluation of tabular model robustness
- Understanding performance degradation under realistic distribution shifts
- Benchmark framework for assessing real-world tabular model reliability

<!--
ORIGINAL_NUM: 48
SECTION: Production & Applications
SOURCE: NeurIPS: Evaluating robustness of tabular models
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 42: TF-GNN: Production-Scale Graph Infrastructure


- Provide library support for deploying graph learning in TensorFlow ecosystems
- Enable consistent tooling across research, training, and large-scale serving
- Support major products including Maps, YouTube, and Google Cloud workflows
- Lower barrier for teams integrating graph structured data into neural models
- [TF-GNN](https://arxiv.org/abs/2207.03522) provides end-to-end graph learning infrastructure for TensorFlow
- Enables seamless scaling from research prototypes to production deployment

<!--
ORIGINAL_NUM: 15
SECTION: Production & Applications
SLIDE_TYPE: content
SOURCE_REFS: New Perspectives in Graph Machine Learning (Slide 926), TF-GNN paper (2022)
FIGURE_NEED: stack diagram: data ingestion → TF-GNN training → serving in production systems
SPEAKER_NOTES: Infrastructure determines adoption: TF-GNN exemplifies production readiness. Use this to connect research advances with operational deployment constraints.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 43: RELBench: Realistic Relational Evaluation


- Provide benchmark suite spanning multiple relational databases and task sets
- Standardize evaluation for zero-shot and few-shot relational learning claims
- Encourage comparable reporting across models using consistent database splits
- Accelerate iteration by exposing generalization gaps across schemas

<!--
ORIGINAL_NUM: 22
SECTION: Production & Applications
SLIDE_TYPE: content
SOURCE_REFS: New Perspectives in Graph Machine Learning ([RELBench](https://relbench.stanford.edu/) mention)
FIGURE_NEED: benchmark overview: multiple databases → multiple tasks → standardized metrics
SPEAKER_NOTES: Benchmarks are infrastructure for progress. RELBench addresses the fragmentation problem: many papers evaluate on incompatible relational datasets and tasks.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 44: Applications and Benchmark Modernization


- Apply graph learning to hardware circuits and hypergraph-like chip design data
- Target SAT solving and verification tasks with real industrial combinatorial structure
- Expand beyond QM9 and ZINC using [GraphBench](https://github.com/graphdeeplearning/benchmarking-gnns) for more realistic evaluation
- Anchor benchmarks in meaningful applications to avoid overfitting academic proxies

<!--
ORIGINAL_NUM: 28
SECTION: Production & Applications
SLIDE_TYPE: content
SOURCE_REFS: New Perspectives in Graph Machine Learning (Slides 972, 1094), GraphBench 2025
FIGURE_NEED: application montage: circuits, SAT graphs, social interactions, molecules, plus GraphBench logo
SPEAKER_NOTES: Tie model advances to where they matter: industrial and scientific problems. The benchmark shift is crucial—better tasks produce better models and more honest comparisons.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 45: Species-Aware Biological Graph Networks


- CentaurGNN incorporates species-specific biological knowledge into graph architectures
- Addresses cross-species transfer learning for genomic and proteomic data
- Demonstrates domain-specific graph neural network design for life sciences
- Enables drug discovery and biological pathway analysis across organisms


*Figure from "RePHINE: Persistent Homology for Graph Neural Networks", not reproduced in this release.*
*Figure N: Side-by-side comparison of two similar hierarchical graph substructures, each with a to...*
<!--
ORIGINAL_NUM: 40
SECTION: Production & Applications
SOURCE: Paper #12: CentaurGNN (Fauna Bio)
FIGURE_NEED: biological network diagram
FIGURE_ADDED: assets/figures/slide_34/figure_02_page4.png
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 46: Graph RAG: Augmenting Foundation Models with Retrieved Knowledge


- RAG4GFM addresses knowledge gaps in graph foundation models through retrieval
- Graph-specific retrieval mechanisms enhance foundation model capabilities
- Scalable approach for incorporating external graph knowledge at inference time

<!--
ORIGINAL_NUM: 42
SECTION: Production & Applications
SOURCE: NeurIPS: RAG4GFM: Bridging Knowledge Gaps in Grap
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 47: XNNTab: Fully Interpretable Neural Tabular Models


- Use sparse autoencoder to learn dictionary of monosemantic latent features
- Provide end-to-end interpretability rather than post-hoc feature attribution
- Maintain predictive modeling while exposing human-readable feature concepts
- Address compliance-driven domains needing transparent decision logic

<!--
ORIGINAL_NUM: 26
SECTION: Production & Applications
SLIDE_TYPE: content
SOURCE_REFS: XNNTab NeurIPS 2025 Paper
FIGURE_NEED: diagram: SAE dictionary features → predictor → explanation mapping to original columns
SPEAKER_NOTES: Interpretability is re-entering as a first-class objective. XNNTab suggests neural models can be transparent by construction, not only via explainability add-ons.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 48: GNN Interpretability: From Black Box to Natural Language


- GnnXemplar generates natural language explanations for GNN decisions
- Exemplar-based approach bridges gap between local and global interpretability
- Critical for deploying graph models in high-stakes relational domains

<!--
ORIGINAL_NUM: 41
SECTION: Production & Applications
SOURCE: NeurIPS: GnnXemplar: Exemplars to Explanations -
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 49: NPE-PFN: Bayesian Inference with TabPFN


- Repurpose TabPFN as autoregressive conditional density estimator for SBI tasks
- Reduce simulation requirements by orders of magnitude versus competing methods
- Improve simulation efficiency while preserving posterior approximation quality
- Extend tabular foundation models beyond supervised prediction into inference

<!--
ORIGINAL_NUM: 27
SECTION: Production & Applications
SLIDE_TYPE: content
SOURCE_REFS: NPE-PFN NeurIPS 2025 Paper
FIGURE_NEED: comparison chart: simulations needed versus accuracy across SBI baselines and NPE-PFN
SPEAKER_NOTES: This is a strong example of cross-domain reuse: a tabular FM becomes an inference engine. Emphasize the practical win—far fewer simulations can transform scientific workflows.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 50: Privacy-Preserving Relational Learning


- Entity-level differential privacy in graph and relational models
- Trade-offs between privacy guarantees and model performance
- Implications for deployment of relational foundation models

<!--
ORIGINAL_NUM: 43
SECTION: Production & Applications
SOURCE: NeurIPS: Differentially Private Relational Learni
ENRICHMENT_PASS: 2
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 51: Future Outlook


<!-- BANNER SLIDE - Section divider -->

<!--
SLIDE_TYPE: banner
SECTION: Closing
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 52: Key Takeaways from NeurIPS 2025


- Confirm [TabPFN](https://www.nature.com/articles/s41586-024-08328-6) wins over GBTs up to 10k rows, shifting tabular baselines
- Adopt real-data pretraining after [TabDPT](https://www.cs.toronto.edu/~mvolkovs/NeurIPS2025_TabDPT.pdf) shows faster convergence and better generalization
- Use scaling laws to plan compute investments via predictable power-law returns
- Model databases as graphs where REL-GNN delivers up to 25% gains
- Advance agentic Text-to-SQL where [SQL-of-Thought](https://openreview.net/forum?id=NBDa9012jE) reaches 91.59% on Spider

<!--
ORIGINAL_NUM: 29
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: TabPFN Nature 2025, TabDPT NeurIPS 2025, REL-GNN NeurIPS 2025, SQL-of-Thought OpenReview NeurIPS 2025
FIGURE_NEED: summary scoreboard table listing models with their headline metrics
SPEAKER_NOTES: This slide consolidates the non-overlapping headline results into a single narrative. Reinforce that progress spans modeling, scaling, and user-facing database interaction.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

## Slide 53: Future Directions: Scaling, Safety, Usability


- Pursue linear or subquadratic tabular and graph attention for larger contexts
- Standardize evaluations using [RELBench](https://relbench.stanford.edu/) and [GraphBench](https://github.com/graphdeeplearning/benchmarking-gnns) to measure true generalization
- Integrate semantics and multimodality deeper for enterprise tables and relational schemas
- Harden agentic SQL systems with execution safety, provenance, and error taxonomies
- - Expand interpretability-by-design for regulated deployments

<!--
ORIGINAL_NUM: 30
SECTION: Closing
SLIDE_TYPE: content
SOURCE_REFS: TabPFN-2.5 Technical Report, TabDPT NeurIPS 2025, RELBench (Stanford mention), GraphBench 2025, SQL-of-Thought OpenReview NeurIPS 2025, XNNTab NeurIPS 2025
FIGURE_NEED: roadmap diagram: efficiency → benchmarks → multimodality → agent safety → interpretability
SPEAKER_NOTES: Future work clusters into five priorities: efficiency, evaluation, semantics, safe agentic execution, and interpretability. Emphasize that adoption hinges on reliability and cost, not only accuracy.
REFLOW_PASS: 3
SANITY_CHECK_PASS: 4
-->

---

<!-- SANITY_CHECK: 2026-02-07T05:28:32.848934 -->
<!-- QUALITY: needs_fixes -->
<!-- ISSUES_FIXED: 7 -->
<!-- SLIDES_REMOVED: 0 -->

<!-- Hyperlinks enriched (hybrid): 2026-02-07T05:35:48.476396 -->
<!-- Dictionary links: 0, Agent links: 15, Total: 15 -->

<!-- Images added: 2026-02-07T08:17:40.814222 -->
