---
name: taotie-cli-skill
version: 2.1
description: 使用 taotie-cli 统一操作项目分析、任务编排、服务器纳管、模板管理，以及本地执行会话。适用于本地研发工作流中的“查项目、排任务、看部署、驱动执行、回看历史、按模板创建项目”等场景。
---

# taotie-cli

`taotie-cli` 是一个面向本地研发工作流的薄封装 CLI。
当前 skill 适配 CLI `2.0` 稳定线。

它的核心定位不是在前端重复实现业务逻辑，而是：

- 用 `Typer + Rich` 提供清晰好用的命令外壳
- 把 `project`、`task`、`server` 的核心能力转发给后端服务
- 在 `template` 命令组里同时承担模板登记、模板拉取和初始化这类前端自动化动作
- 在 `run` 命令组里补上本地执行层，当前同时兼容 `opencode` 和 `codex`

## 什么时候用

当用户需要以下任一能力时，应优先考虑使用 `taotie-cli`：

- 查看或维护项目：主线、资源、矛盾池、ask 结果
- 推进矛盾闭环：扫描、修正、选择主要矛盾、分析转化路径、生成任务、回灌执行反馈
- 查看或维护看板任务：创建、移动、设优先级、归档完成池
- 查看或维护服务器与端口登记
- 查看或维护项目模板
- 根据模板创建本地项目骨架并执行初始化
- 通过访问口令读取后端保存的其他平台 token
- 查看后端异步任务状态
- 在本地驱动 `opencode` 或 `codex` 执行，并将执行会话和项目关联起来

如果用户只是要修改代码仓库本身，优先直接改代码。
如果用户要的是后端 OpenAPI 尚未覆盖的业务动作，不要强行绕 `taotie-cli` 做复杂兼容，应先确认后端是否已有接口。

## 前置条件

至少满足：

- 本机可执行 `taotie-cli`
- 后端服务可访问，默认是 `http://127.0.0.1:8000`

如果要使用执行层，还需要：

- 本机已安装 `opencode` 或 `codex`
- 默认执行器由 `TAOTIE_CLI_RUN_PROVIDER` 决定，默认值是 `opencode`
- `TAOTIE_CLI_OPENCODE_BIN` / `TAOTIE_CLI_CODEX_BIN` 可定位到对应可执行文件
- `TAOTIE_CLI_OPENCODE_HOME` / `TAOTIE_CLI_CODEX_HOME` 对应的目录可读写，默认分别是 `~/.local/share/opencode`、`~/.codex`

先做最小检查：

```bash
taotie-cli version
taotie-cli health
```

如果要检查执行层：

```bash
taotie-cli run --help
taotie-cli run session list
```

## 配置规则

默认配置文件路径：

```bash
~/.taotie-cli/.env
```

支持的关键环境变量：

```bash
TAOTIE_CLI_ENV_FILE
TAOTIE_CLI_API_BASE_URL
TAOTIE_CLI_API_TIMEOUT
TAOTIE_CLI_PLATFORM_TOKENS_ACCESS_TOKEN
TAOTIE_CLI_RUN_DB_PATH
TAOTIE_CLI_RUN_PROVIDER
TAOTIE_CLI_OPENCODE_BIN
TAOTIE_CLI_OPENCODE_HOME
TAOTIE_CLI_CODEX_BIN
TAOTIE_CLI_CODEX_HOME
```

推荐初始化：

```bash
taotie-cli init
```

然后在 `~/.taotie-cli/.env` 里维护持久配置，例如：

```bash
TAOTIE_CLI_API_BASE_URL=http://127.0.0.1:8000
TAOTIE_CLI_API_TIMEOUT=30
TAOTIE_CLI_PLATFORM_TOKENS_ACCESS_TOKEN=
TAOTIE_CLI_RUN_DB_PATH=~/.taotie-cli/run.db
TAOTIE_CLI_RUN_PROVIDER=opencode
TAOTIE_CLI_OPENCODE_BIN=opencode
TAOTIE_CLI_OPENCODE_HOME=~/.local/share/opencode
TAOTIE_CLI_CODEX_BIN=codex
TAOTIE_CLI_CODEX_HOME=~/.codex
```

运行时优先级：

```text
代码默认值 < ~/.taotie-cli/.env < 当前 shell 环境变量
```

## 命令地图

### 0. 公共入口

```bash
taotie-cli version
taotie-cli health
taotie-cli tokens
```

平台 token：

```bash
taotie-cli tokens
taotie-cli tokens --platform gitee
taotie-cli tokens --access-token <token>
```

约定：

- 默认读取 `TAOTIE_CLI_PLATFORM_TOKENS_ACCESS_TOKEN`
- 通过后端 `POST /api/v1/platform-tokens/reveal` 读取 `items`
- `403` 视为访问口令错误
- `503` 视为后端未配置平台 token 访问能力
- 不要把返回的 token 长期写入普通日志

### 1. 项目域

常用入口：

```bash
taotie-cli project list
taotie-cli project show <project_id>
taotie-cli project add <name> --summary "..."
taotie-cli project update <project_id> --status active
taotie-cli project archive <project_id>
taotie-cli project repository list <project_id>
taotie-cli project repository add <project_id> <name> --role backend --repo-url <repo_url>
taotie-cli project repository show <project_id> <repository_id>
taotie-cli project repository update <project_id> <repository_id> --status active
taotie-cli project repository archive <project_id> <repository_id>
```

项目主线：

```bash
taotie-cli project line show <project_id>
taotie-cli project line set <project_id> "主线内容" --mode direction
taotie-cli project line history <project_id>
```

项目资源：

```bash
taotie-cli project resource list <project_id>
taotie-cli project resource add <project_id> <name> <content> --type doc --summary "..."
taotie-cli project resource show <project_id> <resource_id>
```

项目矛盾：

```bash
taotie-cli project contradiction list <project_id>
taotie-cli project contradiction scan <project_id> --message "补充说明"
taotie-cli project contradiction show <project_id> <contradiction_id>
taotie-cli project contradiction update <project_id> <contradiction_id> --status active
taotie-cli project contradiction scan-run <project_id>
taotie-cli project contradiction review-run <project_id>
taotie-cli project contradiction principal-run <project_id>
taotie-cli project contradiction transformation-run <project_id>
taotie-cli project contradiction task-generation-run <project_id>
taotie-cli project contradiction reassessment-run <project_id>
```

矛盾闭环快捷入口：

```bash
taotie-cli project ask run <project_id> --message "一键执行矛盾闭环"
taotie-cli project ask results <project_id>
taotie-cli project ask show <project_id> <result_id>
```

Agent 反馈：

```bash
taotie-cli feedback add "run continue 卡住了" --project <project_id> --session-id <session_id> --category blocker --severity high
taotie-cli feedback add "这里的文案不清楚" --agent-id codex --category ux --severity medium --context '{"command":"task show"}'
```

矛盾闭环命令的推荐顺序：

```bash
taotie-cli project contradiction scan-run <project_id> --message "全量扫描矛盾池"
taotie-cli project contradiction review-run <project_id> --message "修正候选矛盾"
taotie-cli project contradiction principal-run <project_id> --message "选择主要矛盾"
taotie-cli project contradiction transformation-run <project_id> --message "分析主要矛盾转化路径"
taotie-cli project contradiction task-generation-run <project_id> --message "生成转化任务清单"
taotie-cli project contradiction reassessment-run <project_id> --message "回灌执行反馈并复盘矛盾池"
```

如果用户只要求“一键分析下一步”，优先用 `project ask run`。
如果用户明确提到某一环节，例如“选择主要矛盾”或“生成转化任务”，优先使用对应的细分 run 命令。

可审计推理摘要：

- `project contradiction list|scan` 的 `EVID/AUDIT` 列会显示证据数量和后端置信度。
- `project contradiction show` 查看单条矛盾的 `reasoning`，包括 `why_included`、`evidence_basis`、`scope_reason`、`coverage_note`、`confidence`。
- `project ask show` 查看完整矛盾闭环的 `reasoning_trace`，包括主要矛盾选择、转化分析、任务生成三段理由摘要。
- `task show` 查看任务的 `contradiction_effect` 和 `dependency_reason`。
- `run show <run_id>` 查看复盘 run 的 `result_summary.reasoning`。

### 2. 任务域

```bash
taotie-cli task list --project <project_id> --repository <repository_id>
taotie-cli task add "实现执行层" --project <project_id> --repository <repository_id> --executor AI
taotie-cli task show <task_id>
taotie-cli task update <task_id> --summary "..." --repository <repository_id>
taotie-cli task move <task_id> 就绪池 --priority 1
taotie-cli task priority <task_id> 1
taotie-cli task archive-done
```

### 3. 存档域

```bash
taotie-cli checkpoint list
taotie-cli checkpoint list --project <project_id>
taotie-cli checkpoint add "项目回档点" --project <project_id>
taotie-cli checkpoint add "全局存档" --scope global
taotie-cli checkpoint show <checkpoint_id>
taotie-cli checkpoint restore <checkpoint_id>
taotie-cli checkpoint remove <checkpoint_id>
```

checkpoint 规则：

- 当前默认语义是项目级实验回档，因此 `checkpoint add` 通常必须显式传 `--project <project_id>`。
- 只有显式传 `--scope global` 时，才创建兼容性的全局存档。
- `checkpoint show` 会展示 `git_state`、`restorable_tables`、`summary`、`external_state`，用于说明数据库回档范围、Git 是否可恢复、以及哪些外围资源不会真实回滚。
- `checkpoint restore` 会先提示风险，并说明系统会自动生成 `pre_rollback` 保护快照。
- `checkpoint add` 默认会读取项目下所有 active 仓库，并在每个有 `repo_local_path_hint` 的本地仓库创建 `checkpoint-<checkpoint_id>` tag 并推送 tags。
- `checkpoint restore` 默认会读取项目下所有 active 仓库，并在每个有 `repo_local_path_hint` 的本地仓库执行 `git fetch --tags`、`git reset --hard checkpoint-<checkpoint_id>` 并 `git push -f`。
- 如果显式传了 `--git-path`，则只处理这个单仓库目录，保持兼容模式。
- 如果不希望 CLI 触碰本地仓库，可显式传 `--no-git`。
- restore 成功后，优先关注返回的 `protection_checkpoint_id`，这是误读档后的后悔药。

### 4. 服务器与模板

服务器：

```bash
taotie-cli server list
taotie-cli server add "test-server" "ubuntu@1.2.3.4"
taotie-cli server show <server_id>
taotie-cli server recommend --env test
taotie-cli server health <server_id> --healthy true
taotie-cli server bootstrap-plan <server_id>
taotie-cli server port list
taotie-cli server port add <server_id> 8080 --project <project_id> --repository <repository_id>
```

模板：

```bash
taotie-cli template list
taotie-cli template add <name> <repo_url>
taotie-cli template show <template_id_or_name>
taotie-cli template update <template_id_or_name> --status active
taotie-cli template check --path <template_repo_dir>
taotie-cli template create <project_name> --template <template_id_or_name> --path <parent_dir>
taotie-cli template init --path <project_dir> --project-name <project_name>
taotie-cli template sync-ai --root <template_repo_dir> --module-path cli
```

模板工作流建议：

```bash
taotie-cli template list
taotie-cli template check --path ~/GitHub/my-template
taotie-cli template create my-app --template python-app --path ~/workspaces
taotie-cli template init --path ~/workspaces/my-app
```

约定：

- `template create` 会从后端模板登记里读取 `repo_url`，然后在本地执行 `git clone`
- `template check` 会检查模板仓库里是否具备 `.template-ai-mode.toml`，并校验当前配置流规范
- 创建完成后会自动移除新项目里的 `.git`
- 新模板不再要求 `scripts/` 或 `scripts/init.sh`；必须存在 `.template-ai-mode.toml`
- `template init` 默认按 `.template-ai-mode.toml` 执行配置流初始化，是模板创建后进入业务项目的正式入口
- `template init` 默认会把初始化后的项目自动登记到 `project list`；如果不希望登记，可显式传 `--no-register-project`
- 是否依赖环境变量 `GITEE_PAT` 由 `.template-ai-mode.toml` 的 `[init]` 配置决定；多数需要创建并推送 Gitee 仓库的模板仍应配置或传入 token
- `template sync-ai` 会优先使用本地 `template-ai-mode` 仓库；可通过 `--source-home`、`TAOTIE_CLI_TEMPLATE_AI_MODE_HOME` 或 `TEMPLATE_AI_MODE_HOME` 覆盖
- `template-ai-mode` 仓库可以继续作为纯 AI 模组与共享模板配置的来源仓库，实际执行入口统一收敛到 `taotie-cli`

### 5. run：后端异步任务 + 本地执行会话

后端异步任务：

```bash
taotie-cli run show <run_id> --watch
```

本地执行会话：

```bash
taotie-cli run start --project <project_id> --repository <repository_id> --path <dir> --prompt "帮我开始执行"
taotie-cli run start --provider codex --project <project_id> --repository <repository_id> --path <dir> --prompt "帮我开始执行"
taotie-cli run start --project <project_id> --repository <repository_id> --path <dir> --prompt "帮我开始执行" --background
taotie-cli run continue --session-id <session_id> --prompt "继续执行"
taotie-cli run continue --session-id <session_id> --prompt "继续执行" --background
taotie-cli run history --session-id <session_id>
taotie-cli run guide --session-id <session_id>
taotie-cli run history --session-id <session_id> --include-commentary --limit 20
```

执行模式说明：

- 默认前台执行，会提示当前命令可能持续较久，并等待执行器完成后再返回。
- 当前同时支持 `opencode` 和 `codex`，默认 provider 是 `opencode`；需要回退 Codex 时，启动会话时显式传 `--provider codex`
- 默认启用最高访问权限和解除沙箱模式；若需要收回权限，可显式传 `--no-unsafe`。
- `--background` 会在后台启动并立即返回，适合长任务或并行跑多个仓库。
- `run guide` 会根据会话来源生成一条可直接转发给用户的人类接管命令：`opencode --session <session_id> <path>` 或 `codex -C <path> resume <session_id>`。
- 执行会话元数据和清洗后的聊天历史会优先同步到后端 `run-sessions`，`run history` / `run session show|list` 默认优先查后端，查询失败时再回退本地缓存和原始会话目录：`~/.local/share/opencode` 或 `~/.codex`。
- `--background` 启动后会先注册后端 session 元数据；聊天历史会在后续 `run history`、前台续接或补同步时继续上传。

本地会话索引管理：

```bash
taotie-cli run session show --session-id <session_id>
taotie-cli run session list --project <project_id> --repository <repository_id>
taotie-cli run session bind --session-id <session_id> --project <project_id> --repository <repository_id>
taotie-cli run session unbind --session-id <session_id>
taotie-cli run session archive --session-id <session_id>
taotie-cli run session delete --session-id <session_id>
```

执行层的重要边界：

- `run start` 必须显式传 `--project`
- 如果一个项目下有多个执行仓库，优先同时传 `--repository`
- 后端 `run-sessions` 是执行会话主存储
- 本地 SQLite 只做缓存与离线兜底
- `~/.local/share/opencode` 与 `~/.codex` 是原始执行历史来源
- 前端 CLI 仍然负责发起本地执行，会话会记录自己的 `source`
- 本地 `run.db` 已兼容 `repository_id` 字段，老环境升级会自动迁移

## 推荐工作流

### 场景 1：围绕项目推进研发

```bash
taotie-cli project show <project_id>
taotie-cli task list --project <project_id> --repository <repository_id>
taotie-cli run start --project <project_id> --repository <repository_id> --path <repo_dir> --prompt "根据当前项目和任务开始执行"
taotie-cli run history --session-id <session_id>
```

### 场景 2：按矛盾闭环分析，再安排任务

```bash
taotie-cli project contradiction scan-run <project_id> --message "重新分析当前主线"
taotie-cli run show <run_id> --watch
taotie-cli project contradiction review-run <project_id> --message "修正矛盾池"
taotie-cli run show <run_id> --watch
taotie-cli project contradiction principal-run <project_id> --message "选择当前主要矛盾"
taotie-cli run show <run_id> --watch
taotie-cli project contradiction transformation-run <project_id> --message "分析转化路径"
taotie-cli run show <run_id> --watch
taotie-cli project contradiction task-generation-run <project_id> --message "生成转化任务清单"
taotie-cli run show <run_id> --watch
taotie-cli task add "..." --project <project_id>
```

如果想让后端一次跑完整链路，可以改用：

```bash
taotie-cli project ask run <project_id> --message "执行完整矛盾闭环并给出下一步"
taotie-cli run show <run_id> --watch
taotie-cli project ask results <project_id>
```

### 场景 3：多执行会话并行

```bash
taotie-cli run start --project <project_id> --repository <repo_a_id> --path <repo_a> --prompt "处理后端"
taotie-cli run start --project <project_id> --repository <repo_b_id> --path <repo_b> --prompt "处理前端"
taotie-cli run session list --project <project_id>
```

## 常见判断

- 如果用户说“看看项目现在什么情况”，先用 `project show`、`project line show`、`task list`
- 如果用户说“这个项目现在有哪些仓库”“给项目补一个 frontend/backend 仓库”，优先用 `project repository list|add|show|update|archive`
- 如果用户说“分析矛盾池”，用 `project contradiction scan-run`
- 如果用户说“修正/复盘矛盾池”，用 `project contradiction review-run`
- 如果用户说“选择主要矛盾”，用 `project contradiction principal-run`
- 如果用户说“怎么转化主要矛盾”，用 `project contradiction transformation-run`
- 如果用户说“把矛盾转成任务”，用 `project contradiction task-generation-run`
- 如果用户说“根据执行反馈重新判断”，用 `project contradiction reassessment-run`
- 如果用户说“一键给出下一步”，用 `project ask run`
- 如果用户问“为什么选这个矛盾/为什么生成这些任务/依据是什么”，优先查看 `project contradiction show`、`project ask show`、`task show` 或 `run show`
- 如果用户说“先做个存档”“给项目打快照”“我要回滚到某个 checkpoint”，用 `checkpoint add|show|restore`
- 如果用户说“帮我提一个 bug/建议/卡点反馈”，用 `feedback add`
- 如果用户说“我来指导”“让人类接手这个会话”“给我一条 resume 命令发给用户”，用 `run guide`
- 如果用户说“让执行器在某个目录里继续做”，优先用 `run session list` 找已有会话，再决定 `run continue`
- 如果用户明确说“在某个仓库里执行”“这个任务属于 frontend/backend 仓库”，优先补上 `--repository <repository_id>`
- 如果用户已经给了 `session_id`，优先用 `run session show` 或 `run history`
- 如果 `run continue` 报会话缺少工作目录，说明本地索引不完整，应先检查 `run session show` 以及对应的原始会话目录
- 如果用户说“根据模板创建一个新项目”或“把模板拉下来并初始化”，优先用 `template create` 和 `template init`
- 如果用户说“检查这个模板仓库合不合规”“看看模板缺什么”，优先用 `template check`，核心检查对象是 `.template-ai-mode.toml`
- 如果用户说“维护模板仓库本身”“跑 .template-ai-mode.toml”“同步 AGENTS/.agents”“同步 AI 能力”，优先用 `template check` 或 `template sync-ai`
- 如果用户说“读取 gitee/grafana token”“看看平台密码包”，优先用 `tokens`
- 如果只是想确认后端是否可用，先跑 `taotie-cli health`

## 故障排查

### `taotie-cli` 命令不存在

先确认安装和 PATH：

```bash
which taotie-cli
taotie-cli version
```

### 后端调用失败

先确认：

```bash
taotie-cli health
```

必要时临时覆盖地址：

```bash
TAOTIE_CLI_API_BASE_URL=http://127.0.0.1:8000 taotie-cli health
```

### 执行层报找不到本地执行器

检查：

```bash
echo "$TAOTIE_CLI_RUN_PROVIDER"
which opencode
which codex
echo "$TAOTIE_CLI_OPENCODE_BIN"
echo "$TAOTIE_CLI_CODEX_BIN"
```

如果默认走 OpenCode：

```bash
TAOTIE_CLI_RUN_PROVIDER=opencode TAOTIE_CLI_OPENCODE_BIN=/opt/homebrew/bin/opencode taotie-cli run session list
```

如果要切回 Codex：

```bash
TAOTIE_CLI_RUN_PROVIDER=codex TAOTIE_CLI_CODEX_BIN=/usr/local/bin/codex taotie-cli run session list
```

### 执行历史找不到

检查：

```bash
echo "$TAOTIE_CLI_OPENCODE_HOME"
echo "$TAOTIE_CLI_CODEX_HOME"
taotie-cli run session show --session-id <session_id>
```

如果本地索引存在但原始历史缺失，CLI 会报错；这时应以 `~/.local/share/opencode`、`~/.codex` 与本地 SQLite 状态为准定位问题。

## 不要这样用

- 不要把 `taotie-cli` 当成后端逻辑替代品；它是薄封装，不是完整业务引擎
- 不要在后端没有对应能力时，强行设计复杂前端兼容分支
- 不要依赖 `exp/*` 作为正式入口；正式能力以 `taotie-cli` 命令面为准
- 不要默认执行层一定可用；没有 `opencode` / `codex` 或没有对应原始会话目录时，只能使用非执行层命令
