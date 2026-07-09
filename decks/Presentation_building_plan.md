# Presentation Building Plan: NeurIPS 2025 Analysis

*Strategic guide for building presentations from the NeurIPS 2025 conference analysis pipeline*

---

## Executive Summary

This document outlines the strategy for creating three tiers of presentations from our comprehensive NeurIPS 2025 analysis:

| Presentation Type | Duration | Purpose | Audience |
|-------------------|----------|---------|----------|
| **Topic Deep-Dives** | ~60 min each | Comprehensive coverage of a single topic | Domain specialists, researchers |
| **Master Presentation** | ~90 min | Cross-cutting themes and major advances | Technical leadership, conference attendees |
| **Executive Summary** | ~30 min | Key takeaways and strategic implications | Executives, investors, non-specialists |

---

## Part 1: Content Sources Inventory

### 1.1 Primary Sources

| Source | Location | Content Type | Use For |
|--------|----------|--------------|---------|
| **Topic Analyses (20)** | `analysis/[0-2][0-9]_*.md` | Deep research per topic | Core narrative, technical details |
| **Claude Influential Papers** | `claude-autonomy/paper-influence/reports/` | 20 papers per topic with reasoning | **Primary source** for paper spotlights, citation evidence |
| **Codex Influential Papers** | `codex-autonomy/paper-influence/reports/` | Alternative paper rankings | ⚠️ **Quality issues** - links and titles need validation (see Note below) |
| **Exhaustive Source Catalog** | `exhaustive_extractions/sources_by_topic/` | JSON/MD files with workshop, keynote, presentation sources | **Source provenance** - who said what, speaker names, talk titles |
| **NeurIPS Published Papers** | `exhaustive_extractions/papers/by_topic/` | JSONL files (01.jsonl-20.jsonl) | Paper counts per topic, NeurIPS acceptance statistics |
| **NotebookLM Findings (44)** | `notebook-lm-findings/*.md` | Synthesized insights, cross-topic themes | Quotable summaries, narrative bridges |
| **Trends Analysis** | `claude-autonomy/trends-through-the-years/` + `codex-autonomy/trends-through-the-years/` | 2021-2025 evolution tracking | Historical context, trajectory charts |

> **Note on Codex Influential Papers:** The codex-autonomy/paper-influence reports contain quality issues including broken arXiv links and incorrect paper titles. Use claude-autonomy/paper-influence as the primary source. Codex reports can be used for cross-validation after manual verification.

### 1.2 Content Statistics

- **20 analysis topics** covering all major NeurIPS 2025 themes
- **~400 influential papers** ranked (20 per topic x 2 sources, Claude primary)
- **NeurIPS 2025 published papers** per topic available in `exhaustive_extractions/papers/by_topic/`
- **44 synthesized findings** from NotebookLM
- **17 trend documents** tracking idea evolution 2021-2025 (Claude + Codex + source index)
- **9,825 total papers** at NeurIPS 2025 (incl. workshops) and **5,833 main-track papers** (metadata available)

---

## Part 2: Topic Deep-Dive Presentations (60 minutes each)

### 2.1 Universal Structure Template

Each 60-minute topic presentation follows this structure:

```
┌─────────────────────────────────────────────────────────────┐
│  SECTION 1: OPENING (5 min)                                 │
│  - Topic positioning within NeurIPS 2025                    │
│  - Key statistics (paper count: main-track vs. total, growth from 2024)│
│  - The "one big question" this topic addresses              │
├─────────────────────────────────────────────────────────────┤
│  SECTION 2: MAJOR ADVANCES (25 min)                         │
│  - 3-5 breakthrough papers (from influential papers)        │
│  - Technical deep-dives with diagrams                       │
│  - Live demo or code walkthrough where applicable           │
├─────────────────────────────────────────────────────────────┤
│  SECTION 3: EMERGING PATTERNS (12 min)                      │
│  - Cross-paper themes                                       │
│  - Unexpected findings (serendipitous discoveries)          │
│  - Debates and open questions                               │
├─────────────────────────────────────────────────────────────┤
│  SECTION 4: INDUSTRY IMPLICATIONS (10 min)                  │
│  - Commercial applications                                  │
│  - Open source tools released                               │
│  - What practitioners should adopt now                      │
├─────────────────────────────────────────────────────────────┤
│  SECTION 5: FUTURE OUTLOOK (6 min)                          │
│  - Predictions for 2026                                     │
│  - Key papers to watch                                      │
│  - Open research directions                                 │
├─────────────────────────────────────────────────────────────┤
│  SECTION 6: Q&A (2 min intro + open)                        │
│  - Prepared "hot takes" to spark discussion                 │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Topic-Specific Content Mapping

| Topic | Key Sources | Spotlight Papers | NotebookLM Themes |
|-------|-------------|------------------|-------------------|
| **01. Tools & Open Source** | paper_ranks/analysis.md | MLE-bench, vLLM, OpenHands | #09 Frontiers of Intelligence |
| **02. GenAI Architectures** | influential_papers | Gated Attention, VAR, LLaDA | #39 Architectural Evolution |
| **03. Data Preparation** | influential_papers | Data curation, filtering | #27 Early Training SLMs |
| **04. Data Attribution** | influential_papers | Influence functions, Shapley | #40 What We Got Right |
| **05. Data Markets** | influential_papers | Data valuation, licensing | #40 What We Got Right |
| **06. Visual Models** | influential_papers | VAR, diffusion advances | #44 Major Themes |
| **07. Tabular Models** | influential_papers | TabPFN, TabDPT | #40 What We Got Right |
| **08. Language Models** | influential_papers | Scaling laws, efficiency | #35 SLM Training |
| **09. GenAI in Science** | influential_papers | AlphaFold, ESM-2, UMA | #21-23 Physics AI |
| **10. Serendipitous** | influential_papers | Unexpected discoveries | #09 Breakthroughs |
| **11. Ethical Problems** | influential_papers | Safety, alignment | #43 Stagnation Areas |
| **12. Commercial Apps** | influential_papers | Production deployments | #26 Drug Discovery |
| **13. Industry Insights** | influential_papers | Practitioner lessons | #40-42 Retrospectives |
| **14. Synthetic Data** | influential_papers | Data generation | #35 Training Paradigms |
| **15. What's Happening** | conference overview | Meta-analysis | #44 Major Themes |
| **16. NeurIPS Awards** | award winners | Best papers analysis | #39 Architecture |
| **17. Scaling & Efficiency** | influential_papers | Chinchilla + Farseer, 1-bit LLMs | #05 1-Bit Revolution |
| **18. Agentic AI** | influential_papers | OpenHands, AI Scientist | #24-26 Agentic Discovery |
| **19. Notable Quotes** | speaker insights | Keynote highlights | All NotebookLM |
| **20. Small LMs** | influential_papers | SmolLM2, distillation | #35 SLM Training |

### 2.3 Slide Count Guidelines

For a 60-minute presentation at **1 minute per slide** (60 timed slides + reference appendix):

| Section | Duration | Slides | Content Focus |
|---------|----------|--------|---------------|
| Opening | 5 min | 5 | Title, agenda, key stats, topic positioning |
| Major Advances | 25 min | 25 | 5-6 slides per breakthrough paper |
| Emerging Patterns | 12 min | 12 | Theme diagrams, debate slides, cross-paper analysis |
| Industry Implications | 10 min | 10 | Tools table, adoption roadmap, case studies |
| Future Outlook | 6 min | 6 | Predictions, open questions, key papers to watch |
| Q&A Setup | 2 min | 2 | Hot takes for discussion |
| **Total** | **60 min** | **60 slides** | |
| *Reference Appendix* | — | +3 (minimum) | Ranked papers (not timed; add continuation slides until all references are listed) |

---

## Part 3: Master Presentation (90 minutes)

### 3.1 Design Philosophy

The master presentation synthesizes across all 20 topics, organized by **meta-themes** rather than individual topics. It answers: *"What did NeurIPS 2025 teach us about where AI is going?"*

### 3.2 Structure

```
┌─────────────────────────────────────────────────────────────┐
│  ACT I: THE STATE OF AI (20 min)                            │
├─────────────────────────────────────────────────────────────┤
│  1. Opening: NeurIPS 2025 by the Numbers (5 min)            │
│     - 29,124 registered (26,000 in-person), 64% YoY growth  │
│     - 5,833 main-track papers; 9,825 total papers           │
│       (incl. workshops)                                     │
│     - The 20 topics and their interconnections              │
│     - Source: analysis/15_whats_happening_at_neurips.md     │
│                                                             │
│  2. The Five-Year Journey: 2021-2025 (10 min)               │
│     - Ideas that progressed, metamorphosed, died            │
│     - Predictions scorecard (Claude + Codex trends)         │
│     - Source: claude-autonomy/trends-through-the-years/     │
│       AI-predictions-what-we-got-right-and-what-wrong.md;   │
│       codex-autonomy/trends-through-the-years/              │
│       AI-predictions-what-we-got-right-and-what-wrong.md;   │
│       NotebookLM #40                                        │
│       (40_AI_Tends_what_we_got_right_and_wrong.md)          │
│                                                             │
│  3. The Paradigm Shifts of 2025 (5 min)                     │
│     - From pre-training to inference scaling                │
│     - From monolithic to agentic                            │
│     - From billion-param to efficient                       │
│     - Source: NotebookLM #08, #40, #41                      │
├─────────────────────────────────────────────────────────────┤
│  ACT II: THE BREAKTHROUGHS (35 min)                         │
├─────────────────────────────────────────────────────────────┤
│  4. Architecture Revolution (10 min)                        │
│     - Gated Attention (Best Paper)                          │
│     - The "Is Attention Necessary?" debate                  │
│     - Titans: Test-Time Training memory                     │
│     - Source: Topics 02, 17; NotebookLM #06, #33, #39       │
│                                                             │
│  5. The Reasoning Frontier (10 min)                         │
│     - Large Reasoning Models (DeepSeek-R1, o1)              │
│     - Math as reasoning scaffolding                         │
│     - RL for reasoning (GRPO, verification)                 │
│     - Source: Topics 08, 17; NotebookLM #10, #11, #13       │
│                                                             │
│  6. AI for Science: The New Frontier (10 min)               │
│     - Virtual Cells and Agentic Biology                     │
│     - Physics Foundation Models (UMA, NeuralGCM)            │
│     - Drug Discovery Agents                                 │
│     - Source: Topic 09; NotebookLM #14-26, #30-31           │
│                                                             │
│  7. The Efficiency Imperative (5 min)                       │
│     - 1-Bit LLMs and extreme quantization                   │
│     - Small Language Models paradigm                        │
│     - Ring Attention (100M token context)                   │
│     - Source: Topics 17, 20; NotebookLM #05, #32, #35       │
├─────────────────────────────────────────────────────────────┤
│  ACT III: THE ECOSYSTEM (20 min)                            │
├─────────────────────────────────────────────────────────────┤
│  8. Agentic AI Goes Mainstream (8 min)                      │
│     - OpenHands: 60.6% on SWE-Bench Verified                │
│     - The AI Scientist framework                            │
│     - Tool-using agents (ToolUniverse)                      │
│     - Source: Topic 18; NotebookLM #24-26                   │
│                                                             │
│  9. Data Economics (7 min)                                  │
│     - Attribution and data markets                          │
│     - Synthetic data flywheels                              │
│     - The benchmark contamination crisis                    │
│     - Source: Topics 03-05, 14; NotebookLM #03              │
│                                                             │
│  10. Tools & Infrastructure (5 min)                         │
│      - vLLM, PyTorch 2, MergeKit                            │
│      - Evaluation frameworks (MLE-bench, SWE-bench)         │
│      - Source: Topic 01; paper_ranks                        │
├─────────────────────────────────────────────────────────────┤
│  ACT IV: LOOKING FORWARD (15 min)                           │
├─────────────────────────────────────────────────────────────┤
│  11. What Didn't Work (5 min)                               │
│      - OOD generalization: "zero progress"                  │
│      - Machine unlearning vulnerabilities                   │
│      - Transformer theoretical limits                       │
│      - Source: NotebookLM #43 Boundaries of Progress        │
│                                                             │
│  12. Predictions for 2026 (5 min)                           │
│      - Test-time compute becomes default                    │
│      - Agents enter production                              │
│      - Science AI "AlphaFold moment" for physics            │
│      - Source: trends + NotebookLM synthesis                │
│                                                             │
│  13. Call to Action (5 min)                                 │
│      - Top 10 papers every practitioner should read         │
│      - Tools to adopt immediately                           │
│      - Research directions with highest impact              │
└─────────────────────────────────────────────────────────────┘
```

### 3.3 Narrative and Storytelling

To transform the master presentation from a list of findings into a compelling narrative, the presenter should weave a story around a central thesis.

- **Central Thesis:** The proposed narrative is: *"After years of scaling up, 2025 was the year the AI community shifted its focus to scaling *out*—into the real world. We are witnessing a Cambrian explosion of efficient, agentic, and specialized models that are leaving the lab and entering the domains of science, software, and industry."*

- **Storytelling Arc:**
    1.  **The Old World (Act I):** Establish the previous paradigm—bigger was better, but we were hitting limits of cost and generalizability.
    2.  **The Spark (Act II):** Introduce the key breakthroughs (new architectures, reasoning techniques, efficiency gains) not as isolated events, but as the "inventions" that enabled the new paradigm.
    3.  **The New World (Act III):** Show the consequences of these inventions—the rise of agentic AI, the boom in AI for Science, and the new economics of data. This is the "so what."
    4.  **The Road Ahead (Act IV):** Conclude by assessing the new challenges and opportunities this paradigm shift creates, making the predictions for 2026 feel earned and inevitable.

- **Connecting the Dots:** Use the "Cross-Topic Integration Points" as explicit signposts in the narrative. For example: *"The architectural breakthroughs we saw in Gated Attention weren't just academic; they were essential for making the 'AI Scientist' a reality."*

### 3.4 Slide Budget

For a 90-minute presentation at **1 minute per slide** (90 timed slides + reference appendix):

| Act | Duration | Slides | Focus |
|-----|----------|--------|-------|
| Act I: State of AI | 20 min | 20 | Context, statistics, paradigm shifts |
| Act II: Breakthroughs | 35 min | 35 | Technical deep-dives, demos |
| Act III: Ecosystem | 20 min | 20 | Tools, data, agents |
| Act IV: Looking Forward | 15 min | 15 | Failures, predictions, action items |
| **Total** | **90 min** | **90 slides** | |
| *Reference Appendix* | — | +5 (minimum) | Ranked papers (not timed; add continuation slides until all references are listed) |

### 3.5 Cross-Topic Integration Points

The master presentation should explicitly connect topics:

| Connection | Topics Linked | Narrative Thread |
|------------|---------------|------------------|
| "Scaling is Dead" → "Test-Time Compute" | 17 → 08 | The new scaling paradigm |
| Reasoning Models → Math Training | 08 → 09 | Math as universal reasoning |
| Agentic AI → Scientific Discovery | 18 → 09 | AI Scientists emerging |
| Data Attribution → Data Markets | 04 → 05 | Economics of AI data |
| 1-Bit LLMs → Small LMs | 17 → 20 | Efficiency convergence |
| Transformers → Alternative Archs | 02 → 17 | Architectural evolution |

### 3.6 Adapted Pipeline and Output Files

The master presentation follows the **same numbered file convention** as the topic deep-dives, with adaptations for cross-topic synthesis:

| Stage | File | Adaptation for Master |
|-------|------|-----------------------|
| 1 | `1_draft_slides.md` | Synthesized from all 20 topic sources (not extracted from raw data). Since sources are already enriched, stages 1 and 2 produce the same content. |
| 2 | `2_draft_slides_enriched_with_papers.md` | Same as stage 1 — the synthesis already incorporates paper-level detail from topic deep-dives. |
| 3 | `3_draft_slides_reflowed.md` | **Needed.** Reflow for narrative coherence across the 4-act structure, smooth cross-topic transitions, and consistent tone. |
| 4 | `4_draft_slides_sanity_check.md` | **Needed.** Verify claims, cross-reference numbers across acts, check that cross-topic integration points (section 3.5) are properly woven in. |
| 4.5 | `4.5_draft_slides_with_hyperlinks.md` | **Revise.** Source slides already have hyperlinks, but a pass ensures consistent formatting and adds any missing cross-references. |
| 5 | `5_draft_slides_with_images.md` | **Needed.** Run the same iterative figure generation + validation loop (Steps 4+5 from the pipeline) to produce and validate SVGs. |
| 6 | `6_presenter_script.md` | **Always needed.** Timed presenter script with SAY/CONTEXT/TRANSITION blocks. |

**Research directory:** `research_neurips_icml_iclr_3y/` should exist in the master presentation directory, but is **populated by copying only the papers actually referenced in the slides** from topic directories — not by running the research enrichment agent and not by copying all papers. Extract paper names from the slide deck, fuzzy-match against PDF filenames in topic research directories, and copy only those matches. This keeps the directory focused (~25-30 PDFs) rather than duplicating hundreds of unrelated papers.

**Slide format:** All master/executive summary slides MUST use the same HTML-comment metadata format as the topic deep-dives. This is critical for downstream pipeline stages (reflow, sanity check, figure generation) to parse correctly.

```markdown
## Slide N: Title

- bullet point 1
- bullet point 2

<!--
SECTION: section_name
SLIDE_TYPE: content|section|banner|agenda|title
SOURCE_REFS: paper/source references
FIGURE_NEED: description of figure needed (leave empty for text-only slides)
FIGURE_ZOOM: yes|no (controls whether a zoom companion slide is generated; defaults to yes when an SVG image is present)
SPEAKER_NOTES: speaker notes text
-->

---
```

Rules:

- **No bold-text metadata** (`**Section:**`, `**Speaker Notes:**`, `**Figure:**`). All metadata goes in `<!-- -->` HTML comments.
- **No blockquote speaker notes** (`> text`). Use `SPEAKER_NOTES:` inside the HTML comment.
- **No inline figure text descriptions** (`**Figure:** filename.svg`). Use `FIGURE_NEED:` for figure descriptions. Actual image embeds are added only at stage 5.
- **ACT headers** (e.g., `# ACT I: THE STATE OF AI`) should be section-type slides with `SLIDE_TYPE: section`, not standalone headers outside the slide structure.
- The `SECTION:` field replaces `**Section:**` bold text. The `**Time:**` annotation is not needed (timing is handled by the presenter script in stage 6).

**Intermediate files:** The `act_i_slides.md` through `act_iv_slides.md` files are intermediate artifacts from the parallel synthesis step and may be kept for provenance but are not part of the numbered pipeline.

---

## Part 4: Executive Summary Presentation (30 minutes)

### 4.1 Design Philosophy

Distill to **10 essential insights** that a non-specialist executive can understand and act upon. No jargon without explanation. Focus on *implications* over *mechanisms*.

### 4.2 Structure

```
┌─────────────────────────────────────────────────────────────┐
│  1. OPENING: The Moment (3 min)                             │
│     - NeurIPS 2025 was the inflection point                 │
│     - 29,124 registered (26,000 in-person)                  │
│     - 9,825 total papers (incl. workshops)                  │
│       5,833 main-track papers                               │
│     - "The year AI's reasoning abilities took a major leap  │
│       forward"                                              │
├─────────────────────────────────────────────────────────────┤
│  2. HOW WE GOT HERE: The 5-Year Arc (3 min)                │
│     - Quick visual timeline: ICLR 2021 → ICLR 2022 →       │
│       ICML 2022 → NeurIPS 2023 → NeurIPS 2024 → NeurIPS    │
│       2025                                                  │
│     - The big pivots (one line each):                       │
│       • 2021: "Scale is all you need" era begins            │
│       • 2022: Chinchilla says data matters as much as params│
│       • 2023: LLMs go mainstream, but "not for everyone yet"│
│       • 2024: Test-time compute emerges as the new axis     │
│       • 2025: Multi-dimensional scaling + agents go real    │
│     - Prediction scorecard teaser: "Of 32 predictions made  │
│       across 5 years, 18 were right, 8 partially right, and│
│       6 were wrong — we'll revisit at the close"            │
│     - Source: claude-autonomy/trends-through-the-years/     │
│       AI-predictions-what-we-got-right-and-what-wrong.md;   │
│       codex-autonomy/trends-through-the-years/              │
│       AI-predictions-what-we-got-right-and-what-wrong.md    │
├─────────────────────────────────────────────────────────────┤
│  3. THE THREE BIG SHIFTS (10 min, ~3.3 min each)            │
│                                                             │
│  Shift 1: From Training to Thinking                         │
│     - The old way: bigger models, more data                 │
│     - The new way: let models "think longer"                │
│     - Trends context: scaling was single-axis in 2021, now  │
│       four axes (params, data, architecture, inference)     │
│     - Implication: Inference compute is the new CAPEX       │
│                                                             │
│  Shift 2: From Tools to Agents                              │
│     - The old way: AI assists humans                        │
│     - The new way: AI acts autonomously                     │
│     - Trends context: "virtually absent" in 2021-2022,      │
│       "research curiosity" in 2023, dominant by 2025        │
│     - Implication: Workforce augmentation is here           │
│                                                             │
│  Shift 3: From General to Scientific                        │
│     - The old way: chatbots and content                     │
│     - The new way: drug discovery, materials, climate       │
│     - Trends context: COVID-driven push at ICLR 2022 grew  │
│       to ~18% of NeurIPS 2025 papers                       │
│     - Implication: AI becomes R&D infrastructure            │
├─────────────────────────────────────────────────────────────┤
│  4. THE FIVE PAPERS THAT MATTER (5 min)                     │
│     1. Gated Attention (Best Paper) - Architecture          │
│     2. DeepSeek-R1 - Reasoning                              │
│     3. OpenHands - Agentic software                         │
│     4. UMA/AlphaFold 3 - Science AI                         │
│     5. SmolLM2/1-Bit - Efficiency                           │
├─────────────────────────────────────────────────────────────┤
│  5. WHAT DIDN'T WORK (3 min)                                │
│     - Generalization remains unsolved                       │
│     - Safety/unlearning is fragile                          │
│     - Benchmarks are broken                                 │
│     - Trends context: the 6 wrong predictions and 6 major  │
│       blind spots — what the community missed               │
├─────────────────────────────────────────────────────────────┤
│  6. STRATEGIC IMPLICATIONS (3 min)                          │
│     - Invest in inference infrastructure                    │
│     - Build agent capabilities                              │
│     - Domain-specific AI for science/enterprise             │
│     - Data attribution and governance                       │
├─────────────────────────────────────────────────────────────┤
│  7. CLOSE: The 2026 Horizon + Prediction Scorecard (3 min)  │
│     - Full prediction scorecard: what we got right/wrong    │
│       across 5 years of conferences (visual grid)           │
│     - Key validated predictions → 2026 extrapolations:      │
│       • Agents will ship to production                      │
│       • Test-time compute will be standard                  │
│       • Science AI will have its next breakthrough          │
│     - The ideas that metamorphosed, merged, or died —       │
│       lessons for forecasting                               │
│     - Source: claude-autonomy/trends-through-the-years/     │
│       AI-predictions-what-we-got-right-and-what-wrong.md;   │
│       codex-autonomy/trends-through-the-years/              │
│       AI-predictions-what-we-got-right-and-what-wrong.md    │
└─────────────────────────────────────────────────────────────┘
```

### 4.3 Slide Budget

For a 30-minute presentation at **1 minute per slide** (30 timed slides + reference appendix):

| Section | Duration | Slides | Notes |
|---------|----------|--------|-------|
| Opening | 3 min | 3 | Title, "The Moment", key stats |
| How We Got Here | 3 min | 3 | 5-year timeline, key pivots, prediction scorecard teaser |
| Three Shifts | 10 min | 10 | ~3 slides each (old way, new way + trends context, implication) |
| Five Papers | 5 min | 5 | 1 slide each |
| What Didn't Work | 3 min | 3 | Honest assessment + wrong predictions & blind spots |
| Strategic Implications | 3 min | 3 | Action-oriented recommendations |
| Close + Scorecard | 3 min | 3 | Prediction grid, 2026 extrapolations, lessons |
| **Total** | **30 min** | **30 slides** | |
| *Reference Appendix* | — | +2 (minimum) | Key papers (not timed; add continuation slides until all references are listed) |

### 4.4 Adapted Pipeline and Output Files

The executive summary follows the **same adapted pipeline as the master presentation** (see section 3.6). Key differences:

- Stages 1-2 produce 30 slides instead of 90
- The reflow (stage 3) focuses on executive-level language — no jargon without explanation
- The sanity check (stage 4) emphasizes "so what?" for each slide — every claim must have a business implication
- Figure generation (stage 5) prefers clean, high-impact charts over detailed technical diagrams
- The research directory copies a smaller subset of papers — only the 5-10 most impactful per section

All output files follow the same naming convention: `1_draft_slides.md` through `6_presenter_script.md`, `research_neurips_icml_iclr_3y/`, and `assets/generated/*.svg`.

---

## Part 5: Implementation Recommendations

### 5.0 Orchestrator Prompt

To execute this pipeline end-to-end, use the orchestrator prompt:

```
conferences/neurips2025/decks/Execute_Presentation_Plan.md
```

The orchestrator is **parametrizable** — it accepts three parameters parsed from natural-language commands:

| Parameter | Default | Values |
|-----------|---------|--------|
| `PRESENTATION_TYPE` | `topic-deep-dive` | `topic-deep-dive`, `master`, `executive-summary` |
| `TOPICS` | `all` | `all`, or specific topic numbers (e.g., `01`, `01,05,12`) |
| `STEP` | `next` (auto-detect) | `next`, `3`, `4`, `5`, `4+5`, `8`, etc. |

Example commands:
- *"Execute the presentation pipeline"* → runs all 20 topic deep-dives from next incomplete step
- *"Build the master presentation"* → builds the 90-min cross-topic master
- *"Build the executive summary"* → builds the 30-min executive overview
- *"Enrich topic 1 with more images"* → runs Step 4 (figure generation) for topic 01 only
- *"Run image validation on topics 3 and 7"* → runs Step 5 for topics 03 and 07

The orchestrator halts at human checkpoints (Steps 7 and 11) and handles the iterative Step 4+5 loop automatically. Re-run the orchestrator after each session or human review to continue where it left off.

### 5.1 Implementation Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 1: Content Extraction and Synthesis                   │
│  - Parse ALL sources into structured JSON:                  │
│    * Analysis docs (analysis/01_*.md - 20_*.md)             │
│    * Influential papers (claude-autonomy/paper-influence/)  │
│    * Exhaustive extractions (exhaustive_extractions/        │
│      sources_by_topic/) - workshop/keynote/presentation     │
│      sources with speakers and talk details                 │
│    * NotebookLM findings (notebook-lm-findings/*.md)        │
│    * Trends analysis (*-autonomy/trends-through-the-years/) │
│  - Output: extracted_content.json + source_attributions.json│
│  - Full source provenance for citations and references.     │
│  - No figure extraction yet - done per-slide later.         │
│  - Script: scripts/presentations/extract_topic_content.py   │
├─────────────────────────────────────────────────────────────┤
│  STEP 2: Bullets-Only Draft Generation                      │
│  - Generate slide deck with TEXT ONLY (no images yet).      │
│  - Use "Title | Content" layout (layout 13) for all slides. │
│  - Include: slide titles, bullet points, speaker notes.     │
│  - In speaker notes, add SOURCE ATTRIBUTION for each slide: │
│      SOURCE_TYPE: Workshop Presentation / Keynote / Paper   │
│      SOURCE: Workshop on Scaling Environments for Agents    │
│      SPEAKER: Dr. Jane Smith                                │
│      PAPER_REFS: [rank 1: Paper Title]                      │
│      FIGURE_NEED: architecture diagram / benchmark chart    │
│  - Output: PPTX file using RelationalAI template.           │
├─────────────────────────────────────────────────────────────┤
│  STEP 3: Deep Research Enrichment (1 run × 20 agents)       │
│  - Run one agent per topic to enrich slides and presenter   │
│    script with verified, paper-backed references.           │
│  - Agents do deep research using primary sources:           │
│      * Conference proceedings (NeurIPS, ICML, ICLR 3-year   │
│        horizon)                                             │
│      * OpenReview, arXiv, official repos/pages              │
│  - Agents read papers/abstracts before adding claims to     │
│    ensure faithfulness.                                     │
│  - Replace weak or unverified claims with verified refs.    │
│  - Add/refresh hyperlinks in bullet points and context      │
│    notes of both slide deck and presenter script.           │
│  - Required outputs per topic under                         │
│    {{TOPIC_DIR}}/research_neurips_icml_iclr_3y/:            │
│      * papers/              (downloaded PDFs)               │
│      * paper_manifest.csv   (structured CSV of all papers)  │
│      * REFERENCE_SET.md     (master reference set)          │
│      * notes/paper_briefs.md (abstract briefs per paper)    │
│                                                             │
│  EXECUTION:                                                 │
│  - Prompt: codex-autonomy/enrich_slides/Instructions.md     │
│  - Spin up 20 parallel agents (one per topic).              │
│  - Each agent receives its {{TOPIC_DIR}} as a parameter.    │
│  - Wait for all 20 agents to complete before proceeding.    │
│  - Verify: each topic dir has research_neurips_icml_iclr_3y/│
│    with papers/, paper_manifest.csv, REFERENCE_SET.md,      │
│    and notes/paper_briefs.md.                               │
│  - Completion signal: codex-autonomy/enrich_slides/done.txt │
│  - Run count: 1 (single pass is sufficient for research).   │
├─────────────────────────────────────────────────────────────┤
│  STEP 4: Agent-Based Figure Generation (3-4 runs × 20)     │
│  - Run one agent per topic to add figures to slides.        │
│  - Agent reads slides, presenter script, AND existing       │
│    5_draft_slides_with_images.md (if present) to inventory  │
│    what already exists before adding/replacing.             │
│  - Agent reads paper PDFs from Step 3 research outputs.     │
│  - Two-pass approach per run:                               │
│      Pass 1: High-impact slides (themes, data, architecture)│
│      Pass 2: Secondary figures to fill remaining gaps       │
│  - Use best-fit library from the toolkit in Instructions.md:│
│      * Tier 1: plotly, seaborn, altair, pygal, graphviz,    │
│        drawsvg                                              │
│      * Tier 2: matplotlib, svgwrite, networkx               │
│      * JS: mermaid-cli, d3-node, vega-lite                  │
│  - Midnight Executive color palette: Navy (#1a1a2e),        │
│    Ice Blue (#a8d8ea), Coral (#ff6b6b), Green (#51cf66).   │
│  - Never trim captions — always include complete text.      │
│  - Coverage: every referenced paper gets at least one fig.  │
│  - Output: 5_draft_slides_with_images.md                    │
│                                                             │
│  EXECUTION:                                                 │
│  - Prompt: claude-autonomy/add_pictures_to_slides/          │
│    Instructions.md                                          │
│  - Spin up 20 parallel agents (one per topic).              │
│  - Each agent receives its {{TOPIC_DIR}} as a parameter.    │
│  - **Run 3-4 iterations** to build up figure coverage:      │
│                                                             │
│    Iteration 1: Establish baseline figures                   │
│      - Agents create initial SVGs for key slides.           │
│      - Target: ~50% of slides have at least one figure.     │
│      - Commit results after completion.                     │
│                                                             │
│    Iteration 2: Increase coverage by ~50%                    │
│      - Agents read existing 5_draft_slides_with_images.md,  │
│        inventory what exists, and fill gaps.                │
│      - Target: ~75% of slides covered.                      │
│      - Commit results after completion.                     │
│                                                             │
│    Iteration 3: Reach full coverage + quality pass           │
│      - Agents fill remaining gaps and replace low-quality    │
│        figures (e.g., replace svgwrite with plotly/seaborn). │
│      - Target: 100% slide coverage, all papers represented. │
│      - Commit results after completion.                     │
│                                                             │
│    Iteration 4 (optional): Polish and diversify              │
│      - Add variety: replace same-style figures with          │
│        different chart types (radar, heatmap, flowchart).   │
│      - Add multiple figures to data-heavy slides.           │
│      - Remove any broken image references.                  │
│      - Commit results after completion.                     │
│                                                             │
│  - Between iterations: git add + commit to preserve work.   │
│  - The idempotent design of Instructions.md ensures each    │
│    iteration builds on the previous without losing work.    │
│  - **Run Step 5 (Agent-Based Validation) after each iter.** │
├─────────────────────────────────────────────────────────────┤
│  STEP 5: Image Validation — Agent (after each Step 4 iter.) │
│  - Run one agent per topic to validate generated figures.   │
│  - Agent reads each SVG, cross-references it with:          │
│      * The slide text (4.5_draft_slides_with_hyperlinks.md) │
│      * The presenter script (6_presenter_script.md)         │
│      * The actual source paper PDF (CRITICAL — re-reads the │
│        paper to verify numbers, model names, comparisons)   │
│  - For each figure, agent assigns a verdict:                │
│      * KEEP — accurate and well-designed                    │
│      * CORRECT — minor issues (typo, wrong color, off value)│
│      * REGENERATE — fundamentally wrong or misrepresents    │
│        the paper's data                                     │
│      * REMOVE — irrelevant or adds no value                 │
│      * BROKEN — file doesn't exist on disk                  │
│  - Agent fixes CORRECT figures in-place, regenerates        │
│    REGENERATE figures using best-fit library (upgrading to   │
│    higher-tier libraries when possible), and removes broken │
│    or irrelevant references.                                │
│  - Output: updated 5_draft_slides_with_images.md +          │
│    corrected/regenerated SVGs +                             │
│    assets/generated/validation_report.md                    │
│                                                             │
│  EXECUTION:                                                 │
│  - Prompt: claude-autonomy/image-validation/Instructions.md │
│  - Spin up 20 parallel agents (one per topic).              │
│  - Each agent receives its {{TOPIC_DIR}} as a parameter.    │
│  - Run after EACH iteration of Step 4 (not just the final). │
│  - The cycle is: Step 4 iter → Step 5 validate → commit →   │
│    Step 4 next iter → Step 5 validate → commit → ...        │
│  - After final iteration, review validation_report.md files │
│    to confirm quality metrics across all topics.            │
│  - Commit results after each validation pass.               │
├─────────────────────────────────────────────────────────────┤
│  STEP 5.1: Figure Annotation                                │
│  - Document every SVG's generation code with descriptive    │
│    docstrings so downstream steps (presenter script, video) │
│    understand what text/data is visible in each figure.     │
│  - Create figure_manifest.json mapping SVGs to generators.  │
│  - Add docstring stubs for orphan SVGs (no gen script).     │
│  - Output: gen_annotations.py + figure_manifest.json        │
├─────────────────────────────────────────────────────────────┤
│  STEP 6: Reveal.js Presentation Build                       │
│  - Convert 5_draft_slides_with_images.md → presentation.html│
│  - Run: md_to_revealjs.py -i <input>.md -o presentation.html│
│  - Run: review_revealjs.py --input presentation.html --fix  │
│  - Verify slide count, figure rendering, speaker notes.     │
│  - Output: presentation.html (self-contained Reveal.js)     │
├─────────────────────────────────────────────────────────────┤
│  STEP 6.5: Visual Quality Control                           │
│  - Run AFTER Step 6 (HTML Build) completes.                 │
│  - Renders every slide in a headless browser (Playwright,   │
│    1280x720) and checks for visual issues:                  │
│      * Text overlapping with images or other text           │
│      * Content clipping / overflow at slide edges           │
│      * Font sizes too small to read at presentation scale   │
│      * SVGs that don't render correctly                     │
│      * Visual inconsistencies across slides                 │
│  - Fixes by regenerating SVGs with corrected layouts,       │
│    larger fonts, repositioned elements, widened viewBoxes.  │
│  - Fixes applied directly to HTML — no need to rerun Step 6.│
│  - Output: corrected SVGs + visual_qc_report.md            │
│                                                             │
│  EXECUTION:                                                 │
│  - Prompt: claude-autonomy/visual-qc/Instructions.md        │
│  - For topic deep-dives: spin up 20 parallel agents (one   │
│    per topic), each reviewing its pre-built HTML.           │
│  - For master/executive: spin up 1 agent per presentation.  │
│  - Run ONCE after Step 6 completes.                         │
│  - Commit results after completion.                         │
├─────────────────────────────────────────────────────────────┤
│  STEP 7: Human Review of Content                            │
│  - Review slides, figures, and visual layout for quality.   │
│  - Verify claims, check data points, refine language.       │
│  - Review generated figures and captions.                   │
│  - Review validation_report.md and visual_qc_report.md.    │
│  - Edit speaker notes for presenter context.                │
├─────────────────────────────────────────────────────────────┤
│  STEP 8: Presenter Script Generation                        │
│  - Generate a timed presenter script for each presentation. │
│  - Each slide gets a script block with:                     │
│      [SLIDE N] marker for slide transitions                 │
│      Spoken narrative (what the presenter says aloud)        │
│      Timing target (e.g., "~1 min")                         │
│      Transition cue to the next slide                       │
│  - Script draws from ALL source material, not just bullets: │
│      * Paper details: authors, affiliations, key results    │
│      * Workshop context: session name, speaker, venue       │
│      * Keynote quotes and anecdotes                         │
│      * Cross-topic connections and narrative bridges         │
│  - Include pronunciation guides for tricky names/terms.     │
│  - Include audience engagement cues (pause, ask question).  │
│  - Sources: extracted_content.json, source_attributions.json,│
│    ranked_papers.json, influential papers reports,           │
│    notebook-lm-findings, analysis docs                      │
│  - Output: 6_presenter_script.md                            │
│  - Script: scripts/presentations/generate_presenter_script.py│
├─────────────────────────────────────────────────────────────┤
│  STEP 9: Video Generation (Optional)                        │
│  - Generate NotebookLM-style 2-host dialogue video from     │
│    the presenter script and Reveal.js slides.               │
│  - Script: build_notebooklm_style_presenter_video.py        │
│  - Transforms single-host script into natural 2-host        │
│    dialogue via Gemini 2.5 Pro, synthesizes dual-voice      │
│    audio via Gemini TTS, captures slides, assembles MP4.    │
│  - Output: presentation_video_notebooklm.mp4 +              │
│    6_presenter_script_notebooklm_2host.md                   │
├─────────────────────────────────────────────────────────────┤
│  STEP 10: PDF Export (Optional)                             │
│  - Export Reveal.js HTML to PDF via headless browser.       │
│  - Uses decktape (recommended) or Playwright.               │
│  - Captures every slide as a separate page at 1920x1080.   │
│  - Output: presentation.pdf                                 │
├─────────────────────────────────────────────────────────────┤
│  STEP 11: Final Review, Rehearsal, and Export               │
│  - Open presentation.html in browser to review final output.│
│  - Verify all slides render correctly at 1280x720.         │
│  - Watch generated videos to verify slide sync.             │
│  - Test speaker notes (press S in Reveal.js).              │
│  - Perform timed rehearsals using the presenter script.     │
│  - See section 5.3 for quality checklist.                   │
└─────────────────────────────────────────────────────────────┘
```

#### 5.1.1 Output Format: Reveal.js HTML

**Converter:** `scripts/presentations/md_to_revealjs.py`
**Review tool:** `scripts/presentations/review_revealjs.py`

**Output:** A self-contained `presentation.html` file per presentation, using Reveal.js 5.1.0 with the Midnight Executive theme and RelationalAI corporate branding.

**Resolution:** 1280×720 (16:9 widescreen), optimized for projection and screen sharing.

**Slide Types Supported:**

| Slide Type | HTML Class | Description |
|------------|-----------|-------------|
| `title` | `.slide-title` | Opening slide with RelationalAI branding |
| `section` | `.slide-section` | Section dividers with Impact1 background |
| `content` | `.slide-content` | Standard bullet slides |
| `content` + figure | `.slide-content-with-figure` | Content left, SVG figure right (42% width) |
| `banner` | `.slide-banner` | Full-width highlight slides |
| `agenda` | `.slide-agenda` | Table of contents / agenda slides |

**Workflow:**

1. Convert markdown to Reveal.js HTML:

```bash
python3 scripts/presentations/md_to_revealjs.py \
  -i <PRES_DIR>/5_draft_slides_with_images.md \
  -o <PRES_DIR>/presentation.html -v
```

2. Run the automated review/fix tool:

```bash
python3 scripts/presentations/review_revealjs.py \
  --input <PRES_DIR>/presentation.html --fix
```

3. Open `presentation.html` in a browser to review. Press **S** for speaker notes view.

**Features:**
- Self-contained HTML (no external dependencies, CDN-loaded Reveal.js)
- Speaker notes from `SPEAKER_NOTES` metadata (press S to view)
- Figure zoom: content+figure slides generate a companion slide showing the figure at full size
- RelationalAI logo on title slides, brand bug on content slides (when template available)
- Print/PDF export via `?print-pdf` query parameter

#### 5.1.2 Presenter Script Format (Step 8)

The presenter script is a Markdown document that guides the speaker through each slide with contextual information drawn from all source materials — not just what appears on the slide itself.

**Script Location:** `scripts/presentations/generate_presenter_script.py`

**Output:** `6_presenter_script.md` per topic

**Script Block Format:**
```markdown
---

### [SLIDE 5] Diffusion Models Beat GANs on Image Synthesis
**Time:** ~1 min | **Section:** Major Advances

**SAY:**
> This was one of the watershed moments in generative AI. Prafulla Dhariwal
> and Alex Nichol at OpenAI showed that diffusion models could outperform GANs
> on ImageNet — a benchmark GANs had dominated for years. The key insight was
> classifier guidance: by conditioning the diffusion process on a pretrained
> classifier, they achieved FID scores of 2.97, beating BigGAN's 6.95.
>
> What makes this especially relevant at NeurIPS 2025 is that this paper
> catalyzed the entire diffusion architecture wave we'll explore in the next
> few slides.

**CONTEXT** (not spoken — for presenter reference):
- Paper: "Diffusion Models Beat GANs on Image Synthesis" (Dhariwal & Nichol, 2021)
- Presented at: NeurIPS 2021 — now a foundational reference
- Workshop connection: "Advances in Diffusion Models" workshop at NeurIPS 2025
- Speaker at workshop: Jascha Sohl-Dickstein (Google DeepMind)
- Related papers on this topic: #11 DiT, #12 Flow Matching

**TRANSITION:** "Now let's look at how the community built on this foundation
with Flow Matching..."

---
```

**Key Design Principles:**
1. **Slide markers** (`[SLIDE N]`) correspond exactly to the slide numbers in `5_draft_slides_with_images.md` for easy synchronization
2. **SAY blocks** contain the actual spoken narrative — written in natural speech, not bullet points
3. **CONTEXT blocks** provide background the presenter can draw on for Q&A or improvisation, including authors, affiliations, workshop sessions, and related talks
4. **TRANSITION cues** create smooth narrative flow between slides
5. **Timing targets** help the presenter pace the talk (total should match presentation duration)
6. Section banner and agenda slides get shorter scripts (just the transition narrative)

**Additional sources used to enrich the presenter script (beyond what appears on slides):**

| Source | What It Provides |
|--------|-----------------|
| `source_attributions.json` | Workshop names, session titles, speaker names, talk URLs |
| `ranked_papers.json` | Full paper metadata: authors, affiliations, arXiv URLs, publication dates |
| `claude-autonomy/paper-influence/reports/` | Reasoning for why each paper matters, narrative context |
| `analysis/*.md` | Deep technical details, cross-paper themes, debate points |
| `notebook-lm-findings/*.md` | Synthesized insights, quotable summaries, narrative bridges |
| `extracted_content.json` | Section-level analysis with source provenance |

### 5.2 Visual Strategy

A consistent and professional visual style is non-negotiable.

| Category | Strategy | Tools |
|--------------------|----------|-------|
| **Presentation Template** | Create a master template (Google Slides, PowerPoint) with consistent branding, typography, and color scheme. | Google Slides, PowerPoint |
| **Figure Extraction** | Use the pipeline's automated figure extraction module (see 5.2.1 below) | `figure_extractor.py`, GPT-5.2 Vision |
| **Conceptual Diagrams** | Generate diagrams for abstract concepts (e.g., architectures, workflows) using a consistent style. Prioritize clarity over complexity. | Mermaid, D2, Excalidraw, Omnigraffle |
| **Data Visualization** | Create charts and graphs (e.g., for trend analysis) using a dedicated library to ensure they are clean, readable, and consistent. | Plotly, Matplotlib, Seaborn |
| **Video/Demos** | Embed short, high-quality video clips of demos or code walkthroughs. Ensure they are well-edited and captioned. | Screenflow, Camtasia, FFmpeg |

#### 5.2.1 Agent-Based Deep Research Enrichment (Step 3)

Each topic gets a dedicated agent that performs deep research to enrich the slide deck and presenter script with verified, paper-backed references.

**Agent Prompt:** `codex-autonomy/enrich_slides/Instructions.md`

**Inputs (edited in place):**
1. `4.5_draft_slides_with_hyperlinks.md` — the slide deck to enrich
2. `6_presenter_script.md` — the presenter script to enrich

**Outputs (created under each topic directory):**
- `research_neurips_icml_iclr_3y/papers/` — downloaded PDFs
- `research_neurips_icml_iclr_3y/paper_manifest.csv` — structured CSV of all papers
- `research_neurips_icml_iclr_3y/REFERENCE_SET.md` — master reference set
- `research_neurips_icml_iclr_3y/notes/paper_briefs.md` — abstract briefs per paper

**Execution:**
1. Spin up 20 parallel agents (one per topic), each receiving `{{TOPIC_DIR}}`
2. Wait for all 20 to complete
3. Verify outputs: each topic dir should have the 4 required files above
4. Completion signal: `codex-autonomy/enrich_slides/done.txt`
5. Run count: **1 pass** (single run is sufficient for research enrichment)

**Monitoring:** Check completion per topic with:
```bash
for dir in conferences/neurips2025/decks/*/; do
  topic=$(basename "$dir")
  if [ -f "$dir/research_neurips_icml_iclr_3y/paper_manifest.csv" ]; then
    papers=$(wc -l < "$dir/research_neurips_icml_iclr_3y/paper_manifest.csv")
    echo "$topic: $papers papers"
  else
    echo "$topic: NOT DONE"
  fi
done
```

#### 5.2.2 Agent-Based Figure Generation (Step 4)

Each topic gets a dedicated agent that reads the enriched slides, presenter script, and paper PDFs (from Step 3), then generates or extracts figures for every slide. The agent uses a two-pass approach per run: priority slides first (themes, data, architecture), then secondary figures to fill gaps.

**Agent Prompt:** `claude-autonomy/add_pictures_to_slides/Instructions.md`

**Inputs:**
1. `4.5_draft_slides_with_hyperlinks.md` — enriched slide deck from Steps 2-3
2. `6_presenter_script.md` — presenter script for narrative context
3. `research_neurips_icml_iclr_3y/papers/` — downloaded PDFs from Step 3
4. `5_draft_slides_with_images.md` — (if exists) previous version to inventory existing images

**Output:** `5_draft_slides_with_images.md` — slides with image references added

**Figure Generation Strategy:**
1. **Prefer generating new SVG figures** using the best-fit library from the toolkit in Instructions.md:
   - **Tier 1 (preferred):** `plotly` + `kaleido`, `seaborn`, `altair`, `pygal`, `graphviz`, `drawsvg`
   - **Tier 2 (fallback):** `matplotlib`, `svgwrite`, `networkx`
   - **JavaScript:** `mermaid-cli`, `d3-node`, `vega-lite` CLI
2. **Crop from paper PDFs** only as a fallback when the original figure is exceptionally clear
3. All generated figures follow the Midnight Executive color palette (Navy, Ice Blue, Coral, Green)
4. **Never trim captions** — always include complete caption text with source attribution
5. **Maximize font sizes for readability.** Generated figures are displayed at reduced size inside presentation slides (often ~42% of slide width for content+figure layouts). All text in figures must be legible at this rendered size:
   - **Minimum font sizes:** axis labels 14pt, tick labels 12pt, titles 16pt, legend text 12pt, annotations 11pt
   - **Preferred font sizes:** axis labels 18pt, tick labels 14pt, titles 20pt, legend text 14pt — use the largest sizes that fit without breaking the figure's layout or visual balance
   - **Test rule:** if text would be unreadable when the figure is scaled to ~500px wide, increase the font size
   - Avoid thin lines (use 2pt+ stroke width) and low-contrast colors for text elements

**Coverage:** Every paper referenced in the presentation must have at least one associated figure.

**Iterative Execution (3-4 runs):**

This step is designed to run **3-4 times**. Each iteration spins up 20 parallel agents (one per topic). The idempotent design of Instructions.md ensures each run reads the existing `5_draft_slides_with_images.md`, inventories what's already there, and builds on it — no work is lost between iterations.

| Iteration | Goal | Target Coverage | Notes |
|-----------|------|-----------------|-------|
| 1 | Establish baseline | ~50% of slides | Initial SVGs for key slides; mostly svgwrite/matplotlib |
| 2 | Increase by 50% | ~75% of slides | Fill gaps; agents use diverse libraries (plotly, graphviz, etc.) |
| 3 | Full coverage + quality | 100% of slides | Replace low-quality figs; ensure all papers have figures |
| 4 (optional) | Polish + diversify | 100% + variety | Add chart-type variety, multiple figs on data-heavy slides |

**Between each iteration:**
1. Wait for all 20 agents to complete
2. `git add` new SVGs and updated markdown files
3. `git commit` to preserve progress
4. Verify image counts per topic before starting next iteration

**Monitoring:** Count SVGs per topic with:
```bash
for dir in conferences/neurips2025/decks/*/; do
  topic=$(basename "$dir")
  count=$(ls "$dir"assets/generated/*.svg 2>/dev/null | wc -l)
  echo "$topic: $count SVGs"
done
```

#### 5.2.3 Agent-Based Image Validation (Step 5)

Each topic gets a dedicated agent that validates every generated figure against the slide content, presenter script, and — critically — the actual source paper PDFs. The agent keeps valid figures, corrects minor issues, and regenerates figures that misrepresent the paper's data.

**Agent Prompt:** `claude-autonomy/image-validation/Instructions.md`

**Inputs:**
1. `5_draft_slides_with_images.md` — slides with image references
2. `4.5_draft_slides_with_hyperlinks.md` — original slide text with paper references
3. `6_presenter_script.md` — presenter script for narrative context
4. `research_neurips_icml_iclr_3y/papers/` — the actual paper PDFs (agent re-reads these)
5. `assets/generated/*.svg` — the generated SVG figures to validate

**Outputs:**
- Updated `5_draft_slides_with_images.md` — corrected image references
- Corrected/regenerated SVG files in `assets/generated/`
- `assets/generated/validation_report.md` — detailed per-figure verdict report

**Validation Checks (per figure):**
1. **File existence** — does the SVG actually exist on disk?
2. **Slide alignment** — does the figure match the slide's claims?
3. **Script alignment** — does the figure match the presenter narrative?
4. **Paper fidelity** (CRITICAL) — agent re-reads the source paper PDF and verifies:
   - Numbers, benchmark scores, and percentages match the paper's actual results
   - Model names, dataset names, and comparisons are accurate
   - The figure's narrative is faithful to the paper's conclusions
   - Axis labels, units, and scales are correct

**Verdicts:** KEEP | CORRECT | REGENERATE | REMOVE | BROKEN

**Execution:**
1. Spin up 20 parallel agents (one per topic), each receiving `{{TOPIC_DIR}}`
2. Run **after each iteration** of Step 4 (figure generation)
3. The cycle is: `Step 4 iter → Step 5 validate → git commit → next iteration`
4. After the final iteration, review `validation_report.md` across all topics
5. Commit results after each validation pass

**Monitoring:** Check validation results across topics with:
```bash
for dir in conferences/neurips2025/decks/*/; do
  topic=$(basename "$dir")
  report="$dir/assets/generated/validation_report.md"
  if [ -f "$report" ]; then
    echo "$topic: $(grep -c 'KEEP\|CORRECT\|REGENERATE\|REMOVE\|BROKEN' "$report") figures validated"
  else
    echo "$topic: NO REPORT"
  fi
done
```

#### 5.2.4 Visual Quality Control (Step 6.5)

After Step 6 (Reveal.js Build) completes, a visual QC agent inspects the **rendered** presentation to catch layout and readability issues that only become apparent when slides are displayed at presentation resolution. The HTML must already exist — Step 6.5 applies fixes directly to it.

**Agent Prompt:** `claude-autonomy/visual-qc/Instructions.md`

**What it checks (per slide):**

1. **Text-image overlap** — text content colliding with SVG figures, labels overlapping each other, legends covering data
2. **Content clipping / overflow** — text or figure elements cut off at slide edges, boxes extending beyond viewBox bounds
3. **Font size readability** — figure text too small to read at ~42% slide width (~500px); enforces minimum 14pt axis labels, 12pt ticks, 16pt titles
4. **SVG rendering** — blank SVGs, malformed XML, incorrect viewBox, broken transparency
5. **Visual consistency** — color palette adherence (Midnight Executive), uniform style across slides

**Process:**

1. Use the pre-built Reveal.js HTML from Step 6
2. Run `review_revealjs.py --fix` for any remaining structural fixes
3. Screenshot every slide at 1280x720 using Playwright
4. Inspect each screenshot for the issues above
5. Fix by regenerating SVGs with corrected layouts, fonts, positions
6. Rebuild HTML and re-screenshot to verify fixes

**Outputs:**

- Corrected SVGs in `assets/generated/`
- Updated `5_draft_slides_with_images.md` (if references changed)
- `assets/generated/visual_qc_report.md` — per-slide issue/fix report

**Execution:**

1. For topic deep-dives: spin up 20 parallel agents (one per topic)
2. For master/executive: spin up 1 agent per presentation
3. Run **once** after Step 6 (Reveal.js Build) is complete
4. Commit results after completion

**Monitoring:** Check QC results across presentations:
```bash
for dir in conferences/neurips2025/decks/*/; do
  topic=$(basename "$dir")
  report="$dir/assets/generated/visual_qc_report.md"
  if [ -f "$report" ]; then
    issues=$(grep -c "Issue:" "$report" || echo 0)
    fixed=$(grep -c "FIXED" "$report" || echo 0)
    echo "$topic: $issues issues found, $fixed fixed"
  else
    echo "$topic: NO QC REPORT"
  fi
done
```

#### 5.2.5 Figure Extraction Module (used by agent)

The underlying extraction module is available for direct use if needed.

**Module Location:** `src/conference_pipeline/figure_extractor.py`

**Capabilities:**
- Detects figure regions by finding and clustering embedded images (raster)
- Detects vector graphics via figure caption detection ("Figure X:", "Fig. X:")
- Extracts figures as high-resolution PNGs (2x scale by default)
- Generates academic captions using GPT-5.2 vision API
- Automatically stops at References section

**Direct CLI Usage (if needed):**
```bash
python -m conference_pipeline.figure_extractor paper.pdf -o ./figures -m gpt-5.2
```

**Python API (used by agent):**
```python
from conference_pipeline.figure_extractor import extract_figures_from_paper

results = extract_figures_from_paper(
    pdf_path="paper.pdf",
    output_dir="./figures",
    model="gpt-5.2",
    generate_captions=True,
    stop_at_references=True
)
```

**Publication Year Filter:** Only include papers published 2022 or later. Older seminal papers are valuable for context but their figures are less relevant for showcasing current advances.

**Output Structure:**
```
output_dir/
├── figure_01_page2.png      # Extracted figure images
├── figure_02_page3.png
├── figure_03_page12.png
└── extraction_results.json  # Full results with captions and metadata
```

**Figure Types Classified:**
- `diagram` - System diagrams, block diagrams
- `flowchart` - Process flows, pipelines
- `graph/plot` - Line graphs, bar charts, scatter plots
- `architecture` - Neural network architectures
- `table` - Tabular data
- `photo_grid` - Image grids, sample visualizations

**Documentation:** See `docs/figure-extraction.md` for full API reference.

### 5.3 Quality Checklist

This checklist should be used during **Step 7 (Human Review)** and **Step 11 (Final Review)**.

**For All Presentations:**
- [ ] **Clarity:** Is every slide and statement easy to understand? Is jargon minimized or explained?
- [ ] **Accuracy:** Are all data, claims, and paper references correct and properly cited?
- [ ] **Narrative:** Does the presentation tell a coherent story, or is it just a list of facts?
- [ ] **Visuals:** Are all visuals clean, consistent, and supportive of the content?
- [ ] **Timing:** Does the presentation fit within its allotted time?

**Master Presentation (90 min) Specifics:**
- [ ] All 20 topics represented (at least mentioned)
- [ ] Cross-topic connections explicit
- [ ] "What didn't work" section is candid and insightful
- [ ] Predictions are grounded in evidence presented

**Executive Summary (30 min) Specifics:**
- [ ] Each key shift is tied to a clear business implication
- [ ] The 5 papers chosen are memorable and their importance is clear
- [ ] Strategic recommendations are concrete and actionable
- [ ] 5-year trends arc is concise and accessible to non-specialists
- [ ] Prediction scorecard is visually compelling (grid/matrix format)
- [ ] 2026 predictions are grounded in the validated trend trajectories

---

## Part 6: Content Priority Matrix

For time-constrained situations, prioritize these elements:

### Tier 1: Essential (Always Include)
- Gated Attention (Best Paper)
- Test-time compute paradigm shift
- Agentic AI advances (OpenHands)
- AI for Science growth

### Tier 2: Important (Include if Time)
- 1-Bit LLMs / efficiency
- Data attribution economics
- Small Language Models
- Benchmark contamination crisis

### Tier 3: Supporting (For Deep-Dives)
- Individual paper details
- Historical evolution
- Industry case studies
- Open research questions

---

## Part 7: Ranked Paper References

Every presentation **must conclude** with a comprehensive list of all referenced papers, ranked by importance and scored wherever possible. This serves as both a resource for the audience and a transparent accounting of sources.

### 7.1 Ranking Methodology

Papers are ranked using a weighted scoring system based on the following criteria:

| Criterion | Weight | Description |
|-----------|--------|-------------|
| **Conference Mention Frequency** | 25% | How often the paper was cited/discussed at NeurIPS 2025 |
| **Keynote/Spotlight Status** | 30% | Whether paper was featured in keynotes, orals, or spotlights |
| **Recency** | 20% | Preference for 2024-2025 publications (score 0-10: 10 for 2025, 8 for 2024, 5 for 2023, 2 for 2022, 0 for older) |
| **Citation Count** | 5% | External citation metrics scaled 0-10: 0 for no citations, linear up to 10 for 100+ citations (Semantic Scholar, Google Scholar) |
| **Topic Relevance** | 20% | Direct relevance to the presentation topic |

The final score is calculated as: `Score = 0.25×Mention + 0.30×Keynote + 0.20×Recency + 0.05×Citation + 0.20×Relevance`

### 7.2 Reference Slide Format

Each presentation should include reference slides as an **appendix** (not counted in timed presentation slides). The appendix must include **all referenced papers**; use continuation slides as needed. Scores should be shown wherever available; if a score component is missing, mark it as **N/A**.

**For 60-minute Topic Deep-Dives (minimum 3 appendix slides + continuations as needed):**
```
┌─────────────────────────────────────────────────────────────┐
│  REFERENCED PAPERS (Appendix Slides 61+)                    │
│                                                             │
│  Slide 1: Top 10 Papers (Ranked #1-10)                      │
│  - Paper title, authors, venue                              │
│  - Score breakdown: [Mention: X | Keynote: X | Citation: X] │
│  - Link/DOI                                                 │
│                                                             │
│  Slide 2+: Papers #11+                                      │
│  - Same format as above                                     │
│                                                             │
│  Final Slide: Additional Resources                          │
│  - Full bibliography link (online)                          │
│  - Topic analysis file reference                            │
│  - Related NotebookLM findings                              │
└─────────────────────────────────────────────────────────────┘
```

**For 90-minute Master Presentation (minimum 5 appendix slides + continuations as needed):**
```
┌─────────────────────────────────────────────────────────────┐
│  REFERENCED PAPERS (Appendix Slides 91+)                    │
│                                                             │
│  Slide 1: Top 10 Cross-Topic Papers                         │
│  Slide 2: Architecture & Efficiency Papers (#11-20)         │
│  Slide 3: Agentic AI & Science Papers (#21-30)              │
│  Slide 4: Data & Tools Papers (#31-40)                      │
│  Slide 5+: Continuations as needed                          │
│  Final Slide: Full Bibliography & Resources                 │
└─────────────────────────────────────────────────────────────┘
```

**For 30-minute Executive Summary (minimum 2 appendix slides + continuations as needed):**
```
┌─────────────────────────────────────────────────────────────┐
│  KEY PAPERS (Appendix Slides 31+)                           │
│                                                             │
│  Slide 1: The 5 Essential Papers (with brief rationale)     │
│  Slide 2+: Remaining referenced papers (ranked)             │
│  Final Slide: Where to Learn More                           │
│           - Link to full bibliography                       │
│           - Topic deep-dive recommendations                 │
└─────────────────────────────────────────────────────────────┘
```

### 7.3 Source Data for Rankings

Rankings should be derived from Claude influential paper reports as the primary source:

| Source | Location | Use |
|--------|----------|-----|
| Claude Rankings | `claude-autonomy/paper-influence/reports/*_influential_papers.md` | **Primary source** - ranking with reasoning |
| Codex Rankings | `codex-autonomy/paper-influence/reports/*_influential_papers.md` | Cross-validation only (⚠️ verify links/titles first) |
| NeurIPS Papers | `exhaustive_extractions/papers/by_topic/*.jsonl` | Topic statistics, acceptance data |

When cross-validating with Codex rankings, verify paper URLs and titles against arXiv before including. If a paper appears in only one source, include it with partial scoring and mark missing criteria as **N/A**.

### 7.4 Example Reference Entry

```
#1  Gated Attention Units (Best Paper Award)
    Authors: Peng et al. (Anthropic)
    Score: 0.94 [Mention: 0.95 | Keynote: 1.0 | Recency: 1.0 | Citation: 0.85 | Relevance: 0.90]
    Link: https://arxiv.org/abs/2502.XXXXX
    Why it matters: Resolves the expressiveness bottleneck in standard attention
```

---

## Part 8: Refine Mode

### 8.1 When to Use Refine Mode

The standard pipeline (Parts 2-5) builds presentations from scratch. **Refine mode** is for topics where significant work already exists but needs improvement — either because requirements evolved, quality is uneven, or content drifted during iterative generation.

Use refine mode when:
- A topic has most pipeline stages complete but output quality is inconsistent
- The building plan was updated after a topic was built (e.g., new slide format requirements)
- Link density is below the ≥2.5/slide target and deep research already ran
- Figures exist but their Python generation code is missing (orphan SVGs)
- The presenter script has repetition or cohesion problems
- Slides have concept-level duplication across sections
- Downstream files are stale (e.g., `presentation.html` was built before `5_draft_slides_with_images.md` was updated)

Do **NOT** use refine mode when:
- A topic has no pipeline output yet → use the standard build pipeline
- Only one specific step needs re-running → use the standard `STEP=N` parameter

### 8.2 Dependency Graph

Understanding dependencies is critical for refine mode. Changing an upstream file invalidates all downstream files that depend on it. The orchestrator must cascade changes in the correct order.

```
DEPENDENCY GRAPH — What invalidates what

4.5_draft_slides_with_hyperlinks.md  (authoritative text + links)
  │
  ├──► 5_draft_slides_with_images.md  (text copied from 4.5 + image refs)
  │     │
  │     ├──► presentation.html  (built from 5 + SVGs)
  │     │     ├──► presentation_slide_mapping.json  (generated alongside HTML)
  │     │     ├──► visual_qc_report.md  (screenshots of HTML)
  │     │     └──► presentation.pdf  (exported from HTML)
  │     │
  │     ├──► 6_presenter_script.md  (narrative derived from 5)
  │     │     ├──► 6_presenter_script_notebooklm_2host.md  (transformed from 6)
  │     │     └──► presentation_video_notebooklm.mp4  (from script + HTML)
  │     │
  │     └──► validation_report.md  (validates SVGs against 5 + papers)
  │
  └──► research_neurips_icml_iclr_3y/  (papers downloaded during enrichment)
        └──► (feeds into figure generation and validation)

assets/generated/*.svg  (figures)
  │
  ├──► 5_draft_slides_with_images.md  (references SVG paths)
  ├──► presentation.html  (embeds SVG content inline)
  ├──► figure_manifest.json  (tracks SVGs → generators)
  └──► gen_batch*.py  (generation code should exist for every SVG)
```

**Cascade rules:**

| What changed | Must regenerate | Can skip |
|---|---|---|
| Slide text in 4.5 (bullets, titles) | 5 (text sync), HTML, script, video | SVGs (unless slide meaning changed) |
| Only hyperlinks in 4.5 (same text, new `[text](url)`) | 5 (link sync only), HTML | SVGs, script, video |
| SVG files on disk | HTML (re-embed), validation | 5 (refs unchanged), script |
| Slide reorder/merge in 4.5 | 5, HTML, slide mapping, script, video | Research dir |
| Presenter script only | 2-host script, video | 5, HTML, SVGs |
| 2-host script only | Video | Everything else |

### 8.3 Refine Pipeline Overview

The refine pipeline has 5 sub-steps that run selectively based on what the audit discovers:

```
┌─────────────────────────────────────────────────────────────┐
│  R1: AUDIT (always runs first)                              │
│  - Link density per slide                                   │
│  - Image coverage percentage                                │
│  - Repetition detection (slides + scripts)                  │
│  - Orphan SVG detection (SVGs without gen code)             │
│  - Staleness detection (downstream older than upstream)     │
│  - Format compliance (metadata in HTML comments, not bold)  │
├─────────────────────────────────────────────────────────────┤
│  R2: CONTENT REFINEMENT (if audit finds text/link issues)   │
│  - Cross-section dedup at concept level                     │
│  - Re-enrich links (reuse existing research dir, no re-DL)  │
│  - Fix format compliance issues                             │
│  - Sync text changes from 4.5 → 5 (preserve image refs)    │
├─────────────────────────────────────────────────────────────┤
│  R3: FIGURE REFINEMENT (if audit finds figure issues)       │
│  - Reconstruct gen_*.py for orphan SVGs                     │
│  - Generate missing figures for uncovered slides            │
│  - Replace low-quality figures (svgwrite → plotly/seaborn)  │
│  - Validate existing figures against current slide text     │
│  - Preserve all figures with KEEP verdict                   │
├─────────────────────────────────────────────────────────────┤
│  R4: CASCADE (propagate changes downstream)                 │
│  - If 4.5 changed: sync text into 5, rebuild HTML          │
│  - If SVGs changed: rebuild HTML                            │
│  - If HTML rebuilt: re-run visual QC                        │
│  - If content changed: regenerate presenter script          │
│  - Always: regenerate slide mapping                         │
├─────────────────────────────────────────────────────────────┤
│  R5: SCRIPT DEDUP (if audit finds repetition)               │
│  - Full-deck dedup pass on 6_presenter_script.md            │
│  - Separate dedup pass on 6_presenter_script_notebooklm_2host│
│  - Cross-section statistic repetition elimination           │
│  - Regenerate video if 2-host script changed                │
└─────────────────────────────────────────────────────────────┘
```

### 8.4 R1: Audit — Quality Assessment

The audit produces a structured report identifying every deficiency. It checks:

**Link density:**
- Count `http` occurrences per slide in `4.5_draft_slides_with_hyperlinks.md`
- Flag slides with 0 links and overall density < 2.5/slide
- Check if `research_neurips_icml_iclr_3y/` exists (can be reused for re-enrichment)

**Image coverage:**
- Count slides with at least one `.svg` reference in `5_draft_slides_with_images.md`
- Flag slides missing figures (especially slides with `FIGURE_NEED:` metadata)
- Identify slides where image ref exists but SVG file is missing on disk (BROKEN)

**Orphan SVGs:**
- List all `assets/generated/*.svg` files
- Cross-reference against functions in `gen_batch*.py` and `gen_annotations.py`
- Flag SVGs with no generating function (need code reconstruction)

**Content repetition:**
- Detect the same paper/framework/statistic discussed substantively in multiple sections
- Detect slides with >60% bullet overlap
- Flag repeated statistics in presenter script (same number mentioned 3+ times)

**Format compliance:**
- Check for `**Section:**`, `**Speaker Notes:**`, `**Figure:**`, `**Time:**` bold-text metadata (should be HTML comments)
- Check for blockquote speaker notes (`> text`) instead of `SPEAKER_NOTES:` in comments
- Check for missing `SECTION:` or `SLIDE_TYPE:` metadata

**Staleness detection:**
- Compare modification timestamps of dependent files
- Flag when upstream file is newer than downstream (e.g., `4.5` newer than `5`, or `5` newer than `presentation.html`)

**Output:** `refinement_audit.json` with categorized findings and recommended R-steps.

### 8.5 R2: Content Refinement

Content refinement modifies `4.5_draft_slides_with_hyperlinks.md` to fix text-level issues while preserving as much existing work as possible.

**Dedup strategy:**
1. Send full deck to a single LLM call for concept-level dedup (similar to Step 3.5 consolidation but operating on the hyperlinked version)
2. Identify slides where the same paper or framework is discussed substantively in multiple sections
3. Consolidate into the most appropriate section; other sections get a brief cross-reference ("see Slide N")
4. Conservative: max 3-4 merges per 60-slide deck

**Link re-enrichment (reusing existing research):**
1. Check if `research_neurips_icml_iclr_3y/` already has papers and manifest
2. If yes: re-run `enrich_hyperlinks.py` (dictionary pass) using existing `ranked_papers.json` and `source_attributions.json` — **no new downloads**
3. If density still below target: run `enrich_hyperlinks_agent.py` (Claude-based pass) to contextually find linkable terms — **no new downloads**
4. Only if density remains critically low (<1.5/slide) after both passes: run a targeted deep research agent on specific under-linked slides (not the full topic)

**Format compliance fixes:**
- Convert any bold-text metadata to HTML comment format
- Add missing `SECTION:` and `SLIDE_TYPE:` fields
- Preserve all existing content and hyperlinks

### 8.6 R3: Figure Refinement

Figure refinement addresses three categories: orphan SVGs (missing code), missing figures (uncovered slides), and low-quality figures.

**Orphan SVG code reconstruction:**
1. Read each orphan SVG's XML to extract: text labels, colors, dimensions, chart type (bar/line/flow/etc.)
2. Read the slide in `5_draft_slides_with_images.md` that references it to understand context
3. Generate a Python function in `gen_reconstructed.py` that would produce an equivalent SVG
4. The function must use the **same library** as the original (detect from SVG attributes: matplotlib generates `<svg>` with specific patterns, plotly generates different patterns, svgwrite is raw `<svg>`)
5. Include docstring documenting what the figure depicts and its data sources
6. Run the function to verify it produces a valid SVG (but don't replace the original unless the reconstructed version is better)

**Missing figure generation:**
- Read audit results for slides flagged as missing figures
- Follow the same agent-based approach as Step 4, but scoped to only the missing slides
- Reuse the existing `research_neurips_icml_iclr_3y/papers/` for data extraction
- Add generated SVGs to `5_draft_slides_with_images.md`

**Low-quality figure replacement:**
- Identify figures using only `svgwrite` (raw geometric shapes) that could benefit from a higher-tier library (plotly, seaborn, graphviz)
- Only replace if the replacement clearly improves readability and data presentation
- Preserve the original SVG as `<name>_v1.svg` before replacing

**Validation:**
- Run image validation (Step 5) on any new or modified figures
- Reuse existing validation verdicts (KEEP) for unchanged figures

### 8.7 R4: Cascade — Propagating Changes Downstream

After R2 and/or R3 modify upstream files, R4 propagates those changes through the dependency graph.

**Smart sync: 4.5 → 5**

This is the most delicate operation. When `4.5_draft_slides_with_hyperlinks.md` changes (R2), the text portion of `5_draft_slides_with_images.md` must be updated while **preserving all image references**.

Strategy:
1. Parse both files into slide objects (title, bullets, metadata, image refs)
2. Match slides by number (or title if renumbered)
3. For each matched slide: replace text+metadata from 4.5, keep `![caption](path)` image references from 5
4. For new slides (in 4.5 but not 5): add without images (flag for R3)
5. For removed slides (in 5 but not 4.5): remove entirely
6. Write updated `5_draft_slides_with_images.md`

**HTML rebuild:**
```bash
python3 scripts/presentations/md_to_revealjs.py \
  -i <TOPIC_DIR>/5_draft_slides_with_images.md \
  -o <TOPIC_DIR>/presentation.html -v
python3 scripts/presentations/review_revealjs.py \
  --input <TOPIC_DIR>/presentation.html --fix
```

**Presenter script regeneration:**
- Only regenerate if slide content changed (not just link additions or SVG updates)
- When regenerating, explicitly instruct the generator to avoid repeating statistics that appear in figure annotations (read `figure_manifest.json` first)

**Selective visual QC:**
- If only a few SVGs changed: screenshot only those slides, not the whole deck
- If HTML was fully rebuilt: run full QC

### 8.8 R5: Script Deduplication

The presenter script (both single-host and 2-host) suffers from repetition because:
1. Section-by-section generation means each section independently introduces key statistics
2. The existing dedup pass catches some but not all (misses same fact in different wording)
3. The 2-host dialogue transformation amplifies any remaining repetition

**Single-host dedup (6_presenter_script.md):**

Send the full script to an LLM with an explicit dedup prompt that:
- Identifies statistics/numbers mentioned more than twice
- Keeps the FIRST substantive mention of each statistic (usually in the section where it's most relevant)
- Replaces subsequent mentions with forward/back-references ("as we saw earlier", "recall the 400,000× speedup from Slide 5")
- Preserves all `[SLIDE N]`, `[ZOOM N]`, `CONTEXT`, `REFS`, `FIGURE`, and `TRANSITION` markers
- Does NOT modify `CONTEXT` blocks (those are reference material, not spoken)
- Specifically targets the opening/executive-summary slides where repetition is worst

**2-host dedup (6_presenter_script_notebooklm_2host.md):**

Run a separate dedup pass AFTER the 2-host transformation:
- Identify where both hosts echo the same statistic within 3 turns
- Reduce to one host stating it, the other reacting to it (not repeating the number)
- Identify where the "curious host" asks a question that was already answered 2 slides ago
- Replace with a progressive question that builds on the earlier answer
- Cap any single statistic to max 3 mentions across the entire script (first introduction + max 2 callbacks)

**Script regeneration settings:**

When `generate_presenter_script.py` is run during refinement, add these constraints to the prompt:
- Read `figure_manifest.json` and avoid narrating text that's already visible in figures
- Read the slide deck with a "statistics inventory" — extract all numbers/percentages/benchmarks, assign each to ONE primary slide, and reference (not re-state) in others
- The cohesion pass should receive the full script + the statistics inventory to catch cross-section repetition

### 8.9 Refine Mode Output

After refinement completes, the orchestrator produces:

```
REFINEMENT REPORT for topic [XX]

Audit findings:
  Link density:     [before] → [after]  (target: ≥2.5/slide)
  Image coverage:   [before] → [after]  (target: ≥60%)
  Orphan SVGs:      [before] → [after]  (target: 0)
  Repetition score: [before] → [after]  (lower is better)
  Format issues:    [before] → [after]  (target: 0)
  Stale files:      [before] → [after]  (target: 0)

Steps executed:
  R2 (content):  [YES/SKIPPED] — [N slides modified, M links added]
  R3 (figures):  [YES/SKIPPED] — [N SVGs reconstructed, M new, K replaced]
  R4 (cascade):  [YES/SKIPPED] — [files regenerated: ...]
  R5 (scripts):  [YES/SKIPPED] — [N repetitions removed]

Files modified:
  [list of all files changed during refinement]
```

---

## Appendix A: Source File Quick Reference

```
# Topic Analyses
conferences/neurips2025/analysis/01_tools_and_open_source.md
conferences/neurips2025/analysis/02_genai_architectures.md
... (01-20)

# Influential Papers (Claude)
conferences/neurips2025/agent-work/claude/paper-influence/reports/*_influential_papers.md

# Influential Papers (Codex)
conferences/neurips2025/agent-work/codex/paper-influence/reports/*_influential_papers.md

# Paper Rankings
conferences/neurips2025/audio/*/paper_ranks/analysis.md
conferences/neurips2025/audio/*/paper_ranks/ranked_papers.json

# NotebookLM Findings
conferences/neurips2025/agent-work/notebook-lm/*.md (44 files)

# Trends Analysis
conferences/neurips2025/agent-work/claude/trends-through-the-years/*.md
conferences/neurips2025/agent-work/codex/trends-through-the-years/*.md
```

---

## Appendix B: The 20 Topics

| # | Topic | Primary Focus |
|---|-------|---------------|
| 01 | Tools and Open Source | Infrastructure, benchmarks, frameworks |
| 02 | GenAI Architectures | Transformers, attention, alternatives |
| 03 | Data Preparation | Curation, filtering, cleaning |
| 04 | Data Attribution | Influence functions, provenance |
| 05 | Data Markets | Valuation, licensing, economics |
| 06 | Visual Models | Vision transformers, diffusion, VAR |
| 07 | Tabular Models | TabPFN, structured data |
| 08 | Language Models | LLMs, reasoning, scaling |
| 09 | GenAI in Science | Biology, physics, materials |
| 10 | Serendipitous Findings | Unexpected discoveries |
| 11 | Ethical Problems | Safety, bias, alignment |
| 12 | Commercial Applications | Production deployments |
| 13 | Industry Insights | Practitioner lessons |
| 14 | Synthetic Data | Generation, augmentation |
| 15 | What's Happening | Conference meta-analysis |
| 16 | NeurIPS Awards | Best papers, recognition |
| 17 | Scaling & Efficiency | Laws, 1-bit, optimization |
| 18 | Agentic AI | Agents, autonomy, tools |
| 19 | Notable Quotes | Speaker highlights |
| 20 | Small Language Models | Efficient small models |

---

## Revision History

| Version | Date       | Author      | Changes                                                                                                                                                             |
|:--------|:-----------|:------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1.0     | 2026-02-01 | Claude      | Initial creation of the presentation building plan.                                                                                                                 |
| 1.1     | 2026-02-01 | Gemini-CLI  | - Added "Narrative and Storytelling" guidance.<br>- Expanded "Implementation Recommendations" with a detailed Visual Strategy and a "Review, Rehearsal, and Feedback" step.<br>- Refined executive summary tone. |
| 1.2     | 2026-02-02 | Codex       | - Corrected source paths and trend document count.<br>- Standardized attendance/paper metrics and clarified main-track vs. total.<br>- Fixed 60-minute slide budget pacing.<br>- Replaced "Chinchilla++" with "Chinchilla + Farseer". |
| 1.3     | 2026-02-02 | Claude      | - Removed SECTION 2: HISTORICAL CONTEXT from topic deep-dive template.<br>- Changed slide pacing to 1 minute per slide (60/90/30 slides for respective durations).<br>- Added Part 7: Ranked Paper References with scoring methodology.<br>- Renumbered template sections accordingly. |
| 1.4     | 2026-02-02 | Claude      | - Clarified that reference slides are appendix material, not counted in timed presentation.<br>- Updated slide numbering: references come after main slides (61-63, 91-95, 31-32). |
| 1.5     | 2026-02-02 | Claude      | - Added section 5.2.1 Figure Extraction Pipeline with detailed usage instructions for the automated figure extraction tool (`figure_extractor.py`).<br>- Updated vision model references from GPT-4o to GPT-5.2. |
| 1.6     | 2026-02-02 | Claude      | - Restructured 5.1 Implementation Pipeline: figure extraction now runs FIRST to build asset inventory.<br>- Added 6-step workflow: (1) Figure extraction, (2) Content synthesis, (3) Bullets-only draft, (4) Human review, (5) Image integration, (6) Final review.<br>- Added section 5.1.1 with PPTX output format using RelationalAI template and python-pptx code examples. |
| 1.7     | 2026-02-02 | Codex       | - Tightened topic analysis glob to avoid non-topic files.<br>- Made GPT-5.2 required for figure extraction defaults and CLI examples.<br>- Required template to be copied into repo with a fixed path.<br>- Updated reference appendix guidance to include all references with scores where available and variable slide counts. |
| 1.8     | 2026-02-02 | Claude      | - **Removed podcast frequency rankings** as source (unreliable for paper prioritization).<br>- **Added quality warning** for codex-autonomy/paper-influence (broken links, incorrect titles need validation).<br>- **Designated claude-autonomy/paper-influence as primary source** for paper rankings.<br>- **Added 2022+ publication filter** for figure extraction (older papers excluded).<br>- **Added exhaustive_extractions/papers/by_topic/** reference for NeurIPS acceptance statistics by topic. |
| 1.9     | 2026-02-07 | Claude      | - **Added Step 6: Presenter Script Generation** with detailed format spec (slide markers, SAY/CONTEXT/TRANSITION blocks, timing targets).<br>- Renumbered Final Review to Step 7.<br>- Added section 5.1.2 documenting presenter script format, source materials used, and design principles.<br>- Updated rehearsal step to reference presenter script. |
| 2.0     | 2026-02-08 | Claude      | - **Added Step 3: Deep Research Enrichment** between draft generation and figure generation.<br>- Agents do deep research per topic using primary sources (NeurIPS/ICML/ICLR 3-year horizon, OpenReview, arXiv) to verify and enrich slides and presenter scripts with paper-backed claims.<br>- Required outputs: downloaded PDFs, paper_manifest.csv, REFERENCE_SET.md, paper_briefs.md.<br>- Implemented via `codex-autonomy/enrich_slides/` (20 parallel screen agents).<br>- Renumbered Steps 3-7 to Steps 4-8. Updated all cross-references. |
| 2.1     | 2026-02-08 | Claude      | - **Rewrote Step 4 (Figure Generation)** to match actual agent-based implementation.<br>- Now references `claude-autonomy/add_pictures_to_slides/Instructions.md` as the agent prompt (replaces never-implemented `generate_slide_figures.py`).<br>- Added: two-pass approach (priority then secondary), SVG generation preferred over paper crops (`svgwrite` + `matplotlib`), existing image inventory before overwriting, complete caption requirement (never trim).<br>- Updated section 5.2.1 to match new workflow and tooling.<br>- Updated `add_pictures_to_slides/Instructions.md` with caption, idempotency, and SVG generation requirements. |
| 2.2     | 2026-02-09 | Claude      | - **Added explicit agent execution instructions** to Steps 3 and 4 in the pipeline.<br>- Step 3 (enrich_slides): prompt path, 20 parallel agents, completion signal, verification commands.<br>- Step 4 (add_pictures_to_slides): **3-4 iterative runs** with coverage targets per iteration (50% → 75% → 100% → polish), git commit between runs, SVG monitoring script.<br>- Added section 5.2.1 for Deep Research Enrichment agent execution details.<br>- Renumbered 5.2.1 → 5.2.2 (Figure Generation), 5.2.2 → 5.2.3 (Figure Extraction Module).<br>- Updated 5.2.2 library references to match expanded toolkit (Tier 1/2/JS from Instructions.md).<br>- **Added trends-through-the-years to Executive Summary**: new section 2 "How We Got Here: 5-Year Arc", prediction scorecard in Close, trends context in each Shift and "What Didn't Work".<br>- Rebalanced 30-min slide budget (7 sections, still 30 slides).<br>- Added 3 trends-related items to Executive Summary quality checklist.<br>- Clarified "Source Material Used" header in section 5.1.2. |
| 2.3     | 2026-02-09 | Claude      | - **Added Step 5: Image Validation** — new agent-based validation step that runs after each Step 4 iteration.<br>- Created `claude-autonomy/image-validation/Instructions.md` with full validation workflow: file existence, slide alignment, script alignment, and paper fidelity checks (agent re-reads source PDFs).<br>- Verdicts: KEEP, CORRECT, REGENERATE, REMOVE, BROKEN — with per-figure detailed report.<br>- Added section 5.2.3 documenting validation agent execution (20 parallel agents, monitoring script).<br>- Pipeline cycle: Step 4 generate → Step 5 validate → commit → next iteration.<br>- Renumbered Steps 5-8 → Steps 6-9. Renumbered 5.2.3 → 5.2.4 (Figure Extraction Module).<br>- Updated Step 6 (Human Review) to include reviewing validation_report.md. |
| 2.4     | 2026-02-09 | Claude      | - **Updated ranking methodology** across all pipeline documents: Recency 5% → 20% (score 0-10: 10 for 2025, 8 for 2024, 5 for 2023, 2 for 2022, 0 older), Citation Count 20% → 5% (linear 0-10: 0 for none, 10 for 100+).<br>- Propagated new formula to `claude-autonomy/paper-influence/README.md`, `codex-autonomy/paper-influence-archive/README.md`, `codex-autonomy/paper-influence/README.md`, and `analysis/influential_paper_selection.md`.<br>- **Created `claude-autonomy/Execute_Presentation_Plan.md`** — orchestrator prompt that reads this plan, assesses current state, and executes the pipeline step-by-step with parallel agents.<br>- Added section 5.0 pointing to the orchestrator prompt. |
| 2.5     | 2026-02-09 | Claude      | - **Made orchestrator prompt parametrizable** with three parameters: `PRESENTATION_TYPE` (topic-deep-dive/master/executive-summary), `TOPICS` (all or specific numbers), `STEP` (next/specific step number).<br>- Added Route: Master Presentation (M0-M3) with prerequisite checks, content synthesis agent prompt, and commit workflow.<br>- Added Route: Executive Summary (E0-E3) with prerequisite checks, content synthesis agent prompt, and commit workflow.<br>- Added natural-language command parsing with examples table.<br>- Topic scoping: all steps now operate on TOPICS subset instead of hardcoded all-20.<br>- Updated section 5.0 in plan with parameter table and example commands. |
| 2.6     | 2026-02-09 | Claude      | - **Aligned master/executive presentations with topic deep-dive pipeline.** Added section 3.6 (Adapted Pipeline) specifying the same numbered file convention (`1_draft_slides.md` through `6_presenter_script.md`) for all presentation types.<br>- Added section 4.4 (Executive Summary Adapted Pipeline).<br>- **Rewrote orchestrator Route: Master** from 3-step one-shot (M0-M3) to 9-step staged pipeline (M0-M9): populate research dir → stages 1-2 draft → stage 3 reflow → stage 4 sanity → stage 4.5 hyperlinks → stage 5 figure gen+validation loop → stage 6 presenter script.<br>- **Rewrote orchestrator Route: Executive Summary** to follow same staged pattern (E0-E5).<br>- **Research directory:** changed from "copy all PDFs from source topics" to "copy only papers referenced in slides" (~26 PDFs vs 418).<br>- Updated Quick Reference tables with separate sections for topic vs master/executive pipelines. |
| 2.7     | 2026-02-10 | Claude      | - **Added Step 5.5: Visual Quality Control** — new agent-based QC step that builds the Reveal.js HTML, renders every slide in a headless browser (Playwright, 1280x720), and checks for visual issues: text-image overlap, content clipping/overflow, unreadable font sizes, broken SVG rendering, and visual inconsistencies.<br>- Agent fixes issues by regenerating SVGs with corrected layouts, larger fonts, repositioned elements, and widened viewBoxes, then rebuilds and re-screenshots to verify.<br>- Created `claude-autonomy/visual-qc/Instructions.md` with full QC workflow.<br>- Added section 5.2.4 (Visual Quality Control) documenting the agent, inputs, outputs, and monitoring script.<br>- Renumbered 5.2.4 → 5.2.5 (Figure Extraction Module).<br>- Step 5.5 runs once after the Step 4+5 loop completes (not after each iteration).<br>- Updated Step 6 (Human Review) to include reviewing visual_qc_report.md. |
| 2.8     | 2026-02-10 | Claude      | - **Replaced PPTX-based Step 7 with Reveal.js Presentation Build.** Step 7 now converts `5_draft_slides_with_images.md` → `presentation.html` using `md_to_revealjs.py` + `review_revealjs.py`.<br>- Updated Step 9 (Final Review) to review `presentation.html` in browser instead of PPTX export.<br>- Rewrote section 5.1.1 from "Output Format: PowerPoint (PPTX)" to "Output Format: Reveal.js HTML" with slide types table, workflow, and features list.<br>- Updated orchestrator (`Execute_Presentation_Plan.md`): new Step 7 section, updated Step 9, added M8 (Reveal.js Build) to master route, renumbered M8→M9 (Presenter Script) and M9→M10 (Report), updated all cross-references.<br>- Updated quick reference tables with Step 7 / Stage 7 rows and completion signals. |
| 2.9     | 2026-02-17 | Claude      | - **Synced pipeline step numbering with Execute_Presentation_Plan.md.** The orchestrator had evolved to an 11-step pipeline while this plan still showed 9 steps.<br>- Added **Step 5.1: Figure Annotation** (document SVG generation code with docstrings, create figure_manifest.json).<br>- Moved Reveal.js Build from Step 7 → **Step 6** (now runs before Visual QC).<br>- Renamed Visual QC from Step 5.5 → **Step 6.5** (runs after Step 6, fixes applied directly to pre-built HTML).<br>- Renamed Human Review from Step 6 → **Step 7**.<br>- Added **Step 9: Video Generation** (NotebookLM-style 2-host dialogue video via `build_notebooklm_style_presenter_video.py`).<br>- Added **Step 10: PDF Export** (Reveal.js HTML → PDF via decktape or Playwright).<br>- Renamed Final Review from Step 9 → **Step 11**.<br>- Updated all cross-references: section 5.0 (checkpoints 7 and 11), section 5.1.2 (Step 8), section 5.2.4 (Step 6.5), section 5.3 (Steps 7 and 11).<br>- Updated Execute_Presentation_Plan.md "9-step pipeline" → "11-step pipeline". |
| 3.0     | 2026-02-17 | Claude      | - **Added Part 8: Refine Mode** (sections 8.1-8.9) for revising topics with existing work.<br>- 8.1: When to Use Refine Mode — criteria for choosing refine vs. full build.<br>- 8.2: Dependency Graph — ASCII diagram of file dependencies with cascade rules table (text changes, link-only, SVG-only, slide reorder, script-only).<br>- 8.3: Refine Pipeline Overview — 5-step refine pipeline (R1 Audit → R2 Content → R3 Figures → R4 Cascade → R5 Scripts).<br>- 8.4: R1 Audit — link density, image coverage, orphan SVG detection, script repetition scoring, format compliance, staleness checks.<br>- 8.5: R2 Content Refinement — concept-level dedup, link re-enrichment using existing research dir, format compliance fixes.<br>- 8.6: R3 Figure Refinement — orphan SVG code reconstruction, missing figure generation, low-quality SVG replacement.<br>- 8.7: R4 Cascade — smart 4.5→5 sync preserving image refs, HTML rebuild, selective visual QC, presenter script regeneration.<br>- 8.8: R5 Script Deduplication — statistics inventory approach (one primary slide per stat), single-host and 2-host dialogue dedup passes.<br>- 8.9: Refine Mode Output — standardized refinement report format.<br>- **Updated Execute_Presentation_Plan.md**: added STEP values `refine`, `R1`-`R5` to parameter table; added 7 refine-mode command examples; added full Route: Refine Mode section with R0-R5 substeps including bash audit scripts, agent prompts, cascade logic, and report template. |
