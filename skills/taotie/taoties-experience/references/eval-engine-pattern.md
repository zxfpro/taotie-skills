# 检索评估引擎模式

## 数据集 JSON schema

```json
{
  "name": "basic_semantic",
  "description": "基础语义召回测试",
  "memories": [
    {"id": "m1", "content": "...", "tags": ["python"]}
  ],
  "queries": [
    {
      "query": "Python 异步编程",
      "relevant_ids": ["m1", "m3"],
      "tags_filter": null,
      "created_after": null,
      "created_before": null
    }
  ]
}
```

## 评估循环

```
1. reset_storage()    → 清空 project-info/
2. populate_memories() → 逐条 mamo add
3. 逐 query:
   a. recall_memories(query, tags, time_range)
   b. 对比返回的 memory_ids vs relevant_ids
   c. 记录 retrieved_ids, hit_ranks
4. compute_metrics(per_query_results, k)
```

## 四个指标

| 指标 | 公式 | 含义 |
|------|------|------|
| **recall@k** | `|retrieved ∩ relevant| / |relevant|` | 相关记忆中命中了多少 |
| **precision@k** | `|retrieved ∩ relevant| / k` | top-k 中有多少是相关的 |
| **MRR** | `mean(1 / first_relevant_rank)` | 第一个相关结果的平均排位倒数 |
| **NDCG@k** | `DCG / IDCG`，DCG = `Σ rel_i / log2(rank_i+1)` | 折损累计增益，考虑排名权重 |

所有指标按 query 取平均。

## 实测数据（hash vs semantic, k=5）

| 数据集 | 模式 | recall@k | MRR | NDCG@k |
|--------|------|----------|-----|--------|
| basic_semantic | hash→semantic | 0.20→**0.80** | 0.20→0.52 | 0.20→0.59 |
| tag_filter | 持平 | 0.93 | 1.00 | 0.95 |
| time_decay | 持平 | 1.00 | 0.80 | 0.84 |
| mixed_scenario | hash→semantic | 0.94 | 0.62→0.81 | 0.70→0.84 |

## 关键发现

- **semantic 在纯语义场景收益最大**（basic_semantic recall 4x）
- **过滤驱动场景（tag/time）hash 和 semantic 持平**：标签/时间过滤本身已经够精准
- **NDCG 普遍低于 MRR**：多命中场景中靠后位置的命中贡献被折扣
- **SHA-256 hash embedding 不可用于语义检索**，纯靠运气碰词匹配
