<a id="top"></a>

<h1 align="center">Time-Series Memory</h1>

<p align="center">
  <b>How does a time-series model retain and access information beyond its immediate input window?</b><br>
  A curated paper collection, and the companion to our survey <a href="https://arxiv.org/abs/2609.06006"><i>Memory in Deep Time-Series Models</i></a>.
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2609.06006"><img alt="arXiv 2609.06006" src="https://img.shields.io/badge/arXiv-2609.06006-b31b1b"></a>
  <a href="#contributing"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-2a9d8f"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-lightgrey"></a>
  <a href="#citation"><img alt="Cite" src="https://img.shields.io/badge/cite-BibTeX-blue"></a>
</p>

<p align="center">
  <img alt="Internal, explicit, retrieval and agentic memory, with their subclasses" src="assets/taxonomy.png" width="900">
</p>

<p align="center"><sub>The four memory classes and their subclasses. Figure from the survey.</sub></p>

Deep learning for time series has moved through recurrence, attention, structured state, retrieval augmentation,
foundation models and tool-using agents. These are usually surveyed apart. This collection organizes them by one
thing, the model's **memory**, on a spectrum from *implicit internal state* to *explicitly curated, agent-managed
stores*.

<p align="center">
  <b><a href="#internal">🧠 Internal</a> &nbsp;→&nbsp; <a href="#explicit">💾 Explicit</a> &nbsp;→&nbsp; <a href="#retrieval">🔎 Retrieval</a> &nbsp;→&nbsp; <a href="#agentic">🤖 Agentic</a></b>
</p>

**What you get here**

- **Papers grouped by how they remember**, not by backbone, each with one line on what its memory holds.
- **A shared vocabulary**: [four axes](#axes) that describe any method's memory.
- **Benchmarks, libraries and related surveys**, and what a memory-specific evaluation should report.

<details>
<summary><b>Timeline: how memory mechanisms evolved, 2015 to 2026</b></summary>

![Representative methods on a time axis, coloured by memory class](assets/timeline.png)

</details>

---

<a id="toc"></a>
## 📑 Table of Contents

| | Section | What's inside |
|---|---|---|
| 🗺️ | **[Taxonomy at a Glance](#taxonomy)** | The four memory classes and their subclasses |
| 📐 | **[Four Axes of Memory](#axes)** | Representation · Capacity · Persistence · Access |
| 🧠 | **[Internal Memory](#internal)** | [Recurrent State](#internal-recurrent) · [Structured State](#internal-structured) |
| 💾 | **[Explicit Memory](#explicit)** | [Verbatim](#explicit-verbatim) · [Slot](#explicit-slot) · [Learned](#explicit-learned) |
| 🔎 | **[Retrieval Memory](#retrieval)** | [Instance](#retrieval-instance) · [Latent](#retrieval-latent) · [Knowledge](#retrieval-knowledge) |
| 🤖 | **[Agentic Memory](#agentic)** | [Episodic & Working](#agentic-episodic) · [Semantic](#agentic-semantic) · [Procedural](#agentic-procedural) |
| 🧪 | **[Benchmarks & Resources](#benchmarks)** | Evaluation families, memory-specific benchmarks, libraries |
| 📚 | **[Related Surveys](#surveys)** | Positioning against prior surveys |
| 🤝 | **[Contributing](#contributing)** · **[Citation](#citation)** | How to add a paper |

---

<a id="taxonomy"></a>
## 🗺️ Taxonomy at a Glance

We organize the field into four architectural classes. The distinction is **where historical information is stored and how the model interacts with it**.

| | Class | Core question | Where memory lives | Capacity | Persistence |
|:---:|---|---|---|---|---|
| 🧠 | **[Internal](#internal)** | *Can the past be compressed into state?* | Weights & fixed-size hidden state | Architecturally bounded | Per-sequence |
| 💾 | **[Explicit](#explicit)** | *Can specific pieces of the past stay addressable?* | Individually addressable slots/entries inside the model | Architecturally bounded | Per-sequence / per-dataset |
| 🔎 | **[Retrieval](#retrieval)** | *Which records should be recalled for this query?* | External store searched at inference | Data-scaled (unbounded) | Per-dataset |
| 🤖 | **[Agentic](#agentic)** | *What should be written, revised, and forgotten?* | External store governed by a controller | Policy-bounded | Online (in principle) |

**Subclasses**

- 🧠 **Internal** → [Recurrent state](#internal-recurrent) (RNN/LSTM/GRU) · [Structured state](#internal-structured) (S4/Mamba)
- 💾 **Explicit** → [Verbatim](#explicit-verbatim) (attention context) · [Slot](#explicit-slot) (NTM/DNC-style banks) · [Learned](#explicit-learned) (prototypes, pattern banks)
- 🔎 **Retrieval** → [Instance](#retrieval-instance) (past windows/trajectories) · [Latent](#retrieval-latent) (embeddings, tokens) · [Knowledge](#retrieval-knowledge) (text, events, KGs)
- 🤖 **Agentic** → [Episodic & working](#agentic-episodic) · [Semantic](#agentic-semantic) · [Procedural](#agentic-procedural)

<sub>[⬆ back to top](#top)</sub>

---

<a id="axes"></a>
## 📐 Four Axes of Memory

Every method in this collection can be described along four axes, independent of its backbone.

| Axis | Question | Values |
|---|---|---|
| **Representation** | What form does retained information take? | Implicit fixed-dim state · explicit vector entries · retained raw observations |
| **Capacity** | How does memory scale with the data horizon? | **Architecturally bounded** (fixed limit) · **Data-scaled** (grows with data) · **Policy-bounded** (limited by eviction rules or budgets) |
| **Persistence** | How long does an entry survive? | **Per-sequence** (resets) · **Per-dataset** (built once, frozen at deployment) · **Online** (evolves during deployment) |
| **Access** | How is memory written and read? | Write: recurrent update, gated update, append, overwrite, controller-issued · Read: dense attention, similarity search, top-*k* nearest neighbour, learned controller |

> Capacity and persistence are **independent**: a store can be bounded yet persist through deployment, or data-scaled yet aggressively evict.

<sub>[⬆ back to top](#top)</sub>

---

<a id="internal"></a>
## 🧠 Internal Memory

> Past information is kept **inside the model**, compressed into a bounded hidden state.

<a id="internal-recurrent"></a>
### 🔄 Recurrent State

A hidden state is carried forward and updated at every step.

| Year | Method | Venue | What the memory holds |
|---|---|---|---|
| 1990 | [**RNN** — Finding Structure in Time](https://doi.org/10.1207/s15516709cog1402_1) | Cognitive Science | Establishes the evolving hidden state as a summary of prior observations. |
| 1997 | [**LSTM** — Long Short-Term Memory](https://doi.org/10.1162/neco.1997.9.8.1735) | Neural Computation | Gated cell state controls what is retained, discarded, and exposed per step. |
| 2014 | [**GRU** — RNN Encoder–Decoder for SMT](https://arxiv.org/abs/1406.1078) | EMNLP | Simplified gating that merges update and reset of the recurrent state. |
| 2015 | [**LSTM-AD** — LSTM Networks for Anomaly Detection](https://api.semanticscholar.org/CorpusID:43680425) | ESANN | Recurrent state as a compact model of *expected* behaviour; deviations flag anomalies. |
| 2016 | [**EncDec-AD** — LSTM Encoder–Decoder for Multi-Sensor AD](https://arxiv.org/abs/1607.00148) | arXiv | Encoder–decoder recurrent states model normal multi-sensor dynamics. |
| 2017 | [**DA-RNN** — Dual-Stage Attention-Based RNN](https://arxiv.org/abs/1704.02971) | IJCAI | Dual-stage attention lets recurrent states select informative variables and time steps. |
| 2017 | [**TreNet** — Hybrid Neural Networks for Trend](https://doi.org/10.24963/ijcai.2017/316) | IJCAI | CNN local features feed LSTM representations of longer-term trend. |
| 2018 | [**LSTNet** — Long- and Short-Term Temporal Patterns](https://arxiv.org/abs/1703.07015) | SIGIR | Conv-recurrent hybrid + skip-RNN for periodicity + autoregressive component. |
| 2018 | [**GRU-D** — RNNs for MTS with Missing Values](https://arxiv.org/abs/1606.01865) | Scientific Reports | Trainable exponential decay in the cell update encodes missingness intervals. |
| 2018 | [**BRITS** — Bidirectional Recurrent Imputation](https://arxiv.org/abs/1805.10572) | NeurIPS | Twin bidirectional recurrent states iteratively impute missing values. |
| 2018 | [**SAnD** — Attend and Diagnose](https://arxiv.org/abs/1711.03905) | AAAI | Self-attention layered over recurrent clinical representations. |
| 2019 | [**LSTM-FCN** — Multivariate LSTM-FCNs](https://arxiv.org/abs/1801.04503) | Neural Networks | Convolutional + recurrent pathways encode discriminative temporal patterns. |
| 2020 | [**DeepAR** — Probabilistic Forecasting with AR RNNs](https://arxiv.org/abs/1704.04110) | Int. J. Forecasting | Autoregressive recurrent state shared across many related series. |
| 2021 | [**CloudLSTM** — Spatiotemporal Point-Cloud Streams](https://arxiv.org/abs/1907.12410) | AAAI | Dynamic Point-cloud Convolution inside the cell encodes spatial *and* temporal structure. |
| 2024 | [**LSTM-DRL** — Cascaded LSTM for Automated Trading](https://arxiv.org/abs/2212.02721) | Expert Systems with Applications | Recurrent state as the memory of a sequential decision-making policy. |
| 2025 | [**P-sLSTM** — Unlocking the Power of LSTM](https://arxiv.org/abs/2408.10006) | AAAI | Shows recurrent memory remains competitive for modern long-term forecasting. |

<a id="internal-structured"></a>
### 🌀 Structured State

Hand-designed gates are replaced by parameterized linear state dynamics.

| Year | Method | Venue | What the memory holds |
|---|---|---|---|
| 2022 | [**S4** — Efficiently Modeling Long Sequences with Structured State Spaces](https://arxiv.org/abs/2111.00396) | ICLR | Structured state transitions give efficient long-range compression. |
| 2022 | [**FiLM** — Frequency-Improved Legendre Memory Model](https://arxiv.org/abs/2205.08897) | NeurIPS | Legendre projections + frequency-domain structure enlarge effective state capacity. |
| 2023 | [**Mamba** — Linear-Time Sequence Modeling with Selective State Spaces](https://arxiv.org/abs/2312.00752) | arXiv / COLM | Input-dependent transitions selectively retain or discard, in linear time. |
| 2024 | [**TimeMachine** — A Time Series is Worth 4 Mambas](https://arxiv.org/abs/2403.09898) | arXiv | Mamba-based components for long-term forecasting. |
| 2024 | [**MambaTS** — Improved Selective State Space Models](https://arxiv.org/abs/2405.16440) | arXiv | Adapts selective state-space modeling to long-term temporal dependence. |
| 2024 | [**Bi-Mamba+** — Bidirectional Mamba](https://arxiv.org/abs/2404.15772) | arXiv | Bidirectional processing to integrate features over longer ranges. |
| 2024 | [**SST** — Multi-Scale Hybrid Mamba–Transformer Experts](https://arxiv.org/abs/2404.14757) | arXiv | Combines compressive state with attention-based context across scales. |
| 2025 | [**MAAT** — Mamba Adaptive Anomaly Transformer](https://arxiv.org/abs/2502.07858) | Eng. Appl. of AI | Mamba + sparse attention for association discrepancy in anomaly detection. |
| 2025 | [**S-Mamba** — Is Mamba Effective for Time Series Forecasting?](https://arxiv.org/abs/2403.11144) | Neurocomputing | Empirical study: selective state compression is *not* universally optimal. |
| 2026 | [**MambaSL** — Single-Layer Mamba for Classification](https://arxiv.org/abs/2604.15174) | arXiv | Efficient single-layer selective state for discriminative tasks. |
| 2026 | [**ms-Mamba** — Multi-Scale Mamba](https://arxiv.org/abs/2504.07654) | Neurocomputing | Varying sampling rates capture multi-scale temporal context. |

> **Coverage & limits.** Better state dynamics make compression more efficient and adaptive, but they never make individual historical experiences *persistent and addressable*. A model may learn that an important event occurred, yet cannot retrieve it as a record or selectively revise it. That boundary motivates [explicit memory](#explicit).

<sub>[⬆ back to top](#top)</sub>

---

<a id="explicit"></a>
## 💾 Explicit Memory

> Information is kept in a store of **individually addressable entries**, read by content-based attention.

<a id="explicit-verbatim"></a>
### 📜 Verbatim Memory

Every observed timestep (or patch) gets its own entry. Nothing is merged or summarized; forgetting is truncation only. The limiting case is the Transformer attention context.

| Year | Method | Venue | What the memory holds |
|---|---|---|---|
| 2017 | [**Transformer** — Attention Is All You Need](https://arxiv.org/abs/1706.03762) | NeurIPS | The input window *is* the store; every position addressable until it scrolls out. |
| 2019 | [**LogTrans** — Breaking the Memory Bottleneck](https://arxiv.org/abs/1907.00235) | NeurIPS | Explicitly framed as breaking self-attention's memory bottleneck on long series. |
| 2021 | [**Informer** — Beyond Efficient Transformer](https://arxiv.org/abs/2012.07436) | AAAI | Sparse reads over an intact per-position store. |
| 2021 | [**Autoformer** — Decomposition Transformers with Auto-Correlation](https://arxiv.org/abs/2106.13008) | NeurIPS | Restructured read (auto-correlation) rather than a changed store. |
| 2021 | [**Anomaly Transformer** — Association Discrepancy](https://arxiv.org/abs/2110.02642) | ICLR | Attention over the window scored by prior-vs-series association discrepancy. |
| 2022 | [**FEDformer** — Frequency Enhanced Decomposed Transformer](https://arxiv.org/abs/2201.12740) | ICML | Frequency-domain read that thins cost, entries untouched. |
| 2023 | [**PatchTST** — A Time Series is Worth 64 Words](https://arxiv.org/abs/2211.14730) | ICLR | Coarsens the unit of storage from timestep to **patch** — now the default. |
| 2024 | [**TimesFM** — A Decoder-Only Foundation Model](https://arxiv.org/abs/2310.10688) | ICML | One key-value entry per patch in a decoder-only cache. |
| 2024 | [**Timer** — Generative Pre-trained Transformers as Large TS Models](https://arxiv.org/abs/2402.02368) | ICML | Patch-level verbatim cache at foundation-model scale. |
| 2024 | [**Chronos** — Learning the Language of Time Series](https://arxiv.org/abs/2403.07815) | TMLR | Quantizes values into a discrete vocabulary; tokens attended individually. |
| 2024 | [**Moirai** — Unified Training of Universal Forecasting Transformers](https://arxiv.org/abs/2402.02592) | ICML | Flattened patch sequences inside a masked encoder. |
| 2024 | [**MOMENT** — A Family of Open TS Foundation Models](https://arxiv.org/abs/2402.03885) | ICML | Masked-encoder patch store across tasks. |
| 2024 | [**iTransformer** — Inverted Transformers](https://arxiv.org/abs/2310.06625) | ICLR | **Boundary case:** verbatim *across variates*, consolidated *over time*. |
| 2024 | [**Time-LLM** — Reprogramming Large Language Models](https://arxiv.org/abs/2310.01728) | ICLR | Reprograms patch embeddings into a frozen LM's token space. |
| 2025 | [**ChatTS** — Aligning Time Series with LLMs](https://doi.org/10.14778/3742728.3742735) | VLDB | Interleaves TS tokens with text: one attention context as a joint store. |
| 2025 | [**ITFormer** — Bridging Time Series and Natural Language](https://arxiv.org/abs/2506.20093) | ICML | Multi-modal QA over a shared time-series/text context. |

> The store grows linearly with context length `L` and attention over it grows quadratically — which is why most of this literature works on making the **read** cheaper rather than changing what the store holds.

<a id="explicit-slot"></a>
### 🗄️ Slot Memory

A fixed set of locations holding *model states* rather than observations, with learned read/write addressing.

| Year | Method | Venue | What the memory holds |
|---|---|---|---|
| 2014 | [**NTM** — Neural Turing Machines](https://arxiv.org/abs/1410.5401) | arXiv | Controller + addressable matrix; the addressing itself is learned. |
| 2016 | [**DNC** — Hybrid Computing with Dynamic External Memory](https://doi.org/10.1038/nature20101) | Nature | Adds dynamic allocation and temporal link tracking to the slot matrix. |
| 2018 | [**VMED** — Variational Memory Encoder–Decoder](https://proceedings.neurips.cc/paper_files/paper/2018/file/e57c6b956a6521b28495f2886ca0977a-Paper.pdf) | NeurIPS | Couples the store with a latent variable so reads inject stochastic structure. |
| 2019 | [**MemAE** — Memorizing Normality to Detect Anomaly](https://arxiv.org/abs/1904.02639) | ICCV | Decoder restricted to a sparse mixture of memorized *normal* prototypes. |
| 2020 | [**MNAD** — Learning Memory-Guided Normality](https://arxiv.org/abs/2003.13228) | CVPR | Input-dependent but **ungated** write; stability from compactness/separateness losses. |
| 2022 | [**PM-MemNet** — Pattern Matching Memory Networks](https://openreview.net/forum?id=wwDg3bbYBIq) | ICLR | Clustered traffic patterns as memory keys; forecasting recast as pattern matching. |
| 2023 | [**MegaCRN** — Spatio-Temporal Meta-Graph Learning](https://doi.org/10.1609/aaai.v37i7.25976) | AAAI | Meta-Node Bank whose retrieved slots **generate the graph** itself. |
| 2024 | [**STanHop** — Sparse Tandem Hopfield Model](https://arxiv.org/abs/2312.17346) | ICLR | Modern Hopfield layers — the only reviewed method that **quantifies** retrieval capacity and error. |
| 2025 | [**Titans** — Learning to Memorize at Test Time](https://arxiv.org/abs/2501.00663) | arXiv | **Boundary case:** learns its *write rule* at test time, but the store is parametric fast-weights, not an addressable slot matrix. |

<a id="explicit-learned"></a>
### 🧬 Learned Memory

Compact learned representations — prototypes, centroids, shared pattern banks. The dominant explicit form in time series: keep a few entries that summarize recurring structure and explain a query as a mixture of them.

| Year | Method | Venue | Task | What the memory holds |
|---|---|---|---|---|
| 2018 | [**MTNet** — Memory-Network for Multivariate Forecasting](https://arxiv.org/abs/1809.02105) | arXiv | Forecasting | Early memory-network formulation for multivariate forecasting. |
| 2020 | [**TapNet** — Attentional Prototypical Network](https://api.semanticscholar.org/CorpusID:210703726) | AAAI | Classification | Class prototypes learned jointly with the embedding — the bank *is* the classifier. |
| 2020 | [**DPSN** — Interpretable Few-Shot Classification](https://arxiv.org/abs/2006.02031) | IJCNN | Classification | Discriminative subsequences as interpretable stored representatives. |
| 2021 | [**ShapeNet** — Shapelet-Neural Network](https://doi.org/10.1609/aaai.v35i9.17018) | AAAI | Classification | Shapelet store embedded in a neural classifier. |
| 2022 | [**MAGL** — Memory Augmented Graph Learning](https://doi.org/10.1145/3511808.3557638) | CIKM | Forecasting | Global historical features recorded to mine spatial correlations. |
| 2023 | [**MEMTO** — Memory-Guided Transformer](https://arxiv.org/abs/2312.02530) | NeurIPS | Anomaly det. | **Learned gate** decides how much each entry absorbs; *k*-means init stabilizes a two-phase update. |
| 2024 | [**Memory Shapelet Learning** — Early Classification of Streaming Series](https://doi.org/10.1109/TCYB.2023.3337550) | IEEE T-Cybernetics | Classification | Shapelet store maintained **online** during deployment. |
| 2025 | [**HAMN** — Memory Augmented Coherent Probabilistic Forecasts](https://doi.org/10.1016/j.neucom.2025.131075) | Neurocomputing | Forecasting | Store organized by aggregation level so sparse series draw on their aggregates. |
| 2025 | [**MOMEMTO** — Patch-Based Memory Gate](https://arxiv.org/abs/2509.18751) | arXiv | Anomaly det. | Inherits the MEMTO gate under a patch-based foundation model. |
| 2025 | [**MemMambaAD** — Memory-Augmented State Space Model](https://api.semanticscholar.org/CorpusID:279357027) | Eng. Appl. of AI | Anomaly det. | Gated bank paired with a state-space encoder. |
| 2025 | [**MMNet** — Missing-Aware and Memory-Enhanced Network](https://doi.org/10.24963/ijcai.2025/357) | IJCAI | Imputation | Reconstructs from *global* dataset similarity, not just local context. |
| 2025 | [**PRIME** — Imputation with Inter-Series Prototypes](https://doi.org/10.1007/s11390-025-4333-3) | J. Comput. Sci. & Tech. | Imputation | Prototype memory of inter-series structure for irregular clinical series. |
| 2026 | [**TS-Memory** — Plug-and-Play Memory for TSFMs](https://arxiv.org/abs/2602.11550) | KDD | Forecasting | Distills an offline *k*-NN teacher into a memory adapter — **explicitly argues against retrieval**. |
| 2026 | [**MEMTS** — Parameterized Memory for Retrieval-Free Adaptation](https://doi.org/10.48550/arXiv.2602.13783) | arXiv | Forecasting | Internalizes domain knowledge so no datastore is searched at inference. |

<sub>[⬆ back to top](#top)</sub>

---

<a id="retrieval"></a>
## 🔎 Retrieval Memory

> Information is kept in an **external store** and a query-dependent subset is recalled at inference.

> ⚠️ **The central challenge: similarity ≠ predictive relevance.** Under non-stationarity, a highly similar example from an obsolete regime can be *less* useful than a moderately similar one from the current regime — and the higher the similarity score, the more confidently the model will be wrong.

<details>
<summary><b>Foundational retrieval work outside time series</b> (click to expand)</summary>

| Year | Method | Venue |
|---|---|---|
| 2020 | [**kNN-LM** — Generalization through Memorization](https://openreview.net/forum?id=HklBjCEKvH) | ICLR |
| 2020 | [**RAG** — Retrieval-Augmented Generation for Knowledge-Intensive NLP](https://arxiv.org/abs/2005.11401) | NeurIPS |
| 2020 | [**REALM** — Retrieval-Augmented Language Model Pre-Training](https://arxiv.org/abs/2002.08909) | ICML |

</details>

<a id="retrieval-instance"></a>
### 📦 Instance Retrieval Memory

Retains **concrete historical cases** — windows, trajectories, context–future pairs, examples from related series. The dominant form of retrieval memory in forecasting.

| Year | Method | Venue | Task | Memory & retrieval design |
|---|---|---|---|---|
| 2022 | [**MQ-ReTCNN** — Multi-Horizon Forecasting with Retrieval](https://arxiv.org/abs/2207.10517) | KDD Workshop | Forecasting | Retrieves across *related entities* for multi-horizon forecasting. |
| 2022 | [**ReTime** — Retrieval Based Time Series Forecasting](https://arxiv.org/abs/2209.13525) | CIKM Workshop | Forecast. / Imput. | Earliest general **retrieve-then-synthesize** template; *relational retrieval* uses structural relations rather than sparse query values. |
| 2024 | [**RATSF** — Retrieval-Augmented TS Forecasting](https://arxiv.org/abs/2403.04180) | arXiv | Forecasting | Time-series knowledge base + retrieval-augmented **cross-attention**; targets strong non-stationarity. |
| 2024 | [**RATD** — Retrieval-Augmented Diffusion Models](https://arxiv.org/abs/2410.18712) | NeurIPS | Forecasting | Retrieved references **guide the denoising process** of a diffusion forecaster. |
| 2024 | [**RAF** — Retrieval Augmented TS Forecasting](https://arxiv.org/abs/2411.08249) | arXiv | Forecasting | Retrieval in the **zero-shot TSFM** setting; strategies for selecting related series. |
| 2025 | [**TimeRAG** — Boosting LLM Forecasting via RAG](https://doi.org/10.1109/ICASSP49660.2025.10889933) | ICASSP | Forecasting | Converts retrieved sequences into **context for an LLM** forecaster. |
| 2025 | [**RAFT** — Retrieval Augmented Time Series Forecasting](https://proceedings.mlr.press/v267/han25d.html) | ICML | Forecasting | Multi-period Pearson correlation over patches; augments the query with **realized futures**. |
| 2025 | [**TimeRAF** — Retrieval-Augmented Foundation Model](https://doi.org/10.1109/TKDE.2025.3579137) | IEEE TKDE | Forecasting | Learns the retriever **end-to-end**; channel prompting for integration. |
| 2025 | [**TS-RAG** — RAG-Based TSFMs are Stronger Zero-Shot Forecasters](https://doi.org/10.52202/085713-5448) | NeurIPS | Forecasting | **Adaptive Retrieval Mixer** weights retrieved contexts and their future horizons. |
| 2025 | [**LLMAD** — Accurate & Interpretable TS Anomaly Detection](https://doi.org/10.1145/3711896.3737239) | KDD | Anomaly det. | Retrieves historical **positive/negative** cases as in-context evidence. |
| 2025 | [**RATFM** — Retrieval-Augmented TS Foundation Model](https://arxiv.org/abs/2506.02081) | arXiv | Anomaly det. | In-domain **normal** examples for test-time adaptation. |
| 2026 | [**RAST** — Retrieval Augmented Spatio-Temporal Framework](https://ojs.aaai.org/index.php/AAAI/article/view/41264) | AAAI | Forecasting | Fine-grained spatiotemporal patterns; separate spatial and temporal query construction. |
| 2026 | [**SpecReTF** — Spectral Retrieval-Augmented Forecasting](https://arxiv.org/abs/2606.19412) | arXiv | Forecasting | **Frequency-aware** retrieval with temporal recency. |
| 2026 | [**CRAFT** — Channel-Wise Retrieval for Multivariate Forecasting](https://doi.org/10.1109/ICASSP55912.2026.11463178) | ICASSP | Forecasting | Extends spectral matching to **multivariate channel structure**. |

<a id="retrieval-latent"></a>
### 🧊 Latent Retrieval Memory

Retains **compact derived representations** — embeddings, latent states, learned tokens, priors — as first-class entries. Reserved for systems where the *encoded object itself* is the persistent, recalled information.

| Year | Method | Venue | Task | Why latent rather than raw |
|---|---|---|---|---|
| 2026 | [**ALER-TI** — Aligned Latent Embedding Retrieval for Imputation](https://arxiv.org/abs/2607.07640) | arXiv | Imputation | Query and candidate differ in **missingness pattern**, so observation-space similarity is ill-defined; post-hoc masking in latent space makes cached complete embeddings comparable with corrupted queries. |
| 2026 | [**ReDiTT** — Retrieval-Augmented Conditional Diffusion Transformers](https://arxiv.org/abs/2607.12391) | arXiv | Async. events | Raw asynchronous events mix continuous inter-event times, discrete types, variable lengths and padding; latent tokens in a reference bank feed a conditional diffusion transformer through cross-attention. |

> **Boundary rule.** If a method encodes entries only as a *search key* but returns the original historical case, that is **instance retrieval with latent search** — not latent retrieval memory.

<a id="retrieval-knowledge"></a>
### 📖 Knowledge Retrieval Memory

Stores information that is **not another realization of the target series** — text, semantic descriptions, exogenous events, metadata, structured knowledge. It provides context *about the process* rather than another trajectory to imitate.

| Year | Method | Venue | Task | Knowledge source |
|---|---|---|---|---|
| 2024 | [**EMERGE** — RAG for Multimodal EHR Predictive Modeling](https://doi.org/10.1145/3627673.3679582) | CIKM | Clinical | Links longitudinal observations and clinical text to **biomedical knowledge graphs**. |
| 2024 | [**REALM** — RAG-Driven Enhancement of Multimodal EHR Analysis](https://arxiv.org/abs/2402.07016) | arXiv | Clinical | Retrieves KG entities and relations alongside multimodal records. |
| 2025 | [**TRACE** — Grounding Time Series in Context](https://arxiv.org/abs/2506.09114) | NeurIPS | Retrieval / Cls. | Channel-level TS↔text alignment with hard-negative mining; supports **bidirectional** TS-to-text and text-to-TS retrieval. |
| 2026 | [**SERAF** — Semantics-Enhanced Retrieval-Augmented Forecasting](https://arxiv.org/abs/2606.14941) | ICML Workshop | Forecasting | **Derives** its own text descriptions, runs parallel numerical *and* semantic retrievals, then selectively combines the futures. |

> Main difficulty: **temporal and semantic alignment**. Retrieved knowledge must match the right entity and variable *and* remain valid at the relevant time — stale context misleads exactly as an outdated historical trajectory does.

<sub>[⬆ back to top](#top)</sub>

---

<a id="agentic"></a>
## 🤖 Agentic Memory

> An external store whose **write, read, and forget** policies are decided by a controller, so the store evolves across interactions.

**Functional types**

| Type | Target question | Stored content | Written | Read at | Decay |
|---|---|---|---|---|---|
| 🎬 **Episodic** | *What happened in similar cases before?* | Context, forecast, error triples | per instance | prediction, reflection | **fast** |
| 📚 **Semantic** | *What is generally true of this series?* | Regimes, calendar rules, exogenous facts | once evidence accrues | prediction, scoring | medium |
| 🛠️ **Procedural** | *How should I go about forecasting this?* | Tool trajectories, model-selection playbooks | once evidence accrues | planning, action | **slow** |

### 📋 Systems at a Glance

*Type:* **E** episodic · **S** semantic · **P** procedural · **W** working (within-episode). *Scope:* per-sequence (resets) · per-dataset (distilled offline, frozen at test) · online. *Forget:* an explicit revision, demotion, or validity-decay policy.

| System | Type | Memory content | Write policy | Scope | Forget | Task |
|---|:---:|---|---|---|:---:|---|
| [**MemCast**](https://arxiv.org/abs/2602.03164) | E, S, P | Patterns, wisdom, laws | Offline distillation + reflection | per-dataset | ✅ conf. decay | Forecasting |
| [**Cast-R1**](https://arxiv.org/abs/2602.13802) | W | Decision-relevant state | RL-learned, multi-turn | per-sequence | ❌ | Forecasting |
| [**CastFlow**](https://arxiv.org/abs/2604.27840) | P | Tool-use trajectories | Sampled successful paths | per-dataset | ❌ | Forecasting |
| [**Nexus**](https://arxiv.org/abs/2605.14389) | E, S | Error signatures, guidelines | Backtest calibration | per-dataset | ❌ | Forecasting |
| [**AlphaCast**](https://arxiv.org/abs/2511.08947) | E, S | Historical cases, domain knowledge | Context / case retrieval | per-sequence | ❌ | Forecasting |
| [**Argos**](https://arxiv.org/abs/2501.14170) | S | Anomaly **rules** | Multi-agent generate & repair | **online** | ✅ rule revision | Anomaly det. |
| [**AnomaMind**](https://arxiv.org/abs/2602.13807) | S, P | Anomaly patterns, domain knowledge | Offline pattern mining | per-dataset | ❌ | Anomaly det. |
| [**Agentic-RAG**](https://arxiv.org/abs/2408.14484) | P | Prompt pool of skills | Learned, hierarchical | per-dataset | ❌ | All four |

<a id="agentic-episodic"></a>
### 🎬 Episodic & Working Stores

**Persistent episodic** — records specific past events and their outcomes.

- [**MemCast**](https://arxiv.org/abs/2602.03164) — distills training data into a hierarchical store whose lowest tier summarizes prediction outcomes into *historical patterns*, with a **per-entry confidence score updated dynamically** as the entry proves useful (so the store evolves at inference while explicitly avoiding test-data leakage).
- [**Nexus**](https://arxiv.org/abs/2605.14389) — domain-level calibration loop scoring past forecasts against ground truth across historical splits; a guideline is written **only if it improves held-out accuracy beyond a threshold** — a genuinely selective write.
- [**AlphaCast**](https://arxiv.org/abs/2511.08947) — historical cases plus domain knowledge and context for iterative forecasting, but assembled *per interaction* rather than maintained as a persistent evolving store.

**Working memory** — state retained only for the duration of a single analysis. Excluded from the functional-type table: it cannot decay under regime change because it does not outlive the episode that created it.

- [**Cast-R1**](https://arxiv.org/abs/2602.13802) — *useful boundary case:* a learned policy decides what evidence to retain across reasoning steps, but the state stays confined to one forecasting episode. Agentic **state management** without persistent memory.
- [**ReasonTSC**](https://arxiv.org/abs/2506.00807) — accumulates reasoning state before fusing it into a classification decision.
- [**TS-Reasoner**](https://openreview.net/forum?id=yhy7Vigjcf) · [**TimeCopilot**](https://openreview.net/forum?id=A11xyQvSmT) · [**TimeSeriesScientist**](https://arxiv.org/abs/2510.01538) · [**ColaCare**](https://arxiv.org/abs/2410.02551) — retain intermediate findings and tool outputs within a single run.

<a id="agentic-semantic"></a>
### 📚 Semantic Stores

Distill reusable knowledge; they differ mainly in what that knowledge is asked to *do*.

- [**Argos**](https://arxiv.org/abs/2501.14170) — turns stored knowledge into **executable rules**. Each rule is a function classifying a window as normal or anomalous, so knowledge is validated *by running it on data*. Collaborating agents write rules, **repair** syntax and runtime errors, and score on validation before admission; a review agent derives **revisions** rather than discarding on regression. The only surveyed system that revises its store after deployment, and the repository stays inspectable for operators.
- [**AnomaMind**](https://arxiv.org/abs/2602.13807) — anomaly-type descriptions and visual prototypes as external knowledge, mined offline and consulted alongside numerical diagnostics; informs reasoning without serving as the final decision rule.
- [**MemCast**](https://arxiv.org/abs/2602.03164) — induces *general laws* from extracted temporal features and applies them as criteria for reflective iteration.

<a id="agentic-procedural"></a>
### 🛠️ Procedural Stores

Capture **how to act**.

- [**CastFlow**](https://arxiv.org/abs/2604.27840) — a *strategy memory* pairing each lookback window with its best-performing tool schedule; the agent selects diagnostics by similarity to past windows instead of scheduling zero-shot. Populated by expanding each training instance into parallel exploration paths and archiving only the best-scoring trajectory. Reports a **sweet spot in how many trajectories to recall** — too few under-guides the agent, too many injects redundant context that degrades reasoning.
- [**MemCast**](https://arxiv.org/abs/2602.03164) (middle tier) — *reasoning wisdom* distilled from inference trajectories, used to select among candidate reasoning paths.
- [**Agentic-RAG**](https://arxiv.org/abs/2408.14484) — reusable skills as a hierarchical **prompt pool** indexed by task, with a master agent routing to sub-agents. ⚠️ Built from **successful runs only** — it records what worked but cannot warn against reusing a strategy in a regime where it failed.

<sub>[⬆ back to top](#top)</sub>

---

<a id="benchmarks"></a>
## 🧪 Benchmarks, Evaluation & Resources

Benchmark families, ordered by how far out the memory spectrum they push. † = emerging non-archival or workshop benchmark, included where no mature archival equivalent exists.

| Family | Resources | What it stresses |
|---|---|---|
| **General** | [TFB](https://doi.org/10.14778/3665844.3665863) · [Monash Archive](https://arxiv.org/abs/2105.06643) · [UCR Archive](https://doi.org/10.1109/JAS.2019.1911747) · [TSB-AD](https://doi.org/10.52202/079017-3437) | Standard forecasting, classification, anomaly detection across heterogeneous datasets. |
| **Multivariate** | [BasicTS+](https://doi.org/10.1109/TKDE.2024.3484454) | Cross-variable dependencies — tests shared and cross-variable memory. |
| **Spatiotemporal** | [LargeST](https://arxiv.org/abs/2306.08259) | Long temporal coverage, many sensors, metadata — memory across many related entities. |
| **Hierarchical** | [M5](https://doi.org/10.1016/j.ijforecast.2021.11.013) | Sparse product–store series across multiple aggregation levels. |
| **Foundation model** | [ProbTS](https://doi.org/10.52202/079017-1523) · [Chronos](https://arxiv.org/abs/2403.07815) · [BOOM](https://arxiv.org/abs/2505.14766) | Broad-horizon, zero-shot, large-scale evaluation of universal forecasters. |
| **Multimodal** | [Time-MMD](https://doi.org/10.52202/079017-2476) · [CiK](https://proceedings.mlr.press/v267/williams25a.html) · [Time-IMM](https://arxiv.org/abs/2506.10412) · [TRACE](https://arxiv.org/abs/2506.09114) | Series paired with text, context, irregular modalities, cross-modal retrieval targets. |
| **Reasoning** | [TimeSeriesExamAgent](https://iclr.cc/virtual/2026/poster/10010760) · [EngineMT-QA](https://arxiv.org/abs/2506.20093) · [Time-MQA](https://doi.org/10.18653/v1/2025.acl-long.1437) · [ChatTS](https://doi.org/10.14778/3742728.3742735) | Pattern understanding, QA, explanation, multi-step temporal reasoning. |
| **Agentic** | [MAFS](https://doi.org/10.52202/085713-5550) · [TimeSeriesGym](https://openreview.net/forum?id=8M3qAX6e5M)† | Agent cooperation and end-to-end time-series ML workflows. Persistent-memory evaluation remains immature. |
| **Memory-specific** | [SynTSBench](https://arxiv.org/abs/2510.20273) · [TS-Haystack](https://openreview.net/forum?id=vGMayMuH83)† | Controlled temporal capability tests; long-context retrieval as context length grows. |

### 📏 What Memory-Specific Evaluation Should Report

Standard task accuracy conflates the store, the access mechanism, and the predictor. We recommend reporting four quantities **separately from final task error**:

1. **Retention** — does a known informative event remain recoverable as its temporal distance from the query grows?
2. **Retrieval quality** — does the relevant record appear among the retrieved items? *With random, no-retrieval, and where possible oracle controls.*
3. **Temporal validity** — does the model reject or down-weight memories from obsolete regimes?
4. **Memory management** — score write, update, and forget decisions over repeated episodes **under a fixed storage budget**.

> ⚠️ Current agentic evaluations compare *complete systems*, not an otherwise identical agent **with and without** persistent memory. The evidence supports the effectiveness of memory-enabled agentic systems, but not yet the **causal contribution** of their write, recall, update, and forget operations.

### 🛠️ Open-Source Libraries

| Library | Focus |
|---|---|
| [**GluonTS**](https://www.jmlr.org/papers/v21/19-820.html) | Probabilistic forecasting and anomaly detection; reference implementations and evaluation tools. |
| [**aeon**](https://www.jmlr.org/papers/v25/23-1444.html) | Unified forecasting, classification, regression, clustering, similarity search. |
| [**Merlion**](https://jmlr.org/papers/v24/22-0809.html) | Forecasting and anomaly-detection pipelines with deployment-oriented evaluation. |

<sub>[⬆ back to top](#top)</sub>

---

<a id="surveys"></a>
## 📚 Related Surveys

Coverage of the memory spectrum: ✅ substantial · 🟡 partial · ⬜ little/none. **#** ≈ number of surveyed works.

| Survey | Internal | [Explicit](#explicit) | [Retrieval](#retrieval) | [Agentic](#agentic) | Problem view |
|---|:---:|:---:|:---:|:---:|:---:|
| [Time-Series Forecasting with Deep Learning](https://arxiv.org/abs/2004.13408) | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| [Transformers in Time Series](https://arxiv.org/abs/2202.07125) | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| [Graph Neural Networks for Time Series](https://arxiv.org/abs/2307.03759) | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ |
| [Foundation Models for Time Series](https://arxiv.org/abs/2403.14735) | 🟡 | ⬜ | 🟡 | 🟡 | ⬜ |
| [Reasoning and Agentic Systems in Time Series with LLMs](https://arxiv.org/abs/2509.11575) | ⬜ | ⬜ | 🟡 | ✅ | 🟡 |
| **➡️ This survey** | 🟡 | ✅ | ✅ | ✅ | ✅ |

**Adjacent memory surveys** — [Memory in the Age of AI Agents](https://arxiv.org/abs/2512.13564) · [Cognitive Architectures for Language Agents](https://arxiv.org/abs/2309.02427) · [Agentic RAG: A Survey](https://arxiv.org/abs/2501.09136)

**Agent-memory mechanisms inherited from NLP** — [Reflexion](https://arxiv.org/abs/2303.11366) (verbal self-reflection) · [ExpeL](https://arxiv.org/abs/2308.10144) (insight distillation) · [Agent Workflow Memory](https://arxiv.org/abs/2409.07429) (workflow abstraction) · [Position: Beyond Model-Centric Prediction](https://arxiv.org/abs/2602.01776) (forecasting as an agentic process)

<sub>[⬆ back to top](#top)</sub>

---

<a id="contributing"></a>
## 🤝 Contributing

Found a paper that should be here? Contributions are especially welcome for papers introducing **new mechanisms for storing, retrieving, or managing temporal information** — especially retrieval for classification and imputation, explicit and retrieval memory for decision-making, and agentic memory beyond forecasting.

**How to add a paper**

1. ⭐ Star the repository.
2. 🔀 Open a pull request adding a row to the right subsection table, or 🐛 open an issue with the reference.
3. Please fill in every column so the entry stays useful:

| Column | What to put |
|---|---|
| **Year** | Publication year of the cited version |
| **Method** | `[**Name** — Title](link)` — link to the paper (DOI, arXiv, or proceedings) |
| **Venue** | Conference or journal, or `arXiv` for preprints |
| **What the memory holds** | One sentence on the **stored representation** and the **read/write semantics** — not a summary of the results |

**Placement guide** — classify by *what is retained and how it is accessed*, not by backbone:

- A bounded module learned jointly with the model → [Explicit](#explicit), even if its read looks like retrieval.
- An unbounded external store with predefined or appended contents and a query-dependent read → [Retrieval](#retrieval).
- A controller decides what is written, revised, promoted, or forgotten → [Agentic](#agentic).
- Stores an encoded object as a *search key* but returns the original case → **instance** retrieval, not [latent](#retrieval-latent).

<sub>[⬆ back to top](#top)</sub>

---

<a id="citation"></a>
## 📌 Citation

If you find this collection useful, please ⭐ the repository.

```bibtex
@misc{nguyen2026memorydeeptimeseriesmodels,
      title={Memory in Deep Time-Series Models}, 
      author={Minh Hoang Nguyen and Huu Hiep Nguyen and Manh Nguyen and Van Dai Do and Dung Nguyen and Hung Le},
      year={2026},
      eprint={2609.06006},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/2609.06006}, 
}
```

<sub>Paper links point to arXiv, the DOI, or the proceedings entry. Found a wrong or dead link? Please open an issue.</sub>

<sub>[⬆ back to top](#top)</sub>

## License

[MIT](LICENSE). The linked papers belong to their authors.
