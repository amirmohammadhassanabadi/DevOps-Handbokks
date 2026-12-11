# `RuntimeClass` in Kubernetes

`RuntimeClass` is a Kubernetes mechanism that allows you to select which container runtime configuration should be used to run a Pod.

It is particularly useful when a Kubernetes cluster supports multiple runtime environments, such as:

- Standard containers using **containerd** with the default OCI runtime (**runc**).
- Sandboxed containers using gVisor.
- Hardware-virtualized containers using Kata Containers.

The main purpose of RuntimeClass is to provide different runtime isolation and execution environments for different workloads within the same Kubernetes cluster.

### Why do we need RuntimeClass?

First, consider a typical Kubernetes cluster running RKE2 with containerd.

When you deploy a Pod, Kubernetes schedules it onto a node. The kubelet on that node communicates with the container runtime through the Container Runtime Interface (CRI).

The runtime then creates and manages the containers.

In a typical configuration, containerd uses runc as its default OCI runtime.

**Traditional container execution:**

```
Pod
↓
Application container
↓
kubelet
↓
CRI requests
↓
containerd
↓
runc
```

> **runc creates containers using Linux kernel isolation mechanisms**

This is perfectly suitable for most workloads. However, there are situations where you need stronger isolation between workloads.

For example:

Imagine that you operate a Kubernetes cluster hosting applications from multiple customers. Some applications execute untrusted code.

Although containers provide isolation through Linux namespaces, cgroups, capabilities, seccomp, and other kernel mechanisms, containers generally share the host kernel. This means that a kernel vulnerability could potentially compromise the isolation between containers and the host.

You might want to execute untrusted workloads inside a stronger isolation boundary. This is where alternative container runtimes become useful.

For example:

- **gVisor**: Provides an additional application-kernel isolation layer.
- **Kata Containers**: Runs workloads inside lightweight virtual machines, providing a separate guest kernel.

`RuntimeClass` allows you to select these runtime configurations at the Pod level.

## What exactly is RuntimeClass?

`RuntimeClass` is a cluster-scoped Kubernetes API object.

It defines a runtime handler that the kubelet can use when creating a Pod.

Example:

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
```

Let's understand the fields:

- `metadata.nameName`: used by Pods to reference this `RuntimeClass`
- `handler`: Runtime handler configured in the container runtime

The most important field is **`handler`**. It identifies a runtime handler that must already be configured on the node's container runtime.

**Important:** Creating a `RuntimeClass` object does not install or configure a new runtime. You must configure the underlying runtime separately on the nodes. For example, creating a `RuntimeClass` named `gvisor` does not install `gVisor` or make `containerd` understand the `runsc` handler.

## How does RuntimeClass work?

Let's say your cluster uses containerd and supports two runtime handlers:

| `RuntimeClass` | Handler | Purpose |
| --- | --- | --- |
| `standard` | `runc` | Normal container execution |
| `gvisor` | `runsc` | Sandboxed container execution |

The containerd configuration must contain both handlers.

Conceptually, containerd has a configuration similar to:

```toml
[plugins."io.containerd.cri.v1.runtime".containerd.runtimes.runc]
  runtime_type = "io.containerd.runc.v2"

[plugins."io.containerd.cri.v1.runtime".containerd.runtimes.runsc]
  runtime_type = "io.containerd.runsc.v1"
```

> This is an illustrative configuration, not a complete configuration to copy into every containerd installation. Exact configuration depends on the containerd version and runtime integration.

Now, consider two Pods:

- **Pod A: Normal execution**

    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: normal-pod
    spec:
      containers:
        - name: app
          image: nginx:latest
    ```

    No RuntimeClass is specified, so Kubernetes uses the default runtime configuration of the node.

- **Pod B: Sandboxed execution**

    First, create the `RuntimeClass`:

    ```yaml
    apiVersion: node.k8s.io/v1
    kind: RuntimeClass
    metadata:
      name: gvisor
    handler: runsc
    ```

    Then reference it in the Pod:

    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: sandboxed-pod
    spec:
      runtimeClassName: gvisor
      containers:
        - name: app
          image: nginx:latest
    ```


    The execution flow becomes:

    ```
    kubelet - Reads the Pod's RuntimeClass configuration
    ↓
    CRI - Pod sandbox creation request with runtime handler runsc
    ↓
    containerd - Selects the configured runsc handler
    ↓
    gVisor / runsc - Creates and runs the sandboxed workload
    ```

**Notice something important:**

> Kubernetes does not directly execute `runsc`. The kubelet communicates with containerd through CRI, and containerd selects the configured runtime handler.

> Also, the handler is selected for the Pod sandbox. It is not a separate runtime selection for each container inside the Pod.

---

## RuntimeClass and node scheduling

This is another important part of `RuntimeClass`.

Imagine that you have a cluster with 10 nodes:
- 8 nodes support runc.
- 2 nodes support runsc.

Now you deploy a Pod using:

```yaml
spec:
  runtimeClassName: gvisor
```

**What happens if Kubernetes schedules this Pod onto a node that does not support runsc?**

The kubelet may fail to create the Pod sandbox because the requested runtime handler is not configured.

To prevent this situation, `RuntimeClass` supports a scheduling field.

**Example:**

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc

scheduling:
  nodeSelector:
    runtime: gvisor
  tolerations:
    - key: runtime
      operator: Equal
      value: gvisor
      effect: NoSchedule
```

Let's understand what happens.

- ### `nodeSelector`

    ```yaml
    scheduling:
      nodeSelector:
        runtime: gvisor
    ```

    This ensures that Pods using this RuntimeClass are scheduled only onto nodes with the following label:

    ```bash
    runtime=gvisor
    ```

    You would label the appropriate nodes:

    ```bash
    kubectl label node worker-1 runtime=gvisor
    kubectl label node worker-2 runtime=gvisor
    ```

    This is useful because not every node necessarily supports every runtime handler.

- ### tolerations

    ```yaml
    tolerations:
      - key: runtime
        operator: Equal
        value: gvisor
        effect: NoSchedule
    ```

    Suppose you taint your gVisor nodes:

    ```bash
    kubectl taint nodes worker-1 runtime=gvisor:NoSchedule
    kubectl taint nodes worker-2 runtime=gvisor:NoSchedule
    ```

    Normally, Pods without the corresponding toleration cannot be scheduled onto those nodes.

    `RuntimeClass` can automatically add the specified tolerations to Pods using that class.

    This means you do not have to repeat the same toleration in every Pod manifest.

### How RuntimeClass scheduling works

```
┌───────────────────────────────────────────────────────────────────────────────────────┐
| ┌───────────────────────────────────────────────────────────────────────────────────┐ |
| | RuntimeClass                                                                      | |
| |      ┌────────────────────────────────────────┐                                   | |
| |      | nodeSelector: runtime=gvisor           |                                   | |
| |      | toleration: runtime=gvisor:NoSchedule  |                                   | |
| |      └────────────────────────────────────────┘                                   | |
| └───────────────────────────────────────────────────────────────────────────────────┘ |
|                                          ↓                                            |
| ┌───────────────────────────────────────────────────────────────────────────────────┐ |
| | Pod admission                                                                     | |
| |      The RuntimeClass admission controller applies the scheduling constraints.    | |
| └───────────────────────────────────────────────────────────────────────────────────┘ |
|                                          ↓                                            |
| ┌───────────────────────────────────────────────────────────────────────────────────┐ |
| | Scheduler                                                                         | |
| |      Considers the resulting node selector and tolerations.                       | |
| └───────────────────────────────────────────────────────────────────────────────────┘ |
|                                          ↓                                            |
| ┌───────────────────────────────────────────────────────────────────────────────────┐ |
| | Eligible gVisor node                                                              | |
| |      The node must also satisfy the Pod's other scheduling requirements.          | |
| └───────────────────────────────────────────────────────────────────────────────────┘ |
└───────────────────────────────────────────────────────────────────────────────────────┘
```

There are two important details:

- `RuntimeClass` scheduling constraints are merged with the Pod's existing scheduling constraints. Conflicting node selectors can cause Pod admission to fail.
- RuntimeClass-added tolerations do not remove or override the Pod's existing tolerations.

**Remember:** `RuntimeClass` scheduling constraints are optional. If you do not configure them, Kubernetes does not automatically know which nodes support the specified runtime handler.

### PodOverhead: RuntimeClass and resource accounting

This is a less obvious but important feature.

Some alternative runtimes consume additional resources to provide isolation.

For example, Kata Containers runs workloads inside lightweight virtual machines. The VM itself requires CPU and memory resources beyond the resources requested by the application containers.

Consider:

```yaml
resources:
  requests:
    cpu: 500m
    memory: 512Mi
```

These are the application container's resource requests. But the actual runtime environment might require additional resources.

Kubernetes provides the overhead field in `RuntimeClass` to account for this.

Example:

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: kata
handler: kata-qemu

overhead:
  podFixed:
    cpu: 250m
    memory: 120Mi
```

Now consider a Pod using this RuntimeClass:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: kata-pod
spec:
  runtimeClassName: kata
  containers:
    - name: app
      image: nginx:latest
      resources:
        requests:
          cpu: 500m
          memory: 512Mi
```

The effective resource requests for scheduling become:

| Resource | Application requests | Pod overhead | Total |
| --- | --- | --- | --- |
| CPU | 500m | 250m | 750m |
| Memory | 512Mi | 120Mi | 632Mi |

**Important**
> The scheduler accounts for PodOverhead when calculating the Pod's resource requirements.

This prevents the scheduler from treating a workload as smaller than it actually is from the perspective of its configured runtime overhead.

A few important details:

- `podFixed` defines fixed overhead per Pod, not per container.
- Overhead is added to the Pod's resource accounting; it is not automatically allocated as a separate container.
- The administrator must determine appropriate overhead values.
- Incorrect overhead values can lead to inaccurate resource accounting.

### Different container runtimes and their isolation models

- ### `runc`

    Standard container runtime

    - Uses Linux kernel namespaces and cgroups.
    - Containers share the host kernel.
    - Low overhead and widely used.
    - Suitable for most ordinary workloads.

- ### `gVisor`

    Additional kernel isolation

    - Provides an application-kernel layer called Sentry.
    - Intercepts and handles many application system calls without exposing the full host-kernel interface directly.
    - Reduces the host-kernel attack surface.
    - Can introduce compatibility and performance overhead.

- ### `Kata Containers`

    Virtual-machine isolation

    - Runs workloads inside lightweight virtual machines.
    - Provides a separate guest kernel.
    - Creates a stronger isolation boundary than ordinary shared-kernel containers.
    - Requires additional resources and virtualization support.

**The important distinction:**

| Feature | runc | gVisor | Kata |
| --- | --- | --- | --- |
| Shares host kernel directly | Yes | Not for most application system calls | No |
| Separate guest kernel | No | No | Yes |
| Isolation mechanism | Linux namespaces/cgroups and other kernel controls | Application kernel | Virtual machine |
| Runtime overhead | Low | Additional overhead | Generally higher |

These runtimes have different security and compatibility trade-offs. Neither `gVisor` nor `Kata` automatically makes an application completely secure.

---

## RuntimeClass and the Kubernetes admission process

When a Pod specifies:

```yaml
spec:
  runtimeClassName: kata
```

The `RuntimeClass` admission controller is responsible for looking up the referenced `RuntimeClass` and applying its relevant configuration to the Pod.

In particular, it handles:

- Resolving the RuntimeClass.
- Applying the configured Pod overhead.
- Merging the `RuntimeClass` scheduling constraints into the Pod's scheduling requirements.

If the referenced `RuntimeClass` does not exist, Pod admission fails.

The overall process looks like this:

```
┌──────────────────────────────────────────────────────────────────────────────────────────┐
| ┌──────────────────────────────────────────────────────────────────────────────────────┐ |
| | Pod creation request                                                                 | |
| |      ┌─────────────────────────┐                                                     | |
| |      | runtimeClassName: kata  |                                                     | |
| |      └─────────────────────────┘                                                     | |
| └──────────────────────────────────────────────────────────────────────────────────────┘ |
|                                             ↓                                            |
| ┌──────────────────────────────────────────────────────────────────────────────────────┐ |
| | kube-apiserver                                                                       | |
| |      Authentication, authorization and admission processing.                         | |
| └──────────────────────────────────────────────────────────────────────────────────────┘ |
|                                             ↓                                            |
| ┌──────────────────────────────────────────────────────────────────────────────────────┐ |
| | RuntimeClass admission controller                                                    | |
| |     - Looks up RuntimeClass                                                          | |
| |     - Applies overhead                                                               | |
| |     - Merges scheduling constraints.                                                 | |
| └──────────────────────────────────────────────────────────────────────────────────────┘ |
|                                             ↓                                            |
| ┌──────────────────────────────────────────────────────────────────────────────────────┐ |
| | Pod stored in etcd                                                                   | |
| └──────────────────────────────────────────────────────────────────────────────────────┘ |
|                                             ↓                                            |
| ┌──────────────────────────────────────────────────────────────────────────────────────┐ |
| | kube-scheduler                                                                       | |
| |      Selects an eligible node.                                                       | |
| └──────────────────────────────────────────────────────────────────────────────────────┘ |
|                                             ↓                                            |
| ┌──────────────────────────────────────────────────────────────────────────────────────┐ |
| | kubelet                                                                              | |
| |      Requests Pod sandbox creation through CRI using the configured runtime handler. | |
| └──────────────────────────────────────────────────────────────────────────────────────┘ |
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

The RuntimeClass admission controller does not install the runtime, validate that the runtime executable is operational on every node, or create the sandbox. Those responsibilities belong to the node's runtime configuration and execution components.

---

## RuntimeClass configuration and administration

Here are some useful commands.

- **`kubectl get runtimeclass`** → List RuntimeClasses
- **`kubectl describe runtimeclass gvisor`** → Inspect a RuntimeClass
- **`kubectl get runtimeclass gvisor -o yaml`** → Get its complete YAML
- **`kubectl get pod sandboxed-pod -o jsonpath='{.spec.runtimeClassName}'`** → Check the RuntimeClass assigned to a Pod
- **`kubectl get pod kata-pod -o jsonpath='{.spec.overhead}'`** → Check the Pod overhead
- **`kubectl get pod sandboxed-pod -o wide`** → Check the node where a Pod is running
- **`kubectl label node worker-1 runtime=gvisor`** → Label a node for a particular runtime

**Common troubleshooting scenarios:**

- `RuntimeClass` not found → Incorrect name or missing `RuntimeClass` object
- Pod stuck in `Pending` → RuntimeClass node selector or tolerations do not match available nodes
- `FailedCreatePodSandbox` → Runtime handler is missing or incorrectly configured
- Runtime handler not found → containerd or CRI-O does not recognize the requested handler
- Pod cannot start with Kata → Missing virtualization support, VMM configuration, or other runtime dependencies
- Resource scheduling problems → Incorrect PodOverhead configuration or insufficient node capacity

Useful commands when investigating runtime failures:

```bash
kubectl describe pod sandboxed-pod
```

```bash
kubectl get events -A --sort-by=.lastTimestamp
```

On an RKE2 node using containerd:

```bash
sudo crictl info
```

You can also inspect containerd's runtime configuration and node logs:

```bash
sudo journalctl -u rke2-agent -f
```

For server nodes:

```bash
sudo journalctl -u rke2-server -f
```

The exact configuration location and service arrangement depend on the RKE2 node role and configuration.

---

### Important limitations and considerations

There are several things you should not misunderstand about RuntimeClass.

- **RuntimeClass does not replace the container runtime.**

    For example, if your cluster uses containerd, RuntimeClass does not switch it to CRI-O.

    It selects a runtime handler configured within the existing CRI runtime.

- **RuntimeClass does not install alternative runtimes.**

    Installing and configuring `gVisor` or `Kata` is a node-level responsibility.

- **RuntimeClass does not guarantee security.**

    Selecting `gVisor` or `Kata` provides a different isolation mechanism, but you still need appropriate security controls such as:
    - RBAC.
    - Pod Security Admission.
    - Seccomp.
    - Linux capabilities restrictions.
    - Network policies.
    - Image security and vulnerability scanning.

- **`RuntimeClass` is cluster-scoped.**

    A RuntimeClass can be referenced by Pods in different namespaces.

- **`RuntimeClass` selection is not normally changed on an existing Pod.**

    `spec.runtimeClassName` is an immutable Pod field. To change the runtime, you generally need to recreate the Pod.

- **`RuntimeClass` does not automatically select a runtime based on workload characteristics.**

    You explicitly specify `runtimeClassName` in the Pod specification, or use another mechanism to inject it.

---

### When should you use RuntimeClass?

Here are some practical examples:

| Scenario | Runtime |
| --- | --- |
| Ordinary web applications | runc |
| Databases and normal backend services | runc |
| Untrusted code execution | gVisor or Kata |
| Multi-tenant application platforms | gVisor or Kata, depending on isolation requirements |
| Workloads requiring a separate guest kernel | Kata |
| Workloads requiring hardware virtualization | Kata, where supported |

Do not introduce gVisor or Kata just because they provide stronger isolation. First evaluate application compatibility, performance, operational complexity, and node requirements.

---