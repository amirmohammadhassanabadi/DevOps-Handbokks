# **`NetworkPolicy`**


A Kubernetes `NetworkPolicy` is an API resource that controls network communication **to** and **from** selected Pods.

It acts as a Pod-level network access control mechanism. You can use it to define:

- **Ingress rules:** Control traffic entering selected Pods.
- **Egress rules:** Control traffic leaving selected Pods.

Network policies use Pod and namespace labels to identify workloads, rather than relying exclusively on static IP addresses. This makes them suitable for Kubernetes environments where Pods are frequently created, destroyed, and assigned different IP addresses.

However, defining a NetworkPolicy resource does not mean Kubernetes itself enforces it. A network plugin must implement `NetworkPolicy` enforcement.

Examples of CNIs that support `NetworkPolicy` include:

- Cilium
- Calico
- Antrea
- Weave Net (legacy/deprecated project)

Basic Flannel networking does not provide standard `NetworkPolicy` enforcement by itself. Additional components are required if `NetworkPolicy` enforcement is needed.

## `NetworkPolicy` and Cilium

Cilium supports the standard Kubernetes `NetworkPolicy` API and provides its own extended policy resources.

| Resource | Scope | Main purpose |
|---|---|---|
| `NetworkPolicy` | Namespace | Standard Kubernetes L3/L4 policy |
| `CiliumNetworkPolicy` (CNP) | Namespace | Cilium-specific policy extensions |
| `CiliumClusterwideNetworkPolicy` (CCNP) | Cluster | Cluster-wide Cilium policy |

The distinction is important:

- A standard `NetworkPolicy` is portable across CNIs that implement the Kubernetes `NetworkPolicy` specification.
- A `CiliumNetworkPolicy` uses Cilium-specific capabilities, so it is not portable to other CNIs.
- A `CiliumClusterwideNetworkPolicy` allows cluster-wide policy definitions and can also target nodes for supported host policies.

Cilium supports features beyond the standard Kubernetes API, including:

- DNS-aware policies
- FQDN-based egress policies
- HTTP Layer 7 policies
- Cilium identity and entity-based rules
- Explicit deny policies
- Host firewall policies

---

## Default Network Behavior

By default, if no `NetworkPolicy` selects a Pod for a particular direction, traffic in that direction is allowed.

For example, in a namespace without applicable NetworkPolicies:

- Pods can communicate with other Pods.
- Pods can receive connections from other Pods.
- Pods can initiate connections to external destinations, subject to other network controls.

There is no automatic Pod-to-Pod isolation merely because Pods are deployed in different namespaces.

`NetworkPolicy` introduces isolation by selecting Pods.

### Ingress and Egress Isolation Are Independent

Ingress and egress isolation are separate.

For example, suppose a policy selects a backend Pod and specifies:

```yaml
policyTypes:
  - Ingress
```

The selected Pod becomes ingress-isolated, but its egress traffic remains unrestricted unless another applicable policy isolates egress.

---

## How `NetworkPolicy` Works

The standard Kubernetes `NetworkPolicy` model is based on an allow-list approach.

A policy:

1. Selects one or more Pods.
2. Specifies whether ingress, egress, or both directions are isolated.
3. Defines the traffic that is allowed in those directions.

For an isolated direction, traffic that does not match an applicable allow rule is denied.

### Policies Are Additive

Standard Kubernetes NetworkPolicies do not provide explicit deny rules.

Multiple policies selecting the same Pod are combined additively.

For example:

- Policy A allows `frontend` Pods to access `backend`.
- Policy B allows `monitoring` Pods to access `backend`.

The result is:

| Source | Destination | Result |
|---|---|---|
| frontend | backend | Allowed |
| monitoring | backend | Allowed |
| another application | backend | Denied, if no other rule allows it |

A broader allow rule can therefore permit traffic that another policy was intended to restrict. Standard `NetworkPolicy` has no deny rule that overrides an allow rule.

**Important:** This additive model applies to standard Kubernetes `NetworkPolicy`. Cilium provides additional deny-policy capabilities.

---

## `NetworkPolicy` Structure

The basic structure is:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: example-policy
  namespace: application
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
  ingress: []
  egress: []
```

The main fields are:

| Field | Purpose |
|---|---|
| `apiVersion` | Kubernetes API version. |
| `kind` | Resource type: `NetworkPolicy`. |
| `metadata` | Resource name, namespace, labels, and annotations. |
| `spec.podSelector` | Selects the Pods protected by the policy. |
| `spec.policyTypes` | Defines which traffic directions are isolated. |
| `spec.ingress` | Defines allowed incoming traffic. |
| `spec.egress` | Defines allowed outgoing traffic. |

### **Deeper Dive**:

- ### `podSelector`

    Defines which Pods the policy applies to.

    Example:

    ```yaml
    podSelector:
      matchLabels:
        app: backend
    ```

    This policy selects Pods with the label `app=backend` in the policy's own namespace.

    An empty selector selects every Pod in that namespace:

    ```yaml
    podSelector: {}
    ```

    **Important:** A standard `NetworkPolicy` is namespace-scoped. Its `podSelector` cannot directly select Pods in another namespace.

- ### `policyTypes`

    Defines the directions in which the selected Pods are isolated.

    Possible values:

    - `Ingress`
    - `Egress`

    Example:

    ```yaml
    policyTypes:
      - Ingress
      - Egress
    ```

    If `policyTypes` is omitted:

    - `Ingress` is included by default.
    - `Egress` is included if the policy has an egress rule.
    - If there are no egress rules, egress isolation is not enabled by default.

    For clarity and security, explicitly specifying `policyTypes` is generally preferable.

    - ### `ingress`

        Defines allowed incoming connections.

        Each ingress rule can contain:

        - `from`: Allowed traffic sources.
        - `ports`: Allowed destination ports and protocols.

        Example:

        ```yaml
        ingress:
          - from:
              - podSelector:
                  matchLabels:
                    app: frontend
            ports:
              - protocol: TCP
                port: 8080
        ```

        This allows traffic from selected frontend Pods to the selected destination Pods on TCP port 8080.

    - ### `egress`

        Defines allowed outgoing connections.

        Each egress rule can contain:

        - `to`: Allowed traffic destinations.
        - `ports`: Allowed destination ports and protocols.

        Example:

        ```yaml
        egress:
          - to:
              - ipBlock:
                  cidr: 10.20.0.0/16
            ports:
              - protocol: TCP
                port: 443
        ```

        This allows the selected Pods to initiate TCP connections to destinations in `10.20.0.0/16` on port 443.

---

## Selectors and NetworkPolicy Peers

The `from` and `to` fields use peer definitions to identify traffic sources and destinations.

The standard Kubernetes API supports three main peer types:

- ### `podSelector`

    Selects Pods using labels.

    Example:

    ```yaml
    from:
      - podSelector:
          matchLabels:
            app: frontend
    ```

    This selects frontend Pods in the same namespace as the NetworkPolicy.

- ### namespaceSelector

    Selects namespaces using namespace labels.

    Example:

    ```yaml
    from:
      - namespaceSelector:
          matchLabels:
            team: payments
    ```

    This allows traffic from Pods in namespaces labeled `team=payments`.

    Remember that a namespace has its own labels, separate from the labels on its Pods.

    You can inspect namespace labels with:

    ```bash
    kubectl get namespaces --show-labels
    ```

- ### ipBlock

    Selects traffic based on IP CIDR ranges.
    
    Example:
    
    ```yaml
    egress:
      - to:
          - ipBlock:
              cidr: 192.168.1.0/24
    ```
    
    This allows egress traffic to the specified IP range.
    
    You can exclude specific ranges using `except`:
    
    ```yaml
    ipBlock:
      cidr: 192.168.1.0/24
      except:
        - 192.168.1.10/32
    ```
    
    This allows traffic to the CIDR range except for `192.168.1.10`.
    
    **Important:** `ipBlock` is generally intended for cluster-external IP ranges. Pod IPs are dynamic, and the way Service NAT, load balancers, and other address translation mechanisms interact with `ipBlock` enforcement can vary by networking implementation.
    
    Do not use `ipBlock` as a replacement for Pod and namespace selectors when selecting Kubernetes workloads.
    
### Combining namespaceSelector and podSelector

You can combine both selectors in one peer entry.

Example:

```yaml
from:
  - namespaceSelector:
      matchLabels:
        team: payments
    podSelector:
      matchLabels:
        role: api
```

This means:

> Allow Pods with `role=api` that belong to namespaces labeled `team=payments`.

The two selectors in the same list item are combined with logical **AND**.

A common mistake is to separate them into two list items:

```yaml
from:
  - namespaceSelector:
      matchLabels:
        team: payments
  - podSelector:
      matchLabels:
        role: api
```

This has a different meaning. The list items are combined with logical OR:

- Any Pod in a namespace labeled `team=payments`, OR
- Any Pod with `role=api` in the policy's own namespace.

The difference between **AND** and **OR** is important when writing policies.

---

## Ports and Protocols

`NetworkPolicy` can restrict traffic by destination port and protocol.

Example:

```yaml
ports:
  - protocol: TCP
    port: 8080
  - protocol: UDP
    port: 5353
```

Supported standard protocols include:

- `TCP`
- `UDP`
- `SCTP`, if supported by the network plugin

If `protocol` is omitted, TCP is assumed.

### Numeric and Named Ports

A port can be specified as a number:

```yaml
ports:
  - protocol: TCP
    port: 8080
```

Or as a named port:

```yaml
ports:
  - protocol: TCP
    port: http
```

For a named port, the Pod must define a matching named container port.

Example:

```yaml
containers:
  - name: backend
    image: nginx
    ports:
      - name: http
        containerPort: 8080
        protocol: TCP
```

### Port Ranges with endPort

Kubernetes supports port ranges through `endPort`.

Example:

```yaml
ports:
  - protocol: TCP
    port: 8000
    endPort: 8100
```

This allows TCP traffic to destination ports from `8000` through `8100`, inclusive.

Important restrictions:

- `endPort` requires `port`.
- Both fields must be numeric.
- `endPort` must be greater than or equal to `port`.
- The network plugin must support this feature.

---

## Understanding NetworkPolicy Rule Logic

A `NetworkPolicy` contains lists of ingress and egress rules.

It is important to understand how these lists are evaluated.

- ### **OR** Between **Rules**

    Different rules in the same ingress or egress list are alternatives.

    For example:

    ```yaml
    ingress:
      - from:
          - podSelector:
              matchLabels:
                app: frontend

      - from:
          - namespaceSelector:
              matchLabels:
                team: monitoring
    ```

    This allows traffic from either:

    - Frontend Pods in the same namespace, OR
    - Pods in namespaces labeled `team=monitoring`.

- ### **OR** Between **Peers**

    Multiple peers within a single `from` or `to` list are also alternatives.

    ```yaml
    from:
      - podSelector:
          matchLabels:
            app: frontend
      - podSelector:
          matchLabels:
            app: monitoring
    ```

    This allows traffic from either selected Pod group.

- ### **AND** Between **Peer Selectors**

    When `namespaceSelector` and `podSelector` appear in the same peer entry, both must match.

- ### **OR** Between **Ports**

    Multiple port entries are alternatives.

    ```yaml
    ports:
      - protocol: TCP
        port: 8080
      - protocol: TCP
        port: 8443
    ```

    This allows either destination port.

- ### **AND** Between **Peer** and **Port** Conditions

    Within one ingress or egress rule, the peer condition and port condition must both match.

    For example:

    ```yaml
    ingress:
      - from:
          - podSelector:
              matchLabels:
                app: frontend
        ports:
          - protocol: TCP
            port: 8080
    ```

    This means:

    > Allow traffic from frontend Pods AND to TCP port 8080.

    It does not mean that traffic from frontend Pods can access every port.

---

## Default Deny Policies

A common security approach is to begin with a default-deny policy and then add explicit allow policies.

This follows the principle of least privilege.

### Default Deny Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

This selects all Pods in the namespace and isolates their ingress traffic.

No incoming traffic is allowed unless another applicable policy permits it.

### Default Deny Egress

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
spec:
  podSelector: {}
  policyTypes:
    - Egress
```

This selects all Pods in the namespace and isolates their egress traffic.

No outgoing traffic is allowed unless another applicable policy permits it.

**Important:** A default-deny policy does not mean that every possible network protocol or node-level communication is necessarily blocked. Standard Kubernetes NetworkPolicy behavior is defined primarily for TCP, UDP, and SCTP. Other traffic, including some ICMP behavior, is implementation-dependent.

---

## DNS and NetworkPolicy

One of the most common problems when introducing egress isolation is accidentally blocking DNS.

Applications normally use DNS to resolve Kubernetes Services and external domain names.

For example, an application might access:

```text
backend.application.svc.cluster.local
```

Before establishing the connection, it needs to resolve the name through the configured DNS resolver.

If egress is isolated and DNS traffic is not allowed, name resolution can fail even when the application has permission to connect to the destination.

A typical DNS allow rule is:

```yaml
egress:
  - to:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: kube-system
        podSelector:
          matchLabels:
            k8s-app: kube-dns
    ports:
      - protocol: UDP
        port: 53
      - protocol: TCP
        port: 53
```

This allows DNS traffic to Pods labeled `k8s-app=kube-dns` in the `kube-system` namespace.

Why both UDP and TCP?

- DNS normally uses UDP.
- TCP is also used for DNS, including some large responses and fallback situations.

The namespace label `kubernetes.io/metadata.name` is automatically populated by Kubernetes.

**Important:** This rule allows DNS communication to CoreDNS. It does not restrict which domain names the application can resolve. Standard Kubernetes `NetworkPolicy` has no FQDN-based destination selector.

Cilium provides DNS-aware policies and FQDN-based egress rules.

---
