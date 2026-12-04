# Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents

**Link:** [https://huggingface.co/papers/2612.06137](https://huggingface.co/papers/2612.06137)

**Description:** Tool-using agents run multi-step workflows under varying risk tolerances, yet existing monitors couple context handling with verdict generation: growing or truncated transcripts drop early constraints and raise false alarms, while slow autoregressive decoding hardcodes one blocking policy. We present PrismGuard, a runtime protection framework built around structured risk signals rather than monolithic verdicts. A State Tracker incrementally summarizes confirmed history into two isolated, verdict-free fields: Tas...

**Curated by:** [Belyagoubi Mohammed Abdelilah](https://github.com/BELYAGOUBIABDELILAH)
