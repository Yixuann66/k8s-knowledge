# Kubernetes Dashboard 使用指南

> **适用阶段**：初级
> **前置知识**：[02 集群资源全景](02-k8s-resources-and-cluster-overview.md)
> **学习目标**：学会访问 K8s Dashboard；理解每个菜单对应的 kubectl 命令；能用 Dashboard 排查 Pod 问题
> **预计阅读**：10 分钟

---

## 访问方式

1. Master 上启动端口转发：`kubectl port-forward -n kubernetes-dashboard service/kubernetes-dashboard 8443:443 --address=0.0.0.0 &`
2. Mac 浏览器打开：`https://192.168.64.7:8443`
3. Token 登录（Token 用 `kubectl create token admin-user -n kubernetes-dashboard` 生成）

---

## Dashboard 能看什么

### 左侧导航栏

| 菜单 | 内容 | 对应 kubectl 命令 |
|------|------|-------------------|
| **Overview（概览）** | 集群整体状态：节点数、Pod 数、错误数 | `kubectl get all` |
| **Nodes（节点）** | 每个节点的 CPU、内存使用率、状态 | `kubectl get nodes` |
| **Workloads（工作负载）** | | |
| ↳ Pods | 所有 Pod 列表、状态、日志、终端 | `kubectl get pods -A` |
| ↳ Deployments | 所有 Deployment | `kubectl get deployments -A` |
| ↳ ReplicaSets | 所有 ReplicaSet | `kubectl get rs -A` |
| ↳ DaemonSets | 所有 DaemonSet | `kubectl get ds -A` |
| ↳ StatefulSets | 有状态应用 | `kubectl get sts -A` |
| ↳ Jobs | 一次性任务 | `kubectl get jobs -A` |
| **Services（服务）** | Service 和 Ingress 列表 | `kubectl get svc -A` |
| **Storage（存储）** | 持久卷、存储类 | `kubectl get pv,pvc -A` |
| **Config and Storage** | ConfigMap、Secret | `kubectl get cm,secrets -A` |
| **Cluster（集群）** | 命名空间、节点、RBAC 权限 | `kubectl get ns,clusterrole` |

---

## 实用操作

### 查看 Pod 日志
点击某个 Pod → 右侧菜单 → **Logs** → 实时查看日志
等价于：`kubectl logs <pod-name> -n <namespace>`

### 进入容器终端
点击某个 Pod → 右侧菜单 → **Exec** → 进入容器内命令行
等价于：`kubectl exec -it <pod-name> -- /bin/bash`

### 查看资源详情
点击任何资源 → 查看 YAML 配置、事件（Events）、关联资源
等价于：`kubectl describe <resource> <name> -n <namespace>`

### 查看 CPU/内存使用
左侧 → Nodes → 点击某个节点 → 看 CPU/Memory 使用图表

---

## 注意事项

- Token 有有效期（默认 1 小时），过期后需要重新生成
- Dashboard 只显示你有权限看的资源（admin-user 有全部权限）
- 修改操作要谨慎（右上角有 + 号可以创建资源）

---

## 生产 vs 学习环境

| 维度 | 学习环境 | 生产环境 |
|------|--------|---------|
| **是否启用 Dashboard** | 启用，方便学习 | 通常**不部署**或限制访问 |
| **认证** | admin-user token（全权限） | OIDC / LDAP 集成 + RBAC 最小权限 |
| **暴露方式** | port-forward 到本地 | 不对外暴露，只能通过 VPN/bastion 访问 |
| **替代品** | - | Lens、Rancher、K9s、阿里云 ACK 控制台 |

⚠️ **生产环境警告：** Dashboard 历史上多次出现因暴露公网 + 弱权限导致整个集群被入侵挖矿的事件（如 2018 年 Tesla、2019 年多起）。生产环境**强烈建议不部署**或严格限制访问。

---

## 常见面试题

**Q1：kubectl 命令是怎么找到集群的？**

通过 `~/.kube/config` 文件，里面有：
- cluster 信息（API server 地址 + CA 证书）
- user 信息（客户端证书或 token）
- context（cluster + user 的组合）

kubectl 默认用 `current-context` 字段指定的 context。多集群时用 `kubectl config use-context` 切换。

**Q2：port-forward 的原理是什么？为什么不能在生产用？**

port-forward 在本地和 API server 之间建立一条 HTTP 隧道，再由 API server 转发到 Pod。
- 本地 → kubectl 进程 → HTTPS → API server → SPDY/WebSocket → kubelet → Pod
- 性能差（每个字节都过 API server）
- 单点（kubectl 进程死了就断）
- 生产用 Service / Ingress / Gateway 暴露服务

**Q3：Token 为什么 1 小时就过期？**

K8s ServiceAccount Token 默认 1 小时有效期（v1.24+ 由 API server 签发，可配置）。
- 安全：减少 token 泄露的影响窗口
- 自动轮换：长期运行的 Pod 用 projected volume 自动获取新 token

---

## Troubleshooting

### 现象 1：浏览器打开 `https://192.168.64.7:8443` 不响应

```bash
# 1. 检查 port-forward 进程是否还在
ps aux | grep port-forward

# 2. 检查 Dashboard Pod 是否 Running
kubectl get pods -n kubernetes-dashboard

# 3. 检查防火墙（macOS 通常不需要）
```

### 现象 2：浏览器报"不安全的证书"

```
这是正常的，Dashboard 用的是自签证书。
Chrome: 在空白处输入 thisisunsafe
Safari: 点"显示详细信息" → "访问此网站"
```

### 现象 3：Token 提示无效

```bash
# 重新生成
kubectl create token admin-user -n kubernetes-dashboard

# 如果 admin-user 不存在，需要先创建 ServiceAccount + ClusterRoleBinding
# 参考 Dashboard 官方安装文档
```

---

## 导航

⬅️ 上一篇：[02 集群资源全景解读](02-k8s-resources-and-cluster-overview.md)
➡️ 下一篇：[04 网络与服务暴露](04-k8s-networking-and-service-types.md)

📚 相关文档：
- [16 集群组件全景图](16-cluster-components-overview.md) — Dashboard 在监控可观测层
- [13 Kiali 可观测性](13-kiali-and-observability.md) — Istio 网格的可视化面板

