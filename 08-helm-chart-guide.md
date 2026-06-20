# Helm Chart 详解

> **适用阶段**：中级
> **前置知识**：[07 Docker 镜像构建](07-docker-image-and-build.md)、K8s 基础资源（Deployment/Service/ConfigMap）
> **学习目标**：理解 Helm 解决什么问题；看懂 Chart 目录结构、values.yaml、模板语法；掌握 Release/Revision 概念；能写出生产级 Chart
> **预计阅读**：40 分钟

> 基于 grpc-user-service Chart，逐文件逐字段解读。

---

## 一、Chart 目录结构

```
grpc-user-service/
├── Chart.yaml              ← Chart 元信息
├── values.yaml             ← 变量值（核心配置文件）
├── charts/                 ← 子 Chart 依赖
└── templates/
    ├── _helpers.tpl        ← 公共模板函数
    ├── deployment.yaml     ← Deployment 模板
    ├── service.yaml        ← Service 模板
    ├── ingress.yaml        ← Ingress 模板
    ├── serviceaccount.yaml ← 服务账号模板
    ├── hpa.yaml            ← 自动扩缩容模板
    ├── NOTES.txt           ← 安装后提示
    └── tests/              ← 测试模板
```

---

## 二、Chart.yaml

```yaml
apiVersion: v2                    # Helm Chart API 版本（v2 = Helm 3）
name: grpc-user-service           # Chart 名称
description: A Helm chart for Kubernetes
type: application                 # application = 可部署；library = 工具库
version: 0.1.0                    # Chart 自身的版本（改了模板就要升这个）
appVersion: "1.16.0"              # 应用的版本（改了代码就要升这个）
```

### version vs appVersion

```
version    = Chart 模板的版本（改 YAML 模板时升版本）
appVersion = 应用程序的版本（改 Go 代码时升版本）

例如：
  你改了 deployment.yaml 加了个环境变量 → version: 0.1.0 → 0.2.0
  你改了 Go 代码发布新版本            → appVersion: 1.0.0 → 1.1.0
```

---

## 三、values.yaml（核心配置）

### 完整字段解读

```yaml
# ---- 副本数 ----
replicaCount: 2
# 要跑几个 Pod
# 生产：建议 3+（高可用）

# ---- 镜像 ----
image:
  repository: ethandeng139/grpc-user-service
  pullPolicy: IfNotPresent
  tag: "v1.0.0"
# repository: 镜像地址（Docker Hub / Harbor）
# pullPolicy:
#   IfNotPresent  = 本地有就用本地的，没有才拉（默认，推荐）
#   Always        = 每次都重新拉（latest 标签时必须用）
#   Never         = 只用本地的，不拉
# tag: 镜像版本，必须锁定，不用 latest
# 生产：tag 要和 Git tag 对应，可追溯

# ---- 镜像拉取密钥 ----
imagePullSecrets: []
# 私有仓库（Harbor）需要配置：
# imagePullSecrets:
#   - name: harbor-registry-key
# 创建密钥：kubectl create secret docker-registry harbor-registry-key ...

# ---- 名称覆盖 ----
nameOverride: ""
fullnameOverride: ""
# 覆盖自动生成的资源名称，一般不需要改

# ---- 服务账号 ----
serviceAccount:
  create: false
  automount: true
  annotations: {}
  name: ""
# create: 是否创建 ServiceAccount
# 生产：建议 create: true，给每个应用独立的身份
# automount: 自动挂载 API 凭证到 Pod（需要调 K8s API 时开启）

# ---- Pod 注解和标签 ----
podAnnotations: {}
podLabels: {}
# annotations: 注解（存储元信息，如监控采集配置）
#   podAnnotations:
#     prometheus.io/scrape: "true"
#     prometheus.io/port: "9090"
# labels: 额外标签（用于筛选、分类）

# ---- 安全上下文 ----
podSecurityContext: {}
# Pod 级别的安全设置
# 生产：
#   podSecurityContext:
#     runAsNonRoot: true     # 不允许 root 运行
#     runAsUser: 1000        # 以 UID 1000 运行
#     fsGroup: 2000          # 文件系统组

securityContext: {}
# 容器级别的安全设置
# 生产：
#   securityContext:
#     capabilities:
#       drop: [ALL]          # 删除所有 Linux capabilities
#     readOnlyRootFilesystem: true  # 只读文件系统
#     allowPrivilegeEscalation: false

# ---- Service ----
service:
  type: ClusterIP
  port: 50051
# type:
#   ClusterIP     = 集群内访问（默认，微服务用这个）
#   NodePort      = 节点端口暴露（开发测试）
#   LoadBalancer  = 云负载均衡器（生产对外暴露）
# port: Service 监听的端口

# ---- Ingress ----
ingress:
  enabled: false
# HTTP 入口路由，后面用 Istio Gateway 替代

# ---- 资源限制 ----
resources:
  limits:
    cpu: 500m
    memory: 256Mi
  requests:
    cpu: 100m
    memory: 128Mi
# requests: 调度时保证分配的最少资源（影响 Pod 调度到哪个节点）
# limits: 容器最多能用的资源（超过会被限制或杀掉）
# cpu: 100m = 0.1 核，1000m = 1 核
# memory: 128Mi = 128MB
# 生产：必须设置！不设 = 一个服务能吃光整个节点的资源

# ---- 健康检查 ----
livenessProbe:
  tcpSocket:
    port: 50051
readinessProbe:
  tcpSocket:
    port: 50051
# livenessProbe: 存活检查，失败了 K8s 重启容器
# readinessProbe: 就绪检查，失败了 K8s 把 Pod 从 Service 摘除（不转发流量）
#
# 探针类型：
#   httpGet     → HTTP 请求检查（REST 服务用）
#   tcpSocket   → TCP 端口检查（gRPC/数据库用）
#   exec        → 执行命令检查（自定义逻辑）
#   grpc        → gRPC 健康检查协议（K8s 1.24+）
#
# 生产常用参数：
#   livenessProbe:
#     tcpSocket:
#       port: 50051
#     initialDelaySeconds: 5    # 容器启动后等几秒开始检查
#     periodSeconds: 10          # 每 10 秒检查一次
#     failureThreshold: 3        # 连续失败 3 次才判定不健康
#     successThreshold: 1        # 成功 1 次就恢复

# ---- 自动扩缩容 ----
autoscaling:
  enabled: false
  minReplicas: 1
  maxReplicas: 100
  targetCPUUtilizationPercentage: 80
# HPA（Horizontal Pod Autoscaler）
# CPU 使用率达到 80% 时自动扩容
# 生产：建议开启，配合 resources.requests 设置合理阈值

# ---- 存储卷 ----
volumes: []
volumeMounts: []
# 挂载配置文件、密钥、持久化存储
# 生产：
#   volumes:
#     - name: config
#       configMap:
#         name: app-config
#     - name: tls-certs
#       secret:
#         secretName: tls-secret
#   volumeMounts:
#     - name: config
#       mountPath: /app/config
#     - name: tls-certs
#       mountPath: /app/certs
#       readOnly: true

# ---- 节点调度 ----
nodeSelector: {}
tolerations: []
affinity: {}
# nodeSelector: 指定 Pod 跑在什么节点上
#   nodeSelector:
#     disktype: ssd              # 只调度到有 SSD 的节点
#
# tolerations: 容忍度（允许调度到有污点的节点）
#   tolerations:
#     - key: "dedicated"
#       operator: "Equal"
#       value: "gpu"
#       effect: "NoSchedule"     # 允许调度到 GPU 节点
#
# affinity: 亲和性（更灵活的调度规则）
#   affinity:
#     podAntiAffinity:           # Pod 反亲和（分散部署）
#       preferredDuringSchedulingIgnoredDuringExecution:
#         - weight: 100
#           podAffinityTerm:
#             labelSelector:
#               matchLabels:
#                 app: grpc-user-service
#             topologyKey: kubernetes.io/hostname
#           # 同一个应用尽量分散到不同节点上
```

---

## 四、templates/deployment.yaml 模板语法

```yaml
# ---- 条件渲染 ----
{{- if not .Values.autoscaling.enabled }}
replicas: {{ .Values.replicaCount }}
{{- end }}
# 如果 HPA 没开，才写 replicas（HPA 开启后由 HPA 管理副本数）

# ---- 引用值 ----
image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
# image.tag 如果没设置，用 Chart.yaml 的 appVersion 作为默认值

# ---- 循环和渲染 ----
{{- with .Values.resources }}
resources:
  {{- toYaml . | nindent 12 }}
{{- end }}
# with: 切换上下文到 .Values.resources
# toYaml: 把 Go 对象转成 YAML 字符串
# nindent 12: 缩进 12 个空格（保证格式正确）

# ---- 空值判断 ----
{{- with .Values.volumeMounts }}
volumeMounts:
  {{- toYaml . | nindent 12 }}
{{- end }}
# with: 如果 volumeMounts 为空，整个块不渲染
```

---

## 五、templates/_helpers.tpl 公共函数

```yaml
# 定义名称函数
{{- define "grpc-user-service.fullname" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}
# 生成资源名称，截断 63 字符（K8s 名称限制）

# 定义公共标签
{{- define "grpc-user-service.labels" -}}
helm.sh/chart: {{ include "grpc-user-service.chart" . }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}
# 所有资源都带上这些标签，用于识别和管理

# 定义选择器标签
{{- define "grpc-user-service.selectorLabels" -}}
app.kubernetes.io/name: {{ include "grpc-user-service.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
# Service 的 selector 和 Deployment 的 matchLabels 必须一致
# 用同一个函数保证不会出错
```

---

## 六、Helm 版本管理机制

### Release 和 Revision

```
Release = 一次 Helm 安装实例（由名字标识）
Revision = Release 内的版本号（每次操作递增）

helm install  → REVISION 1
helm upgrade  → REVISION 2
helm rollback → REVISION 3（内容跟之前某个版本一样，但版本号递增）
```

### 升级（upgrade）

```
改了 values.yaml 或模板后执行：

  helm upgrade grpc-user-service ./grpc-user-service

Helm 的处理过程：
  1. 读取新的 values.yaml
  2. 渲染模板生成新 YAML
  3. 对比当前集群状态 vs 新 YAML（类似 kubectl apply 的三路合并）
  4. 只变更差异部分
     → 镜像版本变了 → 只换镜像，Service 不动
     → 副本数变了   → 只扩缩容，其他不动
  5. 滚动更新 Pod（先启新的再停旧的）

指定环境文件：
  helm upgrade grpc-user-service ./grpc-user-service -f values-prod.yaml
```

### 回滚（rollback）

```
升级出问题时回退：

  helm rollback grpc-user-service 1    # 回到 REVISION 1

回滚的特点：
  - 不删除历史记录
  - 回滚是创建一个新的 Revision
  - 内容跟目标版本一样，但版本号递增

  REVISION  STATUS      DESCRIPTION
  1         superseded  Install complete
  2         superseded  Upgrade complete（出了问题）
  3         deployed    Rollback to 1   ← 回滚 = 新的 REVISION
```

### 卸载（uninstall）

```
  helm uninstall grpc-user-service

  一条命令删除所有资源（Deployment + Service + Pod）
  Release 历史也一起删除
```

### CI/CD 最佳实践：upgrade --install

```
  helm upgrade --install grpc-user-service ./grpc-user-service

  --install 标志：
    不存在 → 自动 install
    已存在 → 自动 upgrade

  CI/CD 管道里不需要判断首次还是更新，统一用这条命令
```

---

## 七、Helm 常用命令速查

```bash
# 渲染模板（不部署，只看最终 YAML）
helm template <release-name> ./chart

# 安装
helm install <release-name> ./chart

# 安装（指定环境变量文件）
helm install <release-name> ./chart -f values-prod.yaml

# 升级（改了 values 或模板后）
helm upgrade <release-name> ./chart

# 升级并安装（推荐，不存在就安装，存在就升级）
helm upgrade --install <release-name> ./chart

# 回滚
helm rollback <release-name> <revision>

# 查看已安装的 Release
helm list

# 查看 Release 的历史版本
helm history <release-name>

# 查看 Release 的当前值
helm get values <release-name>

# 卸载
helm uninstall <release-name>

# 查看渲染后的 YAML（不安装）
helm template <release-name> ./chart > rendered.yaml
```

---

## 八、kubeconfig 与集群访问

### kubeconfig 是什么

kubectl / helm 的全局配置文件，固定在 `~/.kube/config`，记录了：
- 集群地址 + CA 证书（连接哪个集群）
- 用户证书（用什么身份）
- context（哪个用户连哪个集群）

### 为什么复制 kubeconfig 就能用

```
kubectl / helm 都是 K8s 的客户端工具
它们都读 ~/.kube/config 获取集群地址和认证信息
只要有正确的 kubeconfig，就能管理任何 K8s 集群
不管集群在本地虚拟机、阿里云、还是 AWS
```

### 集群节点上的证书

```
Master 上：
  /etc/kubernetes/admin.conf           ← 管理员证书（不应该分发）
  /etc/kubernetes/kubelet.conf         ← Master 的 kubelet 证书
  /etc/kubernetes/controller-manager.conf ← 控制器证书
  /etc/kubernetes/scheduler.conf       ← 调度器证书
  /etc/kubernetes/pki/                 ← 所有 CA 和组件证书

Worker 上：
  /etc/kubernetes/kubelet.conf         ← 只有 kubelet 证书
  /etc/kubernetes/bootstrap-kubelet.conf ← 临时引导证书（用完作废）
```

### 证书是怎么生成的

```
kubeadm init：
  1. 生成 CA 根证书
  2. 用 CA 签发各组件证书（API Server、etcd、kubelet 等）
  3. 每个组件用各自证书连接 API Server

kubeadm join：
  1. 用 token 连接 Master
  2. 发送 CSR（证书签名请求）
  3. Master 自动签发 kubelet 证书
  4. bootstrap 证书失效
```

### 企业 vs 学习环境

| | 学习环境 | 企业环境 |
|---|---|---|
| 证书方式 | kubeadm 自动生成 | Vault + cert-manager 管理 |
| kubeconfig 获取 | 从 master 复制 | 云平台下载 / OIDC 登录 |
| 权限 | admin（所有权限） | RBAC 最小权限 |
| 证书有效期 | 1 年 | 自动轮换 |
| 多集群管理 | 单个 config | 多 context 切换 |

---

## 七、生产环境 values.yaml 模板

```yaml
replicaCount: 3

image:
  repository: harbor.company.com/team/grpc-user-service
  pullPolicy: IfNotPresent
  tag: ""  # 由 CI/CD 注入，不用手动填

imagePullSecrets:
  - name: harbor-registry-key

serviceAccount:
  create: true
  automount: true

podSecurityContext:
  runAsNonRoot: true
  runAsUser: 1000

securityContext:
  capabilities:
    drop: [ALL]
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false

service:
  type: ClusterIP
  port: 50051

resources:
  limits:
    cpu: 1000m
    memory: 512Mi
  requests:
    cpu: 200m
    memory: 256Mi

livenessProbe:
  grpc:
    port: 50051
  initialDelaySeconds: 5
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  grpc:
    port: 50051
  initialDelaySeconds: 3
  periodSeconds: 5

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70

affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: grpc-user-service
          topologyKey: kubernetes.io/hostname
```

---

## 九、常见面试题

**Q1：Helm 解决了什么问题？为什么不用 kubectl apply？**

K8s 原生 YAML 是声明式的，但管理多环境时遇到痛点：
- 同一份 YAML 不同环境要改不同的值（副本数、镜像 tag、资源限制）
- 多个 YAML 文件之间的命名/标签要保持一致
- 升级、回滚没有版本管理

Helm 提供：模板（变量化）+ values（按环境）+ Release（版本管理 + 回滚）。

**Q2：version 和 appVersion 的区别？什么时候升哪个？**

- `version`：Chart 模板自身的版本（改 values.yaml、改 templates/*.yaml → 升 version）
- `appVersion`：应用程序版本（改业务代码、出新功能 → 升 appVersion）

例：业务代码没动，给 Chart 加了一个新的 ConfigMap 模板 → version++，appVersion 不变。

**Q3：helm upgrade 是怎么做到不停机的？**

Helm 把渲染后的新 YAML 通过 `kubectl apply` 三路合并：
1. 计算上次部署的 YAML（last release）
2. 新渲染的 YAML（current）
3. 集群里实际的 YAML（live）
4. 三路合并 → 只变更差异部分

Deployment 变更（如镜像 tag）触发 K8s 滚动更新：先起新 Pod → Ready 后停旧 Pod → 不停机。

**Q4：helm rollback 是怎么工作的？会重启 Pod 吗？**

rollback 不是"撤销 upgrade"，而是创建一个**新的 REVISION**，内容跟目标版本一样：

```
REVISION 1: v1（原始）
REVISION 2: v2（升级出 bug）
REVISION 3: v1（rollback 到 1，但版本号是 3）
```

会重启 Pod（触发新的滚动更新），但几秒内完成。

**Q5：selectorLabels 为什么用 helper 函数生成？**

Service 的 `selector` 和 Deployment 的 `spec.selector.matchLabels` 必须**完全一致**，否则 Service 找不到 Pod。手写容易出错（拼错、漏字段），用 `include "xxx.selectorLabels"` 保证一致。

---

## 十、Troubleshooting

### 现象 1：`helm install` 报 `rendered manifests contain a resource that already exists`

```
资源已存在但不在 Helm 管理下（可能是之前 kubectl apply 创建的）
```

解决：
```bash
# 方案 1：删除冲突资源
kubectl delete deployment xxx

# 方案 2：用 helm 接管（推荐）
# 给现有资源加 helm 标签
kubectl annotate deployment xxx meta.helm.sh/release-name=xxx
kubectl annotate deployment xxx meta.helm.sh/release-namespace=default
kubectl label deployment xxx app.kubernetes.io/managed-by=Helm
```

### 现象 2：模板渲染报 `nil pointer evaluating interface`

```bash
# 查看渲染后的 YAML，定位哪一行报错
helm template release ./chart

# 常见原因：
# 1. .Values.xxx.yyy 中 xxx 没定义 → 用 {{ .Values.xxx.yyy | default "..." }}
# 2. with 块里访问了上下文外的字段 → 用 $.Values.xxx
```

### 现象 3：升级后镜像没变

```bash
# image.tag 用了 Chart.yaml 的 appVersion 但忘了升
# 1. 看渲染后的 image
helm get manifest release | grep image:
# 2. 检查 Chart.yaml appVersion 和 values.yaml image.tag
# 3. tag 用 "" 时用 appVersion 作默认
```

### 现象 4：`helm upgrade` 后 Pod 没滚动更新

```bash
# Deployment spec 没变化（如只改了 ConfigMap 内容）
# 1. 在 Pod 模板加 checksum 注解强制刷新
annotations:
  checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}

# 2. 或主动 rollout restart
kubectl rollout restart deployment/xxx
```

---

## 导航

⬅️ 上一篇：[07 Docker 镜像构建与缓存机制](07-docker-image-and-build.md)
➡️ 下一篇：[09 Helm 部署与 K8s 交互流程](09-helm-deploy-and-interaction.md)

📚 相关文档：
- [09 Helm 部署交互](09-helm-deploy-and-interaction.md) — helm install/upgrade 实战
- [05 CI/CD 自动化](05-enterprise-cicd-workflow.md) — helm upgrade 在 CI 中的用法
- [12 核心概念深入](12-k8s-core-concepts-in-depth.md) — values.yaml 里的探针/资源/HPA

