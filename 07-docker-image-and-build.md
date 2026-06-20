# Docker 镜像构建与缓存机制

> **适用阶段**：中级
> **前置知识**：基本 Docker 操作（pull/run/ps）、Go 语言基础
> **学习目标**：理解为什么用多阶段构建；掌握 Dockerfile 缓存优化技巧；理解镜像层（layer）模型；能写出小而安全的镜像
> **预计阅读**：20 分钟

> 理解 Dockerfile、多阶段构建、缓存层、镜像仓库。

---

## 一、Dockerfile 多阶段构建

### 为什么需要多阶段

```
单阶段构建：
  Go 编译器 + 源码 + 依赖 + 二进制 = 300MB+ 镜像
  → 包含编译器和源码，安全风险大

多阶段构建：
  阶段 1（builder）：编译环境，产出二进制
  阶段 2（runtime）：最小系统 + 二进制 = 15MB 镜像
  → 只有运行必需的东西，更小更安全
```

### Dockerfile 模板

```dockerfile
# ---- 阶段 1：编译 ----
FROM golang:1.26-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /grpc-server ./server

# ---- 阶段 2：运行 ----
FROM alpine:3.19
RUN apk --no-cache add ca-certificates
WORKDIR /app
COPY --from=builder /grpc-server .
EXPOSE 50051
CMD ["./grpc-server"]
```

### 关键指令

| 指令 | 作用 | 注意事项 |
|------|------|---------|
| `FROM ... AS builder` | 基础镜像，给阶段命名 | Alpine 最小（5MB） |
| `WORKDIR /app` | 设置工作目录 | 自动创建 |
| `COPY go.mod go.sum ./` | 先复制依赖声明 | 跟源码分开，利用缓存 |
| `RUN go mod download` | 下载依赖 | go.mod 不变就缓存 |
| `COPY . .` | 复制源码 | 放在依赖下载后面 |
| `RUN go build` | 编译二进制 | CGO_ENABLED=0 静态编译 |
| `FROM alpine:3.19` | 阶段 2 全新的基础镜像 | 跟阶段 1 无关 |
| `COPY --from=builder` | 从阶段 1 取文件 | 跨阶段复制 |
| `EXPOSE 50051` | 声明端口 | 只是文档，不实际发布 |
| `CMD ["./grpc-server"]` | 容器启动命令 | 只有一个会被执行 |

### CGO_ENABLED=0 GOOS=linux 的含义

```
CGO_ENABLED=0  → 禁用 C 互操作，生成纯静态二进制（不依赖 glibc/musl）
GOOS=linux     → 目标系统 Linux（Mac 是 darwin，容器里是 Linux）
```

### .dockerignore

```
client/    ← 客户端代码不需要打包
*.md       ← 文档不需要
```

类似 .gitignore，排除不需要进入构建上下文的文件。

---

## 二、Docker 缓存层机制

### 层是什么

Docker 镜像由多个**只读层**叠加组成，每执行一行 Dockerfile 指令就生成一层：

```
镜像 = 层 1 + 层 2 + 层 3 + ... + 可写层（容器运行时）
```

每一层只记录**跟上一层的差异**：

```
层 1（FROM golang:1.26-alpine）：完整 Go 环境（~300MB）
层 2（COPY go.mod）：+ go.mod, go.sum
层 3（RUN go mod download）：+ 所有依赖包
层 4（COPY . .）：+ 源码文件
层 5（RUN go build）：+ 编译出的二进制
层 6（FROM alpine:3.19）：全新 Alpine（~5MB）
层 7（COPY --from=builder）：+ grpc-server 二进制
```

### 缓存命中规则

```
每行的缓存取决于：
  1. 基础层是否变了
  2. 输入文件是否变了

只要某一行缓存失效 → 后面所有行都重新执行
```

```
场景：只改了 server/main.go

FROM golang        → 缓存命中 ✅
COPY go.mod        → 缓存命中 ✅（go.mod 没变）
RUN go mod download → 缓存命中 ✅（依赖没变）
COPY . .            → 重新执行 ❌（源码变了）
RUN go build        → 重新执行 ❌

→ 省掉了依赖下载的时间
```

### 为什么 COPY go.mod 和 COPY . 分开写

```
写在一起（错误）：
  COPY . .
  RUN go mod download
  → 任何文件变了 → 重新下载所有依赖

分开写（正确）：
  COPY go.mod go.sum ./
  RUN go mod download
  COPY . .
  → 只有 go.mod 变了才重新下载依赖
  → 只改源码时，依赖下载直接用缓存
```

---

## 三、缓存存储位置

```
Mac 硬盘
└── ~/Library/Containers/com.docker.docker/
    └── Docker 虚拟机
        └── /var/lib/docker/overlay2/
            ├── a1b2c3.../   ← 镜像层 1
            ├── d4e5f6.../   ← 镜像层 2
            └── ...
```

由 Docker 引擎管理，不需要也不应该手动操作。

---

## 四、缓存清理

| 命令 | 作用 |
|------|------|
| `docker image prune` | 删除无标签引用的悬空镜像 |
| `docker image prune -a` | 删除所有未使用的镜像 |
| `docker builder prune` | 只清除构建缓存 |
| `docker system prune -a` | 清理所有未使用资源 |

一般不需要主动清理，磁盘不够时再用。

---

## 五、阶段 1 容器的生命周期

```
docker build 执行时：
  → 创建临时容器执行命令
  → 每一步生成一个只读层（快照）
  → COPY --from=builder 从层快照取文件，不是从运行中的容器取
  → 构建结束后所有临时容器销毁
  → 只保留最终镜像

阶段 1 的"容器"从未真正运行过
  → 只是 Docker 用来执行命令和生成层的临时环境
  → 构建完后自动消失，docker ps 看不到
```

---

## 六、镜像仓库

| 仓库 | 类型 | 说明 |
|------|------|------|
| Docker Hub | 公共免费 | 学习用，全世界可拉 |
| Harbor | 企业私有（自建） | VMware 开源，权限管理、镜像扫描、审计日志 |
| 阿里云 ACR | 云服务私有 | 国内常用 |
| GitHub Container Registry | 免费 | ghcr.io，和 GitHub 集成 |
| AWS ECR | 云服务私有 | 亚马逊 |

### Harbor 企业特性

```
Harbor = 企业自建私有 Docker Hub

功能：
  ├── RBAC 权限控制（谁能推/拉哪些镜像）
  ├── 镜像漏洞扫描（Clair/Trivy）
  ├── 镜像签名（防篡改）
  ├── 镜像复制（多机房同步）
  └── 审计日志（谁推了什么，什么时候推的）

企业架构：
  CI/CD → 推到 Harbor → K8s 从 Harbor 拉镜像
```

---

## 七、生产 vs 学习环境

| 维度 | 学习环境 | 生产环境 |
|------|--------|---------|
| **基础镜像** | golang + alpine | distroless / scratch（更小、更安全） |
| **运行用户** | root（默认） | 非 root（runAsUser 1000） |
| **镜像仓库** | Docker Hub 公开 | Harbor 私有 + 漏洞扫描 |
| **tag 策略** | v1.0.0 / latest | git sha + semver，禁用 latest |
| **签名** | 不签 | Cosign 签名验证 |
| **体积** | 50-300MB | 5-30MB（distroless） |
| **构建缓存** | 本地 | GitHub Actions cache / BuildKit remote |

### distroless 镜像（推荐生产）

```dockerfile
# 阶段 2 用 distroless 替代 alpine
FROM gcr.io/distroless/static-debian12:nonroot

COPY --from=builder /grpc-server /grpc-server
USER nonroot:nonroot
ENTRYPOINT ["/grpc-server"]
```

**优势：**
- 没有 shell、没有包管理器 → 攻击者拿到 shell 也没工具
- 体积比 alpine 还小
- 默认非 root

---

## 八、常见面试题

**Q1：COPY 和 ADD 的区别？**

- COPY：只复制本地文件到镜像
- ADD：能复制 + 自动解压 tar + 能从 URL 下载
- 最佳实践：**用 COPY**。ADD 的隐式行为容易出 bug

**Q2：CMD 和 ENTRYPOINT 的区别？**

- `CMD ["./app"]`：默认命令，可被 `docker run image cmd` 覆盖
- `ENTRYPOINT ["./app"]`：固定入口，docker run 后的参数作为 args 传入
- 最佳实践：**ENTRYPOINT + CMD 配合**，CMD 提供默认参数

**Q3：为什么 COPY go.mod 要和 COPY . . 分开写？**

缓存优化。详见 4.2 节：
- 分开：依赖（go.mod）不变 → `go mod download` 缓存命中 → 跳过下载
- 合并：任何文件变 → 整个上下文 hash 变 → 重新下载所有依赖

**Q4：scratch、alpine、distroless 怎么选？**

| 镜像 | 体积 | 安全 | 适用 |
|------|------|------|------|
| scratch | 0 MB | 极高（无任何东西） | 静态编译二进制（Go、Rust） |
| alpine | 5 MB | 高 | 需要 shell / 简单调试 |
| distroless | 2-20 MB | 极高 | 生产环境推荐 |
| debian/ubuntu | 80+ MB | 中 | 需要完整 glibc / 复杂依赖 |

**Q5：为什么 docker image ls 看到的镜像 size 比 docker history 加起来小？**

Docker 使用**层共享**。多个镜像共享同一个基础层（如 alpine:3.19），物理磁盘上只存一份。

---

## 九、Troubleshooting

### 现象 1：build 时 `go mod download` 卡住

```bash
# 国内网络问题，加 GOPROXY
ENV GOPROXY=https://goproxy.cn,direct

# 或在 build 命令传
docker build --build-arg GOPROXY=https://goproxy.cn .
```

### 现象 2：容器启动报 `not found` 或 `no such file`

```bash
# 1. 通常是 CGO 问题。Mac build 的二进制不能直接跑在 Linux 容器
#    Dockerfile 必须在 builder 阶段 cross-compile
RUN CGO_ENABLED=0 GOOS=linux go build ...

# 2. distroless 没有 shell，直接 ENTRYPOINT 二进制
#    错误：ENTRYPOINT ["sh", "-c", "./app"]
#    正确：ENTRYPOINT ["./app"]
```

### 现象 3：镜像推送到 Docker Hub 慢

```bash
# 1. 用 buildx 多阶段并行构建
# 2. 用 GitHub Actions 缓存
# 3. 国内考虑用阿里云 ACR / 腾讯云 TCR
```

### 现象 4：磁盘被 docker 占满

```bash
# 清理无标签悬空镜像
docker image prune

# 清理所有未使用
docker system prune -a

# Mac 看 Docker Desktop 占用
# Settings → Resources → Disk image size
```

---

## 导航

⬅️ 上一篇：[06 企业级 Go gRPC 微服务学习路线](06-enterprise-grpc-microservice-roadmap.md)
➡️ 下一篇：[08 Helm Chart 详解](08-helm-chart-guide.md)

📚 相关文档：
- [05 企业级 CI/CD](05-enterprise-cicd-workflow.md) — 镜像构建在 CI 里跑
- [08 Helm Chart 详解](08-helm-chart-guide.md) — 镜像 tag 怎么传给 K8s
- [06 gRPC 微服务](06-enterprise-grpc-microservice-roadmap.md) — Go 服务的 Dockerfile

