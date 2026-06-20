# 企业级 Go 应用 + K8s + CI/CD 完整部署流程

> **适用阶段**：中级
> **前置知识**：[07 Docker 镜像构建](07-docker-image-and-build.md)、[08 Helm Chart 详解](08-helm-chart-guide.md)、[06 gRPC 微服务](06-enterprise-grpc-microservice-roadmap.md)
> **学习目标**：理解从代码到自动部署 K8s 的完整链路；能写出 GitHub Actions workflow；理解 CI 与 CD 的边界
> **预计阅读**：30 分钟

> 目标：从写代码到自动化部署到 K8s 集群。

---

## 一、整体架构

```
开发（Mac）              CI/CD（GitHub Actions）          运行（K8s 集群）
┌──────────────┐      ┌──────────────────────┐      ┌──────────────────┐
│ 写 Go 代码    │      │ 自动触发（git push）   │      │                  │
│ 写 Dockerfile │ ───→ │ 构建镜像              │ ───→ │ 拉取镜像         │
│ 写 K8s YAML  │ push │ 推到 Docker Hub       │      │ 启动 Pod         │
│ git commit   │      │ 自动 helm upgrade     │      │ 健康检查         │
└──────────────┘      └──────────────────────┘      └──────────────────┘
```

---

## 二、CI 与 CD 的区别

```
CI（Continuous Integration，持续集成）
  → 代码集成到主分支前的自动化检查
  → 触发：git push / PR
  → 动作：lint、单元测试、构建镜像、推镜像仓库
  → 目标：保证代码随时可部署

CD（Continuous Delivery / Deployment，持续交付/部署）
  → 把通过 CI 的代码自动部署到环境
  → 触发：CI 完成 / 手动 / 标签
  → 动作：helm upgrade / kubectl apply
  → 目标：环境始终运行最新可用版本
```

| 区别 | Continuous Delivery | Continuous Deployment |
|------|---------------------|----------------------|
| 部署触发 | 手动点按钮 | 自动（CI 过了就部署） |
| 风险 | 低 | 高（需要完善的测试） |
| 适用 | 大多数企业 | 高度成熟的团队（Netflix 等） |

---

## 三、流程步骤

### 步骤 1：编写 Go Web 应用
- 一个简单的 HTTP 服务
- 返回 JSON 响应
- 支持健康检查接口

### 步骤 2：编写 Dockerfile
- 多阶段构建（builder + runtime）
- 编译 Go 二进制 → 打包到最小镜像
- 本地 docker build + docker run 测试

### 步骤 3：推送到 GitHub + 配置 CI/CD
- 推送代码到 GitHub 仓库
- 配置 GitHub Actions workflow
- 自动构建 → 推到 Docker Hub

### 步骤 4：编写 K8s YAML 并部署
- deployment.yaml（Deployment + 健康检查 + 资源限制）
- service.yaml（Service 暴露）
- 手动 kubectl apply 验证

### 步骤 5：自动部署到 K8s
- GitHub Actions 最后一步自动部署
- push 代码 → 自动构建 → 自动部署

---

## 四、完整的 GitHub Actions workflow

`.github/workflows/ci.yaml`：

```yaml
name: Build and Deploy

on:
  push:
    branches: [ main ]        # push 到 main 触发
    tags: [ 'v*' ]            # 推 tag 也触发
  pull_request:
    branches: [ main ]

env:
  IMAGE_NAME: ethandeng139/grpc-user-service

jobs:
  # ---- CI 阶段：构建并测试 ----
  build:
    runs-on: ubuntu-latest
    outputs:
      image-tag: ${{ steps.meta.outputs.version }}
    steps:
      # 1. 拉代码
      - uses: actions/checkout@v4

      # 2. 设置 Go 环境
      - uses: actions/setup-go@v5
        with:
          go-version: '1.26'

      # 3. 单元测试
      - name: Run tests
        run: go test -v ./...

      # 4. 设置 Docker Buildx（支持多阶段构建、缓存）
      - uses: docker/setup-buildx-action@v3

      # 5. 登录 Docker Hub
      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      # 6. 生成镜像标签（git sha 或 tag）
      - id: meta
        run: |
          if [[ "${{ github.ref_type }}" == "tag" ]]; then
            echo "version=${{ github.ref_name }}" >> $GITHUB_OUTPUT
          else
            echo "version=$(echo ${{ github.sha }} | cut -c1-7)" >> $GITHUB_OUTPUT
          fi

      # 7. 构建并推送镜像（带缓存）
      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ${{ env.IMAGE_NAME }}:${{ steps.meta.outputs.version }}
            ${{ env.IMAGE_NAME }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # ---- CD 阶段：部署到 K8s ----
  deploy:
    needs: build              # 等 CI 完成再部署
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' || startsWith(github.ref, 'refs/tags/')
    environment: production    # 可加审批门禁
    steps:
      - uses: actions/checkout@v4

      # 1. 配置 kubeconfig（从 Secret 注入）
      - name: Configure kubectl
        run: |
          mkdir -p $HOME/.kube
          echo "${{ secrets.KUBECONFIG }}" | base64 -d > $HOME/.kube/config

      # 2. 安装 Helm
      - uses: azure/setup-helm@v3

      # 3. 部署（镜像 tag 用上一步构建的版本）
      - name: Helm upgrade
        run: |
          helm upgrade --install grpc-user-service ./grpc-user-service \
            --set image.tag=${{ needs.build.outputs.image-tag }} \
            --wait --timeout 5m

      # 4. 验证部署
      - name: Verify
        run: |
          kubectl rollout status deployment/grpc-user-service
          kubectl get pods -l app.kubernetes.io/name=grpc-user-service
```

---

## 五、需要配置的 GitHub Secrets

仓库 → Settings → Secrets and variables → Actions：

| Secret 名 | 值 | 用途 |
|-----------|----|----|
| `DOCKER_USERNAME` | Docker Hub 用户名 | 推镜像认证 |
| `DOCKER_PASSWORD` | Docker Hub Access Token | 推镜像认证（不用密码） |
| `KUBECONFIG` | `base64 ~/.kube/config` 的输出 | 部署到 K8s 的认证 |

获取 kubeconfig：

```bash
# 在 master 节点上
cat /etc/kubernetes/admin.conf | base64

# 或在 Mac 上（如果你已经配好了）
cat ~/.kube/config | base64
```

⚠️ **安全警告：** 这份 kubeconfig 是 cluster-admin 权限。生产环境应该为 CI 单独建一个 ServiceAccount，只授予 deploy namespace 的权限。

---

## 六、需要的账号

| 工具 | 用途 | 账号 |
|------|------|------|
| Docker Desktop | 构建镜像 | 已安装 |
| Docker Hub | 存放镜像 | 已有 |
| GitHub | 代码管理 + CI/CD | 已有 |

---

## 七、项目目录结构

```
my-go-app/
├── main.go                 # Go 源码
├── go.mod                  # Go 模块文件
├── Dockerfile              # 镜像构建文件
├── k8s/                    # K8s 配置（或用 Helm Chart）
│   ├── deployment.yaml
│   └── service.yaml
├── grpc-user-service/      # Helm Chart（推荐）
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
└── .github/
    └── workflows/
        └── ci.yaml         # GitHub Actions 配置
```

---

## 八、生产 vs 学习环境

| 维度 | 学习环境 | 生产环境 |
|------|--------|---------|
| **镜像仓库** | Docker Hub 公开 | Harbor / ACR（私有，带扫描） |
| **触发** | push 到 main | push + 标签 + 手动审批 |
| **环境** | 单一环境 | dev / staging / prod 多环境 |
| **部署策略** | helm upgrade --install（滚动） | 蓝绿 / 灰度（Istio） |
| **回滚** | helm rollback 手动 | 自动监控错误率 → 自动回滚 |
| **密钥管理** | GitHub Secrets | Vault / Sealed Secrets / External Secrets |
| **审计** | 无 | 每次部署记录 who/what/when |

---

## 九、CI/CD 进阶实践

### 9.1 多环境部署

```yaml
deploy-dev:
  needs: build
  if: github.ref == 'refs/heads/main'
  environment: dev
  # ...部署到 dev 集群

deploy-prod:
  needs: deploy-dev
  if: startsWith(github.ref, 'refs/tags/v')
  environment: production    # 加 manual approval
  # ...部署到 prod 集群
```

### 9.2 GitOps 模式（ArgoCD）

```
传统 push 模式：CI → 直接 kubectl apply 到集群
GitOps pull 模式：CI → 推 YAML 到 Git → ArgoCD 监听 Git → 集群拉取

GitOps 优势：
  - 集群状态完全由 Git 决定，可审计
  - 灾难恢复：重新 clone Git 即可重建集群
  - 多集群同步简单
```

### 9.3 镜像安全扫描

```yaml
- uses: aquasecurity/trivy-action@master
  with:
    image-ref: ${{ env.IMAGE_NAME }}:${{ steps.meta.outputs.version }}
    format: 'table'
    exit-code: '1'        # 有严重漏洞就失败
    ignore-unfixed: true
```

---

## 十、常见面试题

**Q1：CI 和 CD 的边界在哪？**

- CI 输出：经过验证的、可部署的镜像（artifact）
- CD 输入：CI 产出的镜像 → 部署到某个环境
- 不要在 CD 阶段重新构建镜像，镜像必须是不可变的、有版本的

**Q2：为什么不在 CI 里直接 kubectl apply，而是用 helm？**

- helm 提供版本管理（REVISION）和回滚（rollback）
- helm 把多个 YAML 模板化，不同环境用不同 values
- helm 把"部署"变成原子操作，不会半完成

**Q3：GitOps 比传统 CI/CD 好在哪？**

- 集群状态可审计：所有变更都在 Git history 里
- 灾备简单：重建集群只需让 ArgoCD 重新 sync
- 多集群天然支持：一个 Git 仓库管理 N 个集群
- 但延迟更高（push 到 Git → ArgoCD sync），不适合快速迭代场景

---

## 十一、Troubleshooting

### 现象 1：CI 构建失败 `image not found`

```bash
# 1. 检查 Dockerfile 路径
# GitHub Actions 默认 context 是仓库根目录
# context: . 指向根目录，确认 Dockerfile 在那里

# 2. 检查镜像名拼写
# 3. 本地先 docker build 测试
docker build -t test .
```

### 现象 2：Docker Hub 登录失败 `unauthorized`

```bash
# 1. 不要用密码！用 Access Token
# Docker Hub → Account Settings → Security → New Access Token
# 2. 检查 Secret 是否配对了名字
# 3. 注意：Docker Hub 免费账号不能从 Actions 多次并发推
```

### 现象 3：deploy 阶段 `error: You must be logged in to the server`

```bash
# kubeconfig 没配好或过期
# 1. 确认 base64 编码（不是直接 cat 内容）
cat ~/.kube/config | base64

# 2. 在 workflow 里 echo 出来调试（注意先脱敏）
echo "${{ secrets.KUBECONFIG }}" | base64 -d | head -5
```

### 现象 4：helm upgrade 超时

```bash
# Pod 起不来，--wait 等不到 Ready
# 1. SSH 到集群手动 helm upgrade 看具体错误
# 2. 看 Pod Events
kubectl describe pod <pod-name>
# 3. 常见：镜像 tag 错、资源不够、健康检查失败
```

---

## 导航

⬅️ 上一篇：[04 网络与服务暴露](04-k8s-networking-and-service-types.md)
➡️ 下一篇：[06 企业级 Go gRPC 微服务学习路线](06-enterprise-grpc-microservice-roadmap.md)

📚 相关文档：
- [07 Docker 镜像构建](07-docker-image-and-build.md) — Dockerfile 与多阶段构建
- [08 Helm Chart 详解](08-helm-chart-guide.md) — helm 模板与版本管理
- [09 Helm 部署交互](09-helm-deploy-and-interaction.md) — helm upgrade --install 流程
- [14 Istio 流量管理](14-istio-traffic-management.md) — 生产灰度发布
