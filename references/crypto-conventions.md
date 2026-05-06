# Cryptographic Writing Conventions

This file is the in-skill cheat sheet for notation, assumptions, and proof structure that reviewers at IACR / CCS / S&P-crypto-track expect. Use it both when drafting and when sanity-checking a draft.

---

## Notation glossary

| Symbol | Meaning |
|--------|---------|
| `λ` | Security parameter. All schemes parametrize by `λ`; running-time / advantage are functions of `λ`. |
| `1^λ` | Unary encoding of the security parameter (input to algorithms by convention) |
| `negl(λ)` | A negligible function: for every polynomial `p`, eventually `negl(λ) < 1/p(λ)` |
| `poly(λ)` | A function bounded by a polynomial in `λ` |
| `PPT` | Probabilistic Polynomial Time (in `λ`) |
| `π` | Generic protocol or scheme |
| `Σ` | Often a signature scheme |
| `Π` | Often a public-key encryption scheme |
| `𝒜` (`\mathcal{A}`) | Adversary |
| `𝒮` (`\mathcal{S}`) | Simulator |
| `𝒞` (`\mathcal{C}`) | Challenger |
| `𝒵` (`\mathcal{Z}`) | Environment (UC framework) |
| `ℱ` (`\mathcal{F}`) | Ideal functionality (UC / simulation-based) |
| `Pr[E]` | Probability of event `E`; always typeset `\Pr[\cdot]` |
| `≈_c` | Computationally indistinguishable |
| `≈_s` | Statistically indistinguishable |
| `≡` | Identically distributed |
| `x ← X` | Sample `x` from distribution `X` |
| `x ←$ S` | Sample `x` uniformly at random from set `S` |
| `Adv^{game}_{Π,𝒜}(λ)` | Advantage of `𝒜` against `Π` in game `game` |

Macros (always define in preamble; never typeset inline):

```latex
\newcommand{\negl}{\mathsf{negl}}
\newcommand{\poly}{\mathsf{poly}}
\newcommand{\ppt}{\mathsf{PPT}}
\newcommand{\Adv}{\mathsf{Adv}}
\newcommand{\Adversary}{\mathcal{A}}
\newcommand{\Simulator}{\mathcal{S}}
\newcommand{\Challenger}{\mathcal{C}}
\newcommand{\Environment}{\mathcal{Z}}
\newcommand{\Functionality}{\mathcal{F}}
```

---

## Hardness assumptions

State *every* assumption your construction relies on. The standard hierarchy:

### Number-theoretic (classical)

- **DLP** — Discrete Logarithm Problem in a group `G` of prime order `q`. Foundational for Schnorr, ECDSA, ElGamal.
- **CDH** — Computational Diffie-Hellman. Given `(g, g^a, g^b)`, compute `g^{ab}`.
- **DDH** — Decisional Diffie-Hellman. Distinguish `(g, g^a, g^b, g^{ab})` from `(g, g^a, g^b, g^c)`. Stronger than CDH (DDH ⇒ CDH).
- **Gap-DH** — CDH is hard given a DDH oracle.
- **RSA / Strong RSA** — RSA is "given `(N, e, c)` find `m` s.t. `m^e ≡ c`". Strong RSA: find any `(m, e)` with `m^e ≡ c` for chosen `e > 1`.
- **Factoring** — given `N = pq`, find `p, q`.
- **Quadratic residuosity** — distinguish quadratic residues from non-residues mod `N`.

### Pairing-based

- **BDH / BDDH** — Bilinear (Decisional) Diffie-Hellman in groups with a pairing `e: G_1 × G_2 → G_T`.
- **q-SDH, q-BDH** — strong Diffie-Hellman variants used in BLS signatures, BBS+ credentials.
- **Type I / II / III pairings** — distinguish: Type III (asymmetric, no efficient isomorphism) is the modern preference.

### Lattice-based

- **LWE** — Learning With Errors. `(A, As + e)` is indistinguishable from `(A, u)` uniform.
- **Ring-LWE / Module-LWE** — algebraic variants used in Kyber, Dilithium.
- **SIS** — Short Integer Solution. `Ax = 0 mod q` with `‖x‖` small.
- **Ring-SIS** — algebraic variant.
- **NTRU** — historical assumption; specific to NTRU lattices.

### Code-based

- **Decoding random linear codes** — basis for McEliece, BIKE.
- **Syndrome decoding**.

### Isogeny-based

- **CSIDH** — commutative-action variant; current research.
- **SIDH / SIKE** — **broken (2022)** by Castryck-Decru and follow-ups; do not propose new constructions on SIDH.

### Idealized models (cite explicitly when used)

- **ROM (Random Oracle Model)** — hashes modeled as random oracles. Some venues require ROM-free or additionally non-ROM proofs.
- **Programmable ROM** — simulator can program the oracle's responses.
- **Generic Group Model (GGM)** — adversary accesses group only via oracle. Strong assumption; reviewers may push back.
- **Algebraic Group Model (AGM)** — between standard and GGM.
- **CRS (Common Reference String)** — trusted setup outputting a string.
- **URS (Uniform Reference String)** — CRS that is uniform.
- **Trusted setup vs transparent setup** — reviewer-relevant for ZK / SNARKs.

---

## Proof structure

### Game-hop (sequence-of-games)

Standard structure:

```
Game_0 = real security game.
Game_1 = Game_0 with one modification (e.g., replace PRF output with random).
Game_2 = ...
Game_n = adversary clearly cannot win (e.g., bit b is information-theoretically hidden).

Adv_𝒜 ≤ |Pr[W_0] - Pr[W_n]|
       ≤ Σ_{i=0}^{n-1} |Pr[W_i] - Pr[W_{i+1}]|
```

Bound each transition by a known assumption or by a statistical argument. Each hop is a *bridging step* (statistical / negligible difference) or a *reduction* (computational difference reduced to an assumption).

Reference: Shoup, "Sequences of games: a tool for taming complexity in security proofs", IACR ePrint 2004/332.

### Hybrid argument

Used when reducing to a primitive used many times. Define hybrid `H_i` where the first `i` invocations are replaced with random. Show `H_i ≈_c H_{i+1}` for each `i`; bound by `q · ε` where `q` is query count and `ε` is per-invocation indistinguishability.

### Simulation-based proof (UC and stand-alone)

Show: for every real-world `𝒜`, exists simulator `𝒮` with access only to `ℱ` such that:

```
{REAL_{π, 𝒜}(λ, x⃗)}_{λ, x⃗}  ≈_c  {IDEAL_{ℱ, 𝒮}(λ, x⃗)}_{λ, x⃗}
```

Proof structure:
1. Construct `𝒮` explicitly (do not say "by standard techniques").
2. State what `𝒮` extracts from corrupt parties (input extraction).
3. Show indistinguishability of real and ideal worlds, typically via a sequence of intermediate hybrids.

### Reduction structure

A reduction from problem `P` to scheme `Π` proves: if `𝒜` breaks `Π` with advantage `ε` in time `t`, then there exists `𝒜'` breaking `P` with advantage `ε'` in time `t'`.

State explicitly:
- The reduction `R` as an algorithm.
- The advantage relationship `ε' = f(ε)` (linear is good; loss factors of `q` or `q²` need justification).
- The time relationship `t' = t + g(λ)`.

This is what reviewers mean by "concrete reduction".

---

## Tightness

Tight reduction: `ε' ≈ ε` (within a small constant or `O(λ)` factor). Loose reductions (factor of `q`, `q²`, query count) cost real bits of security.

When you have a loose reduction:
- Acknowledge it explicitly.
- State the security loss: "Theorem X gives a reduction with security loss `q²` where `q` is the number of signing queries; for `q = 2^{30}`, this loses 60 bits of security."
- If a tight version is known, cite it.

For symmetric primitives, "concrete security" treatment with explicit advantage bounds is standard at FSE / TCHES.

---

## Asymptotic vs concrete security

- **Asymptotic**: "negligible advantage in `λ`". Acceptable at TCC, sometimes Eurocrypt.
- **Concrete**: explicit advantage as a function of adversary resources. Required at CCS-applied-crypto, CHES, real-world-impact venues.

State which mode you are in. A construction proven asymptotically secure can still have terrible concrete parameters.

---

## Definitions checklist

Before stating a Theorem, check:

- [ ] Security parameter `λ` is named.
- [ ] Adversary class is named (`PPT`, `unbounded`, `quantum-PPT`).
- [ ] Adversary's oracle access is listed (signing oracle, decryption oracle, `H` for ROM).
- [ ] Adversary's goal is precise (forge a signature on a fresh message; distinguish bit).
- [ ] Setup model is stated (CRS, ROM, plain).
- [ ] Hardness assumption(s) are listed.
- [ ] Advantage is defined as a probability or `|Pr - 1/2|`.

Without all of these, the theorem is ambiguous.
