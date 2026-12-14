# Academic-writing skill, 0.15.0

Add `tis-academic-writing` as the fourteenth skill. Scope is academic research writing in the social and behavioral sciences and adjacent fields: choosing and framing a research problem, design and variables, reading research, planning and revising sections, searching literature, evaluating sources, citing, proofreading, and publishing. It is not a translation or interpreting skill.

## Source base

Absorb the 56 pages of the USC Libraries *Organizing Your Social Sciences Research Paper* guide (author Robert V. Labaree; pages last updated 4 November 2026). Fetch and read every page; record URL, HTTP status and extraction result in a public ledger. Rewrite the methodology and structure in Chinese as actionable workflows: when to use, how to proceed, checklists, common errors. Do not copy paragraphs or produce a bare link index. Each substantive section carries `来源：USC Libraries Writing Guide — <title>（<URL>）`. Mark USC-specific claims and dated guidance; course, assignment and target-journal requirements take precedence.

## Structure

- `SKILL.md`: task routing, shared workflow, output contract, boundaries, references.
- `references/01-topic-and-research-design.md`: purpose, problem types, research questions, narrowing/broadening, timeliness, designs, design flaws, variables, reading research, pre-writing preparation, glossary.
- `references/02-academic-language-and-critical-thinking.md`: academic style, tone, evidence, critical thinking.
- `references/03-paper-structure.md`: title, outline, paragraph, abstract, executive summary, introduction, CARS, background, theoretical framework, literature review, methodology, qualitative/quantitative methods, insiderness, results, non-textual elements, discussion, limitations, conclusion, appendices.
- `references/04-literature-search-and-source-evaluation.md`: search strategy, citation tracking, alerts, source evaluation, primary/secondary/tertiary sources, scholarly/popular/trade, reading research, tutorials.
- `references/05-citation-and-integrity.md`: reasons and mechanics of citation, plagiarism, notes, further readings, bibliography, acknowledgments.
- `references/06-revision-and-language-norms.md`: proofreading, common grammar errors, concision.
- `references/07-publishing-and-ai.md`: publishing workflow, peer review, generative-AI use, closing advice.
- `references/sources.md` and `references/source-metadata.json`: complete 56-link ledger with status, date, group and note.
- `references/voice-and-interaction.md`: byte-identical copy of `docs/voice-and-interaction.md`.

## Boundaries

- No whole-paper ghostwriting, fabricated study, data, result, citation, ethics approval or author statement. Work from user material; when only a topic or notes exist, give questions, structure and checklists.
- Translation, interpreting and bilingual diagnosis stay in the existing `tis-*` skills. English usage evidence goes to `tis-usage-evidence`/`tis-real-english`; plain-language rewriting to `tis-plain-language`; medical manuscripts to `tis-medical-paper` by default, with cross-reference only.
- Do not claim a source was read when only a search result or memory was used. Distinguish source-read, user-supplied, inferred and unverified.
- USC guidance is a teaching source, not an institutional mandate or a universal style manual. Citation format follows the user's discipline and required style.

## Registration and release

Register the skill in `tools/validate.py`, `tools/sync_installed.py`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `README.md`, `skills/tis/SKILL.md` and `skills/tis-update/SKILL.md`. Bump `VERSION`, `UPDATE.json`, plugin and marketplace versions to `0.15.0`; add release notes and sharing copy. The validator checks the fourteenth name, README count, source-ledger completeness, group-file presence and local link integrity.

## Acceptance

1. All 56 URLs return HTTP 200 and yield extracted text; failures, if any, are listed with reasons.
2. All seven groups exist; every group maps to the ledger; key topics are covered and source-attributed.
3. `python3 tools/validate.py` and the CI command set pass locally; results are reported with actual output.
4. The skill is discoverable through the plugin, marketplace, router, README and sync allowlist.
5. Changes are local only: no commit, push, PR, publication or global configuration change.
