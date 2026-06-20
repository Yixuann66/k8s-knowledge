# Istio 服务网格详解

> **适用阶段**：高级
> **前置知识**：[11 CRD 与服务网格架构](11-crd-and-service-mesh-architecture.md)、[04 网络与服务暴露](04-k8s-networking-and-service-types.md)、[12 核心概念深入](12-k8s-core-concepts-in-depth.md)
> **学习目标**：理解什么是服务网格、为什么需要；能在集群上安装 Istio；理解 sidecar 注入原理；能用 Gateway+VirtualService 暴露 gRPC 服务
> **预计阅读**：30 分钟

> 安装 Istio、Sidecar 注入、Gateway/VirtualService 流量管理。

---

## 一、Istio 是什么

Istio 是服务网格（Service Mesh），**在不改业务代码的前提下**，给微服务加上：
- 流量管理（灰度发布、重试、超时）
- 可观测性（调用链追踪、指标采集）
- 安全（服务间 mTLS 加密）

核心原理：在每个 Pod 里注入一个 Envoy 代理（sidecar），拦截所有流量：

```
之前: Client → Service → Pod
之后: Client → Service → Envoy Sidecar → Pod
                     ↑
               istiod 控制（下发路由规则、证书等）
```

---

## 二、安装 Istio

### 2.1 安装 istioctl（Mac 客户端）

```bash
brew install istioctl
```

istioctl 是 Istio 的管理工具，类似 kubectl 之于 K8s。

### 2.2 安装 Istio 到集群

```bash
istioctl install --set profile=demo
```

**Profile 选择：**

| Profile | 内容 | 场景 |
|---------|------|------|
| minimal | 只有 istiod | 最精简 |
| default | istiod + ingressgateway | 生产推荐 |
| **demo** | **istiod + ingressgateway + egressgateway** | **学习用，功能最全** |
| empty | 无 | 完全自定义 |

### 2.3 安装过程

```
istioctl install --set profile=demo
    ↓
1. 读取 demo profile 配置
2. 生成 K8s YAML（Deployment、Service、RBAC 等）
3. 调用 K8s API 部署到集群
4. 等待所有组件就绪
```

安装完成后集群里多了：
- `istio-system` 命名空间
- `istiod` Deployment（控制面）
- `istio-ingressgateway` Deployment + Service（入口网关）
- `istio-egressgateway` Deployment（出口网关）

---

## 三、Istio 核心组件

### 3.1 istiod（控制面）

```
职责：
  - 配置管理：把 Gateway/VirtualService 等资源翻译成 Envoy 配置
  - 证书签发：为服务间通信自动签发 mTLS 证书
  - 服务发现：监控 K8s Service 和 Endpoint 变化
  - 配置下发：通过 xDS 协议推送给所有 Envoy 代理
```

### 3.2 istio-ingressgateway（入口网关）

```
职责：接收外部流量，转发到集群内的服务
本质：一个运行 Envoy 的 Pod + LoadBalancer/NodePort Service
```

Service 详细信息：

```
Name:       istio-ingressgateway
Namespace:  istio-system
Type:       LoadBalancer（无云厂商时 = NodePort 效果）
ClusterIP:  10.110.226.192
```

| 名称 | Service 端口 | 容器内端口 | NodePort | 用途 |
|------|-------------|-----------|----------|------|
| status-port | 15021 | 15021 | 31405 | 健康检查 |
| http2 | 80 | 8080 | 32256 | HTTP/2（gRPC 走这个） |
| https | 443 | 8443 | 31111 | HTTPS |
| tcp | 31400 | 31400 | 31525 | TCP |
| tls | 15443 | 15443 | 30943 | TLS |

三列端口的关系：

```
外部: NodeIP:32256（NodePort，从集群外访问）
  ↓
Service: 80（ClusterIP 端口，集群内访问）
  ↓
容器: 8080（TargetPort，Envoy 实际监听的端口）
```

### 3.3 Envoy sidecar（数据面）

```
职责：实际处理流量（转发、重试、加密、采集指标）
每个 Pod 自动注入一个 sidecar 容器
Pod 从 1/1 变成 2/2（业务容器 + Envoy）
```

---

## 四、Sidecar 自动注入

### 4.1 开启注入

```bash
kubectl label namespace default istio-injection=enabled
```

**原理：** 给命名空间打上 `istio-injection=enabled` 标签后，istiod 的 Mutating Webhook 会拦截该命名空间里所有 Pod 的创建请求，自动往 Pod 里注入 Envoy sidecar 容器。

### 4.2 重启已有 Pod

```bash
kubectl rollout restart deployment grpc-user-service
```

**为什么需要重启？** 已有的 Pod 是在注入开启前创建的，重启后才会触发 Webhook 注入 sidecar。

### 4.3 滚动更新过程

```
阶段1: 新Pod(2/2 Running) + 新Pod(Init:0/1) + 旧Pod(1/1)
阶段2: 新Pod(2/2 Running) + 新Pod(PodInitializing) + 旧Pod(1/1)
阶段3: 新Pod(2/2 Running) + 新Pod(2/2 Running) → 旧Pod被删除
```

**Init 容器做什么？** 配置 iptables 规则，拦截 Pod 的所有入站/出站流量到 Envoy。初始化完成后退出。

### 4.4 验证

```bash
# Pod READY 应该是 2/2
kubectl get pods

# 查看所有 Envoy 代理的同步状态
istioctl proxy-status
```

---

## 五、Gateway + VirtualService

### 5.1 概念

**Gateway = 前台（接客）**
- 定义"开哪些门"（端口、协议、域名）
- 绑定到 istio-ingressgateway

**VirtualService = 路由表（指路）**
- 定义"进来后怎么走"（路由规则、目的地）
- 绑定到某个 Gateway

**为什么分开？** 职责分离：
- Gateway（运维/平台团队管）→ 控制入口配置
- VirtualService（开发团队管）→ 控制路由逻辑

生产中一个 Gateway 可被多个 VirtualService 复用：

```
Gateway: 80 端口接收 *.company.com
  ├── VirtualService: /api/users → user-service
  ├── VirtualService: /api/orders → order-service
  └── VirtualService: /api/products → product-service
```

### 5.2 配置 istio-gateway.yaml

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: grpc-gateway
spec:
  selector:
    istio: ingressgateway          # 选中 Ingress Gateway Pod
  servers:
  - port:
      number: 80                   # Service 端口
      name: http2
      protocol: HTTP2              # gRPC 基于 HTTP/2
    hosts:
    - "*"                          # 接受所有域名
---
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: grpc-vs
spec:
  hosts:
  - "*"
  gateways:
  - grpc-gateway                   # 绑定到哪个 Gateway
  http:
  - route:
    - destination:
        host: grpc-user-service    # 转发到 K8s Service 名
        port:
          number: 50051            # Service 端口
```

### 5.3 流量流转全链路

```
Mac 客户端
  ↓
192.168.64.8:32256（worker1 NodePort）
  ↓
istio-ingressgateway Pod（Envoy 代理）
  ↓ Gateway 规则：80 端口接受 HTTP/2
  ↓ VirtualService 规则：转发到 grpc-user-service:50051
  ↓
grpc-user-service Pod 的 Envoy sidecar
  ↓
gRPC 服务容器（你的 Go 程序）
```

### 5.4 配置下发机制

```
1. kubectl apply -f istio-gateway.yaml
2. K8s API Server 存储 Gateway/VirtualService 到 etcd
3. istiod 监听到新资源
4. istiod 翻译成 Envoy 配置
5. istiod 通过 xDS 协议推送给 istio-ingressgateway 的 Envoy
6. Envoy 热更新路由规则（不重启）
```

---

## 六、常用命令

```bash
# Istio 版本
istioctl version

# 集群分析（检查配置问题）
istioctl analyze

# 查看 Envoy 代理状态
istioctl proxy-status

# 查看 Gateway Pod
kubectl get pods -n istio-system -l app=istio-ingressgateway

# 查看 Gateway Service
kubectl get svc -n istio-system istio-ingressgateway

# 查看 Gateway Service 详情
kubectl describe svc -n istio-system istio-ingressgateway

# 查看 Ingress Gateway 的 Envoy 路由表
istioctl proxy-config routes -n istio-system \
  $(kubectl get pods -n istio-system -l app=istio-ingressgateway \
  -o jsonpath='{.items[0].metadata.name}')
```

---

## 七、生产 vs 学习环境

| 维度 | 学习环境 | 生产环境 |
|------|--------|---------|
| **Profile** | demo（含 ingress + egress） | default 或 minimal + 自定义组件 |
| **Sidecar 资源** | 默认 | 限制 CPU/内存，避免吃光节点 |
| **mTLS** | PERMISSIVE（兼容明文） | STRICT（强制加密） |
| **可观测** | Kiali/Jaeger/Prometheus addon | 独立 Prometheus 集群 + ELK |
| **IngressGateway** | 单副本 | 多副本 + HPA + 云 LB |
| **版本升级** | 直接 istioctl install | 灰度升级（canary control plane） |
| **Sidecar 注入** | namespace label | 按应用 overrideSelector |

⚠️ **生产关键点：**
1. demo profile 是为快速试用设计的，资源占用大、安全性弱
2. addon（Kiali/Prometheus/Jaeger）的 sample YAML 不是生产可用，要用 istio-operator 或独立部署
3. mTLS STRICT 模式强制所有服务间通信加密，PERMISSIVE 模式有过渡风险

---

## 八、常见面试题

**Q1：sidecar 模式是什么？为什么 Istio 用 sidecar 而不是 SDK？**

sidecar 模式：在同一个 Pod 里跑两个容器，一个业务容器，一个代理容器（Envoy）。

```
不用 sidecar（SDK 模式）：每个服务用 Istio SDK → 多语言维护成本高
用 sidecar：业务代码不变，Envoy 处理所有流量 → 语言无关
```

代价：每个 Pod 多消耗 30-50MB 内存（Envoy 进程）。

**Q2：Envoy 是怎么"拦截"Pod 的流量的？**

通过 Init 容器配置 iptables 规则：
- PREROUTING：拦截入站流量 → 转给 Envoy 15006 端口
- OUTPUT：拦截出站流量 → 转给 Envoy 15001 端口
- Envoy 透明代理，业务代码无感知

Init 容器在 Pod 启动前一次性配置好 iptables，然后退出。

**Q3：Gateway 和 VirtualService 为什么分开？**

职责分离（设计模式）：
- **Gateway**：定义"开门"（哪些端口、哪些域名、什么协议）→ 运维管
- **VirtualService**：定义"指路"（请求进来后怎么转发）→ 开发管

一个 Gateway 可被多个 VirtualService 复用，每个团队管自己的路由。

**Q4：为什么 sidecar 注入要用 namespace label，而不是直接配置？**

灵活性和可控性：
- 不同 namespace 可以选择性注入（业务 namespace 开启，监控 namespace 不开）
- 标签是声明式的，符合 K8s 设计哲学
- 底层用 Mutating Webhook Admission 实现，无需改 K8s 代码

**Q5：istiod 挂了会怎样？**

- 已经下发到 Envoy 的规则继续生效（Envoy 本地有缓存）
- 新规则无法下发（配置变更失效）
- 新证书无法签发（旧证书过期会断 mTLS）
- Envoy 通过 graceful 处理，业务流量不立刻中断
- 多副本 istiod 保证高可用

---

## 九、Troubleshooting

### 现象 1：Pod 一直 `PodInitializing`

```bash
# Init 容器配置失败
kubectl describe pod <pod>
# 看 Events，常见：
#   istio-init 容器报 iptables permission denied → 节点没加载 iptables 模块
#   或 Pod 没注入 sidecar（namespace 没打 label）
```

### 现象 2：Pod READY 1/1（应该 2/2）

```bash
# sidecar 没注入
# 1. 检查 namespace label
kubectl get namespace default --show-labels
# 应该有：istio-injection=enabled

# 2. 给 namespace 打 label
kubectl label namespace default istio-injection=enabled

# 3. 重启 Pod 触发注入
kubectl rollout restart deployment xxx
```

### 现象 3：Gateway 配置了但外部访问不通

```bash
# 1. 检查 Gateway Service NodePort
kubectl get svc -n istio-system istio-ingressgateway

# 2. 检查 Gateway 资源 selector
kubectl get gateway -o yaml
# selector 必须是 istio: ingressgateway

# 3. 看 Envoy 路由是否下发
istioctl proxy-config routes -n istio-system <ingress-pod>

# 4. 看配置是否有错
istioctl analyze
```

### 现象 4：istioctl analyze 报警告

```bash
istioctl analyze
# ⚠️ 常见警告：
#   Referenced resource not found → VirtualService 引用了不存在的 Gateway
#   Pod has no sidecar → Pod 没注入
#   Conflicting hosts → 多个 VirtualService 抢同一个 host
```

---

## 导航

⬅️ 上一篇：[09 Helm 部署与 K8s 交互流程](09-helm-deploy-and-interaction.md)
➡️ 下一篇：[11 CRD 与服务网格架构](11-crd-and-service-mesh-architecture.md)

📚 相关文档：
- [11 CRD 与服务网格架构](11-crd-and-service-mesh-architecture.md) — 为什么 Istio 用 CRD
- [14 Istio 流量管理](14-istio-traffic-management.md) — 灰度发布深入
- [13 Kiali 可观测性](13-kiali-and-observability.md) — 看清网格流量
- [16 集群组件全景图](16-cluster-components-overview.md) — Istio 在整体架构的位置

