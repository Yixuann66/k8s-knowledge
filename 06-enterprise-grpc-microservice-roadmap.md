# 企业级 Go gRPC 微服务 + K8s 实战路线

> **适用阶段**：中级
> **前置知识**：[07 Docker 镜像构建](07-docker-image-and-build.md)、Go 语言基础
> **学习目标**：理解 gRPC vs HTTP；能用 proto 定义服务接口；能写出生产级 gRPC server/client；理解 K8s 上 gRPC 的特殊处理
> **预计阅读**：35 分钟

> 贴近企业实际：gRPC 通信 + 服务网格 + CI/CD。

---

## 一、为什么选 gRPC 而不是 HTTP/JSON

| 维度 | HTTP/JSON | gRPC |
|------|----------|------|
| **协议** | HTTP/1.1（文本） | HTTP/2（二进制） |
| **序列化** | JSON（文本，可读） | Protobuf（二进制，紧凑） |
| **性能** | 慢（文本解析） | 快（3-10 倍） |
| **接口定义** | 文档（Swagger） | 代码（.proto 文件强制） |
| **代码生成** | 手写 | protoc 自动生成 |
| **流式** | 不支持（或 WebSocket） | 原生支持 |
| **双向通信** | 难 | 原生支持 |
| **浏览器访问** | 直接 | 需要 gRPC-Web 网关 |

**核心优势：** 接口契约（proto 文件）就是代码，前后端必须遵守。改了 proto 没改实现，编译期就报错。

**适用场景：**
- 服务间内部调用（微服务架构）→ gRPC
- 浏览器/移动端到后端 → HTTP/JSON 或 gRPC-Web
- 流式数据（股票、聊天、推送）→ gRPC stream

---

## 二、学习路线

```
阶段 1: gRPC 服务开发
  → 定义 proto 文件 → 生成 Go 代码 → 实现服务端
阶段 2: 容器化
  → 写 Dockerfile → 构建镜像 → 推 Docker Hub
阶段 3: K8s 部署
  → 写 YAML → 部署 gRPC 服务 → 验证服务间通信
阶段 4: 服务网格
  → 安装 Istio → sidecar 注入 → 流量管理
阶段 5: 网关
  → Istio Gateway → VirtualService → 外部访问
阶段 6: CI/CD
  → GitHub Actions → 自动构建 → 自动部署
```

---

## 三、最终架构

```
                    ┌─────────────────────────────┐
                    │       Istio Gateway          │
                    │    （入口网关，类似 Mesher）    │
                    └──────────┬──────────────────┘
                               │
                    ┌──────────▼──────────────────┐
                    │     API Gateway Service       │
                    │   （HTTP 转 gRPC 网关）        │
                    └──────────┬──────────────────┘
                               │ gRPC
              ┌────────────────┼────────────────┐
              │                │                │
    ┌─────────▼──────┐ ┌──────▼───────┐ ┌──────▼───────┐
    │  User Service  │ │ Order Service │ │Product Service│
    │  （用户服务）    │ │ （订单服务）   │ │ （商品服务）   │
    └────────────────┘ └──────────────┘ └──────────────┘

    所有 Pod 都有 Istio Sidecar（Envoy 代理）
    服务间通信经过 Sidecar → 可观测性、流量管理、安全策略
```

---

## 四、Proto 文件实战

### 4.1 基础 proto 定义

`proto/user.proto`：

```protobuf
syntax = "proto3";              // proto3 语法（推荐）

package user;                   // 包名，防命名冲突

option go_package = "my-grpc-app/proto/user";   // 生成的 Go 包路径

// 服务定义（接口）
service UserService {
  rpc GetUser(GetUserRequest) returns (GetUserResponse);          // 普通 RPC
  rpc ListUsers(ListUsersRequest) returns (ListUsersResponse);    // 普通 RPC
  rpc StreamUsers(StreamUsersRequest) returns (stream User);      // 服务端流
}

// 请求消息
message GetUserRequest {
  int32 id = 1;                 // 字段编号，唯一即可
}

// 响应消息
message GetUserResponse {
  int32 id = 1;
  string name = 2;
  string email = 3;
  repeated OrderInfo orders = 4;  // repeated = 数组
}

message OrderInfo {
  int32 id = 1;
  string product = 2;
  float amount = 3;
}

message ListUsersRequest {}
message ListUsersResponse {
  repeated GetUserResponse users = 1;
}

message StreamUsersRequest {}
```

### 4.2 字段类型对照

| Protobuf | Go | 说明 |
|----------|----|----|
| `int32` / `int64` | int32 / int64 | 变长编码 |
| `string` | string | UTF-8 |
| `bool` | bool | - |
| `float` / `double` | float32 / float64 | - |
| `bytes` | []byte | 二进制 |
| `repeated T` | []T | 数组 |
| `map<K,V>` | map[K]V | 字典 |
| `optional T` | *T | 可选（proto3 显式可选） |

### 4.3 编译 proto

```bash
# 安装插件（一次性）
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest

# 加到 PATH
export PATH=$PATH:$(go env GOPATH)/bin

# 编译（生成 user.pb.go + user_grpc.pb.go）
protoc --go_out=. --go-grpc_out=. proto/user.proto
```

参数解释：
- `--go_out=.`：生成消息代码（结构体），输出到当前目录
- `--go-grpc_out=.`：生成 gRPC 服务代码（接口、client、server）

---

## 五、Server 端实现

`server/main.go`：

```go
package main

import (
    "context"
    "fmt"
    "log"
    "net"
    "os"

    "google.golang.org/grpc"
    "google.golang.org/grpc/health"                // 健康检查
    healthpb "google.golang.org/grpc/health/grpc_health_v1"

    pb "my-grpc-app/proto/user"
)

type server struct {
    pb.UnimplementedUserServiceServer   // 必须嵌入，提供默认实现
}

// 实现 GetUser 方法
func (s *server) GetUser(ctx context.Context, req *pb.GetUserRequest) (*pb.GetUserResponse, error) {
    log.Printf("GetUser: id=%d", req.GetId())

    // 模拟数据库查询
    user := findUser(req.GetId())
    if user == nil {
        return nil, fmt.Errorf("user %d not found", req.GetId())
    }
    return user, nil
}

func findUser(id int32) *pb.GetUserResponse {
    users := map[int32]*pb.GetUserResponse{
        1: {Id: 1, Name: "Alice", Email: "alice@example.com"},
        2: {Id: 2, Name: "Bob",   Email: "bob@example.com"},
    }
    return users[id]
}

func main() {
    port := os.Getenv("PORT")
    if port == "" {
        port = "50051"   // gRPC 默认端口
    }

    lis, err := net.Listen("tcp", ":"+port)
    if err != nil {
        log.Fatalf("failed to listen: %v", err)
    }

    s := grpc.NewServer()
    pb.RegisterUserServiceServer(s, &server{})

    // 注册健康检查服务（K8s probe 会调）
    healthSvc := health.NewServer()
    healthSvc.SetServingStatus("user.UserService", healthpb.HealthCheckResponse_SERVING)
    healthpb.RegisterHealthServer(s, healthSvc)

    log.Printf("server listening on :%s", port)
    if err := s.Serve(lis); err != nil {
        log.Fatalf("failed to serve: %v", err)
    }
}
```

**关键点：**

1. **`UnimplementedUserServiceServer` 嵌入** — proto 生成的接口要求嵌入这个，未来加新方法不会破坏旧代码
2. **健康检查服务** — K8s livenessProbe/readinessProbe 用 grpc probe 时必须实现
3. **端口 50051** — gRPC 社区约定（非强制），但 Istio 等工具默认识别

---

## 六、Client 端实现

`client/main.go`：

```go
package main

import (
    "context"
    "log"
    "os"
    "time"

    "google.golang.org/grpc"
    "google.golang.org/grpc/credentials/insecure"

    pb "my-grpc-app/proto/user"
)

func main() {
    addr := os.Getenv("SERVER_ADDR")
    if addr == "" {
        addr = "localhost:50051"
    }

    // 1. 建立连接
    conn, err := grpc.NewClient(addr,
        grpc.WithTransportCredentials(insecure.NewCredentials())) // 生产用 TLS
    if err != nil {
        log.Fatalf("did not connect: %v", err)
    }
    defer conn.Close()

    // 2. 创建 client
    c := pb.NewUserServiceClient(conn)

    // 3. 设置超时（必加！）
    ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
    defer cancel()

    // 4. 调用 RPC
    r, err := c.GetUser(ctx, &pb.GetUserRequest{Id: 1})
    if err != nil {
        log.Fatalf("GetUser failed: %v", err)
    }
    log.Printf("GetUser: id=%d name=%s email=%s", r.GetId(), r.GetName(), r.GetEmail())
}
```

**关键点：**

1. **`grpc.NewClient` 懒连接** — 不会立即建立 TCP，第一次 RPC 才连
2. **`insecure.NewCredentials()`** — 生产必须换成 TLS credentials
3. **`context.WithTimeout`** — 必加！防止 hang 死拖垮调用方
4. **`defer cancel()`** — 防止 context 泄漏

---

## 七、项目结构

```
my-grpc-app/
├── proto/                   # Protocol Buffers 定义
│   ├── user.proto
│   └── user/                # protoc 生成的代码
│       ├── user.pb.go       # 消息结构体
│       └── user_grpc.pb.go  # gRPC 接口、client、server
├── server/                  # gRPC 服务端
│   └── main.go
├── client/                  # gRPC 客户端（测试用）
│   └── main.go
├── Dockerfile               # 镜像构建
├── k8s/                     # K8s 配置
│   ├── deployment.yaml
│   └── service.yaml
├── istio/                   # Istio 配置
│   ├── gateway.yaml
│   └── virtualservice.yaml
├── .github/
│   └── workflows/
│       └── ci.yaml          # CI/CD
├── go.mod
└── go.sum
```

---

## 八、需要的工具

| 工具 | 用途 | 安装方式 |
|------|------|---------|
| Go 1.26 | 开发语言 | brew install go |
| protoc | 编译 proto 文件 | brew install protobuf |
| protoc-gen-go | Go 代码生成（消息） | go install |
| protoc-gen-go-grpc | Go 代码生成（gRPC） | go install |
| Docker Desktop | 构建镜像 | 已安装 |
| Docker Hub | 存放镜像 | 已有账号 |
| GitHub | 代码管理 + CI/CD | 已有账号 |
| grpcurl | gRPC curl（调试用） | brew install grpcurl |

---

## 九、K8s 上 gRPC 的特殊处理

### 9.1 健康检查（必做）

gRPC 不是 HTTP，不能用 `httpGet` probe。要用 `grpc` probe：

```yaml
livenessProbe:
  grpc:
    port: 50051
  initialDelaySeconds: 5
readinessProbe:
  grpc:
    port: 50051
  initialDelaySeconds: 3
```

要求 server 实现 [gRPC Health Checking Protocol](https://github.com/grpc/grpc/blob/master/doc/health-checking.md)（上面的 server 代码里有）。

### 9.2 HTTP/2 长连接问题

⚠️ gRPC 基于 HTTP/2 长连接。**默认情况下 K8s Service 的负载均衡对 gRPC 无效**！

```
K8s Service 默认是 connection-level 负载均衡
  → 第一次 RPC 建立 TCP 连接到 Pod A
  → 后续所有 RPC 复用这个连接 → 全打到 Pod A
  → Pod B/C 闲置！
```

**解决方案：**

1. **客户端禁用 keepalive**（让连接定期重建）— 不推荐
2. **客户端用 round_robin 负载均衡**（gRPC 客户端侧）
3. **用 Istio**（Envoy 在 sidecar 层做请求级负载均衡）— 推荐
4. **用 Headless Service + 客户端 LB**（K8s Service 返回所有 Pod IP，客户端选择）

### 9.3 Istio 下的 gRPC

Istio sidecar 自动处理 gRPC 请求级负载均衡，不需要客户端任何特殊配置。

```yaml
# Service 必须命名端口为 grpc 才能被 Istio 正确识别
ports:
  - name: grpc          # ← 名字重要
    port: 50051
    targetPort: 50051
    protocol: GRPC
```

---

## 十、生产 vs 学习环境

| 维度 | 学习环境 | 生产环境 |
|------|--------|---------|
| **传输安全** | insecure | TLS / mTLS（Istio 自动） |
| **服务发现** | K8s DNS | K8s DNS + Istio ServiceEntry |
| **负载均衡** | K8s Service（连接级） | Istio Envoy（请求级） |
| **超时** | 代码 context.WithTimeout | Istio VirtualService timeout |
| **重试** | 业务代码手写 | Istio VirtualService retries |
| **熔断** | 不做 | Istio DestinationRule outlierDetection |
| **链路追踪** | 不做 | Istio 自动注入 trace header |
| **错误码** | 简单 | gRPC status code 规范使用 |

---

## 十一、常用 grpcurl 命令

```bash
# 列出服务（无 TLS）
grpcurl -plaintext localhost:50051 list

# 列出某服务的方法
grpcurl -plaintext localhost:50051 list user.UserService

# 调用方法
grpcurl -plaintext -d '{"id": 1}' localhost:50051 user.UserService/GetUser

# 经过 Istio Gateway 调用
grpcurl -plaintext -d '{"id": 1}' 192.168.64.7:32256 user.UserService/GetUser
```

---

## 十二、常见面试题

**Q1：gRPC 为什么比 HTTP/JSON 快？**

1. **HTTP/2**：多路复用，一个 TCP 连接跑多个请求
2. **Protobuf 二进制**：比 JSON 紧凑 3-10 倍，解析无需字符串处理
3. **静态代码生成**：序列化/反序列化代码预编译，无需运行时反射

**Q2：proto3 和 proto2 的区别？**

- proto3 更简洁，去掉 `required`、`optional`（默认全部 optional）
- proto3 默认值不能区分"未设置"和"设置为默认值"（除非用 `optional` 关键字）
- proto3 推荐用于新项目

**Q3：gRPC 的 4 种服务方法类型？**

1. **Unary RPC**：请求 → 响应（最常用，类似 HTTP）
2. **Server streaming**：请求 → 流响应（股票行情、聊天记录）
3. **Client streaming**：流请求 → 响应（文件上传、批量写入）
4. **Bidirectional streaming**：双向流（聊天、实时游戏）

**Q4：K8s Service 对 gRPC 负载均衡为什么有问题？怎么解决？**

详见 9.2 节。简答：HTTP/2 长连接导致 K8s 连接级 LB 失效。解决：用 Istio（请求级 LB）或客户端 LB。

---

## 十三、Troubleshooting

### 现象 1：客户端报 `connection refused`

```bash
# 1. 检查 server 是否在监听
#   netstat -tlnp | grep 50051
# 2. 检查 server 日志，是否启动成功
# 3. 检查端口是否冲突
```

### 现象 2：K8s 部署后 readinessProbe 失败

```bash
# 1. 检查是否实现了 gRPC Health Checking Protocol
#   server 代码必须有 health.RegisterHealthServer(...)
# 2. 用 grpcurl 测试
#   grpcurl -plaintext <pod-ip>:50051 grpc.health.v1.Health/Check
# 3. 检查端口名是否为 grpc
```

### 现象 3：流量只打到一个 Pod

```bash
# 这是 HTTP/2 长连接问题（见 9.2）
# 1. 用 istioctl 看 envoy cluster
#   istioctl proxy-config clusters <pod> | grep <service>
# 2. 启用 Istio sidecar（自动解决）
```

### 现象 4：proto 编译报错 `unknown option go_package`

```bash
# protoc-gen-go 版本太旧
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
# 或检查 PATH 是否包含 $(go env GOPATH)/bin
```

---

## 导航

⬅️ 上一篇：[05 企业级 CI/CD 完整部署流程](05-enterprise-cicd-workflow.md)
➡️ 下一篇：[07 Docker 镜像构建与缓存机制](07-docker-image-and-build.md)

📚 相关文档：
- [07 Docker 镜像构建](07-docker-image-and-build.md) — gRPC 服务的 Dockerfile
- [15 多服务架构实战](15-multi-service-architecture.md) — user-service 调 order-service
- [10 Istio 服务网格](10-istio-service-mesh.md) — gRPC 通过 Istio Gateway 暴露
- [14 Istio 流量管理](14-istio-traffic-management.md) — gRPC 灰度发布
