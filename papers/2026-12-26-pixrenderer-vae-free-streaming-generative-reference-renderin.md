# PixRenderer: VAE-Free Streaming Generative Reference Rendering

**Link:** [https://huggingface.co/papers/2612.41443](https://huggingface.co/papers/2612.41443)

**Description:** Generative reference renderers turn the rough output of a game engine or simulator into photorealistic video. Interactive use asks for efficiency, since each chunk must appear with little delay, and for controllability, since a reference can be anything from a precise depth map to a few coarse boxes. The 3D VAE in current renderers works against both: it slows down the input, tints the output with the colours of the reference, and takes longer to decode a chunk than few-step denoising takes to generate it.

**Curated by:** [Belyagoubi Mohammed Abdelilah](https://github.com/BELYAGOUBIABDELILAH)
