# Exact verification companion

This repository contains the exact 30-page unrefereed manuscript *Sharp adelic stability and cut-invisible arithmetic gaps*, Ali Reza Motavalli, dated 25 December 2026. The source-only archive is unchanged from the final reviewed manuscript package; the archive README's review-stage wording records its provenance.

## Reproduction

The 33 Lean modules were compiled from fresh source in dependency-ordered stages using Lean 4.28.0 (compiler revision 7e01a1bf5c70fc6167d49c345d3bf80596e9a79b) and Mathlib revision 8f9d9cff6bd728b17a24e163c9402775d9e6a365. Strict compilation used `lean -j1 -DwarningAsError=true`, and every module passed separate native kernel replay using `leanchecker -v`. Included source and logs permit a clean dependency-ordered replay without author-specific compiled objects. The printed principal declarations use only the standard axioms `propext`, `Classical.choice` and/or `Quot.sound`.

Unpack [AdelicStability-source-and-checks.zip](AdelicStability-source-and-checks.zip), check its internal `SHA256SUMS`, set PATH to the pinned Lean executable directory and MATHLIB_LEAN_PATH to the existing compiled Mathlib and its dependency library paths, and run `bash lean/replay.sh`. Mathlib and Lean themselves are not distributed in the archive.

Run the two `certificate/verify_rank5_*.py` scripts using Python 3; they use standard-library exact integer/Fraction arithmetic, not floating-point optimization. Their archived logs were freshly reproduced and byte-compared. The all-scale checker certifies 39 accepted intervals for the Smith-spread cutoff and 205 intervals for nonwinner exhaustion, plus strict crossing witnesses; the written monotonicity and endpoint analysis complete the continuum argument. The intermediate-scale script is an additional exact rational regression.

## Actual checked scope

| Modules | Verified mathematical ingredients |
|---|---|
| JensenSuperadd, BinaryFloor, IntegerSpread, CumulativeSpread | Finite log-Laplace superadditivity and exact sorted-vector spread floors, including cumulative finite natural valuation bounds. |
| SmithChain, SymmetricValuations, IntegerMatrixRigidity | Exact divisibility-chain inverse, conditional palindromic valuation floors, determinant matching and Frobenius equality rigidity. |
| ContinuousSpread, PrimeSubsetCollision, SparseSubsetCount, PrimeIntegerCollision | Continuous spread bound and exact finite prime subset collisions. |
| QuantitativeCosh, WeightedLowerQuadratic, WeightedArchGap, BinaryHoeffding, FiniteWeightSplit | Quantitative scalar convexity and integer-label lower/upper estimates, weighted sum splitting. |
| RankFiveVariance, RankFiveCrossing, RankFiveActualPhase | Actual rank-five gap functions, variance ordering and uniqueness of positive adjacent crossings where they exist. |
| CriticalPolynomial, LimitingScalarProfiles | Exact critical-scale scalar comparisons, integer increment exclusions, abstract odd-rectangle bound and rare-shift inequalities. |
| RankUniformArch, RareBinaryBound | Rank-uniform integer-label archimedean floor and rare-probability proportional log-mgf bound. |
| InducedMatching, TypeBlockArithmetic | Actual AP-free projected triangle support intersection and pair-seed injectivity, type-filter support and integer exponent arithmetic. |
| EntropyTypeMargin, MultinomialEnergy, FiniteGibbsDual, TypeRounding | Finite Shannon entropy concavity and uniform upper bound, full-rate entropy and energy identities, Gibbs variational optimum, integer multinomial type-rounding existence. |
| TaggedBezout, ZeroCostRounding | Exact finite integer Bézout coefficients, diagonal tag and common-target contraction, gcd-one criterion, nonincreasing energy rounding. |
| GeneralTagGluing, LocalGlobalValuations | Actual arbitrary-party local coordinate-array gluing with dependent finite dimensions, p-adic gcd overhead, baseline prime-support constraint and prime-to-p clearing-cost arithmetic. |

The exact comparison theorem and its special-class formula application, Smith normal form existence and the full matrix-to-valuation-vector interface, complete integer extremizer classifications, threshold analysis, finite envelope and all-scale asymptotic phase theorem, prime-counting asymptotics, W and triangle local formulas, cut spectral equality, Behrend-based matching existence and full tensor/map asymptotic assembly remain written proofs or explicitly attributed inputs. The rank-five certificate is exact but is not a Lean interval-solver proof. The finite arbitrary-party coefficient construction is checked; tag extraction, tensor-power and localization interfaces and the complete regularized theorem are not formalized end to end. Section 10 of the manuscript provides the principal theorem-to-declaration map.

The manuscript was refined through iterative AI critique, including final mathematical and editorial review. This is an unrefereed research preprint, not a human peer-reviewed publication.
