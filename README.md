<div align="center">
  <h1>Model & Paper</h1>
  <p><strong>Trending open-source machine learning models and research papers, updated daily.</strong></p>

<!-- COUNTERS:START -->
<p align="center">
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md"><img src="https://img.shields.io/badge/Papers-109%20Indexed-2563eb?style=flat-square" alt="Papers Count"></a>
  <a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md"><img src="https://img.shields.io/badge/Models-110%20Indexed-16a34a?style=flat-square" alt="Models Count"></a>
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
* **[Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation](./papers/2026-12-29-look-ahead-together-act-locally-learning-a-shared-predictive.md)** ([Source](https://huggingface.co/papers/2612.45387))  
  Multi-robot manipulation requires robots to coordinate their actions while reliably performing their individual operations. Existing approaches often face a trade-off between decentralized policies that preserve per-robot controllers but lack global coordination context, and centralized policies that model team interactions but tightly couple coordination with joint action generation. In this paper, we introduce a multi-robot manipulation framework built on the principle of Look Ahead Together, Act Locally.

* **[LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex](./papers/2026-12-29-llada3-0-live-listening-speaking-and-delegating-in-real-time.md)** ([Source](https://huggingface.co/papers/2612.44721))  
  We introduce LLaDA3.0-Live, an open-source full-duplex speech-to-speech model integrating a streaming audio encoder, a 7.9B mixture-of-experts language backbone Thinker (1.3B active), and an expressive streaming audio decoder (Talker). Designed for real-time interaction, it aligns perception, generation, and delegation along a unified causal timeline to handle pauses, backchannels, and interruptions. For advanced delegation such as search and computer-use agents, it decouples dialogue from background execution a...

* **[One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction](./papers/2026-12-28-one-native-mllm-to-unify-streaming-spatial-reasoning-and-rec.md)** ([Source](https://huggingface.co/papers/2612.41456))  
  Answering spatial questions about a video stream requires understanding its geometry, and recovering depth and camera pose makes this understanding explicit. Yet 3D reconstruction models only recover geometry without reasoning, whereas multimodal large language models (MLLMs) output no or only partial geometry, or rely on a separate 3D module. We present Uspace, a native MLLM that unifies streaming spatial reasoning and 3D reconstruction.

* **[NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale](./papers/2026-12-28-numericbridge-mitigating-numerical-discrepancies-in-existing.md)** ([Source](https://huggingface.co/papers/2612.41334))  
  Moving large language models between existing GPU and NPU stacks can change their predictions and parameter updates. For AI infrastructure engineers, reproducing, diagnosing, and fixing these discrepancies across software versions can be time-consuming. Users with limited NPU experience may be unsure what to change when their results differ from a GPU baseline.

* **[WAM Beats VLA on Most Tasks in a Controlled Comparison](./papers/2026-12-27-wam-beats-vla-on-most-tasks-in-a-controlled-comparison.md)** ([Source](https://huggingface.co/papers/2612.41454))  
  Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. We pair each backbone with an independently trained 638M-parameter flow-matching action expert of identical design, and train the resulting policies, Q-VLA and W-WAM, on the...
<!-- PAPERS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/papers/README.md">View all <!-- PAPERS_COUNT -->109<!-- /PAPERS_COUNT --> research papers in archive →</a></p>

---

## Latest Open-Source Models

<!-- MODELS:START -->
* **[openbmb/MiniCPM-o-5_5](./models/2026-12-30-minicpm-o-5-5.md)** ([Source](https://huggingface.co/openbmb/MiniCPM-o-5_5))  
  MiniCPM-o-5_5 is a any-to-any multimodal tasks model from openbmb. MiniCPM-o 5.5 is the world's first native full-duplex omni-modal agent model. Built on a 35B-A3B MoE architecture, it extends real-time full-duplex interaction from conversation to autonomous tool use, continuously processing live video and audio streams while concurrently speaking, reasoning, and executing actions.

* **[sand-ai/MAGI-2](./models/2026-12-29-magi-2.md)** ([Source](https://huggingface.co/sand-ai/MAGI-2))  
  MAGI-2 is a text-to-video generation model from sand-ai. MAGI-2 is an audio-video generation model with 482B parameters, about 27B of them active per token. It generates a

* **[ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF](./models/2026-12-29-deepseek-v4-1-flash-1214-gsq-rco-gguf.md)** ([Source](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF))  
  DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF is a multimodal image and text understanding model from ISTA-DASLab. Each build is a backbone GGUF in five shards, named after its quantization identifier: DeepSeek-V4.1-Flash-1214-GSQ-RCO- -0000i-of-00005.gguf, i = 1 to 5. Shard 1 holds the metadata only, shards 2 to 5 the transformer weights, 551.9B parameters. The bpw is the average bit-width over these without the token embedding (551.2B weights), which is what the search controls.

* **[ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](./models/2026-12-28-nemochonk-nano-95b-a7b-preview-gsq-rco-gguf.md)** ([Source](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF))  
  NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF is a multimodal image and text understanding model from ISTA-DASLab. These quantized weights are a derivative of NemoChonk-Nano-95B-A7B-Preview (Copyright notice: 2026 - Mistral) and are distributed under the same Mistral 5 Ecosystem Open-Weight License, a modified MIT license. It requires a separate commercial license from Mistral for Model-as-a-Service businesses and for companies whose revenue, together with their affiliates, exceeds 1 billion US dollars over any 12 consecutive months; see the license text for the exact conditions. The GSQ-RCO tooling is released by the Deep A...

* **[TelegramMessenger/TinyASR](./models/2026-12-27-tinyasr.md)** ([Source](https://huggingface.co/TelegramMessenger/TinyASR))  
  TinyASR is a speech recognition model from TelegramMessenger. tinyasr is a lightweight speech recognition library and collection of quantized INT4 models (with corresponding float32 checkpoints) bringing competitive, multilingual ASR accuracy at a tiny download size (~30, 38 MiB per model) for 75 languages to every device, mobile, desktop, and browser (WebAssembly).
<!-- MODELS:END -->

<p><a href="https://github.com/BELYAGOUBIABDELILAH/model-and-paper/blob/main/models/README.md">View all <!-- MODELS_COUNT -->110<!-- /MODELS_COUNT --> open-source models in archive →</a></p>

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
