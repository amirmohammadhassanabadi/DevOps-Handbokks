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

## How NetworkPolicy Is Enforced

Kubernetes stores and distributes NetworkPolicy resources through its API. It does not itself implement packet filtering.

The CNI plugin is responsible for enforcing the policy.

For example:

- ### Calico

  Calico can enforce network policy using Linux networking mechanisms such as iptables or its eBPF datapath, depending on its configuration.

- ### Cilium

  Cilium uses eBPF programs in the Linux kernel to enforce network policy.

  A simplified flow is:

  ```text
  NetworkPolicy resource
          ↓
  Kubernetes API Server
          ↓
  Cilium Agent on each node
          ↓
  Policy evaluation and endpoint identity
          ↓
  eBPF programs and policy maps
          ↓
  Linux kernel packet processing
          ↓
  Traffic allowed or dropped
  ```

  The Cilium agent watches Kubernetes resources and translates applicable policies into enforcement state for the Pods running on its node.

  The enforcement does not require a separate userspace firewall process to inspect every packet.

### Why eBPF?

eBPF allows Cilium to attach programs to relevant networking paths in the Linux kernel.

These programs can inspect packet metadata, identify endpoints, evaluate policy, and make allow/drop decisions.

Cilium can therefore enforce policies at the kernel networking layer without depending on a large collection of manually managed iptables rules.

---

## Cilium's Identity-Based Policy Model

One of Cilium's important differences is its identity-based networking model.

Traditional IP-based filtering identifies endpoints using their IP addresses.

Cilium can identify endpoints using security identities derived from their labels.

For example, consider:

```text
Pod A:
  app=frontend
  namespace=production

Pod B:
  app=backend
  namespace=production
```

Cilium associates labels with security identities. Pods with equivalent relevant labels can share an identity.

The identity represents the endpoint's security-relevant attributes, rather than relying solely on its IP address.

This has an important consequence:

When a Pod is recreated and receives a different IP address, its security identity can remain the same if its relevant labels remain the same.

Cilium can then continue applying the appropriate policy without requiring administrators to maintain lists of changing Pod IP addresses.

### Identity and Cluster Communication

For traffic between nodes, Cilium can carry endpoint identity information in its datapath, depending on the networking mode and configuration.

The receiving node can use this identity to evaluate whether the source endpoint is permitted to communicate with the destination endpoint.

This is particularly useful in clusters where Pods move between nodes and receive different IP addresses.

---

# Cilium Network Policy Resources

Cilium provides two main custom resources for defining extended policies.

## CiliumNetworkPolicy (CNP)

A `CiliumNetworkPolicy` applies within a namespace.

It uses `endpointSelector` to select destination endpoints and provides Cilium-specific fields for describing traffic sources, destinations, ports, and Layer 7 rules.

Example:

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: backend-policy
  namespace: production
spec:
  description: "Allow frontend access to backend"
  endpointSelector:
    matchLabels:
      app: backend
  ingress:
    - fromEndpoints:
        - matchLabels:
            app: frontend
            k8s:io.kubernetes.pod.namespace: production
      toPorts:
        - ports:
            - port: "8080"
              protocol: TCP
```

The important fields are:

| Field | Purpose |
|---|---|
| `description` | Human-readable description of the policy. |
| `endpointSelector` | Selects the destination endpoints to protect. |
| `ingress` | Defines allowed incoming traffic. |
| `egress` | Defines allowed outgoing traffic. |
| `fromEndpoints` | Selects source endpoints by identity labels. |
| `toEndpoints` | Selects destination endpoints by identity labels. |
| `fromEntities` | Selects predefined Cilium entities as traffic sources. |
| `toEntities` | Selects predefined Cilium entities as destinations. |
| `toPorts` | Restricts traffic by destination port and optionally Layer 7 rules. |
| `toFQDNs` | Selects external destinations using DNS names or patterns. |

The `k8s:` prefix identifies labels originating from Kubernetes metadata.

For example:

```yaml
k8s:io.kubernetes.pod.namespace: production
```

matches Pods in the `production` namespace.

## CiliumClusterwideNetworkPolicy (CCNP)

A `CiliumClusterwideNetworkPolicy` is not restricted to a single namespace.

Example:

```yaml
apiVersion: cilium.io/v2
kind: CiliumClusterwideNetworkPolicy
metadata:
  name: restrict-production
spec:
  endpointSelector:
    matchLabels:
      k8s:io.kubernetes.pod.namespace: production
  ingress:
    - fromEntities:
        - cluster
```

This selects matching endpoints across the cluster and allows ingress from the Cilium `cluster` entity.

A cluster-wide policy can be useful for enforcing organizational security requirements, such as baseline rules that must apply across namespaces.

**Important:** Cilium policy selection and rule evaluation have their own semantics. Do not assume that adding a Cilium deny policy works exactly like adding another standard Kubernetes NetworkPolicy. Cilium's deny policies have their own precedence and behavior.

---

## Cilium Entities

Cilium provides predefined entities that represent categories of network endpoints.

Instead of selecting individual Pods, an entity can represent a broader group.

Common entities include:

| Entity | Meaning |
|---|---|
| `all` | All traffic endpoints. |
| `world` | Endpoints outside the cluster. |
| `cluster` | Endpoints inside the local cluster. |
| `host` | The local node's host endpoint. |
| `remote-node` | Other cluster nodes. |
| `health` | Cilium health endpoints. |
| `ingress` | Cilium ingress-related identity. |
| `init` | Endpoints with the reserved init identity. |
| `unmanaged` | Unmanaged endpoints. |

For example, allow egress to destinations outside the cluster:

```yaml
egress:
  - toEntities:
      - world
```

Or allow ingress from other Pods and endpoints within the cluster:

```yaml
ingress:
  - fromEntities:
      - cluster
```

Entities are useful when the intended security boundary is broader than a specific Pod label selector.

The exact set of entities and their applicability should be checked against the Cilium version and configuration being used.

---

## Cilium Layer 7 Network Policies

Standard Kubernetes NetworkPolicy works at Layer 3 and Layer 4.

It can restrict traffic using:

- IP addresses and CIDR ranges
- TCP, UDP, and supported protocols
- Destination ports

It cannot express rules such as:

- Allow only `GET` requests.
- Allow access to `/api/users`.
- Deny access to `/admin`.
- Require a specific HTTP header.

Cilium extends network policy to Layer 7 for supported application protocols.

For HTTP policy enforcement, Cilium redirects matching traffic through an Envoy proxy. Envoy inspects the HTTP request and applies the configured L7 rules.

A simplified flow:

```text
Application Pod
      ↓
Cilium eBPF policy enforcement
      ↓
Envoy proxy
      ↓
HTTP request inspection
      ↓
Request allowed or rejected
      ↓
Destination Pod
```

### Example: Allow only `GET /public`

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: backend-http-policy
  namespace: production
spec:
  description: "Allow only GET /public from frontend"
  endpointSelector:
    matchLabels:
      app: backend
  ingress:
    - fromEndpoints:
        - matchLabels:
            app: frontend
            k8s:io.kubernetes.pod.namespace: production
      toPorts:
        - ports:
            - port: "8080"
              protocol: TCP
          rules:
            http:
              - method: "GET"
                path: "/public"
```

Explanation:

- `endpointSelector` selects backend Pods.
- `fromEndpoints` selects frontend Pods in the production namespace.
- `toPorts` restricts the rule to TCP port 8080.
- `rules.http` defines HTTP-specific conditions.
- `method: GET` allows GET requests.
- `path: /public` matches the specified request path.

Requests using another method or a different path will not satisfy the HTTP allow rule.

The HTTP path is matched using an extended POSIX regular expression. For exact matching, a pattern such as `/public$` is more precise than `/public`, because the latter can also match paths beginning with that string.

For example:

```yaml
rules:
  http:
    - method: "GET"
      path: "/public$"
```

### Matching HTTP Headers

Cilium can also match HTTP headers.

Example:

```yaml
rules:
  http:
    - method: "GET"
      path: "/api"
      headers:
        - "X-Environment: production"
```

This allows matching requests that contain the specified header.

### Important L7 Considerations

- L7 rules are attached to L4 port rules.
- Cilium uses Envoy for supported L7 inspection.
- L7 policies add proxying and inspection overhead.
- The relevant Cilium agent and Envoy components must be available.
- For HTTPS, Cilium cannot inspect encrypted HTTP paths and headers merely by observing encrypted packets. TLS visibility or termination must be configured appropriately for the use case.
- L7 policy violations may result in application-level responses such as HTTP 403 rather than simply a silent packet drop.

---

## Cilium DNS Policies and FQDN-Based Egress

This is one of the most useful Cilium extensions.

Standard Kubernetes `NetworkPolicy` cannot express:

> Allow this Pod to connect only to `api.github.com`.

It can allow an IP range or a selected Pod, but it does not understand DNS names as destinations.

Cilium supports DNS-aware policies using:

- DNS Layer 7 rules
- `toFQDNs`

### How `toFQDNs` Works

Suppose a Pod needs to access:

```text
api.github.com
```

The destination IP address may change over time.

Cilium can observe DNS responses through its DNS proxy and learn the IP addresses returned for the allowed domain.

It then uses the learned IP addresses to enforce egress policy.

Simplified flow:

```text
Application Pod
      ↓ DNS query: api.github.com
Cilium DNS proxy
      ↓
DNS resolver
      ↓ DNS response containing IP address
Cilium learns the returned IP
      ↓
Cilium updates FQDN-derived policy state
      ↓
Application connects to the learned IP
```

Cilium uses DNS response information and DNS TTLs to manage the IP addresses associated with FQDN policy rules.

### Example: Allow access to api.github.com

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: allow-github-api
  namespace: production
spec:
  description: "Allow backend Pods to access the GitHub API"
  endpointSelector:
    matchLabels:
      app: backend
  egress:
    # Permit DNS queries to CoreDNS.
    - toEndpoints:
        - matchLabels:
            k8s:io.kubernetes.pod.namespace: kube-system
            k8s:k8s-app: kube-dns
      toPorts:
        - ports:
            - port: "53"
              protocol: UDP
            - port: "53"
              protocol: TCP
          rules:
            dns:
              - matchName: "api.github.com"

    # Permit HTTPS connections to the learned IP addresses.
    - toFQDNs:
        - matchName: "api.github.com"
      toPorts:
        - ports:
            - port: "443"
              protocol: TCP
```

Explanation:

1. `endpointSelector` selects backend Pods.
2. The first egress rule allows DNS requests to CoreDNS.
3. `rules.dns` permits queries for `api.github.com`.
4. `toFQDNs` identifies the domain whose resolved IP addresses can be used as egress destinations.
5. The second rule permits TCP port 443 to those learned IP addresses.

This is more flexible than maintaining a static list of external IP addresses.

### matchName and matchPattern

Cilium supports two useful matching methods:

Exact domain:

```yaml
toFQDNs:
  - matchName: "api.github.com"
```

Domain pattern:

```yaml
toFQDNs:
  - matchPattern: "*.github.com"
```

`matchName` matches a specific domain.

`matchPattern` allows matching a pattern of domain names.

Be careful with wildcard patterns. Allowing `*.example.com` can provide access to more destinations than intended.

### DNS Policy Is Not Automatically Domain-Based Application Authorization

An important distinction:

- DNS policy controls which DNS names can be queried.
- `toFQDNs` controls which resolved destination IP addresses can be reached.
- These mechanisms do not inspect the application-level URL path or authenticate the remote server's identity.

Also, DNS interception and FQDN policies rely on a trusted DNS resolution path. Cilium recommends directing DNS policy enforcement toward trusted resolvers, such as the cluster DNS service, rather than allowing arbitrary DNS servers to influence the learned IP set.

---

## 16. Cilium Deny Policies

Standard Kubernetes NetworkPolicy is additive and does not provide explicit deny rules.

Cilium adds deny-policy capabilities.

For example, a Cilium deny policy can explicitly deny traffic from a particular endpoint or entity.

A simplified example:

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: deny-untrusted-ingress
  namespace: production
spec:
  description: "Deny ingress from untrusted endpoints"
  endpointSelector:
    matchLabels:
      app: backend
  ingressDeny:
    - fromEntities:
        - world
```

This denies ingress traffic from the `world` entity to the selected backend endpoints.

### Deny and Allow Precedence

Cilium deny rules are not simply another additive allow rule.

When applicable, Cilium deny rules take precedence over allow rules.

This is useful when implementing policies such as:

- Deny all external traffic to a sensitive workload.
- Deny a particular source even if another broad allow policy exists.
- Apply a cluster-wide security restriction.

However, deny policies should be designed carefully. A broad deny rule can override connectivity that an application depends on.

Use the Cilium documentation for the exact precedence and exceptions applicable to your Cilium release.

---

## 17. Cilium Policy Enforcement Modes

Cilium has a configurable policy enforcement mode.

The main modes are:

| Mode | Behavior |
|---|---|
| `default` | Endpoints are unrestricted until selected by policy; selected directions become restricted. |
| `always` | Policy enforcement is enabled for all endpoints, even if no policy selects them. |
| `never` | Policy enforcement is disabled, even if policies select endpoints. |

The common default is `default`.

The mode can be configured through the Helm value:

```yaml
policyEnforcementMode: default
```

Or the corresponding Cilium agent configuration.

### Per-Direction Enforcement

In default mode, ingress and egress isolation are independent.

For example, if a policy selects an endpoint and contains an ingress section, ingress becomes isolated.

If it contains an egress section, egress becomes isolated.

This is why you must inspect both directions when troubleshooting connectivity.

### enableDefaultDeny

Cilium policies also support `enableDefaultDeny` in applicable policy types.

Example:

```yaml
spec:
  enableDefaultDeny:
    ingress: false
    egress: false
```

This can prevent a policy from automatically switching the selected endpoint into default-deny mode for the specified direction.

It is useful in special cases, such as observing or intercepting DNS traffic without intending to block unrelated traffic.

However, it has important limitations. In particular, disabling default deny does not make restrictive L7 rules harmless. L7 rules can still restrict traffic.

Do not use this field casually as a way to avoid understanding the policy's effect.

---

## 18. Host Policies and Host Firewall

Standard Kubernetes NetworkPolicy primarily protects Pod networking. It is not a general firewall for Kubernetes nodes.

Cilium provides Host Firewall capabilities for protecting node-level networking.

Host policies use `CiliumClusterwideNetworkPolicy`, but use a `nodeSelector` rather than an `endpointSelector`.

Example:

```yaml
apiVersion: cilium.io/v2
kind: CiliumClusterwideNetworkPolicy
metadata:
  name: protect-worker-nodes
spec:
  nodeSelector:
    matchLabels:
      node-role: worker
  ingress:
    - fromEntities:
        - cluster
    - toPorts:
        - ports:
            - port: "22"
              protocol: TCP
```

This is a simplified example of a host policy targeting nodes labeled `node-role=worker`.

Host Firewall must be enabled in Cilium's configuration. Merely creating a host policy does not enable the feature.

For example, the Helm configuration includes:

```yaml
hostFirewall:
  enabled: true
```

Host policies require careful planning because they can affect access to the Kubernetes API server, SSH, etcd, node services, and other critical infrastructure.

Do not confuse:

- Pod NetworkPolicy: protects Pod endpoints.
- Host Firewall policy: protects node/host networking.

---

## 19. Important NetworkPolicy Caveats

### 19.1. NetworkPolicy Is Namespace-Scoped

A standard NetworkPolicy only selects Pods in its own namespace.

To select Pods from other namespaces as sources or destinations, use `namespaceSelector`.

Cilium's CNP and CCNP provide additional selection mechanisms.

### 19.2. HostNetwork Pods

Pods using:

```yaml
hostNetwork: true
```

share the node's network namespace.

Their traffic does not behave like ordinary Pod-network traffic, so standard Pod NetworkPolicy should not be assumed to protect them in the same way.

Cilium Host Firewall is a separate mechanism for host-level protection.

### 19.3. Node and External Traffic

Traffic involving nodes, host-networked workloads, Services, load balancers, and external addresses can be affected by routing, NAT, and implementation-specific behavior.

For example, source IP addresses may be rewritten before policy evaluation.

Kubernetes does not define every detail of how `ipBlock` interacts with all possible NAT and Service implementations.

Therefore, test policies in the actual cluster and network path.

### 19.4. Health Checks and Probes

Kubelet probes, node-originated traffic, and traffic involving host networking can have different paths from ordinary Pod-to-Pod communication.

Do not assume that allowing traffic from an application Pod automatically permits node-originated probes.

Validate the actual path and enforcement behavior for your CNI and cluster configuration.

### 19.5. Policies Are Applied Dynamically

When Pods are created, deleted, or moved to other nodes, Cilium updates the endpoint and policy state.

You do not need to maintain static Pod IP lists when using label-based endpoint selection.

### 19.6. Policy Does Not Replace Other Security Controls

NetworkPolicy is one layer of workload security.

It does not replace:

- Application authentication and authorization
- TLS encryption
- Kubernetes RBAC
- Pod Security Standards
- Node firewall rules
- External firewall and WAF controls

Use multiple security layers where appropriate.

---

## 20. Real-World Application Policy Design

Consider a typical three-tier application:

```text
                Internet
                   |
                   v
               Frontend
                   |
                   v
                  API
                   |
                   v
                Database
```

A reasonable network access design might be:

| Workload | Ingress allowed | Egress allowed |
|---|---|---|
| Frontend | External traffic through the approved entry point | API |
| API | Frontend | Database and required external services |
| Database | API | Only required database dependencies, if any |

The idea is to avoid unrestricted connectivity between application tiers.

For example:

- The frontend should not connect directly to the database.
- The database should not accept connections from arbitrary Pods.
- The API should only receive traffic from approved application components.
- External egress should be limited to required services.

In practice, you should also account for:

- DNS
- Monitoring
- Logging
- Metrics scraping
- Service discovery
- Authentication services
- Backup systems
- Required control-plane or node communication

A default-deny policy can expose hidden dependencies that were previously allowed by the cluster's unrestricted networking.

---

## 21. Debugging NetworkPolicy with Cilium

When a connection fails, do not immediately assume the NetworkPolicy is responsible.

Check the application, DNS, Service, EndpointSlice, routing, and Cilium policy state.

### Inspect Kubernetes NetworkPolicies

```bash
kubectl get networkpolicy -A
kubectl describe networkpolicy <policy-name> -n <namespace>
kubectl get networkpolicy <policy-name> -n <namespace> -o yaml
```

### Inspect Cilium Policies

```bash
kubectl get ciliumnetworkpolicies -A
kubectl get ciliumclusterwidenetworkpolicies
kubectl describe ciliumnetworkpolicy <policy-name> -n <namespace>
```

### Check Cilium Status

```bash
cilium status
```

### Inspect Endpoint Identities and Policy State

On the relevant Cilium agent:

```bash
cilium-dbg endpoint list
```

This displays Cilium endpoints, their identities, and policy enforcement status.

### Inspect Policy Decisions

```bash
cilium-dbg monitor -t policy-verdict
```

This helps identify whether traffic is allowed, denied, or audited by Cilium policy enforcement.

### Inspect Policy State

```bash
cilium-dbg policy get
```

This displays the policy state loaded by the Cilium agent.

### Observe Traffic with Hubble

If Hubble is installed and enabled:

```bash
hubble observe --verdict DROPPED
```

To observe traffic related to a particular Pod:

```bash
hubble observe --pod production/backend
```

Hubble is especially useful because it provides flow visibility and can show policy verdicts, source and destination identities, and traffic metadata.

**Important:** The exact `cilium-dbg` and Hubble command options can vary by Cilium release. Check the installed version's CLI help when necessary.

---

## 22. NetworkPolicy vs. Ingress and Gateway API

NetworkPolicy and Ingress/Gateway API solve different problems.

| Feature | NetworkPolicy | Ingress / Gateway API |
|---|---|---|
| Main purpose | Network access control | Traffic routing and exposure |
| Primary layers | L3/L4 | Primarily L7 for HTTP routing |
| Controls | Which endpoints may communicate | Where incoming application traffic is routed |
| Example | Allow frontend Pods to reach backend Pods on TCP 8080 | Route `/api` to the backend Service |
| Enforcement | CNI / datapath | Ingress or Gateway implementation |

Example:

Gateway API decides:

```text
/api     -> backend Service
/images  -> image Service
```

NetworkPolicy decides:

```text
frontend Pods -> backend Pods on TCP 8080: allowed
other Pods    -> backend Pods: denied
```

These mechanisms complement each other.

A Gateway API route does not automatically authorize arbitrary Pod-to-Pod traffic, and a NetworkPolicy does not define HTTP routing rules.

---

## 23. Summary

Kubernetes NetworkPolicy provides Pod-level network isolation using label selectors and allow rules.

Key points:

- A CNI must implement NetworkPolicy enforcement.
- Standard NetworkPolicy is namespace-scoped.
- `podSelector` identifies the destination Pods protected by the policy.
- `from` and `to` identify traffic sources and destinations.
- `namespaceSelector` selects namespaces.
- `ipBlock` selects IP ranges.
- Ingress and egress isolation are independent.
- Standard Kubernetes NetworkPolicy uses additive allow rules and has no explicit deny rules.
- DNS must be allowed when egress is isolated and applications depend on DNS.
- Standard NetworkPolicy primarily controls Layer 3 and Layer 4 traffic.
- Cilium enforces policies using eBPF and endpoint identities.
- Cilium extends the standard API with DNS, FQDN, Layer 7, entity-based, deny, and host policies.
- Cilium uses Envoy for supported Layer 7 policy enforcement.
- NetworkPolicy complements Gateway API and application-level security; it does not replace them.

---
---
---
---
---

# this should be put in `NetworkPolicy Structure` section in `egress` section

1- about this part that you told me, i have question:
egress:
  - to:
      - ipBlock:
          cidr: 10.20.0.0/16
    ports:
      - protocol: TCP
        port: 443
what if we wanted to say for example the pods only can talk to service with label X.

Then you should use podSelector or namespaceSelector instead of ipBlock.

But there is an important distinction: a Kubernetes Service is not directly selected by a standard NetworkPolicy. NetworkPolicy selects Pods, not Services.

Let's say you have:
- An application Pod that needs to communicate with a backend.
- A Service named backend-service.
- The Service selects Pods labeled app=backend.
For example, the backend Service:
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  selector:
    app: backend
  ports:
    - port: 8080
      targetPort: 8080
The backend Pods have this label:
labels:
  app: backend
You can allow egress from your application Pods to those backend Pods using:
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-egress
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: frontend
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: backend
      ports:
        - protocol: TCP
          port: 8080
What does this mean?
Source
Frontend Pod

app=frontend
Allowed
TCP port 8080
Destination
Backend Pods

app=backend
The frontend Pods can initiate TCP connections to backend Pods on port 8080. Other destinations are not allowed by this policy if egress is isolated and no other policy allows them.
What if the backend Service is in another namespace?
Suppose the backend is in the backend namespace. You need both selectors:
egress:
  - to:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: backend
        podSelector:
          matchLabels:
            app: backend
    ports:
      - protocol: TCP
        port: 8080
Here, both conditions must match:
- Namespace must be backend.
- Pod must have app=backend.
Important: Does this mean traffic is allowed only through that Service?
No. This is an important limitation.

The policy allows traffic to the selected backend Pods on port 8080, regardless of whether the frontend accesses them through:
- The backend Service's ClusterIP.
- The backend Pod IP directly.
- Another Service that selects the same Pods.
Standard NetworkPolicy does not identify a Service by its name or label. It controls traffic based on the actual endpoints and network addresses involved.

What about Cilium?

Cilium also provides toServices in CiliumNetworkPolicy, which lets you express egress access using a Kubernetes Service reference.

For example:
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: allow-backend-service
  namespace: production
spec:
  endpointSelector:
    matchLabels:
      app: frontend
  egress:
    - toServices:
        - k8sService:
            serviceName: backend-service
            namespace: backend
This is a Cilium-specific extension. Cilium tracks the Service's selected backend endpoints and applies the policy accordingly. It is useful when you want to express the policy in terms of a Kubernetes Service rather than manually selecting its Pods.

My recommendation: For portable Kubernetes policies, use namespaceSelector + podSelector. When working specifically with Cilium, learn toServices as an additional option. Remember that neither approach is an application-level authorization mechanism; it controls network reachability.