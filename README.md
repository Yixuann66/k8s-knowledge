# Kubernetes 实战知识库

> 从零搭建 K8s 集群，逐步深入到 gRPC 微服务、Helm、Istio 服务网格、CI/CD 与可观测性的完整学习笔记。
> 不是空中楼阁的概念堆砌，是真实集群（3 节点 UTM 虚拟机 + kubeadm）上一步步验证过的实战记录。

---

## 这是什么

一套**自上而下、由浅入深、可复现**的 Kubernetes 学习笔记。共 17 篇（README + 16 篇正文），覆盖从集群架构到服务网格灰度发布的完整链路，每篇都包含：

- 设计动机（为什么有这个东西，解决什么问题）
- 类比解释（用现实生活类比抽象概念）
- 实战命令（可直接在你的集群上跑）
- 生产 vs 学习环境对比
- 常见报错与排查
- 面试题（巩固关键点）

---

## 学习路径图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        第一阶段：基础概念（2 周）                          │
│                                                                         │
│   02 集群资源全景  →  03 Dashboard  →  04 网络与服务  →  12 核心概念深入   │
│   (看懂 kubectl      (图形化操作)   (Service/Ingress)  (Service/CRD/     │
│    get all 输出)                                       ConfigMap/HPA)   │
└──────────────────────────────────┬──────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     第二阶段：应用交付（2-3 周）                          │
│                                                                         │
│   07 Docker 镜像  →  08 Helm Chart  →  09 Helm 部署  →  06 gRPC 微服务   │
│   (多阶段构建/缓存)  (Chart 结构)     (交互流程)      (proto/server)     │
│                                                                         │
│                            ↓                                            │
│                     05 CI/CD 自动化                                     │
│                     (GitHub Actions)                                    │
└──────────────────────────────────┬──────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    第三阶段：服务网格（2-3 周）                            │
│                                                                         │
│   11 CRD 扩展机制  →  10 Istio 入门  →  14 流量管理  →  13 可观测性      │
│   (CRD 原理)        (sidecar 注入)   (灰度/熔断)    (Kiali/Jaeger)      │
└──────────────────────────────────┬──────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    第四阶段：综合实战（1-2 周）                            │
│                                                                         │
│              15 多服务架构  ←→  16 集群组件全景图                          │
│              (user + order gRPC)   (整套架构串联)                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 文档索引

### 入口篇

| 编号 | 标题 | 难度 | 适用阶段 | 链接 |
|------|------|------|---------|------|
| - | README（总入口） | - | 全部 | [README.md](README.md) |
| 01 | 学习路线图 | - | 开始前必读 | [01-learning-path.md](01-learning-path.md) |

### 第一阶段：基础概念

| 编号 | 标题 | 难度 | 核心知识点 | 链接 |
|------|------|------|----------|------|
| 02 | 集群资源全景解读 | ★★ | Pod/Service/Deployment 命名空间、kube-system 组件 | [02-k8s-resources-and-cluster-overview.md](02-k8s-resources-and-cluster-overview.md) |
| 03 | Dashboard 使用指南 | ★ | 图形界面操作、对应 kubectl 命令 | [03-kubernetes-dashboard-guide.md](03-kubernetes-dashboard-guide.md) |
| 04 | 网络与服务暴露 | ★★ | 三层网络、ClusterIP/NodePort/LoadBalancer/Ingress | [04-k8s-networking-and-service-types.md](04-k8s-networking-and-service-types.md) |
| 12 | 核心概念深入 | ★★★ | Service 详解、CRD、ConfigMap/Secret、HPA | [12-k8s-core-concepts-in-depth.md](12-k8s-core-concepts-in-depth.md) |

### 第二阶段：应用交付

| 编号 | 标题 | 难度 | 核心知识点 | 链接 |
|------|------|------|----------|------|
| 07 | Docker 镜像构建 | ★★ | 多阶段构建、缓存层、镜像仓库 | [07-docker-image-and-build.md](07-docker-image-and-build.md) |
| 08 | Helm Chart 详解 | ★★★ | Chart 结构、values.yaml、模板语法、版本管理 | [08-helm-chart-guide.md](08-helm-chart-guide.md) |
| 09 | Helm 部署交互 | ★★ | upgrade --install、kubeconfig、port-forward | [09-helm-deploy-and-interaction.md](09-helm-deploy-and-interaction.md) |
| 06 | gRPC 微服务实战 | ★★★ | proto 定义、server/client、项目结构 | [06-enterprise-grpc-microservice-roadmap.md](06-enterprise-grpc-microservice-roadmap.md) |
| 05 | CI/CD 自动化 | ★★★ | GitHub Actions workflow、自动构建部署 | [05-enterprise-cicd-workflow.md](05-enterprise-cicd-workflow.md) |

### 第三阶段：服务网格

| 编号 | 标题 | 难度 | 核心知识点 | 链接 |
|------|------|------|----------|------|
| 11 | CRD 与网格架构 | ★★★ | CRD 扩展机制、Istio 架构、控制面/数据面 | [11-crd-and-service-mesh-architecture.md](11-crd-and-service-mesh-architecture.md) |
| 10 | Istio 服务网格入门 | ★★★ | 安装、sidecar 注入、Gateway/VirtualService | [10-istio-service-mesh.md](10-istio-service-mesh.md) |
| 14 | Istio 流量管理 | ★★★★ | 灰度发布、DestinationRule、熔断、回滚 | [14-istio-traffic-management.md](14-istio-traffic-management.md) |
| 13 | Kiali 可观测性 | ★★★ | Kiali 拓扑图、Prometheus、Jaeger 调用链 | [13-kiali-and-observability.md](13-kiali-and-observability.md) |

### 第四阶段：综合实战

| 编号 | 标题 | 难度 | 核心知识点 | 链接 |
|------|------|------|----------|------|
| 15 | 多服务架构实战 | ★★★★ | gRPC 服务间调用、服务发现、优雅降级 | [15-multi-service-architecture.md](15-multi-service-architecture.md) |
| 16 | 集群组件全景图 | ★★★ | 三大层次（K8s/Istio/可观测）、资源占用 | [16-cluster-components-overview.md](16-cluster-components-overview.md) |
| 17 | gRPC 深入：特性与 Stream | ★★★ | gRPC 四种调用模式、Stream 流式通信、Istio vs Mesher | [17-grpc-deep-dive.md](17-grpc-deep-dive.md) |

---

## 按问题快速定位

| 你想了解... | 看这篇 |
|------------|-------|
| kubectl 命令对应的图形界面操作 | [03 Dashboard](03-kubernetes-dashboard-guide.md) |
| Pod / Deployment / Service 是什么关系 | [02 集群资源全景](02-k8s-resources-and-cluster-overview.md) |
| ClusterIP / NodePort / LoadBalancer 怎么选 | [04 网络与服务](04-k8s-networking-and-service-types.md) |
| ConfigMap 和 Secret 有什么区别 | [12 核心概念深入](12-k8s-core-concepts-in-depth.md) |
| 怎么自动扩缩容（HPA） | [12 核心概念深入](12-k8s-core-concepts-in-depth.md) |
| Dockerfile 怎么写才快又小 | [07 Docker 镜像构建](07-docker-image-and-build.md) |
| Helm Chart 模板语法看不懂 | [08 Helm Chart 详解](08-helm-chart-guide.md) |
| helm upgrade 和 install 的区别 | [09 Helm 部署交互](09-helm-deploy-and-interaction.md) |
| 怎么从零写一个 gRPC 服务 | [06 gRPC 微服务实战](06-enterprise-grpc-microservice-roadmap.md) |
| 怎么用 GitHub Actions 自动部署 K8s | [05 CI/CD 自动化](05-enterprise-cicd-workflow.md) |
| CRD 是什么，为什么 Istio 要用它 | [11 CRD 与网格架构](11-crd-and-service-mesh-architecture.md) |
| sidecar 是怎么注入到 Pod 的 | [10 Istio 入门](10-istio-service-mesh.md) |
| 怎么做灰度发布（金丝雀） | [14 Istio 流量管理](14-istio-traffic-management.md) |
| Kiali 拓扑图怎么看 | [13 Kiali 可观测性](13-kiali-and-observability.md) |
| user-service 怎么调 order-service | [15 多服务架构实战](15-multi-service-architecture.md) |
| 整个集群到底跑了哪些东西 | [16 集群组件全景图](16-cluster-components-overview.md) |
| gRPC 比 REST 快在哪 / Stream 是什么 | [17 gRPC 深入](17-grpc-deep-dive.md) |
| Istio 和企业用的 Mesher 有什么关系 | [17 gRPC 深入](17-grpc-deep-dive.md) |

---

## 按学习阶段快速定位

| 阶段 | 你应该已经掌握 | 推荐阅读顺序 |
|------|--------------|-----------|
| 完全新手 | 无 | 01 → 02 → 03 → 04 |
| 入门 | 知道 Pod/Service 是什么 | 12 → 07 → 08 → 09 |
| 进阶 | 能用 Helm 部署应用 | 06 → 05 → 11 → 10 |
| 高级 | 理解 sidecar 注入 | 14 → 13 → 15 → 16 |

---

## 集群环境信息

### 节点配置

| 节点 | 角色 | IP | 系统 |
|------|------|----|----|
| k8s-master | 控制面 | 192.168.64.7 | Ubuntu 22.04 (UTM 虚拟机) |
| k8s-worker1 | 工作节点 1 | 192.168.64.8 | Ubuntu 22.04 (UTM 虚拟机) |
| k8s-worker2 | 工作节点 2 | 192.168.64.10 | Ubuntu 22.04 (UTM 虚拟机) |

### 软件栈

| 组件 | 版本 | 说明 |
|------|------|------|
| Kubernetes | kubeadm 安装稳定版 | 控制面 + 数据面 |
| 容器运行时 | containerd | 替代 Docker |
| CNI | Calico | Pod 网络、网络策略 |
| Ingress | Istio Gateway | 替代传统 Ingress Controller |
| 服务网格 | Istio 1.30.1 (demo profile) | 含 ingress/egress gateway |
| 包管理 | Helm 3 | Chart 部署 |
| 可观测 | Prometheus + Kiali + Jaeger | 通过 istioctl addons 安装 |

### Mac 工作机

| 工具 | 用途 |
|------|------|
| kubectl | K8s 命令行 |
| helm | Chart 管理 |
| istioctl | Istio 管理 |
| docker / colima | 镜像构建 |
| go 1.26 | 微服务开发 |
| protoc + 插件 | gRPC 代码生成 |
| UTM | 虚拟机管理 |

---

## 阅读建议

1. **第一遍粗读**：从 README → 01 → 02，建立全局观，不深究细节
2. **第二遍精读**：按阶段顺序读，每篇都跑一遍命令验证
3. **第三遍主题读**：按问题查（如"我要做灰度发布" → 直接看 14）
4. **善用交叉引用**：每篇末尾的"相关文档"是横向打通的好工具

---

## 关于本知识库

- 所有内容均在实际集群上验证过，命令可复现
- IP `192.168.64.7/8/10` 是真实集群节点，可放心使用
- 代码示例取自实际项目 `my-grpc-app`
- 生产环境对比部分参考企业级实践（Harbor/Mesher/RBAC 等）

---

📚 继续阅读：[01 学习路线图](01-learning-path.md)
