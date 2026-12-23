# Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE

**Link:** [https://huggingface.co/papers/2612.37744](https://huggingface.co/papers/2612.37744)

**Description:** Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained projections, one-shot pruners break reasoning closure, and conventional joint distillation can disrupt correct predictions at smaller budgets. We present Nested-MoE, a lightweight two-stage framework that adapts one pretrained MoE into a strictl...

**Curated by:** [Belyagoubi Mohammed Abdelilah](https://github.com/BELYAGOUBIABDELILAH)
