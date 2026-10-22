# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

Not a software project: it is a self-study question bank for the **Bangladesh Bank Assistant Director (ICT)** exam. There is no build, lint, or test tooling. Work here means writing and editing Markdown study notes (and regenerating their PDFs).

## Layout

- `00 - Syllabus/wholesyllabus.png` is the source of truth for topics. The numbered folders `01`–`13` mirror its 13 topics in order; `14 - Extra - Automata Theory` is outside that syllabus and kept from earlier prep.
- Each topic folder holds one `<Short>_Exam_Questions.md` (e.g. `DSA_`, `OOP_`, `DBMS_`, `Networking_`, `OS_`, `Automata_`) plus a same-named `.pdf` export. All 14 topics have notes and PDFs.
- `README.md` is the syllabus index: one table row per topic with its sub-topics and a status (✅ notes ready, 🔗 partly covered by another folder's notes, ⬜ not started). **Update the status cell whenever notes are added for a topic.** `README.pdf` is its export.

## Structure of a question-bank file

New topic files should follow the existing ones (`01 - Data Structures and Algorithms/DSA_Exam_Questions.md` is a good template):

1. `# <emoji> <Topic>: Question Bank for Bangladesh Bank AD (ICT)`
2. A blockquote with the **syllabus basis** (the sub-topics copied from `wholesyllabus.png` / README row), reference textbooks, a "How to use" line, and the legend: ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority), 🧮 = numerical / trace problem.
3. `## 📑 Table of Contents` with anchor links.
4. `# Part A: MCQ (Preliminary)`, split into `## A1. …`, `## A2. …` sections by sub-topic. Each MCQ is numbered continuously across sections:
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
   (The blank line after `<summary>` is required for the Markdown inside to render.)
5. `# Part B: Written …` with `### Qn. ⭐⭐ <question>` headings and full model answers: comparison tables (aim for 5+ rows on "differentiate" questions), formula-first worked numericals, and ASCII/box-drawing diagrams in code blocks.
6. `# Part C: Last-Minute Cheat Sheet`: dense bullet list of facts and traps.

Style: answers use `**Bold label:** explanation`; colons are preferred over em dashes. Coverage of a topic in another folder is cross-referenced rather than duplicated (e.g. Data Communication points to the Networking notes' sections A2, A3, Q16–Q22).

## PDFs

PDFs are printed from rendered Markdown with headless Microsoft Edge (PDF title = file name with spaces, e.g. "DBMS Exam Questions"). No export script is checked in; the 2026-10 exports used this pipeline:

1. Rewrite `<details><summary>Answer</summary>` → `<div class="answer"><div class="answer-label">Answer</div>` and `</details>` → `</div>`, so answers print expanded in a green box.
2. `pandoc -f gfm -t html5 --standalone --self-contained --highlight-style=tango --css style.css` (A4, 15 mm margins; blue `#0b3d91` headings; each `#` Part starts a new page; code blocks at 8pt so ~100-char ASCII diagrams fit).
3. `"/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge" --headless --disable-gpu --no-pdf-header-footer --print-to-pdf=<out.pdf> file://<in.html>`

Markdown gotcha: consecutive text lines merge into one paragraph, so step-by-step derivations need a trailing `\` (hard break) on each line. After editing a `.md`, regenerate its PDF or say that it is now stale.
