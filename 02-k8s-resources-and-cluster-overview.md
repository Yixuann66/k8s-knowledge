# K8s 集群资源全景解读

> **适用阶段**：初级（学习 K8s 的第一篇）
> **前置知识**：基本 Linux 命令行、了解容器是什么
> **学习目标**：看懂 `kubectl get all -A` 的全部输出；理解 Pod/Service/Deployment/DaemonSet 各是什么、关系如何；说出每个核心组件（etcd/apiserver/scheduler/controller/kubelet/kube-proxy）的职责
> **预计阅读**：25 分钟

> 本文基于 `kubectl get all -A` 输出，理解一个 K8s 集群里到底跑了什么。

---

## 一、K8s 资源类型速查

`kubectl get all -A` 展示了四类资源：

| 资源类型 | 作用 | 类比 |
|----------|------|------|
| Pod | 运行容器的最小单元 | 一个正在运行的程序 |
| Service | 为 Pod 提供稳定的网络访问入口 | 一个固定电话号码（Pod 会换，号码不变） |
| DaemonSet | 保证每个节点上跑一个 Pod | 每层楼必须有一个消防员 |
| Deployment | 保证指定数量的 Pod 始终运行 | "我要 3 个 Nginx，少一个补一个" |
| ReplicaSet | Deployment 底层的副本管理器 | Deployment 的执行者 |

它们的关系：

```
Deployment（声明：我要 2 个 Pod）
  └── ReplicaSet（实际管理：创建/删除 Pod）
        ├── Pod 1
        └── Pod 2

DaemonSet（声明：每个节点 1 个 Pod）
  ├── Node 1 → Pod A
  ├── Node 2 → Pod B
  └── Node 3 → Pod C
```

---

## 二、命名空间（Namespace）

集群通过命名空间隔离不同用途的资源：

```
集群
├── kube-system        ← K8s 核心组件
├── calico-system      ← Calico 网络插件
├── calico-apiserver   ← Calico API 服务
├── tigera-operator    ← Calico 安装管理器
├── kube-public        ← 公开资源
└── default            ← 你的应用（目前为空）
```

---

## 三、kube-system 命名空间（K8s 核心组件）

### Pod 列表

| Pod | 数量 | 作用 |
|-----|------|------|
| etcd-k8s-master | 1 | 集群的数据库，存所有状态数据 |
| kube-apiserver-k8s-master | 1 | 集群的入口，所有操作的唯一通道 |
| kube-controller-manager-k8s-master | 1 | 控制器的大管家，运行多个控制器 |
| kube-scheduler-k8s-master | 1 | 调度器，决定 Pod 跑在哪个节点 |
| coredns | 2 | 集群内 DNS 服务 |
| kube-proxy | 1（每节点） | 维护 Service 的网络转发规则 |

### 各组件详解

#### etcd

```
作用：分布式键值数据库，存集群的所有数据
  - 有哪些节点
  - 有哪些 Pod、Deployment、Service
  - 它们的状态是什么
  - 配置信息、密钥等

类比：公司的档案室，所有信息都存在这里

特点：
  - 所有数据都存在 etcd 里，API Server 只是 etcd 的"前台"
  - etcd 挂了 = 整个集群瘫痪
  - 生产环境通常部署 3-5 个 etcd 实例做高可用
  - 我们的学习环境只有 1 个（在 master 上）
```

#### kube-apiserver

```
作用：集群的统一入口，所有组件和用户都通过它交互

类比：公司前台，所有请求都经过它

通信路径：
  kubectl → API Server → etcd（读写数据）
  kubelet → API Server（接收指令）
  scheduler → API Server（写入调度结果）
  controller → API Server（监控状态变化）

特点：
  - 唯一直接访问 etcd 的组件
  - 提供 REST API（HTTPS）
  - 负责认证、授权、准入控制
```

#### kube-controller-manager

```
作用：运行多个控制器，每个控制器负责一种资源的调谐

类比：公司各部门经理，每人负责一个领域

包含的控制器：
  - Deployment Controller  → 维护 Pod 副本数
  - ReplicaSet Controller  → 管理副本
  - Node Controller        → 监控节点状态
  - Service Account Controller → 管理服务账号
  - ...等 30+ 个控制器

工作方式：
  1. 监控：通过 API Server 监控资源状态
  2. 对比：当前状态 vs 期望状态
  3. 调谐：如果不一致，执行操作使其一致
```

#### kube-scheduler

```
作用：决定新创建的 Pod 应该跑在哪个节点上

类比：人事部，决定新员工去哪个部门

调度过程：
  1. 过滤：排除不满足条件的节点（资源不够、有污点等）
  2. 打分：对剩下的节点打分（资源多的分数高、亲和性等）
  3. 绑定：把 Pod 绑定到分数最高的节点

注意：Scheduler 只做决定，实际启动 Pod 的是 kubelet
```

#### coredns

```
作用：集群内部的 DNS 服务器

类比：公司的内部通讯录

功能：
  - 把 Service 名解析为 IP
  - 例如：my-service.default.svc.cluster.local → 10.96.0.100

为什么需要 2 个：
  - Deployment 设了 2 个副本
  - 保证高可用，一个挂了另一个还在
```

#### kube-proxy

```
作用：在每个节点上维护 Service 的网络转发规则

类比：每个楼层的前台接线员，负责把电话转到正确的分机

工作方式（DaemonSet，每节点一个）：
  1. 监听 API Server 的 Service 和 Endpoint 变化
  2. 在本节点配置 iptables/IPVS 规则
  3. 当请求到达时，转发到正确的 Pod

例如：
  访问 Service IP 10.96.0.1:443
  → kube-proxy 的规则把流量转发到
  → 实际的 Pod IP 192.168.1.5:443
```

### Service 列表

| Service | Cluster IP | 端口 | 作用 |
|---------|-----------|------|------|
| kubernetes | 10.96.0.1 | 443 | API Server 的内部地址 |
| kube-dns | 10.96.0.10 | 53(UDP/TCP), 9153 | CoreDNS 的内部地址 |

### DaemonSet 列表

| DaemonSet | 作用 |
|-----------|------|
| kube-proxy | 每个节点一个，维护网络转发规则 |

### Deployment 列表

| Deployment | 副本数 | 作用 |
|------------|--------|------|
| coredns | 2 | DNS 服务（2 个副本高可用） |

---

## 四、calico-system 命名空间（Calico 网络插件）

### Pod 列表

| Pod | 作用 |
|-----|------|
| calico-node | 每个节点上的网络代理，配置路由和 iptables |
| calico-typha | 中继服务器，减轻 etcd 连接压力 |
| calico-kube-controllers | 监听 K8s 事件，同步网络配置 |
| csi-node-driver | CSI 存储驱动接口 |

### Service 列表

| Service | 作用 |
|---------|------|
| calico-typha | typha 的内部通信地址 |
| calico-kube-controllers-metrics | 控制器的监控指标 |

---

## 五、tigera-operator 命名空间

| 资源 | 作用 |
|------|------|
| tigera-operator (Deployment) | Calico 的安装管理器，负责安装和升级 Calico 组件 |

---

## 六、calico-apiserver 命名空间

| 资源 | 作用 |
|------|------|
| calico-apiserver (Deployment, 2副本) | 提供 Calico 的 API 接口 |

---

## 七、default 命名空间

目前为空。你以后部署的应用都会默认放在这里。

---

## 八、K8s 组件通信全景图

```
                    用户（kubectl）
                         │
                         ▼
                  ┌──────────────┐
                  │ API Server    │ ← 集群唯一入口
                  │  10.96.0.1    │
                  └──────┬───────┘
                         │
            ┌────────────┼────────────────┐
            │            │                │
            ▼            ▼                ▼
     ┌────────────┐ ┌──────────┐  ┌──────────────┐
     │ Scheduler  │ │Controller│  │    etcd       │
     │ (调度)      │ │ Manager  │  │  (数据库)     │
     └────────────┘ │(控制)    │  └──────────────┘
                    └──────────┘
                         │
              ┌──────────┼──────────┐
              ▼          ▼          ▼
         ┌────────┐ ┌────────┐ ┌────────┐
         │ Node1  │ │ Node2  │ │ Node3  │
         │kubelet │ │kubelet │ │kubelet │
         │kube-   │ │kube-   │ │kube-   │
         │proxy   │ │proxy   │ │proxy   │
         │calico- │ │calico- │ │calico- │
         │node    │ │node    │ │node    │
         └────────┘ └────────┘ └────────┘
```

每个节点上运行的组件：
- **kubelet**：接收 API Server 指令，管理本节点的 Pod
- **kube-proxy**：维护本节点的网络转发规则
- **calico-node**：配置本节点的网络路由

---

## 九、数据流示例：创建一个 Nginx Deployment

```
1. 用户执行 kubectl create deployment nginx --image=nginx
   ↓
2. kubectl 把请求发给 API Server（HTTPS）
   ↓
3. API Server 验证身份、权限，把数据写入 etcd
   ↓
4. Controller Manager 监测到新 Deployment，创建 ReplicaSet
   ↓
5. ReplicaSet 创建 Pod（状态：Pending，还没分配节点）
   ↓
6. Scheduler 监测到未调度的 Pod
   → 过滤：排除不满足条件的节点
   → 打分：选择最合适的节点
   → 绑定：把 Pod 绑定到该节点
   ↓
7. 目标节点的 kubelet 监测到有 Pod 分配给自己
   → 拉取镜像
   → 创建容器
   → 启动容器
   ↓
8. kube-proxy 监测到新 Pod，更新网络规则
   ↓
9. Pod 变为 Running
```

---

## 十、生产 vs 学习环境

| 维度 | 学习环境（你的集群） | 生产环境（企业集群） |
|------|-------------------|-------------------|
| **Master 节点** | 1 个（单点） | 3 个（高可用，etcd 多副本） |
| **etcd** | 1 个实例 | 3-5 个实例，定期备份到 S3/OSS |
| **控制面组件** | 全部在 master 节点上 | 可独立部署到专用控制面节点 |
| **认证授权** | admin 证书全权限 | OIDC + RBAC 最小权限 |
| **CNI** | Calico | Calico/Cilium（支持 NetworkPolicy） |
| **节点数** | 3 个 | 几十到几千个 |
| **监控** | 无 / Metrics Server | Prometheus + Grafana + AlertManager |

⚠️ **关键差异：** 学习环境 etcd 是单点的，etcd 挂了整个集群就废了。生产环境必须多副本 + 定期备份。

---

## 十一、常见面试题

**Q1：etcd 挂了会怎样？为什么生产环境要多个 etcd？**

etcd 是集群唯一的持久化存储。挂了之后：
- 已运行的 Pod 不会立刻受影响（kubelet 已经在本地缓存了 Pod 配置）
- 但无法创建/修改/删除任何资源
- 重启 kubelet 后 Pod 可能丢失（因为读不到期望状态）
- 多副本 etcd 用 Raft 协议保证一致性，容忍少数节点故障

**Q2：kube-apiserver 为什么是唯一访问 etcd 的组件？**

设计上的"单一数据入口"原则：
- 集中处理认证、授权、准入控制（Admission Webhook）
- 保证数据一致性（多个组件直接写 etcd 会冲突）
- 提供统一的 REST API + watch 机制

scheduler / controller / kubelet 都通过 apiserver 的 watch 接口感知变化，而不是直接读 etcd。

**Q3：kube-scheduler 只决定节点，不实际启动 Pod，为什么？**

职责分离：
- scheduler 是控制面组件，运行在 master
- kubelet 是节点上的代理，跟容器运行时（containerd）通信
- 如果 scheduler 直接启动容器，需要它知道每个节点的容器运行时，扩展性差
- 通过 apiserver 中转：scheduler 写"绑定关系"到 etcd → kubelet watch 到 → kubelet 启动容器

**Q4：Deployment、ReplicaSet、Pod 三层关系是什么？为什么要有三层？**

- **Pod** = 实际运行的容器实例
- **ReplicaSet** = 管理同一批 Pod 副本数（label selector + 副本数）
- **Deployment** = 管理 ReplicaSet 的版本（滚动更新时创建新 RS，保留旧 RS 用于回滚）

三层是为了**版本管理**：Deployment 升级时新建 RS（v2），逐步缩减旧 RS（v1）。回滚就是反向操作。如果只有 RS 没有 Deployment，每次升级就要手动管理新旧副本切换。

---

## 十二、Troubleshooting 排查指南

### 现象 1：`kubectl get all` 显示某 Pod 一直 Pending

```bash
# 1. 看 Pod 详情，关注 Events 部分
kubectl describe pod <pod-name>

# 常见原因：
# - FailedScheduling: 节点资源不够 → 加节点或减少副本
# - FailedScheduling: node(s) had taints → 加 tolerations 或去掉污点
# - ImagePullBackOff: 镜像拉不下来 → 检查镜像名、密钥
```

### 现象 2：apiserver 不可达（`The connection to the server was refused`）

```bash
# 1. 检查 master 节点上 apiserver 是否运行
ssh 192.168.64.7
sudo crictl ps | grep kube-apiserver

# 2. 检查 etcd 是否健康
sudo crictl ps | grep etcd

# 3. 检查 kubeconfig
kubectl config view --minify
```

### 现象 3：CoreDNS 解析失败（服务名找不到）

```bash
# 1. 看 CoreDNS Pod 是否 Running
kubectl get pods -n kube-system -l k8s-app=kube-dns

# 2. 进 Pod 测 DNS
kubectl exec -it <any-pod> -- nslookup kubernetes.default

# 3. 看 CoreDNS 日志
kubectl logs -n kube-system <coredns-pod>
```

---

## 导航

⬅️ 上一篇：[01 学习路线图](01-learning-path.md)
➡️ 下一篇：[03 Kubernetes Dashboard 使用指南](03-kubernetes-dashboard-guide.md)

📚 相关文档：
- [04 网络与服务暴露](04-k8s-networking-and-service-types.md) — Service/Ingress 深入
- [12 核心概念深入](12-k8s-core-concepts-in-depth.md) — ConfigMap/Secret/HPA
- [16 集群组件全景图](16-cluster-components-overview.md) — 三层架构视角

