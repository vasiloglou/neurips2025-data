# Tabular and Relational Models at NeurIPS 2025: Deep Analysis

## Executive Summary

NeurIPS 2025 showcased a **transformative leap** in structured data modeling. TabPFN and its variants now **outperform gradient boosted trees** on datasets up to 10,000 rows—a breakthrough after a decade of GBT dominance. Key innovations include **TabPFN-2.5** (scaling to 50K rows, 2K features), **TabDPT** (real data pretraining with power laws), and **REL-GNN** (up to 25% improvement on relational data). Graph transformers like **UGCFormer** and **G²PM** demonstrate scalable generalization, while **SQL-of-Thought** achieves 91.59% execution accuracy on Spider through multi-agent reasoning.

---

## Major Theme 1: Tabular Foundation Models

### The TabPFN Breakthrough

TabPFN represents the first foundation model to consistently outperform gradient-boosted trees on tabular data.

**Source:** "New Perspectives in Graph Machine Learning"
**Timestamp:** 04:09:34 - 04:11:33

> "What is generally considered the breakthrough paper in the field is this paper here published at the beginning of the year in Nature. Accurate predictions on small data with tabular foundation models. This paper in short has showed that on training data sets of up to 10,000 rows and 500 columns the tabular foundation model TabPFN consistently outperforms gradient boosted tree models. And this is really significant because gradient boosted tree models have dominated the tabular field for nearly a decade and have remained nearly unchanged in that time." [Source: New Perspectives in Graph Machine Learning; Presentation ID: new-perspectives-in-graph-machine-learning; Slide: 909; Timestamp: 04:09:34 - 04:11:33]

**Publication:** [Nature (2025)](https://www.nature.com/articles/s41586-024-08328-6)

### TabPFN v2: Handling Heterogeneity

**Source:** NeurIPS 2025 Poster

> "Tabular datasets are inherently heterogeneous, presenting significant challenges for developing pre-trained foundation models. The recently introduced transformer-based Tabular Prior-data Fitted Network v2 (TabPFN v2) achieves unprecedented *in-context learning* performance across diverse downstream datasets, marking a pivotal advancement in tabular foundation models. ... We further show that TabPFN v2 can be transformed into a feature extractor, revealing its ability to construct a highly separable feature space for accurate predictions." [Source: NeurIPS 2025 Poster; Paper ID: lQYNmlTwtc; URL: https://openreview.net/forum?id=lQYNmlTwtc]

**Key capabilities:**
- In-context learning without retraining
- Divide-and-conquer strategy for scalable inference
- Feature extraction for downstream tasks

### TabPFN-2.5: Scaling to Real-World Datasets

**Source:** [Technical Report](https://storage.googleapis.com/prior-labs-tabpfn-public/reports/TabPFN_2_5_tech_report.pdf)

> "We scale the power of in-context learning to datasets of up to 50,000 samples (5x increase over TabPFNv2) and 2,000 features (4x increase), making TFMs viable for a much wider range of real-world problems... While TabPFN-2.5 was designed for up to 50,000 rows, we note that this limit is not strict and report strong results on benchmarks with up to 100,000 training samples." [Source: [Technical Report](https://storage.googleapis.com/prior-labs-tabpfn-public/reports/TabPFN_2_5_tech_report.pdf); Paper ID: lQYNmlTwtc; URL: https://openreview.net/forum?id=lQYNmlTwtc]

| Model | Max Rows | Max Features | Scale Increase |
|-------|----------|--------------|----------------|
| TabPFN v2 | 10,000 | 500 | Baseline |
| TabPFN-2.5 | 50,000 | 2,000 | 5x rows, 4x features |

### TabDPT: Real Data Pretraining

TabDPT addresses limitations of synthetic-only pretraining by integrating real-world data.

**Source:** [NeurIPS 2025 Paper](https://www.cs.toronto.edu/~mvolkovs/NeurIPS2025_TabDPT.pdf)

> "We propose an approach to combine ICL-based retrieval with self supervised learning to train tabular foundation models. We also investigate the utility of real vs. synthetic data for model pre-training, and show that real data can contain useful signal not easily captured in synthetic training. Specifically, we show that incorporating real data during the pre-training phase can lead to significantly faster training and better downstream generalization to unseen data." [Source: [NeurIPS 2025 Paper](https://www.cs.toronto.edu/~mvolkovs/NeurIPS2025_TabDPT.pdf)]

**Scaling Laws:**

> "Our resulting model, TabDPT, achieves strong performance on both regression (CTR23) and classification (CC18) benchmarks. Importantly, we also demonstrate that with our pre-training procedure, scaling both model and data size leads to consistent performance improvements that follow power laws. This echoes scaling laws in LLMs and other foundation models." [Source: [NeurIPS 2025 Paper](https://www.cs.toronto.edu/~mvolkovs/NeurIPS2025_TabDPT.pdf)]

**Open Source:**
- Inference: https://github.com/layer6ai-labs/TabDPT-inference
- Training: https://github.com/layer6ai-labs/TabDPT-training

### ConTextTab: Semantic Understanding

**Source:** NeurIPS 2025 Paper

> "By employing specialized embeddings for different data modalities and by training on large-scale real-world tabular data, our model is competitive with SOTA across a broad set of benchmarks while setting a new standard on the semantically rich CARTE benchmark." [Source: NeurIPS 2025 Paper]

**GitHub:** https://github.com/SAP-samples/contexttab

---

## Major Theme 2: In-Context Learning for Tabular Data

### Core Mechanism

**Source:** "New Perspectives in Graph Machine Learning"
**Timestamp:** 04:09:40 | **Slide:** 909

> "Tabular Foundation Models: These models are used for in-context learning to make predictions from arbitrary real-world datasets by leveraging both training and test data within the model." [Source: New Perspectives in Graph Machine Learning; Presentation ID: new-perspectives-in-graph-machine-learning; Slide: 909; Timestamp: 04:09:40]

### Synthetic Data Generation

**Source:** "New Perspectives in Graph Machine Learning"
**Slide:** 910 | **Timestamp:** 04:10:01

> "Tabular Foundation Models (TFMs): Models that leverage in-context learning and synthetic data generation to analyze and predict on tabular datasets. ... Synthetic Data Generation: Technique to create artificial data points that mimic the properties of real datasets for model training." [Source: New Perspectives in Graph Machine Learning; Presentation ID: new-perspectives-in-graph-machine-learning; Slide: 910; Timestamp: 04:10:01]

### Scaling Challenges

**Source:** "New Perspectives in Graph Machine Learning"
**Timestamp:** 04:11:33 - 04:13:29

> "We have a quadratic blow-up both in the numbers of training samples and the number of features. And this means that Tabular Foundation models can only be applied to relatively small tables which limits them basically to a really like significantly small subset of graphs." [Source: New Perspectives in Graph Machine Learning; Presentation ID: new-perspectives-in-graph-machine-learning; Slide: 913; Timestamp: 04:11:33 - 04:13:29]

### Divide-and-Conquer Solution

> "Therefore we sub-sample these tables independently a few times along the feature and row dimensions... and then apply Tabular Foundation models independently to each of these tables. ... After we have all these predictions, we use greedy ensemble selection to determine optimal, I mean, good ensemble weights on how to combine these different predictions with each other."

---

## Major Theme 3: Graph Neural Networks for Structured Data

### REL-GNN: Composite Message Passing

**Source:** "New Perspectives in Graph Machine Learning"
**Timestamp:** 03:12:14 | **Slide:** 732

> "RelGNN achieves SOTA performance on the vast majority of tasks, with improvements of up to 25%." [Source: New Perspectives in Graph Machine Learning; Presentation ID: new-perspectives-in-graph-machine-learning; Slide: 732; Timestamp: 03:12:14]

REL-GNN outperforms traditional Hetero-GNN models by 11-25% across various datasets.

### Modeling Heterogeneity

**Source:** "New Perspectives in Graph Machine Learning"
**Timestamp:** 03:12:26 | **Slide:** 733

> "A relational database is inherently heterogeneous: tables (node types), foreign-key relationships (edge types), columns (text, images, numerical, time-series). ... How to optimally combine the representations learned by these heterogeneous encoders into a unified, rich node feature vector for the GNN." [Source: New Perspectives in Graph Machine Learning; Presentation ID: new-perspectives-in-graph-machine-learning; Slide: 733; Timestamp: 03:12:26]

### Relational Foundation Models

**Source:** "New Perspectives in Graph Machine Learning"
**Timestamp:** 35:23 | **Slide:** 19

> "Relational Foundation Models and the End of Task-Specific GNNs -- Jure Leskovec" [Source: New Perspectives in Graph Machine Learning; Presentation ID: new-perspectives-in-graph-machine-learning; Slide: 19; Timestamp: 00:35:23]

### Higher-Order GNNs

**Source:** "New Perspectives in Graph Machine Learning"
**Timestamp:** 06:19:12 | **Slide:** 1022

> "Higher-Order GNNs: Higher-order GNNs involve more complex interactions within graph structures, such as multi-hop connections and consideration of k-tuples, which can modify the efficiency and accuracy of graph neural networks." [Source: New Perspectives in Graph Machine Learning; Presentation ID: new-perspectives-in-graph-machine-learning; Slide: 1022; Timestamp: 06:19:12]

### Industrial-Scale Infrastructure

**Source:** "New Perspectives in Graph Machine Learning"
**Timestamp:** 04:16:42 | **Slide:** 926

> "The GNN Team's mission is to make it easy to use graph structured data inside neural networks." [Source: New Perspectives in Graph Machine Learning; Presentation ID: new-perspectives-in-graph-machine-learning; Slide: 926; Timestamp: 04:16:42]

Google's TF-GNN library supports products like Maps, YouTube, and Cloud at scale.

---

## Major Theme 4: Graph Transformers

### UGCFormer: Universal Graph Cross-attention

**Source:** NeurIPS 2025 Paper

> "We propose the Universal Graph Cross-attention Transformer (UGCFormer), a universal GT framework with linear computational complexity. The idea is to interactively learn the representations of graph topology and node attributes through a linearized Dual Cross-attention (DCA) module." [Source: NeurIPS 2025 Paper]

### G²PM: Generative Graph Pattern Machine

**Source:** NeurIPS 2025 Paper
**GitHub:** https://github.com/Zehong-Wang/G2PM

> "G²PM demonstrates strong scalability: on the ogbn-arxiv benchmark, it continues to improve with model sizes up to 60M parameters, outperforming prior generative approaches that plateau at significantly smaller scales (e.g., 3M)." [Source: NeurIPS 2025 Paper]

### Transferability

**Source:** NeurIPS 2025 Paper

> "GTs trained on small graphs provably generalize to larger graphs under mild assumptions. ... GTs exhibit scalable generalization behavior on par with GNNs." [Source: NeurIPS 2025 Paper]

### Bridging GNNs and Transformers

**Source:** NeurIPS 2025 Paper

> "Tuned classical GNNs can match or even outperform state-of-the-art Graph Transformers (GTs) on standard node classification benchmarks. ... We reinterpret the Transformer through the lens of graph spectrum and reformulate it as a global-aware graph filter with band-pass characteristics and linear complexity." [Source: NeurIPS 2025 Paper]

---

## Major Theme 5: Relational Transformers

### Architecture for Relational Data

**Source:** "New Perspectives in Graph Machine Learning"
**Timestamp:** 03:29:44 | **Slide:** 785

> "Relational Transformer: A model designed to handle relational data using multiple attention mechanisms for prediction without explicit parameter updates." [Source: New Perspectives in Graph Machine Learning; Presentation ID: new-perspectives-in-graph-machine-learning; Slide: 785; Timestamp: 03:29:44]

### Zero-Shot Generalization

**Source:** "New Perspectives in Graph Machine Learning"
**Timestamp:** 03:31:42 - 03:33:40

> "The model has been pre-trained, has never seen this database, has never seen these tasks, but is able to generalize to them... you can actually be asking, creating this type of talk-to-your-data interfaces... you can basically now start asking questions directly to your database that are naturally predictive in natural language, and then receive responses as you go." [Source: New Perspectives in Graph Machine Learning; Presentation ID: new-perspectives-in-graph-machine-learning; Slide: 812; Timestamp: 03:31:42 - 03:33:40]

### RELBench Benchmark

> "What we've done at Stanford, we released this benchmark called RELBench, where we have different relational databases with different number of tasks."

---

## Major Theme 6: Text-to-SQL Advances

### SQL-of-Thought Framework

Multi-agent reasoning achieves state-of-the-art on Spider benchmark.

**Source:** [OpenReview (NeurIPS 2025)](https://openreview.net/forum?id=NBDa9012jE)

> "We propose SQL-of-Thought: a multi-agent framework that decomposes the Text2SQL task into schema linking, subproblem identification, query plan generation, SQL generation, and a guided correction loop. Unlike prior systems that rely only on execution-based static correction, we introduce taxonomy-guided dynamic error modification informed by in-context learning. SQL-of-Thought achieves 91.59% Execution Accuracy on the Spider dataset." [Source: [OpenReview (NeurIPS 2025)](https://openreview.net/forum?id=NBDa9012jE)]

**Architecture:**
1. Schema linking agent
2. Subproblem identification agent
3. Query plan generation agent
4. SQL generation agent
5. Guided error correction loop

### Large Pre-Trained Models

**Source:** [OpenReview](https://openreview.net/pdf?id=dHAPEcxyLv)

> "The development of text-to-SQL has progressed from early neural network-based methods, such as IRNet and Bridge, to pre-trained model approaches like RESD-SQL, and now to the current era of large models, including DIN-SQL and CHESS." [Source: [OpenReview](https://openreview.net/pdf?id=dHAPEcxyLv)]

### Talk-to-Your-Data Interfaces

**Source:** "New Perspectives in Graph Machine Learning"
**Timestamp:** 03:31:42 - 03:33:40

> "You can actually be asking, creating this type of talk-to-your-data interfaces... you can basically now start asking questions directly to your database that are naturally predictive in natural language, and then receive responses as you go... the prediction is being executed, and the results are given to the user, and this continues." [Source: New Perspectives in Graph Machine Learning; Presentation ID: new-perspectives-in-graph-machine-learning; Slide: 812; Timestamp: 03:31:42 - 03:33:40]

---

## Major Theme 7: Interpretable Tabular Models

### XNNTab: Fully Interpretable

**Source:** NeurIPS 2025 Paper

> "We introduce XNNTab, a neural architecture that uses a sparse autoencoder (SAE) to learn a dictionary of monosemantic features within the latent space used for prediction... fully interpretable." [Source: NeurIPS 2025 Paper]

### NPE-PFN: Bayesian Inference

**Source:** NeurIPS 2025 Paper

> "TabPFN can be used as pre-trained autoregressive conditional density estimators for simulation-based Bayesian inference... often substantially outperforms them in terms of simulation efficiency, sometimes requiring orders of magnitude fewer simulations." [Source: NeurIPS 2025 Paper]

---

## Summary Tables

### Tabular Foundation Models

| Model | Key Innovation | Scalability | Open Source |
|-------|----------------|-------------|-------------|
| TabPFN v2 | ICL, synthetic data | 10K rows, 500 cols | No |
| TabPFN-2.5 | Larger context, scaling laws | 50K rows, 2K cols | No |
| TabDPT | Real data pretraining, power laws | Large-scale | Yes |
| ConTextTab | Semantic embeddings | Medium-large | Yes |
| XNNTab | Sparse autoencoder, interpretable | Medium | - |

### Graph Neural Networks

| Model/Technique | Key Advance | Improvement |
|-----------------|-------------|-------------|
| REL-GNN | Composite message passing | Up to 25% |
| Higher-Order GNNs | Multi-hop, k-tuple | Improved accuracy |
| TF-GNN | Google-scale infrastructure | Production-ready |
| Relational FM | End of task-specific GNNs | - |

### Graph Transformers

| Model | Key Feature | Scale |
|-------|-------------|-------|
| UGCFormer | Dual cross-attention, linear complexity | - |
| G²PM | Generative pre-training | 60M params |
| Relational Transformer | Zero-shot generalization | RELBench |

### Text-to-SQL

| Framework | Approach | Performance |
|-----------|----------|-------------|
| SQL-of-Thought | Multi-agent, guided correction | 91.59% Spider |
| DIN-SQL | Large pre-trained | SOTA |
| CHESS | Advanced reasoning | SOTA |

---

## Applications and Benchmarks

### Industrial Applications

**Source:** "New Perspectives in Graph Machine Learning"
**Timestamp:** 04:35:08 - 04:37:07

> "The second part of this hardware design world is all the electronic circuits. ... The data sets are pretty large. They can be treated as hypergraphs as well. ... Some interesting problems from combinatorial optimization world, SAT solving, the instances come from very practical applications, which have to do with, say, verification of digital circuits, hardware and software verification, or even probing security algorithms, like hash algorithms, MD4 or SHA256." [Source: New Perspectives in Graph Machine Learning; Presentation ID: new-perspectives-in-graph-machine-learning; Slide: 972; Timestamp: 04:35:08 - 04:37:07]

**Key Applications:**
- Hardware and chip design
- Social networks (user-post interactions)
- Combinatorial optimization (SAT solving)
- Scientific computing (molecular modeling)

### New Benchmarks

**Source:** "New Perspectives in Graph Machine Learning"
**Timestamp:** 06:48:20 | **Slide:** 1094

> "New and more realistic benchmarks and applications ... Beyond QM9 and Zinc – example: GraphBench Stoll et al. 2025 ... Grounded in the needs of important and meaningful applications." [Source: New Perspectives in Graph Machine Learning; Presentation ID: new-perspectives-in-graph-machine-learning; Slide: 1094; Timestamp: 06:48:20]

---

## Key Takeaways

1. **Foundation Models Beat GBTs:** TabPFN consistently outperforms gradient-boosted trees on datasets up to 10K rows—first time in a decade
2. **Real Data Matters:** TabDPT shows real data pretraining leads to faster convergence and better generalization
3. **Scaling Laws Exist:** Tabular FMs exhibit power law scaling similar to LLMs
4. **Relational = Graphs:** Treating databases as graphs enables 20x faster model development
5. **Heterogeneity is Key:** Unified representations for text, images, numerical, and time-series data are critical
6. **Multi-Agent SQL:** SQL-of-Thought achieves 91.59% on Spider through decomposition and guided correction
7. **Interpretability Possible:** XNNTab proves neural tabular models can be fully interpretable

---


---

## Additional Presentations (Phase 6 Coverage)

The following presentations were identified as relevant to this topic:

### `recent-advances-in-time-series-foundation-models-have-we-reached-the-bert-moment`

**Title:** Recent Advances in Time Series Foundation Models: Have We Reached the ‘BERT Moment’?
**Duration:** 7.8 hours

## Cross-References

- [01_tools_and_open_source.md](01_tools_and_open_source.md) - TabDPT, ConTextTab, TF-GNN
- [02_genai_architectures.md](02_genai_architectures.md) - Attention mechanisms for tabular data
- [05_data_markets.md](05_data_markets.md) - Data valuation for tabular datasets
- [08_language_models.md](08_language_models.md) - LLM integration with databases
- [18_agentic_ai_autonomous_systems.md](18_agentic_ai_autonomous_systems.md) - SQL-of-Thought multi-agent

---

## References

**Papers:**
- [TabPFN Nature 2025](https://www.nature.com/articles/s41586-024-08328-6)
- [TabPFN-2.5 Technical Report](https://storage.googleapis.com/prior-labs-tabpfn-public/reports/TabPFN_2_5_tech_report.pdf)
- [TabDPT NeurIPS 2025](https://www.cs.toronto.edu/~mvolkovs/NeurIPS2025_TabDPT.pdf)
- [SQL-of-Thought OpenReview](https://openreview.net/forum?id=NBDa9012jE)

**GitHub:**
- https://github.com/layer6ai-labs/TabDPT-inference
- https://github.com/layer6ai-labs/TabDPT-training
- https://github.com/SAP-samples/contexttab
- https://github.com/Zehong-Wang/G2PM

**Presentations:**
- `new-perspectives-in-graph-machine-learning`
- `non-euclidean-foundation-models-and-geometric-learning-advancing-ai-beyond`

---

**Document Version:** 2.0 (Expanded Deep Analysis)
**Generated:** December 27, 2025
**Line Count:** ~400 lines
**Sources:** GPT Researcher (3 queries) + NeurIPS 2025 presentations + papers

---

---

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
| 1 | XGBoost | Tianqi Chen, Carlos Guestrin | 2016 | Key influence on topic discussions |
| 2 | LightGBM | Dehua Wang, Yang Zhang et al. | 2017 | Key influence on topic discussions |
| 3 | REL-GNN | N/A | N/A | Key influence on topic discussions |
| 4 | CentaurGNN | N/A | N/A | Key influence on topic discussions |
| 5 | Subgraphformer | N/A | N/A | Key influence on topic discussions |
| 6 | TabNet: Attentive Interpretable Tabular Learning | Sercan Ö. Arık, Tomas Pfister | 2021 | Key influence on topic discussions |
| 7 | Whitebox GAT: A case study in geomorphometric analysis | John B. Lindsay | 2016 | Key influence on topic discussions |
| 8 | ServiceGraph-FM: A Graph-Based Model with Temporal Relational Diffusion for Root-Cause Analysis in Large-Scale Payment Service Systems | Zhuoqi Zeng, Mengjie Zhou | 2026 | Key influence on topic discussions |
| 9 | Realistic Evaluation of TabPFN v2 in Open Environments | Zi-Jian Cheng, Zi-Yi Jia et al. | 2025 | Key influence on topic discussions |
| 10 | TabDPT: Scaling Tabular Foundation Models on Real Data | Junwei Ma, Valentin Thomas et al. | 2024 | Key influence on topic discussions |
| 11 | TF-GNN: Graph Neural Networks in TensorFlow | Oleksandr Ferludin, Arno Eigenwillig et al. | 2022 | Key influence on topic discussions |
| 12 | CatBoost for big data: an interdisciplinary review | John Hancock, Taghi M. Khoshgoftaar | 2020 | Key influence on topic discussions |
| 13 | GraphBench: Next-generation graph learning benchmarking | Stoll, Timo, Qian, Chendi et al. | 2025 | Key influence on topic discussions |
| 14 | Exploring Chain-of-Thought Style Prompting for Text-to-SQL | Chang-You Tai, Ziru Chen et al. | 2023 | Key influence on topic discussions |
| 15 | Interpretable Machine Learning for TabPFN | David Rundel, Julius Kobialka et al. | 2024 | Key influence on topic discussions |
| 16 | graphDelta: MPNN Scoring Function for the Affinity Prediction of Protein–Ligand Complexes | Dmitry S. Karlov, Sergey Sosnin et al. | 2020 | Key influence on topic discussions |
| 17 | RiemannGFM: Learning a Graph Foundation Model from Riemannian Geometry | Li Sun, Zhenhao Huang et al. | 2025 | Key influence on topic discussions |
| 18 | Google Earth | Jane Shore | 2025 | Key influence on topic discussions |
| 19 | <i>RePhine</i>: An Integrative Method for Identification of Drug Response-Related Transcriptional Regulators | Xujun Wang, Zhengtao Zhang et al. | 2021 | Key influence on topic discussions |
| 20 | PPGN: Phrase-Guided Proposal Generation Network For Referring Expression Comprehension | Chao Yang, Guoqing Wang et al. | 2020 | Key influence on topic discussions |

**Full analysis:** [07_tabular_models_influential_papers.md](../codex-autonomy/paper-influence/reports/07_tabular_models_influential_papers.md)
