![A systems sketch: source passages converge on a citation, and an order queue leads to storage.](./assets/systems.svg)

# Kevin Liu

**Applied AI & backend engineering** · Computer Science co-op at the University of Waterloo

My recent projects started with two questions: can a reader trace an AI answer back to the right clause, and what happens when hundreds of people try to buy the last voucher?

[Explore my portfolio](https://kevinliu-dev.vercel.app/)

## Selected projects

### [PolicyLens](https://github.com/K-L-16/PolicyLens) · Evidence-backed policy comparison

PolicyLens compares insurance documents and points to the page behind each finding. If a comparison lacks evidence from one of the selected policies, it flags the gap instead of ranking them.

I compared five retrieval strategies on **120 held-out synthetic queries**. Neural reranking raised hybrid search from **0.936 to 0.987 NDCG@5**; dense retrieval with the same reranker reached the same score. [See how the experiment works.](https://github.com/K-L-16/PolicyLens/blob/main/evaluations/README.md#paired-retrieval-experiment)

`Python` · `FastAPI` · `LangGraph` · `Milvus`

### [SpotFlow](https://github.com/K-L-16/SpotFlow-High-Concurrency-Backend) · Flash-sale ordering

A Redis Lua script checks stock and repeat orders in one atomic operation. RabbitMQ queues accepted requests for a worker to write to MySQL. In my JMeter peak-load test, this path handled **1,300+ requests/sec**, compared with **300** using database locking. [Follow an order through the pipeline.](https://github.com/K-L-16/SpotFlow-High-Concurrency-Backend#ordering-pipeline)

`Java` · `Spring Boot` · `Redis` · `RabbitMQ` · `MySQL`

## Test infrastructure

During my co-op at **Agfa HealthCare**, I tested whether we could split end-to-end tests without losing the failures they caught. I used fault injection to check that the service-level tests detected the faults and identified which service had failed.
