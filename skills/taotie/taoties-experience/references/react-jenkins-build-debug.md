# React 模板 Jenkins 构建调试记录

## 完整故障链（构建 #1-15）

### 构建 #1-3：JSON 引号损坏（5-23s 失败）

- **现象**：`npm ci` 报 `The npm ci command can only install with an existing package-lock.json`
- **根因**：旧版模板 init 脚本 `scripts/init_cli_project.py` 在替换版本号时，把 `package.json` 和 `package-lock.json` 中所有 `"version": "0.1.0"` 的闭合引号吞掉，变成 `"version": "0.1.0\n`。`package-lock.json` 中有 315 处此问题。
- **诊断**：`python3 -c "import json; json.load(open('package.json'))"` → JSONDecodeError
- **修复**：修复 package.json 引号 + `rm -f package-lock.json && npm install` 重新生成
- **状态**：**模板仓库已修复**，init 脚本现在用 `json.loads` + `json.dumps` 安全处理 JSON

### 构建 #4：lockfile 依赖版本全被替换（278s 失败）

- **现象**：`npm ci` 报 `lock file's @eslint/js@0.1.0 does not satisfy @eslint/js@9.39.5`
- **根因**：修复引号后，发现旧版 init 脚本把 lockfile 中所有依赖版本号都替换成了 `0.1.0`
- **修复**：`rm -f package-lock.json && npm install` 重新生成

### 构建 #5：BuildKit + 远程 Docker context 多阶段构建失败（72s 失败）

- **现象**：`COPY --from=builder /app/dist /usr/share/nginx/html` 报 `invalid from flag value builder: No such image: sha256:...`
- **根因**：BuildKit 在远程 Docker context 模式下无法正确引用多阶段构建的中间镜像
- **临时修复**：Jenkinsfile Build 阶段加 `DOCKER_BUILDKIT=0`

### 构建 #6：成功（162s）— 首次完整通过

- 多阶段构建 + `DOCKER_BUILDKIT=0`
- 瓶颈：`apk add gettext curl` 耗时 92s（57%）

### 构建 #7：多阶段 COPY --from=builder 复发（267s 失败）

- `DOCKER_BUILDKIT=0` 不是 100% 稳定，`COPY --from=builder` 间歇性失败
- **结论**：多阶段构建在远程 Docker context 上不可靠

### 构建 #8：单阶段 + apt-get 超时（602s ABORTED）

- 改用 `node:20-slim` + `apt-get install nginx`
- Debian apt 源（`deb.debian.org`）在腾讯云服务器上超时 10min
- **结论**：不要在腾讯云服务器上用 apt-get 装包

### 构建 #9-10：containerd-snapshotter 层提交失败（59-81s 失败）

- **现象**：`npm ci` 产生大层后报 `failed to export layer: CreateDiff: mount callback failed on /var/lib/containerd/tmpmounts/...: failed to commit: rename ... no such file or directory`
- **根因**：Docker 29.x 默认启用 `containerd-snapshotter`（`driver-type: io.containerd.snapshotter.v1`），处理大层（~150MB）时偶发层提交失败
- **为什么后端不受影响**：后端 pip 层只有 7 个包 ~30MB，不触发 snapshotter bug

### 构建 #11：BuildKit 需要 buildx（7s 失败）

- `DOCKER_BUILDKIT=1` 报 `BuildKit is enabled but the buildx component is missing or broken`
- Jenkins agent 的 Docker 没有安装 buildx 插件

### 构建 #12：SSH 直连构建仍触发 snapshotter bug（16s 失败）

- 改为 SSH 到远程服务器直接执行 `docker build`
- 但 Docker daemon 本身就是问题，SSH 直连也走同一个 daemon

### 构建 #13：关闭 containerd-snapshotter → 成功（64s）

- **根因修复**：`/etc/docker/daemon.json` 加 `"features": {"containerd-snapshotter": false}`
- 切回传统 `overlay2` 存储驱动
- 验证：`docker info | grep driver-type` 无输出 = 已关闭

### 构建 #14：统一方案 + 腾讯源 → 成功（45s）

- Jenkinsfile 与后端完全对齐（Docker context 方式）
- Dockerfile：单阶段 `nginx:alpine` + 腾讯云 apk/npm 镜像 + `sed` 替代 `envsubst`

### 构建 #15：全量缓存命中 → 成功（11s）

- 相同代码二次构建，全部 13 层 Docker layer 缓存命中
- 从 162s → 11s，提速 15 倍

## 构建 #6 时间分解

```
01:49:56 Pipeline Start
01:50:00 Checkout done (4s)
01:50:01 Verify remote access (1s)
01:50:01 Docker Build Start
01:50:02   Step 1-3: FROM node:20-slim + WORKDIR + COPY package.json
01:50:02   Step 4: npm ci start
01:50:20   Step 4: npm ci done (17s install, 39s total with layer commit)
01:50:43   Step 5-6: COPY source + npm run build
01:50:54   Step 6: vite build done (3.98s)
01:50:57   Step 7-8: FROM nginx:alpine + apk add start
01:52:29   Step 8: apk add done (92s!) ← BIGGEST BOTTLENECK
01:52:31   Step 9-14: COPY + CMD (image built)
01:52:32 Upload deploy files (scp)
01:52:34 Pre-deploy check + Deploy
01:52:35 Health check passed (attempt 1)
01:52:37 Pipeline End (SUCCESS)
```

## 根因分析：为什么后端稳定、前端不稳定

| 对比项 | 后端 test-fas-4 | 前端 test-react |
|--------|----------------|----------------|
| Dockerfile | 单阶段 python:3.13-slim | 多阶段 node → nginx |
| 包管理 | pip install 7 个包 ~30MB | npm ci 254 个包 ~150MB |
| 构建方式 | Docker context（一直没改） | Docker context（改了好几版） |
| 构建历史 | 一直成功 | #6 唯一成功，#7-#12 全失败 |

**根本原因不是前端代码的问题，是远程服务器 Docker 29.x 的 containerd-snapshotter bug。** 后端 pip 层小没触发，前端 npm 层大触发了。

## containerd-snapshotter 修复步骤

```bash
# 1. 检查当前存储驱动
ssh ubuntu@49.233.152.243 "docker info | grep -E 'Storage|driver-type'"
# 如果显示 "driver-type: io.containerd.snapshotter.v1" → 需要修复

# 2. 修改 daemon.json
ssh ubuntu@49.233.152.243 'sudo bash -c "cat > /etc/docker/daemon.json <<EOF
{
  \"registry-mirrors\": [\"https://docker.m.daocloud.io\", \"https://dockerproxy.com\"],
  \"features\": {\"containerd-snapshotter\": false}
}
EOF
systemctl restart docker
sleep 3
docker info 2>&1 | grep -E \"Storage|driver-type\""'
# 应显示 "Storage Driver: overlay2" 且无 driver-type 行

# 3. 如果仍有残留问题，清理 containerd tmpmounts
ssh ubuntu@49.233.152.243 "sudo systemctl stop docker && sudo rm -rf /var/lib/containerd/tmpmounts/* && sudo systemctl start docker"
```

## 最终 Dockerfile（模板已内置）

```dockerfile
FROM nginx:alpine

RUN sed -i 's|https://dl-cdn.alpinelinux.org|https://mirrors.cloud.tencent.com|g' /etc/apk/repositories \
  && apk add --no-cache nodejs npm curl

WORKDIR /app

COPY package*.json ./
RUN npm config set registry https://mirrors.cloud.tencent.com/npm/ \
  && npm ci

COPY . .
RUN npm run build \
  && rm -rf /usr/share/nginx/html/* \
  && cp -r /app/dist/* /usr/share/nginx/html/

COPY nginx.conf.template /etc/nginx/conf.d/default.conf.template
COPY deploy/entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

EXPOSE 80

CMD ["/entrypoint.sh"]
```

## 最终 entrypoint.sh（sed 替代 envsubst）

```sh
#!/bin/sh
set -eu
: "${BACKEND_HOST:=backend}"
: "${BACKEND_PORT:=8000}"
sed \
  -e "s|__BACKEND_HOST__|${BACKEND_HOST}|g" \
  -e "s|__BACKEND_PORT__|${BACKEND_PORT}|g" \
  /etc/nginx/conf.d/default.conf.template \
  > /etc/nginx/conf.d/default.conf
exec nginx -g 'daemon off;'
```

## 关键命令

```bash
# 检查构建状态
curl -s -u "zxf:11eaaeecd7216637b69a4b7c8040fb6bf3" \
  "http://192.144.182.86:8080/job/test-react/api/json?tree=builds%5Bnumber,result,duration%5D%7B0,3%7D"

# 拉取构建日志
curl -s -u "zxf:11eaaeecd7216637b69a4b7c8040fb6bf3" \
  "http://192.144.182.86:8080/job/test-react/<N>/consoleText" | tail -80

# 触发构建（有参数的 Job 用 buildWithParameters）
curl -s -u "zxf:11eaaeecd7216637b69a4b7c8040fb6bf3" -X POST \
  "http://192.144.182.86:8080/job/test-react/buildWithParameters?BRANCH=main&DRY_RUN=false"

# 验证部署
curl -s "http://49.233.152.243:18300/"                    # 前端
curl -s "http://49.233.152.243:18300/api/v1/health"       # 后端代理
curl -s "http://49.233.152.243:18300/api/v1/users?page=1" # CRUD 接口
```
