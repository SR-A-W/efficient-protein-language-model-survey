# D14 — HyPLM-Flash

Source: arXiv:2611.12000 v1 (version read from the PDF margin). Read 2026-12-08.
Suggested bib key: `architecture_hyrateam2026hyplm` --- **the paper is bylined to a team, not to individuals.** In the `.bib` entry write `author = {{Hyra Team}}` (double braces, so the name is not split as a personal name).
> By-line provenance 2026-12-08: the paper's own arXiv HTML by-line reads **only** `Hyra Team`. **Two of our affiliation records state this independently**: `roundtable/efficientprotein-searcher-b_DONE_20261124_0120_affiliation-originality.md:49,82` and `roundtable/efficientprotein-searcher-a_DONE_20261124_0020_affiliation-originality.md:25,31` (`bylined "Hyra Team", no individual byline`).
> The three individual names in circulation (`Haowei Lin, Cai Zhou, Xiangxin Zhou`) exist **only in the arXiv Atom API author field**, and appear in our step-1 reports because they were copied from there. **Using them as the first author would assert something the paper itself does not assert.**
> **This entry stays on the retrieval list, but what the retrieval checks is different from every other entry**: not the spelling of a surname, but **whether the published first page also carries only the team by-line.** The arXiv HTML and a published first page are not the same object. **If the published version does print individual authors, the key changes from the team to a personal surname** --- that is a different key, not a small correction.
> **"Not printed in this source" does not mean "cannot exist in any source."** The claim that the first page probably also shows only the team name is a conjecture, not a finding.

## Summary

HyPLM-Flash is a protein language model built for cheap inference, paired with an INT8 serving engine.

**It reports savings on three different sides, and they are not of equal quality — a survey should separate them.**

- **Training data (measured):** 726 billion tokens, which is 0.73× the token count of ESM-2 650M and between one-fifth and one-eighth that of E1-600M and ESM C 600M.
- **Inference throughput (measured):** approximately 130,000 residues per second on a single NVIDIA H20, against 48,000–69,000 for the baselines. The paper states the measurement protocol explicitly: *"Throughput is measured with the INT8 engine for HyPLM-Flash and with the reference implementations for the baselines."*
- **Training compute: calculated, not measured.** This figure is derived rather than observed and must not be presented alongside the other two as if it had the same standing.

**The throughput comparison has a caveat the quoted sentence itself supplies:** the method is timed with an optimised INT8 engine while the baselines are timed with their reference implementations. The comparison therefore mixes model design with serving-stack engineering, and the ratio should never be quoted as if both sides had been equally optimised.

## Draft table row

```latex
    & HyPLM-Flash~\citep{architecture_hyrateam2026hyplm} & Inference-oriented pLM trained on 726B tokens and served through an INT8 engine, reaching roughly 130K residues/s on a single H20. & Throughput is measured with an optimised INT8 engine for the method but with reference implementations for the baselines, so the comparison conflates model design with serving-stack engineering \& the training-compute figure is derived rather than measured. \\
```

## Draft body text

```latex
\textbf{HyPLM-Flash}~\citep{architecture_hyrateam2026hyplm} addresses the inference cost of deploying pLMs at proteome scale~\citep{lin2023evolutionary}, enabling high-throughput residue-level embedding on a single accelerator. The key innovation lies not in enlarging the model, but in co-designing the architecture with a quantised serving path, providing throughput that is obtained from the deployment stack as much as from the network itself.

The paper reports savings on three sides, which are not of equal provenance:
\begin{itemize}[leftmargin=0.4cm, itemindent=0.0cm, itemsep=0.0cm, topsep=0.0cm]
    \item \emph{Training data (measured):} 726 billion tokens, $0.73\times$ the token count used for ESM-2 650M~\citep{lin2023evolutionary} and between one-fifth and one-eighth of that used for E1-600M and ESM C 600M.
    \item \emph{Inference throughput (measured):} Approximately 130{,}000 residues per second on a single NVIDIA H20, against 48{,}000--69{,}000 residues per second for the baselines~\citep{architecture_hyrateam2026hyplm}. The paper states the protocol directly: throughput is measured with the INT8 engine for HyPLM-Flash and with the reference implementations for the baselines.
    \item \emph{Training compute (derived):} This figure is calculated from the training configuration rather than observed, and should not be read with the same confidence as the measured throughput and token counts.
\end{itemize}

The throughput protocol is also the result's principal limitation --- the two sides are not equally optimised, so the ratio reflects the combination of model design and serving-stack engineering rather than architectural efficiency alone, and it does not predict what the baselines would achieve under comparable quantised serving.
```
