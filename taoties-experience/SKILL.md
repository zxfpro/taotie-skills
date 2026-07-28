---
name: taoties-experience
description: 饕餮工具链的使用经验总纲。记录核心约定、工作流、常见陷阱与最佳实践。
---

# taoties-experience

taotie 系列工具链的统一经验索引。所有与 taotie-cli、项目模板、部署等相关的约定都记录在此。

## 基础约定

- **taotie-cli 是唯一入口**：模板/项目/任务/服务器/执行层全部通过 CLI 操作，不得绕过。了解能力时优先加载 `taotie-cli` skill 或 `taotie-cli --help`
- **代码项目目录**：统一放 `~/GitHub/`，工具/库类放 `~/GitHub/packages/`
- **项目定义**："项目"特指在 taotie-cli 中登记注册的，以 `taotie-cli project list` 输出为准
- **部署环境**：Sealos Cloud（`ns-5085gs39`，`gzg.sealos.run`）— 所有新项目部署到此

## Sealos 部署

| Skill | 用途 |
|-------|------|
| `sealos-deploy` | 一键部署到 Sealos Cloud |
| `sealos-database` | 云数据库（PG/MySQL/Redis） |
| `sealos-s3` | S3 兼容对象存储 |
| `docker-to-sealos` | Docker Compose → Sealos 模板 |
| `sealos-canvas` | 部署资源拓扑可视化 |

认证：`node <SKILL_DIR>/scripts/sealos-auth.mjs login <region-url>`，生成 `~/.sealos/kubeconfig`，后续用 `KUBECONFIG=~/.sealos/kubeconfig kubectl --insecure-skip-tls-verify <command>`。

## Gitee 与 Git 配置

**SSH 推送配置**（模板 init 默认 SSH remote，但 key 可能未添加）：

```bash
ssh -T git@gitee.com                              # 测试连接
cat ~/.ssh/id_ed25519.pub                         # 查看公钥
# 打开 https://gitee.com/profile/sshkeys 粘贴公钥（API 不支持）
git remote set-url origin git@gitee.com:<owner>/<repo>.git  # 验证后切换
```

**PAT scope 限制**：缺少 `hook`（无法 API 创建 webhook）和 `keys`（无法 API 添加 SSH key），需手动操作。

---

# 一、主要流程

## 项目生命周期

### 项目下架

```bash
ssh ubuntu@<host> "docker stop <project> 2>/dev/null; docker rm <project> 2>/dev/null"
taotie-cli server port remove <port_reservation_id>   # 需要完整 UUID
taotie-cli project archive <project_id>
```

可选：`rm -rf ~/GitHub/<project>` 删本地代码，`ssh` 清理远程 `/data/<project>/`。

### 多仓库协同（v2.0.33+）

多个关联仓库归入同一个项目，用 role 区分（cli/backend/frontend），不要各建独立项目。

```bash
taotie-cli project repository list <project_id>
taotie-cli project repository add <project_id> frontend \
  --role frontend --repo-url https://gitee.com/<owner>/<repo>.git \
  --repo-local-path-hint ~/GitHub/<frontend-project> --default-branch main
taotie-cli project repository archive <project_id> <repo_id>
```

checkpoint 在多仓库下：add 遍历所有 active 仓库打 git tag，restore 遍历所有仓库 git reset --hard + force push。

### checkpoint 存档与回滚（v2.0.33+）

存档时 CLI 自动创建 git tag，恢复时 CLI 执行 git reset + force push。

```bash
taotie-cli checkpoint add "描述" --project <project_id>       # 存档（自动 git tag + push）
taotie-cli checkpoint restore <checkpoint_id> --yes            # 恢复（DB + git reset + force push）
taotie-cli checkpoint list --project <project_id>
```

- restore 行为：DB 13 张表全量恢复 + Git 代码 force push，不覆盖 Docker/Sealos/Grafana 等外部资源
- 每次 restore 前自动生成 `pre_rollback` 保护存档
- `repo_local_path` 设置为本地开发路径（CLI 执行 git 操作的目录）

## 矛盾闭环工作流

```
1. scan-run          扫描矛盾池
2. principal-run     选择主要矛盾
3. transformation-run  分析转化路径
4. task-generation-run  生成任务清单
5. 【执行任务】
6. review-run        拿执行结果修正矛盾池
7. reassessment-run  回灌复盘
```

**定位：顾问，不是硬流程。** 需求明确简单直接做；需求模糊时用 scan + ask 拆解；多轮迭代才跑全流程。scan-run 超时/报错不要反复重试，直接切手动模式。

**ask run 是三合一快捷入口**（principal + transformation + task-generation）：

```bash
taotie-cli project ask run <project_id> --message "描述当前目标和上下文"
```

### 推荐流程

```bash
# 0. 设置主线 + 添加项目资源（新项目必须）
taotie-cli project line set <project_id> "主线内容" --mode direction
taotie-cli project resource add <project_id> "需求文档" "详细内容..." --type doc --summary "摘要"

# 1. 扫描矛盾
taotie-cli project contradiction scan-run <project_id> --message "扫描说明"

# 2. 三合一生成任务
taotie-cli project ask run <project_id> --message "描述当前目标和上下文"

# 3. 审查任务（可合并精简），手动创建看板任务
taotie-cli project ask show <project_id> <ask_result_id>
taotie-cli task add "任务标题" --project <pid> --executor AI

# 4. 看板流转 + opencode 执行
taotie-cli task move <id> 就绪池 --priority 1
taotie-cli task move <id> 执行池

# 5. 任务全部完成后，修正矛盾池 + 回灌复盘
taotie-cli project contradiction review-run <project_id> --message "修正说明"
taotie-cli project contradiction reassessment-run <project_id> --message "复盘说明"
```

主要矛盾解决后，reassessment-run 自动提升下一个矛盾，不需要手动干预。

## 任务看板

```
预备池 → 就绪池 → 执行池 → 完成池
                 ↘ 阻塞池 ↗
```

**流转规则：** 就绪池不能回退到预备池；不能跳过执行池直接到完成池（API 400）；执行池同时只能有一个任务。

**操作节奏：** 预备池全部移就绪 → 取最高优先级执行 → 完成后立即取下一个。

```bash
COLUMNS=200 taotie-cli task list --project <project_id>
taotie-cli task move <task_id> <泳道> --priority <优先级>
taotie-cli task update <task_id> --summary "摘要"
taotie-cli task priority <task_id> <优先级>
```

## 执行层

### 角色边界

**调度侧不写业务代码，只负责编排和验收。** 任务到执行池前不写任何代码。只有基础设施代码（Dockerfile 修复等）可以自己改。

### OpenCode（v2.0.40+）

```bash
taotie-cli run start --project <project_id> --repository <repo_id> \
  --path ~/GitHub/<project> --provider opencode --prompt "任务描述"
```

前置：`brew install anomalyco/tap/opencode`，`opencode auth list` 有 provider，`opencode run 'Respond with exactly: OPENCODE_SMOKE_OK'` 验证。Codex 因欠费暂停。

### 派发方式

**不用 delegate_task**（600s 超时限制），用 `terminal(background=true, notify_on_complete=true)` 调用 `taotie-cli run start`。派发后一句话结束（"已派发"），立即释放主 Agent。就绪池还有任务则继续流转，循环直到清空。

### 执行后验收

**验收三步：** 部署验证 → 功能验收 → 整体性检查。不通过 → 派发修正任务，通过 → review-run 同步矛盾。

1. **确认代码已提交推送** — ⚠️ opencode/codex 经常写完不 commit/push，必须 `git status --short` 检查
2. **检查常见遗漏：**

| 遗漏类型 | 表现 | 修复方式 |
|---------|------|---------|
| 未 commit/push | git status 有改动但无新 commit | `git add -A && git commit && git push` |
| CLI 入口不读 sys.argv | 命令行报 `unrecognized arguments` | 改 `argv_list = list(argv) if argv is not None else sys.argv[1:]` |
| 包安装后入口点过期 | `uv run` 报旧命令不支持新参数 | `uv pip uninstall <pkg> && uv pip install -e .` |

3. **检查部署状态** — Sealos 或 SSH 检查容器/服务状态。基础设施问题（Dockerfile、alembic、入口类 bug）调度侧直接修复
4. **验证执行器是否真正运行** — `taotie-cli run session` 为空说明子 agent 在直接写码
5. **验证类任务由调度侧直接执行** — curl 健康检查、接口调用、SSH 检查容器状态

**验收检查清单：**

- [ ] 构建 SUCCESS？
- [ ] `curl /health` 返回 200？
- [ ] CRUD 接口创建/列表/关联链路正常？
- [ ] `docker logs` 无 error/traceback？
- [ ] 新依赖已加入 Dockerfile？
- [ ] 新 Model 字段已有迁移文件？
- [ ] entrypoint.sh 能执行 alembic upgrade head？

### 会话记录归档

```bash
taotie-cli project resource add <pid> "会话记录-YYYYMMDD" "总结内容：决策、结论、约定、关键讨论等" --type doc --summary "..."
```

## Notebook 与 Colab

**所有 Jupyter Notebook 演示/汇报统一放到 `~/GitHub/report_notebooks/` 仓库**（远端 `https://github.com/zxfpro/report_notebooks`）。Colab 打开方式：`https://colab.research.google.com/github/zxfpro/report_notebooks/blob/main/<notebook>.ipynb`

Colab 不支持 Gitee，需同步到 GitHub。pip install 不受影响（`!pip install git+https://gitee.com/...` 正常）。

---

# 二、注意事项

## 矛盾闭环

- **review-run 必须等任务执行完成后才运行**，不是 scan-run 之后立即跑
- **ask run 在矛盾池为空时失败**，新项目需先 `taotie-cli project resource add` 添加资源
- **ask run 生成的任务不会自动建看板**，必须手动审查后 `task add`（可合并精简，5 个任务可合成 2-3 个）
- **矛盾信息过时时会生成"验证类"任务**（核查事实/确认完成情况），需更新项目资源后重新 scan + ask
- **scan-run 结果可能过时**，基于项目资源分析而非代码实际状态，需对照代码验证每条矛盾
- **scan-run 失败后**不要尝试 principal-run、review-run（都会报错"矛盾池为空"），直接手动建任务
- **节奏：** scan → ask 快速连跑不确认每步；review → reassessment 等全部任务完成后一起跑

## 任务看板命令陷阱

- `task list` 用 `--project-id`，`task add` 用 `--project`（两者不同）
- 就绪池不能回退到预备池（API 400）
- 进入执行池后优先级清空（显示 `-`），正常行为
- **优先级范围 1-4**，传 5 及以上报 422

## 执行层

- **opencode 可能一次完成多个任务**，仍需按看板规则流转（任务2 从就绪池→执行池→完成池），不需重新启动执行器
- **验证类任务由调度侧直接执行**（curl 健康检查、接口调用），不启动 opencode
- **Dockerfile 与 SQLite 兼容**：`sqlite3` 不需额外依赖；数据库文件路径需容器内可写；新增 `aiosqlite` 等第三方依赖时必须同步更新 Dockerfile
- **Gitee 平台故障**：`git push` 失败（`info/refs not valid`）不要反复重试，将任务移到阻塞池，恢复后移回就绪池
- **实时日志（v2.0.47+）**：终端实时输出 + 后端 15s heartbeats + Loki 查询 `{job=~".+"} |= "heartbeat"`；`last_heartbeat_at` 停止更新表示卡死

## 执行器常见失败规律

- 关注"任务描述"而非"系统可用性"——做关联 API 但不做实体 CRUD
- 可能假设 PostgreSQL，忽略 PRD 中的 SQLite 要求
- Dockerfile 依赖同步是最频繁的基础设施问题
- 迁移文件滞后是 Model 变更时最容易漏的步骤

## Notebook 编写规范

**❌ 不要用 `!` 魔法命令传中文参数**（弯引号 `""` 与 JSON 字符串分界符冲突）。**✅ 用 Python `subprocess` 包装 CLI 调用：**

```python
import subprocess

def mamo(*args):
    cmd = ['memo-repository', 'mamo'] + list(args)
    r = subprocess.run(cmd, capture_output=True, text=True)
    if r.returncode != 0:
        print(f'ERROR: {r.stderr.strip()}')
        return None
    return r.stdout.strip()
```

验证：`python3 -c "import json; json.load(open('xxx.ipynb')); print('JSON OK')"`。

---
# 新内容加到此处 👇

