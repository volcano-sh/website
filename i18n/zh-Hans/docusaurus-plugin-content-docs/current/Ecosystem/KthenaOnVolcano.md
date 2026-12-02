---
title: "Kthena on Volcano"
sidebar_position: 10
---

## Kthena 简介

[Kthena](https://kthena.volcano.sh/) 是 Kubernetes 原生的大模型推理平台，也是 Volcano 的子项目。Kthena 通过 `ModelServing` 自定义资源管理模型推理负载（包括 Prefill/Decode 分离部署），并通过 Kthena Router 路由推理流量。

一个 `ModelServing` 包含一个或多个 `ServingGroup`。每个 ServingGroup 是一个完整的模型实例，由 `prefill`、`decode` 等角色组成，每个角色运行一个 Entry Pod 以及可选的 Worker Pod。

## 使用 Volcano 调度 Kthena 负载

Kthena 可以使用 Volcano 作为 `ModelServing` 负载的调度器，以利用 Volcano 的 Gang 调度、网络拓扑感知调度等能力。当 `spec.schedulerName` 为 `volcano` 时，Kthena 控制器会为每个 ServingGroup 创建一个 Volcano [PodGroup](../Concepts/PodGroup.md)，由 Volcano 统一调度该组内的所有 Pod。具体而言，Kthena 负载可以使用以下 Volcano 能力：

- **Gang 调度**：ServingGroup 内的所有 Pod 要么一起调度成功，要么都不调度。通过 `gangPolicy.minRoleReplicas`，可以只要求每个角色满足最少副本数。
- **网络拓扑感知调度**：通过 `networkTopology`，将同一 ServingGroup 或同一角色副本的 Pod 放置在同一网络层级内，集群拓扑由 Volcano `HyperNode` 资源描述。详见[网络拓扑感知调度](../KeyFeatures/NetworkTopologyAware.md)。
- **基于队列的资源共享**：在 ModelServing 上设置 `scheduling.volcano.sh/queue-name` 注解，即可将其 PodGroup 放入指定的 Volcano [Queue](../Concepts/Queue.md)。

Kthena 不会自动安装 Volcano。如需使用上述能力，请先在集群中[安装 Volcano](../GettingStarted/Installation.md)。角色级 Gang 调度和角色级网络拓扑需要 Volcano v1.14 或更高版本。

以下示例将一个 Prefill/Decode 分离的 ModelServing 放入 `inference` 队列，并要求至少 2 个 prefill 副本和 1 个 decode 副本一起调度：

```yaml
apiVersion: workload.serving.volcano.sh/v1alpha1
kind: ModelServing
metadata:
  name: sample
  annotations:
    scheduling.volcano.sh/queue-name: inference
spec:
  schedulerName: volcano
  replicas: 1
  template:
    gangPolicy:
      minRoleReplicas:
        prefill: 2
        decode: 1
    roles:
      - name: prefill
        # ...
      - name: decode
        # ...
```

环境准备、详细配置和更多示例，请参考 [Kthena 的 Volcano 集成指南](https://kthena.volcano.sh/docs/next/ecosystem/volcano-integration)。
