# SC117/Qwen4-35B-A3B-abliterated-UD-GGUF

**Link:** [https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)

**Description:** Qwen4-35B-A3B-abliterated-UD-GGUF is a multimodal image and text understanding model from SC117. Independent factor check: Gabt123/qwen4-abliterated-delta-probe rebuilds the rank-2 delta elementwise from these factors and from our released UD-Q4KXL tensors with gguf.GGUFReader , and reports cos = 0.99352 ( blk.11.attnoutput ) and 0.99394 ( blk.9.ssmout ) against the published adapter, matching our own read; the residual is the Q80 rounding on the released side. The probe reads single tensors, so it needs no download of the full shard.

**Curated by:** [Belyagoubi Mohammed Abdelilah](https://github.com/BELYAGOUBIABDELILAH)
