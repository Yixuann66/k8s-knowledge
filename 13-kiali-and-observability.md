# Kiali 可观测性面板详解

> **适用阶段**：高级
> **前置知识**：[10 Istio 服务网格](10-istio-service-mesh.md)、[15 多服务架构实战](15-multi-service-architecture.md)
> **学习目标**：理解可观测性三层（Metrics/Traces/Logs）；能用 Kiali 看清服务拓扑、流量、健康；会用 Jaeger 追踪跨服务调用
> **预计阅读**：20 分钟

> 通过 Kiali 看清微服务调用关系、健康状况、流量分布。

---

## 一、Kiali 是什么

Kiali 是 Istio 服务网格的可视化工具，基于 Prometheus 采集的指标数据，展示：
- 服务拓扑图（谁调谁）
- 实时流量（每秒请求数、错误率）
- 延迟分布（P50/P90/P99）
- 调用链追踪（一个请求经过哪些服务）

**依赖关系：**

```
Envoy sidecar → 上报指标 → Prometheus（存储）→ Kiali（展示）
                                ↓
                          Jaeger（追踪）
```

---

## 二、安装监控组件

```bash
# 下载 addon YAML（直接从 GitHub raw）
mkdir -p ~/istio-addons && cd ~/istio-addons
curl -L -o kiali.yaml https://raw.githubusercontent.com/istio/istio/1.30.1/samples/addons/kiali.yaml
curl -L -o jaeger.yaml https://raw.githubusercontent.com/istio/istio/1.30.1/samples/addons/jaeger.yaml
curl -L -o prometheus.yaml https://raw.githubusercontent.com/istio/istio/1.30.1/samples/addons/prometheus.yaml

# 安装
kubectl apply -f prometheus.yaml    # 先装 Prometheus（数据源）
kubectl apply -f kiali.yaml         # 再装 Kiali
kubectl apply -f jaeger.yaml        # 再装 Jaeger

# 打开面板
istioctl dashboard kiali
```

---

## 三、Kiali 五大核心功能

### 3.1 Graph（拓扑图）— 最重要

左侧菜单 → **Graph**

```
┌──────────────┐         ┌──────────────┐
│  unknown     │────────→│ grpc-user    │
│  (外部流量)   │         │  -service    │
└──────────────┘         └──────┬───────┘
                                  │
                                  ▼
                         ┌──────────────┐
                         │ grpc-order   │
                         │  -service    │
                         └──────────────┘
```

| 元素 | 含义 |
|------|------|
| 节点 | 服务 |
| 箭头 | 流量方向 |
| 颜色 | 健康状态（绿=正常，红=错误） |
| 粗细 | 流量大小 |
| 数字 | 请求数、错误率、延迟 |

### 3.2 Applications / Services / Workloads

三个维度看服务：

| 维度 | 看什么 | 对应 K8s 资源 |
|------|--------|--------------|
| Applications | 按应用分组 | 一组相关的 Service+Deployment |
| Services | 按网络入口 | Service |
| Workloads | 按 Pod/Deployment | Deployment |

每个能看到：
- 健康状态（绿灯/红灯）
- 请求数（RPS）
- 错误率
- 延迟（P50/P90/P99）
- 入站/出站流量

### 3.3 Istio Config

管理所有 Istio 资源：
- Gateway
- VirtualService
- DestinationRule
- PeerAuthentication

可以直接在界面编辑 YAML，不用敲 kubectl。

### 3.4 Metrics（指标详情）

点某个服务 → Metrics 标签：

- Request Volume（请求量随时间变化）
- Request Duration（响应时间分布）
- Request Size / Response Size
- TCP 连接数

### 3.5 Traces（调用链）

点某个服务 → Traces 标签：

```
请求进入 user-service
  → user-service 内部处理 X ms
  → 调用 order-service Y ms
  → order-service 返回
  → user-service 拼装响应
总耗时 = X + Y + ...
```

数据来自 Jaeger。

---

## 四、实际操作流程

### 4.1 产生流量

```bash
# 持续产生请求
cd ~/Desktop/nothingFile/my-grpc-app
for i in {1..10}; do SERVER_ADDR=192.168.64.8:32256 go run client/main.go; sleep 1; done
```

### 4.2 看拓扑图

1. Kiali 左侧 Graph
2. Namespace 选 default
3. 等几秒看到节点和箭头

### 4.3 看具体指标

1. 点 grpc-user-service 节点
2. 右侧弹详情面板
3. 看 RPS、错误率、延迟

### 4.4 看调用链

1. Applications → grpc-user-service
2. Traces 标签
3. 点一条 trace 看完整链路

---

## 五、可观测性的三层价值

```
第一层：看得见（Metrics 指标）
  → 有多少请求？成功率多少？延迟多少？
  → Prometheus + Kiali Graph

第二层：看得清（Traces 追踪）
  → 一个请求经过了哪些服务？每段耗时？
  → Jaeger + Kiali Traces

第三层：看得懂（Logs 日志）
  → 具体发生了什么？错误详情？
  → 应用日志（kubectl logs）

企业级可观测性 = Metrics + Traces + Logs
```

---

## 六、生产 vs 学习环境

| 维度 | 学习环境 | 生产环境 |
|------|--------|---------|
| **Prometheus** | istioctl addon（单实例） | 独立集群（高可用 + 长期存储 Thanos） |
| **Kiali** | 单实例 | 多副本 + RBAC |
| **Jaeger** | addon（all-in-one） | 分布式 Jaeger / Tempo + ES 后端 |
| **日志** | kubectl logs | ELK / Loki + Promtail + Grafana |
| **告警** | 无 | AlertManager + PagerDuty/钉钉 |
| **数据保留** | 几天 | 30-90 天（合规要求） |

### 三大支柱的对比

| 维度 | Metrics（指标） | Traces（追踪） | Logs（日志） |
|------|---------------|--------------|-----------|
| **数据特征** | 数值聚合 | 树状调用链 | 文本事件 |
| **存储成本** | 低 | 中 | 高 |
| **查询速度** | 快 | 中 | 慢 |
| **典型工具** | Prometheus | Jaeger / Tempo | ELK / Loki |
| **回答什么** | "多少、多慢" | "经过谁、卡在哪" | "发生了什么" |
| **采样** | 全采 | 1-10% 采样 | 全采或按级别 |

**经验：** 90% 的问题用 Metrics 发现 + Traces 定位 + Logs 验证假设。三者缺一不可。

---

## 七、常见面试题

**Q1：Metrics、Traces、Logs 有什么区别？什么时候用哪个？**

- Metrics：聚合数值（QPS、延迟、错误率）→ 监控告警、容量规划
- Traces：单次请求的完整调用链 → 排查慢请求、跨服务故障
- Logs：离散事件 → 业务逻辑、错误详情

排查流程：Metrics 告警 → Traces 找慢请求 → Logs 看错误堆栈。

**Q2：为什么 Jaeger 要采样？不采样行吗？**

- 不采样：每个请求都上报 trace，QPS 高时 storage 扛不住
- 采样 1%：通常够定位问题（错误请求通常集中）
- Istio 默认 1% 采样，可在 Telemetry CR 调整

生产建议：错误请求 100% 采样（强制），正常请求 1% 采样。

**Q3：Envoy 怎么知道上报到哪个 Prometheus？**

Envoy 暴露 `/stats/prometheus` 端点（15020 端口），Prometheus 通过 ServiceMonitor 自动发现并抓取。流程：
1. Envoy 实时累计指标
2. Prometheus 定期（默认 15s）拉取
3. Kiali 查 Prometheus API 展示

**Q4：分布式追踪的 trace_id 是怎么传递的？**

通过 HTTP header / gRPC metadata：
- `x-request-id`：Istio 标准
- `x-b3-traceid`：Zipkin 标准（Jaeger 兼容）
- `traceparent`：W3C 标准（新版）

Envoy 在请求入口生成 trace_id，下游 Envoy 沿用，业务代码无需关心（除非要透传业务自己的 trace）。

**Q5：Kiali 没有 Graph 显示，怎么办？**

通常是因为没有流量。Kiali 基于实际请求指标画图，不是基于配置：
1. 产生流量（多跑几次 client）
2. 等 1 分钟（Prometheus 采集周期）
3. Kiali Graph 时间范围选最近 5 分钟

---

## 八、Troubleshooting

### 现象 1：Kiali Graph 空白

```bash
# 1. 确认有流量
for i in {1..20}; do SERVER_ADDR=192.168.64.8:32256 go run client/main.go; done

# 2. 确认 Prometheus 有数据
# 浏览器打开 Prometheus UI（istioctl dashboard prometheus）
# 查询：istio_requests_total

# 3. Kiali Graph 设置：
#    - Namespace: default
#    - 时间范围: Last 5m（不要太长，太长反而看不到细节）
#    - Display: 选 Versioned app graph
```

### 现象 2：Jaeger 看不到 trace

```bash
# 1. 采样率太低（默认 1%），多跑几次
# 2. 检查 sidecar 是否注入
kubectl get pods --show-labels | grep istio-injection
# 3. 检查业务代码是否透传 trace header（HTTP/gRPC client）
```

### 现象 3：Prometheus 占用太多内存

```bash
# addon 版 Prometheus 默认保留 15 天，存储在 emptyDir
# 生产替换为独立 Prometheus + 持久化存储
# 1. 看 Prometheus 内存
kubectl top pod -n istio-system -l app=prometheus

# 2. 缩短保留时间（学习环境）
# 修改 prometheus.yaml 的 retention
```

### 现象 4：`istioctl dashboard kiali` 打不开

```bash
# 1. 检查 Kiali Pod
kubectl get pods -n istio-system -l app=kiali

# 2. 手动 port-forward
kubectl port-forward -n istio-system svc/kiali 20001:20001

# 3. 浏览器打开 http://localhost:20001
```

---

## 导航

⬅️ 上一篇：[12 K8s 核心概念深入](12-k8s-core-concepts-in-depth.md)
➡️ 下一篇：[14 Istio 流量管理：灰度发布实战](14-istio-traffic-management.md)

📚 相关文档：
- [10 Istio 服务网格](10-istio-service-mesh.md) — Kiali 依赖 Istio
- [14 Istio 流量管理](14-istio-traffic-management.md) — 在 Kiali 看灰度流量
- [15 多服务架构实战](15-multi-service-architecture.md) — 多服务调用链
- [16 集群组件全景图](16-cluster-components-overview.md) — 可观测层的位置

