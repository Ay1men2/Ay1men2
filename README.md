<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Tianyu Lu" src="assets/header-light.svg" width="100%">
</picture>

I'm an independent researcher working on **LLM inference-time safety** and **mechanistic interpretability**.

Aligned weights write safety-relevant signals into runtime state such as the KV cache, and none of the five serving frameworks I audited checks that state. I study what an attacker can do there, and how a verifier could catch it.

### Work

**SCALPEL: Bypassing LLM Safety Through the Unguarded KV Cache**<br>
Erasing refusal directions from cached value vectors bypasses safety training without touching weights or prompts. Tested on eight models from five vendors, and disclosed to the affected frameworks and vendors.<br>
[Preprint](https://doi.org/10.5281/zenodo.20590124) · [Scan and analysis code](https://github.com/Ay1men2/SCALPEL-scan)

**Runtime KV-Cache Integrity Verification**<br>
The defensive counterpart: recompute cached value vectors from the model's own weights and compare. On one fp16 model and 30 prompts, it reached AUC 0.9996 at 5.9% overhead. Top 10% of 217 projects at Apart Research's Global South AI Safety Hackathon.<br>
[Report](https://apartresearch.com/project/closing-the-unowned-trust-boundary-runtime-kvcache-integrity-verification-against-safetybypass-tampering-v27c)

### Elsewhere

[ORCID](https://orcid.org/0009-0002-2805-6981) · [OpenReview](https://openreview.net/profile?id=~Tianyu_Lu9)
