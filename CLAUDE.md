# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A Simplified-Chinese LaTeX edition of Haggai Roitman's *The Hitchhiker's Guide to Agentic AI: From Foundations to Systems*. The Chinese text completed an **AI-assisted incremental sync to English Version 1.5 / arXiv `2606.24937v4` (2026-12-07)** on 2026-12-28, starting from the prior v1.4 Chinese revision. All four new/restructured chapters (9, 14, 20 and 31), the expanded 138-question quiz, quick reference and bibliography are integrated. All planned Stage 1–3 per-chapter content audits are complete. A fresh-context, read-only publication-readiness recheck then checked every new-only quiz item Q118–Q137 and conclusion addition against v4, reviewed all four new/restructured chapters, risk-sampled high-change older chapters, and independently inspected the Phase-4 artifact, logs and claims. Its confirmed local findings were resolved: a stray apostrophe in the Chapter 9 prefill was removed; two stale erratum annotations already superseded by v4's revised wording were retired and the errata record corrected; and the disclosure scope was broadened. Its one upstream observation (ROFT SWE-bench Pro reported as 26.8% in v4 What's New but 29.0% in the body table, faithfully mirrored in Chinese) is recorded as pending primary-source confirmation and was not guessed at or changed. After the source fixes and a subsequent 2026-12-29 revision of the PDF disclaimer/attribution front matter (p29 and `pdfauthor`), `python build.py --keep` rebuilt both PDFs at 779 pages, 10,685,521 bytes, MD5 `3832f16da7dc80475866e3a19784eeb7`. The revised disclaimer credits the original author, original Chinese translator and revision maintainer, scopes the original AI/human-review statements to their actual works, and replaces placeholder/personal contact details with the project Issues URL. The sync, recheck and acceptance are AI-assisted, not an independent human line-by-line proofread or a human domain-expert sign-off. Known presentation scope: much of the first-round v1.5-only material was appended as Chinese-only prose without per-line English `%` scaffolding — the four new/restructured chapters, several new subsections in existing chapters, Q118–Q137 and the conclusion additions; see the translation conventions below. `qa/v1.5-sync-report.md` and the current top of `qa/independent-review.md` are the authoritative scope and disposition records; the standalone recheck report is the historical snapshot it produced before fixes. Do not claim more than those records establish.

The repository is the translation and build project, not the English source. The canonical English LaTeX lives on arXiv; there is no vendored copy under version control. `book.bib` is the shared bibliography and includes entries added for v1.4 and v1.5.

Licensing and attribution are part of the project contract: CC BY-SA 4.0, original author Haggai Roitman, Chinese translation by Jiancong Zhu (@Chasing1020). Preserve both credits in `README.md`, `book.tex`, and the title/front matter.

## Build and verification

There is **no test suite**. Verification means building the PDF and auditing the LaTeX log.

```bash
# Windows (this environment has no make)
python build.py

# macOS / Linux
make dist          # xelatex -> bibtex -> xelatex x3, then copies book.pdf
python3 build.py   # same sequence, cross-platform

# Useful variants
python build.py --keep    # additionally keep .aux/.toc; book.log/book.blg are always retained
python build.py --clean   # remove intermediates and both PDFs
```

Outputs:

- `book.pdf` — internal build target
- `agentic-ai-guide-zh.pdf` — reader-facing PDF, same content
- `book.log`, `book.blg` — audit logs retained after a normal build

`build.py` uses `xelatex -interaction=nonstopmode -halt-on-error`, then BibTeX, then three more XeLaTeX passes (four total). The sequence is deliberate: it lets TOC, bookmarks, citations, and page references settle. BibTeX is a hard failure: a nonzero exit or an error summary in `book.blg` stops the build. Do not replace the sequence with `latexmk` or remove passes without rechecking the log.

After a build, the baseline is:

```bash
grep -n 'undefined\|Overfull\|Font shape\|Missing character' book.log
grep -E 'Output written' book.log
pdfinfo agentic-ai-guide-zh.pdf
pdffonts agentic-ai-guide-zh.pdf
```

Expected baseline for the accepted v1.5 local build (Windows/MiKTeX, final rebuild 2026-12-29, 779 pages): zero TeX errors, undefined citations/references, multiply-defined labels, missing characters or rerun requests; exactly two `TU/lmtt/bx/n` → `TU/lmtt/b/n` font-shape fallbacks for bold `\texttt` (log lines 1554–1555 and 1814–1815; input lines 187 and 4758); exactly two tiny overfull boxes: 0.111 pt in the glossary KTO row (log reports input lines 1216–1217 of `book.tex`) and 0.87877 pt in a narrow table cell at the end of a `tabularx` in `contents/part5.tex` (input line 7597). `book.blg` has only the two known empty-field warnings `nvidia_oo_agents_2026` (institution) and `watkins1989learning` (journal); BibTeX uses 707 of the 725 entries in `book.bib`. Two pre-existing tcolorbox `Using nobreak failed` warnings (input lines 4733 and 6118) and LaTeX release-date notices also remain in the accepted log; they are package notices, not TeX errors or missing glyphs. The final 2026-12-29 rebuild after the disclaimer, attribution and PDF-author metadata revision has the same baseline, 779 pages, both PDFs 10,685,521 bytes, MD5 `3832f16da7dc80475866e3a19784eeb7`, SHA-256 `5e3f326b485a4dcdb794e0eb43e7c61d8e3eeb7a369ba7ddc819bfc70c8bb97f`. Treat any new or larger overfull box, missing glyph, unresolved reference, or BibTeX error as a regression. `pdftotext` in this Windows/Poppler setup does not extract CJK even though `pdffonts` reports embedded Unicode fonts; use a PDF library such as `pypdf` when checking Chinese copyability.

`make arxiv-check` is intentionally obsolete: it invokes `pdflatex`, but `book.tex` depends on `xeCJK`/XeLaTeX. Do not use it.

CI (`.github/workflows/build.yml`) runs `make dist` in the pinned `texlive/texlive:TL2025-historic` container, installs `make` and Noto CJK fonts, verifies the required CJK families, checks the build log for undefined references/missing glyphs, uploads `agentic-ai-guide-zh.pdf`, and attaches it to a GitHub Release on `v*` tags. Pushes to `main` and `update-latest-zh` trigger the build. BibTeX failures are fatal in both `Makefile` and `build.py`.

## Source layout

- `book.tex` — preamble, title page, front matter (disclaimer, author, In Memoriam, preface, introduction, GAS running-example chapter, acronym glossary), then `\input{contents/part1}` … `part6`, bibliography, `\appendix`, `\input{contents/appendix-math}`.
- `contents/part1.tex`–`part6.tex` — the six book parts; chapters are numbered automatically in document order.
- `contents/appendix-math.tex` — Appendix A, “数学基础”.
- `figures/` — images named `fig_NNN_short-name.png`; the English source's numbering is preserved.
- `book.bib` — shared bibliography.
- `build.py`, `Makefile`, `.github/workflows/build.yml` — local and CI build paths.
- `README.md` — reader-facing structure, build instructions, attribution.
- `qa/independent-review.md` — tracked QA and acceptance reports. Its top section records the post-recheck final disposition and rebuilt artifact (2026-12-28); the next section is the prior Stage 4 self-acceptance snapshot before independent review, and the retained lower section is the historical eighth-round independent review of v1.4. Earlier 679-page or old-hash figures must not be read as current.
- `qa/source-errata.md` — inherited v1.4 errata with v1.5 disposition: item 5 (GRPO compute saving) and the third-round P2-1 length-normalization wording are superseded by upstream v4 revisions and retired as current annotations; the other corrections remain. Also records the unresolved upstream ROFT number discrepancy as pending, not as a Chinese edit.
- `qa/terminology.md` — terminology conventions, exceptions, and replacement-safety notes, including the v1.5 additions.
- `qa/v1.5-sync-report.md` — authoritative v1.5 scope, per-unit evidence, known caveats, final build hash, and acceptance record.
- `qa/v1.5-pre-release-independent-recheck.md` — the independent read-only reviewer's report content as received (only Markdown trailing whitespace was normalized). It is a historical snapshot of pre-fix commit `fe41220` / PDF MD5 `a759fe35c796b132ccf590eb6831c32e`; do not treat its old hash as the current artifact. Its confirmed local findings are closed and the rebuilt hash is recorded in the top section of `qa/independent-review.md`.

### Chapter numbering is a manual invariant

The book has 35 numbered chapters plus Appendix A. `The Guardian Angel System` and `In Memoriam` are `\chapter*` (unnumbered). Part I is Chapters 1–3, Part II 4–14, Part III 15, Part IV 16, Part V 17–32, Part VI 33–35. Version 1.5 inserts System One Models as Chapter 9, Synthetic Data Engines as Chapter 14, Context Engineering and Enterprise Semantics as Chapter 20, and Durable Agent Runtimes and Production AgentOps as Chapter 31.

Chapter numbers are **not** generated into prose. Chinese prose, quiz “复习” lines, and the GAS roadmap hardcode numerals such as `第 20 章`. If a chapter is inserted, removed, or reordered, search and update all such references, the Part descriptions in `book.tex`, the roadmap in the GAS chapter, and Part VI quiz/quick-reference references. The v1.5 sync moved the former Chapter 8 calibrated-decision subsections into new Chapter 9 and shifted later chapters; recheck all hard-coded numerals after any further edit. Prefer `\ref{}`/`\hyperref{}` for new cross-references.

### Translation conventions

The inherited files use a bilingual layout: the English source is kept as a `%` comment immediately above the Chinese translation. These comments are source material, not stale comments to delete. Preserve labels, `\cite` keys, code identifiers, equations, table structures, and figure paths exactly; translate visible prose, captions, box titles, and code comments.

**Known first-round scope (v1.5):** much of the first-round v1.5-only text was appended as Chinese-only active prose without per-line English `%` scaffolding. This includes the four new/restructured Chapters 9, 14, 20 and 31 as a whole (Chapter 20 keeps only one English opening note; Chapter 14's `%` lines are separators/TikZ notes, not source pairs), several new subsections in existing chapters (for example Self-Retrospection, Multi-Harness RL and Harness-R1), the 20 new-only quiz questions Q118–Q137, and the added open-problems/further-reading prose in the conclusion. This is a presentation scope, not evidence of omission: content was checked against v4, and the independent read-only recheck covered all Q118–Q137, the conclusion additions and all four chapters. Do not delete these passages for lacking comments or fabricate source comments. Inherited bilingual paragraphs keep their English comments; continue the usual bilingual convention for other edits.

Terminology is deliberately mixed: technical terms and proper names stay in English where the existing translation does so (`Agent`, `Transformer`, `Token`, `harness`, `policy`, `reward`, `schema`, `MCP`, `A2A`). Follow the surrounding chapter rather than introducing a new Chinese term for an established English one.

Box environments are declared in `book.tex` and used throughout: `keybox`, `intuitionbox`, `warningbox`, `examplebox`, `questionbox`. Each main chapter carries one `GAS 关联（GAS Connection）` keybox (new v1.5 chapters include their own); these boxes contain cross-chapter `\hyperref` links and are easy to break when labels move.

Labels are mostly English slugs inherited from the English source. Duplicate/legacy labels exist (for example a framework-comparison section has a `-dup2` variant); check for label collisions before adding one.

### Font handling

`book.tex` selects CJK fonts at compile time with `\IfFontExistsTF`:

1. Noto Serif/Sans CJK SC (Linux/CI)
2. Noto Serif/Sans SC (common on Windows)
3. Songti SC / PingFang SC / STFangsong (original macOS setup)
4. SimSun / Microsoft YaHei / FangSong (Windows fallback)

Do not hardcode a single macOS font, and do not reintroduce CI `sed` rewriting of `book.tex`. Windows local builds and CI can legitimately differ in font metrics and page breaks; that is expected.

## Editing gotchas

- Quick Reference is a separate chapter with its own `align` blocks. When splitting a long equation, add `\notag` to continuation rows so the equation counter stays aligned with the English source; recheck nearby numbers after edits.
- `book.bib` is generated/edited by hand and BibTeX will silently produce incomplete entries if brace matching is wrong. Run BibTeX and check `book.blg` after bibliography changes.
- The `Makefile` purges intermediates before each build; `build.py` purges before the build and, unless `--keep`, deletes most intermediates afterward, but always retains `book.log` and `book.blg` for auditing. `.bbl` is ignored by Git and regenerated; do not commit it.
- Several source-inherited mathematical/technical errors are documented in `qa/source-errata.md`. They were inherited from the English v1.4 source and are preserved/corrected as recorded there during the v1.5 sync.
- Verified errors inherited from the English source may be corrected in the Chinese edition. Validate mathematical and technical corrections against derivations, primary papers, or authoritative sources. Document substantive corrections in Git commits or concise LaTeX comments. Distinguish source errata from translation errors and avoid speculative changes.
- PDFs and build logs are untracked build artifacts. Do not add them to Git.
- For terminology changes, find and review all matches in context before editing; never use unchecked global replacements. After editing, inspect the full Git diff and scan for duplicated characters, malformed phrases, unexpected spaces, terminology inconsistencies, and semantic changes. Verify affected PDF pages.
- Errata have a lifecycle, not a blanket “preserve everything” rule. Check whether upstream already absorbed or superseded a correction. Current status lives in `qa/source-errata.md`: active corrections stay in the Chinese text; superseded annotations are retired rather than left contradicting the active translation; upstream inconsistencies with no primary-source resolution are recorded as pending and never guessed at. Do not restore an old Chinese sentence merely because it once appeared in an erratum.
- Treat the public attribution surface as one coordinated contract: README, LICENSE, PDF p29 disclaimer and `pdfauthor` metadata must name the original author Haggai Roitman, original Chinese translator Jiancong Zhu (@Chasing1020), and revision maintainer Rhys Lin (@vp113). Original AI/human-review statements apply only to the original work or original translation they describe. Keep placeholder or personal email addresses out of the active disclaimer; feedback for this revision goes to the project GitHub Issues. AI assistance, non-endorsement and the limits of verification must stay explicit.
- Keep README concise and reader-facing, modeled on the original Chinese project's length and structure. Put detailed per-unit evidence and hash history in QA files, not in README. When the artifact changes, update current-facing status in README/CLAUDE/QA while leaving earlier hash records explicitly marked as snapshots.
- Count only within the correct scope. Quiz `questionbox` = 138 in `contents/part6.tex`; the other 13 same-named boxes are discussion boxes. `pypdf` may omit box-title digits or flatten math, so pair extraction with source counts and rendered pages. Custom chapter labels are confirmed from `book.aux` `\newlabel`, not from `named_destinations`; font records distinguish “embedded” (54) from “has a Unicode ToUnicode map” (48).

## Branches, releases and maintenance workflow

### Current published state

As of 2026-12-30 the maintained GitHub repository is `vp113/agentic-ai-guide-zh-latest` (renamed from the former `...-vp113` suffix; GitHub redirects the old URLs). The local `origin` uses `https://github.com/vp113/agentic-ai-guide-zh-latest.git`. The default branch is `main`; `main`, `update-latest-zh` and `sync-v1.5-zh` were aligned on the published `v1.5-zh.2` release commit. A later documentation-only commit may put branch tips ahead of that tag; that does not invalidate the tagged artifact.

Release history:

- `v1.4-zh.1` — historical English-v1.4 Chinese edition, 679 pages in its own environment; not current.
- `v1.5-zh.1` — first published v1.5 edition with the independent-review fixes and pre-disclaimer PDF. Retain the tag/release as history; it is not the current recommended PDF.
- `v1.5-zh.2` — current v1.5 delivery with the revised p29 disclaimer, explicit three-party attribution and expanded `pdfauthor`. Final locally validated artifact: 779 pages, 10,685,521 bytes, MD5 `3832f16da7dc80475866e3a19784eeb7`, SHA-256 `5e3f326b485a4dcdb794e0eb43e7c61d8e3eeb7a369ba7ddc819bfc70c8bb97f`.

Never move, delete or silently replace a published tag to rewrite history. A content or front-matter fix gets a new annotated patch release such as `v1.5-zh.N`, following the existing `v1.5-zh.*` naming. Published release assets are delivery artifacts, not rebuild scratch space.

### Future upstream syncs and review

- Start from the repository's current Chinese source and compare the old and new English upstream versions. Apply only the necessary incremental changes to existing Chinese translations; translate new chapters only when they are genuinely new. Do not regenerate or wholesale re-splice the book.
- Work in the main process, one logical unit at a time. Earlier parallel shard-and-splice attempts lost environment closings/labels and introduced control characters; that was an execution error, not an upstream defect. If subagents or autonomous reviewers are proposed, obtain the user's agreement first and keep them read-only unless edits are explicitly delegated.
- Keep scratch comparisons, extraction files, patches and checkpoints outside the tracked repository. For each unit: minimal patch → static source counts/encoding and label checks → full `python build.py --keep` when source changes → audit log against the baseline above → targeted `pypdf` extraction and rendered-page inspection where risk warrants → QA record → local commit/checkpoint. Docs-only edits do not require a rebuild if the validated artifact is unchanged.
- Before a release, use a bounded independent read-only review with fresh context: prioritize new-only text lacking bilingual scaffolding, then high-risk new chapters/formulas/data, retained errata, and artifact/report claims. The reviewer's report is evidence to triage, not an instruction to accept blindly; decide each finding against upstream text and history. This complements, and does not replace, human expert proofreading.

### Publishing and attribution

- User authorization from the v1.5 release work covers local commits and the published GitHub updates already made. Do not push, open PRs, alter repository settings, create releases or change assets unless the user asks for that publication step. Never force-push or access GitHub merely because a build or review is convenient.
- `gh` CLI is not installed in this environment; authenticated GitHub REST requests and `git push` work through the stored Git credentials. Never print, commit or place tokens in files. GitHub CLI/API tokens should stay in process memory only.
- Pushing `main`, `update-latest-zh` or a `v*` tag triggers `.github/workflows/build.yml`. A tag also runs `softprops/action-gh-release` with `GITHUB_TOKEN`, which automatically creates a release authored by `github-actions[bot]`. The project's established presentation is a release authored by maintainer `vp113`; after the workflow succeeds, the maintainer-published release is recreated/updated under the authenticated user with full notes, if the user has asked for delivery.
- CI uses Linux TeX Live/Noto and may paginate differently from the validated Windows/MiKTeX artifact (the v1.5 CI build produced 780 pages while the accepted local PDF is 779). Do not attach an unreviewed CI variant as the canonical download. Upload the actually validated local `agentic-ai-guide-zh.pdf`, verify GitHub's reported SHA-256 against the local file, download it again from the public URL and compare bytes. Report CI success and artifact provenance honestly.
- After publishing, re-read remote refs and raw docs/metadata. Keep generated PDFs and logs untracked; staging must include only intended source/docs files.
