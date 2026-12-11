# Kubernetes Pod Scheduling

The **kube-scheduler** is the Kubernetes control-plane component responsible for selecting a suitable node for each newly created Pod that does not already have a node assigned.

The scheduler evaluates several factors, including:

- CPU and memory resource requests
- Node labels and scheduling constraints
- Pod affinity and anti-affinity
- Node taints and Pod tolerations
- Topology and hardware requirements
- Scheduling policies and priorities

After selecting a suitable node, the scheduler binds the Pod to that node. The kubelet running on the selected node then takes responsibility for running the Pod.

By default, Kubernetes clusters commonly apply a `NoSchedule` taint to control-plane nodes to prevent ordinary workloads from being scheduled there. This behavior depends on the cluster distribution and configuration.

Kubernetes provides several mechanisms to influence Pod placement, including:

- `nodeSelector`
- Node affinity and anti-affinity
- Pod affinity and anti-affinity
- Taints and tolerations
- `nodeName`
- Topology spread constraints
- Resource requests and scheduling policies

These mechanisms allow administrators to express requirements such as:

- Run GPU workloads only on GPU-equipped nodes.
- Prefer nodes with SSD storage.
- Keep replicas on different nodes or availability zones.
- Reserve dedicated nodes for specific workloads.
- Avoid scheduling workloads on unhealthy or unsuitable nodes.

---

## How the Scheduler Selects a Node

The default kube-scheduler follows a scheduling process that includes several stages.

Conceptually:

```text
Pod created
    │
    ▼
Scheduler observes an unscheduled Pod
    │
    ▼
Filtering
    │
    │ Removes nodes that cannot run the Pod
    ▼
Scoring
    │
    │ Ranks the remaining eligible nodes
    ▼
Node selected
    │
    ▼
Binding
    │
    ▼
Pod assigned to the selected node
    │
    ▼
Kubelet starts the Pod
```

- ### Filtering

    The scheduler evaluates nodes and eliminates those that do not satisfy the Pod's scheduling requirements.

    Examples:

    - Insufficient available CPU or memory for the Pod's requests.
    - Node does not match `nodeSelector`.
    - Required node affinity is not satisfied.
    - A node has an untolerated `NoSchedule` taint.
    - Required Pod affinity or anti-affinity rules are not satisfied.

    The remaining nodes are considered eligible for the Pod.

    If no node passes the filtering stage, the Pod remains `Pending`.

- ### Scoring

    The scheduler scores the eligible nodes using its scheduling plugins and configured policies.

    For example:

    - A node may receive a higher score because it matches a preferred node-affinity rule.
    - A node may be preferred because of resource distribution.
    - A node may be preferred because it satisfies topology-related preferences.

    The scheduler selects a node based on the resulting scores.

    Soft scheduling preferences influence this stage, but they do not guarantee placement.

- ### Binding

    After selecting a node, the scheduler binds the Pod to it by assigning the node name.

    The kubelet on that node then observes the assigned Pod and attempts to run it.

    **Important:** The scheduler does not start containers itself. Its responsibility is to select and assign a node.

---

## Resource Requests and Scheduling

CPU and memory resource requests are important inputs to scheduling decisions.

When a Pod is scheduled, the scheduler checks whether the node has sufficient allocatable resources for the Pod's requests.

Example:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1"
    memory: "1Gi"
```

In this example:

- The Pod requests 500 millicores of CPU.
- The Pod requests 512 MiB of memory.
- The CPU and memory limits define runtime resource limits.

**Important distinction:** The scheduler primarily uses resource requests when determining whether a node can accommodate a Pod. Resource limits do not directly determine whether a node has enough capacity for scheduling.

A Pod can remain Pending if no node has sufficient available allocatable CPU or memory for its requests, even if the node appears to have low actual resource usage.

---

## Hard Constraints vs Soft Preferences

Kubernetes scheduling rules can express either mandatory requirements or preferences.

- ### Hard Constraints

    A hard constraint must be satisfied for a node to be considered eligible.

    If no node satisfies the requirement, the Pod cannot be scheduled.

    Examples:

    - `nodeSelector`
    - `requiredDuringSchedulingIgnoredDuringExecution` in node affinity
    - `requiredDuringSchedulingIgnoredDuringExecution` in Pod affinity or anti-affinity

- ### Soft Preferences

    A soft preference tells the scheduler which nodes are preferable, but does not make matching nodes mandatory.

    If no node satisfies the preference, the scheduler can still select another eligible node.

    Examples:

    - `preferredDuringSchedulingIgnoredDuringExecution` in node affinity
    - `preferredDuringSchedulingIgnoredDuringExecution` in Pod affinity or anti-affinity

**Conceptually:**

| Hard constraint | Soft preference |
|---|---|
| Mandatory requirement | Optional preference |
| Filters out unsuitable nodes | Influences node scoring |
| Pod may remain Pending if no node matches | Scheduler can choose another eligible node |

This distinction allows Kubernetes to combine strict placement requirements with flexible scheduling preferences.

---

## PriorityClass
A PriorityClass is a Kubernetes object that defines the relative importance of Pods in a cluster.

It allows Kubernetes to determine which Pods should receive preferential treatment when cluster resources are insufficient.

The most important thing to understand is:
> PriorityClass affects Pod scheduling and eviction decisions. It does not reserve CPU or memory for a Pod.

### Why do we need PriorityClass?

Imagine you have a Kubernetes cluster with three types of workloads:

| Workload | Importance |
| --- | --- |
| CoreDNS | Critical infrastructure |
| Payment application | High |
| Logging application | Normal |
| Development application | Low |
 
Now imagine that your cluster has insufficient resources to schedule all pending Pods.
 
Without `PriorityClass`, the scheduler does not have a Pod priority mechanism to distinguish these workloads based on business importance.
 
With `PriorityClass`, you can assign different priorities:

- Critical infrastructure Pods receive higher priority.
- Production application Pods receive medium priority.
- Development Pods receive lower priority.

This gives Kubernetes a way to make scheduling decisions based on workload importance.

### What is PriorityClass?

`PriorityClass` is a cluster-scoped Kubernetes API object.
 
It defines a priority value that can be assigned to Pods.
 
**Example:**

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 100000
globalDefault: false
description: "For important production workloads"
```
 
Let's examine its fields.

| Field | Description |
| --- | --- |
| `value` | Numerical priority value |
| `globalDefault` | Whether this class is the default for Pods without an explicit `priorityClassName` |
| `description` | Human-readable description |
 
**Important details:**

- `PriorityClass` is cluster-scoped, not namespace-scoped.
- Higher numerical values mean higher priority.
- The allowed value range is from **`-2,147,483,648`** to **`1,000,000,000`**.
- A `PriorityClass` does not directly allocate or reserve resources.

### Assigning PriorityClass to Pods

After creating a `PriorityClass`, you can assign it to Pods using `priorityClassName`.
 
**Example:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: payment-pod
spec:
  priorityClassName: high-priority
  containers:
    - name: payment
      image: nginx:latest
      resources:
        requests:
          cpu: 500m
          memory: 256Mi
```
 
When Kubernetes creates this Pod:

1. The API server receives the Pod request.
2. The Pod's `priorityClassName` is resolved against the existing `PriorityClass`.
3. Kubernetes assigns the corresponding numerical priority to the Pod's `.spec.priority`.
4. The scheduler uses this priority when making scheduling decisions.

You normally configure `priorityClassName` rather than manually setting the numerical priority field.
 
You can inspect the assigned priority:

```bash
kubectl get pod payment-pod -o yaml
```
 
Look for:

```yaml
spec:
  priorityClassName: high-priority
  priority: 100000
```
 
priority is populated by Kubernetes based on the referenced `PriorityClass`.


### How PriorityClass affects scheduling

This is one of its most important functions.
 
Imagine a node with the following available resources:

> **Available node resources**
>
> - Available CPU → 1 CPU
> - Available memory → 1 GiB
>
> **Two pending Pods**
> - **`Pod A`**
>     - `Priority:` 100
>     - `Requests:` 500m CPU, 512Mi memory
> - **`Pod B`**
>     - `Priority:` 100000
>     - `Requests:` 500m CPU, 512Mi memory
 
Both Pods can fit on the node, but the scheduler prioritizes Pod B in its scheduling queue.
 
The scheduler generally considers higher-priority pending Pods before lower-priority pending Pods.
 
**Important distinction:** Priority does not mean that a Pod automatically gets scheduled. The node must still satisfy its scheduling constraints, including resource requests, node selectors, affinity, taints and tolerations, and other scheduling requirements.
 
For example, a high-priority Pod cannot be scheduled onto a node that does not have sufficient resources simply because its priority is higher.

### **Preemption**: The most important PriorityClass concept

`PriorityClass` becomes particularly interesting when combined with Pod Preemption.
 
**Preemption** allows a higher-priority Pod to cause lower-priority Pods to be evicted from a node to make room for itself.
 
Let's consider this scenario:
 
A node has 4 CPU cores available in total.

| Pod | CPU request | Priority |
| --- | --- | --- | 
| Pod A | 1 CPU | 100 |
| Pod B | 1 CPU | 200 |
| Pod C | 1 CPU | 300 |
| New Pod D | 2 CPU | 100000 |
 
Assume Pods A, B and C are running, consuming 3 CPU in requests, and only 1 CPU remains available. Pod D requests 2 CPU. The scheduler cannot schedule Pod D because only 1 CPU is available. However, Pod D has a higher priority than the existing Pods.

**so:** 

> The scheduler can preempt lower-priority Pods to make room. 

```
Before preemption:

┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
|    Pod A    | |    Pod B    | |    Pod C    | |    Free     |
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘
Three CPU cores allocated, one available.

                           ↓ Preemption

  ┌─────────────────────────────────────────────────────┐
  |               Pod A and Pod B Evicted               |
  | Lower-priority Pods selected as preemption victims. |
  └─────────────────────────────────────────────────────┘
 
After preemption: 
 
┌─────────────┐ ┌──────────────────────────┐ ┌─────────────┐
|    Pod A    | |       Pod D (2 CPU)      | |    Free     |
└─────────────┘ └──────────────────────────┘ └─────────────┘
```

A few important details:

- Preemption is performed by the scheduler.
- The scheduler identifies possible victim Pods with lower priority.
- It attempts to select a suitable set of victims.
- Victims are terminated through the normal Pod deletion process, which includes their termination grace period.
- The higher-priority Pod can then be scheduled.

> Kubernetes tries to minimize disruption when selecting victims. It does not simply kill every lower-priority Pod.

### Does a higher-priority Pod always preempt a lower-priority Pod?

No. Several conditions matter:

- The new Pod must be unschedulable due to resource or scheduling constraints.
- There must be suitable lower-priority victim Pods.
- Removing those victims must make the node feasible for the pending Pod.
- `PodDisruptionBudgets` can influence victim selection.

### What is **`preemptionPolicy`**?
`PriorityClass` has another important field:

```yaml
preemptionPolicy: Never
```
 
There are two possible values:

- **`PreemptLowerPriority`** →Allows this class's Pods to preempt lower-priority Pods.
- **`Never`** → Prevents Pods using this class from preempting other Pods.
 
**Default:**

```yaml
preemptionPolicy: PreemptLowerPriority
```
 
**Example:**

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: important-but-non-preempting
value: 500000
preemptionPolicy: Never
globalDefault: false
description: "High scheduling priority without preemption"
```
 
A Pod using this class:

- Gets considered before lower-priority pending Pods.
- Cannot preempt lower-priority running Pods.
- Can still be preempted by a higher-priority Pod.

This is useful when you want a workload to have preferential scheduling without allowing it to evict other workloads.

### `PodDisruptionBudget` and `PriorityClass`

These two concepts are related but serve different purposes.
 
- **`PodDisruptionBudget`** (PDB) defines how many replicas of an application can be unavailable during certain voluntary disruptions.
- **`PriorityClass`** determines the relative priority of Pods and influences scheduling and preemption.
 
**An important detail:**
 
The scheduler considers PDBs when selecting preemption victims, but a PDB is not an absolute guarantee against preemption.
 
If no suitable alternative exists, the scheduler can preempt Pods in violation of their PDB. Therefore, do not assume that a PDB protects a Pod absolutely from PriorityClass-based preemption.

### System PriorityClasses
 
Kubernetes provides two built-in PriorityClasses:

| PriorityClass | Priority value | Purpose |
| --- | --- | --- |
| system-cluster-critical | 2000000000 | Critical cluster-level components |
| system-node-critical | 2000001000 | Critical node-level components |
 
These are reserved high-priority classes used by important Kubernetes system components.
 
Notice that these values exceed the normal user-defined `PriorityClass` maximum of **`1,000,000,000`**.
 
You can inspect them:

```bash
kubectl get priorityclass
```
 
Example output:
 
```bash
NAME                      VALUE        GLOBAL-DEFAULT
system-cluster-critical   2000000000   false
system-node-critical      2000001000   false
```
 
Do not assign these classes to ordinary application workloads. They are intended for critical system components.

### What is **`globalDefault`**?

Suppose you create this `PriorityClass`:
 
```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: default-priority
value: 100
globalDefault: true
```
 
Now, Pods that do not explicitly specify `priorityClassName` receive this default priority.
 
**Important rules:**

- Only one `PriorityClass` should have `globalDefault: true`.
- If multiple PriorityClasses have it set to true, newly created Pods without an explicit priority class receive the lowest priority value among those classes.
- If no global default exists, Pods without `priorityClassName` receive priority 0.
- Changing the global default does not retroactively change the priority of existing Pods.

In most production clusters, explicitly assigning PriorityClasses to important workloads is preferable to relying on a global default.

### PriorityClass does not guarantee resource availability
 
`PriorityClass` is not a resource reservation mechanism.
 
Compare these Kubernetes concepts:

| Mechanism | Purpose |
| --- | --- |
| **`PriorityClass`** | Defines workload importance and scheduling/preemption priority. |
| Resource requests | Defines the resources a container requests for scheduling and resource accounting. |
| Resource limits | Defines resource usage limits for containers. |
| **`ResourceQuota`** | Limits aggregate resource consumption in a namespace. |
| **`LimitRange`** | Defines default and permitted resource requests/limits. |
| **`PodDisruptionBudget`** | Controls certain voluntary disruptions to application availability. |
 
For example, a Pod with priority `1,000,000` does not automatically receive more CPU than a Pod with priority `100`.
 
If both are running on the same node, CPU scheduling and allocation are governed by mechanisms such as Linux CPU scheduling and container resource configuration, not `PriorityClass`.

### Practical administration commands

- **`kubectl get priorityclass`** → List PriorityClasses
- **`kubectl describe priorityclass high-priority`** → Inspect a `PriorityClass`
- **`kubectl get pod POD -o jsonpath='{.spec.priority}'`** → Display numerical priority
- **`kubectl get pod POD -o jsonpath='{.spec.priorityClassName}'`** → Display assigned `PriorityClass`
- **`kubectl delete priorityclass high-priority`** → Delete a `PriorityClass`

**One important operational detail:** 
deleting a `PriorityClass` does not delete existing Pods using it. However, you should not delete a class while workloads still depend on it, because new Pods referencing that class cannot be admitted successfully.

### Production design example

For a production Kubernetes cluster, you might define a priority hierarchy like this:
 
| PriorityClass | Value | Workload |
| --- | --- | --- |
| `production-critical` | 900000 | Critical production services |
| `production-high` | 500000 | Important production services |
| `production-normal` | 100000 | Normal production services |
| development | 1000 | Development workloads |
| No class | 0 | Unclassified workloads |

### Summery

- `PriorityClass` is a cluster-scoped object.
- Higher numerical values represent higher priority.
- `PriorityClass` affects scheduling queue ordering.
- **Preemption** allows higher-priority Pods to evict lower-priority Pods.
- **`preemptionPolicy: Never`** prevents a Pod from preempting lower-priority Pods, but does not protect it from being preempted.
- PDBs influence preemption victim selection but are not absolute protection.
- `PriorityClass` does not reserve CPU or memory.
- `PriorityClass` does not guarantee that a Pod will be scheduled.
- ``globalDefault`` applies to newly created Pods without an explicit priority class.
- The built-in system PriorityClasses have reserved values above the normal user-defined range.

---