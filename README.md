<div align="center">
  <h1>Model & Paper</h1>
  <p><strong>Trending open-source machine learning models and research papers, updated daily.</strong></p>

<!-- COUNTERS:START -->
<p align="center">
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md"><img src="https://img.shields.io/badge/Papers-75%20Indexed-2563eb?style=flat-square" alt="Papers Count"></a>
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md"><img src="https://img.shields.io/badge/Models-76%20Indexed-16a34a?style=flat-square" alt="Models Count"></a>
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
* **[PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](./papers/2026-12-12-pyrua-coder-1-0-towards-a-real-time-open-world-robot-use-age.md)** ([Source](https://huggingface.co/papers/2612.17172))  
  Robot-use agents must reconcile two seemingly competing objectives: real-time execution and open-world generalization. We observe that the need for explicit reasoning is intrinsically tied to text-based action representation. Things become different when it comes to code-based action representation.

* **[Understanding and Harnessing Latent Knowledge in Large Foundation Models](./papers/2026-12-11-understanding-and-harnessing-latent-knowledge-in-large-found.md)** ([Source](https://huggingface.co/papers/2612.17246))  
  Large foundation models (LFMs) acquire knowledge that they do not always express or use reliably. For example, rephrasing a question can disrupt factual recall, while a model can answer a visual question correctly without using the image. To study this gap, we define latent knowledge as learned information and regularities whose expression or use is limited under specified task and access conditions.

* **[3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](./papers/2026-12-11-3d-coding-foundations-representations-methods-benchmarks-and.md)** ([Source](https://huggingface.co/papers/2612.17181))  
  Modern 3D generative models produce realistic meshes, radiance fields, and Gaussian splats, but these outputs lack explicit structure for editing, simulation, and manufacturing. 3D coding instead represents spatial and dynamic content as executable programs that host software turns into geometry, appearance, and behavior. The field is growing quickly yet remains scattered across communities, with no shared formulation or evaluation standard.

* **[WeMM-Embedding-Omni: Pushing the Embedding Frontier Across Modalities, Tasks, and Scales](./papers/2026-12-10-wemm-embedding-omni-pushing-the-embedding-frontier-across-mo.md)** ([Source](https://huggingface.co/papers/2612.15097))  
  In this report, we present WeMM-Embedding-Omni, a family of universal omnimodal embedding models that advances the WeMM-Embedding series across modalities, tasks, and scales. The family spans model sizes from 0.9B to 35B-A3B with flexible output dimensions and supports text, images, visual documents, standalone audio, and native audio--visual videos alongside arbitrarily interleaved inputs. All variants are trained through a three-stage pipeline combining large-scale omnimodal alignment and curated multi-teacher...

* **[CROSSBOW: Efficient Cross-gated 4D Representation Refinement Built On Frozen Weights for High-Resolution Reconstruction](./papers/2026-12-10-crossbow-efficient-cross-gated-4d-representation-refinement.md)** ([Source](https://huggingface.co/papers/2612.15486))  
  Recovering fine geometric detail such as thin structures and sharp object boundaries from videos remains a key challenge for feed-forward 3D and 4D reconstruction models. Reconstruction quality is ultimately bounded by representation quality: No decoder can recover fine details that were never captured by the encoder, regardless of query density. We introduce CROSSBOW, an efficient, lightweight adapter that refines the representation of a frozen, pretrained reconstruction model and thereby enabling fine-grained...
<!-- PAPERS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md">View all <!-- PAPERS_COUNT -->75<!-- /PAPERS_COUNT --> research papers in archive →</a></p>

---

## Latest Open-Source Models

<!-- MODELS:START -->
* **[SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](./models/2026-12-12-qwen4-35b-a3b-abliterated-ud-gguf.md)** ([Source](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF))  
  Qwen4-35B-A3B-abliterated-UD-GGUF is a multimodal image and text understanding model from SC117. Independent factor check: Gabt123/qwen4-abliterated-delta-probe rebuilds the rank-2 delta elementwise from these factors and from our released UD-Q4KXL tensors with gguf.GGUFReader , and reports cos = 0.99352 ( blk.11.attnoutput ) and 0.99394 ( blk.9.ssmout ) against the published adapter, matching our own read; the residual is the Q80 rounding on the released side. The probe reads single tensors, so it needs no download of the full shard.

* **[ACE-Music/ACE-Music-V1-Flash](./models/2026-12-12-ace-music-v1-flash.md)** ([Source](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash))  
  ACE-Music-V1-Flash is a text to audio model from ACE-Music. ACE Music v1 Flash is the edition of ACE Music v1 trained specifically for local inference; ACE Music v1 is ranked first on AA. Flash combines fast inference with the highest scores for song quality and prompt adherence among the open-weight models we compared on WSB and ASB. It is built on Qwen3.5 2B modified into a looped transformer, and it streams whole songs on your own machine faster than they play.

* **[Nanbeige/Nanbeige4.3-3B](./models/2026-12-11-nanbeige4-3-3b.md)** ([Source](https://huggingface.co/Nanbeige/Nanbeige4.3-3B))  
  Nanbeige4.3-3B is a text generation model from Nanbeige. Nanbeige4.3-3B is a compact agentic model built on Nanbeige4.2-3B, featuring a Looped Transformer architecture with only 3B non-embedding parameters. Spanning coding, tool use, professional office work, deep research, and reasoning, it outperforms all ≤4B baselines and leads larger 9B, 15B models overall, while generalizing reliably across diverse agent harnesses and supporting a fast Non-Thinking mode for responsive local workflows.

* **[ideogram-ai/Ideogram-4.6-dev-Comfy](./models/2026-12-11-ideogram-4-6-dev-comfy.md)** ([Source](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy))  
  Ideogram-4.6-dev-Comfy is a image to image model from ideogram-ai. Access to model ideogram-ai/Ideogram-4.6-dev-Comfy is restricted. You must have access to it and be authenticated to access it. Please log in.

* **[strata-engine/Qwen4-35B-A3B-Strata](./models/2026-12-10-qwen4-35b-a3b-strata.md)** ([Source](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata))  
  Qwen4-35B-A3B-Strata is a text generation model from strata-engine. Qwen4-35B-A3B is a free, open AI model from the Qwen team at Alibaba. It has 35 billion parameters, but for each word it writes it only uses a small part of itself, about 3 billion. Strata builds on that.
<!-- MODELS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md">View all <!-- MODELS_COUNT -->76<!-- /MODELS_COUNT --> open-source models in archive →</a></p>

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
