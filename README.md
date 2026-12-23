# A kernel-checked verification of the Jacobian-conjecture counterexample

Independent formal verification, in **Lean 4 + mathlib**, of the two central
algebraic claims of the counterexample announced 2026-07-20 by Levent Alpöge
(crediting Akhil Mathew and the Fable model) — preprint *"A Counterexample to
the Jacobian Conjecture"*, Theorem 3.1.

The map `F = (P, Q, R) : 𝔸³ → 𝔸³`, exactly as published:

```
P = (1 + xy)³·z + y²·(1 + xy)·(4 + 3xy)
Q = y + 3x·(1 + xy)²·z + 3x·y²·(4 + 3xy)
R = 2x − 3x²·y − x³·z
```

## What is verified (fully kernel-checked; no `sorry`, no `native_decide`)

- **`Keller.jacobian_det`** — the formal Jacobian determinant
  `det (∂Fᵢ/∂xⱼ) = −2` as an identity in `MvPolynomial (Fin 3) ℚ`
  (formal `pderiv` partials through `Matrix.det_fin_three`).
- **`Keller.eval_point0/1/2`, `Keller.points_pairwise_distinct`** — three
  distinct points of the fiber over (−1/4, 0, 0) of the preprint's Theorem 3.1:
  `F(0, 0, −1/4) = F(1, −3/2, 13/2) = F(−1, 3/2, 13/2) = (−1/4, 0, 0)`,
  with the three points pairwise distinct.
- **`Keller.keller_not_injective`**, **`Keller.keller_not_injective_C`** —
  non-injectivity of the induced maps on `ℚ³` and on `ℂ³`.
- **`Keller.jacobian_conjecture_counterexample`** — the headline conjunction:
  constant nonzero formal Jacobian ∧ not injective.

Consequences (standard algebra; not formalized here):

- Since every coefficient is rational, the determinant identity holds over
  every field of characteristic zero.
- The map is a Keller map that is not a polynomial automorphism, so the
  Jacobian conjecture fails in dimension 3.

**Axioms:** no theorem depends on an axiom beyond
`[propext, Classical.choice, Quot.sound]`; check with
`#print axioms Keller.jacobian_conjecture_counterexample`.

## What is NOT verified here

The preprint's global-geometry sections (the incidence variety, fiber
classification), the properness/behaviour-at-infinity analysis, and the
stabilization to dimensions `n > 3`. This artifact certifies precisely the
algebraic content of Theorem 3.1.

## Relation to other formalizations

[google-deepmind/formal-conjectures#4474](https://github.com/google-deepmind/formal-conjectures/pull/4474)
(P. Lezeau and reviewers, merged 2026-07-26) formalizes the same map, proves
`det = −2` over every field, and disproves that repository's formal statement
of the Jacobian conjecture over every field of characteristic zero. (An interim
version of that PR used a rescaled map with `det = 1`; this section described
it when written on 2026-07-21.) This file checks the identity over ℚ and the
collision over ℚ and ℂ, and states no Jacobian-conjecture predicate of its own.

## Build (reproducible)

With [elan](https://github.com/leanprover/elan) installed, in this directory:

```sh
lake exe cache get   # fetch the mathlib build cache
lake build           # kernel-checks everything
```

Pinned: `leanprover/lean4:v4.32.0-rc1`; mathlib
`360da6fa66c1273b76b6b2d8c5666fd5ac2e3b56`.

## Checked on a hosted machine

A [workflow](.github/workflows/lean.yml) repeats the check on each push to `master` and on each pull request, so that
a reader can see it pass without a build of their own. [The run of 2026-12-23](https://github.com/jyh/jacobian-verify/actions/runs/51440144707),
at `cd03f507`:

- builds the file from its source;
- asks for the axioms of **every** declaration of the compiled file, 30 in all, and finds none beyond
  `propext`, `Classical.choice` and `Quot.sound`;
- gives each of the 30 to Lean's kernel a second time, which takes them all;
- gives the 10 public theorems of `JacobianVerify.lean` (the eleventh is private, and one of the ten uses it)
  and all that they use, 16,906 declarations, to [nanoda](https://github.com/ammkrn/nanoda_lib), a checker for Lean's proofs that others wrote, in Rust,
  which takes them all on those three axioms alone.

Each of the last three checks above must first refuse faults that were planted for it. None of them says that a statement
means what a reader takes it to mean. Lean's own kernel believes mathlib's compiled files here, and nanoda reads a copy
of the proofs that [lean4export](https://github.com/leanprover/lean4export) writes from the compiled files, and believes that copy.

## Credits

The mathematics is due to the preprint's authors (Alpöge–Mathew–Fable,
2026-07-20). This verification: Jason Hickey (with Claude).
The author thanks Katherine Schlitz for bringing the announcement to his
attention.
License: Apache-2.0.
