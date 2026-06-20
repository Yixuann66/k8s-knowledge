# Helm 部署与 K8s 交互流程

> **适用阶段**：中级
> **前置知识**：[08 Helm Chart 详解](08-helm-chart-guide.md)
> **学习目标**：理解 helm upgrade --install 完整流程；理解 kubelet 拉镜像机制；掌握 kubeconfig 与证书体系
> **预计阅读**：15 分钟

> 从 helm install 到 Pod 运行的完整链路。

---

## 一、helm upgrade --install 完整流程

```
你执行: helm upgrade --install grpc-user-service ./grpc-user-service
    ↓
1. Helm 读取 Chart.yaml → 知道 Chart 名字和版本
    ↓
2. Helm 读取 values.yaml → 拿到所有配置值（镜像、端口、副本数等）
    ↓
3. Helm 渲染模板 → 把 values 的值填进 templates/*.yaml
   → 生成最终的 K8s YAML（Deployment + Service + ServiceAccount 等）
    ↓
4. Helm 发现 Release 不存在 → 自动切换为 Install 模式（--install 的作用）
    ↓
5. Helm 通过 ~/.kube/config 找到集群地址和证书 → 调用 K8s API
   → 把渲染好的 YAML 发送给 API Server
    ↓
6. API Server 收到请求
   → 存储到 etcd
   → Scheduler 决定 Pod 放哪个节点
   → kubelet 拉镜像、启动容器
    ↓
7. Helm 收到成功响应 → 输出 REVISION: 1, STATUS: deployed
```

---

## 二、kubelet 怎么知道从哪拉镜像

答案在 values.yaml 配置：

```yaml
image:
  repository: ethandeng139/grpc-user-service
  tag: "v1.0.0"
```

Helm 渲染时填进 deployment.yaml 模板：

```yaml
image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

最终生成的 YAML：

```yaml
image: ethandeng139/grpc-user-service:v1.0.0
```

kubelet 解析镜像名的规则：

| 镜像名格式 | 拉取位置 | 例子 |
|-----------|---------|------|
| `nginx` | docker.io/library/nginx | 官方镜像 |
| `ethandeng139/grpc-user-service` | docker.io/ethandeng139/grpc-user-service | 用户/组织镜像 |
| `harbor.company.com/team/app` | harbor.company.com | 私有仓库 |

---

## 三、Helm 常用查看命令

```bash
# 查看渲染后的 YAML（不部署）
helm template grpc-user-service ./grpc-user-service

# 查看已安装的 Release 列表
helm list

# 查看 Release 的历史版本
helm history grpc-user-service

# 查看 Release 的当前配置值
helm get values grpc-user-service

# 查看渲染后的完整 YAML（已部署的）
helm get manifest grpc-user-service

# 查看 Release 的所有信息（values + manifest + notes）
helm get all grpc-user-service
```

---

## 四、port-forward 工作原理

```bash
kubectl port-forward $POD_NAME 8080:50051
```

```
Mac localhost:8080 → kubectl 进程 → K8s API Server → kubelet → Pod:50051
```

在本地和 Pod 之间建立一条 TCP 隧道，用于开发调试。生产环境不会用这个，而是用 Service 或 Ingress/Gateway 暴露服务。

---

## 五、部署验证结果

```
kubectl get pods
NAME                                READY   STATUS    RESTARTS   AGE
grpc-user-service-79c99d764-8gf6d   1/1     Running   0          3m
grpc-user-service-79c99d764-8splq   1/1     Running   0          3m

kubectl get svc
NAME                TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)     AGE
grpc-user-service   ClusterIP   10.103.94.32   <none>        50051/TCP   3m
kubernetes          ClusterIP   10.96.0.1      <none>        443/TCP     30m

helm list
NAME                    NAMESPACE       REVISION        STATUS
grpc-user-service       default         1               deployed

helm history grpc-user-service
REVISION        STATUS          CHART                   DESCRIPTION
1               deployed        grpc-user-service-0.1.0 Install complete

helm get values grpc-user-service
USER-SUPPLIED VALUES:
null              ← 没有传自定义 values 文件，用的全是 values.yaml 默认值
```

### 关键信息解读

| 输出 | 含义 |
|------|------|
| 2 个 Pod | values.yaml 里 replicaCount: 2 |
| ClusterIP 10.103.94.32 | 集群内部 IP，只有集群内能访问 |
| REVISION 1 | 第一次安装 |
| USER-SUPPLIED VALUES: null | 没有用 `-f values-prod.yaml`，全部默认值 |

---

## 六、下一步：Istio 服务网格

安装 Istio 后，每个 Pod 会自动注入一个 sidecar 代理（Envoy），所有网络流量都经过 sidecar：

```
之前: Client → Service → Pod
之后: Client → Service → Envoy Sidecar → Pod
```

好处：流量管理、可观测性、安全（mTLS）、灰度发布 —— 全部不用改业务代码。

---

## 七、常见面试题

**Q1：helm upgrade --install 为什么是 CI/CD 推荐用法？**

--install 让命令**幂等**：不存在 → install，存在 → upgrade。CI 管道不需要判断"是否首次部署"，统一用一条命令。配合 `--wait --timeout` 可以等到所有 Pod Ready 才返回成功。

**Q2：kubelet 是怎么知道从哪个仓库拉镜像的？**

镜像名解析规则（详见第二节表格）：
- `nginx` → docker.io/library/nginx（官方）
- `user/repo` → docker.io/user/repo（个人/组织）
- `registry.io/team/app` → registry.io/team/app（私有）

私有仓库拉镜像需要 `imagePullSecrets`，通过 `kubectl create secret docker-registry` 创建。

**Q3：kubeconfig 里的 context 是什么？为什么需要它？**

context = cluster + user + namespace 的组合。
- 一个 kubeconfig 可以管多个集群
- 一个集群可以有多个 user（不同权限）
- context 把"用哪个 user 连哪个 cluster"打包起来

`kubectl config use-context prod` 切换到生产集群。

**Q4：port-forward 是怎么工作的？为什么不能生产用？**

`kubectl port-forward` 在本地起一个进程，通过 API server 中转到 Pod：
```
Mac localhost:8080 → kubectl 进程 → API server → kubelet → Pod:50051
```
- 单连接、单点（kubectl 挂了就断）
- 性能差（每个字节过 API server）
- 仅用于调试。生产用 Service / Ingress / Gateway。

---

## 八、Troubleshooting

### 现象 1：`helm upgrade` 卡住不返回

```bash
# Pod 起不来，--wait 一直等
# 1. 加 --timeout 限制
helm upgrade --install xxx ./chart --timeout 2m

# 2. 另开窗口看 Pod
kubectl get pods -w
kubectl describe pod <pending-pod>

# 3. 常见原因：镜像拉不下来、资源不够、健康检查失败
```

### 现象 2：ImagePullBackOff

```bash
# 1. 看具体错误
kubectl describe pod <pod>
# 找 Events 部分：
#   Failed to pull image "xxx": rpc error: code = Unknown desc = Error response from daemon: pull access denied

# 原因 1：镜像名拼错
# 原因 2：私有仓库没配 imagePullSecrets
# 原因 3：网络访问不到 registry
```

### 现象 3：`error: You must be logged in to the server`

```bash
# kubeconfig 过期或证书失效
# 1. 重新生成 kubeconfig
ssh 192.168.64.7
sudo cat /etc/kubernetes/admin.conf > ~/.kube/config

# 2. 检查 context
kubectl config current-context
```

### 现象 4：port-forward 报 `Unable to listen on port`

```bash
# 本地端口被占用
# 1. 换个端口
kubectl port-forward pod/xxx 18080:50051

# 2. 找占用进程
lsof -i :8080
```

---

## 导航

⬅️ 上一篇：[08 Helm Chart 详解](08-helm-chart-guide.md)
➡️ 下一篇：[10 Istio 服务网格详解](10-istio-service-mesh.md)

📚 相关文档：
- [08 Helm Chart 详解](08-helm-chart-guide.md) — Chart 结构与模板语法
- [05 CI/CD 自动化](05-enterprise-cicd-workflow.md) — CI 里 helm upgrade 的实战
- [10 Istio 服务网格](10-istio-service-mesh.md) — 部署完 Helm 后下一步

