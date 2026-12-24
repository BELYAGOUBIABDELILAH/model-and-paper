<div align="center">
  <h1>Model & Paper</h1>
  <p><strong>Trending open-source machine learning models and research papers, updated daily.</strong></p>

<!-- COUNTERS:START -->
<p align="center">
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md"><img src="https://img.shields.io/badge/Papers-99%20Indexed-2563eb?style=flat-square" alt="Papers Count"></a>
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md"><img src="https://img.shields.io/badge/Models-100%20Indexed-16a34a?style=flat-square" alt="Models Count"></a>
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
* **[Did Your LLM Really Forget? Measuring Factual Recall During LLM Post-Training](./papers/2026-12-24-did-your-llm-really-forget-measuring-factual-recall-during-l.md)** ([Source](https://huggingface.co/papers/2612.38888))  
  Post-training shapes LLM behavior, e.g., by aligning models with user preferences and scaling test-time compute through long reasoning trajectories. While post-training rarely teaches models new facts about the world, it might induce forgetting of factual knowledge acquired during pretraining. Previous studies of this phenomenon either rely on aggregate measures that mask individual facts or compare only two checkpoints.

* **[Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence](./papers/2026-12-24-agent-venus-advancing-the-capability-safety-frontier-in-effi.md)** ([Source](https://huggingface.co/papers/2612.39625))  
  As LLM-based agents take on long-horizon tasks in real-world environments, advancing the capability-safety frontier at compact model scales remains challenging. Stronger competence does not ensure safe execution, while safety alignment often incurs a safety tax of over-refusal and capability regressions. We introduce Agent-Venus, a family of intrinsically safe Mixture-of-Experts agents (Agent-Venus-125BA6B and Agent-Venus-35BA3B) spanning diverse agentic domains alongside corresponding execution and content safety.

* **[WorkX: A Privacy-first and Cost-efficient AI Assistant](./papers/2026-12-23-workx-a-privacy-first-and-cost-efficient-ai-assistant.md)** ([Source](https://huggingface.co/papers/2612.36899))  
  As desktop agents become increasingly integrated into everyday workflows, their reliance on cloud inference raises concerns about data privacy and inference costs. Recent advances have enabled on-device models to handle a wide range of desktop tasks. However, complex, long-horizon tasks often require the complementary capabilities of local and cloud models.

* **[Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](./papers/2026-12-23-nested-moe-learning-a-model-family-across-memory-budgets-fro.md)** ([Source](https://huggingface.co/papers/2612.37744))  
  Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained projections, one-shot pruners break reasoning closure, and conventional joint distillation can disrupt correct predictions at smaller budgets. We present Nested-MoE, a lightweight two-stage framework that adapts one pretrained MoE into a strictl...

* **[Self-Managing Agent Teams Achieve Collective Intelligence](./papers/2026-12-22-self-managing-agent-teams-achieve-collective-intelligence.md)** ([Source](https://huggingface.co/papers/2612.34628))  
  Teams of language model agents promise Collective Intelligence: achieving together what independent agents cannot at the same cost. For a team, intelligence lies as much in organizing the work as in doing it. Yet most multi-agent systems hand the work to the whole team but leave the organizing to a single mind: a designer who fixes roles, team size, or information flow in advance, or an orchestrator who decides for everyone.
<!-- PAPERS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md">View all <!-- PAPERS_COUNT -->99<!-- /PAPERS_COUNT --> research papers in archive →</a></p>

---

## Latest Open-Source Models

<!-- MODELS:START -->
* **[jesdga/Mistral-5-Nano-Basalt](./models/2026-12-24-mistral-5-nano-basalt.md)** ([Source](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt))  
  Mistral-5-Nano-Basalt is a machine learning tasks model from jesdga. The routed experts are the release's own MXFP4 bits, packed unchanged; everything else is rounded at most once, from BF16.

* **[zai-org/GLM-5.4](./models/2026-12-24-glm-5-4.md)** ([Source](https://huggingface.co/zai-org/GLM-5.4))  
  GLM-5.4 is a text generation model from zai-org. Check out the GLM-5.4 blog and GLM-5 Technical report .

* **[GeneralReasoning/Relic-Y2K-20B-Chat](./models/2026-12-23-relic-y2k-20b-chat.md)** ([Source](https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat))  
  Relic-Y2K-20B-Chat is a text generation model from GeneralReasoning. Relic-Y2K-20B-Chat is a 20B language model with a knowledge cutoff of 31 December 1999. It was pre-trained only on text written before 1 January 2000, so the 21st century is a future it has never seen. That makes history verifiable again: a forecast or a scientific estimate made by Relic can be checked against what actually happened, without waiting decades for the answer.

* **[meta-models/Muse-Glimmer-1.5-30B-GGUF](./models/2026-12-23-muse-glimmer-1-5-30b-gguf.md)** ([Source](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF))  
  Muse-Glimmer-1.5-30B-GGUF is a multimodal image and text understanding model from meta-models. Muse Glimmer 1.5 is a 30-billion-parameter causal language model with a dedicated perception encoder, designed for agentic workflows and coding, with an emphasis on efficient local deployment. Built on the Muse Glimmer 1.0 architecture, it delivers stronger agentic and coding capabilities, more efficient reasoning, longer context handling, and faster local inference, without increasing model size.

* **[unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](./models/2026-12-22-nemochonk-nano-95b-a7b-preview-gguf.md)** ([Source](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF))  
  NemoChonk-Nano-95B-A7B-Preview-GGUF is a machine learning tasks model from unsloth. Mistral 5 Nano Preview, part of the NemoChonk family, matches the frontier performance of other open-source frontier models in a mixture-of-experts package with 95.2B total parameters and 6.7B active parameters, small enough to serve on a single GPU.
<!-- MODELS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md">View all <!-- MODELS_COUNT -->100<!-- /MODELS_COUNT --> open-source models in archive →</a></p>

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
