<div align="center">
  <h1>Model & Paper</h1>
  <p><strong>Trending open-source machine learning models and research papers, updated daily.</strong></p>

<!-- COUNTERS:START -->
<p align="center">
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md"><img src="https://img.shields.io/badge/Papers-57%20Indexed-2563eb?style=flat-square" alt="Papers Count"></a>
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md"><img src="https://img.shields.io/badge/Models-58%20Indexed-16a34a?style=flat-square" alt="Models Count"></a>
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
* **[Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](./papers/2026-12-02-video-models-as-generative-renderers-foundations-interfaces.md)** ([Source](https://huggingface.co/papers/2612.02428))  
  Computer graphics separates building a scene from rendering it into pixels, whereas early text-to-video models folded both tasks into one generator. Recent systems are separating them again: what a video contains and how it unfolds are increasingly specified upstream -- through detailed prompts, reference images and clips, or spatial proxies from artists, programs, game engines, and simulators -- leaving the video model to preserve what is specified and fill in the remaining visual detail. We call video models u...

* **[Freehand: The Bitter Lesson Comes to Agent Harnesses](./papers/2026-12-02-freehand-the-bitter-lesson-comes-to-agent-harnesses.md)** ([Source](https://huggingface.co/papers/2612.02442))  
  The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool suites and timeouts fix how to act, and threshold compaction decides what to remember -- and every such decision is fixed before the model has seen the task.

* **[Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation](./papers/2026-12-01-semantic-forcing-unfolding-semantic-evolution-for-streaming.md)** ([Source](https://huggingface.co/papers/2611.41909))  
  Streaming interactive video generation enables users to dynamically guide evolving video narratives through successive text instructions. However, existing causal video diffusion models often struggle with implausible cross-event transitions and repetitive within-event behaviors, lacking explicit semantic reasoning and long-horizon planning. We introduce Semantic Forcing, a streaming framework that integrates high-level semantic evolution modeling into causal video synthesis.

* **[GuaVAE: Guidance-Aligned End-to-End VAE Training for Latent Diffusion](./papers/2026-12-01-guavae-guidance-aligned-end-to-end-vae-training-for-latent-d.md)** ([Source](https://huggingface.co/papers/2611.41506))  
  Recent studies have demonstrated that pretrained visual encoders such as DINO can help to improve latent spaces for diffusion modeling. However, these approaches depend on an external representation model. We investigate whether diffusion transformers (DiTs) themselves can provide supervision for learning better latent spaces through VAE tuning.

* **[LightDecision-1: An Open-Vocabulary Probabilistic Multimodal Decision Model](./papers/2026-11-30-lightdecision-1-an-open-vocabulary-probabilistic-multimodal.md)** ([Source](https://huggingface.co/papers/2611.37375))  
  A visual agent acts on what it sees, and needs to observe at each step to make fast and scene-grounded decisions. However, existing System-1 decision models risk disrupting visual-semantic representations through reused vocabulary tokens, struggle to capture option interactions without order sensitivity, and scale poorly to large option sets. Thus, we introduce LightDecision-1, a family of 4B and 27B open-vocabulary multimodal System-1 decision models that produce a probability distribution over a variable set o...
<!-- PAPERS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md">View all <!-- PAPERS_COUNT -->57<!-- /PAPERS_COUNT --> research papers in archive →</a></p>

---

## Latest Open-Source Models

<!-- MODELS:START -->
* **[google/cellgemma-e4b](./models/2026-12-03-cellgemma-e4b.md)** ([Source](https://huggingface.co/google/cellgemma-e4b))  
  cellgemma-e4b is a text generation model from google. CellGemma is a lightweight, open model built by Google DeepMind on the Gemma 4 E4B architecture, fine-tuned for predicting cellular responses to perturbations. CellGemma is designed to process baseline gene expression together with perturbational information.

* **[Amazon-FMR/Ergo](./models/2026-12-02-ergo.md)** ([Source](https://huggingface.co/Amazon-FMR/Ergo))  
  Ergo is a text generation model from Amazon-FMR. Ergo is built to work as a coding agent, and an agent that can run commands can also delete files or expose credentials. We evaluated Ergo before release in three areas: harmful content, agentic behavior, and privacy. In each area we tested both sides: that Ergo declines what it should, and that it still helps with legitimate requests.

* **[baidu/Unlimited-SVG](./models/2026-12-01-unlimited-svg.md)** ([Source](https://huggingface.co/baidu/Unlimited-SVG))  
  Unlimited-SVG is a multimodal image and text understanding model from baidu. On the decoding side, its mixture-of-experts (MoE) architecture activates only ~0.5B parameters per token. Minimal visual prefix meets sparse active compute: Unlimited SVG sustains real-time generation well past 10,000 tokens, making long-horizon, complex SVG conversion practical on a compact, locally deployable model rather than relying on heavy frontier APIs like GPT-6.2 Astra and Claude Fable 5.2.

* **[ibm-granite/granite-docling-v2-2b](./models/2026-12-01-granite-docling-v2-2b.md)** ([Source](https://huggingface.co/ibm-granite/granite-docling-v2-2b))  
  granite-docling-v2-2b is a multimodal image and text understanding model from ibm-granite. DocLang is an XML vocabulary for documents. Each element opens with its type, then its bounding box as four

* **[inclusionAI/Ming-Image-0.2-Design](./models/2026-11-30-ming-image-0-2-design.md)** ([Source](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design))  
  Ming-Image-0.2-Design is a text-to-image generation model from inclusionAI. create e-commerce hero images, UI design drafts, and spatial renderings. The
<!-- MODELS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md">View all <!-- MODELS_COUNT -->58<!-- /MODELS_COUNT --> open-source models in archive →</a></p>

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
