# Kubernetes Network Policy – Network Traffic Control

## 1. Objective

Implemented Kubernetes Network Policies in my TravelBooking microservices project using Kubernetes (AWS EKS) and AWS VPC CNI to control and restrict network communication between the frontend, five backend microservices, and PostgreSQL database running inside the cluster.

The main goal is to follow a **Default Deny** approach, where all incoming and outgoing traffic in the `travel-booking` namespace is blocked by default. Only explicitly permitted communication is allowed between the Frontend, User, Search, Booking, Payment, and Notification microservices, PostgreSQL, Kubernetes DNS (CoreDNS), and Prometheus monitoring.

This helps prevent unauthorized communication between microservices, restrict database access to authorized backend microservices, and improve network isolation and security across the TravelBooking architecture.

## 2. Network Policy Architecture

The following network policies control communication between the TravelBooking microservices.

```text
                 TravelBooking Namespace
                         |
                         v
                  Default Deny Policy
                  (Ingress and Egress)
                         |
                         v
                Explicitly Allowed Traffic
                         |
       +-----------------+------------------+
       |                 |                  |
       v                 v                  v
    Frontend        Backend Microservices  PostgreSQL
    Port 80          Ports 3001-3005        Port 5432
       |                 |                  |
       +-----------------+------------------+
                         |
              +----------+----------+
              |                     |
              v                     v
           CoreDNS              Prometheus
          DNS Port 53         Metrics Scraping
```

## 3. Network Policy Folder Structure

All Network Policy YAML manifests are maintained in the following directory:

```text
network-policies/
│
├── 00-default-deny.yaml
├── 01-allow-dns.yaml
├── 02-allow-frontend.yaml
├── 03-allow-backend.yaml
├── 04-allow-postgres.yaml
├── 05-allow-egress.yaml
└── 06-allow-prometheus.yaml
```

**GitHub Repository:** [View Network Policy YAML Files](YOUR_GITHUB_NETWORK_POLICIES_FOLDER_LINK)

## 4. Network Policy Implementation

### 4.1 Default Deny Policy

**File:** `00-default-deny.yaml`

**Purpose:**

Blocks all incoming and outgoing traffic for every pod in the `travel-booking` namespace by default.

Other Network Policies explicitly allow the required communication.

**Configuration:**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: travel-booking
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

**Explanation:**

- `podSelector: {}` selects all pods in the namespace.
- `Ingress` blocks incoming traffic unless another policy allows it.
- `Egress` blocks outgoing traffic unless another policy allows it.

### 4.2 Allow DNS Policy

**File:** `01-allow-dns.yaml`

**Purpose:**

Allows all pods in the `travel-booking` namespace to communicate with Kubernetes CoreDNS for service-name resolution.

This allows microservices to access other services using Kubernetes DNS names.

**Configuration:**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: travel-booking
spec:
  podSelector: {}
  policyTypes:
    - Egress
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

**Explanation:**

- `podSelector: {}` applies this policy to all pods in the namespace.
- `namespaceSelector` selects the `kube-system` namespace.
- `podSelector` identifies CoreDNS pods using the `k8s-app: kube-dns` label.
- UDP and TCP port `53` are allowed for DNS queries.

### 4.3 Allow Frontend Ingress Policy

**File:** `02-allow-frontend.yaml`

**Purpose:**

Allows incoming traffic from the configured ALB subnet CIDRs to the Frontend microservice on port `80`.

Replace the example CIDRs below with the actual CIDRs of the ALB subnets.

**Configuration:**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-ingress
  namespace: travel-booking
spec:
  policyTypes:
    - Ingress
  podSelector:
    matchLabels:
      app: frontend
  ingress:
    - from:
        - ipBlock:
            cidr: 10.0.1.0/24
        - ipBlock:
            cidr: 10.0.2.0/24
      ports:
        - protocol: TCP
          port: 80
```

**Explanation:**

- `podSelector` selects pods with the label `app: frontend`.
- `ipBlock` allows traffic from the specified ALB subnet CIDRs.
- TCP port `80` is allowed for incoming frontend traffic.

### 4.4 Allow Backend Communication Policy

**File:** `03-allow-backend.yaml`

**Purpose:**

Allows incoming traffic to the five backend microservices from configured ALB subnet CIDRs and other authorized backend microservices.

The five backend microservices are:

1. User Service – Port `3001`
2. Search Service – Port `3002`
3. Booking Service – Port `3003`
4. Payment Service – Port `3004`
5. Notification Service – Port `3005`

**Configuration:**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-communication
  namespace: travel-booking
spec:
  policyTypes:
    - Ingress
  podSelector:
    matchExpressions:
      - key: app
        operator: In
        values:
          - user-service
          - search-service
          - booking-service
          - payment-service
          - notification-service
  ingress:
    # ALB traffic
    - from:
        - ipBlock:
            cidr: 10.0.1.0/24
        - ipBlock:
            cidr: 10.0.2.0/24
      ports:
        - protocol: TCP
          port: 3001
        - protocol: TCP
          port: 3002
        - protocol: TCP
          port: 3003
        - protocol: TCP
          port: 3004
        - protocol: TCP
          port: 3005

    # Internal microservice communication
    - from:
        - podSelector:
            matchExpressions:
              - key: app
                operator: In
                values:
                  - user-service
                  - search-service
                  - booking-service
                  - payment-service
                  - notification-service
      ports:
        - protocol: TCP
          port: 3001
        - protocol: TCP
          port: 3002
        - protocol: TCP
          port: 3003
        - protocol: TCP
          port: 3004
        - protocol: TCP
          port: 3005
```

**Explanation:**

- `podSelector` selects the five backend microservices.
- The first ingress rule allows traffic from the configured ALB subnet CIDRs.
- The second ingress rule allows traffic from the five backend microservices.
- TCP ports `3001–3005` are allowed.

### 4.5 Allow PostgreSQL Policy

**File:** `04-allow-postgres.yaml`

**Purpose:**

Allows only the five backend microservices to connect to PostgreSQL on TCP port `5432`.

The Frontend microservice is not permitted by this policy to connect directly to PostgreSQL.

**Configuration:**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-postgres
  namespace: travel-booking
spec:
  policyTypes:
    - Ingress
  podSelector:
    matchLabels:
      app: postgres
  ingress:
    - from:
        - podSelector:
            matchExpressions:
              - key: app
                operator: In
                values:
                  - user-service
                  - search-service
                  - booking-service
                  - payment-service
                  - notification-service
      ports:
        - protocol: TCP
          port: 5432
```

**Explanation:**

- `podSelector` selects PostgreSQL pods with the label `app: postgres`.
- The `from` selector identifies the five authorized backend microservices.
- TCP port `5432` is allowed for PostgreSQL connections.
- Other pods are not permitted by this policy to initiate connections to PostgreSQL.

### 4.6 Allow Application Egress Policy

**File:** `05-allow-egress.yaml`

**Purpose:**

Allows the Frontend and five backend microservices to initiate outgoing connections to other application microservices and PostgreSQL on the required ports.

**Configuration:**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-application-egress
  namespace: travel-booking
spec:
  policyTypes:
    - Egress
  podSelector:
    matchExpressions:
      - key: app
        operator: In
        values:
          - frontend
          - user-service
          - search-service
          - booking-service
          - payment-service
          - notification-service
  egress:
    # Communication between application pods
    - to:
        - podSelector:
            matchExpressions:
              - key: app
                operator: In
                values:
                  - frontend
                  - user-service
                  - search-service
                  - booking-service
                  - payment-service
                  - notification-service
      ports:
        - protocol: TCP
          port: 80
        - protocol: TCP
          port: 3001
        - protocol: TCP
          port: 3002
        - protocol: TCP
          port: 3003
        - protocol: TCP
          port: 3004
        - protocol: TCP
          port: 3005

    # PostgreSQL
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - protocol: TCP
          port: 5432
```

**Explanation:**

- `podSelector` selects the Frontend and five backend microservices.
- The first egress rule allows outgoing traffic to other application pods on the specified ports.
- The second egress rule allows outgoing PostgreSQL connections on TCP port `5432`.

### 4.7 Allow Prometheus Scraping Policy

**File:** `06-allow-prometheus.yaml`

**Purpose:**

Allows Prometheus running in the `monitoring` namespace to scrape metrics from the five backend microservices.

This policy is required when the backend pods are isolated by the default-deny ingress policy.

**Configuration:**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-prometheus-scraping
  namespace: travel-booking
spec:
  policyTypes:
    - Ingress
  podSelector:
    matchExpressions:
      - key: app
        operator: In
        values:
          - user-service
          - search-service
          - booking-service
          - payment-service
          - notification-service
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring
      ports:
        - protocol: TCP
          port: 3001
        - protocol: TCP
          port: 3002
        - protocol: TCP
          port: 3003
        - protocol: TCP
          port: 3004
        - protocol: TCP
          port: 3005
```

**Explanation:**

- `podSelector` selects the five backend microservices.
- `namespaceSelector` allows incoming traffic from pods in the `monitoring` namespace.
- TCP ports `3001–3005` are allowed for Prometheus scraping.

The application must actually expose metrics on the configured ports for scraping to succeed.

## 5. Enable Network Policy in AWS VPC CNI

Kubernetes Network Policies require a network plugin that supports enforcement. In this project, AWS VPC CNI Network Policy support is enabled through the EKS add-on.

**Command:**

```bash
aws eks update-addon \
  --cluster-name chetan-cluster2026 \
  --addon-name vpc-cni \
  --region ap-south-1 \
  --configuration-values '{"enableNetworkPolicy":"true"}' \
  --resolve-conflicts PRESERVE
```

**Explanation:**

- `--cluster-name` specifies the EKS cluster.
- `--addon-name vpc-cni` identifies the AWS VPC CNI add-on.
- `--region` specifies the AWS region.
- `enableNetworkPolicy` enables Network Policy support.
- `--resolve-conflicts PRESERVE` preserves existing add-on configuration where applicable.

### Verify Add-on Status

```bash
aws eks describe-addon \
  --cluster-name chetan-cluster2026 \
  --addon-name vpc-cni \
  --region ap-south-1 \
  --query 'addon.{Status:status,Configuration:configurationValues}'
```

Expected result:

- Status: `ACTIVE`
- Configuration: `enableNetworkPolicy` set to `true`

**Important:** An `ACTIVE` add-on status alone does not prove that policies are being enforced. Verify that the VPC CNI network policy agent is running and test the actual traffic behavior.

## 6. Apply Network Policies

Navigate to the directory containing the YAML files.

```bash
cd network-policies
```

Apply all Network Policy manifests:

```bash
kubectl apply -f .
```

Expected output:

```text
networkpolicy.networking.k8s.io/default-deny-all created
networkpolicy.networking.k8s.io/allow-dns created
networkpolicy.networking.k8s.io/allow-frontend-ingress created
networkpolicy.networking.k8s.io/allow-backend-communication created
networkpolicy.networking.k8s.io/allow-postgres created
networkpolicy.networking.k8s.io/allow-application-egress created
networkpolicy.networking.k8s.io/allow-prometheus-scraping created
```

The output may show `configured` or `unchanged` if the policies already exist.

## 7. Verify Network Policies

### List Network Policies

```bash
kubectl get networkpolicy -n travel-booking
```

### Describe a Specific Network Policy

```bash
kubectl describe networkpolicy default-deny-all -n travel-booking
```

### Check Application Pods and Labels

```bash
kubectl get pods -n travel-booking --show-labels
```

Verify that the pod labels match the selectors used in the Network Policy manifests.

### Check VPC CNI Network Policy Agent

```bash
kubectl get pods -n kube-system
```

Inspect the `aws-node` pods and verify that the network policy agent is running according to the installed VPC CNI configuration.

## 8. Network Connectivity Validation

After applying the policies, validate the expected communication paths.

| Source | Destination | Expected behavior |
|---|---|---|
| ALB subnets | Frontend pods, port 80 | Allowed |
| ALB subnets | Backend pods, ports 3001–3005 | Allowed |
| Backend microservices | Other backend microservices | Allowed |
| Backend microservices | PostgreSQL, port 5432 | Allowed |
| Frontend | PostgreSQL, port 5432 | Not allowed by PostgreSQL ingress policy |
| Application pods | CoreDNS, port 53 | Allowed |
| Monitoring namespace | Backend metrics ports | Allowed |
| Unauthorized pods | Isolated application pods | Denied unless another policy permits the traffic |

**Note:** Network Policies are additive. If multiple policies select a pod, their allowed traffic is combined. Therefore, a default-deny policy does not override traffic allowed by another matching policy.

## 9. Important Considerations

1. Replace the example ALB subnet CIDRs with the actual subnet CIDRs used by your ALB.
2. Ensure the pod labels in your Network Policies match the labels in your Kubernetes Deployments.
3. Ensure CoreDNS labels match the actual CoreDNS pods in your cluster.
4. Ensure Prometheus metrics endpoints are exposed on the configured ports.
5. Network Policies are namespace-scoped. The `monitoring` namespace selector is used to permit Prometheus ingress.
6. Network Policies do not replace AWS Security Groups or other network security controls.
7. The egress policy shown here does not allow arbitrary external internet access. Add narrowly scoped egress permissions if your microservices require external APIs or other destinations.
8. The policies should be validated against actual application communication requirements before production use.

## 10. Expected Benefits

- Implements default-deny ingress and egress network isolation.
- Restricts unauthorized communication between microservices.
- Controls access to PostgreSQL from authorized backend microservices.
- Allows required Kubernetes DNS communication.
- Supports Prometheus metrics scraping.
- Improves network security and traffic control within AWS EKS.

## 11. GitHub References

**Network Policy YAML Files:**

[View all Network Policy manifests](https://github.com/ChetanSingh673/MicroService-TravelBooking/tree/main/k8s/network-policies)

**Project Repository:**

[MicroService-TravelBooking](https://github.com/ChetanSingh673/MicroService-TravelBooking)
