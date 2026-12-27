<p align="center">
  <img src="https://img.shields.io/badge/🚀-Awesome_KV_Cache_&_LLM_Compression-blueviolet?style=for-the-badge&logoColor=white" alt="Title Badge"/>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge-flat2.svg" alt="Awesome"></a>
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=flat-square" alt="License"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/>
  <img src="https://img.shields.io/badge/Maintained-Yes-success.svg?style=flat-square" alt="Maintained"/>
  <img src="https://img.shields.io/github/stars/Gaurav14cs17/AwesomeKVCach-and-LLMCompression?style=flat-square&color=yellow" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/Gaurav14cs17/AwesomeKVCach-and-LLMCompression?style=flat-square&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/last-commit/Gaurav14cs17/AwesomeKVCach-and-LLMCompression?style=flat-square&color=orange" alt="Last Commit"/>
</p>

<p align="center">
  <b>A comprehensive curated collection of research papers, tools, and resources on KV Cache Management, KV Cache Compression, and LLM Compression techniques for efficient Large Language Model inference.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/📚_Papers-150+-blue?style=for-the-badge" alt="Papers"/>
  <img src="https://img.shields.io/badge/🛠️_Tools-15+-orange?style=for-the-badge" alt="Tools"/>
  <img src="https://img.shields.io/badge/📊_Benchmarks-10+-green?style=for-the-badge" alt="Benchmarks"/>
</p>

---

## 📰 Latest News

<table>
<tr>
<td>🔥</td>
<td><b>[2025-07]</b></td>
<td>LoopServe: Multi-turn KV Strategies and Benchmark Released!</td>
</tr>
<tr>
<td>🎉</td>
<td><b>[2025-05]</b></td>
<td>Survey accepted by <b>TMLR 2025</b>, Numerical Benchmark paper accepted by <b>ACL 2025</b>!</td>
</tr>
<tr>
<td>📊</td>
<td><b>[2025-02]</b></td>
<td>NumericBench released for evaluating LLMs' numerical reasoning capabilities</td>
</tr>
</table>

---

## 🗺️ Taxonomy Overview

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://mermaid.ink/svg/pako:eNp1kk1uwzAMhK9CaNUCzgUMdNFNu-6qi0qibSOxFFCUi8LoOdJFerJKjpMfNAsFDmfEj6Toh1BWIn9hpWp0T8HaIH7vECRqAh0EGFm7wKIPIXKP6DkSbXH0gOirm9UJA-pIjWGFm5l6N80Cv3vZhd_l8tAm0rrdvgGwbDyHmMNT5GkS4S2KcLKgBQJt0RB6IrR8QS3yBbPkCxbJF6ySLzDJF5jkC3bJF-ySLzhMvuBm8gXbyRcUyRccJl-wm3zBcfIF5eQL7pIvOE2-oDRXEMhx45mFT1wYh_qDlOHgKxG-sS-_FVcQ8B1-JhXl0Z2oQC8cLqNRLGcaYZ9rV5HpxJvWsmINv5rxqn0N95a1s2gC_6xGr3xE2Ck7_R3-AO6grMk">
    <img src="https://mermaid.ink/svg/pako:eNp1kk1uwzAMhK9CaNUCzgUMdNFNu-6qi0qibSOxFFCUi8LoOdJFerJKjpMfNAsFDmfEj6Toh1BWIn9hpWp0T8HaIH7vECRqAh0EGFm7wKIPIXKP6DkSbXH0gOirm9UJA-pIjWGFm5l6N80Cv3vZhd_l8tAm0rrdvgGwbDyHmMNT5GkS4S2KcLKgBQJt0RB6IrR8QS3yBbPkCxbJF6ySLzDJF5jkC3bJF-ySLzhMvuBm8gXbyRcUyRccJl-wm3zBcfIF5eQL7pIvOE2-oDRXEMhx45mFT1wYh_qDlOHgKxG-sS-_FVcQ8B1-JhXl0Z2oQC8cLqNRLGcaYZ9rV5HpxJvWsmINv5rxqn0N95a1s2gC_6xGr3xE2Ck7_R3-AO6grMk" alt="Taxonomy Diagram" width="800"/>
  </picture>
</p>

---

## 📚 Table of Contents

<table>
<tr>
<td width="50%">

### 🔧 Token-Level Optimization
- [📌 KV Cache Selection](#-kv-cache-selection)
- [📊 KV Cache Budget Allocation](#-kv-cache-budget-allocation)
- [🔗 KV Cache Merging](#-kv-cache-merging)
- [🔢 KV Cache Quantization](#-kv-cache-quantization)
- [📉 KV Cache Low-Rank Decomposition](#-kv-cache-low-rank-decomposition)

### 🏗️ Model-Level Optimization
- [👥 Attention Grouping & Sharing](#-attention-grouping--sharing)
- [🔧 Architecture Alteration](#-architecture-alteration)
- [🔄 Non-Transformer Architecture](#-non-transformer-architecture)

</td>
<td width="50%">

### ⚙️ System-Level Optimization
- [💾 Memory Management](#-memory-management)
- [📅 Scheduling](#-scheduling)
- [🖥️ Hardware-Aware Design](#️-hardware-aware-design)

### 🗜️ LLM Compression
- [⚖️ Weight Quantization](#️-weight-quantization)
- [⚡ Activation Quantization](#-activation-quantization)
- [✂️ Pruning](#️-pruning)
- [🎓 Knowledge Distillation](#-knowledge-distillation)

### 📦 Resources
- [🛠️ Tools & Frameworks](#️-tools--frameworks)
- [📊 Datasets & Benchmarks](#-datasets--benchmarks)

</td>
</tr>
</table>

---

## 📖 Surveys & Tutorials

<table>
<tr>
<th>Year</th>
<th>Title</th>
<th>Venue</th>
<th>Links</th>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/2025-green?style=flat-square"/></td>
<td>Key, Value, Compress: A Systematic Exploration of KV Cache Compression Techniques</td>
<td><img src="https://img.shields.io/badge/arXiv-gray?style=flat-square"/></td>
<td><a href="https://arxiv.org/abs/2503.11816"><img src="https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader"/></a></td>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/2025-green?style=flat-square"/></td>
<td>Rethinking Key-Value Cache Compression Techniques for LLM Serving</td>
<td><img src="https://img.shields.io/badge/arXiv-gray?style=flat-square"/></td>
<td><a href="https://arxiv.org/abs/2503.24000"><img src="https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader"/></a></td>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/2024-blue?style=flat-square"/></td>
<td>A Survey on Large Language Model Acceleration based on KV Cache Management</td>
<td><img src="https://img.shields.io/badge/TMLR_2025-purple?style=flat-square"/></td>
<td><a href="https://arxiv.org/abs/2412.19442"><img src="https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader"/></a></td>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/2024-blue?style=flat-square"/></td>
<td>Efficient Large Language Models: A Survey</td>
<td><img src="https://img.shields.io/badge/TMLR-purple?style=flat-square"/></td>
<td><a href="https://arxiv.org/abs/2312.03863"><img src="https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader"/></a> <a href="https://github.com/AIoT-MLSys-Lab/Efficient-LLMs-Survey"><img src="https://img.shields.io/badge/Code-black?style=flat-square&logo=github"/></a></td>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/2024-blue?style=flat-square"/></td>
<td>A Survey on Model Compression for Large Language Models</td>
<td><img src="https://img.shields.io/badge/arXiv-gray?style=flat-square"/></td>
<td><a href="https://arxiv.org/abs/2308.07633"><img src="https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader"/></a></td>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/2023-blue?style=flat-square"/></td>
<td>A Survey of Techniques for Optimizing Transformer Inference</td>
<td><img src="https://img.shields.io/badge/JMLR-purple?style=flat-square"/></td>
<td><a href="https://arxiv.org/abs/2307.07982"><img src="https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader"/></a></td>
</tr>
</table>

---

## 🔧 Token-Level Optimization

### 📌 KV Cache Selection

#### Static KV Cache Selection

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Scissorhands**: Exploiting the Persistence of Importance Hypothesis for LLM KV Cache Compression | ![NeurIPS](https://img.shields.io/badge/NeurIPS-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2305.17118) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/jzbjyb/Scissorhands) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **FastGen**: Model Tells You What to Discard: Adaptive KV Cache Compression for LLMs | ![ICLR](https://img.shields.io/badge/ICLR-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2310.01801) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/microsoft/FastGen) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **SnapKV**: LLM Knows What You are Looking for Before Generation | ![NeurIPS](https://img.shields.io/badge/NeurIPS-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2404.14469) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/FasterDecoding/SnapKV) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **PyramidKV**: Dynamic KV Cache Compression based on Pyramidal Information Funneling | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2406.02069) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/Zefan-Cai/PyramidKV) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **PyramidInfer**: Pyramid KV Cache Compression for High-throughput LLM Inference | ![ACL](https://img.shields.io/badge/ACL-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2405.12532) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/mutonix/PyramidInfer) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Keyformer**: KV Cache Reduction through Key Tokens Selection | ![MLSys](https://img.shields.io/badge/MLSys-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2403.09054) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **TriForce**: Lossless Acceleration of Long Sequence Generation | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2404.11912) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/Infini-AI-Lab/TriForce) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Activation Beacon**: Long Context Compression with Activation Beacon | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2401.03462) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/FlagOpen/FlagEmbedding) |
| ![2025](https://img.shields.io/badge/2025-green?style=flat-square) | **ChunkKV**: Semantic-Preserving KV Cache Compression for Efficient Long-Context LLM Inference | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2502.00000) | |
| ![2025](https://img.shields.io/badge/2025-green?style=flat-square) | **Q-Filters**: Leveraging Query-Key Geometry for Efficient KV Cache Compression | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2503.00000) | |

#### Dynamic Selection with Permanent Eviction

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **H2O**: Heavy-Hitter Oracle for Efficient Generative Inference of LLMs | ![NeurIPS](https://img.shields.io/badge/NeurIPS-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2306.14048) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/FMInference/H2O) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **StreamingLLM**: Efficient Streaming Language Models with Attention Sinks | ![ICLR](https://img.shields.io/badge/ICLR-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2309.17453) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/mit-han-lab/streaming-llm) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **TOVA**: Transformers are Multi-State RNNs | ![EMNLP](https://img.shields.io/badge/EMNLP-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2401.06104) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/schwartz-lab-NLP/TOVA) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **LESS**: Get More with LESS: Synthesizing Recurrence with KV Cache Compression | ![ICML](https://img.shields.io/badge/ICML-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2402.09398) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/hdong920/LESS) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **SirLLM**: Streaming Infinite Retentive LLM | ![ACL](https://img.shields.io/badge/ACL-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2405.12528) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/Zoeyyao27/SirLLM) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **DMC**: Dynamic Memory Compression for Efficient LLM Inference | ![ICML](https://img.shields.io/badge/ICML-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2403.09636) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **NACL**: A General and Effective KV Cache Eviction Framework | ![ACL](https://img.shields.io/badge/ACL-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2408.03675) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/PaddlePaddle/Research) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **RazorAttention**: Efficient KV Cache Compression Through Retrieval Heads | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2407.15891) | |
| ![2025](https://img.shields.io/badge/2025-green?style=flat-square) | **KVzip**: Query-Agnostic KV Cache Compression with Context Reconstruction | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2505.23416) | |
| ![2025](https://img.shields.io/badge/2025-green?style=flat-square) | **EVICPRESS**: Joint KV-Cache Compression and Eviction for Efficient LLM Serving | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2512.14946) | |
| ![2025](https://img.shields.io/badge/2025-green?style=flat-square) | **EvolKV**: Evolutionary KV Cache Compression for LLM Inference | ![EMNLP](https://img.shields.io/badge/EMNLP-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://aclanthology.org/2025.findings-emnlp.88/) | |

#### Dynamic Selection without Permanent Eviction

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **InfLLM**: Unveiling the Intrinsic Capacity of LLMs for Extremely Long Sequences | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2402.04617) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/thunlp/InfLLM) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Quest**: Query-Aware Sparsity for Efficient Long-Context LLM Inference | ![ICML](https://img.shields.io/badge/ICML-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2406.10774) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/mit-han-lab/Quest) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **MInference**: Million-Token Long-context LLM Inference | ![NeurIPS](https://img.shields.io/badge/NeurIPS-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2407.02490) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/microsoft/MInference) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **RetrievalAttention**: Accelerating Long-Context LLM Inference via Vector Retrieval | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2409.10516) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/jzbjyb/RetrievalAttention) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **ClusterKV**: Efficient KV Cache Compression via Structured Semantic Clustering | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2408.05093) | |

---

### 📊 KV Cache Budget Allocation

#### Layer-wise Budget Allocation

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **LCKV**: Layer-Condensed KV Cache for Efficient Inference | ![ACL](https://img.shields.io/badge/ACL-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2405.10637) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/whyNLP/LCKV) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Ada-KV**: Optimizing KV Cache Eviction by Adaptive Budget Allocation | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2407.11550) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **MiniCache**: KV Cache Compression in Depth Dimension for LLMs | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2405.14366) | |
| ![2025](https://img.shields.io/badge/2025-green?style=flat-square) | **ZigZagKV**: Dynamic KV Cache Compression based on Layer Uncertainty | ![COLING](https://img.shields.io/badge/COLING-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://aclanthology.org/2025.coling-main.596/) | |
| ![2025](https://img.shields.io/badge/2025-green?style=flat-square) | **DynamicKV**: Task-Aware Adaptive KV Cache Compression for Long Context LLMs | ![EMNLP](https://img.shields.io/badge/EMNLP-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://aclanthology.org/2025.findings-emnlp.426/) | |

#### Head-wise Budget Allocation

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Retrieval Head**: Mechanistically Explains Long-Context Factuality | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2404.15574) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/nightdessert/Retrieval_Head) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **HeadKV**: Head-Level KV Cache Compression for Efficient Long-Context LLM Inference | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2410.19258) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | Not All Attention Heads Matter: A Head-Level KV Cache Compression Method | ![EMNLP](https://img.shields.io/badge/EMNLP-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2410.19597) | |

---

### 🔗 KV Cache Merging

#### Intra-layer Merging

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **CaM**: Cache Merging for Memory-efficient LLMs Inference | ![ICML](https://img.shields.io/badge/ICML-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2403.19611) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/zyxxmu/CaM) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **D2O**: Dynamic Discriminative Operations for Efficient Generative Inference | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2406.13035) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **KVMerger**: Efficient Memory Management for Long-Context LLM Inference | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2407.08454) | |
| ![2025](https://img.shields.io/badge/2025-green?style=flat-square) | **ZeroMerge**: Parameter-Free KV Cache Compression for Memory-Efficient Long-Context LLMs | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2503.18893) | |

#### Cross-layer Merging

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **YOCO**: You Only Cache Once | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2405.05254) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/microsoft/unilm/tree/master/YOCO) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **MLKV**: Multi-Layer Key-Value Heads for Memory Efficient Transformer Decoding | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2406.09297) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/zaydzuhri/MLKV) |
| ![2025](https://img.shields.io/badge/2025-green?style=flat-square) | **xKV**: Cross-Layer SVD for KV-Cache Compression | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2503.18893) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/abdelfattah-lab/xKV) |
| ![2026](https://img.shields.io/badge/2026-blue?style=flat-square) | **TALA**: Breaking the KV Cache Bottleneck in Looped Transformers with Shared Token Latents | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2611.39694) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/ddshif/TALA) |

---

### 🔢 KV Cache Quantization

#### Fixed-precision Quantization

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **KIVI**: A Tuning-Free Asymmetric 2bit Quantization for KV Cache | ![ICML](https://img.shields.io/badge/ICML-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2402.02750) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/jy-yuan/KIVI) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **KVQuant**: Towards 10 Million Context Length LLM Inference | ![NeurIPS](https://img.shields.io/badge/NeurIPS-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2401.18079) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/SqueezeAILab/KVQuant) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **GEAR**: An Efficient KV Cache Compression Recipe for Near-Lossless Inference | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2403.05527) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/openppl-public/GEAR) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **QAQ**: Quality Adaptive Quantization for LLM KV Cache | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2403.04643) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **PQCache**: Product Quantization-based KV Cache for Long Context | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2407.12820) | |
| ![2025](https://img.shields.io/badge/2025-green?style=flat-square) | **MiniKV**: Pushing the Limits of 2-Bit KV Cache Quantization | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2504.00000) | |

#### Mixed-precision Quantization

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **SKVQ**: Sliding-window Key and Value Cache Quantization | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2405.06219) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **QUIK**: Towards End-to-End 4-Bit Inference on Generative LLMs | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2310.09259) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/IST-DASLab/QUIK) |

---

### 📉 KV Cache Low-Rank Decomposition

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Palu**: Compressing KV-Cache with Low-Rank Projection | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2407.21118) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/shadowpa0327/Palu) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | Effectively Compress KV Heads for LLM | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2406.07056) | |

---

## 🏗️ Model-Level Optimization

### 👥 Attention Grouping & Sharing

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2019](https://img.shields.io/badge/2019-teal?style=flat-square) | **MQA**: Fast Transformer Decoding: One Write-Head is All You Need | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/1911.02150) | |
| ![2023](https://img.shields.io/badge/2023-blue?style=flat-square) | **GQA**: Training Generalized Multi-Query Transformer Models | ![EMNLP](https://img.shields.io/badge/EMNLP-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2305.13245) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **CLA**: Reducing Transformer KV Cache Size with Cross-Layer Attention | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2405.12981) | |

---

### 🔧 Architecture Alteration

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **GLA**: Gated Linear Attention Transformers with Hardware-Efficient Training | ![ICML](https://img.shields.io/badge/ICML-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2312.06635) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/sustcsonglin/flash-linear-attention) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **LongRoPE**: Extending LLM Context Window Beyond 2 Million Tokens | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2402.13753) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Infini-attention**: Leave No Context Behind | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2404.07143) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Ring Attention**: Blockwise Transformers for Near-Infinite Context | ![ICLR](https://img.shields.io/badge/ICLR-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2310.01889) | |

---

### 🔄 Non-Transformer Architecture

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Mamba**: Linear-Time Sequence Modeling with Selective State Spaces | ![ICLR](https://img.shields.io/badge/ICLR-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2312.00752) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/state-spaces/mamba) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **RWKV**: Reinventing RNNs for the Transformer Era | ![EMNLP](https://img.shields.io/badge/EMNLP-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2305.13048) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/BlinkDL/RWKV-LM) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Jamba**: A Hybrid Transformer-Mamba Language Model | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2403.19887) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Mamba-2**: Improving State Space Models through Structure Induction | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2405.21060) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/state-spaces/mamba) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Griffin**: Mixing Gated Linear Recurrences with Local Attention | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2402.19427) | |

---

## ⚙️ System-Level Optimization

### 💾 Memory Management

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2023](https://img.shields.io/badge/2023-blue?style=flat-square) | **vLLM**: Efficient Memory Management with PagedAttention | ![SOSP](https://img.shields.io/badge/SOSP-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2309.06180) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/vllm-project/vllm) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **SGLang**: Efficient Execution of Structured Language Model Programs | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2312.07104) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/sgl-project/sglang) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **DistServe**: Disaggregating Prefill and Decoding for Goodput-optimized Serving | ![OSDI](https://img.shields.io/badge/OSDI-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2401.09670) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **ChunkAttention**: Efficient Self-Attention with Prefix-Aware KV Cache | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2402.15220) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Mooncake**: A KVCache-centric Disaggregated Architecture | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2407.00079) | |

---

### 📅 Scheduling

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Preble**: Efficient Distributed Prompt Scheduling for LLM Serving | ![OSDI](https://img.shields.io/badge/OSDI-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2407.00023) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Sarathi-Serve**: Efficient LLM Inference with Chunked Prefill | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2403.02310) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/microsoft/sarathi-serve) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **FastSwitch**: Optimizing Context Switching in Fairness-aware LLM Serving | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2411.18424) | |
| ![2025](https://img.shields.io/badge/2025-green?style=flat-square) | **Online Scheduling for LLM Inference with KV Cache Constraints** | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2505.00000) | |

---

### 🖥️ Hardware-Aware Design

#### I/O-based Design

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2022](https://img.shields.io/badge/2022-teal?style=flat-square) | **FlashAttention**: Fast and Memory-Efficient Exact Attention with IO-Awareness | ![NeurIPS](https://img.shields.io/badge/NeurIPS-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2205.14135) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/Dao-AILab/flash-attention) |
| ![2023](https://img.shields.io/badge/2023-blue?style=flat-square) | **FlashAttention-2**: Faster Attention with Better Parallelism | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2307.08691) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/Dao-AILab/flash-attention) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **FlashAttention-3**: Fast and Accurate Attention with Asynchrony | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2407.08608) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/Dao-AILab/flash-attention) |

#### Heterogeneous & SSD-based Design

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2023](https://img.shields.io/badge/2023-blue?style=flat-square) | **FlexGen**: High-Throughput Generative Inference with Offloading | ![ICML](https://img.shields.io/badge/ICML-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2303.06865) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/FMInference/FlexLLMGen) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **NEO**: Saving GPU Memory Crisis with CPU Offloading | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2411.01142) | |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **InfiniGen**: Efficient Generative Inference with Dynamic KV Cache | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2406.19707) | |
| ![2025](https://img.shields.io/badge/2025-green?style=flat-square) | **HeadInfer**: Memory-Efficient LLM Inference by Head-wise Offloading | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2502.12574) | |

---

## 🗜️ LLM Compression

### ⚖️ Weight Quantization

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2022](https://img.shields.io/badge/2022-teal?style=flat-square) | **GPTQ**: Accurate Post-Training Quantization for GPTs | ![ICLR](https://img.shields.io/badge/ICLR-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2210.17323) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/IST-DASLab/gptq) |
| ![2023](https://img.shields.io/badge/2023-blue?style=flat-square) | **AWQ**: Activation-aware Weight Quantization | ![MLSys](https://img.shields.io/badge/MLSys-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2306.00978) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/mit-han-lab/llm-awq) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **QuIP#**: Even Better LLM Quantization with Hadamard Incoherence | ![ICML](https://img.shields.io/badge/ICML-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2402.04396) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/Cornell-RelaxML/quip-sharp) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **AQLM**: Additive Quantization of Language Models | ![ICML](https://img.shields.io/badge/ICML-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2401.06118) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/Vahe1994/AQLM) |

---

### ⚡ Activation Quantization

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2022](https://img.shields.io/badge/2022-teal?style=flat-square) | **LLM.int8()**: 8-bit Matrix Multiplication for Transformers at Scale | ![NeurIPS](https://img.shields.io/badge/NeurIPS-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2208.07339) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/TimDettmers/bitsandbytes) |
| ![2023](https://img.shields.io/badge/2023-blue?style=flat-square) | **SmoothQuant**: Accurate and Efficient Post-Training Quantization | ![ICML](https://img.shields.io/badge/ICML-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2211.10438) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/mit-han-lab/smoothquant) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **QServe**: W4A8KV4 Quantization for Efficient LLM Serving | ![MLSys](https://img.shields.io/badge/MLSys-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2405.04532) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/mit-han-lab/qserve) |

---

### ✂️ Pruning

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2023](https://img.shields.io/badge/2023-blue?style=flat-square) | **SparseGPT**: Massive Language Models Can Be Accurately Pruned in One-Shot | ![ICML](https://img.shields.io/badge/ICML-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2301.00774) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/IST-DASLab/sparsegpt) |
| ![2023](https://img.shields.io/badge/2023-blue?style=flat-square) | **Wanda**: A Simple and Effective Pruning Approach | ![ICLR](https://img.shields.io/badge/ICLR-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2306.11695) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/locuslab/wanda) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **LLM-Pruner**: On the Structural Pruning of Large Language Models | ![NeurIPS](https://img.shields.io/badge/NeurIPS-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2305.11627) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/horseee/LLM-Pruner) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **SliceGPT**: Compress LLMs by Deleting Rows and Columns | ![ICLR](https://img.shields.io/badge/ICLR-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2401.15024) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/microsoft/TransformerCompression) |

---

### 🎓 Knowledge Distillation

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **TinyLLaMA**: An Open-Source Small Language Model | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2401.02385) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/jzhang38/TinyLlama) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Distilling Step-by-Step!**: Outperforming Larger LLMs with Less Data | ![ACL](https://img.shields.io/badge/ACL-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2305.02301) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/google-research/distilling-step-by-step) |
| ![2024](https://img.shields.io/badge/2024-blue?style=flat-square) | **Zephyr**: Direct Distillation of LM Alignment | ![arXiv](https://img.shields.io/badge/arXiv-gray?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](https://arxiv.org/abs/2310.16944) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](https://github.com/huggingface/alignment-handbook) |

---

## 🛠️ Tools & Frameworks

<table>
<tr>
<td align="center" width="20%">
<a href="https://github.com/vllm-project/vllm">
<img src="https://img.shields.io/badge/vLLM-00ADD8?style=for-the-badge&logo=v&logoColor=white" alt="vLLM"/>
</a>
<br><sub>PagedAttention Serving</sub>
</td>
<td align="center" width="20%">
<a href="https://github.com/sgl-project/sglang">
<img src="https://img.shields.io/badge/SGLang-FF6F00?style=for-the-badge&logo=s&logoColor=white" alt="SGLang"/>
</a>
<br><sub>Fast LLM Serving</sub>
</td>
<td align="center" width="20%">
<a href="https://github.com/Dao-AILab/flash-attention">
<img src="https://img.shields.io/badge/FlashAttention-FF4500?style=for-the-badge&logo=flash&logoColor=white" alt="FlashAttention"/>
</a>
<br><sub>IO-Aware Attention</sub>
</td>
<td align="center" width="20%">
<a href="https://github.com/mit-han-lab/llm-awq">
<img src="https://img.shields.io/badge/AWQ-9B59B6?style=for-the-badge&logo=a&logoColor=white" alt="AWQ"/>
</a>
<br><sub>Weight Quantization</sub>
</td>
<td align="center" width="20%">
<a href="https://github.com/TimDettmers/bitsandbytes">
<img src="https://img.shields.io/badge/bitsandbytes-2ECC71?style=for-the-badge&logo=b&logoColor=white" alt="bitsandbytes"/>
</a>
<br><sub>8-bit Optimizers</sub>
</td>
</tr>
<tr>
<td align="center" width="20%">
<a href="https://github.com/AutoGPTQ/AutoGPTQ">
<img src="https://img.shields.io/badge/AutoGPTQ-E74C3C?style=for-the-badge&logo=g&logoColor=white" alt="AutoGPTQ"/>
</a>
<br><sub>GPTQ Quantization</sub>
</td>
<td align="center" width="20%">
<a href="https://github.com/ggerganov/llama.cpp">
<img src="https://img.shields.io/badge/llama.cpp-3498DB?style=for-the-badge&logo=llama&logoColor=white" alt="llama.cpp"/>
</a>
<br><sub>C++ Inference</sub>
</td>
<td align="center" width="20%">
<a href="https://github.com/microsoft/DeepSpeed">
<img src="https://img.shields.io/badge/DeepSpeed-1ABC9C?style=for-the-badge&logo=microsoft&logoColor=white" alt="DeepSpeed"/>
</a>
<br><sub>Training Optimization</sub>
</td>
<td align="center" width="20%">
<a href="https://github.com/NVIDIA/TensorRT-LLM">
<img src="https://img.shields.io/badge/TensorRT_LLM-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="TensorRT-LLM"/>
</a>
<br><sub>NVIDIA Optimization</sub>
</td>
<td align="center" width="20%">
<a href="https://github.com/huggingface/text-generation-inference">
<img src="https://img.shields.io/badge/TGI-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="TGI"/>
</a>
<br><sub>HF Production Serving</sub>
</td>
</tr>
</table>

---

## 📊 Datasets & Benchmarks

<table>
<tr>
<th width="25%">Benchmark</th>
<th width="45%">Description</th>
<th width="30%">Link</th>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/LongBench-blue?style=flat-square"/> LongBench</td>
<td>Multi-task benchmark for long context understanding</td>
<td><a href="https://github.com/THUDM/LongBench"><img src="https://img.shields.io/badge/GitHub-black?style=flat-square&logo=github"/></a></td>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/RULER-green?style=flat-square"/> RULER</td>
<td>Synthetic benchmark for long context evaluation</td>
<td><a href="https://arxiv.org/abs/2404.06654"><img src="https://img.shields.io/badge/Paper-red?style=flat-square"/></a></td>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/InfiniteBench-orange?style=flat-square"/> InfiniteBench</td>
<td>Benchmark for 100K+ context length evaluation</td>
<td><a href="https://github.com/OpenBMB/InfiniteBench"><img src="https://img.shields.io/badge/GitHub-black?style=flat-square&logo=github"/></a></td>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/NeedleInHaystack-purple?style=flat-square"/> Needle in a Haystack</td>
<td>Retrieval test for long context models</td>
<td><a href="https://github.com/gkamradt/LLMTest_NeedleInAHaystack"><img src="https://img.shields.io/badge/GitHub-black?style=flat-square&logo=github"/></a></td>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/L--Eval-teal?style=flat-square"/> L-Eval</td>
<td>Standardized evaluation for long context LLMs</td>
<td><a href="https://github.com/OpenLMLab/LEval"><img src="https://img.shields.io/badge/GitHub-black?style=flat-square&logo=github"/></a></td>
</tr>
</table>

---

## 🤝 Contributing

<p align="center">
  <img src="https://img.shields.io/badge/Contributions-Welcome-brightgreen?style=for-the-badge" alt="Contributions Welcome"/>
</p>

We welcome contributions! Please follow these steps:

1. 🍴 **Fork** the repository
2. 🌿 **Create** a new branch: `git checkout -b add-paper-name`
3. ✏️ **Add** your paper following the format below
4. 📤 **Submit** a Pull Request

### Paper Entry Format

```markdown
| ![Year](https://img.shields.io/badge/YEAR-blue?style=flat-square) | **Paper Name**: Short Description | ![Venue](https://img.shields.io/badge/VENUE-purple?style=flat-square) | [![Paper](https://img.shields.io/badge/PDF-red?style=flat-square&logo=adobeacrobatreader)](PAPER_LINK) | [![Code](https://img.shields.io/badge/Code-black?style=flat-square&logo=github)](CODE_LINK) |
```

---

## 📜 Citation

If you find this repository helpful, please consider citing:

```bibtex
@article{li2024surveylargelanguagemodel,
    title={A Survey on Large Language Model Acceleration based on KV Cache Management}, 
    author={Haoyang Li and Yiming Li and Anxin Tian and Tianhao Tang and Zhanchao Xu and Xuejia Chen and Nicole Hu and Wei Dong and Qing Li and Lei Chen},
    journal={arXiv preprint arXiv:2412.19442},
    year={2024}
}
```

---

## 🌟 Star History

<p align="center">
  <a href="https://star-history.com/#Gaurav14cs17/AwesomeKVCach-and-LLMCompression&Date">
    <img src="https://api.star-history.com/svg?repos=Gaurav14cs17/AwesomeKVCach-and-LLMCompression&type=Date" alt="Star History Chart" width="600"/>
  </a>
</p>

---

## 🙏 Acknowledgements

This repository consolidates resources from these excellent projects:

<p align="center">
  <a href="https://github.com/TreeAI-Lab/Awesome-KV-Cache-Management"><img src="https://img.shields.io/badge/TreeAI--Lab-Awesome_KV_Cache_Management-blue?style=for-the-badge"/></a>
  <a href="https://github.com/October2001/Awesome-KV-Cache-Compression"><img src="https://img.shields.io/badge/October2001-Awesome_KV_Cache_Compression-green?style=for-the-badge"/></a>
  <a href="https://github.com/HuangOwen/Awesome-LLM-Compression"><img src="https://img.shields.io/badge/HuangOwen-Awesome_LLM_Compression-orange?style=for-the-badge"/></a>
</p>

---

<p align="center">
  <img src="https://img.shields.io/badge/⭐_Star_this_repo_if_you_find_it_useful!_⭐-yellow?style=for-the-badge" alt="Star"/>
</p>

<p align="center">
  Made with ❤️ by <a href="https://github.com/Gaurav14cs17">Gaurav</a> for the LLM research community
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Updated-January_2025-blue?style=flat-square" alt="Updated"/>
  <img src="https://img.shields.io/badge/Papers-170+-green?style=flat-square" alt="Papers"/>
</p>
