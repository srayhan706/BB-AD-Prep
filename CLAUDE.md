# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

Not a software project: it is a self-study question bank for the **Bangladesh Bank Assistant Director (ICT)** exam. There is no build, lint, or test tooling. Work here means writing and editing Markdown study notes (and regenerating their PDFs).

## Layout

- `00 - Syllabus/bb ad ict syllabus.pdf` (BB circular 95/2026) is the source of truth: Preliminary = ICT 70 + GK 10 + IQ & Math 20 (MCQ, −0.25 per wrong answer); Written = ICT 150 + English writing, translation, statistics, math. Its ICT list sets the topic scope; `wholesyllabus.png` is the older, finer-grained sub-topic list. `49th_BCS_CS_MCQ_Solutions.pdf` is a past paper (source material, not an export: never regenerate or overwrite it).
- The repo is split by exam stage:
  - `Preliminary/ICT/01`–`13` follow the circular's ICT list (`14 - Extra - Automata Theory` is outside it); `Preliminary/IQ and Mathematics/` holds `IQ_MCQ` and `Math_MCQ`. Each folder has one `<Short>_MCQ.md` + same-named PDF. These are MCQ-only.
  - `Written/ICT/01`–`14` are the original topic folders (`15` Fintech/Payment/CBDC and `16` Emerging Tech/Big Data were added later for topics new in the circular) (old numbering, which differs from Preliminary's). Each `<Short>_Written.md` keeps Part B (written Q&A) and Part C (cheat sheet); its Part A MCQs were moved to the matching Preliminary file. `04` also has `IP_Address_Problems.md`. `14` also holds `Automata Theory 2024 - 2025v2 .pdf`, source course material, not an export: never regenerate or overwrite it.
- `Notes/` holds detailed study notes (`NN_<Short>_Notes.md` + PDF, ~900–1,200 lines each) for the 12 P1/P2 ICT topics, all in the format of `01_Networking_Notes.md`: H1 `…: Detailed Notes for Bangladesh Bank AD (ICT)`, a blockquote (priority, syllabus sub-topics, practice/written file paths, priority key), `## 📑 Contents`, numbered `## 🔴/🟠/🟢 N. …` sections with `### N.M` subsections, and a final `## ⚠️ N. Exam traps and quick revision` (numbered traps + a quick revision table). `NN` is the priority rank from `Preliminary/Study_Priority_Guide.md`, not the syllabus number; **📝** marks frequently asked MCQ points. Cross-reference other notes (e.g. "see `06_Security_Notes` §9") instead of repeating them.
- Old-to-new mapping for MCQs: CFA + Microprocessor → Preliminary 02 Digital Logic; PF + OOP → 04 Programming; Networking + IP_Address_Problems → 09 Networking; Web → 06; Security → 07; Cloud → 13.
- `README.md` is the index (exam pattern, per-file question counts, ✅/🔗/⬜ status). **Update its counts/status whenever questions or notes are added.** `README.pdf` is its export.

## Structure of a Preliminary MCQ file

`# <emoji> <Topic>: Preliminary MCQ Bank for Bangladesh Bank AD (ICT)`, a blockquote (syllabus basis from the circular + sub-topics, reference texts, how-to-use with the marking scheme, ⭐/🧮 legend), `## 📑 Table of Contents`, then `# Part A: Core MCQs` (moved from the old notes) and `# Part B: Practice Set` (newer questions), each split into `## A1. …` / `## B1. …` sections. Files with no moved MCQs (Emerging Tech, Fintech, IQ, Math) have a single `# Part A: MCQ`. Each bank ends with a `Previous-Exam Questions` section (Digital Logic also has `Basic Electronics`): questions from past papers, each stem marked 📜 and ending with its source in italics, e.g. `*(BB AD ICT 2025)*`; the section intro lists past-exam items already covered elsewhere in the file. Add new past-paper questions there, checked against the analysis in section 7 of `Preliminary/Study_Priority_Guide.md`. MCQs are numbered continuously through the whole file:

```markdown
**3.** ⭐ The postfix form of `A + B * C` is:
- (a) `AB+C*`
- (b) `ABC*+`
- (c) `+A*BC`
- (d) `AB*C+`

<details><summary>Answer</summary>

**(b) `ABC*+`:** short explanation of why, plus the common trap.
</details>
```
(The blank line after `<summary>` is required for the Markdown inside to render.) When adding questions, renumber everything after the insertion point and check the question doesn't repeat an existing one in that file. Verify numerical/code-output answers by computing or running them; Bangladesh-specific facts (payment-system launch years, laws, limits) change by circular, so prefer stable facts and leave out exact limits you are not sure of.

## Structure of a Written file

H1 `…: Written Question Bank …`, blockquote, TOC, then `# Part B: Written …` with `### Qn. ⭐⭐ <question>` headings and full model answers (comparison tables with 5+ rows on "differentiate" questions, formula-first numericals, ASCII diagrams in code blocks) and `# Part C: Last-Minute Cheat Sheet`. Part letters start at B because Part A moved out; keep them so `Qn` cross-references stay valid.

Style: answers use `**Bold label:** explanation`; colons are preferred over em dashes. Cross-reference coverage in another file rather than duplicating it.

## PDFs

PDFs are printed from rendered Markdown with headless Microsoft Edge (PDF title = file name with spaces, e.g. "DBMS MCQ"). No export script or `style.css` is checked in (recreate the CSS from the specs in step 2, in the scratchpad, not the repo); the 2026-10 exports used this pipeline (pandoc 2.12 at `/opt/anaconda3/bin/pandoc`):

1. Rewrite `<details><summary>Answer</summary>` → `<div class="answer"><div class="answer-label">Answer</div>` and `</details>` → `</div>`, so answers print expanded in a green box.
2. `pandoc -f gfm -t html5 --standalone --self-contained --highlight-style=tango --css style.css` (A4, 15 mm margins; blue `#0b3d91` headings; each `#` Part starts a new page; code blocks at 8pt so ~100-char ASCII diagrams fit).
3. `"/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge" --headless --disable-gpu --no-pdf-header-footer --print-to-pdf=<out.pdf> file://<in.html>`

Markdown gotcha: consecutive text lines merge into one paragraph, so step-by-step derivations need a trailing `\` (hard break) on each line. After editing a `.md`, regenerate its PDF or say that it is now stale.
