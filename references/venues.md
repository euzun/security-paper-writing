# Venue Reference: Security / Privacy / Cryptography

This file consolidates per-venue policies relevant to drafting and submission. Numbers without explicit verification carry a `[VERIFY: ...]` tag — confirm against the venue's current call for papers before submission.

> Reviewing model legend:
> - **DBR** = Double-Blind Review
> - **SBR** = Single-Blind Review
> - **OPN** = Open / Author-Identifying

---

## IEEE Symposium on Security and Privacy (Oakland / S&P)

- **Tier**: Top
- **Page limit**: 13 pages excluding references and appendices `[VERIFY: 2026 CFP]`
- **Format**: IEEEtran conference, US letter
- **Anonymity**: DBR
- **Deadline pattern**: Three submission deadlines per cycle; current cycle for S&P 2026 has rolling deadlines (typically June, September, December). `[VERIFY: exact 2026 deadlines on https://sp2026.ieee-security.org]`
- **Major / minor revision** track: yes — papers can receive a Major or Minor Revision decision and be revised within the cycle.
- **Artifact evaluation**: yes — IEEE S&P AE since 2023. Badges: Available, Functional, Reproduced.
- **Distinctive expectations**:
  - Strong threat model section is *required*, often called out by reviewers.
  - "Significance" is weighted heavily — reviewers ask "would this paper change practice?"
  - Systematization of Knowledge (SoK) is a separate track with its own guidance.
- **Citation style**: numeric, IEEEtran bibliography.

## ACM Conference on Computer and Communications Security (CCS)

- **Tier**: Top
- **Page limit**: 13 pages excluding references `[VERIFY: 2026 CFP]`
- **Format**: acmart `sigconf`
- **Anonymity**: DBR (acmart `anonymous` option)
- **Deadline pattern**: two cycles (typically January and May submissions for the November conference). `[VERIFY: 2026 cycle dates]`
- **Major revision** track: yes since 2022.
- **Artifact evaluation**: yes — ACM AE; badges Available, Functional, Reusable, Reproduced.
- **Distinctive expectations**:
  - Strong applied-crypto track; expect formal definitions and proofs for crypto contributions.
  - Strong systems security track; expect concrete attack baselines and end-to-end evaluations.
- **Citation style**: ACM-Reference-Format (numeric).

## USENIX Security Symposium

- **Tier**: Top
- **Page limit**: 13 pages excluding references and appendices `[VERIFY: 2026 CFP]`
- **Format**: usenix style file
- **Anonymity**: DBR
- **Deadline pattern**: three cycles per year (typically February, June, October). `[VERIFY: exact 2026 deadlines]`
- **Major revision**: long-standing — the canonical conference for the major-revision model in security.
- **Shepherding**: yes — accepted-with-shepherd is common; shepherd verifies revisions before camera-ready.
- **Artifact evaluation**: USENIX AE, badges Available, Functional, Reproduced.
- **Distinctive expectations**:
  - Empirical / measurement studies are welcomed strongly.
  - Strong reproducibility culture; artifact submission is encouraged.
  - URLs to USENIX paper pages are stable (`https://www.usenix.org/conference/usenixsecurityYY/presentation/<slug>`).
- **Citation style**: numeric.

## NDSS Symposium

- **Tier**: Top (Big-Four security)
- **Page limit**: 13 pages excluding references `[VERIFY: 2026 CFP]`
- **Format**: NDSS template, IEEEtran-derived `[VERIFY: confirm template each year]`
- **Anonymity**: DBR
- **Deadline pattern**: typically Summer and Fall submissions for the February conference. `[VERIFY: 2026 deadlines]`
- **Major revision**: yes.
- **Artifact evaluation**: yes — NDSS AE since 2023. `[VERIFY: badge set]`
- **Distinctive expectations**:
  - Network and distributed-systems security is the historical focus; web, IoT, and ML-security increasingly common.
  - Concrete attacks on real deployments score well.
- **Citation style**: numeric.

## Privacy Enhancing Technologies Symposium / PoPETs

- **Tier**: Top within privacy
- **Page limit**: 16 pages excluding references `[VERIFY: PoPETs 2026 author guide]`
- **Format**: sciendo / PoPETs style
- **Anonymity**: DBR
- **Deadline pattern**: four cycles per year (Feb, May, Aug, Nov). `[VERIFY: exact dates]`
- **Major revision**: yes.
- **Artifact evaluation**: yes.
- **Distinctive expectations**:
  - **Ethics-first culture**: ethics section is required and read carefully; failure to discuss IRB, data minimization, and risk to subjects is a frequent reject reason.
  - DP claims must be precise: ε, δ, composition, unit of privacy.
  - Strong cross-discipline reviewing (legal, social-science perspectives sometimes invited).
- **Citation style**: numeric, sciendo bib style.

## CRYPTO (IACR flagship)

- **Tier**: Top theoretical-crypto
- **Page limit**: 30 pages including references in LNCS proceedings format `[VERIFY: CRYPTO 2026 CFP]`
- **Format**: Springer LNCS (`llncs.cls`), `splncs04.bst`
- **Anonymity**: DBR for first review round (since 2018); becomes open at decision time.
- **Deadline pattern**: single submission deadline in February for August conference.
- **Distinctive expectations**:
  - Tight reductions are valued; loose reductions get reviewer pushback.
  - Concrete-security treatment (advantage as a function of `λ`) preferred over asymptotic-only.
  - All assumptions stated explicitly and justified relative to the assumption hierarchy.
- **Citation style**: alphabetic author-initial keys (`[Ros21]`, `[BR93]`).

## Eurocrypt (IACR)

- **Tier**: Top theoretical-crypto
- **Page limit**: 30 pages LNCS `[VERIFY: 2026 CFP]`
- **Format**: LNCS
- **Anonymity**: DBR
- **Deadline pattern**: single deadline in October for May conference.
- **Distinctive expectations**: same as CRYPTO; European venue rotation.

## TCC (Theory of Cryptography Conference)

- **Tier**: Top theoretical-crypto
- **Page limit**: 30 pages LNCS `[VERIFY]`
- **Format**: LNCS
- **Anonymity**: DBR
- **Deadline pattern**: typically May submission for Fall conference.
- **Distinctive expectations**:
  - More tolerant of foundational results without immediate practical motivation.
  - Strong on definitions, impossibility results, and protocol-theoretic contributions.

## Asiacrypt (IACR)

- **Tier**: Top theoretical-crypto
- **Page limit**: 30 pages LNCS `[VERIFY]`
- **Format**: LNCS
- **Anonymity**: DBR
- **Deadline pattern**: May submission for December conference.

## PKC (Public-Key Cryptography, IACR)

- **Tier**: Top within public-key crypto
- **Page limit**: 30 pages LNCS `[VERIFY]`
- **Format**: LNCS
- **Anonymity**: DBR

## CHES / TCHES (IACR Hardware)

- **Tier**: Top hardware-security / side-channel venue
- **Format**: TCHES journal model (rolling, IACR-hosted)
- **Page limit**: typically up to 30 pages `[VERIFY: TCHES current CFP]`
- **Anonymity**: DBR
- **Distinctive expectations**:
  - Side-channel and fault-injection results require rigorous measurement methodology.
  - Statistical leakage tests (TVLA, mutual information) expected.

## ACSAC (Annual Computer Security Applications Conference)

- **Tier**: Strong second-tier
- **Page limit**: 12 pages excluding references `[VERIFY: ACSAC 2026 CFP]`
- **Format**: acmart `sigconf` (recent years) `[VERIFY]`
- **Anonymity**: DBR `[VERIFY: ACSAC moved to DBR in recent years]`
- **Deadline pattern**: late May for December conference. `[VERIFY: ACSAC 2026 — Los Angeles, December 7-11, 2026, deadline May 26]`
- **Artifact evaluation**: yes.
- **Distinctive expectations**:
  - Applied-security leaning; prefers papers with deployment relevance.
  - More tolerant of incremental contributions if they are well-engineered and clearly applicable.

## AsiaCCS

- **Tier**: Strong second-tier
- **Page limit**: 12 pages `[VERIFY: 2027 CFP]`
- **Format**: acmart `sigconf`
- **Anonymity**: DBR

## RAID (Symposium on Research in Attacks, Intrusions and Defenses)

- **Tier**: Solid second-tier
- **Page limit**: 14 pages `[VERIFY]`
- **Format**: acmart `sigconf` `[VERIFY]`
- **Anonymity**: DBR
- **Distinctive expectations**: strong on attack/intrusion analysis, malware, network defense.

## ESORICS (European Symposium on Research in Computer Security)

- **Tier**: Solid second-tier (European)
- **Page limit**: 18 pages LNCS `[VERIFY]`
- **Format**: Springer LNCS
- **Anonymity**: DBR

## FC (Financial Cryptography and Data Security)

- **Tier**: Solid (specialized)
- **Page limit**: 18 pages LNCS `[VERIFY]`
- **Format**: LNCS
- **Anonymity**: DBR
- **Distinctive expectations**: financial / payment / blockchain / economics-of-security focus.

---

## Common artifact-evaluation expectations

USENIX AE, ACM AE, IEEE S&P AE, NDSS AE, PETS AE all share a common badge structure with minor wording differences:

| Badge | Meaning |
|-------|---------|
| Available | Artifact is publicly archived (Zenodo, FigShare, ACM DL) |
| Functional | Artifact runs and reproduces a meaningful subset of results |
| Reusable / Reproduced | Independent re-running or extension by AE committee |

For all venues, prepare:
- Dockerfile or `apptainer` recipe.
- README with hardware/software prerequisites and rough wall-clock budget.
- Scripts to reproduce each table/figure named after the table/figure (`./reproduce-table-3.sh`).
- Public DOI (Zenodo via GitHub release tag is the standard path).

---

## Common section orderings

| Family | Typical order |
|--------|---------------|
| S&P / CCS / USENIX / NDSS / ACSAC | Abstract → Intro → Background → Threat Model → Design → Security Analysis → Evaluation → Discussion → Related Work → Ethics → Conclusion |
| IACR (CRYPTO / Eurocrypt / TCC) | Abstract → Intro → Preliminaries → Definitions → Construction → Security Theorems → Extensions → Open Problems |
| PETS | Abstract → Intro → Background → Threat Model → Design → Security/Privacy Analysis → Evaluation → **Ethics** (often promoted up) → Discussion → Related Work → Conclusion |
| CHES / TCHES | Abstract → Intro → Background → Attack/Construction → Experimental Setup → Results → Countermeasures (if applicable) → Related Work → Conclusion |

`[VERIFY: confirm orderings against most-recent accepted papers from each venue]`
