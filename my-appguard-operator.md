# 云原生应用自愈与守护系统

## 项目介绍
my-appguard-operator 是一款基于 Kubernetes Operator 模式的应用自愈与守护系统，通过自定义资源（CRD）声明式定义应用期望状态，依托 Reconcile 调谐循环持续守护部署稳定性。系统内置多维健康监控与分级自愈引擎，支持 OOM 异常识别、CrashLoopBackOff 故障隔离与诊断副本生成，并原生暴露 Prometheus 监控指标，实现无状态应用从部署、监控到故障自愈的全生命周期自动化管理。

## 自愈能力运行实证
以下为三种典型场景的集群运行输出摘要，完整验证步骤见 **[部署文档](docs/deployment-guide.md)**。

### 声明式部署自动生成资源
```
kubectl apply -f config/samples/sample-basic.yaml
appguard.appguard.devops.com/sample-demo created

kubectl get deployment,service
NAME                            READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/sample-demo     3/3     3            3           15s

NAME                    TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/sample-demo     ClusterIP   10.43.120.10    <none>        8080/TCP   15s
```

### OOMKilled 异常识别与告警
```
kubectl describe appguard sample-demo
Status:
Healing Records:
Type:    OOM_WARNING
Pod:     sample-demo-7f98d7c6b4-x2k9p
Reason:  OOMKilled
Message: Pod因内存超限被终止，建议调大resources.limits.memory
Time:    2026-07-12T10:24:18Z
```

### CrashLoopBackOff 级联恢复
```
kubectl get pods
NAME                             READY   STATUS             RESTARTS   AGE
sample-demo-7f98d7c6b4-z8q7m     1/1     Running            0          2m
sample-demo-7f98d7c6b4-k3h2d     1/1     Running            0          2m
sample-demo-diagnostic-8x2f9     1/1     Running            0          45s
# 故障Pod已自动隔离，流量切至健康副本，诊断Pod已生成供排障
```

## 设计亮点

- **声明式应用编排与状态守护**：定义 AppGuard CRD 抽象应用部署语义，通过 Reconcile 调谐循环持续对齐期望状态，自动托管 Deployment 与 Service 全生命周期，用户仅需维护一份 YAML 即可完成应用管理，规避人工配置漂移风险。
- **分级自愈引擎与故障诊断能力**：突破 K8s 原生重启探针能力边界，内置状态监听器实时追踪 OOMKilled、CrashLoopBackOff 等异常；支持资源告警与级联恢复两级策略，故障时自动隔离异常 Pod、切离业务流量并生成诊断副本，兼顾业务可用性与排障效率。
- **云原生可观测性原生适配**：遵循 Prometheus 规范暴露自定义运维指标，覆盖调谐次数、自愈触发数、异常 Pod 统计等核心维度；无需额外适配即可对接 Grafana 可视化体系，可与自研监控平台无缝打通。

## 目录结构
```plaintext
my-appguard-operator/
├── README.md                       # 项目总览、核心功能说明、快速开始指引
├── changelog.md                    # 版本迭代记录
├── license.md                      # 开源许可证
├── go.mod                          # Go 模块依赖管理
├── go.sum                          # 依赖版本校验文件
├── main.go                         # Operator 主入口程序
├── Makefile                        # 构建、生成、部署、测试统一命令入口
├── Dockerfile                      # Operator 镜像构建定义
├── api/                            # CRD API 类型定义
│   └── v1/
│       ├── appguard_types.go       # AppGuard CR 的 Spec/Status 结构体定义
│       └── groupversion_info.go    # API 组版本注册信息
├── controllers/                    # 控制器核心逻辑实现
│   ├── appguard_controller.go      # Reconcile 调谐主循环入口
│   ├── health_monitor.go           # Pod 状态与资源使用率监听检测
│   └── self_healing.go             # 自愈引擎：诊断副本生成、流量切换
├── pkg/                            # 内部公共工具包
│   ├── metrics/                    # Prometheus 自定义指标封装
│   ├── diagnosis/                  # 诊断 Pod 模板与生成逻辑
│   └── event/                      # K8s 事件与状态记录封装
├── config/                         # K8s 配置清单（Kubebuilder 标准目录）
│   ├── crd/                        # CRD 定义文件（自动生成）
│   ├── rbac/                       # 角色与权限配置
│   ├── manager/                    # Operator 自身 Deployment 配置
│   └── samples/                    # 示例 CR 与场景化演示
│       ├── sample-basic.yaml       # 基础应用声明示例
│       └── sample-self-healing.yaml # 自愈场景演示配置
├── deploy/                         # 一键部署聚合资产（由 config/ 生成）
│   ├── install.yaml                # 全量安装清单
│   └── uninstall.sh                # 资源清理脚本
├── docs/                           # 项目文档
│   ├── deployment-guide.md         # 部署与安装详细步骤
│   ├── architecture/               # 架构图目录
│   │   └── arch.png                # 控制循环、自愈流程架构图
│   ├── cr-reference.md             # CRD 字段完整参考手册
│   └── possible_problems.md        # 常见问题排查方案
└── tests/                          # 测试用例
├── e2e/                        # 端到端场景测试
└── integration/                # 模块集成测试
```

## 技术栈与实现

| 技术选型 | 工程落地应用 |
|---------|--------------|
| Go | 基于 Kubebuilder 框架开发控制器核心逻辑，实现 Reconcile 调谐、状态监听与自愈引擎，代码分层解耦，支持单元测试覆盖 |
| Kubernetes CRD | 定义 AppGuard v1 自定义资源，规范 Spec 期望状态与 Status 运行字段，实现声明式应用配置管理 |
| Kubebuilder | 脚手架生成标准化项目骨架，通过 controller-gen 自动生成 CRD 清单与 RBAC 权限，遵循 Operator 开发最佳实践 |
| Prometheus | 内置自定义指标注册器，暴露调谐总次数、自愈触发数等运维指标，原生适配 Prometheus 拉取模型 |
| Docker | 采用多阶段构建与 Distroless 轻量基础镜像，缩减镜像体积，配置非 root 用户运行，遵循权限最小化原则 |
| Kustomize | 基于 Kustomize 组织部署配置，支持多环境叠加渲染，一键生成聚合安装清单实现快速部署 |
| Ginkgo | 编写控制器单元测试与集成测试用例，覆盖核心调谐逻辑与典型自愈场景，保障功能稳定性 |

## 快速开始

详细部署步骤、环境依赖与常见问题排查详见 **[部署文档](docs/deployment-guide.md)**。

### 核心分支说明
| 分支名 | 功能说明 |
|-------|---------|
| feature/operator-core | CRD 定义 + Reconcile 主循环 + 基础应用部署管理 |
| feature/self-healing-engine | 智能自愈引擎：Pod 状态监控、OOM 分析、CrashLoopBackOff 级联恢复逻辑 |
| feature/metrics-exporter | Prometheus 自定义指标定义、/metrics 端点暴露、可观测性埋点 |
| feature/deployment-packaging | Dockerfile 镜像构建、RBAC 权限配置、K8s 部署清单编写与一键部署脚本 |
| docs/user-guide | 全量项目文档（部署指南、CRD 参考、架构说明、FAQ） |

## 文档入口
- 部署文档：[deployment-guide.md](docs/deployment-guide.md)
- CRD 字段参考：[cr-reference.md](docs/cr-reference.md)
- 常见问题排查：[possible_problems.md](docs/possible_problems.md)
