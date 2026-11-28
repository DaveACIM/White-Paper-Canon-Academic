# White Paper Canon Academic (WPCA)

## Executive Brief: A Coherence-First Architecture for Stable Intelligence

**David Waterman Schock · v1.6 · November 28, 2026**

*A theoretical architectural proposal. Full paper: [White-Paper-Canon-Academic_v1.6.pdf](White-Paper-Canon-Academic_v1.6.pdf)*

---

## The problem

Much current AI alignment work treats instability as a behavioral problem: add constraints, tune, specify values. These methods work downstream of a possible structural issue.

## The proposal

The WPCA proposes that some alignment failures share an architectural cause: **fragmented causal authority**. When several objectives hold independent authority over a decision and conflicts are settled by a separate arbitration rule, arbitration overhead is predicted to compound with scale and contradictions to accumulate.

The alternative is **Sole Causality**. A system satisfies it when:

1. there is one governing evaluative criterion (here, fidelity to reality);
2. every other objective derives its authority from that criterion and is revisable in light of it;
3. no secondary objective may override it; and
4. conflicts are resolved by appeal to it, not by a separate arbitration rule.

Unity here is a property of where final authority sits, not of how computation is organized. Perception, memory and planning may be distributed, provided each remains accountable to the same criterion. The criterion is shared, and its interpretation stays open to distributed inquiry and correction. No single agent or institution has exclusive authority over what counts as fidelity to reality.

## What is distinctive, and what is not

Conditions 3 and 4 alone describe a strict priority ordering, which many systems already implement. The distinctive hypothesis is condition 2: that secondary objectives are *derived from* and *revisable in light of* the governing criterion, instead of being independently specified and then ranked.

## How it can be tested

The paper specifies a verification framework: pre-specified definitions and thresholds, a discriminating test between derived and merely ranked objectives, and an **abandonment condition**. If derivation produces no measurable difference from a well-tuned priority hierarchy, the distinction fails and the architecture reduces to a priority ordering.

## Limits stated in the paper

- Coherence does not guarantee safety. A coherent system can still be mistaken or harmful.
- Fidelity to reality is an epistemic criterion. Where evaluative direction comes from is an acknowledged open problem.
- The civilizational and teleological extensions are speculative and are labeled as such.
- The optional Preface's ontological argument is not required for the architectural hypothesis.

## Why it may matter

If the hypothesis holds, safety could depend less on enforcement, and alignment would be more structural. If it fails, the stated test would show where. Either result would clarify what architecture contributes beyond tuning.

---

*Developed under the AI Fellowship (AIF). Licensed under Apache 2.0.*
