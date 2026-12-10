---
title: "Kthena on Volcano"
sidebar_position: 10
---

## Kthena introduction

[Kthena](https://kthena.volcano.sh/) is a Kubernetes-native LLM inference platform and a sub-project of Volcano. It manages model serving workloads, including prefill/decode disaggregated deployments, with the `ModelServing` custom resource, and routes inference traffic with the Kthena router.

A `ModelServing` contains one or more `ServingGroup`s. Each ServingGroup is a complete model instance made up of roles, such as `prefill` and `decode`, and each role runs an entry pod and optional worker pods.

## Scheduling Kthena workloads with Volcano

Kthena can use Volcano as the scheduler for `ModelServing` workloads to leverage Volcano's scheduling capabilities such as gang scheduling and network topology-aware scheduling. When `spec.schedulerName` is `volcano`, the Kthena controller creates a Volcano [PodGroup](../Concepts/PodGroup.md) for each ServingGroup, so Volcano schedules all pods of the group together. Specifically, this provides Kthena workloads with the following Volcano capabilities:

- **Gang scheduling**: All pods of a ServingGroup are scheduled together, or none are. With `gangPolicy.minRoleReplicas`, you can require only a minimum number of replicas for each role.
- **Network topology aware scheduling**: With `networkTopology`, pods of a ServingGroup or of a role replica are placed within the same network tier, as described by Volcano `HyperNode` resources. See [Network Topology Aware Scheduling](../KeyFeatures/NetworkTopologyAware.md).
- **Queue-based resource sharing**: Set the `scheduling.volcano.sh/queue-name` annotation on a ModelServing to place its PodGroups in a Volcano [Queue](../Concepts/Queue.md).

Volcano is not installed with Kthena. To use these capabilities, [install Volcano](../GettingStarted/Installation.md) in your cluster. Role-level gang scheduling and role-level network topology require Volcano v1.14 or later.

The following example schedules a prefill/decode disaggregated ModelServing in the `inference` queue, and requires at least two prefill replicas and one decode replica to be scheduled together:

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

For prerequisites, configuration details and more examples, see the [Kthena Volcano integration guide](https://kthena.volcano.sh/docs/next/ecosystem/volcano-integration).
