# AG1 — Epitope excision

Source: preprint `arXiv:2610.33195v2`, first posted 2026-10-23, 8 authors. Title, verbatim: **Agent-guided epitope excision enables economical de novo binder design**.

Suggested bib key: `agent_kim2026agent` — first author: Jun W. Kim.

## Summary

This method cuts the input to a de novo binder design pipeline rather than the pipeline itself. An agent selects a window around the epitope and excises it from the full target, so that the diffusion and structure-prediction stages run on a short sequence instead of the whole complex. The authors state the bottleneck they are addressing: `De novo protein design campaigns remain bottlenecked by the inference compute time required to generate and rank candidates`.

The pipeline scores with three distinct structure-prediction models (AlphaFold 3, Boltz-2, and ESMFold2 — the last built on ESM-2), with RFdiffusion generating backbones and ProteinMPNN designing sequences. The measured 88% reduction is reported for RFdiffusion and AlphaFold 3 specifically, not for the pipeline as a whole. ESMFold2 is what puts this entry on topic (a pLM-derived model in the loop), but the 88% figure does not cover it.

The excision cut RFdiffusion and AlphaFold 3 GPU time by approximately 88% on one epitope, while excised windows closely reproduced full-target binding interfaces (median CaRMSD of 0.37 A across 15 targets and 3,666 designs). However, 7 of the 15 targets show no speedup because their full-length complexes already fit within the smallest 256-token bucket.

The experiment also varies the level of agent autonomy, holding the pipeline, scoring criteria and total GPU budget constant:

| Arm | Decided by | Realised cost | Hit rate |
|---|---|---|---|
| B (HITL) | human + agent | 77.18 GPU hours | 9.33% |
| C (HOOTL) | agent alone | 124.43 GPU hours | 6.18% |
| B-variant | human + agent | 90.94 GPU hours | 32.62% |
| A (PI alone, baseline) | human | 132.87 GPU hours | 5.06% |

These arms are not cost settings — the budget was fixed and the hours are what each arm spent. The agent-only arm terminated its own campaign at 124.43 of its 132.87-hour cap. The 32.62% B-variant was obtained after switching off the target MSA and replacing the native ranking criterion, so it is not comparable with the other three arms.

## Draft table row

```latex
    & Epitope excision~\citep{agent_kim2026agent} & An agent selects and excises a window around the epitope so that diffusion and structure prediction run on a short sequence rather than the full target complex. & The saving exists only for targets long enough to exceed the smallest input bucket --- 7 of this paper's 15 targets gain nothing \& the highest reported hit rate comes from a configuration in which two otherwise frozen components were changed, so it is not comparable with the other arms. \\
```

## Draft body text

```latex
\textbf{Epitope excision}~\citep{agent_kim2026agent} addresses the inference compute spent generating and ranking candidates in a de novo binder campaign, which the authors identify as the bottleneck of such campaigns. The key innovation lies not in the generative model, but in what is handed to it: an agent selects a window around the epitope and excises it from the target, so that the downstream models operate on a short sequence rather than on the full complex. Candidates are scored by three structure-prediction models --- AlphaFold~3~\citep{distillation_abramson2024accurate}, Boltz-2, and ESMFold2, the last of these built on ESM-2~\citep{lin2023evolutionary} --- with RFdiffusion~\citep{watson2023novo} generating backbones and ProteinMPNN~\citep{dauparas2022robust} designing sequences. \label{sec:agent-epitope-excision}

The truncation is cheap in compute and, on the evidence reported, cheap in geometry. On one epitope it cut the GPU time of RFdiffusion and AlphaFold~3 by about 88\% --- those two and not the pipeline as a whole --- and across 15 targets and 3,666 designs the excised windows reproduced the full-target binding interfaces with a median C$\alpha$ \gls{rmsd} of 0.37\,\AA{}. The saving is not uniform: 7 of those 15 targets show no speedup at all, because their full-length complexes already fit inside the smallest 256-token input bucket, so the reduction is a property of targets long enough to exceed that bucket rather than of the excision itself.

A second experiment varies who decides. Holding the excision pipeline, the scoring criteria and the total GPU budget constant, and varying only the level of agent autonomy, the campaign reaches a computational hit rate of 9.33\% with a human and an agent in the loop, against 5.06\% for the investigator-only baseline, and 6.18\% with the agent acting alone; the hours each arm consumed under the common cap were 77.18, 132.87 and 124.43 respectively. These figures should not be read as a budget sweep, since the budget was fixed and the hours are what each arm spent rather than what it was given, and the agent-only arm ended its own campaign at 124.43 of its 132.87-hour cap with budget unspent. A fourth configuration reports 32.62\%, but it was obtained after switching off the target \gls{msa} and replacing the native ranking criterion, two components held fixed in the comparison above, so it is not commensurable with the other three arms and should be reported separately from them.
```
