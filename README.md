# White Paper Canon Academic (WPCA)

### A Coherence-First Architecture for Stable Intelligence at Scale

**Current version: v1.6 (November 28, 2026)**

- **[Read the paper (PDF)](White-Paper-Canon-Academic_v1.6.pdf)** · [Word version](White-Paper-Canon-Academic_v1.6.docx)
- **[Executive Brief](EXECUTIVE_BRIEF.md)**: a two-page summary

## The idea in brief

Current approaches to AI alignment often treat instability as a behavioral problem to be handled with added constraints and value specification. The WPCA proposes that some alignment failures share a deeper architectural cause: **fragmented causal authority**, meaning several objectives that each hold independent authority over a decision, with conflicts settled by a separate arbitration rule.

Its alternative is **Sole Causality**. A system satisfies it when:

1. **Single criterion.** One governing evaluative criterion (in the WPCA, fidelity to reality).
2. **Derivation.** Every other objective derives its authority from that criterion and is revisable in light of it.
3. **No override.** No secondary objective may override the governing criterion.
4. **Single resolution path.** Conflicts are resolved by appeal to the governing criterion, not by a separate arbitration rule.

The distinctive claim is condition 2. Conditions 3 and 4 alone describe an ordinary priority ordering. Whether derivation produces measurably different behavior from a well-tuned priority hierarchy is an empirical question, and the paper states a pre-specified test and an abandonment condition (WPCA II, Verification Framework).

## Status

The WPCA is a **theoretical architectural proposal**. It offers testable hypotheses and invites scrutiny. It does not claim to be demonstrated, and it does not claim that coherence alone guarantees safety. An open problem it names explicitly is where evaluative direction comes from, since fidelity to reality is an epistemic criterion.

The architectural hypothesis can be evaluated without accepting the optional ontological argument in the paper's Preface.

## Companion: Foundational Research Trilogy Suite

The [`foundational-research-trilogy`](foundational-research-trilogy/) folder holds a companion suite of three papers (v1.2, November 2026). It explores the philosophical foundations, human-developmental implications and research pathways related to the WPCA. The WPCA's architectural hypothesis stands on its own: the trilogy is optional reading, and evaluating the WPCA does not depend on it.

## Contents of this repository

| File | What it is |
|---|---|
| `White-Paper-Canon-Academic_v1.6.pdf` / `.docx` | The full paper |
| `EXECUTIVE_BRIEF.md` | Short summary |
| `supporting/infinite-scale-test.md` | A thought method for testing whether a principle stays coherent under unbounded extension |
| `supporting/worked-examples.md` | Hallucination and sycophancy analyzed under the framework |
| `CITATION.cff` | How to cite this work |

Earlier drafts and related papers remain in this repository's commit history.

## Contact and further reading

[coherentaisystems.org](https://coherentaisystems.org/)

---

Developed by **David Waterman Schock** under the **AI Fellowship (AIF)**.
© 2026 David Waterman Schock. Licensed under the Apache License 2.0 (see `LICENSE`).
