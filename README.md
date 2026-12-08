<div align="center">
  <h1>Model & Paper</h1>
  <p><strong>Trending open-source machine learning models and research papers, updated daily.</strong></p>

<!-- COUNTERS:START -->
<p align="center">
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md"><img src="https://img.shields.io/badge/Papers-67%20Indexed-2563eb?style=flat-square" alt="Papers Count"></a>
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md"><img src="https://img.shields.io/badge/Models-68%20Indexed-16a34a?style=flat-square" alt="Models Count"></a>
  <a href="https://axiomrepo.substack.com/"><img src="https://img.shields.io/badge/Newsletter-Axiom%20Repo-ff6719?style=flat-square&logo=substack" alt="Axiom Repo Newsletter"></a>
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-gray?style=flat-square" alt="License"></a>
</p>
<!-- COUNTERS:END -->

  <p>
    <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md">Browse Models</a> ·
    <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md">Browse Papers</a> ·
    <a href="https://axiomrepo.substack.com/">Newsletter</a> ·
    <a href="https://github.com/BELYAGOUBIABDELILAH">GitHub Profile</a> ·
    <a href="mailto:belyagoubiabdillah@gmail.com">Contact</a>
  </p>
</div>

<hr>

<p>
  <strong>Model & Paper</strong> is an open-source index tracking trending machine learning models and research papers from Hugging Face. Each entry is stored as an individual Markdown brief, with repository indexes updated daily.
</p>

### Axiom Repo Newsletter

Weekly coverage of open-source AI models and machine learning research papers.

[Subscribe to Axiom Repo](https://axiomrepo.substack.com/)

---

## Latest Research Papers

<!-- PAPERS:START -->
* **[MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale](./papers/2026-12-07-minimax-sparse-attention-2-hardware-efficient-long-context-m.md)** ([Source](https://huggingface.co/papers/2612.07395))  
  Sparse attention bounds the number of tokens each query attends to, yet reducing theoretical FLOPs does not automatically translate into end-to-end speedups. On modern GPUs, realized efficiency is governed by matrix-units arithmetic intensity, special-function hardware throughput, and the orchestration of computation, communication, and memory access. We present MiniMax Sparse Attention 2 (MSA2), which is co-designed with these hardware constraints.

* **[CodeV: Taming Video Generation via Agentic Coding](./papers/2026-12-07-codev-taming-video-generation-via-agentic-coding.md)** ([Source](https://huggingface.co/papers/2612.07890))  
  Recent advances in video generation are shifting the paradigm from coarse-grained synthesis toward fine-grained directorial control. However, existing models still struggle to satisfy complex, compositional constraints, particularly in achieving fine-grained intent alignment, accurate and expressive motion dynamics, and persistent scene--state consistency across shots and viewpoints. To address these challenges, we propose CodeV, a framework that couples code-driven spatiotemporal proxy generation with diffusion...

* **[LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration](./papers/2026-12-06-liteca-memory-efficient-feature-caching-for-diffusion-accele.md)** ([Source](https://huggingface.co/papers/2612.06318))  
  Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. Recently, forecasting-based methods have shown that module features evolve predictably across timesteps, enabling temporal extrapolation for feature forecasting. However, storing module-level features and their historical states introduces substantial cache memory overhead.

* **[ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation](./papers/2026-12-06-controlearth-controllable-ultra-high-resolution-image-genera.md)** ([Source](https://huggingface.co/papers/2612.06315))  
  Training models to interpret Earth observation (EO) imagery requires diverse images paired with reliable annotations, motivating controllable synthesis as a scalable source of supervision. Useful synthetic EO scenes require radiometric realism, accurate semantic layouts, and long-range spatial context, yet pixel-aligned control at 4096times4096 poses substantial spatial-conditioning and attention-memory bottlenecks. We introduce ControlEarth, a framework for direct 4K EO image generation guided by semantic layou...

* **[Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing](./papers/2026-12-05-divide-and-accelerate-exploiting-source-target-asymmetry-for.md)** ([Source](https://huggingface.co/papers/2612.06310))  
  Modern video editing models are typically built upon pretrained video generation models, inheriting their substantial computational demands while introducing additional overhead to process the source video. This creates a paradoxical compute regime: editing requires additional computation to process the source video, even though source tokens encode content that is given and need not be synthesized from scratch. In this work, we uncover a consistent computational asymmetry between the source and target tokens, f...
<!-- PAPERS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md">View all <!-- PAPERS_COUNT -->67<!-- /PAPERS_COUNT --> research papers in archive →</a></p>

---

## Latest Open-Source Models

<!-- MODELS:START -->
* **[CohereLabs/cohere-transcribe-2.0](./models/2026-12-08-cohere-transcribe-2-0.md)** ([Source](https://huggingface.co/CohereLabs/cohere-transcribe-2.0))  
  cohere-transcribe-2.0 is a speech recognition model from CohereLabs. Cohere Transcribe 2 is an open-weight 2B-parameter speech recognition (ASR) model for 14 languages, and the successor to cohere-transcribe-03-2026. It adds word-level timestamps, detects the spoken language, and can produce either verbatim (as spoken) or clean transcripts. It is also a forced aligner.

* **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](./models/2026-12-07-qwen4-35b-a3b-gsq-rco-gguf.md)** ([Source](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF))  
  Qwen4-35B-A3B-GSQ-RCO-GGUF is a text generation model from ISTA-DASLab. Qwen4-35B-A3B is a sparse mixture-of-experts model with 35B parameters, 3B of them active per token, plus a 20B-parameter n-gram embedding. Its 40 layers combine two kinds of attention: 30 use Gated DeltaNet linear attention and 10 use Qwen Sparse Attention, in a repeating pattern of three linear-attention layers followed by one sparse-attention layer. Every layer has 256 routed experts, of which 8 are active per token, plus one shared expert, and the context window is 1M tokens.

* **[openbmb/MiniCPM5-15B-A2.5B](./models/2026-12-07-minicpm5-15b-a2-5b.md)** ([Source](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B))  
  MiniCPM5-15B-A2.5B is a text generation model from openbmb. MiniCPM5-15B-A2.5B is a sparse Mixture-of-Experts (MoE) model in the MiniCPM5 series, designed for on-device agents.

* **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](./models/2026-12-06-qwen4-35b-a3b-uncensored-gguf.md)** ([Source](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF))  
  Qwen4-35B-A3B-Uncensored-GGUF is a multimodal image and text understanding model from AtomicChat. Based on Qwen/Qwen4-35B-A3B, a multimodal mixture-of-experts model. The GGUFs include the edit. The standalone adapter is available for the original BF16 model.

* **[google/medgemma-2-26B-A4B-it](./models/2026-12-06-medgemma-2-26b-a4b-it.md)** ([Source](https://huggingface.co/google/medgemma-2-26B-A4B-it))  
  medgemma-2-26B-A4B-it is a multimodal image and text understanding model from google. Access to model google/medgemma-2-26B-A4B-it is restricted. You must have access to it and be authenticated to access it. Please log in.
<!-- MODELS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md">View all <!-- MODELS_COUNT -->68<!-- /MODELS_COUNT --> open-source models in archive →</a></p>

---

## Archive Directories

- **[Research Papers Archive](https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md)** — Complete chronological directory of all indexed machine learning research papers.
- **[Open-Source Models Archive](https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md)** — Complete chronological directory of all indexed open-weight models.

---

<div align="center">
  <p>
    Curated and maintained by <a href="https://github.com/BELYAGOUBIABDELILAH"><strong>Belyagoubi Mohammed Abdelilah</strong></a><br>
    <a href="https://axiomrepo.substack.com/">Newsletter</a> · <a href="https://github.com/BELYAGOUBIABDELILAH">GitHub Profile</a> · <a href="mailto:belyagoubiabdillah@gmail.com">Contact</a>
  </p>
</div>
