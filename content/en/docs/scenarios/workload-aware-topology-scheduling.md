---
title: Workload-aware topology scheduling
weight: 1
---

Distributed training and multi-node inference jobs often need every pod placed at the same time,
all or nothing, inside one topology domain such as a rack, a network block or a zone. Kubernetes
[Workload Aware Scheduling](https://kubernetes.io/docs/concepts/workloads/workload-api/) (WAS)
does this inside a cluster. In a fleet there is one more question to answer first: which cluster
can run the job at all? OCM [Placement]({{< ref "docs/concepts/content-placement/placement" >}})
answers it on the hub, and WAS places the pods on the chosen cluster.

This scenario needs Kubernetes v1.37 on the managed clusters.

## The problem

A gang with a topology constraint can only run on a cluster whose nodes carry that topology
label. If it is sent anywhere else, its pods stay `Pending` forever. The scheduler reports the
gang as unschedulable, but nothing on the hub tells you the job went to the wrong cluster.

Some failures are quieter still. On a cluster without gang support for plain Jobs, the API server
drops the Job's `spec.scheduling` field, and the pods run as ordinary, non-gang pods with no
error at all.

## How it works

Each decision is made at the level that has the information for it:

| Layer | Decision | Mechanism |
|-------|----------|-----------|
| Hub (OCM) | *Which cluster* has the topology and features the workload needs | A `Placement` that selects on `ManagedCluster` labels |
| Managed cluster (kube-scheduler) | *Which nodes*: every pod of the gang in one topology domain, all or nothing | A `PodGroup` with a `gang` policy and a topology key |
| Managed cluster (workload controller) | Turns the workload into a `Workload` plus `PodGroup`s | The workload's `spec.scheduling` block |

```text
                       hub
   ManifestWorkReplicaSet ──► Placement "rack-topology"
   (gang + rack constraint)    requires: scheduling.example.io/workload-aware=true
                                         topology.example.io/rack exists
                 │
                 ▼ ManifestWork
   spoke1  (labels: topology.example.io/rack=2)
     JobSet ─► Workload + PodGroup(gang, topology key=topology.example.io/rack)
     kube-scheduler binds every pod to the nodes of ONE rack

   spoke2  (labels: topology.kubernetes.io/zone=2)  ← not selected for rack gangs
```

### Publishing topology to the hub

The hub can only filter on what it knows. Each managed cluster's node topology is summarized as
`ManagedCluster` labels:

- **Topology labels.** For each topology key found on the cluster's nodes, the cluster gets the
  label `<key>=<number of domains>`, for example `topology.example.io/rack=2`.
- **Capability labels.** These record what the cluster can run: `scheduling.example.io/workload-aware=true`
  when it serves the WAS API, `scheduling.example.io/job-workload=true` when plain Jobs keep
  `spec.scheduling`, and `scheduling.example.io/lws-gang=true` when LeaderWorkerSet accepts gang
  scheduling.

A Placement then requires both the feature and the topology:

```yaml
apiVersion: cluster.open-cluster-management.io/v1beta1
kind: Placement
metadata:
  name: rack-topology
  namespace: was-demo
spec:
  predicates:
  - requiredClusterSelector:
      labelSelector:
        matchExpressions:
        - {key: scheduling.example.io/workload-aware, operator: In, values: ["true"]}
        - {key: topology.example.io/rack, operator: Exists}
```

A `ManifestWorkReplicaSet` bound to that Placement delivers the workload. Its status comes back
to the hub through ManifestWork status feedback.

## Supported workloads

All of these use the same building blocks in `spec.scheduling`: a `gang` scheduling policy, a
disruption mode, and a `schedulingConstraints.topology` key that names the node label every
pod of the gang must share.

### JobSet

[JobSet](https://jobset.sigs.k8s.io/) v0.13 turns a JobSet into one `Workload` and gang
`PodGroup`. This JobSet runs 2 replicated Jobs of 2 pods each as a single gang of 4 that must
share a rack:

```yaml
apiVersion: jobset.x-k8s.io/v1alpha2
kind: JobSet
metadata:
  name: rack-gang
spec:
  scheduling:
    schedulingPolicy:
      gang: {}             # minCount defaults to replicas x parallelism = 4
    disruptionMode:
      all: {}
    schedulingConstraints:
      topology:
      - key: topology.example.io/rack
  replicatedJobs:
  - name: worker
    replicas: 2
    template:
      spec:
        parallelism: 2
        completions: 2
        # ...
```

A plain `batch/v1` Job with `spec.scheduling` works the same way for a single-template gang.
The in-tree Job controller creates its `Workload` and `PodGroup`.

### LeaderWorkerSet

[LeaderWorkerSet](https://lws.sigs.k8s.io/) (LWS) v1.0 can make each replica, meaning one leader
and its workers, its own gang. This LeaderWorkerSet creates two gangs of 3 pods, and each gang
lands in one rack:

```yaml
apiVersion: leaderworkerset.x-k8s.io/v1
kind: LeaderWorkerSet
metadata:
  name: rack-lws
spec:
  replicas: 2
  scheduling:
    replica:
      schedulingPolicy:
        gang: {}
      disruptionMode:
        all: {}
      schedulingConstraints:
        topology:
        - key: topology.example.io/rack
  leaderWorkerTemplate:
    size: 3              # 1 leader + 2 workers per gang
    # ...
```

LWS also supports one gang for the whole LeaderWorkerSet, or separate leader and worker gangs
per replica, through the same `scheduling` block.

## Try it

The [workload-aware topology scheduling solution](https://github.com/open-cluster-management-io/ocm/tree/main/solutions/workload-aware-topology-scheduling)
in the OCM repository builds a hub and two managed clusters with kind. One cluster has rack and
block topology and the other has zones. The solution installs JobSet and LWS with WAS enabled,
publishes each cluster's topology to the hub, and walks through rack- and zone-colocated gangs
for a JobSet, a plain Job and a LeaderWorkerSet:

```shell
git clone https://github.com/open-cluster-management-io/ocm.git
cd ocm/solutions/workload-aware-topology-scheduling
./setup.sh
./demo.sh
```

You need kind v0.33 or later, `kubectl`, `clusteradm`, Helm v3.8 or later, and about 8 CPUs
and 12 GB of memory. Read the
[solution README](https://github.com/open-cluster-management-io/ocm/tree/main/solutions/workload-aware-topology-scheduling)
for the feature gates each cluster needs, the expected output of each demo, and what happens
when a gang is sent to a cluster without the right topology.

## Adapting to real clusters

- **Topology keys.** Use the node labels your hardware already has, for example
  `cloud.google.com/gke-tpu-slice`, `topology.k8s.aws/network-node-layer-1` or
  `nvidia.com/gpu.clique`, and use the same key in the workload's `schedulingConstraints.topology`.
- **Keeping labels current.** The demo labels the clusters once. In production, publish the
  same data from each managed cluster as
  [ClusterClaims]({{< ref "docs/concepts/cluster-inventory/clusterclaim" >}}) and select on them
  with the Placement's `claimSelector`. You can also report free capacity per domain as an
  [AddOnPlacementScore]({{< ref "docs/scenarios/extend-multicluster-scheduling-capabilities" >}})
  and prioritize on it.
- **Capacity.** A label says that a cluster *has* a kind of topology domain, not that some
  domain has room for the whole gang. A gang can still wait on a selected cluster whose domains
  are all full.
- **Multi-level constraints**, such as "one block, then one rack per sub-group", need
  `CompositePodGroup` and the `scheduling.k8s.io/v1alpha3` API.

## Related

- [Spread workload across failure domains using decision groups]({{< ref "docs/scenarios/spread-workload-across-topology" >}})
  spreads a workload *across* clusters in different zones or regions. This scenario keeps one
  workload's pods *together* inside a single cluster's topology domain.
- [Extend the multicluster scheduling capabilities with placement]({{< ref "docs/scenarios/extend-multicluster-scheduling-capabilities" >}})
  explains `AddOnPlacementScore`.
