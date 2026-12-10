<div align="center">
  <h1>Model & Paper</h1>
  <p><strong>Trending open-source machine learning models and research papers, updated daily.</strong></p>

<!-- COUNTERS:START -->
<p align="center">
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md"><img src="https://img.shields.io/badge/Papers-71%20Indexed-2563eb?style=flat-square" alt="Papers Count"></a>
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md"><img src="https://img.shields.io/badge/Models-71%20Indexed-16a34a?style=flat-square" alt="Models Count"></a>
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
* **[WeMM-Embedding-Omni: Pushing the Embedding Frontier Across Modalities, Tasks, and Scales](./papers/2026-12-10-wemm-embedding-omni-pushing-the-embedding-frontier-across-mo.md)** ([Source](https://huggingface.co/papers/2612.15097))  
  In this report, we present WeMM-Embedding-Omni, a family of universal omnimodal embedding models that advances the WeMM-Embedding series across modalities, tasks, and scales. The family spans model sizes from 0.9B to 35B-A3B with flexible output dimensions and supports text, images, visual documents, standalone audio, and native audio--visual videos alongside arbitrarily interleaved inputs. All variants are trained through a three-stage pipeline combining large-scale omnimodal alignment and curated multi-teacher...

* **[RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research](./papers/2026-12-09-rsi-exam-1-0-benchmarking-recursive-self-improvement-through.md)** ([Source](https://huggingface.co/papers/2612.12838))  
  Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observes while producing a method that fails on unseen inputs. Existing evaluations largely assess whether an agent can complete a task from a specification, leaving open whether it can improve a method that already works such that the gain ho...

* **[Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds](./papers/2026-12-08-seoul-drive-model-turning-real-world-streets-into-programmab.md)** ([Source](https://huggingface.co/papers/2612.11222))  
  For world models of real cities, grounding has so far covered only appearance, by conditioning video generation on street-view images. Yet signal changes, traffic flows, and the reactions of drivers to one another never appear in a static street-view image, so these models capture how a city looks but not how its traffic moves. We present Seoul Drive Model, a programmable driving world model that grounds both the streets and the traffic of Seoul by coupling a city-scale traffic simulation with video generation.

* **[LoopMax: Aggressive Speculative Decoding for Looped Transformers](./papers/2026-12-08-loopmax-aggressive-speculative-decoding-for-looped-transform.md)** ([Source](https://huggingface.co/papers/2612.11533))  
  Looped Transformers achieve strong performance with compact parameter sizes by repeatedly applying a shared stack of Transformer blocks across recurrent depths. However, this recurrence incurs higher decoding latency than standard Transformer models of comparable parameter size. Speculative decoding can mitigate this bottleneck by using a fast draft model whose outputs are verified in parallel by the target LLM, but mismatches between draft predictions and the full-depth target can shorten the accepted prefix an...

* **[MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale](./papers/2026-12-07-minimax-sparse-attention-2-hardware-efficient-long-context-m.md)** ([Source](https://huggingface.co/papers/2612.07395))  
  Sparse attention bounds the number of tokens each query attends to, yet reducing theoretical FLOPs does not automatically translate into end-to-end speedups. On modern GPUs, realized efficiency is governed by matrix-units arithmetic intensity, special-function hardware throughput, and the orchestration of computation, communication, and memory access. We present MiniMax Sparse Attention 2 (MSA2), which is co-designed with these hardware constraints.
<!-- PAPERS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md">View all <!-- PAPERS_COUNT -->71<!-- /PAPERS_COUNT --> research papers in archive →</a></p>

---

## Latest Open-Source Models

<!-- MODELS:START -->
* **[strata-engine/Qwen4-35B-A3B-Strata](./models/2026-12-10-qwen4-35b-a3b-strata.md)** ([Source](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata))  
  Qwen4-35B-A3B-Strata is a text generation model from strata-engine. Qwen4-35B-A3B is a free, open AI model from the Qwen team at Alibaba. It has 35 billion parameters, but for each word it writes it only uses a small part of itself, about 3 billion. Strata builds on that.

* **[GensPI/Vidu-S3](./models/2026-12-09-vidu-s3.md)** ([Source](https://huggingface.co/GensPI/Vidu-S3))  
  Vidu-S3 is a image-to-video generation model from GensPI. Vidu S3 offers two real-time video models. Both also support offline inference.

* **[google/medgemma-2-E4B-it](./models/2026-12-08-medgemma-2-e4b-it.md)** ([Source](https://huggingface.co/google/medgemma-2-E4B-it))  
  medgemma-2-E4B-it is a any-to-any multimodal tasks model from google. Access to model google/medgemma-2-E4B-it is restricted. You must have access to it and be authenticated to access it. Please log in.

* **[CohereLabs/cohere-transcribe-2.0](./models/2026-12-08-cohere-transcribe-2-0.md)** ([Source](https://huggingface.co/CohereLabs/cohere-transcribe-2.0))  
  cohere-transcribe-2.0 is a speech recognition model from CohereLabs. Cohere Transcribe 2 is an open-weight 2B-parameter speech recognition (ASR) model for 14 languages, and the successor to cohere-transcribe-03-2026. It adds word-level timestamps, detects the spoken language, and can produce either verbatim (as spoken) or clean transcripts. It is also a forced aligner.

* **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](./models/2026-12-07-qwen4-35b-a3b-gsq-rco-gguf.md)** ([Source](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF))  
  Qwen4-35B-A3B-GSQ-RCO-GGUF is a text generation model from ISTA-DASLab. Qwen4-35B-A3B is a sparse mixture-of-experts model with 35B parameters, 3B of them active per token, plus a 20B-parameter n-gram embedding. Its 40 layers combine two kinds of attention: 30 use Gated DeltaNet linear attention and 10 use Qwen Sparse Attention, in a repeating pattern of three linear-attention layers followed by one sparse-attention layer. Every layer has 256 routed experts, of which 8 are active per token, plus one shared expert, and the context window is 1M tokens.
<!-- MODELS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md">View all <!-- MODELS_COUNT -->71<!-- /MODELS_COUNT --> open-source models in archive →</a></p>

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
