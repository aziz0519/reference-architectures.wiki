# Evaluating Retrieval Quality

| Metric | Description |
| --- | --- |
| `precision@k` | How many of the retrieved documents are relevant? |
| `recall@k` | How many of the `k` relevant docs did we find? Incomplete relevance judgments can produce misleading evaluation scores. |
| `MRR` (Mean Reciprocal Rate) | How early is the first relevant hit?  Useful for single-answer retrieval but can hide poor ranking quality beyond the first relevant hit. |
| `nDCG@k` | Are relevant documents near the top? Supports graded relevance, allowing a directly relevant document to receive more weight than one providing partial context. | 


In production RAG pipelines, `recall@K` helps evaluate candidate retrieval, while `nDCG@K` helps assess reranking effectiveness.