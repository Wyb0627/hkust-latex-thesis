# Current thesis writing audit

Updated 2026-10-28 (Asia/Shanghai).

The [latest revision](structure-reasoning-2026-10-28/REVIEW.md) follows the author's new abstract and instruction to organize the thesis around structural augmentation of model reasoning. Chapters 1–2 explain how the structure's source, retrieval target, evidence granularity and query dependence change across the work. They no longer use fine-tuning versus parameter-fixed prediction as the common motivation or research progression. The relevant method and experiment facts are retained.

The four studies are connected through existing KG descriptions, task-related keyword-label graphs, connected textual facts with source context, and query-specific multimodal paths. AGRAG and MGRAG retain their distinct roles. The discussion and conclusion use the same framing. The abstract's initial motivation is retained, its residual fine-tuning clause and incomplete sentence are corrected, and repeated transitions are tightened.

LLM, KG, QA, RAG and KV are defined at first ordinary prose use in each chapter and used thereafter. The abstract is independent. Contextual references to the same LLM are shortened. Generic language models and BERT/table encoders retain their appropriate terminology. Formal publication titles, chapter/section headings, equations, citation keys and source paths are preserved. HKGE/KGE, KV and TTFT definitions are made explicit where needed.

The final first-use audit found no missing definition or repeated unprotected full form for the five abbreviation families. Source checks preserve citations, labels, all numeric tokens, inline/display math, algorithms and formal titles. No experiment, comparative result or unsupported generalization was introduced. No sentence-level em dash or new prose colon was added; original paper titles and RQ headings retain their punctuation.

The first two chapters were reread for paragraph role and progression. The Discussion overview and a descriptive table cell were compressed to prevent an isolated two-line chapter ending. The revised Conclusion overview was tightened to keep its last paragraph together. The final PDF has 128 pages and passed XeLaTeX/Biber and targeted visual checks. Current counts are 23,235 narrative words, 25,209 including headings/captions, and a 278-word single-page abstract.

Previous abstract, background and literature audits remain in their dated review directories. Current validation is in `structure-reasoning-2026-10-28/final-validation.json` and `FINAL_QA.md`.
