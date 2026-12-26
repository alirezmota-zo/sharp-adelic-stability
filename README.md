# Sharp adelic stability and cut-invisible arithmetic gaps

**Revision of 26 December 2026.** The proof of Theorem 9.2 cites the coordinate restriction attributed to Strassen in [Alman and Błasiok, Theorem 15 and §3.6](https://doi.org/10.4230/LIPIcs.CCC.2023.16). The progression-free set comes from Behrend. The proof then applies the zero–one maps over the integers and accounts separately for valuations and allocations across word types.

The scalar, monotonicity and direct-sum rules are in Definition 1.2(i)–(iii) of the [14 December comparison paper](https://github.com/openai/math/tree/main/preprints/Simultaneous-adelic-comparison-and-arithmetic-tensor-geometry-December-14-2026). Theorem 1.3 supplies the simultaneous comparison. This corrects the locator in the text and bibliography.

**Ali Reza Motavalli** · [ORCID 0009-0002-7640-125X](https://orcid.org/0009-0002-7640-125X) · Unrefereed preprint · 26 December 2026

[Read the paper (PDF)](AdelicStability.pdf) · [LaTeX source](AdelicStability.tex) · [Reproducibility archive](AdelicStability-source-and-checks.zip) · [Verification scope](VERIFICATION.md)

## Main results

For integral matrices, a local log-Laplace inequality gives a quantitative inverse bound on cumulative Smith spread. The paper determines the exact minimum and all minimizers at small and large scales, and establishes an exact four-phase law across all scales at every sufficiently large rank, with explicit inverse-rank transition offsets. An independent rational certificate determines the entire rank-five phase diagram.

The normalized positive gap for weighted shared labels has order r⁻¹t log(1/t) log log(1/t), with absolute constants uniform in rank. A weighted three-site W family on a balanced collinear placement admits a sharp two-term expansion. The paper then constructs two tensors on a noncollinear triangle with identical norm, integer Smith and absolute Schmidt spectra at every cut, and identical geometric value, but different prime-local values.

For the weighted triangle and two shared-label resources, the ordinary complex asymptotic conversion rate is one. The exact integral rate–scalar-valuation frontier is determined simultaneously at all primes for arbitrary primitive positive integer alphabets, with an exact scalar-one threshold. In particular, binary alphabets with a unique unit letter prohibit finite-copy scalar-one conversion at any positive output size. Shared tags and signed Bézout recombination establish a general arbitrary-party local–global gluing theorem for synchronized restrictions, with explicit fixed-block valuation overhead and an amortized version. These are exact integral restrictions, not success-probability, bounded-coefficient, nonnegative-map, or gate-synthesis results. The local comparison axioms and classical field subrank estimates are cited inputs; the matrix classification and arithmetic constructions are not asserted for arbitrary tensors.

## Verification

The source-only archive contains the exact LaTeX source, 33 Lean 4.28.0 modules, strict compilation and separate native-kernel replay receipts, and two exact rational rank-five certificates with Python sources and reproduced logs. The formal scope includes finite scalar log-Laplace estimates, sorted valuation vectors, integral matching rigidity, rank-five crossing inequalities, entropy and Gibbs variational identities, multinomial rounding, exact AP-free support contraction, and actual arbitrary-party tagged coefficient contractions and Bézout assembly. It does **not** constitute a full end-to-end Lean proof of all manuscript theorems. Section 10 and [VERIFICATION.md](VERIFICATION.md) distinguish the formal, written, and external results. Iterative Google Gemini AI critique contributed to mathematical and editorial refinement; this is not independent human peer review or a proof certificate.

## Contribution and disclosure

The author contributed to problem selection, critical interrogation of intermediate arguments, and the direction of solution strategies.

**AI assistance.**  OpenAI ChatGPT assisted with mathematical development, formalization, computation and drafting; Google Gemini assisted with mathematical critique and refinement. The machine-checked and independently rerun computations are documented separately from the written proof.

Original material is licensed under CC BY 4.0; external dependencies retain their own licenses. See [LICENSE](LICENSE).

## Revision record

OpenAI Codex assisted with the citation review, editing and typesetting of this revision. The [revision record](REVISION-2026-12-26.md) distinguishes these edits from the earlier proof checks. The original contribution disclosures remain in the manuscripts.

---

[Voluntary gifts](https://alirezmota-zo.github.io/donate)
