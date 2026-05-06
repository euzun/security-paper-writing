# Threat Models — Reference Sheet

A threat model answers four questions:

1. **Who** is the adversary? (capabilities, knowledge, resources)
2. **What** are they trying to achieve? (goals)
3. **What** is in scope and out of scope? (boundaries)
4. **What** does everyone trust? (trust assumptions, TCB)

This file lists the standard adversary classes you will reference; the templates instantiate them.

---

## Network adversaries

### Dolev-Yao

The classical symbolic-protocol adversary:

- Controls the entire network: sees, reorders, drops, replays, injects messages.
- Cannot break cryptography (perfect-cryptography abstraction).
- Knows public keys; does not know private keys it has not learned in-protocol.
- Used in symbolic protocol analysis (ProVerif, Tamarin, Scyther).

Use when modeling protocol-level attacks where computational details are abstracted.

### Passive (eavesdropper)

- Reads all messages, modifies none.
- Can do offline analysis.
- Equivalent to honest-but-curious for network traffic.

### Active (man-in-the-middle, MitM)

- Reads, drops, modifies, injects, replays.
- Strictly stronger than passive.
- Many real network attackers (rogue Wi-Fi APs, compromised middleboxes) are active.

### Global passive adversary (GPA)

- Sees *all* network traffic globally.
- Used in anonymity-system threat models (Tor, mix-nets).
- Strong assumption: a GPA can deanonymize most low-latency systems.

### Local active adversary

- Active control of a *fraction* of the network or hops.
- Common in mix-net analyses ("adversary controls k of n mixes").

### Compulsion / nation-state

- Can compel cooperation from selected nodes (warrant, NSL).
- Distinct from cryptographic compromise; relevant to threat models for confidential-messaging systems and key-escrow debates.

---

## Cryptographic-game adversaries

### IND-CPA (Indistinguishability under Chosen-Plaintext Attack)

Standard semantic-security game for encryption:

```
Setup:    challenger generates (pk, sk); sends pk to A.
Query:    A submits encryption queries (m); receives Enc(pk, m).
Challenge: A submits (m_0, m_1); challenger flips bit b, returns Enc(pk, m_b).
Guess:    A outputs b'. Wins if b' = b.
Adv = |Pr[b' = b] - 1/2|.
```

Used for public-key encryption; symmetric-key analog uses an Enc oracle. IND-CPA is *minimum* for any modern encryption scheme.

### IND-CCA1, IND-CCA2

Stronger than IND-CPA — adversary additionally has a decryption oracle:

- **CCA1 (lunchtime)**: decryption oracle queries allowed *before* the challenge ciphertext.
- **CCA2 (adaptive)**: decryption oracle queries allowed before *and* after, except on the challenge ciphertext itself.

Modern public-key encryption targets IND-CCA2 (e.g., Cramer-Shoup, RSA-OAEP, Kyber-KEM with FO-transform).

### EUF-CMA (Existential Unforgeability under Chosen-Message Attack)

Signature-scheme security:

```
Setup:    challenger generates (vk, sk); sends vk to A.
Query:    A submits signing queries (m); receives Sign(sk, m). Track Q = {queried m}.
Forge:    A outputs (m*, σ*). Wins if Verify(vk, m*, σ*) = 1 and m* ∉ Q.
```

`SUF-CMA` (strong unforgeability) additionally rejects new signatures on already-queried messages.

### IND-CCA for KEMs

KEM analog: adversary distinguishes a real shared key from a random one given the encapsulation. Standard target after the FO-transform.

### IND$-CPA / IND$-CCA (real-or-random)

Distinguish encryption from random bits of the same length. Useful for AEAD; implies IND-CPA.

### Prf / Prp / Mac / Aead

- **PRF**: function indistinguishable from random function on adversary queries.
- **PRP**: permutation indistinguishable from random permutation.
- **MAC unforgeability**: EUF-CMA on `(m, t)` pairs.
- **AEAD**: confidentiality + integrity + associated-data binding (e.g., AES-GCM, ChaCha20-Poly1305).

---

## MPC adversary classes

| Class | Abilities | Notes |
|-------|-----------|-------|
| **Semi-honest (passive, honest-but-curious)** | Follows protocol, learns from transcript | Weakest meaningful model; many efficient protocols (GMW, Yao-baseline) target this |
| **Covert (with deterrence ε)** | May deviate, but is caught with probability ≥ ε | Bridge between semi-honest and active |
| **Malicious / Active** | Arbitrary deviation | Required for any adversarial-deployment claim |
| **UC (Universal Composability)** | Active + composability under arbitrary concurrent execution | Strongest; uses environment `Z` and ideal functionality `F` |

Threshold of corruption matters: state `t < n/2` (honest majority), `t < n` (dishonest majority), `t = n - 1` (only one honest), etc.

### Simulation-based security (the gold standard for MPC)

Define an ideal functionality `F` that captures what the protocol should achieve. Show that for every real-world adversary `A` there exists a simulator `S` such that:

```
{REAL_π,A(λ, x⃗)}  ≈  {IDEAL_F,S(λ, x⃗)}
```

where `≈` is computational indistinguishability. This is what "secure under simulation" means.

For PSI / private set intersection specifically:
- Semi-honest PSI: simulator with access to `F_PSI(X, Y) = X ∩ Y` reproduces the receiver view.
- Malicious PSI: simulator must extract the corrupt party's effective input.

---

## DP / privacy adversaries

### Local DP

Each user perturbs their own data before sending; the curator (or any later observer) sees only randomized reports. No trust in the curator. Used in RAPPOR, Apple, Google deployments.

### Central DP

A trusted curator holds raw data and answers queries with calibrated noise. Standard differential privacy.

### Shuffle DP

Local randomization + a trusted shuffler (anonymous channel) before the curator. Improves utility relative to local DP.

### Attacker goals against DP systems

- **Membership inference**: is record `r` in the training set?
- **Attribute inference**: given some attributes, recover unknown attributes of a target.
- **Reconstruction**: recover full records from query answers.
- **Model extraction**: recover the model itself from black-box query access.

A DP guarantee with parameter `(ε, δ)` bounds the success of *any* membership-inference adversary, but it does not by itself bound attribute inference unrelated to the privacy unit.

---

## Side-channel adversaries

A side-channel attacker observes information leaked through implementation, not through the abstract interface.

| Channel | Adversary capability |
|---------|--------------------|
| Timing (network, local) | Measures wall-clock or instruction-cycle timing of operations |
| Cache (Flush+Reload, Prime+Probe) | Co-located adversary measures cache hits/misses |
| Branch predictor (Spectre v1/v2) | Trains predictor to leak speculative state |
| Power | Differential / Correlation Power Analysis on physical device |
| EM / acoustic | Remote or near-field signal capture |
| Microarchitectural (Meltdown, MDS, Foreshadow) | Co-tenant on shared CPU |
| Memory access patterns | Observes which addresses or pages are touched (relevant to ORAM) |
| Speculative / transient execution | Spectre/Meltdown family |

Threat model must state:
- Does the adversary share a CPU core / LLC / NUMA node?
- Is the adversary local or remote?
- Network-timing resolution assumed (sub-µs, ms, second)?
- Is the attacker a *coresident* in the cloud sense (e.g., another VM)?

If side channels are out of scope, say so explicitly and motivate why (e.g., "we assume a constant-time implementation is achievable; we evaluate functional correctness and abstract-protocol security only").

---

## TEE / hardware adversaries

State the TEE you assume:

- **Intel SGX** (deprecated client-side, server-side TEE) — known vulns: Foreshadow, Plundervolt, ÆPIC; integrity via attestation.
- **Intel TDX** — successor to SGX server-side; VM-level confidentiality.
- **AMD SEV / SEV-ES / SEV-SNP** — VM-level encryption + integrity (SEV-SNP).
- **ARM TrustZone** — secure-world separation; common on mobile.
- **ARM CCA / Realm** — newer realm-based confidential compute.
- **Keystone / OpenTEE / RISC-V TEEs** — open-source / research.

Required:
- Attestation flow (local + remote attestation chain).
- What is in the TCB (kernel? hypervisor? hardware vendor?).
- Acknowledged side-channel exposure (SGX is famously susceptible; make this explicit).
- CVEs known at submission time.

---

## Adversary capability table (template)

When in doubt, reproduce a table like this:

| Capability | In scope | Out of scope |
|-----------|----------|--------------|
| Network: passive | ✓ | |
| Network: active MitM | ✓ | |
| Network: global passive | ✓ | |
| Compromise of `k` of `n` parties | ✓ for `k < n/2` | for `k ≥ n/2` |
| Side channels: timing | ✓ (constant-time impl) | |
| Side channels: cache | | ✓ (out of scope) |
| TEE compromise | | ✓ |
| Physical access | | ✓ |
| Coercion of users | | ✓ |

Reviewers love this table. Include one in the threat-model section.
