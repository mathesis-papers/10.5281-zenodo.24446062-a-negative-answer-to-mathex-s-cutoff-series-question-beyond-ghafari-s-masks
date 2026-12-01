# A negative answer to mathex's cutoff-series question beyond Ghafari's masks

**Authors:** Haobo Ma, Wenlin Zhang

For mathex's question Bound of series, MathOverflow 511715, revision 2 (26 May 2026), final displayed inequality, we give a negative answer to the requested uniform cutoff estimate in the Euclidean interpretation, complementing Ghafari's bound for a related Littlewood-Paley-mask series (2026, Appendix H, Lemma H.0.1): one admissible mask isolates a nonzero output, and disjoint lattice blocks force logarithmic divergence as the cutoff scale tends to zero. For each nonzero output, the same symmetric mask works at every positive time and for every fixed real or complex compactly supported cutoff continuous at zero and equal to one there. No finite constant and fixed real exponent can satisfy the proposed estimate even on any bounded interval of positive scales reaching zero. For smooth cutoffs, a corrected Lipschitz estimate holds uniformly in the mask and output when time is bounded and the cutoff scales stay away from zero; zero modes show that the time restriction cannot simply be dropped.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24446063](https://doi.org/10.5281/zenodo.24446063)
- Concept DOI: [https://doi.org/10.5281/zenodo.24446062](https://doi.org/10.5281/zenodo.24446062)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [mathex-2026-mo511715-cutoff-bound](https://mathesis-omega-research.apps.chrono-ai.fun/papers/mathex-2026-mo511715-cutoff-bound?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). A negative answer to mathex's cutoff-series question beyond Ghafari's masks. Mathesis, version 2. https://doi.org/10.5281/zenodo.24446063

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/1ad50310295853e27713693f182e8eac94296739/D5/S3/Fourier/MO511715Source.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/1ad50310295853e27713693f182e8eac94296739/D5/S3/Fourier/MO511715Source.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/1ad50310295853e27713693f182e8eac94296739/D5/S3/Fourier/MO511715Source.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/1ad50310295853e27713693f182e8eac94296739/D5/S3/Fourier/MO511715Source.lean) | No public receipt |
| Proposition (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/1ad50310295853e27713693f182e8eac94296739/D5/S3/Fourier/MO511715Source.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/1ad50310295853e27713693f182e8eac94296739/D5/S3/Fourier/MO511715Source.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
