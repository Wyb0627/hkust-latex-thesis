# Targeted Slide Edits: Terminology, Data Clarity & Wording Polish
**Target File:** `Yubo_Wang_PhD_Defense.pptx`

## Global Constraints for Local Agent
1. **DO NOT merge, delete, reorder, or insert any slides.** Keep the exact slide count and slide structure intact.
2. **DO NOT modify overall chapter storylines, roadmaps, or slide footers/numbering.** Only apply the specific text, terminology, acronym, and wording edits listed below.
3. **Writing Style:** Simple, direct academic English. Short active sentences. No filler or defensive phrasing.

---

## Part 1: Terminology Gaps, Baseline Alignment & Q&A Trap Fixes

### 1. KGLink (Slides 19, 20, 22)
- **Slide 19 (`Learning type representations`) — Clarify vague feature terminology:**
  - *Current Bullet 1:* `"The column encoder reads table cells and two forms of graph evidence: type descriptions and a separate set of features."`
  - *Issue:* `"a separate set of features"` (`fv` in Slide 15 diagram) is too vague.
  - *Replace Bullet 1 with:* `"The column encoder combines table cells with two KG inputs: candidate type descriptions (`ct`) and aggregated type feature vectors (`fv`)."`
- **Slide 20 (`Training and prediction`) — Define unexplained acronym `DMLM`:**
  - *Current Formula Caption:* `"Column classification and masked type learning have learned weights."` (with `LDMLM` in `L = LCE/(2σ₀²) + LDMLM/(2σ₁²) + log(σ₀σ₁)` and `DMLM loss` on Slide 15 never defined).
  - *Action:* Explicitly spell out `DMLM` as **Description Masked Language Modeling** in the bullet or formula caption, and state that `σ₀, σ₁` are learned task-uncertainty weights:
    - *Updated Caption:* `"L_CE (column classification) and L_DMLM (Description Masked Language Modeling) are balanced by learned uncertainty weights σ₀, σ₁."`
- **Slide 22 (`Column annotation results`) — Explain MTab's trade-off instead of leaving an unexplained gap:**
  - *Current Bullet 2:* `"MTab has the highest SemTab accuracy in the full comparison."`
  - *Issue:* States a baseline beats KGLink without noting that MTab is rule-tailored to SemTab and drops to `38.21%` on VizNet (Backup `B02`), whereas KGLink generalizes to both (`87.12%` and `96.28%`).
  - *Replace Bullet 2 with:* `"While rule-based MTab leads on SemTab (89.10%), it drops to 38.21% on VizNet—whereas KGLink generalizes strongly across both datasets (87.12% and 96.28%)."`

### 2. GORAG (Slides 29, 31, 33, 34, 37)
- **Slide 29 (`Edge costs reflect label associations`) — Clarify how edge cost is obtained:**
  - *Current Bullet 1:* `"An edge cost shows how strongly a keyword points to a label. Lower cost means a stronger link."`
  - *Action:* Add a concise clarification of what determines the edge weight/cost (e.g., normalized keyword–label association strength from labeled examples) so the numbers `0.3, 0.6, 0.2` do not appear arbitrary.
- **Slide 31 (`Connecting query keywords`) — Simplify convoluted algorithm wording:**
  - *Current Bullet 2:* `"It builds a minimum spanning tree over the keyword terminals using shortest-path costs, then traces the selected paths in the original graph."`
  - *Replace Bullet 2 with:* `"GORAG connects matched query keywords via a Steiner-tree approximation (MST over pairwise shortest paths); label nodes on these paths become candidates."`
- **Slide 33 (`Prediction updates the index`) — Remove defensive failure bullet on method slide:**
  - *Current Bullet 2:* `"Later texts can use those links. A wrong prediction can also add a wrong link."` (Error analysis is already covered cleanly on Synthesis Slide 71).
  - *Replace Bullet 2 with:* `"Unseen query keywords (e.g., 'Elite') link to the predicted label, enriching the graph online for future queries without retraining."`
- **Slide 34 (`Evaluation setup`) — Define dataset acronyms and fix naming mismatch:**
  - *Current Bullet 2:* `"The experiments use WOS and IFS-Rel, with one, five, or ten labeled examples per class and a separate accuracy for each round."` (While the table below lists `WOS and CAD` and `Intent classification` without linking `IFS-Rel` to Intent classification or defining `WOS`/`CAD`).
  - *Action:* Spell out all three benchmarks and keep names consistent between bullets and table:
    - `WOS`: Web of Science document classification
    - `IFS-Rel`: Few-shot Intent classification
    - `CAD`: Contextual Abuse Detection
- **Slide 37 (`Compact classification context`) — Highlight the 8x–16x token reduction:**
  - *Current Title:* `"Compact classification context"`
  - *Current Bullet 1:* `"In the IFS-Rel one-shot test, GORAG puts fewer tokens in the prompt than NaiveRAG or GraphRAG."`
  - *Replace Title with:* `"GORAG cuts prompt tokens by 8x–16x over RAG baselines"`
  - *Replace Bullet 1 with:* `"On IFS-Rel (1-shot), GORAG uses 557.5 prompt tokens—8x fewer than NaiveRAG (4,537.4) and 16x fewer than GraphRAG (9,296.3)."`

### 3. AGRAG (Slides 45, 46, 48, 49, 50, 51)
- **Slides 45, 46 & 50 — Fix the unexplained `MCMI` acronym gap:**
  - *Issue:* Slide 41's diagram shows `MCMI Subgraph` and Slide 50's table says `Without MCMI`, **but Slides 45–46 never mention or define `MCMI`**.
  - *Action on Slide 45/46:* Explicitly introduce the name `MCMI` (*Minimum-Cost Maximum-Influence* subgraph—verify exact expansion in your ICDE 2026 paper) where $r(G') = \sum_e c_e / (s_u + s_v)$ and neighbor expansion are defined.
  - *Action on Slide 46 (reduce inline math reading load):* Keep the math in the callout box, and rewrite the bullets intuitively:
    - *Bullet 1:* `"Starting from the Steiner tree, AGRAG checks neighboring entities with low edge cost and high PageRank influence."`
    - *Bullet 2:* `"It iteratively adds the best neighbor v whenever its cost-to-influence ratio lowers the overall MCMI subgraph score r(G)."`
  - *Action on Slide 50:* Change table row `"Without MCMI"` to `"Without MCMI expansion"`.
- **Slide 48 (`Evaluation tasks and metrics`) — Align mentioned datasets with main slides:**
  - *Current Bullet 1:* `"Novel and Medical test text generation. WOS and IFS-Rel test classification."` (Main slides 49–51 only show `Novel` and `Medical`; classification is in Backup `B34–B35`).
  - *Replace Bullet 1 with:* `"We evaluate QA and contextual summarization on the Novel and Medical corpora (classification results on WOS and IFS-Rel are in Backup B34–B35)."`
- **Slide 49 (`Coverage in contextual summarization`) — Add baseline numbers into text:**
  - *Current Bullet 2:* `"AGRAG reaches 0.778 coverage on Novel and 0.690 on Medical with Qwen2.5-14B-Instruct."`
  - *Replace Bullet 2 with:* `"AGRAG reaches 0.778 coverage on Novel and 0.690 on Medical, outperforming GraphRAG (0.758 / 0.625) and HippoRAG2 (0.735 / 0.496)."`
- **Slide 51 (`Indexing and query costs`) — Reframe runtime comparison accurately:**
  - *Current Bullets:* `"AGRAG takes less time than HippoRAG2 to index both corpora in this test."` / `"It takes longer to process the full set of queries. The table reports the two costs separately."`
  - *Replace Title with:* `"Faster corpus indexing and lower total runtime"`
  - *Replace Bullets with:*
    - `"AGRAG cuts indexing time by 32% on Novel (95 → 65 min) and 65% on Medical (46 → 16 min) compared with HippoRAG2."`
    - `"Subgraph expansion adds ~6% query time, resulting in lower total end-to-end runtime on both corpora."`

### 4. MGRAG & Synthesis (Slides 60, 61, 62, 63, 65–67, 72)
- **Slide 60 (`Matching query relations to paths`) — Clarify `VF2`:**
  - *Replace `"A modified VF2 search"` with:* `"A modified VF2 subgraph-matching search"`
- **Slide 61 (`When graph construction stops`) — Replace defensive bullet with efficiency takeaway:**
  - *Current Bullet 2:* `"An incorrect match can stop the search too soon. A cap can leave relevant chunks unread."` (Keep failure modes on Slide 71 and Backup `B70`).
  - *Replace Bullet 2 with:* `"Stopping once all query relations are matched avoids costly VLM extraction over remaining lower-ranked chunks."`
- **Slide 62 (`Reusing processed context`) — Explain *why* cached KV states need selective recomputation:**
  - *Current Bullets:* `"The model can read some of the same text and images during graph building and answering."` / `"MGRAG reuses their cached key and value states. It updates selected states for the new context."`
  - *Replace Bullets with:*
    - `"Chunks processed during graph construction already have cached KV states, but lack cross-chunk and graph attention."`
    - `"During answering, MGRAG reuses most cached KV states and selectively recomputes only the most relevant tokens."`
- **Slide 63 (`Choosing tokens to recompute`) — Clarify `GF(t)`:**
  - *Current Caption:* `"A terms sum attention. GF is the graph feature of the fact tied to token t."`
  - *Action:* Specify `GF(t)` concretely in plain words (e.g., `"GF(t) measures the structural importance of token t's fact in the matched subgraph"`).
- **Slides 65, 66, 67 — Disambiguate the three `Vanilla` accuracy numbers on MMQA (`0.7053` vs `0.6887` vs `0.6593`):**
  - *Issue:* Slide 65 reports `VanillaRAG = 0.7053`; Slide 66 reports `Vanilla MGRAG, k = 5 = 0.6887`; Slide 67 reports `vLLM + VanillaRAG = 0.6593`.
  - *Action:* Make the variant names self-explanatory so they do not appear contradictory:
    - On **Slide 66**, rename `"Vanilla MGRAG, k = 5"` to `"MGRAG w/ fixed k = 5 (no early stop)"` (verify exact ablation meaning from your VLDB 2026 paper).
    - On **Slide 67**, clarify why `vLLM + VanillaRAG (0.6593)` differs from Slide 65's `0.7053` (e.g., `"VanillaRAG w/ naive KV reuse (vLLM)"` vs full prefill recomputation—verify exact paper setup), and spell out **`TTFT`** as **`TTFT (Time to First Token, s)`** in the table or bullet.
- **Slide 72 (`Future directions`) — Anchor bullets to your ongoing first-authored works on Slide 74:**
  - *Current Bullets:*
    - `"Use feedback to correct links as tasks and sources change."`
    - `"Trace each fact to the words or image region that supports it."`
    - `"Share a budget between finding evidence and processing it."`
  - *Replace with concrete, research-grounded bullets:*
    - `"Evolve online graphs into RL-driven long-term memory with feedback-guided updates (e.g., CMI-Mem)."`
    - `"Extend pairwise triples to hyper-relational structures with fine-grained text and image grounding (CIKM 2025)."`
    - `"Jointly allocate compute budgets between iterative evidence retrieval and LLM KV recomputation."`

---

## Part 2: Grammar & Plain-English Wording Fixes

- **Slide 3 (`Background: evidence in different tasks`):**
  - *Bullet 2:* Change `"An answer about an image may also need a fact from text. The task tells us what to look for."` → `"Answering a question about an image often requires linking visual details with external text facts."`
  - *Table Row 3 (`Images`):* Change `"Visual condition | Object and requested property"` → `"Visual objects and scenes | Cross-modal links to text facts"`.
- **Slide 4 (`Background: retrieval-augmented generation`):**
  - *Bullet 1 (fix uncountable noun grammar error `"evidences"`):* Change `"For retrieving evidences, Retrieval-augmented generation (RAG) methods find outside information and give it to the language model for more accurate generation."` → `"Retrieval-augmented generation (RAG) retrieves external evidence and passes it to the language model."`
  - *Bullet 2:* Change `"Some questions need facts that work together. The retriever must find the pieces that connect."` → `"Standard RAG ranks chunks independently, often missing separate facts that must connect."`
- **Slide 5 (`How a knowledge graph links facts`):**
  - *Diagram Question Text:* Change awkward phrasing `"Which mission in which year was he part of?"` → `"Which mission did Buzz Aldrin fly on, and in what year?"`
- **Slide 7 (`What knowledge structure adds`):**
  - *Table Row 1 (fix ambiguous word `"objective"`):* Change `"A short passage | Which words describe which objective"` → `"Short text + examples | Which keywords point to which class label"`.
  - *Table Row 3:* Change `"Text and images | Which details refer to the same thing"` → `"Text and images | Which visual and text details refer to the same entity"`.
- **Slide 8 (`The research question`):**
  - *Right Heading:* Change unidiomatic `"2. Build structures for the need"` → `"2. Build task- or query-specific structures"`.
- **Slide 18 (`Selecting rows and type descriptions`):**
  - *Bullet 1:* Change `"The first rows in a table may leave out cells with useful graph facts."` → `"Taking only the first rows of a table often misses cells with useful KG links."`
  - *Bullet 2:* Change `"KGLink ranks rows by their linked evidence. The main setup keeps 25 rows and builds type descriptions from them."` → `"KGLink ranks rows by entity-linking confidence and keeps the top 25 rows to build candidate type descriptions."`
- **Slide 58 (`Representing the query`):**
  - *Diagram Callout:* Change stiff phrasing `"Unknown values retain their semantic roles"` → `"Unknown targets (e.g., Film?, Year?) become typed placeholder nodes."`
