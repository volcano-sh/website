---
title: "Headlamp on Volcano"
sidebar_position: 9
---

## Headlamp 简介

[Headlamp](https://headlamp.dev/) 是一款 Kubernetes Web UI，既可以作为桌面应用运行，也可以部署在集群内部。它支持插件机制，允许不同项目为自定义资源和运维工作流扩展专用视图。

Volcano Headlamp 插件将 Volcano 资源接入 Headlamp，使运维人员能够直接在 Kubernetes UI 中查看和管理批处理调度状态。对于希望以可视化方式操作 Volcano CRD、而不想在多条 `kubectl` 命令之间来回切换的用户来说，这一插件非常实用。

观看下方演示视频，了解 Headlamp 中的 Volcano 插件，包括插件目录、Volcano 资源页面、详情视图以及资源拓扑图集成。

<div style={{ position: 'relative', paddingBottom: '56.25%', height: 0, overflow: 'hidden', margin: '1rem 0' }}>
  <iframe
    title="Headlamp Volcano 插件演示"
    src="https://www.youtube-nocookie.com/embed/Mqm1EyAa7TY"
    style={{ position: 'absolute', top: 0, left: 0, width: '100%', height: '100%' }}
    frameBorder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    referrerPolicy="strict-origin-when-cross-origin"
    allowFullScreen
  />
</div>

## 环境要求

在使用该插件前，请确保已具备以下条件：

- 一个已[安装 Volcano](../GettingStarted/Installation.md) 的 Kubernetes 集群
- 可正常访问该集群的 kubeconfig
- 已安装桌面版或在集群中部署的 [Headlamp](https://headlamp.dev/docs/latest/installation/)

## 从 Headlamp 插件目录安装插件

如需体验该插件，请安装并打开 Headlamp，在 Headlamp 界面中进入插件目录（Plugin Catalog），搜索 `Volcano` 并安装 Volcano 插件，然后将 Headlamp 连接到已安装 Volcano 的 Kubernetes 集群。

![Headlamp 插件目录中的 Volcano 插件](/img/headlamp/volcano-plugin-catalog.png)

插件加载完成后，Headlamp 左侧边栏中会出现 `Volcano` 分组。

![Headlamp 侧边栏中的 Volcano 分组](/img/headlamp/volcano-sidebar.png)

## 支持的 Volcano 资源

该插件会在 Headlamp 侧边栏中新增独立的 `Volcano` 分组，并为以下核心 Volcano 资源提供列表页和详情页：

| 资源 | API 组 |
| ---- | ------ |
| Volcano Job | `batch.volcano.sh/v1alpha1` |
| Queue | `scheduling.volcano.sh/v1beta1` |
| PodGroup | `scheduling.volcano.sh/v1beta1` |
| JobTemplate | `flow.volcano.sh/v1alpha1` |
| JobFlow | `flow.volcano.sh/v1alpha1` |

详情页会展示与调度密切相关的字段，例如作业状态、所属队列（Queue）、任务进度、PodGroup 阶段（Phase）、队列状态、生成的作业、Conditions 以及相关事件（Events）；同时还提供关联 Volcano 资源之间的快捷跳转链接，例如从 Volcano Job 直接跳转到对应的 Queue 或 PodGroup。

![Headlamp 中的 Volcano Jobs 列表](/img/headlamp/volcano-jobs-list.png)

## 在 Headlamp 中验证 Volcano 资源

安装好 Volcano 并加载插件后，可以创建新的或使用现有的 Volcano 工作负载。以下命令用于查看插件所展示的核心资源：

```shell
kubectl get vcjob -A
kubectl get queues
kubectl get podgroups -A
kubectl get jobtemplates -A
kubectl get jobflows -A
```

在 Headlamp 中展开侧边栏的 `Volcano` 分组，依次查看 Jobs、Queues、PodGroups、JobTemplates 和 JobFlows 页面。点击进入任意资源的详情页，即可查看其状态、关联资源、Conditions、事件及其他调度信息。

![Headlamp 中的 Volcano Job 详情](/img/headlamp/volcano-job-details.png)

## 在资源拓扑图中查看 Volcano 资源关系

该插件还将 Volcano 资源集成到了 Headlamp 的资源拓扑图（Resource Map）中，帮助运维人员直观理解调度资源之间的关联关系：

- Queue 层级结构展示父队列与子队列的归属关系
- Volcano Job 与其对应的 PodGroup 建立连接
- Pod 反向关联到拥有或标记它的 Volcano Job
- 可在拓扑图中直接查看 Queue 详情，而不会引入过于密集的队列到工作负载连线

打开 Headlamp 资源拓扑图并启用 Volcano 地图数据源，即可沿拓扑图从 Pod 追踪到 Volcano Job 与 PodGroup，或查看已调度工作负载所使用的 Queue 层级结构。

![Headlamp 资源拓扑图中的 Volcano 资源](/img/headlamp/volcano-resource-map.png)

## 清理测试工作负载

如果仅为了测试而创建了示例 Volcano 工作负载，验证完成后可将其删除。例如：

```shell
kubectl delete vcjob --all -n <namespace>
kubectl delete jobflows --all -n <namespace>
kubectl delete jobtemplates --all -n <namespace>
```

除非确认没有其他工作负载在使用，否则请勿删除共享的 Queue。

如需进行本地开发，请参考 [Volcano Headlamp 插件源码](https://github.com/headlamp-k8s/plugins/tree/main/volcano)。

## 参考文档

- [Volcano 安装指南](../GettingStarted/Installation.md)
- [Headlamp 安装文档](https://headlamp.dev/docs/latest/installation/)
- [Headlamp 插件构建与发布](https://headlamp.dev/docs/latest/development/plugins/building/)
- [Volcano Headlamp 插件](https://github.com/headlamp-k8s/plugins/tree/main/volcano)
