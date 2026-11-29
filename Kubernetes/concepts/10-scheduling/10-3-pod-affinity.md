# Pod Affinity

Node affinity selects nodes based on **node labels**.

Pod affinity selects placement based on the location of **other Pods with matching labels**.

It tells the scheduler:

> Place this Pod in the same topology domain as Pods matching these labels.

The meaning of closeness depends on `topologyKey`.

For example:

- Same node
- Same availability zone
- Same region

Pod affinity is useful when workloads benefit from being located close to one another, such as applications that communicate frequently and need low network latency.

### How Pod Affinity Works

Suppose backend Pods have this label:

```yaml
labels:
  app: backend
```

You want frontend Pods to run on the same nodes as backend Pods.

Example:

```yaml
spec:
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app: backend
          topologyKey: kubernetes.io/hostname
```

Meaning:

- Find existing Pods labeled `app=backend`.
- Identify the nodes on which those Pods are running.
- Schedule the new Pod within the matching node topology domain.

Because `topologyKey` is `kubernetes.io/hostname`, the topology domain represents an individual node.

---

# Pod Anti-Affinity

Pod anti-affinity tells the scheduler:

> Do not place this Pod in a topology domain containing Pods that match the specified labels.

It is commonly used to spread application replicas across nodes or availability zones.

Example:

You have a Deployment with multiple replicas and want to prevent two Pods labeled `app=myapp` from running on the same node.

```yaml
spec:
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app: myapp
          topologyKey: kubernetes.io/hostname
```

Meaning:

- The scheduler checks the topology domain of existing Pods labeled `app=myapp`.
- A node that would place the new Pod in the same hostname domain is excluded.
- If no eligible node exists, the Pod remains Pending.

This is useful for improving availability by preventing replicas from sharing the same node.

## Hard and Soft Pod Affinity Rules

Pod affinity and anti-affinity support both hard requirements and soft preferences.

| Rule | Behavior |
|---|---|
| `requiredDuringSchedulingIgnoredDuringExecution` | Matching is mandatory. |
| `preferredDuringSchedulingIgnoredDuringExecution` | Matching is preferred but not mandatory. |

- ### Soft Pod Affinity Example

    Prefer scheduling frontend Pods on the same nodes as backend Pods:

    ```yaml
    spec:
      affinity:
        podAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 70
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: backend
                topologyKey: kubernetes.io/hostname
    ```

    The scheduler prefers nodes in the same topology domain as matching backend Pods, but can select other eligible nodes.

- ### Soft Pod Anti-Affinity Example

    Prefer spreading database Pods across availability zones:

    ```yaml
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: database
                topologyKey: topology.kubernetes.io/zone
    ```

    This expresses a preference for placing the new Pod in a zone that does not already contain matching database Pods.

    It does not guarantee that every replica will be in a different zone.

---

## topologyKey

`topologyKey` defines the node-label key used to identify topology domains for Pod affinity and anti-affinity.

It tells Kubernetes what constitutes being close to or separated from another Pod.

Common topology labels include:

| Topology key | Domain |
|---|---|
| `kubernetes.io/hostname` | Individual node |
| `topology.kubernetes.io/zone` | Availability zone |
| `topology.kubernetes.io/region` | Region |

Examples:

**Same node:**

```yaml
podAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchLabels:
          app: backend
      topologyKey: kubernetes.io/hostname
```

**Different nodes:**

```yaml
podAntiAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchLabels:
          app: myapp
      topologyKey: kubernetes.io/hostname
```

**Prefer different zones:**

```yaml
podAntiAffinity:
  preferredDuringSchedulingIgnoredDuringExecution:
    - weight: 100
      podAffinityTerm:
        labelSelector:
          matchLabels:
            app: database
        topologyKey: topology.kubernetes.io/zone
```

The relevant topology labels must exist on the nodes for these rules to work as intended.

### Pod Affinity vs Node Affinity

| Mechanism | Matches against | Example |
|---|---|---|
| Node affinity | Node labels | Run on GPU nodes |
| Pod affinity | Other Pods' labels and topology | Run near backend Pods |
| Pod anti-affinity | Other Pods' labels and topology | Keep replicas apart |

**Important:** Pod anti-affinity is not the only way to distribute replicas. Kubernetes also provides `topologySpreadConstraints`, which is specifically designed to control how evenly matching Pods are distributed across topology domains.

---

## Topology Spread Constraints

Kubernetes provides **Topology Spread Constraints** to distribute Pods across failure domains, such as nodes, availability zones, or regions.

For example, imagine an application with six replicas running in a cluster with three availability zones. You may want Kubernetes to distribute the replicas evenly:

| Zone | Desired number of Pods |
|---|---|
| zone-a | 2 |
| zone-b | 2 |
| zone-c | 2 |

Without an explicit distribution policy, the scheduler is not necessarily required to distribute replicas evenly across these zones. Pods may end up concentrated on fewer nodes or zones.

Topology spread constraints allow you to express how evenly matching Pods should be distributed.

### Main fields

| Field | Purpose |
|---|---|
| `maxSkew` | Maximum permitted difference between the number of matching Pods in eligible topology domains. |
| `topologyKey` | Node label key that defines the topology domain, such as hostname or availability zone. |
| `whenUnsatisfiable` | Determines what the scheduler does when it cannot satisfy the spread constraint. |
| `labelSelector` | Identifies the Pods whose distribution is considered. |
| `minDomains` | Specifies the minimum number of eligible topology domains required for the spread calculation. |
| `nodeAffinityPolicy` | Controls whether node affinity and node selector rules are considered when determining eligible domains. |
| `nodeTaintsPolicy` | Controls whether node taints and Pod tolerations are considered when determining eligible domains. |

### `maxSkew`

`maxSkew` defines how much the number of matching Pods may differ between eligible topology domains.

For example:

```yaml
maxSkew: 1
```

This means the difference between the most populated and least populated eligible domains must not exceed one, subject to the constraint's other settings.

If three zones contain the following numbers of matching Pods:

```text
zone-a: 2
zone-b: 2
zone-c: 1
```

The skew is:

```text
2 - 1 = 1
```

Therefore, it satisfies `maxSkew: 1`.

However:

```text
zone-a: 3
zone-b: 1
zone-c: 1
```

The skew is:

```text
3 - 1 = 2
```

Therefore, it violates `maxSkew: 1`.

### `whenUnsatisfiable`

This field determines what happens when placing a Pod would violate the spread constraint.

| Value | Behavior |
|---|---|
| `DoNotSchedule` | Hard constraint. The scheduler will not place the Pod on a node if doing so violates the constraint. |
| `ScheduleAnyway` | Soft constraint. The scheduler still considers the node but prefers nodes that improve the distribution. |

With `DoNotSchedule`, a Pod can remain Pending if no eligible node allows the required distribution.

With `ScheduleAnyway`, the scheduler tries to improve the distribution but can still place the Pod even when the ideal distribution cannot be achieved.

### Example: Spread Pods across availability zones

The following example distributes Pods belonging to the `frontend` application across availability zones:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 6
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: frontend
      containers:
      - name: frontend
        image: nginx:latest
```

Explanation:

- `topologyKey: topology.kubernetes.io/zone` tells Kubernetes to use availability zones as topology domains.
- `labelSelector` identifies the Pods whose distribution should be considered.
- `maxSkew: 1` limits the difference in matching Pod counts between eligible zones to one.
- `DoNotSchedule` makes the distribution requirement a hard scheduling constraint.

If the cluster has three eligible zones and enough capacity, six replicas can be distributed as two Pods per zone.

**Important:** Topology spread constraints do not create zones or guarantee equal distribution under every circumstance. The result depends on eligible nodes, their topology labels, the existing matching Pods, resource availability, and other scheduling constraints. If a zone has no eligible nodes, Kubernetes cannot place Pods there.

### `minDomains`

`minDomains` controls the minimum number of eligible topology domains required for the scheduler to calculate the global minimum used by the skew calculation.

For example:

```yaml
topologySpreadConstraints:
- maxSkew: 1
  minDomains: 3
  topologyKey: topology.kubernetes.io/zone
  whenUnsatisfiable: DoNotSchedule
  labelSelector:
    matchLabels:
      app: frontend
```

If fewer than three eligible zones are available, Kubernetes treats the global minimum as zero for the purpose of calculating skew. This can make the constraint stricter and leave Pods Pending.

`minDomains` is useful when an application is expected to span a minimum number of failure domains rather than silently concentrating in fewer domains.

### Topology spread constraints vs. Pod affinity and anti-affinity

These mechanisms can solve related placement problems, but they express different intentions:

| Mechanism | Main purpose |
|---|---|
| Pod affinity | Place a Pod in a topology domain containing matching Pods. |
| Pod anti-affinity | Avoid placing a Pod in a topology domain containing matching Pods. |
| Topology spread constraints | Distribute matching Pods as evenly as possible across topology domains. |

For example:

- Pod anti-affinity with `kubernetes.io/hostname` can prevent two matching replicas from sharing the same node.
- Topology spread constraints with `topology.kubernetes.io/zone` can distribute replicas across availability zones while allowing multiple replicas in the same zone.

Topology spread constraints are often a more direct choice when the goal is balanced distribution across nodes or zones.