<div align="center">
  <h1>Model & Paper</h1>
  <p><strong>Trending open-source machine learning models and research papers, updated daily.</strong></p>

<!-- COUNTERS:START -->
<p align="center">
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md"><img src="https://img.shields.io/badge/Papers-65%20Indexed-2563eb?style=flat-square" alt="Papers Count"></a>
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md"><img src="https://img.shields.io/badge/Models-66%20Indexed-16a34a?style=flat-square" alt="Models Count"></a>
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
* **[LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration](./papers/2026-12-06-liteca-memory-efficient-feature-caching-for-diffusion-accele.md)** ([Source](https://huggingface.co/papers/2612.06318))  
  Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. Recently, forecasting-based methods have shown that module features evolve predictably across timesteps, enabling temporal extrapolation for feature forecasting. However, storing module-level features and their historical states introduces substantial cache memory overhead.

* **[ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation](./papers/2026-12-06-controlearth-controllable-ultra-high-resolution-image-genera.md)** ([Source](https://huggingface.co/papers/2612.06315))  
  Training models to interpret Earth observation (EO) imagery requires diverse images paired with reliable annotations, motivating controllable synthesis as a scalable source of supervision. Useful synthetic EO scenes require radiometric realism, accurate semantic layouts, and long-range spatial context, yet pixel-aligned control at 4096times4096 poses substantial spatial-conditioning and attention-memory bottlenecks. We introduce ControlEarth, a framework for direct 4K EO image generation guided by semantic layou...

* **[Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing](./papers/2026-12-05-divide-and-accelerate-exploiting-source-target-asymmetry-for.md)** ([Source](https://huggingface.co/papers/2612.06310))  
  Modern video editing models are typically built upon pretrained video generation models, inheriting their substantial computational demands while introducing additional overhead to process the source video. This creates a paradoxical compute regime: editing requires additional computation to process the source video, even though source tokens encode content that is given and need not be synthesized from scratch. In this work, we uncover a consistent computational asymmetry between the source and target tokens, f...

* **[ABot-World-0.5: Reliable Physical Intelligence via Scaling](./papers/2026-12-05-abot-world-0-5-reliable-physical-intelligence-via-scaling.md)** ([Source](https://huggingface.co/papers/2612.05986))  
  The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC) in which every action alters scene state and shapes what follows. We present ABot-World-0.5, pairing Iris-5B for action-conditioned video with Halo-30B for native audiovisual generation, to establish how physical intelligence scales with interaction data and model capacity. Scaling from 150K to 1.2M samples more than doubles physical re...

* **[Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents](./papers/2026-12-04-signals-not-verdicts-stateful-runtime-protection-for-tool-us.md)** ([Source](https://huggingface.co/papers/2612.06137))  
  Tool-using agents run multi-step workflows under varying risk tolerances, yet existing monitors couple context handling with verdict generation: growing or truncated transcripts drop early constraints and raise false alarms, while slow autoregressive decoding hardcodes one blocking policy. We present PrismGuard, a runtime protection framework built around structured risk signals rather than monolithic verdicts. A State Tracker incrementally summarizes confirmed history into two isolated, verdict-free fields: Tas...
<!-- PAPERS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md">View all <!-- PAPERS_COUNT -->65<!-- /PAPERS_COUNT --> research papers in archive →</a></p>

---

## Latest Open-Source Models

<!-- MODELS:START -->
* **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](./models/2026-12-07-qwen4-35b-a3b-gsq-rco-gguf.md)** ([Source](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF))  
  Qwen4-35B-A3B-GSQ-RCO-GGUF is a text generation model from ISTA-DASLab. Qwen4-35B-A3B is a sparse mixture-of-experts model with 35B parameters, 3B of them active per token, plus a 20B-parameter n-gram embedding. Its 40 layers combine two kinds of attention: 30 use Gated DeltaNet linear attention and 10 use Qwen Sparse Attention, in a repeating pattern of three linear-attention layers followed by one sparse-attention layer. Every layer has 256 routed experts, of which 8 are active per token, plus one shared expert, and the context window is 1M tokens.

* **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](./models/2026-12-06-qwen4-35b-a3b-uncensored-gguf.md)** ([Source](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF))  
  Qwen4-35B-A3B-Uncensored-GGUF is a multimodal image and text understanding model from AtomicChat. Based on Qwen/Qwen4-35B-A3B, a multimodal mixture-of-experts model. The GGUFs include the edit. The standalone adapter is available for the original BF16 model.

* **[google/medgemma-2-26B-A4B-it](./models/2026-12-06-medgemma-2-26b-a4b-it.md)** ([Source](https://huggingface.co/google/medgemma-2-26B-A4B-it))  
  medgemma-2-26B-A4B-it is a multimodal image and text understanding model from google. Access to model google/medgemma-2-26B-A4B-it is restricted. You must have access to it and be authenticated to access it. Please log in.

* **[Qwen/Qwen4-35B-A3B-FP8](./models/2026-12-05-qwen4-35b-a3b-fp8.md)** ([Source](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8))  
  Qwen4-35B-A3B-FP8 is a multimodal image and text understanding model from Qwen. Since the release of Qwen3.8-Flash-Next, the community has embraced the Qwen4 architecture with remarkable creativity. Built for efficient inference, the Qwen4 architecture has already found its way into a wide range of new use cases through community-driven work, especially in local, self-hosted deployment.

* **[poseljacob/Inkling-2-Mini-tweet-v5](./models/2026-12-05-inkling-2-mini-tweet-v5.md)** ([Source](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5))  
  Inkling-2-Mini-tweet-v5 is a machine learning tasks model from poseljacob. It handles machine learning tasks. See the model card for full details on architecture, usage, and benchmarks.
<!-- MODELS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md">View all <!-- MODELS_COUNT -->66<!-- /MODELS_COUNT --> open-source models in archive →</a></p>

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
