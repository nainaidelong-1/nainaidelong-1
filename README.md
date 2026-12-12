## Retrieval & LLM evaluation

I work on Python tools for RAG and LLM evaluation. When a ranking looks wrong, I use small PyArrow tables to isolate the cause and turn the example into a regression test.

[All pull requests](https://github.com/search?q=author%3Anainaidelong-1+is%3Apr&type=pullrequests) · [Merged contributions](https://github.com/search?q=author%3Anainaidelong-1+is%3Apr+is%3Amerged&type=pullrequests)

### Merged into [LanceDB](https://github.com/lancedb/lancedb)

**[Multi-vector rank fusion · #5647](https://github.com/lancedb/lancedb/pull/5647)**

RRF treated two documents with null row IDs as one. In my example, it gave the first document twice its score (`2/61`) and dropped the second. I made RRF and MRR reject null IDs before combining scores, even with deduplication off.

**[Hybrid search · #5646](https://github.com/lancedb/lancedb/pull/5646)**

One null score could break an entire batch of vector and full-text results. I made the reranker sort nulls last, preserve valid zero scores, and apply the fill penalty only when a document is missing from one result set.

All eight regression cases I added failed before the fixes and passed afterward. [Rank fusion tests](https://github.com/lancedb/lancedb/blob/f7ca5a15b34b56bd3eef0ad8bf12762dd630afa2/python/python/tests/test_rerankers.py#L686-L693) · [Hybrid search tests](https://github.com/lancedb/lancedb/blob/20576775f4df1a05d2037f9338bf5349a4a08cb2/python/python/tests/test_rerankers.py#L1644-L1677)

### Other proposals

- [Opik #10343](https://github.com/comet-ml/opik/pull/10343) · Forward the task span so metrics can access the same trace data whether they run alone or together.
- [Dify #48404](https://github.com/langgenius/dify/pull/48404) · Test missing and deleted credentials through a real plugin controller and its tool lookup.

<details>
<summary>中文介绍</summary>

我主要用 Python 做检索增强生成（RAG）和大模型评测相关的开发。排查排序问题时，我会用几行 PyArrow 数据复现异常，再把这个例子写成回归测试。

**已合入 LanceDB**

- [多向量排序融合 #5647](https://github.com/lancedb/lancedb/pull/5647) · 不同文档的行 ID 都为空时，系统会把它们当作同一篇文档。在复现用例里，RRF 把两份分数都算给了第一篇，第二篇则被丢弃。我让 RRF 和 MRR 在合并分数前校验行 ID，即使关闭去重也拒绝空 ID。
- [混合检索 #5646](https://github.com/lancedb/lancedb/pull/5646) · 向量检索和全文检索都有结果时，一个空分数就可能导致整批重排失败。我让空分数排在末尾，保留有效的零分，只在某一路未命中时使用填充值。

这两项修复共新增 8 个回归用例，修复前全部失败，修复后全部通过。

**其他提案**

- [Opik #10343](https://github.com/comet-ml/opik/pull/10343) · 将任务的追踪信息传给组合评测中的各个指标，让它们能读取与单独评测时相同的数据。
- [Dify #48404](https://github.com/langgenius/dify/pull/48404) · 通过真实的插件控制器和工具查找流程，验证凭据缺失和凭据已删除两种异常情况。

</details>
