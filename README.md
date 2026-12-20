<div align="center">

# The Second Loop

### Durable correction of memorized errors in frozen language models

**Serghei Brinza** · Independent Researcher, Vienna, Austria · [ORCID 0009-0006-3605-1434](https://orcid.org/0009-0006-3605-1434)

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21845021-1b3a6b)](https://doi.org/10.5281/zenodo.21845021)
![parts](https://img.shields.io/badge/parts-3-c9922e)
![experiments](https://img.shields.io/badge/experiments-6-1b3a6b)

**[Paper (PDF)](paper/Brinza-2026-The-Second-Loop.pdf)** · the same file as the [Zenodo record](https://doi.org/10.5281/zenodo.21845021)<br>
Series: *AI and Humans: A Comparison of Development and Evolution*

</div>

---

A frozen language model that has memorized a wrong fact repeats it even when the correct fact sits in its context. **Can such an error be corrected durably, surviving a full process reload, without touching a single weight? And where must the criterion of truth for that correction live?**

## In short

- **A metric.** The *scar-survival rate*: the share of trap facts on which an external correction keeps beating the model's memorized instinct across N full reloads, scored by an independent semantic judge over the generated answer.
- **A mechanism.** A per-fact notebook with contrastive decoding turns 0/14 correct answers into 14/14 on a frozen Qwen2.5-3B-Instruct and holds them across ten reloads.
- **Its failure mode.** The mechanism is blind to truth: one plausible lie next to the truth halves survival to 50%. A same-family verifier caps at 64.3%, exactly its own accuracy. Live Wikipedia plus targeted retrieval engineering restores 92.9%, and 100% after disambiguating one trap.
- **The opposite bound.** Over 1,646 resolved ForecastBench questions and eleven reveal schedules, any finite contact with external truth holds; only zero contact fails.

<p align="center"><img src="figures/survival_arc.png" width="88%" alt="Survival arc"></p>

## Three parts

| Part | Question | Repository | Live demo |
|---|---|---|---|
| **1 · Scar-Survival** | Does a correction survive a full reload, and does the metric tell real from fake? | [scar-survival](https://github.com/SergheiBrinza/scar-survival) | [Space](https://huggingface.co/spaces/Laborator/scar-survival) |
| **2 · External Grounding** | Where must the truth criterion live when the notebook is polluted? | [external-grounding](https://github.com/SergheiBrinza/external-grounding) | [Space](https://huggingface.co/spaces/Laborator/external-grounding) |
| **3 · Thin Channel** | How rarely can external truth arrive before a self-calibrating system drifts? | [thin-channel](https://github.com/SergheiBrinza/thin-channel) | [Space](https://huggingface.co/spaces/Laborator/thin-channel) |

## Key results

**The metric ports and discriminates.** On a 3 × 2 grid (Qwen2.5-3B, Qwen2.5-7B, Phi-3.5-mini × two fact sets, 540 answers) scar survival is 100% in all six cells. Head to head over ten reloads, a real scar scores 100%, a cosmetic one collapses to 0% after the first cycle, and a placebo notebook scores 14.3%.

**Stress tests.** The correction holds under a growing notebook (up to +500 ballast entries, 92.9%), stochastic decoding (temperature 0.7, 700 samples, 100%) and the stickiest instincts (12 traps, 100%). It fails only under a noisy notebook (50%).

**The clone ceiling.** A same-family arbiter fails on precisely the facts the subject fails on. The defense ceiling equals the accuracy of the verifier.

<p align="center"><img src="figures/thin_channel.png" width="88%" alt="Thin channel"></p>

**The thin channel.** All ten finite reveal schedules, from daily to yearly, land in hold-out Brier 0.205 to 0.220; only "never" collapses to 0.298, bit for bit the raw model. A six-fold difference in delivered signal moves the score by 0.011; the gap between any contact and none is 0.08 to 0.09.

## Reading the numbers

Several headline figures are 100%. Under frozen weights, a static notebook and greedy decoding, a reload reproduces the same state, so 100% across reloads is partly a property of that determinism. The claims the paper stands behind are the portability, the discrimination between real and fake interventions, and the failure-and-repair arc. With 14 traps every percentage moves in steps of 7.1%.

## Citation

```bibtex
@misc{brinza2026secondloop,
  author    = {Brinza, Serghei},
  title     = {The Second Loop: Durable Correction of Memorized Errors
               in Frozen Language Models},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.21845021}
}
```

---

<sub>Copyright © 2026 Serghei Brinza. All rights reserved.</sub>
