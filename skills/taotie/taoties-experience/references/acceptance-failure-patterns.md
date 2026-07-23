# 验收失败模式速查

videocli-backend Phase1 验收实录：11 次构建，3 轮驳回，最终通过。

## 失败模式

| # | 构建 | 错误 | 根因 | 修复方 | 类型 |
|---|------|------|------|--------|------|
| 1 | #4 | `ModuleNotFoundError: sqlmodel` | pyproject.toml 加了依赖，Dockerfile 没同步 | 调度侧 | infra |
| 2 | #6 | `connection refused` (PostgreSQL) | 引入 psycopg2-binary，部署环境无 PG | 执行侧 | 设计 |
| 3 | #7 | `no such table` | 迁移文件未包含新字段 | 调度侧 | infra |
| 4 | #9 | `script_location` not found | Dockerfile 未 COPY alembic.ini | 调度侧 | infra |
| 5 | #10 | `table has no column kind` | Model 字段变更后未跑 autogenerate | 执行侧 | 漏做 |

## 发现的规律

1. Codex 关注"任务描述"而非"系统可用性"——做关联 API 但不做实体 CRUD
2. Codex 假设 PostgreSQL，忽略了 PRD 中的 SQLite 要求
3. Dockerfile 依赖同步是最频繁的基础设施问题
4. 迁移文件滞后是 Model 变更时最容易漏的步骤

## 验收检查清单

- [ ] 构建 SUCCESS？
- [ ] `curl /health` 返回 200？
- [ ] `curl POST /api/v1/entity` 创建实体 → 200/201？
- [ ] `curl GET /api/v1/entity` 列表 → 200？
- [ ] 完整链路：创建实体 → 关联 → Ready 读取 → 数据完整？
- [ ] `docker logs` 无 error/traceback？
- [ ] 所有新依赖都已加入 Dockerfile？
- [ ] 新 Model 字段已有对应迁移文件？
- [ ] entrypoint.sh 能正常执行 alembic upgrade head？
