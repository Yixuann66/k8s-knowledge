# Istio 容错机制：超时、重试、熔断

> **适用阶段**：高级（学完 14 流量管理后进阶）
> **前置知识**：[14 Istio 流量管理](14-istio-traffic-management.md)、[15 多服务架构](15-multi-service-architecture.md)
> **学习目标**：掌握超时/重试/熔断三大容错机制；理解连接池熔断 vs 异常检测熔断；能用 Istio 配置实现系统容错；理解雪崩效应与防雪崩
> **预计阅读**：30 分钟

---

## 一、为什么需要容错机制

### 雪崩效应（Cascading Failure）

```
没有容错机制：
  order-service 挂了
    ↓
  user-service 调用失败，请求线程被占满（等超时）
    ↓
  user-service 也挂了
    ↓
  整个系统雪崩

有容错机制：
  order-service 挂了
    ↓
  Istio 自动重试 3 次（可能恰好恢复了）
    ↓
  还是失败 → 熔断，停止转发 30 秒
    ↓
  user-service 立刻收到错误（不等超时）
    ↓
  user-service 走降级逻辑
    ↓
  order-service 有时间恢复
```

### 三大容错机制

| 机制 | 解决什么 | 配置位置 |
|------|---------|---------|
| **超时（Timeout）** | 防止慢调用拖垮系统 | VirtualService |
| **重试（Retry）** | 处理偶发失败 | VirtualService |
| **熔断（Circuit Breaking）** | 防止故障扩散 | DestinationRule |

---

## 二、超时（Timeout）

### 2.1 配置

```yaml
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
      weight: 100
    timeout: 5s              # ← 整个请求最多 5 秒
```

### 2.2 超时的层级

```
timeout: 5s 是端到端的，包含：
  Gateway → user-service（耗时 A）
  user-service → order-service（耗时 B）
  业务处理（耗时 C）
  
A + B + C > 5s → 直接返回 504 Gateway Timeout
```

### 2.3 超时配置建议

```
短链路（2-3 个服务）：3-5s
长链路（5+ 个服务）：10-30s
数据库调用：1-3s
外部 API：30-60s

原则：越靠近用户的服务，超时越长（给后端留时间）
```

---

## 三、重试（Retry）

### 3.1 配置

```yaml
http:
- route:
  - destination: ...
  timeout: 5s
  retries:
    attempts: 3                                    # 最多重试 3 次（含首次）
    perTryTimeout: 2s                              # 每次尝试最多 2 秒
    retryOn: connect-failure,refused-stream,unavailable,cancelled,retriable-status-codes
```

### 3.2 retryOn 各条件的含义

| 条件 | 含义 | 重试？ |
|------|------|--------|
| `connect-failure` | 连接失败（服务没起来） | ✓ |
| `refused-stream` | 流被拒绝 | ✓ |
| `unavailable` | 服务不可用（gRPC 14） | ✓ |
| `cancelled` | 调用被取消（gRPC 1） | ✓ |
| `retriable-status-codes` | 可重试的状态码（5xx） | ✓ |
| `5xx` | HTTP 5xx 错误 | ✓ |
| `gateway-error` | 502/503/504 | ✓ |
| `reset` | 连接被重置 | ✓ |

### 3.3 不应该重试的情况

```
✗ NotFound（404）→ 重试也没用
✗ InvalidArgument（参数错误）→ 重试也没用
✗ PermissionDenied（无权限）→ 重试也没用
✗ 写操作（POST/PUT/DELETE）→ 可能导致重复写入

只对幂等的读操作重试！
```

### 3.4 重试次数建议

```
偶发抖动场景：attempts: 3
不可靠网络：attempts: 5（不要太多，避免雪崩）
perTryTimeout：必须 < timeout

attempts × perTryTimeout ≤ timeout
例子：3 × 2s = 6s > timeout 5s → 第三次会被 timeout 截断
```

---

## 四、熔断（Circuit Breaking）

熔断有两种触发机制：**连接池熔断（主动）** 和 **异常检测熔断（被动）**。

### 4.1 连接池熔断（主动）

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: grpc-user-service-dr
spec:
  host: grpc-user-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 10              # 最多 10 个并发连接
      http:
        http1MaxPendingRequests: 1      # 最多 1 个等待中的请求
        maxRequestsPerConnection: 1     # 每个连接只处理 1 个请求
        maxRequests: 100                # 最多 100 个并发请求
        maxRetries: 3                   # 最多 3 个重试
```

**触发条件：**
```
并发连接 > maxConnections → 新请求 503
排队请求 > maxPendingRequests → 新请求 503
```

### 4.2 异常检测熔断（被动 outlier detection）

```yaml
    outlierDetection:
      consecutive5xxErrors: 3           # 连续 3 次 5xx → 标记异常
      interval: 10s                     # 每 10 秒检测一次
      baseEjectionTime: 30s            # 被熔断后隔离 30 秒
      maxEjectionPercent: 100          # 最多熔断 100% 的实例
```

**工作流程：**

```
正常状态（CLOSED）：
  Envoy 正常转发流量到所有 Pod

检测到异常（OPEN）：
  某个 Pod 连续 3 次 5xx
    ↓
  Envoy 把这个 Pod 标记为异常
    ↓
  30 秒内不转发流量给它（隔离）
    ↓
  流量只转发给健康的 Pod

恢复测试（HALF-OPEN）：
  30 秒后，Envoy 放少量流量到被熔断的 Pod
    ↓
  成功？→ 恢复正常
  失败？→ 再熔断 30 秒
```

### 4.3 两种熔断的区别

| | 连接池熔断 | 异常检测熔断 |
|---|----------|------------|
| **触发** | 连接数/请求数超限 | 连续 5xx 错误 |
| **对象** | 整个服务（所有 Pod） | 单个异常 Pod |
| **行为** | 直接拒绝新请求（503） | 隔离异常 Pod，转发给健康的 |
| **目的** | 保护服务端不被压垮 | 保护客户端不被拖累 |
| **类比** | 餐厅满座不接客 | 把闹事的客人请出去 |

---

## 五、完整配置示例

```yaml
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
      weight: 100
    timeout: 5s
    retries:
      attempts: 3
      perTryTimeout: 2s
      retryOn: connect-failure,refused-stream,unavailable,cancelled
---
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: grpc-user-service-dr
spec:
  host: grpc-user-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 10
      http:
        http1MaxPendingRequests: 1
        maxRequestsPerConnection: 1
    outlierDetection:
      consecutive5xxErrors: 3
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 100
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

---

## 六、完整容错流程

```
请求进入
    ↓
Envoy 检查连接池
    └ 满了？→ 503（连接池熔断）
    ↓ 没满
转发到 Pod
    ↓
第 1 次尝试（perTryTimeout: 2s）
    └ 失败？
        └ 是 5xx？→ 记录异常
        └ 是 connect-failure？→ 重试
    ↓
第 2 次尝试
    ↓
第 3 次尝试
    ↓
还是失败 → 返回错误
（整个过程受 timeout: 5s 限制）

后台：
  Pod 连续 3 次 5xx
    → 被标记异常
    → 30 秒内不转发流量
    → 给它恢复时间
```

---

## 七、验证配置生效

### 7.1 检查 Envoy 路由表（超时 + 重试）

```bash
istioctl proxy-config routes -n istio-system \
  $(kubectl get pods -n istio-system -l app=istio-ingressgateway \
  -o jsonpath='{.items[0].metadata.name}') -o json | grep -A5 "weight"
```

应看到 weight + retryPolicy + timeout。

### 7.2 检查 Envoy 集群配置（熔断）

```bash
istioctl proxy-config clusters -n istio-system \
  $(kubectl get pods -n istio-system -l app=istio-ingressgateway \
  -o jsonpath='{.items[0].metadata.name}') \
  --fqdn grpc-user-service.default.svc.cluster.local -o json | \
  python3 -c "import json,sys; [print(json.dumps({k:c.get(k) for k in ['circuitBreakers','outlierDetection']},indent=2)) for c in json.load(sys.stdin)]"
```

应看到 `maxConnections: 10` 和 `consecutive5xx: 3`。

### 7.3 验证重试（模拟故障）

```bash
# 把 order-service 缩到 0
kubectl scale deployment grpc-order-service --replicas=0

# 调用 user-service
SERVER_ADDR=192.168.64.8:32256 go run client/main.go

# 预期：GetUser(1) 返回 Alice 但 Orders: (none)
# 因为 user-service 的代码做了优雅降级
```

---

## 八、生产 vs 学习环境

| 维度 | 学习环境 | 生产环境 |
|------|--------|---------|
| **超时** | 5s | 按服务分级（核心 2s，边缘 30s） |
| **重试次数** | 3 | 2-3（太多会放大流量） |
| **熔断检测间隔** | 10s | 5-10s |
| **隔离时间** | 30s | 30-60s |
| **maxEjectionPercent** | 100% | 50%（至少留一半） |
| **重试策略** | 全部重试 | 只对幂等操作重试 |
| **降级逻辑** | 应用代码 | 应用代码 + 兜底缓存 |

### 生产环境的坑

```
坑1：重试风暴
  客户端重试 + Envoy 重试 + 服务端重试 = 请求放大 27 倍
  解决：只在最外层重试，内部不重试

坑2：熔断太敏感
  偶发抖动就熔断 → 服务频繁被隔离
  解决：consecutive5xx 设大一点（5-10 次）

坑3：超时配置不当
  外层超时 < 内层超时 → 外层先超时，内层还在跑
  解决：外层 timeout > 内层 timeout + retries × perTryTimeout
```

---

## 九、常见面试题

### Q1：熔断器的三个状态是什么？

```
CLOSED（关闭）：正常转发流量
OPEN（打开）：不转发流量，直接返回错误
HALF-OPEN（半开）：放少量流量测试是否恢复

Istio 的 outlierDetection 类似，但用隔离时间实现：
  检测异常 → 隔离（类似 OPEN）→ 时间到放流量测试（类似 HALF-OPEN）→ 恢复/继续隔离
```

### Q2：重试和熔断会不会冲突？

```
会。如果一直在重试，可能把健康的 Pod 也压垮。

解决：
  1. 限制总重试次数（attempts）
  2. 熔断优先级高于重试（熔断了就不重试）
  3. 重试只针对偶发错误，不针对持续故障
```

### Q3：连接池熔断 vs 异常检测熔断有什么区别？

```
连接池熔断（主动）：
  - 预防性，防止过载
  - 作用于整个服务
  - 触发条件：连接数/请求数超限

异常检测熔断（被动）：
  - 反应性，处理已发生的故障
  - 作用于单个 Pod
  - 触发条件：连续错误、成功率低
```

### Q4：什么是雪崩效应？怎么防止？

```
雪崩：一个服务故障 → 调用方阻塞 → 调用方的调用方也阻塞 → 全盘崩溃

防止：
  1. 超时（不无限等）
  2. 重试（偶发故障自愈）
  3. 熔断（持续故障快速失败）
  4. 降级（返回兜底数据）
  5. 限流（防止过载）
  6. 舱壁隔离（线程池隔离，不互相影响）
```

### Q5：retryOn 里 cancelled 该不该重试？

```
有争议：
  ✓ 重试：客户端可能因为超时取消，但服务端能完成
  ✗ 不重试：客户端主动取消，重试浪费资源

通常：客户端取消不重试，服务端超时导致的取消才重试
```

---

## 十、Troubleshooting

### 问题1：配置不生效

```bash
# 1. 检查资源是否创建
kubectl get virtualservice grpc-vs -o yaml
kubectl get destinationrule grpc-user-service-dr -o yaml

# 2. 检查 Envoy 是否收到配置
istioctl proxy-config routes -n istio-system <ingress-pod> -o json | grep timeout
istioctl proxy-config clusters -n istio-system <ingress-pod> --fqdn <svc> -o json | grep circuitBreakers

# 3. 检查 Istio 分析
istioctl analyze
```

### 问题2：重试导致请求放大

```
现象：少量请求变成大量请求，压垮后端
排查：
  - Envoy 日志看 retry count
  - kubectl logs <pod> -c istio-proxy | grep retry

解决：
  - 减少 attempts
  - retryOn 去掉不该重试的条件
  - 服务端也配 maxRetries
```

### 问题3：mTLS 证书过期

```
现象：upstream connect error ... certificate has expired
原因：Istio 默认证书有效期短（demo profile 尤其短）
解决：
  kubectl rollout restart deployment <svc>  # 重启获取新证书
  或重启 istiod：
  kubectl rollout restart deployment istiod -n istio-system

生产环境用 cert-manager 自动轮换证书
```

### 问题4：熔断一直触发

```
现象：服务频繁被熔断，流量分配不均
排查：
  istioctl proxy-config cluster <pod> --fqdn <svc> -o json | \
  grep -A5 outlierDetection

解决：
  - consecutive5xxErrors 调大（5-10）
  - baseEjectionTime 调短（10-15s）
  - maxEjectionPercent 设为 50%（至少留一半 Pod）
```

---

## 导航

⬅️ 上一篇：[17 gRPC 深入](17-grpc-deep-dive.md)
➡️ 下一篇：[回到总览](README.md)

📚 相关文档：
- [14 Istio 流量管理](14-istio-traffic-management.md) — 灰度发布实战
- [15 多服务架构](15-multi-service-architecture.md) — 服务间调用与优雅降级
- [17 gRPC 深入](17-grpc-deep-dive.md) — gRPC 状态码（决定哪些错误可重试）
