# Chapter word and page counts

Entry: `main.tex`; PDF: `thesis.pdf`. Counts use TeXcount, including prose in the eight chapter files, headings and captions as separate columns. Numeric and textual table cells, equations, bibliography, front matter and comments are excluded from the narrative column. Table captions from included files are assigned to their parent chapter. TeXcount can classify longtable cell labels as prose; these are deliberately excluded from the narrative budget. Page counts come from the actual PDF bookmarks and page labels, not an estimated words-to-pages conversion.

| Chapter | Narrative | Headings | Captions | Total non-cell English words | Printed pages | Pages |
|---|---:|---:|---:|---:|---|---:|
| 1. Introduction | 2,212 | 54 | 28 | 2,294 | 1–8 | 8 |
| 2. Background and Related Work | 4,289 | 57 | 83 | 4,429 | 9–22 | 14 |
| 3. Knowledge-enriched Table Understanding with KGLink | 3,431 | 88 | 259 | 3,778 | 23–38 | 16 |
| 4. Adaptive Graph Retrieval for Dynamic Classification with GORAG | 3,169 | 73 | 333 | 3,575 | 39–53 | 15 |
| 5. Connected Evidence Selection for Language Models with AGRAG | 3,705 | 90 | 314 | 4,109 | 54–74 | 21 |
| 6. Semantic Graph Matching for Multimodal Reasoning with MGRAG | 4,640 | 116 | 381 | 5,137 | 75–98 | 24 |
| 7. Discussion | 1,263 | 31 | 47 | 1,341 | 99–103 | 5 |
| 8. Conclusion and Future Directions | 526 | 20 | 0 | 546 | 104–105 | 2 |
| **Total** | **23,235** | **529** | **1445** | **25,209** | **1–105** | **105** |

Abstract: 278 English words (limit 300). PDF: 128 pages, comprising 14 preliminary pages, 105 body pages and 9 reference pages. Prose, headings and captions are kept separate from numeric table cells and bibliography entries. The current prose-editing review is indexed in `planning/STYLE_AUDIT.md`.

PDF SHA-256: `6990eb3957aec7bd4ef3b99b1de276a0026b2a508ad9c5a76fb21ebd6713cf23`. Machine-readable counts: `planning/qa/final/chapter-counts.json`; raw counter output: `planning/qa/texcount.txt`.
