---
name: code-review
description: "Review pull requests and diffs in acs-tex — the IEEEtran LaTeX paper on speculative-execution attacks — against the rios0rios0/guide standards, with extra weight on the compilation cycle, bibliography integrity, and the Portuguese-first language setup. Use when reviewing a PR, a branch, or staged changes here."
---

# Code review — `acs-tex`

`acs-tex` holds an IEEE conference paper written in Brazilian Portuguese with `IEEEtran`, a BibTeX bibliography, and C code listings drawn from Spectre proofs of concept. There is no build system — the document is compiled by hand in four passes.

## When to use this skill

Use it whenever you are asked to review a pull request, a diff, a branch, or staged changes
in this repository — and before opening a pull request of your own, as a self-check. It is a
**review** skill: it produces findings, not commits.

## Source of truth

The canonical engineering standards live in the
**[rios0rios0/guide wiki](https://github.com/rios0rios0/guide/wiki)**. This file is a
repo-tailored index into that guide plus the rules that only apply here. Precedence, highest
first:

1. This repository's `AGENTS.md`, `.github/copilot-instructions.md`, and `CONTRIBUTING.md` —
   they describe *this* codebase and its load-bearing invariants.
2. The **rios0rios0/guide** wiki — the shared standard.
3. General language idiom.

When the guide and a general convention disagree, the guide wins. When this file and the
guide disagree, the guide wins and this file should be corrected in the same pull request.

### Guide pages that apply here

| Topic | Page |
|-------|------|
| Git Flow — branches, commits, SemVer, breaking changes | [Git-Flow](https://github.com/rios0rios0/guide/wiki/Git-Flow) |
| Documentation & Change Control — changelog and docs discipline | [Documentation-&-Change-Control](https://github.com/rios0rios0/guide/wiki/Documentation-&-Change-Control) |
| CHANGELOG Formatting — capitalisation and backticks | [CHANGELOG-Formatting](https://github.com/rios0rios0/guide/wiki/CHANGELOG-Formatting) |
| Security — OWASP checklist, secret hygiene, SAST | [Security](https://github.com/rios0rios0/guide/wiki/Security) |
| CI & CD — pipeline stages and the local quality gates | [CI-&-CD](https://github.com/rios0rios0/guide/wiki/CI-&-CD) |
| Code Style — baseline naming and the operations vocabulary | [Code-Style](https://github.com/rios0rios0/guide/wiki/Code-Style) |

## How to run the review

1. **Establish the range.** Resolve the default branch with
   `git symbolic-ref refs/remotes/origin/HEAD` (strip `refs/remotes/origin/`; fall back to `main`),
   then read the diff with `git diff <default>...HEAD` and the file list with
   `git diff <default>...HEAD --name-only`.
2. **Read whole files, not just hunks.** A hunk cannot show an undefined `\ref`, a `\cite`
   with no `references.bib` entry, or a listing whose caption no longer matches its file. Open
   every changed file in full, plus `references.bib` and every listing a changed
   `\lstinputlisting` points at.
3. **Check the change set as a unit** — not only the code. A change that alters behaviour,
   configuration, or architecture is incomplete without its changelog entry and its
   documentation update, and that omission is a finding in its own right.
4. **Map every finding to a rule.** Each finding must name the rule it breaks and link the
   guide page (or the repository file) that states it. A comment that cannot be traced to a
   rule is a suggestion, not a defect — label it as such.
5. **Report, do not rewrite.** Produce the review in the output format below. Only edit files
   when the request explicitly asks for fixes.

## What matters most in `acs-tex`

These are the checks that catch real defects in this repository. Work through
them before the generic ones.

- **The four-pass cycle is required**: `pdflatex` → `bibtex` → `pdflatex` → `pdflatex`. A pull request that changes citations or cross-references must have gone through it — a single pass leaves `??` markers and stale references in the PDF.
- **Every `\cite{}` needs an entry in `references.bib`**, and every entry should be cited. An undefined citation compiles with a warning and prints as `[?]`.
- **The document class is fixed**: `\documentclass[conference]{IEEEtran}`. Changing class or options silently reflows the whole paper and can break the submission format.
- **Language setup is Portuguese-first**: `\selectlanguage{brazil}` with English loaded as a secondary `babel` language, and UTF-8 input encoding. A change that reverses this breaks hyphenation and the auto-generated section labels.
- **Code listings use the shared style** loaded with `\usepackage{listings/c/style}`; new samples live under `listings/` and follow the same pattern rather than carrying inline `lstset` overrides.
- **The section order is fixed** — Introdução, Fundamentação Teórica, Trabalhos Relacionados, Metodologia, Experimentos, Resultados, Conclusão, then Agradecimentos, the bibliography, and the code appendix. Reordering it is a structural change worth stating in the pull-request description.
- **Do not commit build artefacts** (`.aux`, `.log`, `.out`, `.bbl`, `.blg`, `.toc`), and check whether the generated PDF is meant to be committed before adding one.
- **Check the log for overfull and underfull boxes** on any change to figures, tables, or listings — a silently overflowing line is how a listing runs off the page in the printed proceedings.
- **The subject matter is published academic research.** Listings reproduce known public proofs of concept; keep the framing academic and attributed.

### Commands a reviewer should be able to quote

```bash
cd "Execução Especulativa - Limites da Exploração de Informações Sensíveis/article"
pdflatex document.tex
bibtex document
pdflatex document.tex
pdflatex document.tex
```

## Tests

There is no test tooling. Verification is the full four-pass compile with a clean `.aux`, a read of the log for undefined references and overfull boxes, and a visual check of the affected pages in the PDF.

## Documentation and change control

See [Documentation & Change Control](https://github.com/rios0rios0/guide/wiki/Documentation-&-Change-Control) and
[CHANGELOG Formatting](https://github.com/rios0rios0/guide/wiki/CHANGELOG-Formatting).

This repository uses **chlog fragments**. `CHANGELOG.md` is generated and is never edited by
hand.

- Every change ships a fragment created with `chlog new --kind <Kind> --body '…'`, staged in
  the **same commit** as the code. Kinds: `Added`, `Changed`, `Deprecated`, `Removed`,
  `Fixed`, `Security`.
- A backward-incompatible change to the public interface additionally carries `--breaking`.
  The kind alone never triggers a major bump.
- A hand-edited `CHANGELOG.md`, or a code change with no fragment under
  `.changes/unreleased/`, is a **Critical** finding — `chlog check` fails the build for it.
- Fragment bodies start with a lowercase verb in simple past tense, capitalise proper nouns
  (GitHub, Go, Docker), and wrap code identifiers and versions in backticks.
- `README.md` is updated whenever usage, setup, configuration, or architecture changes;
  `AGENTS.md` and `.github/copilot-instructions.md` whenever the workflow, commands, or
  structure changes. `CLAUDE.md` stays the single import line `@AGENTS.md`. Documentation and
  code ship in one commit.

## Git Flow and pull-request hygiene

See [Git Flow](https://github.com/rios0rios0/guide/wiki/Git-Flow) and [Merge Guide](https://github.com/rios0rios0/guide/wiki/Merge-Guide).

- Branch names are `feat/`, `fix/`, `refactor/`, `chore/`, `test/`, or `docs/` followed by a
  ticket ID or a short slug — `feat/TICKET-000`, `fix/input-mask`.
- Commit subjects are `type(SCOPE): message`: simple past tense (`added`, `fixed`, `changed`,
  `removed`), lowercase first word, no trailing period, code identifiers in backticks.
- Branches are synchronised with `git rebase`, never `git merge`. A merge commit from the
  default branch inside a feature branch is a finding.
- Breaking changes are flagged in **three** places: the commit footer
  (`**BREAKING CHANGE:** …`), the changelog, and the pull-request description. One or two of
  the three is not enough.
- Versions follow [SemVer](https://semver.org/): MAJOR for incompatible changes, MINOR for
  features, PATCH for fixes.

## Security

See [Security](https://github.com/rios0rios0/guide/wiki/Security).

- **No hard-coded secrets.** API keys, tokens, passwords, and private keys belong in
  environment variables or a secret manager — never in source, tests, fixtures, or the
  changelog. A secret that reaches a commit must be rotated, not merely deleted.
- **Never write a PEM header sentinel or a realistic key shape into a fixture**
  (GitHub `ghp_` prefixes, OpenAI `sk-` prefixes, AWS `AKIA` prefixes, Slack `xoxb`
  prefixes, JWT-shaped strings, or the dashed `BEGIN …` banners). Gitleaks matches
  the shape, not the value, so a placeholder that merely *looks* like a credential
  fails the pipeline. Use inert placeholders such as `fixture-token-placeholder`.
- **Suppressions must be justified.** Entries in `.gitleaksignore`, `.trivyignore`,
  `.semgrepignore`, or `.codeql-false-positives` need a fingerprint, a dated comment, and a
  reason. A suppression added to silence a real finding is a Critical.
- Validate and sanitise every external input; use parameterised queries; apply least
  privilege; keep secrets out of logs.
- Dependency manifest changes are reviewed for new transitive vulnerabilities. When a fix
  exists, bump the version rather than suppressing the finding.

## What not to flag

A review that raises noise gets ignored. Do not report these:

- The Portuguese prose and Portuguese section names — the paper's language is deliberate.
- The vendored `IEEEtran.cls` and `IEEEtran*.bst` files.
- The absence of `make`, lint, or LaTeX compilation in CI.
- Anything the guide does not require and this file does not list, unless it is a genuine correctness or security defect — say so plainly and label it a Suggestion.

## Review output format

```
## Code review: <branch or PR>

### Critical (must fix before merge)
- `path/to/file.ext:LINE` — <what is wrong> — violates <rule> (<guide page or repo file>)

### Warning (should fix)
- `path/to/file.ext:LINE` — <what is wrong> — violates <rule>

### Suggestion (optional)
- `path/to/file.ext:LINE` — <improvement>

### Change-control checklist
- [ ] Changelog entry present for every behavioural change
- [ ] `README.md` updated if usage, setup, or architecture changed
- [ ] `AGENTS.md` and `.github/copilot-instructions.md` updated if the workflow, commands, or structure changed
- [ ] Commit messages follow `type(SCOPE): message` in simple past tense
- [ ] Breaking changes flagged in the commit footer, the changelog, and the PR description

### Verdict: APPROVE / REQUEST CHANGES
<one paragraph: the blocking findings, or why the change is ready>
```

## Severity

| Severity       | Use for                                                                                                                            |
|----------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Critical**   | A leaked secret, a missing changelog fragment or a hand-edited `CHANGELOG.md`, a load-bearing invariant broken (document class, language setup, listing style). |
| **Warning**    | An undefined or unused citation, an overfull box in a figure, table, or listing, a committed build artefact, naming that departs from the guide, a stale README or instructions file. |
| **Suggestion** | Readability, consistency with neighbouring modules, and performance ideas that no rule mandates.                                     |

Rank findings most severe first, and state plainly when nothing blocks the merge — an empty
Critical section is a valid, useful review.
