# T12 — ProtTeX-CC

Source: preprint. 8 authors. Final-position author: Guohong Fu (affiliation: Soochow University).

Suggested bib key: `inference_fan2026prottex` — first author: Chuanliu Fan.

## Summary

ProtTeX-CC compresses the context that a protein-aware large language model must read, in two stages. First, sequence and structure embeddings are added together at the residue level ($e_{p,r} = e_{x,r} + e_{s,r}$), which halves the input length instead of concatenating the two modalities. Second, a whole in-context example is aggregated by one forward pass into a small number of trailing tokens, which are mapped back through a learnable linear projection.

The measured saving is on context length: an average of 751.41 tokens per example falls to under 16. The 751.41 figure is a dataset average, and the compression applies in the 16-shot setting.

The widely quotable 93.68% is arithmetic on those two numbers, not a separate measurement, and should be marked as such if used at all.

Only the context-saving half of the claim can be carried. The method's effect on inference cost itself — latency, memory, throughput — is not measured anywhere in the paper. Shorter context plainly implies less compute, but the survey's rule is that the figure must be measured on the side it is claimed for, and here it is not.

## Draft table row

```latex
    & ProtTeX-CC~\citep{inference_fan2026prottex} & Two-stage context compression: residue-level addition of sequence and structure embeddings halves input length, and self-compression folds each in-context example into fewer than 16 tokens. & Compression is quantified in context tokens only; the consequent effect on inference latency and memory is never measured \& folding an example into a handful of tokens through a learned projection presumes the demonstration's salient content survives that bottleneck, which is not verified per example. \\
```

## Draft body text

```latex
\textbf{ProtTeX-CC}~\citep{inference_fan2026prottex} addresses the context cost of prompting protein-aware large language models, where each in-context demonstration must carry both sequence and structure tokens~\citep{su2024saprot}, enabling multi-shot prompting at a fraction of the usual prompt length. The key innovation lies not in shortening the protein representation itself, but in compressing the demonstration: the two modalities are merged rather than concatenated, and each example is then folded into a handful of tokens, providing the same number of shots within a far smaller context. \label{sec:inference-prottex-cc}

ProtTeX-CC consists of the following major components:
\begin{itemize}[leftmargin=0.4cm, itemindent=0.0cm, itemsep=0.0cm, topsep=0.0cm]
    \item \emph{Joint embedding compression:} sequence and structure representations are added at the amino-acid residue level, $e_{p,r} = e_{x,r} + e_{s,r}$, so a protein occupies one token stream rather than two and the input length is halved.
    \item \emph{Self-compression:} a single forward pass aggregates a full demonstration into a small number of trailing tokens, which are projected back into the model's input space through a learnable linear layer~\citep{mu2023learning}.
\end{itemize}

Measured on context length, an in-context example averaging 751.41 tokens across the dataset is reduced to fewer than 16 tokens in the 16-shot setting. Two limitations bound what this establishes. The reduction is quantified in tokens only: the paper does not measure the inference latency, memory or throughput that a shorter context is meant to improve, so the saving is established on the context axis and inferred on the cost axis. Separately, compressing a demonstration into a fixed, very small number of tokens assumes the information a demonstration contributes survives that bottleneck; the aggregate accuracy results are consistent with it, but the paper does not establish which examples compress faithfully and which do not.
```
