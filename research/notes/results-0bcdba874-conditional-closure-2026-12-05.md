# Conditional closure of the X³ correlation gap (L-goldbach-cut-0bcdba874af5d18083535dda) — verified reduction chain and reusable modules

*Prepared 2026-12-05. Descriptive report only: no gap-application proof source is included. All results below were verified locally under the pinned toolchain (Lean `4.36.0`, Mathlib `fc4f59e577`) with `lake build` exit code 0 and `#print axioms` restricted to `propext, Classical.choice, Quot.sound`.*

## 1. Target and current logical status

The task theorem `Conjectures.Cuts.Task0bcdba874af5d18083535dda` asks: for every real polynomial `P` with `deg P ≥ 3`, there is `x5 > 0` such that for all `x6 ≥ 2`, all `s ⊆ [1, x6]` and **every** `x3 > 0`,

`|disjointPairs P s| ≤ x5 · x6^x3 · |s|³`.

Verified unconditional coverage to date:

| Region | Status | Module |
|---|---|---|
| all `P`, `x3 > 1` | **closed unconditionally** | `ScratchAssembled.task0bcdba874_x3gt1` |
| `P = X³`, all `x3 > 0`, sparse `|s| ≤ x6^(2x3/3)` | **closed** | `ScratchSparse.task0bcdba874_sparse` |
| `P = X³`, `x3 > 1`, full windows | closed | `ScratchEnergy3.task0bcdba874_X3_x3gt1` |
| `P = X³`, `0 < x3 ≤ 1`, all `s` | **OPEN — the residual gate** | reduced below |
| general `P`, `0 < x3 ≤ 1` | open | no verified route |

## 2. The verified conditional chain (bridge)

Two independent sufficient hypotheses now reduce the residual gate to one line each; both bridges are fully machine-verified:

```
hCorrShifted(A)  ⟺  hSS  ⟹  hOff  ⟹  task(X³, ∀ x3 > 0)        (R18B + R19)
hE(κ) for every κ > 0  ⟹  hOff  ⟹  task(X³, ∀ x3 > 0)           (R20)
```

- `HSS.hSS` (module `Conjectures.Cuts.ScratchHSS`, archived #37): `∃ A K0 ∀ N s δ≠0: |offDiagSol s δ| ≤ τ(|4δ|)^A · K0 · |s|` — pointwise fibre bound with divisor-weighted constant.
- `ExcSet` lane (module `Conjectures.Cuts.ScratchExcSet`, archived #42): `hE κ := ∃ C>0 ∀ N s Δ: Σ_{δ∈Δ} |offDiagSol s δ|² ≤ C·N^κ`. Verified content includes the exact gate `gate_except_exceptions` (exceptional-δ counting via second moment), `hE_window_iff`, monotonicity/max fusion, `fibre_pointwise` (needs `0 ≤ κ`), the unconditional `hE 8`, the conditional ladder `hE 2n ⟹ hE 2n+4` (`hE_two_mul`, hence `hE 2 ⟹ hE 6`), the sign symmetry `|offDiagSol s (−δ)| = |offDiagSol s δ|`, and the closure `task0bcdba874_X3_all_x3_of_hE`. Honest vacuity accounting is part of the deliverable: `excExp 6 η = 3` for `η ≤ 1/2` and `excExp 8 η = 3` for `η ≤ 3/2`, i.e. the currently reachable exponents do **not** yet violate the trivial plateau — the lane is an interface, not a proof of `hE`.
- `HCorr` lane (module `Conjectures.Cuts.ScratchHCorr`, archived #41): the shifted shared-divisor correlation hypothesis

  `hCorrShifted(A) := ∃ C>0 ∀ N≥1 ∀ s ⊆ [1,N] ∀ δ≠0: Σ_{u,v∈[2,2N³], u−v=δ} r_s(u) r_s(v) τ(gcd(u,v)) ≤ C · τ(|δ|)^A · |s|`,

  where `r_s(u)` = number of representations `u = a³+b³`, `a,b ∈ s`. Verified: forward bridge `offDiagSol_le_corr`, `hCorrShifted(A) ⟹ hSS`, `hCorrSaving ⟺ hSS` (so the correlation form adds interface value, not logical strength), and two anti-pattern theorems that pin the *correct* shape: the free-grid variant is **false** (`not_hCorrShiftedPlain`) while the mass-normalized uniform variant is **vacuously true** (`hCorrShiftedFor_one`) — any claimed proof must live exactly in the `|s|`-normalized form.

- Full closure composition `task0bcdba874_X3_all_x3_of_hCorr` / `..._of_hE` routes through the verified `HSS.task0bcdba874_X3_all_x3_of_hSS` ⟹ `ScratchX3Layer.task0bcdba874_X3_all_x3_of_offDiagWeighted`.

**What this does not mean.** The chain is one-way: the residual gate could hold while `hSS` fails. Proving `hCorrShifted(A)` (equivalently `hSS`) is the genuine open arithmetic problem — a *shifted taxicab concentration* statement. Best published shifted-divisor technology (Paredes–Sasyk exponent ≈ 2.155) is weaker than needed (N^{1+η}); elementary routes below `N^{2+η}` were proven dead (congruence-switch absorption, `ScratchCubicResidue` checkpoint; τ-route, `ScratchShiftedX3c`). Numerical evidence supports `A = 1` (max-ratio `0.43 → 0.12` decreasing in `N`, dense and sparse regimes). The Motohashi spectral route to such correlations is formalization-dead: the required GL(2) spectral tower is absent from Mathlib.

## 3. Reusable, task-agnostic results (the importable archive)

44 archived result slots in `verified-0bcdba874/` (63 files: modules, checkpoints and the verification logs of each round; every module compiles standalone under the pinned toolchain with clean axioms). That directory is held **locally** in this research workspace (it is not part of this repository and is not pushed here, for the pre-acceptance confidentiality split described in §1/§2); the two `Conjectures.Goldbach.*` modules listed below are the parts already submitted as PRs. Highlights outside the gap application:

- `Conjectures.Goldbach.DivisorsSubpoly` (PR **#8109**): Wigert–Ramanujan `∀ε>0 ∃C ∀n: τ(n) ≤ C·n^ε` — first Lean formalization.
- `Conjectures.Goldbach.CubicEnergyNegatives` (PR **#8113**): `¬hEnergy` for **every** integer cubic, via a parametric four-form constant identity and odd-symmetry families; also refutes `hR3Subpoly` for `X³` (taxicab multiplicity).
- `Eisen` / `EisenEuclid` / `EisenGcd` / `EisenFactor` / `EisenUnits` (#35/#38/#40/#43/#44): ℤ[ω] from scratch — Euclidean division with strict norm decrease, gcd + Bézout, **Euclid's lemma for irreducibles**, **irreducible-factor existence** (every nonzero element has an irreducible divisor or is a unit; iterated: factorization into irreducibles times a unit), the **full unit group** (`{±1, ±ω, ±(1+ω)}`, classified via the six solutions of `a² − ab + b² = 1`), and **concrete factorisations** (`(1−ω)² = −3ω`, `3 = (1−ω)(1+ω)(1−ω)`, so `1−ω` is irreducible and 3 is reducible in ℤ[ω]) — an ℤ[ω] factorization toolkit absent from Mathlib at this pin.
- `HSS` (#37), `ExcSet` (#42), `HCorr` (#41): the bridge chain and its hypotheses as importable interfaces.
- `ScratchTau` (`divisors_subpoly`), `ScratchShiftedX3b/c` (plateau `N^{2+η}`, two independent routes; general `lineSol` API), `ScratchX3Conc/Diagonal/Layer` (τ-split, discriminant bijection, final gated form), `ScratchX3Avg` (third plateau route), `ScratchCubicResidue` (cube-bijection mod 3, negative congruence-absorption argument).
- Catalogue registration PR **#8130** (green, awaiting maintainer merge).

## 4. What would close the gap

1. **Prove `hCorrShifted(A)` for some `A`** (≡ `hSS`): shifted concentration of cube-sum representations; any `τ(|δ|)^A·|s|` bound feeds the verified chain mechanically.
2. Or prove `hE κ` for **every** `κ > 0` (`ExcSet.hE_impl_hOff` closes the chain): `hE_window_iff` reduces this to a finite δ-window of length `4N³+1`; the ladder `hE 2n ⟹ hE 2n+4` (`hE_two_mul`), `hE 2 ⟹ hE 6`, and the unconditional `hE 8` are the current formal footholds, and `excExp_*_vacuous` records exactly why they do not yet bite.
3. General `P` at `x3 ≤ 1` additionally needs a transfer from `X³`-type fibre structure (no verified route yet; expected easier than `X³` by heuristic randomization of coincidences).

## 5. Remaining propositions that look worth verifying (in cost/effect order)

| # | Proposition | Why it is plausible | What is already in hand | Est. cost |
|---|---|---|---|---|
| V1 | **Uniqueness half of the ℤ[ω] UFD tail** (`unique_factorE`: factorisation into irreducibles is unique up to units and order) | Classical theorem, and the standard Euclid-lemma induction is fully elementary | `EisenFactor.exists_factor_unit` (#43, existence), `EisenGcd.irreducible_dvd` (#40, irreducible ⇒ prime), `EisenUnits.norm_eq_one_cases` (units = 6-element group, needed for the "up to units" clause) | ~300–500 lines, mechanical (list-permutation bookkeeping is the only real work) |
| V2 | **Eisenstein divisor bound** `#{(a,b) ∈ ℤ² : a³ + b³ = m} ≤ C·τ(m)^A` via unique factorisation in ℤ[ω] | This is the classical Euler–Eisenstein count; it is the *only* elementary route that improves the plateau's logarithmic factor (`N²·(log N)^{O(1)}` instead of `N^{2+η}`) | `Eisen.euler_factor`, `EisenUFD.rep2_cubes_le_twoTau` (the unconditional `r₂(v) ≤ 2τ(v)` already verified), V1 for the full strength | ~400–700 lines, depends on V1 |
| V3 | **`hCorrShifted(A) ⟹ hSS` at the *same* exponent `A`** (currently proved in the `∃A` form) | Definitionally close: the `τ(gcd)` bound only needs `τ(|4δ|)^A` vs `τ(|δ|)^A` conversion | `HCorr.tau4_le_four_tau`, `tau_le_tau4` (#41) | ~50–100 lines |
| V4 | **`¬hEnergy P` for every `deg P ≥ 3`** (extends the verified cubic case) | The coefficient-matching / odd-symmetry method works for every cubic; higher degrees need one more parametric family per degree class | `ScratchNotEnergyAll.cubic_family_identity`, `ScratchCubicAll.not_hEnergy_cubic` (#33) | unknown; **negative result — closes zero of the target region** (platform hygiene value only) |
| V5 | **`hLD(θ)` / `hHeckeCorr` (gate3 distance-1 hypotheses)** as alternative sufficient inputs | Each would give a *second* route to `hSS`, useful if one shape turns out easier analytically | none formalised; both need their own bridge (~200–400 lines each) before any arithmetic work starts, and neither is known true | speculative |
| V6 | **X⁵ fixed-`P` negative energy** | Would extend the `¬hEnergy` narrative to the next monomial | no known parametric `a⁵+b⁵=c⁵+d⁵` family (the reflection family degenerates) | **do not dispatch** — no known attack |
| — | **Motohashi-type spectral evaluation of the shifted correlation** | Analytically the natural tool for `hCorrShifted` | nothing | **formalisation-dead**: the whole GL(2) spectral tower (Kuznetsov, functional equation, fourth moment) is absent from Mathlib; multi-year project |

**Explicitly not worth chasing** (verified dead ends, recorded so the effort is not repeated): congruence-switch absorption below `N^{2+η}` (`ScratchCubicResidue` — the linear term `3(m₁n₁−m₂n₂)` absorbs the cubic-residue condition, and `ρ(d) ≤ d^{1−c}` is false since `ρ_0(8) = 24`); the naive `τ ≤ 2√k` route (gives `N^{3.5}`); empty-layer/T-value-set concentration (the number of distinct `T`-values grows like `N²`, so no layer sparsity); the free-grid (un-normalised) form of `hCorrShifted`, refuted in `HCorr.not_hCorrShiftedPlain`; the `max 1 (t·t) ≤ t · max 1 t` absorption step, false at `t = 0`; `ShiftedConstX3` (constant shifted slice), refuted in `ScratchShiftedX3`.

*All statement-level files can be shared on request; they are withheld here to respect the platform's pre-acceptance confidentiality rules for gap-application proofs.*
