# Ethics & Responsible Disclosure

This file collects the standard language and processes for the ethics, IRB, and responsible-disclosure sections of security / privacy / crypto papers. **Drafted into the manuscript before submission, not after acceptance.**

---

## When an Ethics section is required

Required (or strongly expected) when:

- Research involves human subjects (surveys, user studies, observational research).
- Research uses data about identifiable individuals (web traffic, leaked credentials, social-media data).
- Research evaluates real-world systems and may cause disruption (network scans, abuse studies).
- Research finds vulnerabilities in deployed systems.
- Research uses datasets with restrictive terms of service or known consent issues.

Required at: USENIX Security, IEEE S&P, ACM CCS, NDSS, PETS (mandatory and ethics-first), ACSAC. Some IACR venues now ask for ethics disclosure when relevant.

---

## IRB / ethics-board language templates

### Template A — IRB approval obtained

```
This research was reviewed and approved by our institution's Institutional Review
Board (IRB Protocol #XXXXXX). All participants provided informed consent prior to
the study. Data was stored on encrypted institutional infrastructure and accessed
only by approved researchers. Participant compensation was [amount] for an
estimated [duration] of effort, in line with [country]'s minimum-wage guidance
for survey research.
```

### Template B — IRB exemption

```
Our institution's IRB determined that this research is exempt from full review
under [45 CFR 46.104(d)(X) / equivalent local regulation]. The exemption was
granted because [reason: e.g., the study analyzes only publicly available data
in aggregate / does not record identifiable information]. We nonetheless
followed the principles of the Menlo Report and the Belmont Report.
```

### Template C — no IRB required (non-human-subjects research)

```
This work does not constitute human-subjects research and therefore did not
require IRB review. Specifically: we analyzed [system / artifact / dataset]
without interaction with human participants and without inferring identifiable
information about any individual.
```

### Template D — non-US institution, no formal IRB

```
Our institution does not operate a formal IRB; this research was reviewed by
[ethics committee / department review / PI sign-off] following the principles
of the Menlo Report on ICT research ethics. No identifiable personal data was
collected or stored; participants were [...].
```

### Template E — observed publicly available data

```
This study analyzed [type of data] obtained from [source] which is publicly
accessible without authentication. We did not deanonymize any individual,
contact any user, or store identifying information beyond [pseudonymous
identifier]. Aggregated statistics only are reported.
```

Always cite: the **Menlo Report** for ICT-research ethics (`https://www.dhs.gov/sites/default/files/publications/CSD-MenloPrinciplesCORE-20120803_1.pdf`) and the **Belmont Report** for human-subjects research (`https://www.hhs.gov/ohrp/regulations-and-policy/belmont-report/`).

---

## Responsible disclosure

### The 90-day default

The de-facto industry default (Google Project Zero, ZDI, many academic groups) is:

- **Day 0**: vendor notified privately with technical detail and reproduction.
- **Day 90**: public disclosure regardless of patch status, unless mutually agreed extension.
- **Day 90 + 14**: grace period sometimes extended.

Variants:

- **Coordinated disclosure**: vendor and researcher jointly schedule release with patch.
- **Multi-party coordination**: CERT/CC handles when many vendors are affected (e.g., Heartbleed, Spectre, Log4Shell).
- **Embargo**: pre-release shared with select parties under non-disclosure.

### CERT/CC (US) and equivalents

Use CERT Coordination Center (https://www.kb.cert.org/vuls/) when:

- Vulnerability affects multiple vendors.
- Vendor unresponsive after first contact.
- Critical-infrastructure or safety implications.
- You want a neutral coordinator.

International equivalents: JPCERT/CC (Japan), CCN-CERT (Spain), BSI-CERT (Germany), NCSC (UK / NL).

### CVE assignment

Process:

1. Identify a CNA (CVE Numbering Authority) — vendor (if they are a CNA), MITRE, or a sector CNA.
2. Submit CVE-request form with technical details, affected product/version, attack precondition.
3. CVE is reserved (not yet public).
4. Once disclosed, CVE is published with details.

Cite as `CVE-YYYY-NNNNN`. Verify via NVD (`https://nvd.nist.gov/vuln/detail/CVE-YYYY-NNNNN`). If reserved-but-not-public at submission time, write `[CVE-YYYY-NNNNN, reserved at submission]`.

### Disclosure timeline template

```
Responsible Disclosure Timeline:
  YYYY-MM-DD: Vulnerability discovered.
  YYYY-MM-DD: Reported to vendor [Name] via [security@vendor / HackerOne / etc.].
  YYYY-MM-DD: Vendor acknowledged report.
  YYYY-MM-DD: Patch released as version X.Y.Z. CVE-YYYY-NNNNN assigned.
  YYYY-MM-DD: Public disclosure (this paper / blog post / advisory).
We followed a 90-day disclosure window. The vendor [requested/did not request]
an extension, which we [granted/declined] because [reason].
```

### When the vendor does not respond

- Document attempts (email, web form, public PGP key, phone).
- Escalate via CERT/CC after 30 days of silence.
- Disclose at 90 days regardless if all reasonable channels were tried.
- State the timeline transparently in the paper.

### Special cases

- **Active exploitation in the wild**: shorter disclosure window may be ethical (Project Zero has used 7 days).
- **Cryptographic break of deployed standard**: typically multi-vendor coordination (e.g., Logjam, ROBOT).
- **Critical-infrastructure or medical**: extra coordination via CISA / sector ISACs.
- **Open-source-only project with no security contact**: file an issue marked private if platform supports (GitHub Security Advisories), otherwise email a maintainer directly.

---

## Sensitive-data handling

If you collect or analyze sensitive data:

- **Minimize collection**: collect only what is needed for the analysis.
- **Aggregate before storage**: when possible, store aggregates not raw records.
- **Encrypt at rest** with documented key management.
- **Access controls**: list who can access raw data and how access is audited.
- **Retention**: state how long data is kept and when it is destroyed.
- **Sharing**: explicit policy on whether data is shared with other researchers; under what license / DUA.

For network measurements: cite the Menlo Report's principles (Respect for Persons, Beneficence, Justice, Respect for Law and Public Interest).

---

## Artifact-evaluation expectations

Each major venue runs an artifact-evaluation (AE) committee. Common across USENIX AE, ACM AE, IEEE S&P AE, NDSS AE, PETS AE:

### What AE committees expect

- A **public archive** with a stable DOI (Zenodo via GitHub release tag is the standard path).
- A **README** specifying:
  - Hardware requirements (CPU, RAM, GPU, network, special hardware like TEE or FPGA).
  - Software dependencies with exact versions.
  - Estimated wall-clock time per experiment (be honest; "1 minute" experiments are favored).
  - Expected output and how it maps to figures/tables in the paper.
- A **reproduce script** per major claim: `./reproduce-table-3.sh`, `./reproduce-figure-5.sh`.
- A **container** (Docker, Apptainer, Nix) so AE evaluators do not chase dependency hell.
- A **license** (artifact license is separate from paper license; MIT/Apache-2.0 common for code; CC-BY-4.0 for data when permitted).

### Badges (USENIX / ACM / IEEE)

| Badge | Meaning |
|-------|---------|
| Available | Public, archived, citable |
| Functional | Documented, runs, reproduces a meaningful subset |
| Reusable / Reproducible / Reproduced | Independent re-running by AE evaluators |

Plan for AE while writing the paper, not after acceptance — late artifact preparation is the #1 cause of badge denial.

### Anonymity for AE submission

AE is typically *after* acceptance, so the artifact can be authored and de-anonymized. But check the venue: a few venues (recently NDSS) are experimenting with AE-during-review, which requires anonymized artifacts.

---

## Sample Ethics section (paste-and-adapt)

```
\section*{Ethics and Responsible Disclosure}

\paragraph{Human-subjects review.} This study was reviewed by our institution's
IRB and granted exemption under 45 CFR 46.104(d)(2), as the data analyzed is
publicly available and was not used to identify individuals. We follow the
Menlo Report principles for ICT research ethics.

\paragraph{Data handling.} All collected data was stored on institutional
encrypted storage. Identifiers were replaced with per-record pseudonyms
before analysis. Raw data will be retained for the publication-record
period (3 years) and then destroyed. Aggregated, non-identifying data is
released alongside our artifact.

\paragraph{Responsible disclosure.} We disclosed the vulnerabilities described
in Section~\ref{sec:vulns} to the affected vendors on YYYY-MM-DD. CVE-YYYY-NNNNN
and CVE-YYYY-MMMMM were assigned. Patches were released on YYYY-MM-DD, before
this paper was made public. We followed a 90-day disclosure window throughout.

\paragraph{Potential harms.} The attack described in Section~\ref{sec:attack}
could in principle be repurposed against [system class]. We have shared
defensive guidance with [vendor / CERT/CC]. The released artifact contains
the proof-of-concept but not weaponized exploits, and is licensed for research
use.
```
