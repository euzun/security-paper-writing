# Lessons from Practice — Process & Workflow

Hard-won *process* lessons from running security/privacy/cryptography paper
projects end to end: framing, the writer/reviewer loop, figures, preprint and
double-blind handling, evaluation rigor, and repository hygiene. This file is
about *how to run the work*; for *content* anti-patterns (missing threat model,
hand-wavy crypto, overclaimed DP, etc.) see
[`anti-patterns.md`](anti-patterns.md), and for submission policies see
[`venues.md`](venues.md).

---

## 1. Framing and positioning

- **Write a characterization paper, not a "we win" paper.** State the regimes
  where the contribution is competitive and where it is not. Reviewers trust an
  author who bounds their own claims; overclaiming invites a hunt for the catch.
- **Pick one centerpiece contribution and subordinate the rest.** Engineering
  optimizations and secondary results support the headline result; they do not
  compete with it for the abstract.
- **Be constructive, never critical, about prior work you build on.** Prefer
  "prior work did not analyze X at this scale; we provide that analysis and a
  constructive fix" over "prior work is flawed." This also de-risks double-blind:
  a PC member may be an author of that prior work.
- **Decide the lineage framing deliberately.** Whether you *extend* a specific
  prior protocol or *formalize a general problem* it instantiates implies very
  different novelty claims and citation obligations. Choose once, apply everywhere.

## 2. One source of truth + forbidden-claim discipline

- **Keep a single fact pack** that every numeral, formula, theorem, and citation
  key in the manuscript must trace to. If it is not in the fact pack, it does not
  go in the paper. This is the highest-leverage habit in the whole process.
- **Maintain a forbidden-claim table**: each claim you must *not* make, paired
  with the permitted rewrite and its source. Recurring entries worth pre-seeding:
  - No "novel" label on a technique without a literature-scan verdict; until
    confirmed, write "we identify and analyze the X technique implicit in [prior]."
  - No absolute cross-hardware timing comparisons; compare *trends*.
  - Use the **exact** formula, not a convenient linear approximation, wherever the
    two diverge at the scales you report.
  - Calibrate every sufficiency/security claim to the *standard* it invokes
    (engineering threshold vs. cryptographic security parameter).
- **Use visible placeholders for unknowns** (`[TBD]`, `% TODO: fill from <exp-id>`).
  Never invent a number to fill a hole; a placeholder survives review, a fabricated
  number does not.

## 3. Writing process

- **Human writes the seed draft; AI iterates after.** Initial composition is
  human; AI assists on revision rounds. Mechanical work (numerals, forbidden-claim
  checks, citations, cross-references, length, compilation) can be AI-led.
- **Every section must read on its own.** Forward references gloss what they point
  to; backward references restate rather than assume memory; concrete numbers
  defer to the evaluation section. Minimize cross-section travel.
- **Avoid the `---` em-dash in LaTeX body prose** (use `--` or restructure). Body
  prose only; header comments and the bibliography are exempt.
- **Page-saving is review-first.** Apply only reversible whitespace fixes directly
  (shorten captions, fix widows, adjust float placement); *propose* structural
  cuts (merging/removing tables or figures, collapsing paragraphs) and wait for
  sign-off. Trim the most expendable section first.
- **When refactoring prose, verify every comparative claim against the data or
  model before keeping it.** A speedup/size/quality advantage often holds in one
  regime and not another; a blanket "faster" or "smaller" is frequently wrong.

## 4. Reviewer-loop discipline

- **Bound the loop: ≤3 writer/reviewer rounds per section**, then a human
  arbitrates. The writer answers every comment with exactly one of
  *applied* / *disputed (with rationale)* / *deferred (with a `% TODO`)*.
- **Run a fixed reviewer checklist on every section**: numerals match the fact
  pack; no forbidden claim; novelty calibrated to the lit scan; threat model
  consistent; notation consistent; length within budget; citation keys exist;
  figures/tables referenced before they appear.
- **Never copy reviewer-internal text into the manuscript.** Simulated-reviewer or
  R&R artifacts are read-only input; pasting them leaks reviewer-facing prose into
  the submitted PDF. (See the iron rule on `academic-paper-reviewer` separation.)

## 5. Figures

- **The author owns figure design; the assistant specs, discusses, and does
  mechanical checks** (compile, label resolution, column overflow). Do not
  auto-generate TikZ unless the author explicitly delegates a specific figure.
- **A formal protocol/algorithm box and a visual sequence/flow diagram are
  complementary, not redundant.** The box is the precise spec; the diagram makes
  interaction structure legible (offline vs. online work, sent-once vs. per-round).
  Number the diagram to match the box, or state that the numbering is independent.
- **SVG→PDF when no converter is installed:** render the diagram (e.g., from
  Mermaid) to SVG, then convert to a vector PDF with **headless Chrome**, sizing
  the print page to the SVG `viewBox` so the result is a single, tightly-cropped
  page; `\includegraphics` the PDF. This is `pdflatex`- and CI-safe — the
  `svg`/Inkscape route needs `-shell-escape` and is not CI-portable.
  - Mermaid gotcha: `;` is a statement separator and `&lt;` *contains* a `;`, so an
    HTML-escaped `<` also breaks parsing. Avoid `<` entirely (write `0..d-1`).
- **Commit figure source plus the build-input PDF** so figures are reproducible.
  Full-page appendix figures: `figure*[p]` with
  `\includegraphics[width=\textwidth,height=0.92\textheight,keepaspectratio]`.
- **Use one colorblind-safe palette** with semantic tokens (one color per block
  type), defined once in the preamble and reused by every figure and boxed env.

## 6. Preprint and double-blind strategy

- **Passive preprint is fine; active publicizing is not, while under blind review.**
  Posting to IACR ePrint / arXiv without promotion is standard and policy-compliant
  (reviewers are told not to search). A social-media post, a repository
  announcement, or naming the venue anywhere public is *active publicizing* — the
  strongest de-anonymization signal, especially for a solo author — and can be a
  policy violation that triggers desk-reject regardless of merit.
- **An early-reject date is not the close of the blind window.** The window closes
  at the *final* decision. "Wait until early-reject" only helps if rejected; a paper
  that advances is still blind until final notification.
- **Preprint servers allow revision** — post clean now, add "to appear at <venue>"
  only after the decision. The report number and timestamp lock priority
  immediately, so there is no cost to staying quiet during review.
- **De-anonymization checklist (blind submission → preprint):** restore the author
  block (name + affiliation + a `\thanks` footnote if the affiliation needs
  context); point the artifact link at the real repository; describe code as
  **"publicly available"** (not "open-sourced" — different commercial connotation)
  and name its license; keep prior-work citations in third person if that was the
  chosen framing (de-anonymizing self-citations is optional, not required).
- **Preprint metadata:** pick the single best category (e.g., `cryptographic
  protocols` for a PSI/MPC construction); keywords = the paper's own list plus the
  distinctive contribution terms a searcher would use; **leave the public Note
  blank** (never name the submission venue there); editor message blank or one
  neutral line.
- **The preprint's license is separate from the code license.** Prefer the minimal
  "author retains copyright" option so a future publisher agreement is
  unconstrained; if a Creative Commons license is forced, the most conservative is
  CC BY-NC-ND. CC licenses are **irrevocable** — do not over-commit while under
  submission.

## 7. Evaluation and measurement rigor

- **Smoke tests hide rate-based bugs.** A few-trials-per-cell smoke cannot see a
  1% error rate; use ≥100 trials per cell (and many random layouts) before any
  rate metric (FRR/FAR/accuracy) goes in the paper.
- **One moving piece per experiment.** Isolate a single variable per probe; this
  turns "the number is wrong somewhere" into a precise localization.
- **Compare against an oracle on identical inputs.** Run the trusted reference and
  the system under test on the *same* inputs; any divergence is the system's.
- **Quantify the mechanism before "fixing" it.** A back-of-envelope rate often
  shows a real-looking bug is orders of magnitude too rare to explain the observed
  effect — which prevents a confident-but-wrong fix.
- **Trust measurement over consensus.** A confident multi-reviewer/agent consensus
  can mis-attribute a cause; a direct experiment settles it. Run the experiment.
- **Reason about the failure *distribution*, not just its presence.** "Sporadic on
  fixed data" rules out deterministic causes and points at per-run randomness.
- **Beware build-cache hazards.** A stale binary silently runs old code; confirm
  the artifact actually recompiled before trusting a result.

## 8. Repository and commit hygiene

- **Logical commits** — one concern each; split unrelated changes even within a
  single session (a float-spacing tweak is not part of a new-figure commit).
- **Separate manuscript-only changes from repository-level changes.** Paper edits
  live on the paper branch; a repository relicense or build-config change is a
  repo-level decision that belongs on the main branch via its own small PR, so the
  main branch and any public artifact stay consistent independent of the paper.
- **Protect the main branch (PR-only).** Where server-side branch protection is
  unavailable (e.g., private repos without a paid plan), a local `pre-push` hook
  that rejects writes to the main ref is a serviceable backstop. Reconcile feature
  branches by rebasing onto the main branch after a merge; identical edits on both
  sides rebase cleanly.
- **Separate work tracks with prefixed topic branches** (`paper/…`, `chore/…`,
  `docs/…`) off one integrated main branch. Do not maintain long-lived parallel
  branches that each own a disjoint subset of files — they never reconcile, and the
  main branch never holds a coherent snapshot.
