# Istio 高级流量管理：灰度发布实战

> **适用阶段**：高级
> **前置知识**：[10 Istio 服务网格](10-istio-service-mesh.md)、[11 CRD 与服务网格架构](11-crd-and-service-mesh-architecture.md)
> **学习目标**：理解灰度发布原理；能用 DestinationRule 定义版本子集；能用 VirtualService 按权重分配流量；掌握灰度发布流程与回滚
> **预计阅读**：30 分钟

> 多版本共存、按权重分配流量、零停机发布与回滚。

---

## 一、灰度发布是什么

### 传统发布 vs 灰度发布

```
传统发布（全量替换）：
  v1（旧版本）→ 全部下线 → v2（新版本）上线
  风险：v2 有 bug，所有用户立刻受影响

灰度发布（渐进式）：
  v1（90% 流量）+ v2（10% 流量）同时运行
  → 先让 10% 用户试用 v2
  → 没问题再逐步增加：20% → 50% → 100%
  → 有问题立刻回滚到 100% v1
```

### 灰度发布的其他叫法

```
灰度发布  = Canary Release = 金丝雀发布
流量染色  = 按版本/用户/请求头分配流量
A/B 测试   = 按条件分配流量做对比
```

---

## 二、Istio 灰度发布架构

```
客户端请求
    ↓
Istio Gateway
    ↓
VirtualService（路由规则）
    ↓
按权重分配：
  80% 流量 → subset v1
  20% 流量 → subset v2
    ↓
DestinationRule（版本定义）
  告诉 Envoy：version=v1 的 Pod = v1 子集
             version=v2 的 Pod = v2 子集
    ↓
同一个 Service（grpc-user-service）后面有两批 Pod：
  Pod 标签 version=v1  ← 旧版本
  Pod 标签 version=v2  ← 新版本
```

### 三个核心资源

| 资源 | 作用 |
|------|------|
| **Deployment v1 + v2** | 两个版本同时运行，共享同一个 Service |
| **DestinationRule** | 定义版本子集（subset），按 Pod 标签分组 |
| **VirtualService** | 定义流量分配规则（按权重路由到不同 subset） |

---

## 三、实战步骤

### 3.1 准备 v2 版本镜像

```bash
# 创建 v2 分支，改代码
git checkout -b v2
# 修改 server/main.go: "Alice" → "Alice-v2"

# 构建并推送 v2 镜像
docker build -t ethandeng139/grpc-user-service:v2.1.0 .
docker push ethandeng139/grpc-user-service:v2.1.0
```

### 3.2 给 v1 打版本标签

v1 Deployment 的 Pod 需要加上 `version: v1` 标签：

```bash
kubectl patch deployment grpc-user-service --type=json \
  -p='[{"op":"add","path":"/spec/template/metadata/labels/version","value":"v1"}]'
```

**注意：** Deployment 的 `spec.selector` 是不可变的，只能改 Pod 模板标签。

### 3.3 部署 v2 Deployment

```yaml
# canary-v2-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grpc-user-service-v2          # ← 名字不同于 v1
  labels:
    app.kubernetes.io/name: grpc-user-service
    version: v2                        # ← 标记 v2
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: grpc-user-service
      app.kubernetes.io/instance: grpc-user-service
      version: v2
  template:
    metadata:
      labels:
        app.kubernetes.io/name: grpc-user-service     # ← 和 v1 一样！
        app.kubernetes.io/instance: grpc-user-service  # ← 和 v1 一样！
        version: v2                                    # ← 区分版本
    spec:
      containers:
      - name: grpc-user-service
        image: ethandeng139/grpc-user-service:v2.1.0
        ports:
        - name: grpc
          containerPort: 50051
```

**关键设计：**
- `app.kubernetes.io/name` 和 `instance` 跟 v1 完全一样
- 原因：Service 的 selector 用这两个标签找 Pod
- v1 和 v2 的 Pod 都匹配 → 都在同一个 Service 后面
- 用 `version` 标签区分不同版本

```
Service grpc-user-service
  selector: app=name, instance=grpc-user-service
    ↓ 匹配到 3 个 Pod：
    Pod A (version=v1)
    Pod B (version=v1)
    Pod C (version=v2)
```

### 3.4 创建 DestinationRule（版本子集）

```yaml
# canary-destinationrule.yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: grpc-user-service-dr
spec:
  host: grpc-user-service              # 针对哪个 Service
  subsets:                             # 定义子集
  - name: v1                           # 子集名 v1
    labels:
      version: v1                      # 匹配 version=v1 的 Pod
  - name: v2                           # 子集名 v2
    labels:
      version: v2                      # 匹配 version=v2 的 Pod
```

**作用：** 告诉 Istio 怎么把 Pod 分组。

```
没有 DestinationRule：
  Istio 只知道 grpc-user-service 有 3 个 Pod
  不能区分哪个是 v1 哪个是 v2

有 DestinationRule：
  subset v1 = [Pod A, Pod B]
  subset v2 = [Pod C]
```

### 3.5 配置 VirtualService（流量分配）

```yaml
# canary-virtualservice.yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: grpc-vs
spec:
  hosts:
  - "*"
  gateways:
  - grpc-gateway
  http:
  - route:
    - destination:
        host: grpc-user-service
        subset: v1              # ← 路由到 v1 子集
      weight: 80                # ← 80% 流量
    - destination:
        host: grpc-user-service
        subset: v2              # ← 路由到 v2 子集
      weight: 20                # ← 20% 流量
```

### 3.6 部署

```bash
kubectl apply -f canary-v2-deployment.yaml
kubectl apply -f canary-destinationrule.yaml
kubectl apply -f canary-virtualservice.yaml
```

---

## 四、验证灰度效果

### 4.1 检查 Pod 版本标签

```bash
kubectl get pods -l app.kubernetes.io/name=grpc-user-service --show-labels
# 应看到 version=v1 和 version=v2 的 Pod
```

### 4.2 检查 Envoy 路由表

```bash
# 确认 VirtualService 已下发到 Envoy
istioctl proxy-config routes -n istio-system \
  $(kubectl get pods -n istio-system -l app=istio-ingressgateway \
  -o jsonpath='{.items[0].metadata.name}') -o json | grep -A5 "weight"
```

应看到：
```json
"weightedClusters": {
    "clusters": [
        {"name": "outbound|50051|v1|grpc-user-service.default.svc.cluster.local", "weight": 80},
        {"name": "outbound|50051|v2|grpc-user-service.default.svc.cluster.local", "weight": 20}
    ]
}
```

### 4.3 统计流量分配

```bash
# 发送 20 次请求，统计版本分布
for i in {1..20}; do
  SERVER_ADDR=192.168.64.8:32256 go run client/main.go 2>&1 | grep "name=" | head -1
done | sort | uniq -c
```

预期结果：
```
15 name=Alice       (v1, 75%)
 5 name=Alice-v2    (v2, 25%)
```

### 4.4 从 Pod 日志统计

```bash
echo "v1 请求数:"
kubectl logs -l version=v1 -c grpc-user-service --tail=200 | grep "GetUser:" | wc -l

echo "v2 请求数:"
kubectl logs -l version=v2 -c grpc-user-service --tail=200 | grep "GetUser:" | wc -l
```

### 4.5 Kiali 可视化

Kiali Graph 页面：
- Display 选 **Versioned app graph**
- 能看到 grpc-user-service 分成 v1 和 v2 两个节点
- 箭头上显示各自的流量比例

---

## 五、流量比例调整

### 5.1 增加灰度比例（50:50）

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: grpc-vs
spec:
  hosts: ["*"]
  gateways: ["grpc-gateway"]
  http:
  - route:
    - destination:
        host: grpc-user-service
        subset: v1
      weight: 50
    - destination:
        host: grpc-user-service
        subset: v2
      weight: 50
EOF
```

### 5.2 全量发布 v2（0:100）

```yaml
http:
- route:
  - destination:
      host: grpc-user-service
      subset: v1
    weight: 0          # ← v1 流量归零
  - destination:
      host: grpc-user-service
      subset: v2
    weight: 100        # ← v2 全量
```

### 5.3 瞬间回滚到 v1（100:0）

```yaml
http:
- route:
  - destination:
      host: grpc-user-service
      subset: v1
    weight: 100        # ← v1 全量
  - destination:
      host: grpc-user-service
      subset: v2
    weight: 0          # ← v2 流量归零
```

**回滚速度：** 只需改一个数字 + kubectl apply，几秒内生效，无需重启 Pod。

---

## 六、DestinationRule 的其他能力

DestinationRule 除了定义 subset，还能配置：

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: grpc-user-service-dr
spec:
  host: grpc-user-service
  trafficPolicy:                    # 流量策略
    loadBalancer:
      simple: LEAST_REQUEST         # 负载均衡算法
    connectionPool:
      tcp:
        maxConnections: 100         # 最大连接数
      http:
        http1MaxPendingRequests: 10 # 最大等待请求数
    outlierDetection:               # 熔断（异常检测）
      consecutive5xxErrors: 5       # 连续 5 次 5xx 错误
      interval: 30s                 # 检测间隔
      ejectionTime: 30s             # 驱逐时间
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

---

## 七、企业灰度发布流程

```
1. 开发完成 v2 代码，构建镜像
2. 部署 v2 Deployment（weight=0%，先不接流量）
3. 内部测试：手动调用 v2 Pod IP 验证
4. 开始灰度：v2=5%
   → 观察 Kiali 指标、错误率、延迟
5. 逐步增加：v2=10% → 20% → 50%
   → 每一步观察监控
6. 全量发布：v2=100%
7. 清理：删除 v1 Deployment
8. 如果任何步骤发现问题：
   → 立刻回滚：v2=0%, v1=100%
```

### 灰度发布 vs 蓝绿发布

| | 灰度发布 | 蓝绿发布 |
|---|---|---|
| 版本数 | 2 个版本同时运行 | 2 个完整环境 |
| 流量 | 按比例分配 | 切换（0%或100%） |
| 资源 | 省（只多跑几个 Pod） | 贵（双倍资源） |
| 回滚 | 改权重 | 切换流量 |
| 适用 | 渐进式验证 | 快速切换 |

---

## 八、常见问题排查

### 流量没到 v2

1. **检查 Pod 标签：**
   ```bash
   kubectl get pods --show-labels | grep version
   ```

2. **检查 DestinationRule：**
   ```bash
   kubectl get destinationrule -o yaml
   ```

3. **检查 Envoy 路由：**
   ```bash
   istioctl proxy-config routes -n istio-system <ingress-pod> -o json | grep weight
   ```

4. **检查 Envoy clusters：**
   ```bash
   istioctl proxy-config clusters -n istio-system <ingress-pod> | grep grpc-user
   # 应看到 v1 和 v2 两个 cluster
   ```

### v2 镜像没生效

```bash
# 确认 Pod 用的镜像
kubectl get pod <v2-pod> -o jsonpath='{.spec.containers[0].image}'
# 确认是 v2.1.0 而不是 v2.0.0
```

### gRPC 流量分配不准

gRPC 使用 HTTP/2 长连接。如果客户端复用连接，可能导致流量分配不均。解决：
- 每次请求用新连接
- 或在 DestinationRule 配置 `loadBalancer.simple: ROUND_ROBIN`

---

## 九、生产 vs 学习环境

| 维度 | 学习环境 | 生产环境 |
|------|--------|---------|
| **灰度比例** | 80/20 直接切 | 1% → 5% → 25% → 50% → 100% 渐进 |
| **灰度指标** | 凭感觉 | 错误率、P99 延迟、业务指标自动判定 |
| **回滚触发** | 手动 | 自动（错误率 > 1% 自动回滚） |
| **流量切分维度** | 按权重 | 按请求头（mobile/web）、按用户 ID hash |
| **DestinationRule** | 简单 subset | + 熔断 + 连接池 + 重试 |
| **观察工具** | Kiali | + Prometheus 告警 + Canary 自动化（Argo Rollouts / Flagger） |

### Argo Rollouts（生产推荐）

生产灰度不用 VirtualService 手动改 weight，用 Argo Rollouts：
- 声明式：CRD 描述灰度策略
- 自动化：分析 Prometheus 指标自动判定
- 自动回滚：失败自动回退

```yaml
# Argo Rollouts 例子
strategy:
  canary:
    steps:
    - setWeight: 5
    - pause: { duration: 10m }
    - analysis:
        templates:
        - templateName: success-rate    # 错误率 > 1% 自动回滚
    - setWeight: 25
    - pause: { duration: 10m }
    - setWeight: 50
    - pause: { duration: 10m }
```

---

## 十、常见面试题

**Q1：灰度发布、蓝绿发布、A/B 测试的区别？**

- **灰度（Canary）**：新旧版本同时运行，按比例分配流量，逐步调整。资源省，回滚快（改权重）。
- **蓝绿**：两套完整环境，瞬时切换。资源贵（双倍），回滚快（切流量）。
- **A/B 测试**：本质是灰度，但按用户属性分组（如 Android 用户看 A 版），目的是产品对比而非安全发布。

**Q2：DestinationRule 的 subset 是怎么实现的？**

通过 label selector 把同一个 Service 的 Pod 分组：
```
Service grpc-user-service 后有 3 个 Pod:
  Pod1 labels: {version: v1}
  Pod2 labels: {version: v1}
  Pod3 labels: {version: v2}

DestinationRule 定义：
  subset v1 → labels.version=v1 → 匹配 Pod1, Pod2
  subset v2 → labels.version=v2 → 匹配 Pod3

VirtualService 按权重路由到 subset
```

**Q3：为什么用 Deployment v1 + Deployment v2，而不是一个 Deployment 滚动更新？**

K8s 原生滚动更新是**线性**的：新 Pod 替换旧 Pod，无法控制流量比例（一律 round-robin）。

灰度需要**精确控制流量比例**（5% vs 95%），这只能用 Istio 在请求级别路由。两个 Deployment 共享同一个 Service（label 匹配），通过 version label 区分。

**Q4：熔断（outlierDetection）和重试（retries）有什么区别？**

- **重试**：客户端发现请求失败，立即重试。短期偶发错误用。
- **熔断**：连续多次失败后，主动剔除该 Pod（不再发请求），过段时间再试。后端持续故障用。

通常组合使用：先重试，重试还失败 → 触发熔断 → 隔离坏实例。

**Q5：改 VirtualService 权重后多久生效？**

秒级。流程：
1. kubectl apply → API server 存 etcd
2. istiod watch 到（毫秒级）
3. xDS 推送给 Envoy（秒级，gRPC stream）
4. Envoy 热更新配置（毫秒级）

总延迟通常 < 2 秒。**这就是为什么灰度回滚比 K8s 滚动更新快得多**。

---

## 十一、Troubleshooting

### 现象 1：流量全打到 v1，v2 一个请求没有

```bash
# 1. 检查 v2 Deployment 有没有 Pod
kubectl get pods -l version=v2
# 空 → v2 没部署成功

# 2. 检查 v2 Pod label 是否正确
kubectl get pods --show-labels | grep v2
# 必须有 version=v2 标签

# 3. 检查 DestinationRule subset
kubectl get destinationrule <name> -o yaml
# subset v2 的 labels 必须是 version: v2

# 4. 检查 Envoy cluster
istioctl proxy-config clusters <ingress-pod> | grep v2
# 应有 outbound|50051|v2|... 条目
```

### 现象 2：流量分配比例不准

```bash
# gRPC 长连接问题
# 1. 每次请求新建连接（client 代码改）
# 2. 或在 DestinationRule 设 LB 算法
trafficPolicy:
  loadBalancer:
    simple: LEAST_REQUEST
```

### 现象 3：改了 VirtualService 不生效

```bash
# 1. 检查配置是否正确
istioctl analyze

# 2. 看 Envoy 是否收到
istioctl proxy-config routes <ingress-pod> -o json | grep weight

# 3. 看是哪个 Gateway，VS 是否绑定对
kubectl get virtualservice <name> -o yaml | grep -A3 gateways
```

### 现象 4：v2 Pod 一直 Pending

```bash
# 1. 看 Events
kubectl describe pod <v2-pod>
# 常见：资源不够、镜像拉不下来、nodeSelector 不匹配
```

---

## 导航

⬅️ 上一篇：[13 Kiali 可观测性面板](13-kiali-and-observability.md)
➡️ 下一篇：[15 多服务微服务架构实战](15-multi-service-architecture.md)

📚 相关文档：
- [10 Istio 服务网格](10-istio-service-mesh.md) — Gateway/VirtualService 基础
- [11 CRD 与服务网格架构](11-crd-and-service-mesh-architecture.md) — 为什么 Istio 用 CRD
- [13 Kiali 可观测性](13-kiali-and-observability.md) — 在 Kiali 看灰度流量
- [15 多服务架构实战](15-multi-service-architecture.md) — 灰度的对象是多服务架构

