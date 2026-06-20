# 集群组件全景图：谁在干什么、谁和谁有关系

> **适用阶段**：中级（学完前面所有章节后回顾）
> **前置知识**：[02 集群资源全景](02-k8s-resources-and-cluster-overview.md)、[10 Istio 服务网格](10-istio-service-mesh.md)、[13 Kiali 可观测性](13-kiali-and-observability.md)
> **学习目标**：从架构视角串联前面所有章节；理解三大层次（K8s 基础设施/业务服务/Istio 网格/可观测）的边界；评估各组件资源占用
> **预计阅读**：30 分钟

> 通俗理解你集群里所有组件的作用和关系。

---

## 一、全景架构图

```
                    外部用户（你的 Mac）
                          │
                    ┌─────┴─────┐
                    │  浏览器/  │
                    │  gRPC 客户端│
                    └─────┬─────┘
                          │
                    Worker 节点 IP:32256
                          │
        ┌─────────────────┼─────────────────┐
        │          Istio 网格层              │
        │  ┌─────────────────────────────┐  │
        │  │  istio-ingressgateway       │  │  ← 入口网关
        │  │  (Envoy 代理)                │  │
        │  └──────────┬──────────────────┘  │
        │             │ Gateway 规则         │
        │             │ VirtualService 规则  │
        │             ▼                      │
        │  ┌─────────────────────────────┐  │
        │  │  grpc-user-service (v1+v2) │  │  ← 用户服务
        │  │  [业务容器 + Envoy sidecar] │  │
        │  └──────────┬──────────────────┘  │
        │             │ 服务间 gRPC 调用     │
        │             ▼                      │
        │  ┌─────────────────────────────┐  │
        │  │  grpc-order-service         │  │  ← 订单服务
        │  │  [业务容器 + Envoy sidecar] │  │
        │  └─────────────────────────────┘  │
        └───────────────────────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        │          K8s 基础设施层            │
        │                                   │
        │  kube-apiserver  ← 所有操作的入口  │
        │  etcd           ← 数据存储        │
        │  kube-scheduler  ← 决定 Pod 放哪  │
        │  kube-controller-manager ← 管理 Pod│
        │  kubelet        ← 每个节点的管家   │
        │  kube-proxy     ← 流量转发        │
        │  CoreDNS        ← 名字解析        │
        │  Calico         ← Pod 网络        │
        └───────────────────────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        │          监控可观测层              │
        │                                   │
        │  Prometheus  ← 采集指标           │
        │  Kiali       ← 可视化面板         │
        │  Jaeger      ← 调用链追踪         │
        │  Dashboard   ← K8s 管理界面       │
        │  Metrics Server ← 资源指标        │
        └───────────────────────────────────┘
```

---

## 二、三大层次详解

### 第一层：K8s 基础设施（地基）

这些是 K8s 自己的组件，装好集群就有的。

#### 控制面（Master 节点上）

| 组件 | 通俗解释 | 类比 |
|------|---------|------|
| **kube-apiserver** | 所有操作的入口，所有命令都经过它 | 公司前台 |
| **etcd** | 存储所有数据（Pod、Service 配置等） | 公司档案室 |
| **kube-scheduler** | 决定新 Pod 放到哪个节点 | 调度员分配工位 |
| **kube-controller-manager** | 监控集群状态，保持期望状态 | 监工，确保人数对 |

#### 数据面（所有节点上）

| 组件 | 通俗解释 | 类比 |
|------|---------|------|
| **kubelet** | 每个节点的管家，负责启停 Pod | 每层的楼层管理员 |
| **kube-proxy** | 管理网络规则，转发流量 | 每层的快递分发员 |
| **containerd** | 实际运行容器的引擎 | 厨房里真正做饭的厨师 |

#### 网络和 DNS

| 组件 | 作用 | 资源占用 |
|------|------|---------|
| **Calico** (calico-node) | 给每个 Pod 分配 IP，让 Pod 之间能通信 | ~124Mi 内存/节点 |
| **CoreDNS** | 把 `grpc-user-service` 解析成 IP | ~20Mi 内存 |
| **calico-kube-controllers** | Calico 的控制中心 | ~23Mi 内存 |

**为什么 calico-node 和 kube-proxy 用 DaemonSet？**

```
calico-node: 每个节点都要管自己节点上 Pod 的网络
kube-proxy: 每个节点都要做流量转发
→ 必须在每个节点上各跑一个，所以用 DaemonSet
→ 3 个节点 = 3 个 calico-node Pod + 3 个 kube-proxy Pod
```

### 第二层：业务服务（你的应用）

| 服务 | 端口 | 作用 | 副本数 |
|------|------|------|--------|
| **grpc-user-service (v1)** | 50051 | 用户查询，聚合订单数据 | 2 |
| **grpc-user-service (v2)** | 50051 | 灰度版本（Alice-v2） | 1 |
| **grpc-order-service** | 50052 | 订单查询 | 1 |

**它们的关系：**

```
外部请求 → user-service → order-service

user-service 的 GetUser 方法做两件事：
  1. 查本地用户数据（Alice 的信息）
  2. 调 order-service 查这个用户的订单（MacBook、iPhone）
  3. 把用户信息 + 订单信息拼在一起返回
```

**每个 Pod 有 2 个容器：**
```
Pod
├── 容器1: 业务程序（gRPC 服务，Go 写的）
└── 容器2: istio-proxy（Envoy 代理，Istio 自动注入的）

所以 Dashboard 里 READY 显示 2/2
```

### 第三层：Istio 服务网格（交通管理）

| 组件 | 作用 |
|------|------|
| **istiod** | 控制面，管理所有 Envoy 代理，下发路由规则 |
| **istio-ingressgateway** | 入口网关，接收外部流量 |
| **istio-egressgateway** | 出口网关（demo 装的，学习用） |
| **Envoy sidecar** | 每个业务 Pod 里的代理（注入的） |

**Istio 的三个配置资源：**

| 资源 | 作用 | 你的配置 |
|------|------|---------|
| **Gateway** | 定义入口（80 端口接收 HTTP/2） | grpc-gateway |
| **VirtualService** | 定义路由规则（80% v1, 20% v2） | grpc-vs |
| **DestinationRule** | 定义版本子集（v1, v2） | grpc-user-service-dr |

**流量流转：**

```
Mac 客户端
  → Worker:32256 (NodePort)
    → istio-ingressgateway (Envoy)
      → Gateway 规则: 80 端口接 HTTP/2
        → VirtualService 规则: 80% 给 v1, 20% 给 v2
          → user-service Pod 的 Envoy sidecar
            → user-service 业务容器
              → 调 order-service（同样经过 Envoy）
```

### 第四层：监控可观测（眼睛）

| 组件 | 作用 | 怎么访问 |
|------|------|---------|
| **Prometheus** | 采集所有服务的 CPU/内存/请求指标 | istioctl dashboard prometheus |
| **Kiali** | 服务网格可视化（拓扑图、流量图） | istioctl dashboard kiali |
| **Jaeger** | 分布式追踪（一个请求经过哪些服务） | istioctl dashboard jaeger |
| **Metrics Server** | 给 K8s 提供资源指标（kubectl top） | 不需要单独访问 |
| **Kubernetes Dashboard** | K8s 管理 Web 界面 | kubectl port-forward ... 8443 |

**它们的关系：**

```
Envoy sidecar → 上报指标 → Prometheus（存储）
                              ↓
                        Kiali（展示）
                              ↓
                        Jaeger（追踪）

Metrics Server → 独立采集 → K8s API（kubectl top 用）
```

---

## 三、命名空间划分

```
kube-system           ← K8s 核心组件（calico、coredns、kube-proxy、metrics-server）
istio-system          ← Istio 组件（istiod、kiali、prometheus、jaeger）
kubernetes-dashboard  ← Dashboard 自身
default               ← 你的业务服务（user-service、order-service）
```

**为什么分命名空间？**
- 隔离：业务服务不会看到 K8s 系统组件
- 权限：不同团队管不同命名空间
- 资源配额：可以给每个命名空间设资源限制

---

## 四、各组件的资源占用

从 Dashboard 看到的实际数据：

### 最吃资源的组件

| 组件 | CPU | 内存 | 为什么 |
|------|-----|------|--------|
| calico-node | 27-38m | ~124Mi | 网络处理复杂（BGP 路由、iptables） |
| istio-proxy (每个 Pod) | 3-4m | ~37-46Mi | 每个业务 Pod 都有一个 Envoy |
| coredns | 3-4m | ~20Mi | DNS 解析 |
| metrics-server | 8m | ~27Mi | 持续采集指标 |

### 最轻量的组件

| 组件 | CPU | 内存 |
|------|-----|------|
| kube-proxy | 1-2m | ~15Mi |
| calico-kube-controllers | 3m | ~23Mi |

**注意：** 每个业务 Pod 里的 Envoy sidecar 占 ~37-46Mi 内存。如果有 100 个 Pod，光 sidecar 就要 4GB 内存。这是服务网格的成本。

---

## 五、从 Dashboard 看什么

### 5.1 Workload Status（工作负载状态）

```
Deployments: 4       ← 4 个 Deployment
  grpc-user-service       (v1, 2 副本)
  grpc-user-service-v2    (v2, 1 副本)
  grpc-order-service      (1 副本)

Pods: 12 个           ← 包括系统 Pod 和业务 Pod
```

### 5.2 怎么判断健康

```
状态列：
  Running     = 正常运行
  Pending     = 等待调度（资源不够或镜像拉不下来）
  Error       = 出错了（看日志排查）
  CrashLoopBackOff = 反复崩溃重启

重启列：
  0            = 没重启过（健康）
  > 0          = 崩溃过几次（需要关注）
```

### 5.3 ReplicaSet 为什么有很多 0/0

```
ReplicaSet 是 Deployment 的历史版本
0/0 = 旧版本，没有 Pod 在跑，但保留着用于回滚

例子：
  grpc-user-service-v2-85f69c98cb: 0/0  ← 旧 v2.0.0 版本
  grpc-user-service-v2-79567758d4: 1/1  ← 当前 v2.1.0 版本
```

---

## 六、常见排查路径

### 服务访问不了

```
1. 看 Pod 状态
   kubectl get pods
   → Running? 还是 Pending/Error?

2. 看 Pod 日志
   kubectl logs <pod-name> -c <container-name>

3. 看服务有没有 Endpoints
   kubectl get endpoints <service-name>
   → 有 IP 说明 Service 找到了 Pod

4. 看 Istio 路由
   istioctl proxy-config routes ...
```

### Pod 起不来

```
1. kubectl describe pod <pod-name>
   → 看 Events 部分

2. 常见原因：
   ImagePullBackOff = 镜像拉不下来
   CrashLoopBackOff = 程序崩溃
   Pending          = 资源不够
```

### 网络不通

```
1. 检查 Service
   kubectl get svc

2. 检查 Calico
   kubectl get pods -n kube-system -l k8s-app=calico-node

3. 检查 DNS
   kubectl exec <pod> -- nslookup grpc-order-service

4. 检查 Istio sidecar
   istioctl proxy-status
```

---

## 七、一张图记住所有组件

```
┌─────────────────────────────────────────────────────┐
│                  你的 K8s 集群                        │
│                                                     │
│  ┌─── kube-system ──────────────────────────────┐   │
│  │  calico-node (DaemonSet, 3个)  ← Pod 网络    │   │
│  │  kube-proxy (DaemonSet, 3个)  ← 流量转发     │   │
│  │  coredns (Deployment, 2个)    ← DNS 解析     │   │
│  │  metrics-server (1个)         ← 资源指标     │   │
│  │  calico-kube-controllers (1个)← 网络控制     │   │
│  └──────────────────────────────────────────────┘   │
│                                                     │
│  ┌─── istio-system ─────────────────────────────┐   │
│  │  istiod (1个)                 ← 控制面       │   │
│  │  istio-ingressgateway (1个)   ← 入口网关     │   │
│  │  istio-egressgateway (1个)    ← 出口网关     │   │
│  │  kiali (1个)                  ← 可视化       │   │
│  │  prometheus (1个)             ← 指标存储     │   │
│  │  jaeger (1个)                 ← 调用链       │   │
│  └──────────────────────────────────────────────┘   │
│                                                     │
│  ┌─── default (你的业务) ───────────────────────┐   │
│  │  grpc-user-service v1 (2个 Pod, 各含 Envoy) │   │
│  │  grpc-user-service v2 (1个 Pod, 各含 Envoy) │   │
│  │  grpc-order-service (1个 Pod, 各含 Envoy)   │   │
│  │  ConfigMap: grpc-config                     │   │
│  │  Secret: grpc-secret                        │   │
│  │  Gateway + VirtualService + DestinationRule │   │
│  └──────────────────────────────────────────────┘   │
│                                                     │
│  ┌─── kubernetes-dashboard ─────────────────────┐   │
│  │  dashboard (1个 Pod)         ← 管理界面      │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

---

## 八、生产 vs 学习环境

| 维度 | 学习环境（你的集群） | 生产环境 |
|------|------------------|---------|
| **集群规模** | 3 节点（1 master + 2 worker） | 几十到几千节点 |
| **控制面** | master 节点上（单点） | 3 master 高可用 |
| **etcd** | 1 实例（master 上） | 3-5 实例独立集群 |
| **节点配置** | 2C/4G UTM 虚拟机 | 16C/64G 物理机或云裸金属 |
| **服务网格** | Istio demo profile | Istio default + 自定义 |
| **可观测** | addon（单实例） | 独立可观测集群 |
| **CI/CD** | GitHub Actions | ArgoCD GitOps |
| **多集群** | 无 | 多集群联邦（Multi-Primary） |
| **网络** | Calico IPIP | Cilium eBPF（更高性能） |

### 资源规划经验（生产）

```
假设：100 个微服务，平均每服务 5 个 Pod，每节点 32C/128G

Pod 总数 = 500，每个 Pod 含 Envoy sidecar
单 Pod 内存：业务 256MB + Envoy 40MB ≈ 300MB
总内存需求：500 × 300MB = 150GB
单节点内存：128GB → 跑不了多少 Pod
→ 需要至少 10-15 个 worker 节点

控制面资源：
  etcd：每实例 8C/16G（IO 关键，必须 SSD）
  apiserver：每实例 4C/8G（多副本 + HPA）
  istiod：每实例 2C/4G（按 sidecar 数量扩展）

可观测资源：
  Prometheus：8C/32G（指标量大）
  Loki/ELK：另开集群
```

---

## 九、常见面试题

**Q1：Master 节点要不要跑业务 Pod？**

- **学习环境**：通常跑（资源紧张）
- **生产环境**：**不跑**。Master 节点用 taint（`node-role.kubernetes.io/control-plane:NoSchedule`）阻止业务 Pod 调度
- 原因：业务 Pod 吃光资源会导致 apiserver/etcd 响应慢，集群失控

**Q2：kube-proxy 和 kubelet 都用 DaemonSet，为什么 coredns 不用？**

- kube-proxy / kubelet：节点本地服务，必须每个节点一个 → DaemonSet
- coredns：集群级服务，按需扩容 → Deployment
- coredns 用 Deployment 是为了**副本数可变**（流量大可扩到 5 副本），DaemonSet 副本数等于节点数不可控

**Q3：Istio sidecar 占多少资源？值不值？**

- 每 Pod sidecar：CPU 2-10m，内存 30-50MB
- 100 个 Pod：仅 sidecar 就要 3-5GB 内存
- 值不值取决于：
  - 收益：流量管理、可观测、安全（mTLS）
  - 成本：资源、运维复杂度、~1ms 延迟
- 中小规模：值得（手动实现这些功能更贵）
- 性能极致场景（高频交易）：不值得

**Q4：calico-node 和 kube-proxy 为什么不是 Deployment？**

它们是**节点本地服务**：
- calico-node：配置本节点的 Pod 网络（BGP、iptables）
- kube-proxy：维护本节点的 Service 转发规则

每个节点必须有自己的一份。DaemonSet 保证每个节点恰好一个 Pod。Deployment 做不到这点。

**Q5：集群故障时优先看什么？**

```
优先级 1：apiserver 是否可达 → kubectl get nodes
优先级 2：etcd 是否健康 → master 上 crictl ps | grep etcd
优先级 3：节点是否 Ready → kubectl get nodes
优先级 4：核心组件 Pod → kubectl get pods -n kube-system
优先级 5：业务 Pod → kubectl get pods -A
优先级 6：网络/DNS → kubectl exec ... nslookup
优先级 7：Istio 状态 → istioctl analyze
```

---

## 十、Troubleshooting（集群级）

### 现象 1：整个集群卡顿（所有命令慢）

```bash
# 1. 检查 master 节点资源（CPU/内存是否打满）
ssh 192.168.64.7
top
df -h

# 2. 检查 etcd 性能
sudo crictl logs <etcd-pod> | grep -i "took too long"

# 3. 检查 apiserver
sudo crictl logs <apiserver-pod>

# 常见原因：磁盘满、etcd 数据太大、apiserver 被大量请求打挂
```

### 现象 2：节点 NotReady

```bash
# 1. 看节点状态
kubectl describe node <node-name>
# 看 Conditions 和 Events

# 2. SSH 到该节点
ssh 192.168.64.8
systemctl status kubelet    # kubelet 是否运行
sudo crictl ps              # 容器是否正常

# 常见原因：
#   kubelet 挂了
#   节点资源耗尽（内存不足导致 OOM）
#   磁盘压力（kubelet eviction）
#   网络分区
```

### 现象 3：Pod 大量 Evicted

```bash
# 节点资源压力导致 kubelet 驱逐 Pod
kubectl get pods | grep Evicted

# 1. 看节点资源
kubectl describe node <node-name> | grep -A5 Allocatable

# 2. 清理（Evicted Pod 可以删）
kubectl delete pods --field-selector status.phase=Failed

# 3. 根因：加节点、调小资源 requests、检查内存泄漏
```

### 现象 4：apiserver 证书过期

```bash
# 现象：kubectl 报 certificate has expired or is not yet valid
# 1. 检查证书有效期
ssh 192.168.64.7
sudo kubeadm certs check-expiration

# 2. 续期
sudo kubeadm certs renew all

# 3. 重启控制面组件
sudo systemctl restart kubelet
# 或重启 apiserver/etcd/controller-manager/scheduler 容器
```

---

## 导航

⬅️ 上一篇：[15 多服务微服务架构实战](15-multi-service-architecture.md)
➡️ 下一篇：（已是最后一篇）回到 [README 总入口](README.md) 或 [01 学习路线图](01-learning-path.md) 复盘

📚 相关文档：
- [02 集群资源全景](02-k8s-resources-and-cluster-overview.md) — 资源类型基础视角
- [10 Istio 服务网格](10-istio-service-mesh.md) — 服务网格层细节
- [13 Kiali 可观测性](13-kiali-and-observability.md) — 可观测层细节
- [15 多服务架构实战](15-multi-service-architecture.md) — 业务服务层细节
- [PROGRESS.md](PROGRESS.md) — 整理进度

