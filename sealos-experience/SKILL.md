---
name: sealos-experience
description: Sealos Cloud 使用经验总纲，按场景记录实现步骤、方法和常见陷阱。与 sealos-deploy/database/s3/canvas 等操作 skill 互补。
---

# sealos-experience

Sealos Cloud 实战经验索引，按使用场景组织。每个场景记录完整步骤、关键决策点和踩过的坑。

> 各场景的具体命令细节请查阅对应的 sealos-* skill（sealos-deploy / sealos-database / sealos-s3 / sealos-canvas / sealos-app-builder）。本 skill 侧重场景级经验、决策逻辑和避坑。

## 基础环境

- **集群**：`ns-5085gs39`，入口 `gzg.sealos.run`
- **认证**：`~/.sealos/kubeconfig`，通过 `node <SKILL_DIR>/scripts/sealos-auth.mjs login <region-url>` 获取
- **kubectl 调用方式**：`KUBECONFIG=~/.sealos/kubeconfig kubectl --insecure-skip-tls-verify <command>`
- **namespace**：`ns-5085gs39`

---

# 场景索引

---

## 场景 A：从腾讯云镜像仓库部署到 Sealos 应用管理

### 目标
将腾讯云 TCR 个人版镜像仓库中的镜像，通过 Sealos Template API 部署为应用管理可见的实例。

### 前提条件
- 腾讯云 TCR 个人版已开通，有命名空间和仓库
- Sealos 已认证（`~/.sealos/kubeconfig` 存在）
- `deploy-template.mjs` 脚本可用（sealos-deploy skill）

### 步骤

1. **确认镜像信息**
   ```bash
   # 镜像完整地址格式：ccr.ccs.tencentyun.com/<命名空间>/<仓库名>:<tag>
   # 例：ccr.ccs.tencentyun.com/zxfhermes/hermes-agent:20260805-010000

   # 查询 TCR 仓库 tag
   tccli tcr DescribeImagePersonal --RepoName <命名空间>/<仓库名> --Tag "" 2>&1
   ```

2. **创建 imagePullSecret（私有镜像必须）**
   ```bash
   KUBECONFIG=~/.sealos/kubeconfig kubectl --insecure-skip-tls-verify -n ns-5085gs39 \
     create secret docker-registry <secret-name> \
     --docker-server=ccr.ccs.tencentyun.com \
     --docker-username=<腾讯云Uin> \
     --docker-password=<TCR密码> \
     --docker-email=none@example.com \
     --dry-run=client -o yaml | \
     kubectl --insecure-skip-tls-verify apply -f -
   ```
   > 注意：imagePullSecret 创建一次即可，多个实例共用同一个 secret。

3. **准备 Sealos 模板 YAML**
   模板核心结构：
   ```yaml
   apiVersion: app.sealos.io/v1
   kind: Template
   metadata:
     name: <应用名>        # 必须小写，不能用变量
   spec:
     title: <显示名>
     templateType: inline
     defaults:
       app_name:
         type: string
         value: <应用名>-${{ random(8) }}   # 必须含 random(8)
       app_host:
         type: string
         value: <应用名>-${{ random(8) }}
     inputs:                # 应用管理可编辑的环境变量
       KEY:
         description: '说明'
         type: string
         default: '值'
         required: true/false
   ---
   apiVersion: apps/v1
   kind: StatefulSet        # 需要持久存储用 StatefulSet
   metadata:
     name: ${{ defaults.app_name }}
   spec:
     serviceName: ${{ defaults.app_name }}
     template:
       spec:
         imagePullSecrets:
           - name: <secret-name>    # 引用第2步创建的 secret
         containers:
           - name: ${{ defaults.app_name }}
             image: <完整镜像地址>
             imagePullPolicy: IfNotPresent
             env:
               - name: KEY
                 value: ${{ inputs.KEY }}
             volumeMounts:
               - name: vn-optvn-data
                 mountPath: /opt/data
     volumeClaimTemplates:           # Sealos 扩展，自动创建 PVC
       - metadata:
           name: vn-optvn-data
           annotations:
             path: /opt/data
             value: '5'
         spec:
           accessModes: [ReadWriteOnce]
           resources:
             requests:
               storage: 5Gi
   ---
   apiVersion: v1
   kind: Service
   # ... 端口映射
   ---
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   # ... 公网域名
   ---
   apiVersion: app.sealos.io/v1
   kind: App
   # ... 应用管理入口（最后一个资源）
   ```

4. **dry-run 验证**
   ```bash
   node <SKILL_DIR>/scripts/deploy-template.mjs <模板路径> --dry-run
   ```
   > dry-run 不创建资源，只验证模板格式和配额。确认 success=true、status=200。

5. **正式部署**
   ```bash
   node <SKILL_DIR>/scripts/deploy-template.mjs <模板路径>
   ```
   > 成功返回 status=201。如果 409 说明 Instance 已存在，需先删除。

6. **部署后验证**
   ```bash
   # pod 状态
   KUBECONFIG=~/.sealos/kubeconfig kubectl --insecure-skip-tls-verify -n ns-5085gs39 get pod <app>-0
   # 应用管理可见性
   kubectl get instances.app.sealos.io <app>
   # 公网访问
   curl -u admin:hermes123 https://<host>/api/status
   ```

### 关键决策点

| 决策 | 说明 |
|------|------|
| StatefulSet vs Deployment | 需要持久存储用 StatefulSet（volumeClaimTemplates 是标准 K8s），Deployment 的 volumeClaimTemplates 是 Sealos 扩展 |
| 镜像地址 | 完整路径 `ccr.ccs.tencentyun.com/命名空间/仓库名:tag`，不能省略域名 |
| imagePullSecret | 私有镜像必须配，否则 ImagePullBackOff。secret 创建一次多个实例共用 |
| inputs 设计 | 需要用户在应用管理修改的值设为 inputs，固定值直接写死 |
| app_host | 必须含 `${{ random(8) }}`，否则域名冲突 |
| volumeClaimTemplates | name 用 vn- 命名规则（路径特殊字符替换为 vn-） |

### 常见陷阱

- **忘记 imagePullSecret**：私有镜像报 `ImagePullBackOff`，需要在 STS spec 里声明 `imagePullSecrets`
- **Instance 已存在（409）**：同名 Instance 不能重复创建，需先 `delete instances.app.sealos.io <name>`
- **volumeClaimTemplates 位置错误**：必须和 `template` 同级（在 `spec` 下），不是在 `template.spec` 里
- **删 Instance 重建会换域名**：`app_host` 含 random，每次部署生成新域名，旧 URL 失效
- **更新镜像不换域名**：用 `kubectl set image sts <app> <app>=<新镜像>`，不要删 Instance 重建
- **镜像名重复**：Sealos UI 填镜像名时不要带仓库地址前缀，否则变成 `ccr.ccs.tencentyun.com/ccr.ccs.tencentyun.com/...`
- **ConfigMap 不被 Template API 支持**：`volumes.configMap` 声明在 Template API 里不生效，改用环境变量 + entrypoint 写文件
- **创建实例必须改名**：从模板创建新实例时，必须修改 `metadata.name`、`app_name`、`app_host`、`title` 等字段为唯一名称。直接用模板默认名会报 409（Instance already exists）
- **遇到同名 Instance 不能直接删除重建**：如果已有同名实例正在运行（特别是别人在用的生产实例），**绝对不能直接 `delete instances.app.sealos.io <name>`**。正确做法是换一个新名字部署，或者先确认该实例确实可以删除后再操作。误删正在使用的实例会导致数据丢失、服务中断

---

## 场景 B：Devbox 开发 → 打版本 → 部署到 Instance

### 目标
在 Sealos Devbox 中开发代码，确认无误后打版本发布，最终转为 Instance 部署并配置公网域名。

### 角色
- **Agent**：创建 Devbox、拷入代码、打版本、部署 Instance
- **面板人员**：在 Devbox 桌面查看开发状态，在应用管理查看最终 Instance

### 流程

```
Devbox（开发） → Release（打版本） → Instance（部署上线）
     ↑                                    ↑
  代码迭代                           面板可见 + 域名访问
```

### 步骤

#### 1. 创建 Devbox（开发环境）

```bash
# 创建 Devbox
sealos-cli devbox create --name <项目名> --runtime python --cpu 2 --memory 4 --port 8000:http:public
```

- Devbox 会出现在 Sealos 桌面的「Devbox」列表中
- 面板人员可以在桌面上看到并点击进入开发界面
- `--port 8000:http:public` 开放公网访问，开发期间可实时预览

#### 2. 拷入代码

```bash
# 从本地拷入
kubectl cp ~/path/to/project/. <devbox-name>:/home/devbox/project/

# 或从 Git 拉取（在 Devbox 内执行）
kubectl exec <devbox-name> -- git clone <repo-url> /home/devbox/project
```

#### 3. 开发与调试

```bash
# 进入 Devbox 执行命令
kubectl exec -it <devbox-name> -- bash

# 安装依赖
cd /home/devbox/project
pip install -r requirements.txt

# 运行项目
python main.py  # 或 gunicorn、uvicorn 等
```

- 开发期间通过 Devbox 公网地址实时预览
- 代码修改后重启服务即可生效
- 面板人员可通过 Devbox 桌面入口查看

#### 4. 打版本（Release）

```bash
# 创建 Release
sealos-cli devbox releases create <devbox-name> --tag v0.1.0 --description "首次发布"

# 部署 Release
sealos-cli devbox releases deploy <devbox-name> v0.1.0
```

- Release 是 Devbox 当前代码的快照
- 部署 Release 后会创建一个 Deployment + Service + Ingress
- 面板人员在 Devbox 管理页面能看到版本列表

#### 5. 注入环境变量

```bash
# Release 部署后不会自动继承 Devbox 的环境变量，需手动注入
kubectl set env deployment/<release-deployment-name> \
  KEY1=value1 \
  KEY2=value2 \
  -n ns-5085gs39
```

#### 6. 转为 Instance 部署（正式上线）

当 Devbox 开发完成，需要转为应用管理可见的 Instance：

```bash
# 用 deploy-template.mjs 部署
node <SKILL_DIR>/scripts/deploy-template.mjs <模板路径> --args-json '{"KEY":"value"}'
```

> 此时的镜像应该是从 Devbox 代码构建并推送到 TCR 的正式镜像，不再是 Devbox 内的开发版本。

#### 7. 配置域名

Instance 部署后自动获得公网域名：

```bash
# 查看分配的域名
KUBECONFIG=~/.sealos/kubeconfig kubectl --insecure-skip-tls-verify -n ns-5085gs39 \
  get ingress <app-name> -o jsonpath='{.spec.rules[0].host}'
# 输出：<app-name>-<random>.sealosgzg.site
```

- 域名格式：`<app_host>.sealosgzg.site`
- 自动配 HTTPS（TLS）
- 面板人员在应用管理 → 应用详情中可见域名链接

### 关键决策点

| 决策 | 说明 |
|------|------|
| Devbox 还是直接 Instance | 开发阶段用 Devbox（可实时调试），稳定后转 Instance |
| Release 版本号 | 语义化版本（v0.1.0），每次迭代递增 |
| 何时转 Instance | 代码稳定、测试通过后，构建正式镜像推送 TCR |
| 域名 | Instance 自动分配，不可自定义（随机 host） |
| Devbox 保留还是删除 | 转 Instance 后可保留 Devbox 做后续开发，或删除节省资源 |

### 面板人员可见性

| 阶段 | 面板看到什么 |
|------|------------|
| Devbox 开发 | 桌面 Devbox 列表 + 公网预览地址 |
| Release 打版 | Devbox 管理页版本列表 |
| Instance 部署 | 应用管理列表 + 桌面图标 + 公网域名 |
| 环境变量 | 应用管理 → 高级配置 → 环境变量 |
| 日志 | 应用管理 → 日志 |

### 常见陷阱

- **Release 不继承 Devbox 环境变量**：必须手动 `kubectl set env` 注入
- **Gunicorn workers 过多**：容器内 `cpu_count()` 返回宿主机核数，必须显式设置 `GUNICORN_WORKERS`
- **Python 版本不匹配**：Devbox python 模板固定 Python 3.10，需用 uv 安装其他版本
- **Devbox 代码不自动同步**：每次更新代码需重新拷入或 git clone
- **Token 登录限制**：`sealos-cli login --token` 是 limited 模式，不能生成 kubeconfig
- **转 Instance 时镜像要换**：Devbox 里的是开发环境镜像，Instance 用的是 TCR 正式镜像

---

## 场景 C：给项目配 Sealos 数据库

### 目标
用 Sealos 托管数据库替代本地 docker-compose 数据库。

### 角色
- **Agent**：创建数据库、获取连接信息、配置环境变量
- **面板人员**：在数据库管理页面查看数据库状态

### 步骤

1. 创建数据库
   ```bash
   sealos-cli database create postgresql --name <app-dev-db> --cpu 1 --memory 1 --storage 3 --replicas 1 -o json
   ```
2. 等待就绪 + 获取连接信息
   ```bash
   sealos-cli database get <name> -o json
   sealos-cli database connection <name> -o json
   ```
3. 配置环境变量（`DATABASE_URL` / `MONGODB_URI` / `REDIS_URL`）
4. 运行迁移验证连接

详细命令参考 `sealos-database` skill。

### 关键决策点

| 决策 | 建议 |
|------|------|
| 本地开发怎么连？ | 需要 `enable-public` 开通公网访问，用完建议关闭 |
| 规格选多大？ | 开发环境 1C1G3G 够用，生产按需扩容 |
| Devbox 内怎么连？ | 用内网地址，不开公网 |

### 常见陷阱
- **密码/连接串不要打印、不要提交**
- **Devbox 内用内网地址**，不要开公网
- **连接信息有时延**：创建后需等 10-30 秒才能获取 connection

---

## 场景 D：给项目配 Sealos 对象存储

### 目标
用 Sealos S3 兼容存储替代本地 MinIO。

### 角色
- **Agent**：创建 bucket、获取凭证、配置环境变量
- **面板人员**：在对象存储管理页面查看 bucket

### 步骤

1. 创建 bucket
   ```bash
   sealos-cli s3 create-bucket <bucket-name> --policy private -o json
   ```
2. 获取凭证
   ```bash
   sealos-cli s3 secret -o json
   ```
3. 配置环境变量（`S3_ENDPOINT` / `S3_ACCESS_KEY_ID` / `S3_SECRET_ACCESS_KEY` / `S3_BUCKET`）
4. 验证上传下载

详细命令参考 `sealos-s3` skill。

### 关键决策点

| 决策 | 建议 |
|------|------|
| Bucket 权限 | 默认 `private`，除非需要公开访问 |
| 本地开发 | 用 `secret.external` endpoint |
| Devbox/集群内 | 用 `secret.internal` endpoint |

### 常见陷阱
- **凭证敏感**：不要打印、不要提交
- **endpoint 选错**：本地用 external，集群内用 internal
- **Secret 创建有时延**：获取不到凭证时等几秒重试，不要手动创建 CRD

---

## 场景 E：查看部署拓扑

### 目标
可视化当前项目的 Sealos 部署资源关系。

### 角色
- **Agent**：生成拓扑图
- **面板人员**：在本地浏览器查看

### 步骤

```bash
node <SKILL_DIR>/scripts/generate-canvas.mjs --work-dir <project-dir>
```

返回 `http://127.0.0.1:<port>/index.html` 本地打开。

### 常见陷阱
- 必须先部署过（有 `.sealos/state.json`），否则报 `not_deployed`
- 只读操作，不能部署/修改资源

---

## 场景 F：资源清理

### 目标
完整移除 Sealos 上的应用资源，不留残留。

### 角色
- **Agent**：执行清理（必须先向人类确认）
- **面板人员**：确认清理后，应用从应用管理列表消失

### 步骤

1. 确认要删除的资源范围
2. **必须向人类确认后执行**
3. 按顺序清理：
   ```
   instances.app.sealos.io → apps.app.sealos.io → statefulset/deployment → ingress → svc → pvc → pod
   ```
4. 确认所有资源已清除

### 检查命令

```bash
KUBECONFIG=~/.sealos/kubeconfig kubectl --insecure-skip-tls-verify -n ns-5085gs39 \
  get instances.app.sealos.io,app,statefulset,deployment,svc,ingress,pvc,pod | grep <app-name>
```

### 常见陷阱
- **漏删 Instance CR**：只删 App/workload 不够，`instances.app.sealos.io` 容易遗漏
- **PVC 不自动删除**：需要手动清理
- **数据库/S3 需单独删除**：不属于 k8s 资源清理范围

---

## 场景 G：故障排查

### 目标
定位和解决 Sealos 上的应用运行问题。

### 角色
- **Agent**：查日志、查事件、定位原因
- **面板人员**：在应用管理看到状态异常，通知 Agent 排查

### Pod 起不来

```bash
# 查看 Pod 状态
KUBECONFIG=~/.sealos/kubeconfig kubectl --insecure-skip-tls-verify -n ns-5085gs39 get pods
# 查看日志
KUBECONFIG=~/.sealos/kubeconfig kubectl --insecure-skip-tls-verify -n ns-5085gs39 logs <pod>
# 查看事件
KUBECONFIG=~/.sealos/kubeconfig kubectl --insecure-skip-tls-verify -n ns-5085gs39 describe pod <pod>
```

常见原因：
- 镜像拉取失败（私有仓库没配 pullSecret）
- 平台不匹配（arm64 镜像在 amd64 节点）
- 健康检查失败（端口/路径不对）
- 资源不足（CPU/内存 request 太大）
- ephemeral-storage 超限（Sealos 默认 100Mi，需要在 resources 里声明 limits）

### 数据库连不上

- 确认 `connection` 状态为 Ready
- 本地开发需要 `enable-public`
- Devbox 用 internal endpoint
- 网络策略可能限制访问

### 部署后 404

- 检查 Ingress 规则和 Service 端口
- 子路径部署检查 `APP_ROOT_PATH`
- `curl` 直接访问 Service IP 排查

### CrashLoopBackOff

- 查 `kubectl logs <pod> --previous` 看崩溃前的日志
- 常见原因：entrypoint `set -e` 导致脚本中途退出（chmod 失败、文件不存在等）
- 修复方式：在可能失败的命令后加 `|| true`

### 容器被 Evicted

- 查 `kubectl describe pod <pod>` 看 Reason
- 常见原因：ephemeral-storage 超限（Sealos 默认 100Mi）
- 修复方式：在 resources.limits 里加 `ephemeral-storage: 2Gi`
