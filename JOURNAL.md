## Week 7 — Issue selection

**Issue link:** https://github.com/ascherj/pathreview/issues/36
**Issue title:** Architecture doc doesn't explain the hybrid retrieval scoring formula
**Tier:** [x] Tier 1  [ ] Tier 2  [ ] Tier 3

**Problem summary:**
The `docs/ARCHITECTURE.md` file currently describes that the RAG subsystem performs hybrid retrieval by blending vector similarity and keyword search results, but it does not specify how this blending is calculated. Specifically, it lacks details on the mathematical formula used to combine the scores, the default weights applied to each search method, and how the scores are normalized. A successful fix will add a detailed section to `docs/ARCHITECTURE.md` explaining this scoring process, detailing the default weights of 0.7 for vector and 0.3 for keyword searches, and providing a step-by-step example of how the blended score is computed for a document chunk.

**Branch name:** docs/36-explain-hybrid-retrieval-scoring

**Setup confirmation:** [x] App runs locally at localhost:5173

**Cohort ledger:** [x] Issue added to cohort ledger

**Selection notes:**
- **Initial Observation & Motivation**: While logging in as 'user2@example.com', I noticed a UX discrepancy where category confidence scores were displayed as 76%, 81%, 69% next to their respective section names in the feedback section of the frontend, which conflicts with the 58/100 overall evaluation score. Searching for "score" issues in the backlog led me to Issue #36, with similar relation.

## Week 8 — Reproduction & solution planning

**Reproduction commit link:** https://github.com/Le-Zu/pathreview/commit/8d302fc

**Reproduction summary:**
Inspected `docs/ARCHITECTURE.md` and confirmed that while it mentions hybrid retrieval (vector similarity + BM25 keyword search), it completely omits the mathematical formula, default weights (0.7 vector / 0.3 keyword), score max-normalization logic (`raw_score / max_score`), min_score filtering threshold (0.3), and concrete worked examples implemented in `rag/retriever/hybrid.py`.

**PLAN.md link:** https://github.com/Le-Zu/pathreview/blob/docs/36-explain-hybrid-retrieval-scoring/PLAN.md

**Walkthrough video (recommended):** N/A

**Risks & file-specific considerations:**
- `rag/retriever/hybrid.py`: Risk of confusing max-normalization (`raw_score / max_score`) with standard min-max scaling `(score - min)/(max - min)` or softmax. Must ensure documentation accurately captures the exact division-by-max logic and the division-by-zero fallback (`default=1.0`).
- `docs/ARCHITECTURE.md`: Risk of markdown layout disruption or header hierarchy mismatch under `### RAG System (`rag/`)`. Must ensure new documentation flows cleanly within the existing section structure.

**Blockers or open questions:**
None. The code in `rag/retriever/hybrid.py` clearly defines the vector weight (0.7), keyword weight (0.3), max-normalization, and score blending equation, providing all necessary details to document in `docs/ARCHITECTURE.md`.


## Week 9 — Solution building & PR submission

### Check-in 1 (mid-week)

**Current progress:**
- Completed Sub-Task 1 (Source Code Analysis & Verification): Inspected `rag/retriever/hybrid.py` to confirm exact default weights (0.7 vector / 0.3 keyword), max score normalization (`raw / max`), zero-division safeguard (`default=1.0`), score blending formula (`blended_score = 0.7 * vector_score_norm + 0.3 * keyword_score_norm`), minimum score threshold (`min_score = 0.3`), and top-k filtering (`max_chunks = 10`).

**Next steps:**
- Sub-Task 2: Draft `#### Hybrid Retrieval Scoring` subsection in `docs/ARCHITECTURE.md`.
- Sub-Task 3: Construct a step-by-step numerical worked example demonstrating raw score retrieval, max-normalization, score blending, min score filtering, and top-k ranking.
- Sub-Task 4: Perform documentation review and final verification across files.

**Blockers:**
None.

---

### Check-in 2 (end of week)

**PR link:** https://github.com/Le-Zu/pathreview/pull/1

**Branch:** `docs/36-explain-hybrid-retrieval-scoring`

**What you built:**
Completed Sub-Tasks 2, 3, and 4 by adding a comprehensive `#### Hybrid Retrieval Scoring` subsection and step-by-step numerical worked example to `docs/ARCHITECTURE.md`. This documents the vector similarity (0.7) and BM25 keyword (0.3) weights, max-normalization logic (`raw / max`), zero-division safeguards, score blending equation, minimum score filtering (`min_score = 0.3`), and top-k ranking (`max_chunks = 10`) implemented in `rag/retriever/hybrid.py`.

**Tests added or updated:**
N/A (Documentation-only issue). Inspected source implementation in `rag/retriever/hybrid.py` to confirm that all documented formulas, default weights (0.7 vector / 0.3 keyword), max score normalization (`raw / max`), zero safeguards, `min_score = 0.3` threshold, and top-k filtering (`max_chunks = 10`) match runtime code behavior. Verified existing test structure in `tests/unit/test_keyword_search.py`, validated Markdown rendering across documents, and confirmed baseline execution via `make check` and `make test-unit`.

**Self-review confirmation:** [x] make check passes [x] make test-unit passes

**Draft PR feedback received from:** none

## Week 10 — Iteration & reflection

### Reviewer feedback

**Feedback received:** [x] Yes  [ ] No — still awaiting review

**Summary of feedback:**
The reviewer noted that the documentation is thorough and well-structured, praising the inclusion of the step-by-step worked example table and the accurate tracing of the source implementation in `rag/retriever/hybrid.py`. For improvements, the reviewer highlighted that even for documentation-focused changes, there is an opportunity to write tests. Specifically, they noted my analytical breakdown of edge cases (such as zero-division safeguards and single-source chunks) and recommended translating those edge cases directly into automated test cases or lightweight documentation validation.

**Response:**
I agree with the reviewer's feedback. As a next step, I would implement lightweight validation tests (such as automated docstring/documentation consistency checks or pytest fixtures) that parse `docs/ARCHITECTURE.md` to ensure section headings, parameter definitions (`vector_weight=0.7`, `keyword_weight=0.3`, `min_score=0.3`), and mathematical examples remain consistent with `rag/retriever/hybrid.py`. Additionally, adding unit tests that explicitly exercise the retriever's edge cases (e.g. division-by-zero denominator fallback, single-modality candidates) would permanently protect against regressions.

---

### Reflection

**What was harder than you expected?**
Translating the algorithmic mechanics in `rag/retriever/hybrid.py` into clear, unambiguous documentation was more challenging than anticipated. Specifically, distinguishing between max-score normalization (`raw_score / max_score`) versus traditional min-max scaling `(score - min)/(max - min)` required careful verification of the source code. Accounting for edge cases—such as chunks appearing only in vector or keyword search results, candidate pool oversampling (`2 * max_chunks`), and fallback denominators to avoid division by zero—required constructing a mathematically accurate, multi-step worked example that explains both the math and the intuition without overwhelming the reader.

**What did you learn about working in a large codebase?**
Contributing to a multi-service production codebase like PathReview demonstrated that documentation is a crucial architectural contract between subsystems (API, Ingestion, Agent, RAG, Safety). In personal projects, implementation assumptions often exist only in the developer's head, but in a shared codebase, undocumented or ambiguously documented formulas lead to misconceptions across teams and make debugging downstream components (like UI score presentation) significantly harder. I also learned the importance of strictly adhering to repo conventions, validating changes against existing workflows (`make check`, linting, typing), and tracing source implementations directly rather than guessing behavior from high-level summaries.

**How did AI tools help — and where did they fall short?**
AI tools were invaluable for rapid codebase exploration, locating relevant files across subsystems, generating initial drafts for markdown structure, and formatting complex comparison tables. However, AI tools fell short when verifying subtle mathematical edge cases and source-code fidelity. For instance, AI initially tended to assume standard min-max scaling rather than the repo's specific max-normalization formula, and it could not independently confirm whether division-by-zero safeguards evaluated to `0.0` or `1.0` without explicit inspection of `rag/retriever/hybrid.py`. Human verification was essential to calculate exact numerical values for the worked example, ensure notation consistency, and validate that the documentation accurately reflected the live runtime implementation.

**What would you do differently if you started over?**
If I started over, I would have scoped a second, code-level issue to tackle immediately after finishing this documentation PR. I initially chose Issue #36 because of a scoring-related discrepancy I noticed on the frontend (confidence percentages vs. overall evaluation score), but I couldn't properly investigate or debug it without first understanding how hybrid retrieval scoring worked under the hood. Once I completed the deep dive and documented the scoring pipeline, I realized the frontend observation was tied to a different subsystem (the evaluation/generation layer rather than retrieval blending). With that foundational knowledge in place, I would have loved to continue into fixing the downstream evaluation issue.

**What are you most proud of from this module?**
I am most proud of producing a clear, rigorous, and accessible documentation section that bridges high-level architecture with production code reality. By detailing the exact normalization formulas, configuration weights, zero safeguards, and providing a comprehensive step-by-step worked example with a ranking summary table, I created an asset that will provide immediate clarity to any engineer or reviewer working on PathReview's RAG subsystem.