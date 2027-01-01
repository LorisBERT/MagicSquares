# 🚧 WORK IN PROGRESS 🚧

> **This repository is being published step by step.** Files are still being added and reviewed. The statements below are summaries; the papers, computations, Lean sources and data will appear in the folders indicated. Until then, please treat every entry on this page as a pointer to material that is not yet online.

# Magic squares

Research on open problems about magic squares:
- squares of squares, cubes and higher powers
- multiplicative and additive-multiplicative squares
- multimagic squares, cubes and hypercubes
- perfect magic hypercubes

**Author:** Loris Bert  
**Assisted by:** Opus 5.5 (Anthropic), Gemini Neon (Google)

## Repository architecture

```
MagicSquares/
├── README.md                       this page
├── LICENSE                         Apache License 2.0 (code and Lean)
├── LICENSES/                       full licence texts: Apache-2.0, CC-BY-4.0
├── lean/                           shared Lean 4 + Mathlib project used by several topic folders
├── squares-of-squares-3x3/         the 3×3 magic square of squares
├── squares-of-cubes/               magic squares of cubes; partial results on C. Boyer's open prize enigmas #2, #3, #4, #4a (none solved)
├── multiplicative/                 multiplicative magic squares and cubes
├── multimagic/                     multimagic squares, cubes, hypercubes and series
├── perfect-hypercubes-schroeppel/  Schroeppel's centre theorem for perfect magic hypercubes
├── additive-multiplicative/        additive-multiplicative magic squares of orders 5 and 6
├── squares-of-4th-powers/          magic squares of fourth powers
├── squares-of-5th-powers/          magic squares of fifth powers
└── squares-of-6th-powers/          magic squares of sixth powers
```

Every topic folder follows the same pattern (not every folder has every part):

```
<topic>/
  README.md       one-screen summary: the problem, the bottom line, the main results, how to check them
  results.yaml    machine-readable index of every result: status, novelty, credits, paper, Lean, computations
  papers/         one folder per paper (LaTeX source, compiled PDF, README)
  computations/   one folder per computational claim, with a README, a smoke test and the full commands
  docs/           overview, results table, prior art, methodology, errata, dead ends, open problems, reproducing
  archive/        internal research and referee reports, lightly cleaned, with an index
  lean/           a self-contained Lean 4 project, where the folder has one
```

## Summary of results

Each result carries exactly one status, copied from the folder's `results.yaml`. The paper column gives the planned location; none of these folders is online yet (coming soon).

**Status legend:** 
- FORMAL = proved in Lean 4 + Mathlib, kernel-checked
- PROVED = written proof checked line by line by at least one independent AI referee (not peer review)
- PROVED+CERT = as PROVED, relying on computer certificates re-run by an independent implementation
- COMPUTATIONAL = exhaustive or certified computation, re-checked by a second implementation or by a referee
- UNREFEREED = complete argument or single-implementation computation, not refereed or re-checked (a claim, not a result)
- EVIDENCE = numerical data, not a theorem
- novelty KNOWN = an object or result of the same kind was public before ours (ours is a later, independent one)


### The 3×3 magic square of squares (`squares-of-squares-3x3/`)

The problem (LaBar 1984; Gardner 1996) remains open: no such square was found, and non-existence is not proved. A "slice" fixes the ratio y/z of the two corner offsets; its height is the larger of numerator and denominator.

| Result | Status | Paper |
|---|---|---|
| Every magic square of squares lies on a slice of height > 400 (no hypothesis) | FORMAL | `squares-of-squares-3x3/papers/B-lean/` |
| No magic square of squares on any slice of height ≤ 9000 (24,621,516 slices) | COMPUTATIONAL | `squares-of-squares-3x3/papers/O-overview/` |
| Rank one of a suitable elliptic quotient empties the slice on a set of slopes of density one (ineffective) | PROVED+CERT | `squares-of-squares-3x3/papers/A-rank-one/` |
| Rank one of a suitable elliptic quotient empties the slice on a set of slopes of lower density ≥ 1 − 1.51·10⁻⁴⁸ | PROVED+CERT | `squares-of-squares-3x3/papers/A-rank-one/` |
| No primitive magic square of squares has centre e² with e = pᵃqᵇrᶜ (p, q, r distinct primes) and a + b + c ≤ 6, nor with e = p⁵qr or e = p⁶qr | PROVED+CERT | `squares-of-squares-3x3/papers/C-centre/` |
| Every magic square of squares has centre root e ≥ 32,045 | PROVED+CERT | `squares-of-squares-3x3/papers/O-overview/` |
| At least a constant times X²/(log X)³ slices of height ≤ X contain no magic square of squares | PROVED | `squares-of-squares-3x3/papers/D-analytic/` |

### Magic squares of cubes and the prize enigmas (`squares-of-cubes/`)

No enigma is solved. In the Enigma #4 rows, a conic on the variety of 4×4 magic squares of cubes is *admissible* if at its general point no entry is zero and no two entries are equal or opposite; a magic square of distinct positive cubes would be such a point. Credits: C. Boyer (multimagie.com: the problems and the catalogue of prior results), A. Ripatti, S. Miquel, T. Shirakawa, N. Rouanet, L. Morgenstern and others, as listed in the folder.

| Result | Status | Paper |
|---|---|---|
| No 7×7 magic square of distinct positive cubes with magic sum 550,000 ≤ S < 601,327 (exhaustive search) | COMPUTATIONAL | `squares-of-cubes/papers/cubes/` |
| No 7×7 magic square of distinct positive cubes with magic sum S < 550,000 (exhaustive search; an independent confirmation of the bound announced by A. Ripatti in June 2023; each value computed once, second codes on samples only) | COMPUTATIONAL; novelty KNOWN | `squares-of-cubes/papers/cubes/` |
| 601,327 (A. Ripatti's square) is the least magic sum of a 7×7 magic square of distinct positive cubes (the two searches above) | COMPUTATIONAL | `squares-of-cubes/papers/cubes/` |
| Enigma #4a: no 5×5 magic square of distinct positive cubes with magic sum S < 2.2·10⁹ (one production run) | UNREFEREED | `squares-of-cubes/papers/cubes/` |
| Enigma #4: no 4×4 magic square of distinct positive cubes with all roots ≤ 533 (informal searches by L. Morgenstern went much further) | FORMAL | `squares-of-cubes/papers/cubes/` |
| Enigma #4: no congruence obstruction and no real-inequality obstruction | FORMAL | `squares-of-cubes/papers/cubes/` |
| Enigma #4: every resolution of the solution variety is of general type | PROVED | `squares-of-cubes/papers/enigmas/` |
| Enigma #4: an admissible conic on the variety of 4×4 magic squares of cubes, over a totally complex field of degree 24 | PROVED+CERT | `squares-of-cubes/papers/enigmas/` |
| Enigma #4: a second, inequivalent admissible conic, with no point at which all cubes are real | PROVED+CERT | `squares-of-cubes/papers/enigmas/` |
| Enigma #4: on a subsystem S1 of six identities, no admissible conic has an identity of the degenerate type (P); this excludes 55 of the 93 patterns | PROVED+CERT | `squares-of-cubes/papers/enigmas/` |
| Enigma #4: on S1, the 26 patterns without identity of type (P) outside the list {0, 2, 9, 12, 13, 16, 21, 30, 31, 34, 36, 37} carry no admissible conic | PROVED+CERT | `squares-of-cubes/papers/enigmas/` |
| Enigma #4: each of these 12 patterns carries an exact admissible conic on S1 (over number fields of degree 2 to 180), so the patterns of admissible conics on S1 are exactly these 12 | PROVED+CERT | `squares-of-cubes/papers/enigmas/` |
| Enigma #2: 15 bimagic lines plus a bimagic anti-diagonal force a repeated entry | FORMAL | `squares-of-cubes/papers/enigmas/` |
| Enigma #3: a 3×3 semi-magic square of distinct nonzero cubes has no magic diagonal, main or broken | PROVED | `squares-of-cubes/papers/enigmas/` |
| An order-4 magic cube of 64 distinct squares (largest root 2718; a cube of squares, kept in the same folder) | FORMAL | `squares-of-cubes/papers/cubes/` |

Enigma #4 remains open: neither conic on the variety yields a real or an integer magic square of cubes, and the conics on the subsystem are not known to extend to the variety.

### Multiplicative magic squares and cubes (`multiplicative/`)

MaxNb is the largest entry of the square (or cube). Credits: C. Boyer (the problems), T. Shirakawa, M. Quist, O. Lanzi, L. Pebody and others, as listed in the folder.

| Result | Status | Paper |
|---|---|---|
| Order 8: least MaxNb is 117 (T. Shirakawa's square, now proved optimal) | FORMAL | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 9: least MaxNb is 153 (T. Shirakawa's square, now proved optimal) | FORMAL | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 10: least MaxNb is 190 (new square; best known before: 290) | FORMAL | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 11: least MaxNb is 231 (new square; best known before: 238) | FORMAL | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 12: least MaxNb is 276 (T. Shirakawa's square, now proved optimal) | FORMAL | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 13: least MaxNb is 350 (T. Shirakawa's square, now proved optimal) | FORMAL | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 14: least MaxNb is 406 (T. Shirakawa's square, now proved optimal) | FORMAL | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 15: least MaxNb is 465 (T. Shirakawa's square, now proved optimal) | FORMAL | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 16: least MaxNb is 540 (new square; best known before: 848) | FORMAL | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 17: least MaxNb is 627 (T. Shirakawa's square, now proved optimal) | FORMAL | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 18: least MaxNb is 702 (new square; best known before: 5848) | FORMAL | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 19: least MaxNb is 779 (T. Shirakawa's square, now proved optimal) | FORMAL | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 20: least MaxNb is 860 (two new squares; best known before: 1743) | FORMAL | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 10: least magic product ≈ 4.86·10¹⁶ (best known before: ≈ 2.78·10¹⁷) | FORMAL | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 11: least magic product ≈ 2.24·10¹⁹ (best known before: ≈ 4.68·10¹⁹) | PROVED+CERT | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 12: least magic product ≈ 1.04·10²² (best known before: ≈ 3.23·10²²) | PROVED+CERT | `multiplicative/papers/A-smallest-maxnb-products/` |
| Order 13: least magic product ≈ 5.81·10²⁴ (best known before: ≈ 1.76·10²⁵) | PROVED+CERT | `multiplicative/papers/A-smallest-maxnb-products/` |
| Pandiagonal 6×6: least MaxNb is 300 (best known before: 1800) | PROVED+CERT | `multiplicative/papers/B-pandiagonal-cube/` |
| Pandiagonal 7×7: least MaxNb is 96 (best known before: 119) | PROVED+CERT | `multiplicative/papers/B-pandiagonal-cube/` |
| A pandiagonal 7×7 square with product ≈ 5.45·10⁹ (best known before: ≈ 8.82·10⁹) | COMPUTATIONAL | `multiplicative/papers/B-pandiagonal-cube/` |
| Order-4 multiplicative magic cube: two cubes with MaxNb 260 (best known before: 351, T. Shirakawa) | FORMAL | `multiplicative/papers/B-pandiagonal-cube/` |
| Order-4 multiplicative magic cube: least MaxNb is 260 (lower bound known before: 221, M. Quist) | COMPUTATIONAL | `multiplicative/papers/B-pandiagonal-cube/` |

### Multimagic squares, cubes, hypercubes and series (`multimagic/`)

Credits: C. Boyer (multimagie.com: the questions and the listed objects) and the authors credited in the folder.

| Result | Status | Paper |
|---|---|---|
| A normal hexamagic square of order 2048 (listed before: 4096) | COMPUTATIONAL | `multimagic/papers/A-linear-multimagic/` |
| A bimagic tesseract of order 27 (listed before: 32) | COMPUTATIONAL | `multimagic/papers/A-linear-multimagic/` |
| A perfect bimagic tesseract of order 32 (listed before: 256) | COMPUTATIONAL | `multimagic/papers/A-linear-multimagic/` |
| A trimagic tesseract of order 128 (listed before: 243) | COMPUTATIONAL | `multimagic/papers/A-linear-multimagic/` |
| A trimagic and perfect bimagic tesseract of order 128 (listed before: 256) | COMPUTATIONAL | `multimagic/papers/A-linear-multimagic/` |
| Bimagic hypercubes of dimensions 5 and 6, order 32 (to our knowledge the first known; unpublished examples cannot be excluded) | COMPUTATIONAL | `multimagic/papers/A-linear-multimagic/` |
| No normal 7×7 bimagic square, not even a semi-bimagic one (formalises C. Boyer's 2001 parity reduction) | FORMAL | `multimagic/papers/B-bimagic7/` |
| No tetramagic square of order 27 (M. Quist's 2008 argument for order 17, applied to 27) | PROVED | `multimagic/papers/A-linear-multimagic/` |
| No pandiagonal bimagic square when 3 divides the order exactly once | FORMAL | `multimagic/papers/A-linear-multimagic/` |
| No hexamagic series of order 45 | PROVED+CERT | `multimagic/papers/C-series/` |

### Schroeppel's centre theorem (`perfect-hypercubes-schroeppel/`)

Boyer's Open problem 10, after R. Schroeppel (1976), whose averaging argument the proof extends.

| Result | Status | Paper |
|---|---|---|
| For every k and every dimension d ≥ k+1, the centre of a perfect magic hypercube of order 2k+1 is the average entry | FORMAL | `perfect-hypercubes-schroeppel/papers/schroeppel/` |
| The bound d ≥ k+1 is sharp (real arrays) | FORMAL | `perfect-hypercubes-schroeppel/papers/schroeppel/` |
| No perfect magic hypercube of order 2k+1 with distinct entries in dimension ≥ k+2 | FORMAL | `perfect-hypercubes-schroeppel/papers/schroeppel/` |

### Additive-multiplicative magic squares (`additive-multiplicative/`)

Boyer's enigmas #6 and #6a remain open: no 5×5 or 6×6 square was found, and there is no impossibility proof.

| Result | Status | Paper |
|---|---|---|
| A 5×5 add-mult magic square is neither additively nor multiplicatively pandiagonal | PROVED | `additive-multiplicative/papers/A-structure/` |
| The diagonal Graeco-Latin route to a 5×5 add-mult magic square is closed | FORMAL | `additive-multiplicative/papers/A-structure/` |
| Real add-mult magic squares with distinct positive entries exist for n = 5 and n = 6 | FORMAL | `additive-multiplicative/papers/A-structure/` |

### Magic squares of fourth, fifth and sixth powers (`squares-of-4th-powers/`, `squares-of-5th-powers/`, `squares-of-6th-powers/`)

C. Dzoba's 11×11 magic square of fourth powers and his 18×18 and 19×19 magic squares of fifth powers were public before ours; ours are later, independent constructions. C. Dzoba has since found smaller magic squares (January 2027): 10×10 of fourth powers, 17×17 of fifth powers and 21×21 of sixth powers, and also 29×29, 42×42, 62×62, 144×144, 168×168 and 180×180 squares of seventh to twelfth powers. None of our squares of powers is the smallest known.

| Result | Status | Paper |
|---|---|---|
| An 11×11 magic square of fourth powers of distinct positive integers (largest root 252; a later, independent construction after C. Dzoba's 11×11) | FORMAL; novelty KNOWN | `squares-of-4th-powers/papers/P-eleven/` |
| An 11×11 semi-magic square of fourth powers with largest root 163 (smaller entries than C. Dzoba's 11×11) | COMPUTATIONAL; novelty KNOWN | `squares-of-4th-powers/papers/P-eleven/` |
| An 18×18 magic square of fifth powers of distinct positive integers (largest root 459; a later, independent construction after C. Dzoba's 18×18) | COMPUTATIONAL; novelty KNOWN | write-up in `squares-of-5th-powers/docs/` |
| A 19×19 magic square of fifth powers of distinct positive integers (largest root 450; a later, independent construction after C. Dzoba's 19×19) | COMPUTATIONAL; novelty KNOWN | write-up in `squares-of-5th-powers/docs/` |
| A 28×28 magic square of sixth powers of distinct positive integers (largest root 1234; when found on 27 Dec 2026, smaller than the public examples we knew of, C. Dzoba's 32×32 and T. Shirakawa's 48×48; C. Dzoba has since found a 21×21) | COMPUTATIONAL | write-up in `squares-of-6th-powers/docs/` |

### Shared Lean project (`lean/`)

A Lean 4 + Mathlib project used by several topic folders.
Published results of other mathematicians enter as explicit, named hypotheses (a few as registered axioms, listed in an axiom audit); the statements were reviewed for faithfulness by AI agents.
Several topic folders also have a Lean project of their own in `<topic>/lean/`.

## Licences

- **Code, scripts and Lean sources:** Apache License 2.0 ([LICENSE](LICENSE), also [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt)).
- **Papers, documentation, data and certificates:** Creative Commons Attribution 4.0 International ([LICENSES/CC-BY-4.0.txt](LICENSES/CC-BY-4.0.txt)).

## Citation

Citation information will be added with the first release. Please also cite the prior work credited in each folder.

## Contact, errors and contributions

Questions, corrections and comments are welcome: errors in proofs, failed checks, missing prior work, wrong credits.

- **Public:** please open an [issue](../../issues) on this repository.
- **Private:** write to `magicsquares.blob472 [at] passmail.net`.
