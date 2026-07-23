# faiss 迁移实战：vectordb/docarray → faiss-cpu

## 背景

`vectordb` + `docarray` 在 Python 3.12 下完全不可用（`DocList is not subscriptable`），迁移到 `faiss-cpu`。

## 迁移中发现的 3 个隐藏 bug

### Bug 1: 路径层级错误（`parents[n]` 差一层）

**现象：** `reset_storage()` 清理了错误的目录，旧索引残留导致维度不匹配。

**根因：** `evaluation.py` 中 `__file__` 的深度与 storage 层不同：
- `storage/vector_store.py`：`parents[3]` = 项目根目录 ✅
- `evaluation.py`：`parents[3]` = `~/GitHub/`（上层目录）❌，应为 `parents[2]`

**教训：** 用 `parents[n]` 推导项目根目录时，必须数准文件在目录树中的深度。不同模块深度不同。

### Bug 2: SQLite `ORDER BY` 覆盖向量排序

**现象：** semantic 模式下所有查询返回相同 top-5 结果，向量相似度排序被丢弃。

**根因：** `fetch_summaries_by_ids()` 内部有 `ORDER BY weight DESC, created_at DESC`，从 faiss 获取的候选 IDs 进入 SQLite 后被重新排序。

**修复：** 新增 `preserve_order` 参数，向量召回路径传 `True`，SQLite 用 `CASE WHEN memory_id = ? THEN 0 ... END` 保持传入顺序。

### Bug 3: faiss + torch OpenMP 冲突

**现象：** `semantic` 模式首次运行时崩溃，报 `OMP: Error #15: Initializing libomp...`

**根因：** `faiss-cpu` 和 `torch`（sentence-transformers 的依赖）都加载 OpenMP 库，冲突。

**修复：** 在 `import faiss` / `import torch` 之前：
```python
os.environ.setdefault("KMP_DUPLICATE_LIB_OK", "TRUE")
```

## 迁移检查清单

- [ ] 路径层级数对了吗？不同模块深度不同
- [ ] SQLite 查询是否覆盖了向量排序？
- [ ] 设置了 `KMP_DUPLICATE_LIB_OK=TRUE`？
- [ ] 清除旧索引（`rm -rf project-info/vectordb`）避免维度残留
- [ ] faiss IndexFlatIP 维度与 embedding 输出一致
- [ ] pyproject.toml 移除 vectordb/docarray，添加 faiss-cpu
