# Week 1 Report: Soham Patel (Soham-Ptl)

> Copy this file to `reports/week1.md` and fill it in. Short and honest beats long and polished.
> Tables and numbers are great; "I'm not sure why" is a perfectly good answer if you explain what you tried.

## Setup
- LLM provider and model: Google and Gemini 3.5 flash lite
- Embedding model: 
- Levels completed per task (e.g. T0: 1-2-3, T1: 1-2, ...): T0: 1-2, T1: 1-2, T2: 1-2, T3: 1-2, T4: 1-2

## Task 0: First LLM call
- Best hallucination caught (question / LLM answer / correct answer / why it went wrong):

Question: Explain Sqrt Tree, including the operations it supports, preprocessing complexity, space complexity, and query complexity.

LLM answer: The model claimed that Sqrt Tree provides $O(1)$ query time only for idempotent operations, while general associative operations require $O(\log\log N)$ time. It also described the recursive block-size sequence as $ N \rightarrow \sqrt N \rightarrow \log N \rightarrow \log\log N$, and claimed that the structure uses sparse tables across block summaries.

Correct answer: An optimized Sqrt Tree supports $O(1)$ range queries for general associative operations, not just idempotent ones. Its preprocessing time and space complexity are both $O(N\log\log N)$. Its recursive construction divides a segment into blocks of approximately square-root size, producing the sequence:
$N \rightarrow N^{1/2} \rightarrow N^{1/4}\rightarrow N^{1/8} \rightarrow \cdots$

This gives a recursion depth of $O(\log\log N)$. The basic recursive version has $O(\log\log N)$ query time, while the optimized version achieves $O(1)$.

Why it went wrong: The model appears to have mixed up the basic recursive Sqrt Tree with its optimized version and confused the requirements for idempotent operations with those for general associative operations. It also gave an incorrect block-size sequence and an inaccurate description of the data structure's internal construction. The answer sounded detailed and convincing, but several of its technical claims were incorrect.

Reference: CP-Algorithms – Sqrt Tree

- What changing the system prompt did:

System prompt modification: I modified the system prompt to instruct the LLM to be technically precise, verify complexity claims, distinguish between basic and optimized algorithm versions, and acknowledge uncertainty.

Result: The modified prompt improved the answer. It correctly identified the supported associative operations and preprocessing and space complexities. However, it still mixed up the basic recursive and optimized Sqrt Tree query methods, incorrectly describing the basic recursive query procedure as having $O(1)$ complexity. It also gave an inaccurate description of the optimized structure's internal implementation.

Conclusion: The modified system prompt reduced some hallucinations but did not eliminate them. This demonstrates that system prompts can improve an LLM's responses, but cannot guarantee technical correctness.

- *(Level 3)* average latency, tokens per call, temperature experiment:

## Task 1: Corpus and chunking

|                         | **fixed-size** | **heading-based** |
| ----------------------- | -------------- | ----------------- |
| chunks                  | 1,858          | 1,048             |
| min / median / max size | 108 / 1,000 / 1,000 characters | 31 / 966 / 15,775 characters |

- **A badly cut fixed-size chunk and why it would hurt search:** In algebra/all-submasks.md, one chunk ends with the incomplete phrase "we will remove ", while the next chunk starts with "d we want to move on to the next bitmask". This splits a sentence and even a word across two chunks. If a user searches for information about moving to the next bitmask, the retrieved chunk might lack the preceding context needed to understand the explanation. This can cause the LLM to give an incomplete or incorrect answer.

- **One design decision you made, and why:** I made the heading-based parser ignore heading-like lines inside fenced code blocks. I used an in_code flag to track code fences. This prevents lines such as C++ #include from being incorrectly interpreted as Markdown headings and splitting a section in the wrong place.

## Task 2: BM25
- Worked example result (your scores for "negative weights"): [0.963, 1.039, 0.000]

- Queries where BM25 worked / failed, and why:  
The query "how can I make sure every location can reach every other location" was intended to retrieve information about Strongly Connected Components (SCCs). Instead, all five top results came from geometry/point-location.md, which discusses point location in planar subdivisions. This happened because BM25 relies on keyword matching rather than understanding the meaning of a query. Since the query did not contain the technical terms used in the relevant graph-theory documentation, BM25 retrieved unrelated results. This demonstrates a limitation of keyword-based retrieval when handling semantically equivalent but differently worded queries.

- *(Level 3)* speed before/after, library comparison, best k1/b:

## Task 3: Embeddings

| query | BM25 good? | embeddings good? |
|---|---|---|
| How do I order tasks so each comes after the ones it depends on? | No. Retrieved unrelated chunks (Knapsack, Binary Search, RMQ, etc.) instead of Topological Sorting. The query describes the concept without using matching technical keywords. | To be filled in Task 3. |
|---|---|---|
| fenwick tree prefix sum | Yes. All five results came from the Fenwick Tree article. The retrieved chunks contain relevant implementations and explanations of prefix sums. | To be filled in Task 3. |

- When does each win, in your own words?
BM25 works better when the query contains specific keywords that directly match words in the documents. For example, searching for "Fenwick Tree prefix sum" retrieved relevant sections from the Fenwick Tree article.However, BM25 does not perform as well when the query uses words that do not match those in the documents, even if they express the same meaning. For example, searching for "shortest path between cities" may not easily retrieve Dijkstra's algorithm because the query uses different wording from the documentation.

- *(Level 3)* cache, model comparison:

## Task 4: Benchmark and evaluation
**All questions:**

| retriever | recall@1 | recall@3 | recall@5 | recall@10 | mrr |
|---|---|---|---|---|---|
| bm25 | | | | | |
| dense | | | | | |

**My 10 questions:** (same table)

**5 failures analyzed:**
1.
2.
3.
4.
5.

*(Level 3)* experiment tables (chunking, k1/b, models, hybrid), failure categories with counts, and your recommendation:

## Task 5: RAG with citations
- Summary line from `compare_baseline.py`:
- RAG clearly better (question + why):
- Plain LLM better or equal (question + why):
- RAG failed (question + why):
- *(Level 3)* refusal rate on unanswerable questions, citation faithfulness (x/10), prompt experiments:

## Reflection
- The most surprising thing this week:
- What still feels fuzzy:
- 3 questions for my mentor:
  1.
  2.
  3.
