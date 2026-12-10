---
title: "PodGroup Anti-Affinity User Guide"
---

## Why this exists

Say you serve one model with three replicas, and each replica spans several GPU servers. If all three replicas land under the same supernode, one bad switch takes out the entire service. Pod anti-affinity can't fix that well. It compares Pods one at a time, using node labels, and has no idea which Pods form a single inference instance or which nodes share a supernode.

PodGroup anti-affinity works on the whole instance instead. A rule on a PodGroup says "do not put me in a HyperNode domain that another matching PodGroup already uses". The domain is a tier of the HyperNode tree, such as `rack` or `supernode`. The `group-topology-affinity` scheduler plugin enforces it.

| | Pod anti-affinity | PodGroup anti-affinity |
| --- | --- | --- |
| Unit that is checked | one Pod | a whole PodGroup |
| Peers are found by | Pod labels | PodGroup labels (`podGroupSelector`) |
| Domain | a node label (`topologyKey`) | a HyperNode tier (`topologyTierName` / `topologyTier`) |
| Enforced by | the `predicates` and `nodeorder` plugins | the `group-topology-affinity` plugin |
| Knows about gang scheduling | no | yes, the group is placed or rejected as a whole |

```mermaid
flowchart LR
    subgraph POD["Pod anti-affinity (kube-scheduler semantics)"]
        direction TB
        p1["checks one Pod at a time"] --> p2["against other Pods' labels"] --> p3["inside a node-label domain<br/>(topologyKey)"]
    end
    subgraph PG["PodGroup anti-affinity (group-topology-affinity)"]
        direction TB
        g1["checks a whole PodGroup"] --> g2["against other PodGroups' labels"] --> g3["inside a HyperNode tier<br/>(topologyTierName / topologyTier)"]
    end
```

The two features don't conflict. Pod-level rules in a Pod template keep working, and they're checked later, at node level.

## Before you start

**Version.** The `topologyAffinity` field and the `group-topology-affinity` plugin first shipped in Volcano **v1.16.0**. Earlier releases don't have the field.

**HyperNodes.** The cluster needs a HyperNode tree that includes the tier you plan to reference. You can write it by hand (shown below) or let the HyperNode controller discover it; see [HyperNode Auto Discovery](./user_guide_how_to_use_hypernode_auto_discovery.md) and [Network Topology Aware Scheduling](./user_guide_how_to_use_network_topology_aware_scheduling.md). Every node that can run these workloads should belong to the tree. [A later section](#hard-a-peer-outside-the-hypernode-tree) shows what goes wrong when one doesn't.

**Scheduler config.** The default scheduler config doesn't include the plugin. Upgrading to v1.16.0 adds the field to the PodGroup CRD, but that alone enforces nothing: a PodGroup carrying the rule is accepted and then scheduled as if the rule weren't there.

**Where the field lives.** `topologyAffinity` belongs to the PodGroup API. In v1.16.0 the Volcano Job spec has `networkTopology` but has no `topologyAffinity`. So create the PodGroup yourself and point your Pods at it with the `scheduling.k8s.io/group-name` annotation, the way every example on this page does, or use a controller that writes the field into the PodGroup it manages.

## The cluster used on this page

All output below was captured from one test run against this setup:

| Component | Version |
| --- | --- |
| Volcano | v1.16.0 (`installer/volcano-development.yaml` from the release tag) |
| Kubernetes | v1.37.0 (kind v0.33.0, `kindest/node:v1.37.0`) |
| Worker nodes | 8 × [kwok](https://kwok.sigs.k8s.io/) v0.8.0 nodes, 8 CPU and 16 GiB each |

The upstream e2e suite for this feature (`test/e2e/hypernode/podgroup_anti_affinity_test.go`) uses the same kind-plus-kwok setup. The API server, admission webhook, Volcano scheduler and Pod binding are all real. Only the kubelet is simulated, so the container image doesn't matter. In the placement tables below, the RACK and SUPERNODE columns were looked up from the HyperNode tree for each Pod's node. Everything else is `kubectl` output trimmed to the relevant columns.

The topology has eight nodes, four racks and two supernodes:

```mermaid
flowchart BT
    n0["kwok-node-0"] --> r0["rack-0<br/>tier 1 · rack"]
    n1["kwok-node-1"] --> r0
    n2["kwok-node-2"] --> r1["rack-1<br/>tier 1 · rack"]
    n3["kwok-node-3"] --> r1
    n4["kwok-node-4"] --> r2["rack-2<br/>tier 1 · rack"]
    n5["kwok-node-5"] --> r2
    n6["kwok-node-6"] --> r3["rack-3<br/>tier 1 · rack"]
    n7["kwok-node-7"] --> r3
    r0 --> a["sn-a<br/>tier 2 · supernode"]
    r1 --> a
    r2 --> b["sn-b<br/>tier 2 · supernode"]
    r3 --> b
    a --> c["cluster<br/>tier 3 · cluster"]
    b --> c
```

```yaml
# tier 1 = rack, tier 2 = supernode, tier 3 = cluster root
apiVersion: topology.volcano.sh/v1alpha1
kind: HyperNode
metadata: {name: rack-0}
spec:
  tier: 1
  tierName: rack
  members:
  - {type: Node, selector: {exactMatch: {name: kwok-node-0}}}
  - {type: Node, selector: {exactMatch: {name: kwok-node-1}}}
---
# rack-1 (kwok-node-2,3), rack-2 (kwok-node-4,5) and rack-3 (kwok-node-6,7) follow the same shape
apiVersion: topology.volcano.sh/v1alpha1
kind: HyperNode
metadata: {name: sn-a}
spec:
  tier: 2
  tierName: supernode
  members:
  - {type: HyperNode, selector: {exactMatch: {name: rack-0}}}
  - {type: HyperNode, selector: {exactMatch: {name: rack-1}}}
---
# sn-b holds rack-2 and rack-3; "cluster" (tier 3) holds sn-a and sn-b
```

```text
$ kubectl get hypernodes -o custom-columns=NAME:.metadata.name,TIER:.spec.tier,TIERNAME:.spec.tierName
NAME      TIER   TIERNAME
cluster   3      cluster
rack-0    1      rack
rack-1    1      rack
rack-2    1      rack
rack-3    1      rack
sn-a      2      supernode
sn-b      2      supernode
```

## Enable the plugin

Edit the scheduler ConfigMap:

```shell
kubectl -n volcano-system edit configmap volcano-scheduler-configmap
```

Don't replace your config. Add `group-topology-affinity` to the end of an existing `tiers[].plugins` list, and add `network-topology-aware` too if you also use `networkTopology` (the rack example below does). Here both are appended to the v1.16.0 default:

```yaml
actions: "enqueue, allocate, backfill"
tiers:
- plugins:
  - name: priority
  - name: gang
    enablePreemptable: false
  - name: conformance
- plugins:
  - name: overcommit
  - name: drf
    enablePreemptable: false
  - name: predicates
  - name: proportion
  - name: nodeorder
  - name: binpack
  - name: network-topology-aware
    arguments:
      weight: 10
  - name: group-topology-affinity
    arguments:
      weight: 10
```

`arguments.weight` is optional and defaults to `1`. It only scales this plugin's share of the HyperNode score. Required rules ignore it completely, and it has nothing to do with the per-term `weight` covered under preferred rules.

Restart the scheduler so you don't have to guess whether the file watcher has picked up the change:

```shell
kubectl -n volcano-system rollout restart deploy/volcano-scheduler
kubectl -n volcano-system rollout status deploy/volcano-scheduler
```

If the plugin name is misspelled, nothing fails loudly. The scheduler logs `Failed to get plugin <name>.` on every session and carries on without it. Check for that line if a rule seems to have no effect.

## Easy: keep replicas in different supernodes

Each inference instance below is one PodGroup plus one Deployment of two Pods. All of them carry the label `serving.example.com/model: llama-8b`, and all of them carry the rule.

```yaml
apiVersion: scheduling.volcano.sh/v1beta1
kind: PodGroup
metadata:
  name: llama-8b-0
  namespace: s1
  labels:
    serving.example.com/model: llama-8b      # podGroupSelector matches THIS label
spec:
  minMember: 2
  queue: default
  topologyAffinity:
    podGroupAntiAffinity:
      required:
      - podGroupSelector:
          matchLabels:
            serving.example.com/model: llama-8b
        topologyTierName: supernode
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llama-8b-0
  namespace: s1
spec:
  replicas: 2
  selector:
    matchLabels:
      app: llama-8b-0
  template:
    metadata:
      labels:
        app: llama-8b-0
        serving.example.com/model: llama-8b
      annotations:
        scheduling.k8s.io/group-name: llama-8b-0   # joins the PodGroup above
    spec:
      schedulerName: volcano
      containers:
      - name: server
        image: registry.k8s.io/pause:3.10
        resources:
          requests: {cpu: "2", memory: 2Gi}
```

The tested copies also carried a toleration for the kwok node taint and `nodeSelector: {type: kwok}`. Those two lines only exist because of the fake nodes, so they're left out here.

Instances `llama-8b-1` and `llama-8b-2` differ only in their names. Apply the first two one after the other, so the order is predictable, then add the third:

```shell
kubectl create namespace s1
kubectl apply -f llama-8b-0.yaml
kubectl -n s1 wait --for=condition=Ready pod -l app=llama-8b-0 --timeout=120s
kubectl apply -f llama-8b-1.yaml
kubectl -n s1 wait --for=condition=Ready pod -l app=llama-8b-1 --timeout=120s
kubectl apply -f llama-8b-2.yaml      # expected to stay Pending
```

Instance 0 landed in `sn-a` and instance 1 in `sn-b`. That left nothing legal for instance 2:

```text
POD                         PHASE     NODE         RACK     SUPERNODE
llama-8b-0-59bbd756d4-gjm5x Running   kwok-node-3  rack-1   sn-a
llama-8b-0-59bbd756d4-hf6ll Running   kwok-node-2  rack-1   sn-a
llama-8b-1-64fcf84b46-6lv9r Running   kwok-node-4  rack-2   sn-b
llama-8b-1-64fcf84b46-w7ctw Running   kwok-node-5  rack-2   sn-b
llama-8b-2-6d47c9fc5b-v9nk2 Pending   -            -        -
llama-8b-2-6d47c9fc5b-wbz56 Pending   -            -        -
```

The PodGroup's Warning event spells out the reason, tier by tier:

```text
$ kubectl get events -n s1 --field-selector involvedObject.kind=PodGroup,involvedObject.name=llama-8b-2
Warning  Unschedulable  2/2 tasks in gang unschedulable: pod group is not ready, 2 Pending, 2 minAvailable;
  Pending: 2 Unschedulable. HyperNode: 0/8 hyperNodes available: tier-4 0/1 (1 podGroupAntiAffinity);
  cluster 0/1 (1 podGroupAntiAffinity); supernode 0/2 (2 podGroupAntiAffinity); rack 0/4 (4 podGroupAntiAffinity)
```

Each tier is listed as available/total, with the reason a candidate was removed. All four racks and both supernodes fell to `podGroupAntiAffinity`. So did `cluster`, because it spans both supernodes. That accounts for 7 HyperNodes; the eighth is `tier-4`, which you never created. The scheduler adds this virtual HyperNode above your highest tier in every session, numbers it one higher, and puts every node in the cluster under it. The same message also lands on each Pod as its `PodScheduled=False` condition.

Now free a supernode:

```shell
kubectl -n s1 scale deploy llama-8b-0 --replicas=0
```

Once instance 0's Pods were gone, `sn-a` stopped counting as occupied. Instance 2 moved in on the next scheduling cycle, and its Pending Pods didn't need to be recreated:

```text
POD                         PHASE     NODE         RACK     SUPERNODE
llama-8b-1-64fcf84b46-6lv9r Running   kwok-node-4  rack-2   sn-b
llama-8b-1-64fcf84b46-w7ctw Running   kwok-node-5  rack-2   sn-b
llama-8b-2-6d47c9fc5b-v9nk2 Running   kwok-node-1  rack-0   sn-a
llama-8b-2-6d47c9fc5b-wbz56 Running   kwok-node-0  rack-0   sn-a
```

```mermaid
sequenceDiagram
    autonumber
    participant U as kubectl
    participant S as volcano-scheduler
    participant A as sn-a
    participant B as sn-b
    U->>S: llama-8b-0 (required anti-affinity @ supernode)
    S->>A: bind 2 Pods
    U->>S: llama-8b-1
    Note over S: sn-a is occupied by a peer, so only sn-b is legal
    S->>B: bind 2 Pods
    U->>S: llama-8b-2
    Note over S: both supernodes occupied, no legal HyperNode
    S-->>U: PodGroup Unschedulable, Pods stay Pending
    U->>S: scale llama-8b-0 to 0
    Note over S: sn-a is free again on the next session
    S->>A: bind llama-8b-2 Pods
```

Two details from this example apply everywhere:

- `podGroupSelector` matches **PodGroup** labels. The Pod labels in the Deployment are for your own selectors and play no part in the rule.
- The PodGroup being scheduled is always excluded from its own selector, by UID, so a selector that also matches "yourself" is fine.

## Medium: one rack per instance, never two instances per rack

`networkTopology` and `topologyAffinity` answer different questions. `networkTopology` asks where **this** group should stay packed together. `topologyAffinity` asks which domains other groups have **already** used. One PodGroup can carry both:

```yaml
spec:
  minMember: 2
  queue: default
  networkTopology:          # all Pods of this instance inside one rack
    mode: hard
    highestTierName: rack
  topologyAffinity:         # and that rack must not host another qwen-32b instance
    podGroupAntiAffinity:
      required:
      - podGroupSelector:
          matchLabels:
            serving.example.com/model: qwen-32b
        topologyTierName: rack
```

With four racks in the cluster, the test sent five instances:

```text
POD                         PHASE     NODE         RACK     SUPERNODE
qwen-32b-0-5897666cf4-ppv2w Running   kwok-node-6  rack-3   sn-b
qwen-32b-0-5897666cf4-rcccz Running   kwok-node-7  rack-3   sn-b
qwen-32b-1-6465969c4d-569zc Running   kwok-node-0  rack-0   sn-a
qwen-32b-1-6465969c4d-7nq6n Running   kwok-node-1  rack-0   sn-a
qwen-32b-2-594464964b-9c6cc Running   kwok-node-3  rack-1   sn-a
qwen-32b-2-594464964b-j8f2k Running   kwok-node-2  rack-1   sn-a
qwen-32b-3-586c67477b-rttmv Running   kwok-node-4  rack-2   sn-b
qwen-32b-3-586c67477b-vnsnx Running   kwok-node-5  rack-2   sn-b
qwen-32b-4-75d559f5fd-2ck2h Pending   -            -        -
qwen-32b-4-75d559f5fd-pqhq6 Pending   -            -        -
```

Every instance got a rack of its own until the racks ran out. The fifth instance's event shows both plugins at work. Every HyperNode above the rack tier was rejected twice, once by each plugin: too wide for `networkTopology`, and occupied for `podGroupAntiAffinity`. At the rack tier, only `podGroupAntiAffinity` objected:

```text
HyperNode: 0/8 hyperNodes available: tier-4 0/1 (1 podGroupAntiAffinity, 1 networkTopology);
  cluster 0/1 (1 podGroupAntiAffinity, 1 networkTopology); supernode 0/2 (2 podGroupAntiAffinity, 2 networkTopology);
  rack 0/4 (4 podGroupAntiAffinity)
```

To audit placement later, read the `volcano.sh/job-allocated-hypernode` annotation the scheduler writes on each PodGroup:

```text
$ kubectl get podgroups -n s2 \
    -o custom-columns='NAME:.metadata.name,HYPERNODE:.metadata.annotations.volcano\.sh/job-allocated-hypernode'
NAME         HYPERNODE
qwen-32b-0   rack-3
qwen-32b-1   rack-0
qwen-32b-2   rack-1
qwen-32b-3   rack-2
qwen-32b-4   <none>
```

The two plugins don't negotiate. Each one hands the framework a list of acceptable HyperNodes, and the framework keeps only the names that appear in both lists. Then, tier by tier from fine to coarse, it tries a trial placement (a dry run) of the whole group in every surviving HyperNode, and commits the best one that worked:

```mermaid
flowchart TB
    J["PodGroup with topologyAffinity<br/>reaches the allocate action"] --> G1["network-topology-aware<br/>gradient (networkTopology)"]
    J --> G2["group-topology-affinity<br/>gradient (required terms)"]
    G1 --> X["Framework intersects<br/>HyperNode candidates by name"]
    G2 --> X
    X --> F["drop HyperNodes without enough free resources<br/>(only when the PodGroup sets minResources)"]
    F --> T["take the finest tier still left"]
    T --> D["trial-place the group in EVERY HyperNode of this tier:<br/>node filters, node scoring, gang check"]
    D --> OK{"did any HyperNode<br/>fit the whole group?"}
    OK -->|yes| S["score only those that fit<br/>(preferred terms lower the score)"]
    S --> B["commit the best one and bind Pods"]
    OK -->|no| M{"coarser tier left?"}
    M -->|yes| T
    M -->|no| P["PodGroup stays Pending<br/>Unschedulable event lists the HyperNode reasons"]
```

## Medium: prefer separation, but don't block on it

Swap `required` for `preferred`, and give each term a `weight` from 1 to 100:

```yaml
topologyAffinity:
  podGroupAntiAffinity:
    preferred:
    - podGroupSelector:
        matchLabels:
          serving.example.com/model: mistral-7b
      topologyTierName: supernode
      weight: 80
```

With three instances and two supernodes, the first two split up. The third couldn't avoid company, so it ran anyway, sharing `sn-b`:

```text
POD                           PHASE     NODE         RACK     SUPERNODE
mistral-7b-0-57dfd48876-cnphd Running   kwok-node-5  rack-2   sn-b
mistral-7b-0-57dfd48876-vvnzk Running   kwok-node-4  rack-2   sn-b
mistral-7b-1-86d544457d-4gckf Running   kwok-node-1  rack-0   sn-a
mistral-7b-1-86d544457d-z5bjz Running   kwok-node-0  rack-0   sn-a
mistral-7b-2-55687ff6d8-2mg64 Running   kwok-node-5  rack-2   sn-b
mistral-7b-2-55687ff6d8-qrm7r Running   kwok-node-4  rack-2   sn-b
```

Here's how the score is computed. Every candidate HyperNode starts at `1.0`. For each preferred term, the scheduler finds the candidate's ancestor at the term's tier (for a rack, its supernode). If a peer occupies that ancestor, the score loses `weight / 100`, with a floor of `0`. The result is then multiplied by the plugin's `arguments.weight` and by the maximum node score, 100. With `weight: 80` and a plugin weight of `10`, a free supernode scores `1.0 × 10 × 100 = 1000` and an occupied one `0.2 × 10 × 100 = 200`. A preferred term never removes a candidate. It only reorders them, and other scoring plugins can still outvote it.

## Hard: rules across namespaces

Without a `namespaceSelector`, a term only looks for peers in the PodGroup's own namespace. With one, the usual Kubernetes affinity convention applies:

| `namespaceSelector` | Namespaces searched for peers |
| --- | --- |
| omitted | only the PodGroup's own namespace |
| `{}` | every namespace |
| `matchLabels: {env: prod}` | namespaces whose **Namespace** object has that label |

```yaml
topologyAffinity:
  podGroupAntiAffinity:
    required:
    - podGroupSelector:
        matchLabels:
          serving.example.com/model: llama-70b
      namespaceSelector:
        matchLabels:
          env: prod
      topologyTierName: supernode
```

For this test, the namespaces `s4-team-a` and `s4-team-b` were labelled `env=prod`, and `s4-other` was labelled `env=dev`. Four instances went in, in this order:

1. `llama-70b-a` in team-a, with **no rule** at all. It landed in `sn-a`.
2. `llama-70b-b` in team-b, with the rule. It avoided `sn-a` and took `sn-b`, so `a` counted as an occupant even though it has no rule of its own.
3. `llama-70b-c` in the dev namespace, with no rule. It shared `sn-b` with `b`, which is fine: its namespace isn't selected, so it can never be a peer.
4. `llama-70b-d` in team-b, with the rule. Prod peers held both supernodes, so it stayed Pending.

```text
NAMESPACE   POD                          PHASE     NODE         SUPERNODE
s4-team-a   llama-70b-a-5b5ccb6f6b-8d627 Running   kwok-node-1  sn-a
s4-team-a   llama-70b-a-5b5ccb6f6b-jfqfx Running   kwok-node-0  sn-a
s4-team-b   llama-70b-b-756dc597dd-l2qwf Running   kwok-node-5  sn-b
s4-team-b   llama-70b-b-756dc597dd-mmf8l Running   kwok-node-4  sn-b
s4-other    llama-70b-c-7bb8fc89f8-n48lf Running   kwok-node-5  sn-b
s4-other    llama-70b-c-7bb8fc89f8-xqldf Running   kwok-node-4  sn-b
s4-team-b   llama-70b-d-6669845976-5njpt Pending   -            -
s4-team-b   llama-70b-d-6669845976-zjdh2 Pending   -            -

llama-70b-d: HyperNode: 0/8 hyperNodes available: tier-4 0/1 (1 podGroupAntiAffinity);
  cluster 0/1 (1 podGroupAntiAffinity); supernode 0/2 (2 podGroupAntiAffinity); rack 0/4 (4 podGroupAntiAffinity)
```

The rule is **directional**: only the PodGroup being scheduled gets checked. Steps 1 and 3 show the other side of that. Neither `a` nor `c` carries a rule, so either could have gone anywhere, even next to a ruled instance. If two-way isolation matters, put the same term on every participant.

## Hard: a peer outside the HyperNode tree

The first run of the namespace test went wrong in a useful way. Its Pods had no `nodeSelector`, so the rule-free instance (`dbg-a` below, in a namespace labelled `env=prod`) was placed on the kind control-plane node, which belongs to no HyperNode. The ruled instance `dbg-b`, with the same term as `llama-70b-b`, then stayed Pending even though nothing ran on the HyperNode tree:

```text
NAMESPACE  POD                     PHASE     NODE
dbg-a      dbg-a-68878bb58f-ghxcn  Running   vc-gta-control-plane
dbg-a      dbg-a-68878bb58f-jml7d  Running   vc-gta-control-plane
dbg-b      dbg-b-f4c7df74c-8zdkb   Pending   <none>
dbg-b      dbg-b-f4c7df74c-tnnvl   Pending   <none>

dbg-b: HyperNode: 0/8 hyperNodes available: tier-4 0/1 (1 podGroupAntiAffinity);
  cluster 0/1 (1 podGroupAntiAffinity); supernode 0/2 (2 podGroupAntiAffinity); rack 0/4 (4 podGroupAntiAffinity)
```

After `dbg-a` was deleted, `dbg-b` was scheduled at once (onto `kwok-node-2` and `kwok-node-3`).

The v1.16.0 source explains it. When a peer's Pods run on nodes outside every real HyperNode, the only HyperNode that contains them is the virtual `tier-4` one. When the scheduler then asks which supernodes the peer occupies, it expands that virtual HyperNode to every supernode below it. Every domain is excluded, so the rule can't be satisfied anywhere until the peer goes away.

The fix is on the cluster side: make sure every node that can run a selected peer belongs to the HyperNode tree, or keep those peers off uncovered nodes with a `nodeSelector` or node affinity.

## Hard: what admission rejects, and what it lets through

The CRD schema and the PodGroup webhook both check the shape of each term:

- each term sets exactly one of `topologyTierName` or `topologyTier`
- `required` terms must not set `weight`
- `preferred` terms must set `weight` between 1 and 100
- `podGroupSelector` is mandatory, and it (plus `namespaceSelector`, if given) must be a valid label selector

Applying one broken PodGroup per rule gave these responses. The schema runs before the webhook, which is why `weight: 101` comes back with a schema message instead:

```text
required term with weight: 50
  admission webhook "validatepodgroup.volcano.sh" denied the request:
  topologyAffinity.podGroupAntiAffinity.required[0]: weight must not be set on required terms

preferred term without weight
  admission webhook "validatepodgroup.volcano.sh" denied the request:
  topologyAffinity.podGroupAntiAffinity.preferred[0]: weight must be an integer in the range 1-100 for preferred terms

both topologyTierName and topologyTier
  admission webhook "validatepodgroup.volcano.sh" denied the request:
  topologyAffinity.podGroupAntiAffinity.required[0]: must not specify topologyTier and topologyTierName simultaneously

neither tier field
  admission webhook "validatepodgroup.volcano.sh" denied the request:
  topologyAffinity.podGroupAntiAffinity.required[0]: must specify topologyTier or topologyTierName

preferred term with weight: 101
  The PodGroup "weight-out-of-range" is invalid: spec.topologyAffinity.podGroupAntiAffinity.preferred[0].weight:
  Invalid value: 101: spec.topologyAffinity.podGroupAntiAffinity.preferred[0].weight in body should be less than
  or equal to 100
```

Admission never looks at the live HyperNode tree, though. A typo such as `topologyTierName: super-node` is accepted. The scheduler can't resolve the tier, so it treats the required term as unsatisfiable ("fails closed") rather than ignoring it. The group stays Pending indefinitely, and the event looks exactly like a full cluster, so check the tier name first:

```text
typo-tier: HyperNode: 0/8 hyperNodes available: tier-4 0/1 (1 podGroupAntiAffinity);
  cluster 0/1 (1 podGroupAntiAffinity); supernode 0/2 (2 podGroupAntiAffinity); rack 0/4 (4 podGroupAntiAffinity)
```

A numeric `topologyTier` that isn't in the tree behaves the same way for `required` terms. For `preferred` terms it just never applies a penalty.

## Hard: the backfill gap

Group topology rules are enforced in the `allocate` action. BestEffort Pods, the ones with no resource requests, are placed by `backfill`, which doesn't look at group topology at all. And `backfill` is in the default action list.

To see the effect, the test filled both supernodes with ruled instances (`be-0`, `be-1`). It then added a third instance, `be-2`, with the same rule but no resource requests:

```text
POD                    PHASE     NODE         RACK     SUPERNODE
be-0-7c7c8ccc46-sbv5r  Running   kwok-node-0  rack-0   sn-a
be-0-7c7c8ccc46-vzkxk  Running   kwok-node-1  rack-0   sn-a
be-1-7dddb9649d-b5mgm  Running   kwok-node-4  rack-2   sn-b
be-1-7dddb9649d-wqf69  Running   kwok-node-5  rack-2   sn-b
be-2-75b888f86c-gsjxx  Running   kwok-node-2  rack-1   sn-a
be-2-75b888f86c-z4cwc  Running   kwok-node-7  rack-3   sn-b
```

`be-2` should have stayed Pending. Instead it ran, with one Pod in each occupied supernode, so its single instance now shares a failure domain with both of the others.

If your inference Pods set resource requests, which any Pod requesting a GPU does, you won't hit this. If they don't, either add requests or remove `backfill` from `actions`, as the upstream e2e suite does for this feature.

## How the plugin decides

For each candidate HyperNode and each term, the plugin walks up from the candidate to its ancestor at the term's tier, and that ancestor's name is the domain. If a selected peer occupies the domain, a required term drops the candidate and a preferred term lowers its score.

```mermaid
flowchart TB
    C["candidate HyperNode H"] --> T["for every term: walk H up to<br/>the ancestor at the term tier"]
    T --> A{"ancestor found?"}
    A -->|no, required term| R["reject H (fail closed)"]
    A -->|no, preferred term| N["no penalty"]
    A -->|yes| O{"is that ancestor occupied<br/>by a selected peer PodGroup?"}
    O -->|yes, required| R
    O -->|yes, preferred| W["score -= weight / 100"]
    O -->|no| K["keep H"]
    W --> K
    N --> K
```

Occupancy isn't stored anywhere. It's worked out from task placement in each scheduling session:

- Tasks in `Allocated`, `Binding`, `Bound` or `Running` occupy their domain.
- A `Pipelined` task (one promised a node that is still being freed) reserves that node's domain.
- `Releasing`, `Succeeded` and `Failed` tasks don't count. That's why scaling instance 0 down freed a supernode in the easy example.
- A peer that spans two domains at the comparison tier blocks both.
- A peer on a node outside the tree blocks every domain, as shown above.

When nothing satisfies the rules, the group waits. The scheduler won't evict another PodGroup to clear a conflict. According to the design document, gang preemption and reclaim only free resources inside domains that are already legal.

To watch the per-HyperNode decisions, raise the scheduler's log level. At `-v=5` the plugin logs `PodGroup anti-affinity rejected HyperNode`, with the term index, the comparison tier and the conflicting HyperNode. Failures are logged at `-v=3`.

## Limits in v1.16.0

- `subGroupAffinity` and `subGroupAntiAffinity` (rules between roles inside one PodGroup, such as prefill and decode) appear in the [design document](https://github.com/volcano-sh/volcano/blob/master/docs/design/group-topology-affinity.md), but they're **not implemented** and the CRD doesn't have the fields.
- There is no PodGroup **affinity**, so you can't ask to be placed next to another group.
- BestEffort Pods placed by `backfill` ignore the rules.
- Changing labels, rules or topology never moves running Pods; only new placements are affected.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| The rule is ignored | Is `schedulerName: volcano` set on the Pods? Is the plugin in the scheduler config, with no `Failed to get plugin` line in the scheduler log? Is the label on the **PodGroup**? Do the Pods have resource requests? |
| Pending, but a domain looks free | Read the `HyperNode:` part of `kubectl describe podgroup`, which counts candidates per tier and names the plugin that removed them. If everything shows `podGroupAntiAffinity`, check the term's tier name against `kubectl get hypernodes -o custom-columns=NAME:.metadata.name,TIER:.spec.tier,TIERNAME:.spec.tierName`, then check whether a selected peer runs on a node that isn't in any HyperNode. |
| A peer in another namespace isn't seen | `kubectl get ns --show-labels`. Without `namespaceSelector`, only the current namespace is searched. |

## Source references

| What | Where (volcano-sh/volcano, v1.16.0) |
| --- | --- |
| API types | `staging/src/volcano.sh/apis/pkg/apis/scheduling/v1beta1/types.go` |
| Plugin | `pkg/scheduler/plugins/group-topology-affinity/` |
| Occupancy calculation (`OccupiedHyperNodes`) | `pkg/scheduler/api/hyper_node_index.go` |
| Virtual top HyperNode | `pkg/scheduler/framework/session.go` (`addClusterTopHyperNode`) |
| Admission checks | `pkg/webhooks/admission/podgroups/validate/validate_podgroup.go` |
| e2e tests | `test/e2e/hypernode/podgroup_anti_affinity_test.go` |
| Design | `docs/design/group-topology-affinity.md` |
