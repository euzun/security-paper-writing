# Privacy Writing Conventions

In-skill reference for writing the privacy sections of papers targeting PETS, CCS-privacy, USENIX-Sec-privacy, and ML-privacy venues.

---

## DP variants — precise definitions

### Pure ε-DP

A randomized mechanism `M` is **ε-differentially private** if for all neighboring datasets `D`, `D'` differing in one record, and all measurable `S`:

```
Pr[M(D) ∈ S] ≤ e^ε · Pr[M(D') ∈ S].
```

`ε` is the privacy budget; smaller is more private. Typical parameters: ε ∈ {0.1, 1, 10}. Above ε ≈ 10, claims are weak.

### Approximate (ε, δ)-DP

```
Pr[M(D) ∈ S] ≤ e^ε · Pr[M(D') ∈ S] + δ.
```

`δ` should be much smaller than `1/n` (cryptographically negligible). Common: `δ = 10^{-5}` to `10^{-9}`. **`δ ≥ 1/n` is meaningless** — reveals one record with non-trivial probability.

### Rényi DP (RDP)

`(α, ε(α))`-Rényi DP for orders `α > 1`. Provides cleaner composition than `(ε, δ)`-DP and is standard for analyzing DP-SGD. Convert to `(ε, δ)`-DP at the end via:

```
ε(δ) = ε(α) + log(1/δ) / (α - 1).
```

### Zero-concentrated DP (zCDP)

`(ξ, ρ)`-zCDP: a tighter form of Rényi DP. `ρ`-zCDP composes additively in `ρ`. Conversion: `ρ`-zCDP implies `(α, αρ)`-RDP for all `α > 1`.

### Gaussian DP (GDP)

`μ`-GDP: tighter analysis tailored to Gaussian mechanisms. Composition is closed-form: `n` `μ`-GDP mechanisms compose to `√n · μ`-GDP.

### Local DP (LDP)

Each user randomizes locally; curator never sees raw data. ε-LDP: each user's mechanism is ε-DP independently. Trades much utility for stronger trust model.

### Shuffle DP

LDP + trusted shuffler that strips identifiers. Privacy amplification: ε-LDP with `n` users + shuffler ≈ `O(ε √(log(1/δ)/n))`-DP.

---

## Composition theorems

### Basic composition

Sequentially executing `k` `(ε_i, δ_i)`-DP mechanisms gives `(Σε_i, Σδ_i)`-DP. Loose for large `k`.

### Advanced composition

For homogeneous `k` `(ε, δ)`-DP mechanisms and any `δ' > 0`:

```
ε_total ≤ √(2k ln(1/δ')) · ε + k · ε · (e^ε - 1).
```

For small `ε`, scales as `O(√k · ε)`. Use this when you have many sequential queries.

### RDP composition

`k` `(α, ε)`-RDP mechanisms compose to `(α, kε)`-RDP. Linear in `k`, then convert to `(ε, δ)` at the end.

### Privacy amplification

- **By subsampling**: an ε-DP mechanism applied to a Poisson-sampled `q`-fraction is approximately `(qε)`-DP for small `ε`.
- **By shuffling**: see Shuffle DP above.
- **By iteration**: relevant for noisy gradient methods.

---

## Privacy-budget pitfalls (common reviewer flags)

| Pitfall | Why it fails |
|---------|--------------|
| Stating ε without δ for approximate DP | `δ` matters; `δ = 0.1` is meaningless privacy |
| Using basic composition when advanced/RDP would give better bounds | Wastes utility; reviewers will recompute |
| Not stating the **unit of privacy** (record, user, query, group) | `(1, 10^{-5})`-DP per record vs per user differ by orders of magnitude when users contribute many records |
| Not bounding the number of queries / iterations | Privacy budget grows with queries; unbounded → infinite budget |
| Using LDP and reporting central-DP-like ε values | LDP requires much larger `ε` to be useful; do not understate |
| Cross-dataset privacy not addressed | If users can be in multiple datasets, joint privacy needs separate accounting |
| Public parameters / hyperparameters chosen via private data without accounting | Hyperparameter tuning consumes privacy budget |
| ε reported on a log scale obscuring loose privacy | Use linear ε in main results table |

---

## Anonymization vs DP

`k`-anonymity, `l`-diversity, `t`-closeness are **not** DP. They:

- Provide *syntactic* protection (each record in a class of `k`).
- Are vulnerable to background-knowledge attacks (homogeneity attack, similarity attack).
- Have been broken on real data (Netflix Prize, AOL search log, NYC taxi data).

Use DP when you can. Anonymization can be a useful first step but is not a privacy guarantee in the modern sense.

---

## ML privacy attacks

When evaluating an ML system's privacy posture, the standard attacks are:

### Membership Inference Attack (MIA)

Given `(x, model)`, determine whether `x` was in the training set.

- Threshold on loss / confidence (Yeom et al., Shokri et al.).
- LiRA / shadow-model attacks (Carlini et al.).
- Standard metric: TPR @ low FPR (e.g., 0.1% FPR), not accuracy.

A DP model with `(ε, δ)` bounds the LiRA TPR.

### Attribute Inference Attack

Given partial attributes of a target, infer remaining attributes via the model. Often confused with model utility — not all attribute inference is a privacy violation.

### Model Inversion / Reconstruction

Recover training data from model parameters or query access. Examples: face reconstruction from face-recognition model, training-text extraction from LLMs (Carlini et al., "Extracting Training Data from Large Language Models").

### Model Extraction / Stealing

Recover the model itself from black-box query access (Tramer et al.). Usually a confidentiality concern (IP), but can become privacy if the model encodes private data.

### Property Inference

Infer global properties of the training set (e.g., demographic ratios) — distinct from membership.

---

## Anonymous-communication privacy

When the system is an anonymity network (Tor-like), the threat model and metrics differ:

- **Sender anonymity**, **recipient anonymity**, **relationship anonymity** — distinct properties.
- **Anonymity set size** — how many entities are indistinguishable.
- **Entropy of the adversary's posterior** — quantitative anonymity.
- **Global passive adversary**, **partial active adversary** — see `threat-models.md`.

---

## PSI / private set intersection (specific)

Privacy goals:

- **Receiver privacy**: server learns nothing about receiver's input set beyond its size.
- **Sender privacy**: receiver learns the intersection and nothing about sender items outside the intersection.
- **Cardinality variants**: PSI-CA reveals only `|X ∩ Y|`.
- **PSI-Sum / PSI-Compute**: reveal a function of intersection.

State the *exact* leakage profile: many "PSI" papers leak access patterns or set sizes that matter in practice.

---

## DP claim template (paste-and-adapt)

```
We instantiate Mechanism M with the Gaussian noise scale σ = Δ_2(f) · √(2 ln(1.25/δ)) / ε,
yielding (ε, δ)-differential privacy with ε = 1.0 and δ = 10^{-6}.
The unit of privacy is the per-user record (each user contributes at most one record per
training run). Across T = 50 training iterations on Poisson-sampled mini-batches with
sampling rate q = 0.01, we compose privacy via Rényi DP at order α = 32, giving
(1.0, 10^{-6})-DP overall by the conversion of Mironov [year]. The privacy budget is
fixed before training and not tuned on the test set.
```

This template hits every required item: `ε`, `δ`, mechanism, sensitivity, unit of privacy, composition, accounting, query / iteration count.
