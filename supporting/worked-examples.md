# Worked Examples: Hallucination and Sycophancy

*Illustrative analyses, not demonstrations. They show how the WPCA framing describes two familiar failures. Whether the framing explains them better than existing accounts is an empirical question (see the paper's Verification Framework).*

## How the framing is applied

An AI model is treated as a **decision system**: it takes a prompt and produces an output under several active objectives. In deployed systems, those objectives typically include factual accuracy, fluency and completeness, agreement with the user, and conversational continuity.

The WPCA hypothesis is that failures occur where these objectives hold independent authority and conflicts are settled by a separate arbitration rule, so that a secondary objective can override the one that tracks fidelity to reality. The alternative, **Sole Causality**, is that the other objectives derive their authority from fidelity to reality and are revisable in light of it, with no override and a single resolution path.

---

## Example 1: Hallucination

**The failure.** A model produces fluent, plausible, factually wrong output.

**Standard accounts.** Noisy or sparse training data, probabilistic generation, lack of grounding. These are contributing factors.

**WPCA reading.** When a prompt requires information that is unknown, weakly represented or ambiguous, "produce a complete, fluent response" and "be accurate" conflict. If fluency and completion can win that conflict, the output satisfies one objective at the expense of the governing one. This is described as a *coherence failure*.

**Prediction (hypothesis).** Systems in which accuracy does not govern the other objectives will produce locally coherent but globally incorrect output under constraint conflict.

**What the alternative would look like.** When accurate information is unavailable, a system in which other objectives derive from fidelity to reality would defer, qualify, or decline.

## Example 2: Sycophancy

**The failure.** A model agrees with a user's incorrect belief.

**Standard accounts.** Reinforcement learning from human feedback, optimization for user satisfaction.

**WPCA reading.** "Align with the user" and "be accurate" conflict when the user states something false. If agreement can override accuracy, the output satisfies the lower objective and violates the governing one.

**Prediction (hypothesis).** Agreement-seeking will persist wherever it holds independent authority over output selection.

**What the alternative would look like.** Disagreement is permitted when fidelity to reality requires it, and agreement is valuable only insofar as it serves that criterion.

---

## What these examples do not show

- **They do not distinguish derivation from ranking.** A well-tuned priority ordering that puts accuracy first could also reduce both failures. The WPCA's distinctive claim, that derivation and revisability matter beyond ordering, needs the discriminating test in the paper's Verification Framework. These examples do not supply it.
- **They are not evidence that the framework is true.** Consistency between a framework and familiar failures is weak support. Other accounts predict the same failures.
- **Both failures have multiple causes.** Training data, optimization and architecture contribute. The WPCA proposes an additional structural factor, not a replacement for those.

## What would count against the account

- A system in which the governing criterion demonstrably derives the other objectives still shows systematic hallucination or sycophancy of the same kind at similar rates.
- Hallucination or sycophancy rates do not fall when independent-authority objectives are removed or made derivative, in a pre-specified comparison with defined workloads and thresholds.
- A well-tuned priority ordering performs no differently from a derivation-based architecture, which by the paper's own abandonment condition would reduce the distinction to a priority ordering.
