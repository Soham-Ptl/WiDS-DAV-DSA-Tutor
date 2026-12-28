# Week 1 Report: Soham Patel (Soham-Ptl)

> Copy this file to `reports/week1.md` and fill it in. Short and honest beats long and polished.
> Tables and numbers are great; "I'm not sure why" is a perfectly good answer if you explain what you tried.

## Setup
- LLM provider and model: Google and Gemini 3.5 flash lite
- Embedding model: 
- Levels completed per task (e.g. T0: 1-2-3, T1: 1-2, ...): T0: 1-3, T1: 1-3, T2: 1-2, T3: 1-2, T4: 1-2, T5: 1-2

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

Average latency and tokens per call:
- Average API latency: 3.07 seconds
- Average prompt tokens per call: 8
- Average completion tokens per call: 779.33
- Total tokens used: 2362.
Temperature experiment:

I asked the same question three times at temperature 0 and three times at temperature 1.0.
- At temperature 0, the responses were more consistent, with similar explanations and structure across runs.
- At temperature 1.0, the responses showed more variation in wording, examples and presentation.
- Temperature 0 is preferable for experiments because it reduces randomness and makes results more reproducible, allowing us to compare different runs more fairly.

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
| Can a route with more stops sometimes be cheaper overall because some connections reduce the total accumulated cost? | No | Yes |

- When does each win, in your own words?
BM25 works best when the query contains specific technical keywords that also appear in the documentation. It relies on keyword matching, so it can struggle when users describe a concept indirectly or use different wording.
Embeddings work best when the query describes a concept in natural language without necessarily using the exact technical terms. They capture semantic similarities between words and sentences. In my experiments, embeddings retrieved more consistently relevant results for the indirect route-cost query, while BM25 returned some unrelated documents. However, embeddings can also fail to retrieve the intended topic, so neither method is perfect.

- *(Level 3)* cache, model comparison:

## Task 4: Benchmark and evaluation
**All questions:**

| retriever | recall@1 | recall@3 | recall@5 | recall@10 | MRR |
| ------------- | ------------ | ------------ | ------------ | ------------- |---|
| bm25          | 0.342        | 0.483        | 0.533        | 0.575         |   |
| dense         | 0.467        | 0.658        | 0.758        | 0.883         |   |

**My 10 questions:** 

|   retriever   |   recall@1   |   recall@3   |   recall@5   |   recall@10   | MRR |
| ------------- | ------------ | ------------ | ------------ | ------------- | --- |
| bm25          | 0.200        | 0.400        | 0.450        | 0.500         |     |
| dense         | 0.300        | 0.650        | 0.700        | 0.900         |     |

**5 failures analyzed:**
1. BM25 – Friendship groups (soham-01): BM25 failed to retrieve the Disjoint Set Union (DSU) document in its top 10 results. The question describes dynamically connecting people and checking whether they belong to the same group, but uses natural language rather than terms like DSU or union-find.

2. BM25 – Shortest path in a maze (soham-02): BM25 failed to retrieve the BFS document. Although the question describes finding the route with the fewest moves, it does not explicitly mention BFS, making keyword matching difficult.

3. BM25 – Dijkstra's algorithm (soham-03): BM25 did not retrieve the Dijkstra document in its top 10 results, despite the question mentioning non-negative road costs and cheapest routes. This shows that matching individual keywords does not always capture the intended algorithm.

4. Dense – Dynamic range queries (soham-05): Dense retrieval failed to retrieve the Segment Tree document in its top 10 results. The question describes frequent updates and minimum or sum queries over intervals, but the retriever instead returned documents about maximum-average segments, MEX, and sparse tables.

5. Dense – String pattern matching (soham-09): Dense retrieval ranked the correct Prefix Function document at position 10. The question describes reusing previously matched characters after a mismatch, but the retriever ranked related string algorithms such as Rabin–Karp and suffix automata higher.

*(Level 3)* experiment tables (chunking, k1/b, models, hybrid), failure categories with counts, and your recommendation:

## Task 5: RAG with citations
- Summary line from `compare_baseline.py`: 10 questions. RAG answers with at least one citation: 5/10. Answers citing a source that doesn't exist: 0/10. Answers saying 'not in my notes': 5/10.

- RAG clearly better (question + why): soham-10 (0-1 Knapsack). RAG gives the correct DP recurrence, explains the state transitions, and provides valid citations. It is concise and accurate.

- Plain LLM better or equal (question + why): soham-01 (DSU), soham-02 (BFS), soham-03 (Dijkstra), soham-04 (Range Sum Queries), soham-06 (Negative Edge Weights), and soham-08 (Strongly Connected Components). The plain LLM gives correct, detailed explanations, while RAG fails to find the relevant information or gives an incorrect approach in soham-08. For soham-07, both are correct, but the plain LLM explains the algorithm in greater detail.

- RAG failed (question + why): soham-01, soham-02, soham-03, soham-04, and soham-06. RAG responds with "I couldn't find this in my notes" despite relevant topics existing in the knowledge base. In soham-08, it retrieves an irrelevant connected-components approach instead of a strongly connected components algorithm.


- *(Level 3)* refusal rate on unanswerable questions, citation faithfulness (x/10), prompt experiments:

## Reflection
- The most surprising thing this week: Even when the correct information exists in the knowledge base, RAG doesn't always retrieve it. Retrieval quality can matter just as much as the LLM's ability to generate answers.

- What still feels fuzzy: How to improve BM25 retrieval so that it finds the most relevant chunks, especially when the user's wording differs from the wording in the documents.

- 3 questions for my mentor:
1. How can I evaluate whether RAG is genuinely better than a plain LLM beyond just checking citation accuracy?
2. How can I improve BM25 retrieval when relevant documents exist but aren't being retrieved?
3. How should I decide the optimal chunk size and number of retrieved chunks (top-k)?
