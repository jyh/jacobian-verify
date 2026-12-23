# A kernel-checked verification of the Jacobian-conjecture counterexample

Formal verification, in **Lean 4 + mathlib**, of the two central algebraic
claims about the counterexample that Levent Alpöge announced on 2026-07-20
([post](https://x.com/__alpoge__/status/2079028340955197566)). The post thanks
"akhil" for asking about the conjecture and "fable" for the work. The
[Isabelle entry](https://isa-afp.org/entries/Jacobian_Counterexample.html)
names them as Akhil Mathew and the AI system Claude Fable; the note below, as
Akhil Mathew and Fable. The statement checked is Theorem 3.1 of that note, an
unsigned one about the map,
[*A Counterexample to the Jacobian Conjecture*](https://ulam.ai/research/jacobian.pdf)
(July 20, 2026).

The map `F = (P, Q, R) : 𝔸³ → 𝔸³`, exactly as in the post and in the note:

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
  distinct points of the fiber over (−1/4, 0, 0) of the note's Theorem 3.1:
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
  Jacobian conjecture fails in dimension 3. This map does not settle the
  two-dimensional case, which is still open as of 2026-12-22.

**Axioms:** no theorem depends on an axiom beyond
`[propext, Classical.choice, Quot.sound]`. To check, in a file that starts with
`import JacobianVerify`, use `#print axioms` on
`Keller.jacobian_conjecture_counterexample`, `Keller.eval_point2`,
`Keller.points_pairwise_distinct` and `Keller.keller_not_injective_C`; every
other theorem of the file is used by one of these four.

## What is NOT verified here

The note's global-geometry sections (the incidence variety, fiber
classification), the properness/behaviour-at-infinity analysis, the version with
determinant 1 (Corollary 3.2), the families of Section 5, and the stabilization
to dimensions `n > 3`. `JacobianVerify.lean` certifies the determinant identity and the
three-point collision of Theorem 3.1 over ℚ, and non-injectivity over ℂ.

## Relation to other formalizations

Among other formalizations:

- [google-deepmind/formal-conjectures#4474](https://github.com/google-deepmind/formal-conjectures/pull/4474)
  (P. Lezeau and reviewers, merged 2026-07-26) formalizes the same map, proves
  `det = −2`, and disproves that repository's formal statement of the Jacobian
  conjecture over every field of characteristic zero.
  [#4635](https://github.com/google-deepmind/formal-conjectures/pull/4635)
  (merged 2026-07-28) extends the disproof to every nontrivial commutative ring,
  through a rescaled map with `det = 1`, and states the two-variable case as open.
- An [entry in the Isabelle Archive of Formal Proofs](https://isa-afp.org/entries/Jacobian_Counterexample.html)
  verifies the same map in another prover.

`JacobianVerify.lean` checks the identity over ℚ and the collision over ℚ and ℂ,
and states no Jacobian-conjecture predicate of its own.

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

The counterexample is due to Levent Alpöge (announced 2026-07-20), who thanks
"akhil" and "fable": Akhil Mathew and Claude Fable, as the Isabelle entry names
them. The theorem number and the geometry named above
are those of the unsigned note. An earlier version of this page said that the
three were the note's authors; the note does not say who wrote it. This verification:
Jason Hickey (with Claude). The map was found with a Claude model and
`JacobianVerify.lean` was written with Claude, so the two are not independent in origin; the
verification rests on the Lean kernel.
The author thanks Katherine Schlitz for bringing the announcement to his
attention.
License: Apache-2.0.
