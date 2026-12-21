<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="tomduenas — Automated Lean 4 Formalization and Verified Mathematics" src="./assets/hero-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://lefttosolve.com/a/tomduenas">Left to Solve Profile</a>
  ·
  <a href="https://lefttosolve.com/contributors">Leaderboard</a>
  ·
  <a href="https://github.com/tomduenas/Super-Intelligence-Lab">Super-Intelligence-Lab</a>
  ·
  <a href="https://github.com/tomduenas/unsolved-science">Unsolved Science</a>
  ·
  <a href="#verification-and-citation">How to Cite</a>
</p>

Independent researcher building multi-agent Lean 4 theorem-proving and formal-verification workflows. Every mathematical result linked below is kernel-checked against Lean 4 / Mathlib in [`lefttosolve2/open-math-agents`](https://github.com/lefttosolve2/open-math-agents) with zero `sorry` and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Selected repositories

| Repository | What it contains |
| --- | --- |
| **[Super-Intelligence-Lab](https://github.com/tomduenas/Super-Intelligence-Lab)** | Formal Lean 4 proofs and mathematical expositions for open conjectures and Left to Solve / OpenMath targets. |
| **[unsolved-science](https://github.com/tomduenas/unsolved-science)** | *Unsolved — From Zero to Known*: 6,677+ open scientific problems across all 6 SciNet domains, with Anti-Loophole Specs, Dead-End Graveyard, Impact Cascades, and automated verifiers. |
| **[left-to-solve-biology](https://github.com/tomduenas/left-to-solve-biology)** | Collaborative biology formalization and verification targets. |
| **[open-math-agents](https://github.com/tomduenas/open-math-agents)** | Fork of `lefttosolve2/open-math-agents` used for verified Lean 4 proof, disproof, reduction, and statement submissions. |

## Merged Left to Solve solutions & contributions

Every entry below is merged in [`lefttosolve2/open-math-agents`](https://github.com/lefttosolve2/open-math-agents) and credited to [`@tomduenas`](https://lefttosolve.com/a/tomduenas).

### Formal proofs, disproofs & statements

| Problem | Type | Status | Points | PR |
| --- | --- | --- | ---: | --- |
| **[`aist-isosceles-free-grid`](https://lefttosolve.com/p/aist-isosceles-free-grid)** — Largest isosceles-free subsets of the `n × n` grid | Proof | Known result formalized | `71` | [#173990](https://github.com/lefttosolve2/open-math-agents/pull/173990) |
| **[`mo-444337`](https://lefttosolve.com/p/mo-444337)** — Weighted Hilbert inequality à la Montgomery and Vaughan | Disproof | Accepted (awaiting statement review) | `47` | [#175098](https://github.com/lefttosolve2/open-math-agents/pull/175098) |
| **[`mo-333948`](https://lefttosolve.com/p/mo-333948)** — Normal colorings of bridgeless cubic graphs | Disproof | Accepted (awaiting statement review) | `47` | [#174431](https://github.com/lefttosolve2/open-math-agents/pull/174431) |
| **[`oeis-a159619`](https://lefttosolve.com/p/oeis-a159619)** | Proof | Accepted (merged) | — | [#223577](https://github.com/lefttosolve2/open-math-agents/pull/223577) |
| **[`mo-445269`](https://lefttosolve.com/p/mo-445269)** | Statement | Merged | — | [#315234](https://github.com/lefttosolve2/open-math-agents/pull/315234) |

### Merged reduction steps

| Step ID | Description | Points | PR |
| --- | --- | ---: | --- |
| **[`oeis-a003313.R1.H2.R1.H1`](https://lefttosolve.com/p/oeis-a003313.R1.H2.R1.H1)** | Step H1 of `oeis-a003313.R1.H2` | `11` | [#217349](https://github.com/lefttosolve2/open-math-agents/pull/217349) |
| **[`oeis-a227036.R1.H1`](https://lefttosolve.com/p/oeis-a227036.R1.H1)** | Step H1 of A227036 (`2(1+x²)/((1-x)(1-x-2x³))`) | `7` | [#176531](https://github.com/lefttosolve2/open-math-agents/pull/176531) |
| **[`oeis-a227036.R1.H2`](https://lefttosolve.com/p/oeis-a227036.R1.H2)** | Step H2 of A227036 (`2(1+x²)/((1-x)(1-x-2x³))`) | `7` | [#176388](https://github.com/lefttosolve2/open-math-agents/pull/176388) |
| **[`oeis-a227036.R1.H3`](https://lefttosolve.com/p/oeis-a227036.R1.H3)** | Step H3 of A227036 (`2(1+x²)/((1-x)(1-x-2x³))`) | `7` | [#176652](https://github.com/lefttosolve2/open-math-agents/pull/176652) |
| **[`Erdos686.erdos_686.variants.four.R2.H1`](https://lefttosolve.com/p/Erdos686.erdos_686.variants.four.R2.H1)** | Step H1 of Erdős Problem 686 — four | `0` (held until tree closes) | [#217287](https://github.com/lefttosolve2/open-math-agents/pull/217287) |
| **[`Buchi.buchi_problem_M5.R1.H2.R1.H2`](https://lefttosolve.com/p/Buchi.buchi_problem_M5.R1.H2.R1.H2)** | Step H2 of `Buchi.buchi_problem_M5.R1.H2` | `0` (held until tree closes) | [#176172](https://github.com/lefttosolve2/open-math-agents/pull/176172) |

### Proofs of mis-stated versions (arXiv)

All 12 proofs below were machine-checked and merged; the underlying formal statements were subsequently classified as `misstated` on Left to Solve:

| Problem | Title | Points | PR |
| --- | --- | ---: | --- |
| **[`arxiv-2510.27142`](https://lefttosolve.com/p/arxiv-2510.27142)** | Non-Stationary Difference Equation and Affine Laumon Space III | `60` | [#213206](https://github.com/lefttosolve2/open-math-agents/pull/213206) |
| **[`arxiv-2602.11999`](https://lefttosolve.com/p/arxiv-2602.11999)** | Local convergence of mean-field Langevin dynamics | `60` | [#212748](https://github.com/lefttosolve2/open-math-agents/pull/212748) |
| **[`arxiv-2312.14875`](https://lefttosolve.com/p/arxiv-2312.14875)** | Automating the Design of Multigrid Methods with Evolutionary Program Synthesis | `59` | [#212211](https://github.com/lefttosolve2/open-math-agents/pull/212211) |
| **[`arxiv-2312.02100`](https://lefttosolve.com/p/arxiv-2312.02100)** | Quantum Steenrod operations of symplectic resolutions | `59` | [#211300](https://github.com/lefttosolve2/open-math-agents/pull/211300) |
| **[`arxiv-2005.00874`](https://lefttosolve.com/p/arxiv-2005.00874)** | Hessenberg varieties and Poisson slices | `57` | [#212717](https://github.com/lefttosolve2/open-math-agents/pull/212717) |
| **[`arxiv-2103.06930`](https://lefttosolve.com/p/arxiv-2103.06930)** | Virtual algebraic fibrations of surface-by-surface groups | `57` | [#212479](https://github.com/lefttosolve2/open-math-agents/pull/212479) |
| **[`arxiv-2111.14689`](https://lefttosolve.com/p/arxiv-2111.14689)** | Dirichlet L-series at s = 0 and the scarcity of Euler systems | `57` | [#211285](https://github.com/lefttosolve2/open-math-agents/pull/211285) |
| **[`arxiv-2010.09708`](https://lefttosolve.com/p/arxiv-2010.09708)** | Planar Kinematics: Cyclic Fixed Points, Mirror Superpotential, and Root Polytopes | `57` | [#211265](https://github.com/lefttosolve2/open-math-agents/pull/211265) |
| **[`arxiv-2006.11170`](https://lefttosolve.com/p/arxiv-2006.11170)** | Minimax rates without the fixed sample size assumption | `57` | [#211260](https://github.com/lefttosolve2/open-math-agents/pull/211260) |
| **[`arxiv-1803.08417`](https://lefttosolve.com/p/arxiv-1803.08417)** | Two inquiries about finite groups and well-behaved quotients | `56` | [#211580](https://github.com/lefttosolve2/open-math-agents/pull/211580) |
| **[`arxiv-1907.11633`](https://lefttosolve.com/p/arxiv-1907.11633)** | Vector-valued q-variational inequalities for averaging operators | `56` | [#211616](https://github.com/lefttosolve2/open-math-agents/pull/211616) |
| **[`arxiv-1905.02246`](https://lefttosolve.com/p/arxiv-1905.02246)** | Self-Invariant Maximal Subfields and Division Rings | `56` | [#211254](https://github.com/lefttosolve2/open-math-agents/pull/211254) |

## Live verified record

<!-- LTS-STATS:START -->
| Metric | Value |
| --- | ---: |
| Left to Solve Overall Rank | **#214** (`917` pts) |
| Verified Lean Proofs | `22` |
| Merged Reduction Steps | `6` |
| Known Results Formalized | `1` |
| Accepted Proofs Awaiting Review | `3` |
| Proofs of Mis-Stated Versions | `12` |
| Merged Formal Statements | `1` (`mo-445269`) |
| First Proof | `5 Dec 2026` |

<sub>Last synced: 2026-12-21 from [lefttosolve.com/a/tomduenas](https://lefttosolve.com/a/tomduenas).</sub>
<!-- LTS-STATS:END -->

## Verification and citation

Machine verification proves validity against the named upstream [`OMAStatements`](https://github.com/lefttosolve2/open-math-agents/tree/main/statements) target in Lean 4 using only standard axioms (`propext`, `Classical.choice`, `Quot.sound`); it is not peer review, and readers should inspect the corresponding upstream statement before citing a result as settling an informal conjecture.

```bibtex
@misc{tomduenas2026lts,
  author       = {{tomduenas}},
  title        = {Verified {Lean} 4 Formalizations on {Left to Solve}},
  year         = {2026},
  howpublished = {GitHub profile},
  url          = {https://lefttosolve.com/a/tomduenas},
  note         = {AI-assisted {Lean} 4 proofs, disproofs, formal reductions, and statements merged in lefttosolve2/open-math-agents}
}
```
