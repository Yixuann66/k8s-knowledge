# 多服务微服务架构实战

> **适用阶段**：高级
> **前置知识**：[06 gRPC 微服务](06-enterprise-grpc-microservice-roadmap.md)、[10 Istio 服务网格](10-istio-service-mesh.md)、[13 Kiali 可观测性](13-kiali-and-observability.md)
> **学习目标**：理解微服务架构特征；实现 gRPC 服务间调用；掌握服务发现机制；实现优雅降级；能用 Kiali/Jaeger 追踪跨服务请求
> **预计阅读**：30 分钟

> user-service + order-service 多服务协作、服务间 gRPC 调用。

---

## 一、微服务架构概览

### 单体 vs 微服务

```
单体架构：
  ┌──────────────────────┐
  │     一个大程序        │
  │  ┌─────┐ ┌──────┐    │
  │  │用户 │ │订单  │    │  所有功能在一个进程里
  │  │模块 │ │模块  │    │  改一处要重新部署整个系统
  │  └─────┘ └──────┘    │
  └──────────────────────┘

微服务架构：
  ┌──────────┐     ┌──────────┐
  │ user-    │     │ order-   │
  │ service  │────→│ service  │  每个服务独立部署
  │ (Go)     │ gRPC │ (Go)     │  独立扩缩容
  └──────────┘     └──────────┘  独立技术栈
```

### 微服务的核心特征

```
1. 独立部署：每个服务可以单独发布，不影响其他
2. 独立扩缩容：订单服务流量大就单独扩容
3. 服务间通信：通过 gRPC/HTTP 互相调用
4. 数据隔离：每个服务管理自己的数据库
5. 技术多样性：可以用不同语言写不同服务
```

---

## 二、服务间调用原理

### user-service 调用 order-service 的完整链路

```
user-service 发起请求 "查 Alice 的订单"
    ↓
gRPC 库建立连接到 grpc-order-service:50052
    ↓
DNS 解析：grpc-order-service → ClusterIP 10.x.x.x
    ↓
流量到 Service → iptables → Pod IP
    ↓
Pod 的 Envoy sidecar 拦截（出站）
    ↓
通过 Pod 网络到达 order-service Pod
    ↓
order-service Pod 的 Envoy sidecar 拦截（入站）
    ↓
order-service 业务容器处理请求
    ↓
返回订单数据（原路返回）
```

### 代码层面配置

```go
// user-service 的 server/main.go

// 1. 启动时建立连接
orderAddr := os.Getenv("ORDER_SERVICE_ADDR")  // 从环境变量读地址
if orderAddr == "" {
    orderAddr = "grpc-order-service:50052"    // 默认值
}

orderConn, err := grpc.NewClient(orderAddr,
    grpc.WithTransportCredentials(insecure.NewCredentials()))
orderClient = orderpb.NewOrderServiceClient(orderConn)

// 2. 处理请求时调用 order-service
func (s *server) GetUser(ctx context.Context, req *pb.GetUserRequest) {
    // 先查本地用户数据
    foundUser := findUser(req.Id)

    // 再调 order-service 查订单
    orderCtx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
    defer cancel()

    orderResp, err := orderClient.GetOrdersByUserId(orderCtx, &orderpb.GetOrdersByUserIdRequest{
        UserId: req.Id,
    })
    if err != nil {
        // 优雅降级：order-service 挂了不影响返回用户信息
        return foundUser, nil
    }

    // 拼装响应
    foundUser.Orders = orderResp.Orders
    return foundUser, nil
}
```

---

## 三、gRPC 多服务通信

### 3.1 Proto 文件定义接口

每个服务有自己的 proto 文件：

```
proto/
├── user.proto          ← UserService 接口
├── user/               ← 编译生成的 Go 代码
│   ├── user.pb.go
│   └── user_grpc.pb.go
├── order.proto         ← OrderService 接口
└── order/              ← 编译生成的 Go 代码
    ├── order.pb.go
    └── order_grpc.pb.go
```

### 3.2 user.proto（含订单信息）

```protobuf
syntax = "proto3";
package user;
option go_package = "my-grpc-app/proto/user";

service UserService {
  rpc GetUser(GetUserRequest) returns (GetUserResponse);
  rpc ListUsers(ListUsersRequest) returns (ListUsersResponse);
}

message OrderInfo {
  int32 id = 1;
  string product = 2;
  float amount = 3;
}

message GetUserResponse {
  int32 id = 1;
  string name = 2;
  string email = 3;
  repeated OrderInfo orders = 4;    // ← 聚合订单数据
}
```

### 3.3 order.proto

```protobuf
syntax = "proto3";
package order;
option go_package = "my-grpc-app/proto/order";

service OrderService {
  rpc ListOrders(ListOrdersRequest) returns (ListOrdersResponse);
  rpc GetOrdersByUserId(GetOrdersByUserIdRequest) returns (GetOrdersByUserIdResponse);
}

message Order {
  int32 id = 1;
  int32 user_id = 2;
  string product = 3;
  float amount = 4;
}
```

### 3.4 编译 proto

```bash
# 需要 protoc + protoc-gen-go + protoc-gen-go-grpc
export PATH=$PATH:$(go env GOPATH)/bin
protoc --go_out=. --go-grpc_out=. proto/user.proto
protoc --go_out=. --go-grpc_out=. proto/order.proto
```

---

## 四、多服务部署

### 4.1 每个服务独立的 Helm Chart

```
my-grpc-app/
├── server/                      ← user-service 代码
├── order-server/                ← order-service 代码
├── proto/                       ← 共享的 proto 定义
├── Dockerfile                   ← user-service 镜像
├── order-server/Dockerfile      ← order-service 镜像
├── grpc-user-service/           ← user-service Helm Chart
└── grpc-order-service/          ← order-service Helm Chart
```

### 4.2 部署命令

```bash
# 部署 user-service
helm upgrade --install grpc-user-service ./grpc-user-service

# 部署 order-service
helm upgrade --install grpc-order-service ./grpc-order-service
```

### 4.3 验证调用关系

```bash
# 通过 Istio Gateway 调用 user-service
SERVER_ADDR=192.168.64.8:32256 go run client/main.go

# 输出：
# === GetUser(1) ===
#   id=1 name=Alice email=alice@example.com
#   Orders:
#     order_id=1 product=MacBook Pro amount=12999.00    ← 来自 order-service
#     order_id=2 product=iPhone 16 amount=8999.00      ← 来自 order-service
```

---

## 五、服务发现的原理

### 5.1 代码里不写 IP

```go
// user-service 调用 order-service
orderAddr := "grpc-order-service:50052"
```

`grpc-order-service` 不是 IP，是 K8s Service 的名字。

### 5.2 DNS 自动解析

```
grpc-order-service
    ↓ CoreDNS 解析
返回 ClusterIP: 10.x.x.x
    ↓
流量到 Service
    ↓ kube-proxy 的 iptables 规则
转发到 Pod IP: 10.244.x.x
    ↓
Envoy sidecar 拦截
    ↓
order-service 业务容器
```

### 5.3 跨命名空间调用

```
同一个命名空间：
  grpc-order-service              ← 直接用名字

跨命名空间：
  grpc-order-service.default      ← 名字.命名空间
  grpc-order-service.default.svc.cluster.local  ← 完整 FQDN
```

---

## 六、优雅降级

```go
orderResp, err := orderClient.GetOrdersByUserId(orderCtx, req)
if err != nil {
    log.Printf("WARNING: call order-service failed: %v", err)
    return foundUser, nil   // ← 返回不带订单的用户信息
}
```

**设计原则：** 一个服务挂了不应该导致整个系统不可用。

```
order-service 正常：
  → 返回用户信息 + 订单

order-service 挂了：
  → 返回用户信息（无订单）
  → 不影响用户查询功能
```

---

## 七、微服务的挑战与解决

| 挑战 | 问题 | 解决方案 |
|------|------|---------|
| 服务发现 | 服务 IP 会变 | K8s Service + DNS |
| 负载均衡 | 多个副本怎么分配 | K8s Service / Istio Envoy |
| 超时控制 | 调用慢拖垮系统 | context.WithTimeout |
| 重试 | 偶发失败 | Istio VirtualService retries |
| 熔断 | 后端连续失败 | Istio DestinationRule outlierDetection |
| 链路追踪 | 请求经过多个服务 | Jaeger 分布式追踪 |
| 配置管理 | 不同环境不同配置 | ConfigMap / Secret |
| 灰度发布 | 新版本风险 | Istio VirtualService 权重 |

---

## 八、企业微服务架构演进

```
阶段1：单体应用
  所有功能在一个程序里

阶段2：服务拆分
  user-service, order-service, product-service...
  通过 gRPC/HTTP 互相调用

阶段3：引入服务网格（Istio）
  - 自动 sidecar 注入
  - 流量管理（灰度、重试、熔断）
  - 可观测性（Kiali、Jaeger）
  - 安全（mTLS）

阶段4：多集群/多云
  - 多 K8s 集群联邦
  - 跨集群服务发现
  - 全局流量管理
```

---

## 九、实际调用链路验证

### 从 Kiali 看调用关系

```
Graph 页面显示：
  istio-ingressgateway → grpc-user-service → grpc-order-service

  绿色箭头 = 流量正常
  数字 = 每秒请求数（RPS）
```

### 从 Jaeger 看调用链

```
一个 GetUser 请求的 trace：

  [user-service] 收到请求 ──────────────────── 返回响应 (总 50ms)
       │
       ├── 处理用户查询 (5ms)
       │
       ├── [order-service] GetOrdersByUserId ── 返回 (40ms)
       │
       └── 拼装响应 (5ms)
```

能看到每个服务耗时多少，快速定位慢调用。

---

## 十、生产 vs 学习环境

| 维度 | 学习环境 | 生产环境 |
|------|--------|---------|
| **服务数量** | 2-3 个 | 几十到几百个 |
| **数据存储** | 内存 map | 每服务独立数据库 |
| **服务发现** | K8s DNS + Service | + Istio ServiceEntry（外部） |
| **服务间通信** | gRPC 明文 | gRPC + mTLS（Istio 自动） |
| **错误处理** | 优雅降级 | + 重试 + 熔断 + 限流 |
| **数据一致性** | 不涉及 | Saga / 2PC / 最终一致性 |
| **服务拆分原则** | 演示用 | DDD 领域驱动 + 限界上下文 |
| **API 网关** | Istio Gateway | + 业务网关（认证、限流、计费） |

### 微服务拆分原则

```
原则 1：业务能力拆分（不是技术分层）
  ❌ user-db-service, user-cache-service（按技术）
  ✓ user-service, order-service（按业务）

原则 2：限界上下文（DDD）
  每个服务有清晰的领域边界
  user-service 不管订单，order-service 不管用户

原则 3：数据隔离
  ❌ 多服务共享一个数据库
  ✓ 每服务一个数据库（通过 API 访问别人数据）

原则 4：合理大小
  太大 → 退回单体
  太小 → "纳米服务"，运维成本爆炸
  建议：一个团队（6-8 人）能独立负责 2-3 个服务
```

---

## 十一、常见面试题

**Q1：什么时候该拆微服务，什么时候不该？**

该拆：
- 团队规模 > 10 人
- 业务模块边界清晰
- 各模块迭代节奏不同
- 不同模块有独立扩展需求

不该拆：
- 早期创业公司（业务还在探索）
- 团队 < 5 人（运维成本扛不住）
- 业务强耦合（拆了性能更差）
- 简单 CRUD 应用

**Q2：服务间数据一致性怎么保证？**

```
方案 1：分布式事务（2PC）→ 性能差，少用
方案 2：Saga 模式 → 一系列本地事务 + 补偿事务
方案 3：事件驱动 → 发消息到 Kafka，下游异步处理
方案 4：最终一致性 → 接受短暂不一致，用对账兜底
```

例：用户下单 = 创建订单（order-service）+ 扣库存（inventory-service）+ 扣余额（user-service）。Saga 模式：任一步失败，反向执行补偿。

**Q3：什么是优雅降级？怎么实现？**

核心思想：**部分服务故障不应该让整个系统不可用**。

```go
orderResp, err := orderClient.GetOrdersByUserId(ctx, req)
if err != nil {
    log.Printf("WARNING: order-service 不可用: %v", err)
    // 返回不带订单的用户信息，而不是 500 错误
    return &pb.GetUserResponse{
        Id:    user.Id,
        Name:  user.Name,
        Email: user.Email,
        // Orders 字段为空
    }, nil
}
```

配合 Istio：
- retries：自动重试 3 次
- timeout：单次 3 秒超时
- outlierDetection：连续失败剔除 Pod

**Q4：服务发现有哪些方式？**

- **客户端发现**：客户端查服务注册中心（如 Eureka），自己选 Pod。gRPC 客户端 LB 用这种。
- **服务端发现**：中间代理（如 Envoy）查注册中心，客户端只连代理。Istio 用这种。
- **DNS 发现**：K8s Service 默认方式，DNS 解析返回 ClusterIP，由 kube-proxy 转发。

**Q5：gRPC 服务怎么定位慢请求？**

1. 业务代码加日志（带 trace_id）
2. 用 Jaeger 看 trace 调用链
3. Kiali Graph 看延迟分布（P50/P90/P99）
4. Istio Metrics 看每个服务的 RPS 和延迟
5. 业务侧 metrics（自定义 Prometheus 指标）

---

## 十二、Troubleshooting

### 现象 1：user-service 调不到 order-service

```bash
# 1. 检查 order-service 是否 Running
kubectl get pods -l app.kubernetes.io/name=grpc-order-service

# 2. 检查 Service 是否有 Endpoints
kubectl get endpoints grpc-order-service

# 3. 在 user-service Pod 内测 DNS
kubectl exec -it <user-pod> -- nslookup grpc-order-service

# 4. 测连通性
kubectl exec -it <user-pod> -- nc -zv grpc-order-service 50052
```

### 现象 2：调用超时（context deadline exceeded）

```bash
# 1. 看 order-service 负载
kubectl top pods -l app.kubernetes.io/name=grpc-order-service

# 2. 加大超时或扩容
# 3. 检查 order-service 是否真的慢（看日志、metrics）
# 4. 在 Istio 加 retries
```

### 现象 3：Jaeger trace 看不到跨服务调用

```bash
# 1. 业务代码是否透传 trace header
# gRPC: metadata.AppendToOutgoingContext(ctx, "x-request-id", ...)
# 2. Istio 采样率太低（默认 1%）
# 3. 多跑几次产生 trace
```

### 现象 4：服务网格开启后调用变慢

```bash
# sidecar 增加约 1ms 延迟
# 1. 看是否真的需要 sidecar（简单服务可以不开）
# 2. 限制 sidecar 资源
# 3. 用 Sidecar CRD 限制 Envoy 感知的服务范围
```

---

## 导航

⬅️ 上一篇：[14 Istio 流量管理：灰度发布实战](14-istio-traffic-management.md)
➡️ 下一篇：[16 集群组件全景图](16-cluster-components-overview.md)

📚 相关文档：
- [06 gRPC 微服务](06-enterprise-grpc-microservice-roadmap.md) — gRPC 服务开发
- [10 Istio 服务网格](10-istio-service-mesh.md) — 服务间通信经过 sidecar
- [13 Kiali 可观测性](13-kiali-and-observability.md) — 看清服务调用关系
- [16 集群组件全景图](16-cluster-components-overview.md) — 业务层视角

