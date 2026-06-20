# K8s 核心概念深入：Service、CRD、ConfigMap、Secret

> **适用阶段**：初级（学完 02/04 后进阶）
> **前置知识**：[02 集群资源全景](02-k8s-resources-and-cluster-overview.md)、[04 网络与服务暴露](04-k8s-networking-and-service-types.md)
> **学习目标**：深入理解 Service 的能力、DNS 规则、Headless Service；区分 ConfigMap vs Secret；理解 HPA 工作机制；理解 Pod 多容器（READY 2/2）
> **预计阅读**：25 分钟

> 这些概念能用来做什么、为什么需要、怎么用。

---

## 一、Service（服务发现与负载均衡）

### 1.1 解决的核心问题

```
没有 Service 时：
  Pod A 想调 Pod B
  Pod B 的 IP 是 10.244.1.5
  Pod B 重启后 IP 变成 10.244.1.9
  Pod A 找不到 Pod B → 服务挂了

有 Service 时：
  Pod A 调用 grpc-user-service:50051（Service 名）
  Service 自动转发到 Pod B（不管 Pod IP 怎么变）
  Service 还自带负载均衡（多个 Pod 自动轮询）
```

### 1.2 Service 的能力

| 能力 | 用途 | 说明 |
|------|------|------|
| 稳定访问入口 | Pod IP 会变，Service IP 不变 | 其他服务通过名字访问 |
| 负载均衡 | 多个 Pod 自动轮询 | 请求均匀分配到所有 Pod |
| 服务发现 | 集群内通过名字访问 | DNS 自动解析 `svc-name.namespace:port` |
| 暴露到集群外 | NodePort/LoadBalancer | 或用 Istio Gateway 替代 |

### 1.3 Service 类型

```
ClusterIP（默认）  → 集群内访问，微服务用这个
NodePort           → 节点开端口，开发测试用
LoadBalancer       → 云厂商负载均衡器，生产对外暴露
ExternalName       → 指向外部 DNS 名（如外部数据库）
Headless (None)    → 不分配 IP，返回所有 Pod IP，StatefulSet 用
```

### 1.4 DNS 解析规则

```
同一个命名空间内：
  grpc-user-service              → 直接用名字
  grpc-user-service:50051        → 名字 + 端口

跨命名空间：
  grpc-user-service.default      → 名字.命名空间
  grpc-user-service.default.svc  → 名字.命名空间.svc

完整 FQDN：
  grpc-user-service.default.svc.cluster.local
```

---

## 二、CRD（自定义资源定义）

### 2.1 是什么

K8s 的扩展机制，让第三方工具能注册新的资源类型。

### 2.2 各工具注册了什么

```
Istio 注册了：
  Gateway          → 管理入口网关规则
  VirtualService   → 管理路由规则
  DestinationRule  → 管理负载均衡、熔断策略
  AuthorizationPolicy → 管理访问控制

cert-manager 注册了：
  Certificate      → 自动签发 TLS 证书
  Issuer           → 定义证书颁发机构

Prometheus Operator 注册了：
  Prometheus       → 自动部署 Prometheus 实例
  ServiceMonitor   → 自动发现要监控的服务

ArgoCD 注册了：
  Application      → 声明式管理 GitOps 部署
```

### 2.3 怎么识别

```yaml
# K8s 原生资源 → apiVersion 没有域名
apiVersion: v1
apiVersion: apps/v1

# CRD → apiVersion 有域名，说明是第三方注册的
apiVersion: networking.istio.io/v1alpha3    # Istio
apiVersion: cert-manager.io/v1              # cert-manager
apiVersion: monitoring.coreos.com/v1        # Prometheus Operator
```

---

## 三、ConfigMap（非敏感配置）

### 3.1 解决什么问题

同一份代码，不同环境用不同配置：

```
开发环境：db.dev:3306, DEBUG, feature-x: true
测试环境：db.staging:3306, INFO,  feature-x: true
生产环境：db.prod:3306, WARN,  feature-x: false
```

### 3.2 三种使用方式

```yaml
# 方式1：环境变量（最简单）
env:
  - name: DB_HOST
    valueFrom:
      configMapKeyRef:
        name: app-config
        key: database_host

# 方式2：命令行参数
args: ["--port=$(PORT)"]
env:
  - name: PORT
    valueFrom:
      configMapKeyRef:
        name: app-config
        key: port

# 方式3：挂载文件（最常用，企业推荐）
volumes:
  - name: config
    configMap:
      name: app-config
volumeMounts:
  - name: config
    mountPath: /app/config
# 容器内会生成文件：/app/config/database_host、/app/config/log_level
```

### 3.3 更新 ConfigMap 后

```
环境变量方式：需要重启 Pod 才生效
挂载文件方式：K8s 自动更新文件内容（有延迟，约 60 秒）
  → 但应用需要自己 watch 文件变化，否则还是读的旧值
```

---

## 四、Secret（敏感数据）

### 4.1 和 ConfigMap 的区别

```
ConfigMap：明文存储，任何有权限的人都能看到
Secret：base64 编码存储，可以配合加密插件加密

用 ConfigMap 存：数据库地址、日志级别、功能开关
用 Secret 存：数据库密码、API Token、TLS 证书、SSH 密钥
```

### 4.2 Secret 类型

```
Opaque                    → 通用类型（自定义 key-value）
kubernetes.io/tls         → TLS 证书
kubernetes.io/dockerconf  → Docker 仓库密钥
kubernetes.io/basic-auth  → 用户名密码
```

### 4.3 使用方式（和 ConfigMap 一样）

```yaml
# 环境变量
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: app-secret
        key: password

# 挂载文件
volumes:
  - name: secret-volume
    secret:
      secretName: app-secret
```

---

## 五、HPA（自动扩缩容）

### 5.1 是什么

根据 CPU/内存使用率自动增减 Pod 数量。

```
流量高峰 → CPU > 70% → 自动扩容到更多 Pod
流量低谷 → CPU < 30% → 自动缩容到更少 Pod
```

### 5.2 前提条件

- 必须设置 `resources.requests`（HPA 根据这个计算百分比）
- 必须安装 Metrics Server（已完成）

---

## 六、实战练习记录

### 6.1 ConfigMap 实战

```bash
# 创建 ConfigMap
kubectl create configmap grpc-config \
  --from-literal=LOG_LEVEL=INFO \
  --from-literal=MAX_USERS=100

# 查看
kubectl get configmap grpc-config -o yaml
```

在 values.yaml 中引用（通过 extraEnv 注入为环境变量）：

```yaml
extraEnv:
  - name: LOG_LEVEL
    valueFrom:
      configMapKeyRef:      # ← 从 ConfigMap 读
        name: grpc-config
        key: LOG_LEVEL
```

在 deployment.yaml 模板中添加渲染逻辑：

```yaml
{{- with .Values.extraEnv }}
env:
  {{- toYaml . | nindent 12 }}
{{- end }}
```

验证：

```bash
kubectl exec -it <pod-name> -- env | grep LOG_LEVEL
# LOG_LEVEL=INFO
```

### 6.2 Secret 实战

```bash
# 创建 Secret
kubectl create secret generic grpc-secret \
  --from-literal=DB_PASSWORD=mysecretpassword123

# 查看（值是 base64 编码的）
kubectl get secret grpc-secret -o yaml
# data:
#   DB_PASSWORD: bXlzZWNyZXRwYXNzd29yZDEyMw==
```

在 values.yaml 中引用：

```yaml
extraEnv:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:          # ← 从 Secret 读（注意和 configMapKeyRef 的区别）
        name: grpc-secret
        key: DB_PASSWORD
```

验证：

```bash
kubectl exec -it <pod-name> -- env | grep DB_PASSWORD
# DB_PASSWORD=mysecretpassword123  ← 自动从 base64 解码
```

注意：base64 是编码不是加密，安全性靠 RBAC 权限控制 + etcd 加密存储。

### 6.3 HPA 实战

values.yaml 配置：

```yaml
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilizationPercentage: 50
```

```bash
kubectl get hpa
# NAME                TARGETS       MINPODS   MAXPODS   REPLICAS
# grpc-user-service   cpu: 4%/50%   2         5         2
```

HPA 计算逻辑：

```
requests.cpu = 100m（配置值）
Pod 实际使用 = 4m
使用率 = 4m / 100m = 4%

CPU 4% < 50%  → 不扩容，保持 2 个 Pod
CPU > 50%     → 扩容（最多到 5 个）
CPU 降回来    → 等几分钟后缩容（避免频繁抖动）
```

注意：HPA 百分比是相对 `resources.requests` 计算的，不是节点总 CPU。所以 `resources.requests` 必须设置。

### 6.4 READY 2/2 含义

```
kubectl get pods
NAME                                READY   STATUS
grpc-user-service-9f557668d-crxw8   2/2     Running

2/2 = Pod 里有 2 个容器，2 个都就绪了
  容器 1：gRPC 服务（你的 Go 程序）
  容器 2：istio-proxy（Istio 自动注入的 Envoy sidecar）

没装 Istio 时：READY 1/1
开启注入后：   READY 2/2

查看 Pod 里的容器名：
  kubectl get pods -o jsonpath='{.items[0].spec.containers[*].name}'
  → grpc-user-service istio-proxy
```

---

## 七、企业中的配置管理模式

```
开发环境：
  helm upgrade --install app ./chart -f values-dev.yaml

测试环境：
  helm upgrade --install app ./chart -f values-staging.yaml

生产环境：
  helm upgrade --install app ./chart -f values-prod.yaml

每个 values 文件引用不同的 ConfigMap/Secret：
  values-dev.yaml    → ConfigMap: app-config-dev,    Secret: app-secret-dev
  values-staging.yaml → ConfigMap: app-config-staging, Secret: app-secret-staging
  values-prod.yaml   → ConfigMap: app-config-prod,   Secret: app-secret-prod
```

---

## 八、生产 vs 学习环境

| 维度 | 学习环境 | 生产环境 |
|------|--------|---------|
| **ConfigMap 更新** | 重启 Pod 生效 | 用 Reloader 自动重启 + 滚动更新 |
| **Secret 存储** | base64（明文等价） | etcd 加密 + KMS / Vault / Sealed Secrets |
| **HPA 指标** | CPU / 内存 | + 自定义指标（Prometheus Adapter） |
| **HPA 缩容** | 默认 5 分钟稳定窗口 | 调长（避免抖动） |
| **Service 类型** | ClusterIP + NodePort | ClusterIP + Istio Gateway |

### etcd 加密 Secret（生产必做）

默认 Secret 在 etcd 里是 base64 编码（**不是加密**），任何能 dump etcd 的人都能看到。生产环境必须开启加密：

```yaml
# /etc/kubernetes/encryption-config.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources: [secrets]
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <base64-encoded-32-byte-key>
      - identity: {}
```

或用 Vault + External Secrets Operator（推荐）。

---

## 九、常见面试题

**Q1：Headless Service 是什么？什么时候用？**

`clusterIP: None` 的 Service 叫 Headless Service。
- 不分配 ClusterIP，DNS 查询直接返回所有 Pod IP
- 客户端自己选 Pod 连（自己做负载均衡）
- 用于：StatefulSet（每个 Pod 有唯一 DNS 名）、gRPC 客户端 LB、数据库主从

**Q2：ConfigMap 挂载为 volume 时，更新后会立刻生效吗？**

- ConfigMap 更新会**自动同步**到 Pod 内挂载的文件，但**有延迟**（默认 60 秒 + kubelet 同步周期）
- 应用是否读到新值取决于应用是否**重新读文件**（很多应用启动时读一次就缓存）
- 环境变量方式必须重启 Pod
- 生产方案：用 inotify 监听文件变化，或用 Reloader 自动重启

**Q3：HPA 为什么根据 requests 而不是节点 CPU 计算百分比？**

HPA 关心的是"我这个 Pod 用了它申请资源的多少"：
- Pod A 申请 100m，实际用 50m → 50%
- Pod B 申请 1000m，实际用 200m → 20%

如果按节点 CPU 算，不同节点 CPU 总量不同，扩缩容决策会不一致。**所以 `resources.requests` 必须设置**，否则 HPA 算不出百分比。

**Q4：Secret 的 base64 算加密吗？**

**不算！** base64 是编码，任何人 1 秒就能解码。Secret 在 etcd 里默认就是 base64：
- 学习环境靠 RBAC 权限控制（谁能 get secret）
- 生产环境开启 etcd 加密（EncryptionConfiguration）
- 高安全场景用 Vault + External Secrets，Secret 从不进 etcd

**Q5：READY 2/2 是什么含义？什么时候 3/3？**

`READY x/y`：y = Pod 里容器总数，x = 就绪的容器数。
- 普通应用：1/1
- 加 Istio sidecar：2/2
- 加 Istio + vault-agent sidecar：3/3
- 加 Istio + filebeat sidecar：3/3

容器不就绪的原因：readinessProbe 失败、镜像拉取中、Init 容器没完成。

---

## 十、Troubleshooting

### 现象 1：Service 访问 502 / connection refused

```bash
# 1. 看 Endpoints
kubectl get endpoints <service>
# 空 → selector 没匹配到 Pod
# 有 IP → Pod 存在但 readinessProbe 失败

# 2. 看 Pod READY
kubectl get pods
# READY N/M 不一致 → 某容器没就绪

# 3. 看 Pod 日志
kubectl logs <pod> -c <container>
```

### 现象 2：HPA 不工作（始终显示 unknown / 不扩容）

```bash
# 1. 看 HPA 状态
kubectl describe hpa <name>
# 看 Conditions 和 Events

# 2. 看 Metrics Server 是否工作
kubectl top pods
# 报错 → Metrics Server 没装好

# 3. 确认 resources.requests 设置了
kubectl get deployment <name> -o yaml | grep -A5 resources
```

### 现象 3：ConfigMap 改了应用没反应

```bash
# 环境变量方式：必须重启 Pod
kubectl rollout restart deployment <name>

# 挂载文件方式：
# 1. 看文件是否同步
kubectl exec <pod> -- cat /app/config/log_level
# 2. 应用是否监听文件变化（多数应用不会）
# → 重启 Pod 解决
```

### 现象 4：Pod 一直 ContainerCreating

```bash
kubectl describe pod <pod>
# 看 Events，常见：
#   MountVolume.SetUp failed → ConfigMap/Secret 名字写错
#   FailedScheduling → 资源不够
#   ImagePullBackOff → 镜像拉不下来
```

---

## 导航

⬅️ 上一篇：[11 CRD 与服务网格架构](11-crd-and-service-mesh-architecture.md)
➡️ 下一篇：[13 Kiali 可观测性面板](13-kiali-and-observability.md)

📚 相关文档：
- [04 网络与服务暴露](04-k8s-networking-and-service-types.md) — Service 类型基础
- [16 集群组件全景图](16-cluster-components-overview.md) — READY 2/2 在全景图的位置
- [11 CRD 与服务网格架构](11-crd-and-service-mesh-architecture.md) — CRD 深入
- [08 Helm Chart 详解](08-helm-chart-guide.md) — values.yaml 里的探针/资源/HPA 配置

