# CRD、Istio 架构与服务网格关系

> **适用阶段**：高级
> **前置知识**：[02 集群资源全景](02-k8s-resources-and-cluster-overview.md)、[12 核心概念深入](12-k8s-core-concepts-in-depth.md)
> **学习目标**：理解 K8s 的 CRD 扩展机制；理解 Istio 控制面/数据面架构；理解 K8s/Istio/Mesher 的层次关系
> **预计阅读**：25 分钟

> 深入理解 K8s 扩展机制、Istio 架构、Mesher 与 Istio 的关系。

---

## 一、为什么需要 CRD？

### K8s 的资源扩展问题

K8s 原生只认识有限的资源：

```
Pod、Service、Deployment、ConfigMap、Secret、Namespace...
```

企业需要更多能力：

```
"我想管理 API 网关的路由规则"     → K8s 没有这种资源
"我想管理证书的自动签发"         → K8s 没有这种资源
"我想自定义一个数据库备份任务"   → K8s 没有这种资源
```

### K8s 的解决方案：CRD

**CRD = Custom Resource Definition = 自定义资源定义**

告诉 K8s："我要加一种新资源，格式长这样"。

```
没有 CRD 时：
  kubectl apply -f gateway.yaml
  → K8s: "Gateway 是什么？我不认识，报错！"

注册 CRD 后：
  kubectl apply -f gateway.yaml
  → K8s: "Gateway 我不认识，但有人注册过这种资源，我帮你存到 etcd"
  → istiod: "检测到新的 Gateway 资源，我来处理"
```

### 类比

```
K8s = 一个文件柜
原生资源 = 文件柜自带的分类（财务、人事、法务）
CRD = 你自己加了一个新的分类夹（比如"客户投诉"）
  → 文件柜只负责帮你存取
  → 你（istiod）负责处理里面的内容
```

### apiVersion 区分原生 vs 自定义

```yaml
# K8s 原生资源
apiVersion: v1                    # ← K8s 自带
kind: Service

apiVersion: apps/v1               # ← K8s 自带
kind: Deployment

# Istio 自定义资源（CRD）
apiVersion: networking.istio.io/v1alpha3   # ← Istio 注册的
kind: Gateway

apiVersion: networking.istio.io/v1alpha3   # ← Istio 注册的
kind: VirtualService

# cert-manager 自定义资源（CRD）
apiVersion: cert-manager.io/v1             # ← cert-manager 注册的
kind: Certificate
```

看 apiVersion 的域名部分就知道是谁注册的。

---

## 二、Istio 架构

### 2.1 控制面 + 数据面

```
┌──────────────────────────────────────────────┐
│                  Istio 架构                    │
│                                                │
│  ┌─────────────────┐                          │
│  │  控制面 (Control Plane)                     │
│  │                  │                          │
│  │    istiod        │                          │
│  │  ┌────────────┐ │                          │
│  │  │ 配置管理   │ │ 读取 CRD，翻译成 Envoy 配置│
│  │  └────────────┘ │                          │
│  │  ┌────────────┐ │                          │
│  │  │ 证书签发   │ │ 自动为服务间通信签发 mTLS  │
│  │  └────────────┘ │                          │
│  │  ┌────────────┐ │                          │
│  │  │ 服务发现   │ │ 监控 K8s Service 变化      │
│  │  └────────────┘ │                          │
│  └─────────────────┘                          │
│                                                │
│  ┌──────────────────────────────────────────┐ │
│  │  数据面 (Data Plane)                      │ │
│  │                                           │ │
│  │  每个 Pod 里的 Envoy sidecar              │ │
│  │                                           │ │
│  │  Pod A          Pod B          Pod C      │ │
│  │  ┌───────┐      ┌───────┐     ┌───────┐  │ │
│  │  │ Envoy │←────→│ Envoy │←──→ │ Envoy │  │ │
│  │  │ 业务  │      │ 业务  │     │ 业务  │  │ │
│  │  └───────┘      └───────┘     └───────┘  │ │
│  │                                           │ │
│  │  所有流量都经过 Envoy                      │ │
│  │  Envoy 按 istiod 下发的规则处理流量        │ │
│  └──────────────────────────────────────────┘ │
└──────────────────────────────────────────────┘
```

**核心：控制面管规则，数据面管流量。**

### 2.2 配置下发流程

```
1. 你创建 Gateway/VirtualService YAML
2. kubectl apply → 存到 K8s etcd
3. istiod 监听到变化
4. istiod 翻译成 Envoy 配置（xDS 协议）
5. 推送给所有 Envoy 代理（热更新，不重启）
6. Envoy 按新规则处理流量
```

### 2.3 Sidecar 注入流程

```
1. 给命名空间打标签: kubectl label ns default istio-injection=enabled
2. 创建 Pod 时，K8s 的 Admission Webhook 拦截请求
3. istiod 往 Pod spec 里注入 Envoy sidecar 容器
4. 还注入一个 Init 容器，配置 iptables 拦截流量
5. Pod 从 1/1 变成 2/2（业务容器 + Envoy）
```

---

## 三、K8s、Istio、Mesher 的关系

### 3.1 层次关系

```
┌─────────────────────────────────────────┐
│                K8s                       │
│  基础设施层：管理容器 lifecycle          │
│  提供：Pod、Service、Deployment          │
│  提供：CRD 扩展机制                      │
│                                          │
│  ┌──────────────┐  ┌───────────────┐    │
│  │    Istio      │  │    Mesher     │    │
│  │  服务网格实现  │  │  服务网格实现  │    │
│  │  开源          │  │  华为云        │    │
│  │  社区标准      │  │  兼容 Istio   │    │
│  │  用 Envoy     │  │  用 Envoy     │    │
│  └──────────────┘  └───────────────┘    │
└─────────────────────────────────────────┘
```

Istio 和 Mesher 是**同一个层次的东西**：都是 K8s 上的服务网格实现。

### 3.2 对比

| | Istio | Mesher |
|---|---|---|
| 来源 | Google/IBM/Lyft 开源 | 华为云 |
| 定位 | 服务网格的开源标准 | 华为云的服务网格产品 |
| Sidecar | Envoy | Envoy（兼容 Istio API） |
| 配置方式 | Gateway/VirtualService CRD | 兼容 Istio API |
| 关系 | 基础 | Mesher 基于 Istio 扩展 |

**企业用 Mesher，Istio 的知识大部分直接适用。** 核心概念一样：sidecar 注入、流量管理、mTLS、VirtualService 路由规则。

### 3.3 为什么 K8s 不自己管流量？

K8s 的设计哲学：**只做容器编排，其他都通过扩展实现。**

K8s 做的：
- Pod 的创建、调度、重启
- Service 的负载均衡（简单的轮询）
- 基本的滚动更新

K8s 不做的（交给扩展）：
- 灰度发布（5%流量给新版本，95%给旧版本）
- 服务间加密（mTLS）
- 调用链追踪
- 限流、熔断
- 按请求头路由（移动端走 v2，Web 走 v1）

这些 Istio 来做 = 服务网格的价值。

---

## 四、流量流转总结

```
外部客户端
  ↓
NodePort（K8s 的功能：节点上开端口）
  ↓
istio-ingressgateway Service（K8s Service：端口映射）
  ↓
istio-ingressgateway Pod（Istio 组件：跑着 Envoy）
  ↓
Gateway 规则（Istio CRD：定义接什么流量）
  ↓
VirtualService 规则（Istio CRD：定义转发到哪）
  ↓
目标 Pod 的 Envoy sidecar（Istio 数据面）
  ↓
业务容器（你的 gRPC 服务）
```

每一层各司其职：
- **NodePort**：让外部流量能进集群（K8s）
- **Service**：把流量转给正确的 Pod（K8s）
- **Gateway**：定义接什么端口/协议的流量（Istio CRD）
- **VirtualService**：定义流量转发规则（Istio CRD）
- **Envoy**：实际执行转发（Istio 数据面）
- **istiod**：管理和下发所有规则（Istio 控制面）

---

## 五、生产 vs 学习环境

| 维度 | 学习环境 | 生产环境 |
|------|--------|---------|
| **CRD 安装** | 直接 kubectl apply | 通过 Operator / OLM 管理 |
| **Istio 版本** | demo profile，最新版 | 稳定版本 + 灰度升级 |
| **Mesh 范围** | 全集群注入 | 按需注入，控制面 namespace 隔离 |
| **服务发现** | 仅 K8s Service | 集成外部服务（ServiceEntry） |
| **多集群** | 单集群 | 多集群联邦（Multi-Primary） |
| **Mesher** | 不用 | 华为云用 Mesher（兼容 Istio API） |

---

## 六、常见面试题

**Q1：CRD 和 Operator 是什么关系？**

- **CRD**（Custom Resource Definition）：定义"我有一种新资源，字段长这样"，是 K8s 的数据模型扩展
- **Operator**：CRD + 控制器的总称。控制器负责监听 CRD 变化并执行业务逻辑

```
CRD = 数据结构定义（声明字段）
Operator = CRD + 控制器（看护这些资源的状态）
```

例：Istio Operator = Gateway/VirtualService CRD + istiod 控制器。cert-manager Operator = Certificate/Issuer CRD + cert-manager 控制器。

**Q2：K8s 为什么不内置 Service Mesh 功能？**

K8s 的设计哲学：**核心简洁，扩展开放**。

- K8s 只做容器编排（Pod/Service/Deployment），不做流量治理
- 流量治理有多种实现（Istio/Linkerd/Consul），用户可选
- CRD 机制让任何厂商都能扩展 K8s，不污染核心代码
- 类比：Linux 内核不做 Web 服务器，但提供 socket API 让 Nginx/Apache 实现

**Q3：Istio 的控制面（istiod）和数据面（Envoy）是怎么通信的？**

通过 **xDS 协议**（Envoy 的发现服务 API）：
- LDS（Listener Discovery Service）：监听端口配置
- RDS（Route）：路由规则
- CDS（Cluster）：后端集群
- EDS（Endpoint）：Pod IP 列表

istiod 把 Gateway/VirtualService 翻译成 xDS，通过 gRPC stream 推送给 Envoy。Envoy 热更新配置，不重启。

**Q4：Istio 和 Linkerd、Consul Connect 有什么区别？**

| | Istio | Linkerd | Consul Connect |
|---|---|---|---|
| 数据面 | Envoy（C++） | Linkerd2-proxy（Rust） | Envoy |
| 控制面 | istiod（Go） | linkerd-controller | Consul |
| 复杂度 | 高（功能全） | 中（轻量） | 中 |
| 性能 | 强（Envoy） | 强（Rust 优化） | 强 |
| 适用 | 大规模、复杂场景 | 中小规模、追求简单 | 已有 Consul 生态 |

**Q5：为什么不用 SDK 库（如 Spring Cloud、go-micro）做服务网格？**

- 多语言支持：SDK 要为每种语言实现一次，sidecar 一次实现所有语言
- 升级成本：SDK 升级要重新编译所有服务，sidecar 升级只需 K8s 滚动重启
- 业务侵入：SDK 要改代码 import 库，sidecar 业务零改动
- 配置统一：SDK 各服务独立配置，sidecar 集中下发

代价：sidecar 多 30-50MB 内存/Pod、多一跳延迟（~1ms）。

---

## 七、Troubleshooting

### 现象 1：CRD 创建后看不到资源

```bash
# 1. 检查 CRD 是否注册
kubectl get crd | grep <name>

# 2. 检查自定义资源
kubectl get <custom-resource> -A

# 3. 检查控制器是否在运行（Istio 看 istiod）
kubectl get pods -n istio-system
```

### 现象 2：`kubectl apply` 报 `no matches for kind`

```bash
# CRD 没安装或 apiVersion 写错
# 1. 检查 apiVersion
kubectl api-resources | grep <kind>

# 2. 看 CRD 定义里的 group/version
kubectl get crd <name> -o yaml | grep -A2 group
```

### 现象 3：Istio 配置不生效

```bash
# 1. 用 analyze 检查配置错误
istioctl analyze

# 2. 看 istiod 日志
kubectl logs -n istio-system <istiod-pod>

# 3. 看 Envoy 是否收到配置
istioctl proxy-config routes <pod>
istioctl proxy-config clusters <pod>
```

---

## 导航

⬅️ 上一篇：[10 Istio 服务网格详解](10-istio-service-mesh.md)
➡️ 下一篇：[12 K8s 核心概念深入](12-k8s-core-concepts-in-depth.md)

📚 相关文档：
- [10 Istio 服务网格](10-istio-service-mesh.md) — Istio 安装与 sidecar 注入
- [14 Istio 流量管理](14-istio-traffic-management.md) — Gateway/VS/DR 实战
- [12 核心概念深入](12-k8s-core-concepts-in-depth.md) — CRD 的速查视角
- [16 集群组件全景图](16-cluster-components-overview.md) — 服务网格层在整体架构中的位置

