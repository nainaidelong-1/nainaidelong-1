# Shaofeng Tan · 谭绍锋

I study Control Engineering at Huazhong University of Science and Technology. My focus is LLM application and agent development, with an interest in agent tooling, retrieval, and evaluation.

Email `m202674022@hust.edu.cn` · [Gmail](https://mail.google.com/mail/?view=cm&fs=1&to=m202674022%40hust.edu.cn) · [Outlook.com](https://outlook.live.com/mail/0/deeplink/compose?to=m202674022%40hust.edu.cn) · [中文介绍](#中文介绍)

## Open source

My merged contributions to LanceDB's Python SDK cover two ranking edge cases. I added eight regression cases that failed before the fixes and passed afterward.

- **Hybrid search** · Preserved zero as a valid score and kept results with explicit null scores at the end of the ranking, so a missing score no longer aborts the batch. [LanceDB #5646](https://github.com/lancedb/lancedb/pull/5646) · [Regression test](https://github.com/lancedb/lancedb/blob/20576775f4df1a05d2037f9338bf5349a4a08cb2/python/python/tests/test_rerankers.py#L1644-L1677)
- **Multi-vector rank fusion** · Added null row ID validation to RRF and MRR to prevent different documents from sharing a fused score, including when deduplication is disabled. [LanceDB #5647](https://github.com/lancedb/lancedb/pull/5647) · [Regression test](https://github.com/lancedb/lancedb/blob/f7ca5a15b34b56bd3eef0ad8bf12762dd630afa2/python/python/tests/test_rerankers.py#L686-L693)

Other proposals cover trace context for combined metrics in Opik and plugin credential error tests in Dify. [Opik #10343](https://github.com/comet-ml/opik/pull/10343) · [Dify #48404](https://github.com/langgenius/dify/pull/48404) · [All pull requests](https://github.com/search?q=author%3Anainaidelong-1+is%3Apr&type=pullrequests)

## Education

- **Huazhong University of Science and Technology** · Control Engineering · Sep 2026–present
- **China University of Geosciences (Wuhan)** · Bachelor's degree in Automation · Sep 2022–Jun 2026

## 中文介绍

我是谭绍锋，目前在华中科技大学学习控制工程，本科就读于中国地质大学（武汉）自动化专业。我关注大模型应用开发、Agent 工具链、检索与评测。

我为 LanceDB 的 Python SDK 提交了两项已合并的修复，解决了混合检索遇到空分数时整批重排失败，以及不同文档因空行 ID 被分配到同一个融合分数的问题。两项改动共补充 8 个回归用例。 [混合检索 #5646](https://github.com/lancedb/lancedb/pull/5646) · [多向量重排 #5647](https://github.com/lancedb/lancedb/pull/5647)

邮箱 `m202674022@hust.edu.cn` · [Gmail 写信](https://mail.google.com/mail/?view=cm&fs=1&to=m202674022%40hust.edu.cn) · [Outlook.com 写信](https://outlook.live.com/mail/0/deeplink/compose?to=m202674022%40hust.edu.cn)
