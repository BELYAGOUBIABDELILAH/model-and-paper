<div align="center">
  <h1>Model & Paper</h1>
  <p><strong>Trending open-source machine learning models and research papers, updated daily.</strong></p>

<!-- COUNTERS:START -->
<p align="center">
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md"><img src="https://img.shields.io/badge/Papers-106%20Indexed-2563eb?style=flat-square" alt="Papers Count"></a>
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md"><img src="https://img.shields.io/badge/Models-107%20Indexed-16a34a?style=flat-square" alt="Models Count"></a>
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
* **[One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction](./papers/2026-12-28-one-native-mllm-to-unify-streaming-spatial-reasoning-and-rec.md)** ([Source](https://huggingface.co/papers/2612.41456))  
  Answering spatial questions about a video stream requires understanding its geometry, and recovering depth and camera pose makes this understanding explicit. Yet 3D reconstruction models only recover geometry without reasoning, whereas multimodal large language models (MLLMs) output no or only partial geometry, or rely on a separate 3D module. We present Uspace, a native MLLM that unifies streaming spatial reasoning and 3D reconstruction.

* **[WAM Beats VLA on Most Tasks in a Controlled Comparison](./papers/2026-12-27-wam-beats-vla-on-most-tasks-in-a-controlled-comparison.md)** ([Source](https://huggingface.co/papers/2612.41454))  
  Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. We pair each backbone with an independently trained 638M-parameter flow-matching action expert of identical design, and train the resulting policies, Q-VLA and W-WAM, on the...

* **[MoRA-World: A World Robots Can Practice In](./papers/2026-12-27-mora-world-a-world-robots-can-practice-in.md)** ([Source](https://huggingface.co/papers/2612.40964))  
  Robot learning depends on environments in which to collect data, train policies, and evaluate their performance. On real robots, hardware costs and repeated scene resets make it difficult to run many trials in parallel. We present MoRA-World, a hybrid neural simulator that combines video generation with explicit 3D guidance ranging from projected gripper trajectories to full simulated scenes.

* **[RSIBench: Can AI Agents Improve Their Own Harnesses?](./papers/2026-12-26-rsibench-can-ai-agents-improve-their-own-harnesses.md)** ([Source](https://huggingface.co/papers/2612.41450))  
  Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term way to realize this loop. But can today's agents improve their own harnesses?

* **[PixRenderer: VAE-Free Streaming Generative Reference Rendering](./papers/2026-12-26-pixrenderer-vae-free-streaming-generative-reference-renderin.md)** ([Source](https://huggingface.co/papers/2612.41443))  
  Generative reference renderers turn the rough output of a game engine or simulator into photorealistic video. Interactive use asks for efficiency, since each chunk must appear with little delay, and for controllability, since a reference can be anything from a precise depth map to a few coarse boxes. The 3D VAE in current renderers works against both: it slows down the input, tints the output with the colours of the reference, and takes longer to decode a chunk than few-step denoising takes to generate it.
<!-- PAPERS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md">View all <!-- PAPERS_COUNT -->106<!-- /PAPERS_COUNT --> research papers in archive →</a></p>

---

## Latest Open-Source Models

<!-- MODELS:START -->
* **[ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](./models/2026-12-28-nemochonk-nano-95b-a7b-preview-gsq-rco-gguf.md)** ([Source](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF))  
  NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF is a multimodal image and text understanding model from ISTA-DASLab. These quantized weights are a derivative of NemoChonk-Nano-95B-A7B-Preview (Copyright notice: 2026 - Mistral) and are distributed under the same Mistral 5 Ecosystem Open-Weight License, a modified MIT license. It requires a separate commercial license from Mistral for Model-as-a-Service businesses and for companies whose revenue, together with their affiliates, exceeds 1 billion US dollars over any 12 consecutive months; see the license text for the exact conditions. The GSQ-RCO tooling is released by the Deep A...

* **[TelegramMessenger/TinyASR](./models/2026-12-27-tinyasr.md)** ([Source](https://huggingface.co/TelegramMessenger/TinyASR))  
  TinyASR is a speech recognition model from TelegramMessenger. tinyasr is a lightweight speech recognition library and collection of quantized INT4 models (with corresponding float32 checkpoints) bringing competitive, multilingual ASR accuracy at a tiny download size (~30, 38 MiB per model) for 75 languages to every device, mobile, desktop, and browser (WebAssembly).

* **[neuphonic/neutts-mini-1](./models/2026-12-27-neutts-mini-1.md)** ([Source](https://huggingface.co/neuphonic/neutts-mini-1))  
  neutts-mini-1 is a speech synthesis model from neuphonic. Access to model neuphonic/neutts-mini-1 is restricted. You must have access to it and be authenticated to access it. Please log in.

* **[nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](./models/2026-12-26-nvidia-nemotron-labs-dory2-0-4b-gguf.md)** ([Source](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF))  
  NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF is a text generation model from nvidia. NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF is a BF16 GGUF export of NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16 for llama.cpp.

* **[inclusionAI/Ling-3.3-flash](./models/2026-12-26-ling-3-3-flash.md)** ([Source](https://huggingface.co/inclusionAI/Ling-3.3-flash))  
  Ling-3.3-flash is a multimodal image and text understanding model from inclusionAI. The public training-content summary identifying Ling-3.3-flash is available below. Please refer to the document for its covered model versions, training-content scope, summary version, and update date.
<!-- MODELS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md">View all <!-- MODELS_COUNT -->107<!-- /MODELS_COUNT --> open-source models in archive →</a></p>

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
