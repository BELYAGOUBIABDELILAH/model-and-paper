<div align="center">
  <h1>Model & Paper</h1>
  <p><strong>Trending open-source machine learning models and research papers, updated daily.</strong></p>

<!-- COUNTERS:START -->
<p align="center">
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md"><img src="https://img.shields.io/badge/Papers-82%20Indexed-2563eb?style=flat-square" alt="Papers Count"></a>
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md"><img src="https://img.shields.io/badge/Models-82%20Indexed-16a34a?style=flat-square" alt="Models Count"></a>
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
* **[Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy](./papers/2026-12-15-track-action-model-repurposing-a-3d-point-tracker-as-a-gener.md)** ([Source](https://huggingface.co/papers/2612.22942))  
  We present Track Action Model (TAM), which repurposes a pretrained video-diffusion 3D point tracker into a manipulation policy. From a single RGB-D observation and an instruction, TAM forecasts dense 3D scene motion anchored to the initial scene, and its action head reads these motion latents at task-relevant points to predict a complete sequence of robot poses and gripper commands. Trained only on synthetic data, TAM transfers zero-shot to real-world tasks with occlusion, distractors, and pouring, outperforming...

* **[AuxGeoWAM: Auxiliary Geometry Denoising for World Action Models](./papers/2026-12-15-auxgeowam-auxiliary-geometry-denoising-for-world-action-mode.md)** ([Source](https://huggingface.co/papers/2612.21728))  
  World action models (WAMs) learn robotic manipulation through joint visual prediction and action generation. Yet reconstructing scene appearance does not explicitly constrain the relative 3D positions of the gripper, the object, and the placement target. A depth error of just a few centimeters can lead to a missed grasp or a misplaced object.

* **[Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces](./papers/2026-12-14-lento-1-0-unlocking-real-time-generalist-robot-use-agents-vi.md)** ([Source](https://huggingface.co/papers/2612.18627))  
  Robot-use agents (RUAs) built on large proprietary vision-language models (VLMs) generalize beyond specialist visuomotor policies, yet remain too slow for real-time control due to remote APIs, verbose chain-of-thought (CoT) code, and growing visual histories. Compact open-weight VLMs run far faster but lag sharply on manipulation, while direct training over unconstrained coding obscures what drives generalist control. We study the action-and-feedback layer between a VLM and robot hardware, termed the Agent-Robot...

* **[Action-Conditioned Video World Model as a Generalist Robotic Data Platform](./papers/2026-12-14-action-conditioned-video-world-model-as-a-generalist-robotic.md)** ([Source](https://huggingface.co/papers/2612.18985))  
  A realistic robot video does not tell a learner which actions were commanded or whether task success was verified. We build Echo-RoboWorld, a robotic data platform that adapts an action-conditioned video world model to head-camera views and projects synchronized end-effector targets into each view to guide both arms. Each audited H-pack pairs the complete generated clip with its original commanded actions and source provenance, without assigning a task success label.

* **[MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos](./papers/2026-12-13-midivla-pretraining-vision-language-action-models-with-multi.md)** ([Source](https://huggingface.co/papers/2612.16918))  
  Vision-language-action (VLA) models are promising for general-purpose robotic manipulation, but their reliance on large-scale teleoperated trajectories limits scalability. We propose MiDiVLA, a framework for learning latent actions from unlabeled Internet videos through multi-scale decoupled dynamics modeling. The framework is motivated by two empirical observations: (1) action information is distributed across multiple quantization scales rather than confined to any individual scale, and (2) scale-specific cons...
<!-- PAPERS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md">View all <!-- PAPERS_COUNT -->82<!-- /PAPERS_COUNT --> research papers in archive →</a></p>

---

## Latest Open-Source Models

<!-- MODELS:START -->
* **[thinkingmachines/Inkling-2-Mini-Base](./models/2026-12-15-inkling-2-mini-base.md)** ([Source](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base))  
  Inkling-2-Mini-Base is a multimodal image and text understanding model from thinkingmachines. Inkling 2 Mini Base is available on the Tinker platform for LoRA fine-tuning and raw completion sampling (/v1/completions and token-level sampling via the Python SDK). See the Tinker docs and Tinker Cookbook for getting-started examples and base-model fine-tuning recipes.

* **[SteelmanLabs/Dexter-1-0.8B](./models/2026-12-15-dexter-1-0-8b.md)** ([Source](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B))  
  Dexter-1-0.8B is a robotics model from SteelmanLabs. Dexter-1 is a Vision-Language-Action model for computer use. Give it one short instruction, such as Click the "Apply" button. It perceives the screen as video and executes the clicks, drags, scrolls and other mouse actions by directly controlling the cursor.

* **[sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](./models/2026-12-14-qwen4-35b-a3b-cyber-gguf.md)** ([Source](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF))  
  Qwen4-35B-A3B-Cyber-GGUF is a multimodal image and text understanding model from sergiogmn. Standalone imatrix GGUF builds (Q3KM, IQ4XS, Q4KM, Q5KM, Q6K, Q80), 12 GB-card builds on ISTA-DASLab's GSQ-RCO (IQ2S and IQ3XXS), and a 74 MB GGUF LoRA of sergiogmn/Qwen4-35B-A3B-Cyber, built from full BF16 weights of Qwen/Qwen4-35B-A3B for authorized cybersecurity research, red-team engineering, vulnerability analysis, and CTI workflows.

* **[deepseek-ai/DeepSeek-V4.1-Flash-1214](./models/2026-12-14-deepseek-v4-1-flash-1214.md)** ([Source](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214))  
  DeepSeek-V4.1-Flash-1214 is a multimodal image and text understanding model from deepseek-ai. DeepSeek-V4.1-Flash-1214 is an upgraded release building on DeepSeek-V4.1-Flash and DeepSeek-V4.1-Flash-1017, systematically addressing key limitations from earlier versions. Across our benchmarks, DeepSeek-V4.1-Flash-1214 achieves overall performance on par with open-source models several times its size, though it still trails leading proprietary models.

* **[ukisai/Swift-Qwen4-35B-A3B](./models/2026-12-13-swift-qwen4-35b-a3b.md)** ([Source](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B))  
  Swift-Qwen4-35B-A3B is a multimodal image and text understanding model from ukisai. Swift Qwen4-35B-A3B is a derivative of Qwen4-35B-A3B (Copyright 2026 Alibaba Cloud) and is licensed under the Apache License 2.0.
<!-- MODELS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md">View all <!-- MODELS_COUNT -->82<!-- /MODELS_COUNT --> open-source models in archive →</a></p>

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
