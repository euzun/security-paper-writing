# security-paper-writing

A Claude Code skill for writing publication-ready papers targeting top security, privacy, and cryptography venues — IEEE S&P, ACM CCS, USENIX Security, NDSS, PETS / PoPETs, CRYPTO, Eurocrypt, TCC, ACSAC, AsiaCCS. The skill provides venue-aware section scaffolding, threat-model and security-claim conventions, game-based and simulation-based proof patterns, ethics / responsible-disclosure templates, and minimal-working LaTeX templates per venue family.

## How it relates to other skills

This skill is composable, not standalone, and is designed to slot in beside two upstream skill libraries:

- **Orchestra-Research / `ml-paper-writing`** (MIT). General writing philosophy (narrative, 5-sentence abstract, Gopen-Swan reader-expectations, Ethan Perez micro-tips), LaTeX template practice, and the `[CITATION NEEDED]` discipline. The citation-verification protocol structure in this skill's `SKILL.md` is reused with attribution from Orchestra; this skill extends it with security-domain conventions (IACR ePrint URLs, DBLP cross-check, CVE pinning, PoC commit hashes, RFC / NIST / ISO conventions).

- **Imbad0202 / `academic-research-skills`** (`academic-paper`, `academic-paper-reviewer`). This skill explicitly defers the reviewer-loop, Devil's-Advocate review, R&R traceability matrix, and revision-roadmap workflows to `academic-paper-reviewer`. It also defers Socratic plan-mode guidance to `academic-paper`. The IRON RULE in `SKILL.md` forbids leaking reviewer-simulator output into the manuscript body.

Composition guidance:

| Phase | Use this skill | Compose with |
|-------|---------------|--------------|
| Initial drafting (security venue) | yes | `ml-paper-writing` for prose hygiene |
| ML-internal section inside a security paper | partial | `ml-paper-writing` for that section |
| Pre-submission peer-review simulation | no | `academic-paper-reviewer` (full mode) |
| Major-revision response | partial | `academic-paper-reviewer` (re-review) for traceability; this skill for manuscript edits |
| Plan-mode guidance from scratch | no | `academic-paper` (plan mode) |

## Installation

This skill is self-contained: `SKILL.md`, `LICENSE`, `README.md`, `references/`, `templates/`. Install by copying or symlinking into the user-level Claude skills directory:

```bash
# Clone or copy the directory:
cp -r /path/to/security-paper-writing ~/.claude/skills/security-paper-writing

# Or symlink for live development:
ln -s /absolute/path/to/security-paper-writing ~/.claude/skills/security-paper-writing
```

The skill can also be packaged as a Claude Code plugin and enabled via `enabledPlugins` in `~/.claude/settings.json` once published. See the Claude Code skill / plugin documentation for the current packaging conventions.

## Layout

```
security-paper-writing/
├── SKILL.md              # main skill file (≤ 500 lines)
├── LICENSE               # MIT + Orchestra attribution
├── README.md             # this file
├── references/
│   ├── venues.md
│   ├── threat-models.md
│   ├── crypto-conventions.md
│   ├── privacy-conventions.md
│   ├── ethics-disclosure.md
│   └── anti-patterns.md
└── templates/
    ├── usenix-sec.tex
    ├── ieee-sp.tex
    ├── acm-ccs.tex
    ├── ndss.tex
    ├── pets.tex
    └── iacr-lncs.tex
```

## Templates: required class files

Templates use the *official* class file for each venue (`IEEEtran.cls`, `acmart.cls`, `llncs.cls`, etc.). When a class is missing on the local TeX install:

- `tlmgr install IEEEtran acmart llncs lncs splncs04` (TeX Live).
- For USENIX: download the current `usenix-2020-09` style file from the USENIX author-resources page.
- For PETS / PoPETs: download the current sciendo-style template from the PoPETs author guide.
- For NDSS: download the current NDSS template.

Templates fall back to plain `article` only where the venue-specific class does not exist on disk, so that `pdflatex` still produces a sensible PDF; before final submission, swap to the venue's official class.

## Iron rules

The skill enforces seven hard rules — see `SKILL.md` for the full list. Headlines:

1. No fabricated citations (verify two-source, fetch BibTeX programmatically).
2. No security claim without a stated threat model and assumption set.
3. No DP claim without `(ε, δ)`, composition, and unit of privacy.
4. No reviewer-simulator text leaked into the manuscript.
5. CVEs and exploit commits pinned (CVE-YYYY-NNNNN; 40-char SHA).
6. Submissions anonymized for double-blind review.
7. Ethics / responsible-disclosure section drafted before submission.

## Acknowledgements

This skill builds on:

- **Orchestra-Research / AI-Research-SKILLs** (MIT). The `ml-paper-writing` skill provided the citation-verification protocol structure and LaTeX-hardening practice. Source: <https://github.com/Orchestra-Research/AI-Research-SKILLs>
- **Imbad0202 / academic-research-skills**. The `academic-paper` and `academic-paper-reviewer` skills informed the deferral pattern for reviewer-loop and R&R workflows.

If this skill helps your work, a brief mention in your acknowledgments alongside Orchestra-Research is welcome.

Author: Erkam Uzun (`erkamuzun@gmail.com`). License: MIT (see `LICENSE`).
