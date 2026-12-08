# LoopMax: Aggressive Speculative Decoding for Looped Transformers

**Link:** [https://huggingface.co/papers/2612.11533](https://huggingface.co/papers/2612.11533)

**Description:** Looped Transformers achieve strong performance with compact parameter sizes by repeatedly applying a shared stack of Transformer blocks across recurrent depths. However, this recurrence incurs higher decoding latency than standard Transformer models of comparable parameter size. Speculative decoding can mitigate this bottleneck by using a fast draft model whose outputs are verified in parallel by the target LLM, but mismatches between draft predictions and the full-depth target can shorten the accepted prefix an...

**Curated by:** [Belyagoubi Mohammed Abdelilah](https://github.com/BELYAGOUBIABDELILAH)
