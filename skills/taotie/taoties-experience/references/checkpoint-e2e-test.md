# checkpoint 端到端测试（test-checkpoint 项目）

## 测试时间
2026-07-14

## 测试环境
- taotie-cli v2.0.33+
- 后端：http://82.156.182.152:8888
- 部署服务器：49.233.152.243 (ubuntu)
- 项目：test-checkpoint (fastapi 模板) → 端口 18440

## 测试流程

### 1. 项目创建
```bash
taotie-cli template create test-checkpoint --template fastapi --path ~/GitHub
GITEE_PAT=<token> taotie-cli template init --path ~/GitHub/test-checkpoint
# template init v2.0.33 自动写 repo_url、repo_local_path、default_branch
```

### 2. CI/CD 配置
- Jenkinsfile 指向 49.233.152.243:18440
- 端口注册：`taotie-cli server port add tencent-test 18440`
- Jenkins Job：`test_checkpoint` (pollSCM H/2)
- 构建#1 成功（26s）

### 3. 基线 checkpoint
```bash
taotie-cli checkpoint add "基线: 构建#1-模板部署成功" --project <pid>
```
结果：`67b91bc7`，自动创建并推送 git tag `checkpoint-67b91bc7...`

### 4. 开发 + 部署
Codex 添加 `/api/v1/hello` 端点 → commit 7fc4861 → push → Jenkins 构建#2 成功（13s）

### 5. 存档 B
```bash
taotie-cli checkpoint add "构建#2: 含hello端点" --project <pid>
```
结果：`f6f2985c`，git tag 自动创建

### 6. 代码变更
```bash
echo "# test rollback" >> app/api/v1/hello.py
git commit -m "test: rollback test" && git push
```
HEAD: 933f530

### 7. restore 到基线
```bash
taotie-cli checkpoint restore 67b91bc7 --yes
```
结果：
- DB 恢复 ✅（3 rows restored）
- git reset --hard ✅（HEAD → 7fc4861）
- force push ✅（远端 main → 7fc4861）
- 测试 commit 933f530 消失
- 自动生成 pre_rollback 保护快照

### 8. Jenkins 部署回滚代码
构建#3 成功（15s）→ 容器版本显示 `checkpoint-67b91bc7...`

### 9. 后悔药
```bash
taotie-cli checkpoint restore f6f2985c --yes  # 恢复到构建#2
```
结果：双向恢复均正常

## 关键发现

### ✅ 正常工作
- checkpoint add → git tag 自动创建 + 推送
- checkpoint restore → git reset --hard + force push
- DB 数据完整恢复
- 自动 pre_rollback 保护快照
- Jenkins pollSCM 自动部署回滚代码

### ⚠️ 注意事项
- repo_local_path 必须指向 CLI 本地可访问的 git 仓库（不是后端服务器）
- pre_rollback 存档不会自动清理，长期使用需定期清理
- Git 回滚不覆盖 Docker/Jenkins 等外部资源

### ❌ 已知问题
- 略多的输出格式中，部分字段使用英文 snake_case 而非中文标题（如 `git_push_status: client_managed`）
- `git_rollback_commit_sha` 显示 `-` 而非实际 SHA（可能是后端未填充）
