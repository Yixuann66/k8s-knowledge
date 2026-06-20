# K8s 网络与服务暴露

> **适用阶段**：初级
> **前置知识**：[02 集群资源全景](02-k8s-resources-and-cluster-overview.md)
> **学习目标**：理解 K8s 三层网络（节点/Service/Pod）；区分 ClusterIP/NodePort/LoadBalancer 三种 Service 类型；理解 Ingress 解决什么问题
> **预计阅读**：15 分钟

> 理解 K8s 的三层网络、三种 Service 类型和 Ingress。

---

## 一、K8s 三层网络

```
┌─────────────────────────────────────────────────┐
│ 节点网络：192.168.64.x                           │
│ 真实网络，外部可访问                              │
│ k8s-master=192.168.64.7                          │
│ k8s-worker1=192.168.64.8                         │
│ k8s-worker2=192.168.64.10                        │
├─────────────────────────────────────────────────┤
│ Service 网络：10.96.0.0/12                       │
│ 虚拟网络，只在集群内可访问                         │
│ 每个 Service 自动分配一个 ClusterIP               │
│ kubernetes=10.96.0.1, kube-dns=10.96.0.10        │
├─────────────────────────────────────────────────┤
│ Pod 网络：192.168.0.0/16（由 Calico 管理）        │
│ 虚拟网络，只在集群内可访问                         │
│ 每个 Pod 自动分配一个 IP                          │
└─────────────────────────────────────────────────┘
```

### 查看命令

```bash
# 节点 IP
kubectl get nodes -o wide

# Pod IP + 所在节点
kubectl get pods -o wide

# Service IP + 端口
kubectl get svc

# Calico IP 池配置
kubectl get ippool
```

---

## 二、三种 Service 类型

### ClusterIP（默认）

```
只在集群内部可访问
  集群内 Pod → ✓ 可以访问
  外部       → ✗ 访问不到

适用场景：微服务之间互相调用（如 API 调数据库）
```

### NodePort

```
在每个节点上开放一个端口（30000-32767）
  外部 → http://节点IP:端口 → Service → Pod

特点：
  - 所有节点都开这个端口，访问任何一个都能到达 Pod
  - Pod 不一定在该节点上，kube-proxy 会跨节点转发

适用场景：开发测试、简单暴露服务
```

### LoadBalancer

```
云平台自动创建外部负载均衡器
  外部 → 负载均衡器（独立IP）→ 节点 NodePort → Service → Pod

特点：
  - 需要云平台支持（阿里云/腾讯云/AWS）
  - 每个月要花钱
  - 每个 Service 一个负载均衡器

适用场景：生产环境
```

---

## 三、Ingress

### 解决的问题

```
10 个服务要暴露给外部：
  NodePort      → 10 个端口，记不住
  LoadBalancer  → 10 个负载均衡器，太贵

Ingress → 一个入口，按域名/路径分发
```

### 工作方式

```
用户请求
  → Ingress Controller（类似 Nginx 反向代理）
    → 根据规则匹配：
      web.example.com    → nginx Service
      api.example.com    → api Service
      web.example.com/admin → admin Service
```

### 类比

```
NodePort    = 每家自己开门，门牌号 30000-32767
LoadBalancer = 每家雇一个门卫
Ingress     = 一栋写字楼一个大门 + 前台，按公司名转发
```

---

## 四、数据流向示例

从 Mac 浏览器访问 nginx 的完整路径：

```
Mac 浏览器
  → http://192.168.64.7:32259（节点 IP + NodePort）
    → kube-proxy 的 iptables 规则
      → Service nginx（10.105.224.19:80）
        → 选择一个健康的 Pod
          → Pod（192.168.x.x:80）
            → nginx 容器返回页面
```

---

## 五、网络信息存储位置

所有信息存在 etcd 数据库中，通过 kubectl 查看：

```bash
# Service 详情（端口映射、选择器、Endpoint）
kubectl describe svc nginx

# Pod 详情（IP、所在节点、容器状态）
kubectl describe pod <pod-name>

# 所有 Endpoint（Service 背后实际连接的 Pod IP）
kubectl get endpoints nginx
```

---

## 六、生产 vs 学习环境

| 维度 | 学习环境 | 生产环境 |
|------|--------|---------|
| **对外暴露** | NodePort / port-forward | LoadBalancer（云 LB）+ Ingress / Gateway |
| **入口层** | 没有 | Nginx Ingress / Istio Gateway / API Gateway |
| **TLS 证书** | 自签 / 无 | cert-manager 自动签发 Let's Encrypt |
| **CNI** | Calico 默认无策略 | Calico/Cilium + NetworkPolicy 限制 Pod 间通信 |
| **DNS** | CoreDNS 默认 | CoreDNS + 自定义存根域名（对接内网 DNS） |
| **服务发现** | ClusterIP + DNS | ClusterIP + DNS + Istio ServiceEntry（外部服务） |

⚠️ **生产环境关键点：** 不要用 NodePort 直接对公网暴露，原因：
1. 端口范围 30000-32767，用户记不住
2. 没有 TLS 终结、限流、认证能力
3. 一个服务一个端口，运维复杂
4. 节点 IP 暴露公网，安全风险大

正确做法：用 Ingress Controller 或 Istio Gateway 统一入口，按域名/路径分发。

---

## 七、常见面试题

**Q1：ClusterIP 是怎么实现的？Pod 访问 Service IP 流量怎么走到 Pod？**

ClusterIP 是**虚拟 IP**，不存在于任何网卡上。机制：

1. kube-proxy 在每个节点上写 iptables/IPVS 规则
2. 规则把目标 IP=ClusterIP 的包 DNAT 改写为后端 Pod IP
3. Pod 发包 → 内核匹配 iptables 规则 → DNAT 改写 → 路由到目标 Pod

所以"访问 Service IP"实际上是内核层做的转发，没有真实进程接收这个 IP。

**Q2：Service 的 ClusterIP 和 Pod IP 之间怎么对应？**

通过 **EndpointSlice / Endpoints** 资源：
- Service 用 `selector` 字段定义选哪些 Pod（通过 label）
- Endpoints controller 监听 Pod 变化，维护 Service → Pod IP 列表
- kube-proxy 据此更新 iptables 规则

```bash
# 看 Service 背后有哪些 Pod IP
kubectl get endpoints <service-name>
```

**Q3：为什么 kube-proxy 用 DaemonSet 部署？**

因为 iptables/IPVS 规则是**节点本地**的。流量到达节点后必须在该节点本地的规则表里匹配。所以每个节点都要运行一份 kube-proxy，维护本地的转发规则。3 节点集群 = 3 个 kube-proxy Pod。

**Q4：Ingress 和 Service 的区别？**

- Service：4 层（TCP/UDP）负载均衡，按 label 选 Pod
- Ingress：7 层（HTTP/HTTPS）负载均衡，按域名/路径路由
- Ingress 不是直接工作，需要 Ingress Controller（如 nginx-ingress）来执行规则
- Ingress Controller 自己也是一个 Service（通常是 LoadBalancer 或 NodePort 类型）

---

## 八、Troubleshooting 排查指南

### 现象 1：访问 Service 不响应

```bash
# 1. 看 Service 是否有 Endpoints
kubectl get endpoints <service-name>
# 空 → Service 的 selector 没匹配到任何 Pod

# 2. 对比 selector 和 Pod labels
kubectl describe svc <service-name> | grep Selector
kubectl get pods --show-labels

# 3. 看 Pod 是否 Ready
kubectl get pods
# READY 不是 N/N → readinessProbe 失败，Pod 不在 Endpoints 里
```

### 现象 2：跨命名空间访问失败

```bash
# 同命名空间用名字：my-service
# 跨命名空间必须用全名：my-service.<namespace>
# 完整 FQDN：my-service.<namespace>.svc.cluster.local

# 测试 DNS 解析
kubectl exec -it <pod> -- nslookup my-service.other-namespace
```

### 现象 3：NodePort 外部访问不通

```bash
# 1. 检查节点防火墙（虚拟机/云安全组）
# 2. 检查 kube-proxy 模式
kubectl get pods -n kube-system -l k8s-app=kube-proxy
kubectl logs -n kube-system <kube-proxy-pod> | grep -i error
# 3. 检查 iptables 规则是否生成
sudo iptables-save | grep <service-name>
```

### 现象 4：CoreDNS 解析慢或不工作

```bash
# 1. 看 CoreDNS Pod
kubectl get pods -n kube-system -l k8s-app=kube-dns

# 2. 进 Pod 测 DNS
kubectl exec -it <any-pod> -- nslookup kubernetes.default

# 3. 看 CoreDNS 配置（CoreDNS ConfigMap）
kubectl get cm coredns -n kube-system -o yaml
```

---

## 导航

⬅️ 上一篇：[03 Kubernetes Dashboard 使用指南](03-kubernetes-dashboard-guide.md)
➡️ 下一篇：[05 企业级 CI/CD 完整部署流程](05-enterprise-cicd-workflow.md)

📚 相关文档：
- [12 核心概念深入](12-k8s-core-concepts-in-depth.md) — Service 的能力、Headless Service、DNS 规则
- [10 Istio 服务网格](10-istio-service-mesh.md) — Istio Gateway 替代传统 Ingress
- [16 集群组件全景图](16-cluster-components-overview.md) — 整体网络视角

