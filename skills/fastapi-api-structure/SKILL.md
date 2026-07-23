---
name: fastapi-api-structure
description: 当你在这个 FastAPI 模板中开发或重构 API 时使用。它要求业务 API 统一通过 `app/api/v1` 下基于 `APIRouter` 的版本化路由组织，共享能力放在 `app/core`，请求/响应模型放在 `app/schemas`，数据模型放在 `app/models`，业务逻辑放在 `app/services`。
---

# FastAPI API 结构规范

在这个模板中新增、迁移或审查 API 代码时，都应使用这个 skill。

如果需要一个信息密度较高的 API 参考实现，请先查看 `app/example_of_structural_usage/demo-api-v1-rich-router.py`，再创建新的功能路由。

## 核心规则

所有业务 API 都必须使用 `APIRouter` 实现，并通过当前主版本路由统一注册。

不要把业务路由直接写进 `app/main.py`。`main.py` 只负责创建 FastAPI 应用、注册中间件、挂载静态文件，以及接入版本化路由。

## 目录边界

```text
app/
  main.py
  api/
    v1/
      router.py
      <feature>.py
  core/
    <shared_capability>.py
  schemas/
    <feature>.py
  models/
    <feature>.py
  services/
    <feature>.py
```

- `app/api/v1/`：版本化 API 路由，按功能或资源拆分文件。
- `app/api/v1/router.py`：把所有 v1 功能路由聚合到 `api_v1_router`。
- `app/core/`：共享框架能力或横切能力，例如 health、安全、生命周期、依赖注入、配置辅助等。
- `app/schemas/`：API 路由使用的 Pydantic 请求 / 响应模型。
- `app/models/`：ORM 模型、持久化模型和领域数据结构。
- `app/services/`：由路由调用的业务逻辑与编排层。

## Router 模式

每个功能创建一个 router：

```python
from fastapi import APIRouter

router = APIRouter(prefix="/items", tags=["items"])


@router.get("")
async def list_items():
    return []
```

并在 `app/api/v1/router.py` 中注册：

```python
from fastapi import APIRouter

from app.api.v1.items import router as items_router

api_v1_router = APIRouter()
api_v1_router.include_router(items_router)
```

`app/main.py` 必须接入版本路由：

```python
app.include_router(api_v1_router, prefix="/api/v1")
```

## 健康检查

保留 `GET /` 作为部署健康检查接口。它应当简单、稳定，便于 Docker、负载均衡器和部署工具使用。

你也可以在 `/api/v1` 下提供版本化健康检查接口，例如 `GET /api/v1/health`，但应复用同一个核心健康数据构造逻辑。

## Apifox 客户端工作流

对于会被前端、外部集成或自动化业务流使用的 API，应把 Apifox mock 与 Apifox CLI 场景一起视为 API 开发产出的一部分。

API 路由定义应提供足够的信息，以支持 mock 与场景生成：

- `summary`
- `description`
- `response_model`
- `responses`
- request examples
- `openapi_examples`
- `Query` 与 `Path` 参数说明
- 正向与异常响应示例

当项目需要 Apifox 自动化时，使用 `docs/apifox/` 下的 Apifox CLI payload 文件：

```text
docs/apifox/
  test-scenario-create-<domain>-<case>.json
  test-scenario-update-<domain>-<case>.json
  test-suite-create-<domain>.json
  test-suite-update-<domain>.json
  RESOURCE_INDEX.md
```

场景应按业务目标拆分，而不是堆成一个超长场景：

- `smoke`：最短关键路径。
- `create`：创建资源或测试数据。
- `read`：列表、详情、查询或搜索。
- `state`：启用、停用或状态迁移。
- `cleanup`：删除或回滚测试数据。
- `e2e`：可选的全流程参考。

构建一个 suite 来聚合这些聚焦场景。保留一个长链路 end-to-end 场景作为参考没有问题，但它不应成为唯一的回归验证面。

在连接步骤时：

- 优先使用 Apifox 动态值引用前一步输出。
- 如果某个独立脚本步骤无法访问上一步响应，就不要在其中依赖 `pm.response`。
- 对于异步导入、任务、索引或延迟状态变更，要在断言前显式增加轮询步骤。
- 将稳定 ID 与运行命令记录在 `docs/apifox/RESOURCE_INDEX.md` 中。

常用命令：

```bash
apifox test-scenario create --project <PROJECT_ID> --file docs/apifox/test-scenario-create-<domain>-<case>.json
apifox test-scenario update <SCENARIO_ID> --project <PROJECT_ID> --file docs/apifox/test-scenario-update-<domain>-<case>.json
apifox test-scenario run <SCENARIO_ID> --project <PROJECT_ID> --environment <ENV_ID> --reporters cli
apifox test-suite create --project <PROJECT_ID> --file docs/apifox/test-suite-create-<domain>.json
apifox test-suite update <SUITE_ID> --project <PROJECT_ID> --file docs/apifox/test-suite-update-<domain>.json
```

## 审查清单

- 新 API 代码使用了 `APIRouter`。
- 新 router 已被接入 `app/api/v1/router.py`。
- 新路由包含清晰的 `summary`、`description`、`response_model`、参数说明和真实示例。
- `app/main.py` 中没有业务路由。
- 共享框架行为位于 `app/core`。
- 业务逻辑位于 `app/services`。
- 请求与响应模型位于 `app/schemas`。
- ORM 模型、持久化模型和领域数据结构位于 `app/models`。
- 新增路由时，测试覆盖了对应的版本化 API 路径。
- 面向集成的 API 提供了可用于 mock 的示例，并在合适时补充 Apifox CLI 场景。
