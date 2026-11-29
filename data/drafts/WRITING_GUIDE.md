# 好问题 2026-11-23 scholarly answer writing guide

Write YAML fragments that can be appended to data/questions.yaml.
Follow EXACTLY the schema of existing questions (see 2026-11-21-psych-caffeine and 2026-11-21-phil-animals in /workspace/good-questions/data/questions.yaml).

## Top-level fields (required, this order)
- id
- date: '2026-11-23'
- category: ai | business | science | philosophy | psychology
- title_zh: Chinese question, natural, no period needed
- title_en: keep the source wording (lightly normalized)
- commentary: 一两句「为什么是好问题」, Chinese, insightful, not hype
- source_name, source_url, author, source_type
- tags: 3-5 Chinese tags
- answer: scholarly object

## answer object
format: scholarly
reviewed_at: '2026-11-23'
consensus:
  label: one sentence on degree of consensus
  note: evidence for that assessment, with [n] cites
summary: 综述, 2-5 paragraphs, Chinese, [n] citations
definitions: 2-4 items {term, text} — professional term plus plain-language explanation, with [n]
milestones: 2-4 items {year, name, explanation} when historically useful; omit only if truly none
views: 2-4 items, each:
  position: the claim
  consensus_role: how widely held
  evidence: {label, note} — say what the evidence IS and what is missing; if weak, say so plainly
  holders: [{name, identity}] — only verifiable identities; cite [n]; do not invent affiliations
  argument: Chinese exposition grounded in opened sources
  quotes: optional list of {text, text_zh, attribution, locator, ref}
open_parts: what remains unsettled
references: [{id, citation, url}] academic format, numbered; body uses [1][2]

## Hard rules
- Never invent questions, quotes, names, affiliations, page numbers, or findings.
- Quotes MUST be copied verbatim from a source you actually opened in this run. If you cannot open the full text (paywall, snippet only), do not quote. Paraphrase and say you opened only the abstract/official page.
- Prefer primary literature: peer-reviewed papers, classic monographs, official statements, authoritative reviews. Avoid Wikipedia and blogs as primary sources. Stanford Encyclopedia, official institute pages, arXiv, DOI pages, Project Gutenberg / publicly posted book chapters are OK if opened.
- Every source_url and every reference url must be opened and confirmed valid this run.
- If evidence is weak (forum question, essay, commentary), keep the scholarly format but label weakness in consensus and evidence.
- Write in Chinese (except title_en, quotes.text, citations, names).
- Do not duplicate claims you cannot support. 2 solid views with real sources beat 4 thin ones.
- YAML: use folded scalars `>-` for long Chinese prose (as in existing files). Quote strings that need it. Do not break YAML.

## Output
Write one file per question under /workspace/good-questions/data/drafts/YYYY-MM-DD-slug.yaml
Also write a short SOURCES.md next to it listing every URL you opened, whether a quote was taken, and any sources you failed to open.
