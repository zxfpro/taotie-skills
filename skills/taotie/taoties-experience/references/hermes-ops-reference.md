# Hermes 运维参考

## config 修改规则

- **禁止直接编辑 `~/.hermes/config.yaml`**：Agent 无法直接修改该文件（安全限制），会报 `Refusing to write to Hermes config file`
- **正确方式**：使用 `hermes config set <key> <value>`

```bash
# 示例：关闭全局 session 重置
hermes config set session_reset.mode none

# 验证
grep -A3 '^session_reset:' ~/.hermes/config.yaml
```

## session 每日重置问题

症状：用户在 Telegram 平台，`platforms.telegram.session_reset.mode` 已设为 `none`，但会话仍每天凌晨重置。

根因：`group_sessions_per_user: true`（默认）+ 全局 `session_reset.mode: both`（默认），全局每日重置跨平台影响了 Telegram 会话。

修复：同时关闭全局和 Telegram 两处：

```yaml
session_reset:
  mode: none          # ← 全局关掉

platforms:
  telegram:
    session_reset:
      mode: none      # ← Telegram 关掉
```

## Gateway 重启限制

- **禁止从 Gateway 内部重启自己**：`hermes gateway restart` 在 gateway 进程内执行会被阻止
  - 错误：`Blocked: cannot restart or stop the gateway from inside the gateway process`
- **正确方式**：用户在外部终端执行 `hermes gateway restart`
- Gateway 由 launchd 管理，kill 后会自动拉起

## Docker 连接问题（macOS）

- Docker CLI 版本存在 ≠ daemon 运行中
- macOS 上 Docker Desktop 需要手动启动
- 检查：`docker ps`（不是 `docker --version`）
- Docker socket 可能在 `/var/run/docker.sock` 或 `~/.docker/run/docker.sock`
