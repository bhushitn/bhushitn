<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Bhushit Nema. Agent systems with a statistical backbone. Draft, then human approves; every claim measured against ground truth." src="assets/banner-light.svg" width="100%">
</picture>

These are a few of my personal projects, and they share one idea. An agent is only as trustworthy as the measurement underneath it, so each one pairs a language model with deterministic code that produces the numbers and a synthetic dataset that already holds the right answer. Nothing consequential ships without a person approving it, and no model files a case, closes a report, or changes a config on its own. The work spans LLM cost control, experiment integrity, market surveillance, and clinical safety, and every result below is checked against ground truth rather than asserted.

## Selected work

| Project | What it is | Measured result |
| --- | --- | --- |
| [faregate](https://github.com/bhushitn/faregate) | Cost intelligence for LLM workloads: a living pricing corpus, waste analysis, and quality-gated model swaps a human approves. | $303 of $1,218 spend flagged as waste on the 60-day demo trace, every finding with its calculation shown. |
| [experimentation-lab](https://github.com/bhushitn/experimentation-lab) ([site](https://bhushitn.github.io/experimentation-lab/)) | A/B testing pathologies simulated against known ground truth, each with the measured damage and the fix. | Daily peeking inflates the false positive rate from 5.0% to 24.1% [22.8, 25.4] over 4,000 seeded runs; an alpha-spending boundary restores 5.0%. |
| [trade-surveillance-agents](https://github.com/bhushitn/trade-surveillance-agents) | A four-agent pipeline that drafts investigator-ready case memos for a human compliance reviewer, and files nothing. | Recall 42/42 manipulation episodes with 0 false positives across 59,098 benign windows on the frozen synthetic dataset. |
| [clinical-ae-triage](https://github.com/bhushitn/clinical-ae-triage) | Adverse event triage that drafts a coded extraction and routes each case, with a human confirming every draft. | Error analysis lifted coding accuracy from 0.143 to 0.893 [0.830, 0.946] on a held-out 112; seriousness recall held at 1.000. |

Every number above is reproduced by the linked repository's own committed code and evaluation harness.

## Elsewhere

[bhushitn.github.io](https://bhushitn.github.io) · [LinkedIn](https://www.linkedin.com/in/bhushitnema) · [Medium](https://medium.com/@bnema)

## Currently

Shipping the four systems above and writing up what each one taught me.
