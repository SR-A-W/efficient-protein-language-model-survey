# AG7 — AgentFold

Source: preprint `arXiv:2608.26747v2`, first posted 2026-08-27, 12 authors. Title, verbatim: **AgentFold: Closed-Loop Agentic Search for Protein Folding Model Design**.

Suggested bib key: `agent_liu2026agentfold` — first author: Mingquan Liu.

## Summary

AgentFold puts an agent in charge of improving a protein folding model: it proposes code changes to the model's own codebase, runs the training and validation that each change requires, and uses the outcome to choose what to try next. The authors state the question they are testing: `whether they can autonomously improve large, tightly coupled scientific machine-learning systems`.

The method instantiates ESMFold's Folding Trunk (Evoformer-style trunk) with a single trunk block in all experiments unless noted otherwise, reducing the per-variant training/evaluation cost. ESMFold is built on ESM-2, so the system under redesign is pLM-derived.

This is a shape-2 entry — a better result at the same budget. Measured at a matched budget, the loop raises best lDDT by 7.5% over independently generated Codex proposals and outperforms a random search controller given the same resources. Whether the 7.5% is a relative change or a difference in percentage points is not stated in the source material.

This entry claims no saving in cost. What it demonstrates is a better use of a fixed and substantial budget. The paper also reports what its own run consumed: on an engineering-scale folding codebase (>2,000 LOC), exploring approximately 80 variants took approximately 5,000 GPU-hours and approximately 170M LLM tokens. Reporting both GPU-hours and tokens shows that the overhead of an agentic system is not a single quantity.

Limitations: the improvement is measured on one codebase against one kind of alternative proposer, the consumption figures are approximations, and nothing in it tells the reader what the loop would cost to repeat on another system.

## Draft table row

```latex
    & AgentFold~\citep{agent_liu2026agentfold} & An agent improves a protein folding model in a closed loop, proposing code changes to the model's own codebase and running the training and validation each change requires before choosing the next. & It claims no reduction in cost --- its contribution is a better outcome at a fixed budget, and its own reported run consumed roughly 5,000 GPU-hours and 170M \gls{llm} tokens \& the improvement is measured on a single codebase against independently generated proposals. \\
```

## Draft body text

```latex
\textbf{AgentFold}~\citep{agent_liu2026agentfold} asks whether an agent can autonomously improve a large, tightly coupled scientific machine-learning system, taking a protein folding model as that system. The key innovation lies not in the folding model, but in closing the loop around it: the agent edits the model's codebase, launches the training and validation runs each edit requires, and conditions its next proposal on what those runs return, so that expensive validation becomes the signal that steers the search rather than a check applied at the end. \label{sec:agent-agentfold}

Measured at a matched budget, the loop raises best \gls{lddt} by 7.5\% over independently generated Codex proposals and outperforms a random search controller given the same resources. The paper also states what its own search consumed: on a folding codebase of more than two thousand lines, exploring about eighty variants took approximately 5,000 GPU-hours and 170 million \gls{llm} tokens. Reporting both sides is unusual in this direction of work, and it is what makes the comparison legible --- the gain is attributable to how the budget was allocated, since the budget itself was held equal across the three proposers.

Two limitations should be carried with the result. First, this method makes no claim to reduce cost, and should not be presented as though it did: what it demonstrates is a better use of a fixed and substantial budget, on the order of thousands of GPU-hours for a single codebase. Second, the improvement is reported for one engineering-scale codebase against one family of alternatives, and the consumption figures are given by the authors as approximations, so neither the gain nor the cost should be read as a rate that transfers to another system or another folding model.
```
