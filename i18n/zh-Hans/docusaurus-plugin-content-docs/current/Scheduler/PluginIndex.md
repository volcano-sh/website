---
title: "Plugin Index"
sidebar_position: 3
---

This page lists every plugin built into Volcano: what each one does, the first release that registered it, whether it's on by default, and where its guide lives. Every name was checked against Volcano v1.16.0, both through the scheduler's own config parser and in a running scheduler. The [method](#how-this-index-was-built) is at the end, so the table can be rebuilt for each release.

Volcano has two kinds of plugin, and they're configured in different places:

- **Scheduler plugins** go in the `tiers[].plugins` list of `volcano-scheduler.conf`, inside the `volcano-scheduler-configmap` ConfigMap. They decide queue order, job order, node filtering, scoring and eviction. See [How to Configure Scheduler](../UserGuide/user_guide_how_to_configure_scheduler.md).
- **Job plugins** go in `spec.plugins` of a Volcano Job. The job controller runs them while it creates the Job's Pods, Services and Secrets. The scheduler never sees them.

## Scheduler plugins

**Since** is the first stable release whose `pkg/scheduler/plugins/factory.go` registers the plugin. **Default** marks the nine plugins in the scheduler config that ships with v1.16.0.

| Name in config | Purpose | Since | Default | Guide |
| --- | --- | --- | --- | --- |
| `binpack` | Packs Pods onto already-busy nodes, keeping whole nodes free for large jobs | v0.3.0 | yes | [binpack](./Plugins/binpack.md) |
| `capacity` | Queue quotas with `capability`, `deserved` and `guarantee`, hierarchical queues, reclaim between queues. An alternative to `proportion`: enable one or the other | v1.9.0 | | [capacity](../UserGuide/user_guide_how_to_use_capacity_plugin.md), [hierarchical queues](../KeyFeatures/HierarchicalQueue.md) |
| `cdp` | Cooldown protection: newly started Pods of elastic jobs can't be preempted or reclaimed for a set period | v1.7.0 | | [cdp](../UserGuide/user_guide_how_to_use_cdp_plugin.md) |
| `conformance` | Never picks `kube-system` Pods, or Pods with the `system-cluster-critical` / `system-node-critical` priority class, as eviction victims | v0.3.0 | yes | none |
| `deviceshare` | GPU number, GPU sharing, vGPU and vNPU allocation: node filtering and scoring for device requests | v1.9.0 | | [GPU number](../UserGuide/user_guide_how_to_use_gpu_number.md), [GPU sharing](../UserGuide/user_guide_how_to_use_gpu_sharing.md), [vGPU](../UserGuide/user_guide_how_to_use_volcano_vgpu.md), [vNPU](../UserGuide/user_guide_how_to_use_vnpu.md) |
| `drf` | Dominant Resource Fairness ordering between jobs, optionally hierarchical | v0.3.0 | yes | [drf](./Plugins/drf.md) |
| `extender` | Calls an external HTTP service for filtering, scoring, eviction and enqueue decisions (`extender.urlPrefix`, `extender.*Verb`) | v1.6.0 | | [extender](../UserGuide/user_guide_how_to_use_extender.md) |
| `fairshare` | Fair share between namespaces inside selected queues, based on past usage that decays over time (4-hour half-life by default) | v1.16.0 | | none yet ([website#501](https://github.com/volcano-sh/website/issues/501)) |
| `gang` | All-or-nothing scheduling: a job starts only when `minAvailable` Pods can be placed | v0.3.0 | yes | [gang](./Plugins/gang.md) |
| `group-topology-affinity` | PodGroup anti-affinity across HyperNode tiers (`spec.topologyAffinity`) | v1.16.0 | | [PodGroup anti-affinity](https://github.com/volcano-sh/volcano/blob/v1.16.0/docs/user-guide/how_to_use_podgroup_anti_affinity.md) |
| `network-topology-aware` | Keeps a job or subGroup inside one HyperNode domain (`spec.networkTopology`) | v1.12.0 | | [network topology aware scheduling](../UserGuide/user_guide_how_to_use_network_topology_aware_scheduling.md) |
| `nodegroup` | Ties queues to node groups (the `volcano.sh/nodegroup-name` node label) with affinity and anti-affinity. `strict` defaults to `true`, which rejects unlabeled nodes for every queue | v1.9.0 | | [nodegroup](../UserGuide/user_guide_how_to_use_nodegroup_plugin.md) |
| `nodeorder` | Kubernetes node scoring (least/most allocated, balanced allocation, node and Pod affinity, taint toleration, image locality), each with its own weight | v0.3.0 | yes | [nodeorder](./Plugins/nodeorder.md) |
| `numa-aware` | Aligns CPU placement with NUMA nodes according to the kubelet topology manager policy | v1.4.0 | | [numa-aware](./Plugins/numa_aware.md), [NUMA-aware guide](../UserGuide/user_guide_how_to_use_numa_aware.md) |
| `overcommit` | Lets jobs enter the queue beyond idle capacity by a factor (`overcommit-factor`, default 1.2) | v1.2.0 | yes | mentioned in [How to Configure Scheduler](../UserGuide/user_guide_how_to_configure_scheduler.md) |
| `pdb` | Respects PodDisruptionBudgets when choosing preemption and reclaim victims | v1.9.0 | | none |
| `predicates` | Kubernetes node filters (resources, ports, affinity, taints, volumes, Dynamic Resource Allocation) plus GPU filters | v0.3.0 | yes | [predicates](./Plugins/predicates.md) |
| `priority` | Orders jobs and tasks by PriorityClass, and preempts by priority | v0.3.0 | yes | [priority](./Plugins/priority.md) |
| `proportion` | Splits cluster resources between queues by `weight`, with reclaim between queues. An alternative to `capacity` | v0.3.0 | yes | [proportion](./Plugins/proportion.md) |
| `rescheduling` | Chooses victims for the `shuffle` action (strategy `lowNodeUtilization`) | v1.6.0 | | none |
| `resource-strategy-fit` | Per-resource scoring strategies (`MostAllocated`, `LeastAllocated`) and scarce-resource avoidance | v1.13.0 | | [resource-strategy-fit](../UserGuide/user_guide_how_to_use_resource_strategy_fit_plugin.md) |
| `resourcequota` | Keeps a job in the queue while its namespace `ResourceQuota` can't fit the job's `minResources` | v1.6.0 | | none |
| `sla` | Job waiting-time SLA (`sla-waiting-time`): jobs past their limit are ordered first and allowed to enqueue and pipeline | v1.2.0 | | [sla](./Plugins/sla.md) |
| `task-topology` | Places tasks of one job together or apart by task affinity, for example parameter servers and workers | v1.3.0 | | [task-topology](./Plugins/tasktopology.md), [task topology guide](../UserGuide/user_guide_how_to_use_task_topology_plugin.md) |
| `tdm` | Time-division multiplexing: revocable zones (`tdm.revocable-zone.*`) shared on a schedule | v1.2.0 | | [tdm](./Plugins/tdm.md) |
| `usage` | Filters and scores nodes by their measured load (`thresholds`, `usage.weight`) | v1.6.0 | | partly in [load-aware descheduling](../KeyFeatures/LoadAwareDescheduling.md) |

### Agent scheduler

The agent scheduler (image `volcanosh/vc-agent-scheduler`, added in v1.14.0) has a registry of its own, in `pkg/agentscheduler/plugins/factory.go`, holding just `predicates` and `nodeorder`. It's off by default; the Helm value `custom.agent_scheduler_enable` turns it on. Its config is the `agent-scheduler.conf` key of the `<release>-agent-scheduler-configmap` ConfigMap, and the default config enables exactly those two plugins.

## Job plugins

**Since** is the first stable release whose `pkg/controllers/job/plugins/factory.go` registers the plugin.

| Name in `spec.plugins` | What it adds to the Job | Since | Guide |
| --- | --- | --- | --- |
| `env` | `VK_TASK_INDEX` and `VC_TASK_INDEX` environment variables on each Pod | v0.3.0 | [env](../UserGuide/user_guide_how_to_use_env_plugin.md) |
| `svc` | A headless Service, a host-file ConfigMap and an optional NetworkPolicy | v0.3.0 | [svc](../UserGuide/user_guide_how_to_use_svc_plugin.md) |
| `ssh` | A generated SSH key Secret mounted in every Pod, for password-less SSH between tasks | v0.3.0 | [ssh](../UserGuide/user_guide_how_to_use_ssh_plugin.md) |
| `tensorflow` | `TF_CONFIG` for parameter server, worker, chief and evaluator tasks | v1.5.0 | [TensorFlow on Volcano](../Ecosystem/TensorFlowOnVolcano.md) |
| `mpi` | MPI master and worker wiring and the host list (uses `ssh` and `svc`) | v1.6.0 | [mpi](../UserGuide/user_guide_how_to_use_mpi_plugin.md) |
| `pytorch` | `MASTER_ADDR`, `MASTER_PORT`, `WORLD_SIZE` and `RANK` for PyTorch distributed training | v1.7.0 | [pytorch](../UserGuide/user_guide_how_to_use_pytorch_plugin.md) |
| `hcclrank` | The HCCL rank annotation on each Pod of an Ascend NPU job | v1.12.3 | none |
| `ray` | Head and worker wiring, plus Services, for a Ray cluster run as a Volcano Job | v1.13.0 | [ray](../UserGuide/user_guide_how_to_use_ray_plugin.md) |

`hcclrank` arrived in a patch release. It's in v1.12.3 and every later release, but not in v1.12.0 to v1.12.2.

## Things that catch people out

**A misspelled scheduler plugin is skipped silently.** With a made-up name, `bogus-plugin`, in its config, the v1.16.0 scheduler started normally. It logged one error per scheduling session and kept running without the plugin:

```text
E1203 ... framework.go:74] Failed to get plugin bogus-plugin.
```

So if a plugin seems to do nothing, look for this line first. It also appears when a guide is followed on a release that predates the plugin, which is why the **Since** column matters. That exact mix-up happened once already: the website described `nodegroup` while v1.8 was current, but the plugin was only registered in v1.9.0 ([volcano#3091](https://github.com/volcano-sh/volcano/issues/3091)).

A misspelled job plugin behaves differently. The admission webhook rejects the Job:

```text
admission webhook "validatejob.volcano.sh" denied the request: unable to find job plugin: sshh;
```

**Turning on `nodegroup` can stop all scheduling.** For the runtime check, the scheduler config enabled every plugin in the table except `capacity` (it competes with `proportion`) and `extender` (it needs an external service). None of the nodes had a `volcano.sh/nodegroup-name` label. A plain two-Pod Volcano Job then stayed Pending:

```text
Node: 0/9 nodes are unavailable: 1 node(s) didn't match Pod's node affinity/selector, 8 node group label not found.
```

The one node was the control plane, which the Job's own `nodeSelector` excluded. The other eight were rejected by `nodegroup`. Label your nodes before enabling it, or set `strict: false` (see the [nodegroup guide](../UserGuide/user_guide_how_to_use_nodegroup_plugin.md)).

**Plugins from outside the tree.** A scheduler started with `--plugins-dir` can load plugins built separately. Those aren't covered here.

## How this index was built

```mermaid
flowchart LR
    F1["volcano: pkg/scheduler/plugins/factory.go"] --> L["registered names"]
    F2["volcano: pkg/controllers/job/plugins/factory.go"] --> L
    F3["volcano: pkg/agentscheduler/plugins/factory.go"] --> L
    L --> V["same files at every stable tag"] --> SINCE["Since column"]
    L --> W["website: grep docs/"] --> GUIDE["Guide column"]
    SINCE --> IDX["this page"]
    GUIDE --> IDX
    L --> RT["runtime check:<br/>all names in one scheduler config"] --> IDX
```

Steps 1 and 2 run in a clone of `volcano-sh/volcano` with tags fetched:

```shell
# 1. names registered at the current checkout
grep -oE 'RegisterPluginBuilder\([a-z.]+\.PluginName' pkg/scheduler/plugins/factory.go
grep -oE 'RegisterPluginBuilder\("[a-z]+"'          pkg/controllers/job/plugins/factory.go
grep -oE 'RegisterPluginBuilder\([a-z.]+\.PluginName' pkg/agentscheduler/plugins/factory.go
grep -rhoE 'PluginName\s*=\s*"[^"]+"' pkg/scheduler/plugins/*/     # the exact string for the config

# 2. first stable tag that registers a name; set FACTORY and NAME
#    scheduler: FACTORY=pkg/scheduler/plugins/factory.go       NAME=fairshare
#    job:       FACTORY=pkg/controllers/job/plugins/factory.go NAME='"ray"'
for t in $(git tag | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+$' | sort -V); do
  git show "$t:$FACTORY" 2>/dev/null | grep -qw -- "$NAME" && { echo "$t"; break; }
done
```

Step 3 runs in a clone of `volcano-sh/website`:

```shell
# 3. pages that configure or describe the plugin
grep -rl -- 'name: fairshare' docs/
```

For the runtime check, put every name into one scheduler config together with a deliberately wrong name. Restart the scheduler, and confirm the wrong name is the only one in a `Failed to get plugin` line.
