# Perfume Sommelier Evaluation

This report covers the December 10, 2026 answer assessment and two earlier baselines. It reports answer quality, retrieval ranking, latency, and model usage where those measurements were available.

## December 10, 2026 — Preliminary Answer Assessment

The evaluation suite covers **57 questions across 48 conversations**. A recorded answer was available for every question. The assessment used the latest recorded answer for each question, with **36 answers from Cloud Run API requests** and **21 answers from local runs**. The two groups came from separate runs in different environments. The combined scores describe those recorded answers and should be interpreted within that scope.

### Answer quality

| Question group | Questions | Correct | Partially correct | Incorrect |
| --- | ---: | ---: | ---: | ---: |
| Perfume names, variants, and scent descriptions | 18 | 13 | 3 | 2 |
| Prepared Q&A and recommendation prompts | 23 | 10 | 10 | 3 |
| Replay of real conversations | 15 | 5 | 5 | 5 |
| Diagnostic question | 1 | 1 | 0 | 0 |
| **Total** | **57** | **29 (50.9%)** | **18 (31.6%)** | **10 (17.5%)** |

All 36 Cloud Run requests returned HTTP 200. HTTP status records whether the request succeeded, while the table above records the assessment of the answer. The 57-question score combines results across runs. A full run on one Cloud Run revision would be needed to report a production score for that revision.

### Retrieval, latency, and model usage

| Metric | Cloud Run API (36 answers) | Local runs (21 answers) |
| --- | ---: | ---: |
| Median latency | 3.28 s | 3.94 s |
| Latency range | 0.20–24.95 s | 2.06–14.50 s |
| Known target ranked first | Unavailable | 6/6 |
| Input tokens | Unavailable | 129,221 |
| Output tokens | Unavailable | 9,838 |
| Estimated model cost | Unavailable | US$0.0158 |

The local ranking result covers the six cases with a known target. The Cloud Run API results did not include candidate ranks or token usage. The latency figures describe the observed timings for each group.

## Earlier Baselines

### December 7, 2026 — Offline Retrieval Benchmark

The benchmark used 16 questions with a known target fragrance. Hit@5 counts questions whose target appeared in the first five results. Hit@1 counts questions whose target ranked first. MRR@5 averages the reciprocal of the target rank, with a score of zero when the target is outside the first five results.

| Retrieval method | Hit@5 | Hit@1 | MRR@5 |
| --- | ---: | ---: | ---: |
| BM25 | 16/16 | 12/16 | 0.859 |
| Semantic search | 15/16 | 9/16 | 0.750 |
| Hybrid search | 16/16 | 11/16 | 0.823 |

BM25 and hybrid search both found the target in the top five on all 16 questions. BM25 ranked the target first on one more question than hybrid search. These metrics measure the rank of the known target for each question. The six target-bearing cases in the December 10 local results are reported separately because they come from a different evaluation set.

### December 4, 2026 — Thai Answer Pilot

Gemini answered five questions in Thai. The target fragrance appeared in the first five search results for all five questions, and four answers stayed focused on the requested fragrance. The response about Yves Saint Laurent Babycat included the expected base notes and also included details from Babycat Raw Bourbon. This case shows why answer evaluation needs to check which fragrance each detail describes, even when retrieval finds the intended fragrance.
