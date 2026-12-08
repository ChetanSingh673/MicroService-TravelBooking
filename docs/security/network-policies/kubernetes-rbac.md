# Kubernetes RBAC – Role-Based Access Control

## 1. Objective

Implemented Kubernetes Role-Based Access Control (RBAC) in the TravelBooking microservices project to manage access to Kubernetes resources based on user responsibilities.

The main objective is to provide different permission levels for administrators and operational users instead of giving every user full access to the Kubernetes cluster.

Three separate access levels are configured:

1. **Admin:** Full cluster-wide access to Kubernetes resources.
2. **General:** Operational permissions within the `travel-booking` namespace.
3. **Other:** Read-only access to application resources within the `travel-booking` namespace.

Each access level uses a dedicated Kubernetes ServiceAccount, and separate kubeconfig files are created to access the cluster with the corresponding permissions.

## 2. RBAC Architecture

The RBAC implementation uses the following Kubernetes resources:

- **ServiceAccount:** Provides an identity for authentication with the Kubernetes API.
- **ClusterRole:** Defines permissions that can apply across the cluster.
- **ClusterRoleBinding:** Assigns a ClusterRole to a user, group, or ServiceAccount across the cluster.
- **Role:** Defines permissions within a particular namespace.
- **RoleBinding:** Assigns a Role to a user, group, or ServiceAccount within a namespace.
- **ServiceAccount Token:** Provides a credential for authenticating to the Kubernetes API.
- **Kubeconfig:** Stores the cluster connection details, identity, and authentication information.

### Access Level Overview

| Access Level | RBAC Resource | Scope | Permission |
|---|---|---|---|
| Admin | ClusterRole + ClusterRoleBinding | Cluster-wide | Full access |
| General | Role + RoleBinding | `travel-booking` namespace | Operational access |
| Other | Role + RoleBinding | `travel-booking` namespace | Read-only access |

## 3. Folder Structure

The RBAC YAML manifests and kubeconfig files are maintained separately.

### Kubernetes RBAC Manifests

```text
k8s/
└── rbac/
    ├── serviceaccounts.yaml
    ├── admin-clusterrole.yaml
    ├── admin-clusterrolebinding.yaml
    ├── general-role.yaml
    ├── general-rolebinding.yaml
    ├── other-role.yaml
    └── other-rolebinding.yaml
```

### Kubeconfig Files

```text
kubeconfig/
├── admin-kubeconfig.yaml
├── general-kubeconfig.yaml
└── other-kubeconfig.yaml
```

**Security note:** Keep generated tokens and real kubeconfig credentials outside the Git repository. Commit only sanitized examples containing placeholders.

## 4. Create ServiceAccounts

**File:** `k8s/rbac/serviceaccounts.yaml`

Create three separate ServiceAccounts for the three access levels.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: travelbooking-admin
  namespace: travel-booking
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: travelbooking-general
  namespace: travel-booking
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: travelbooking-other
  namespace: travel-booking
```

### Explanation

- `travelbooking-admin`: Identity for the administrator.
- `travelbooking-general`: Identity for users who perform operational activities.
- `travelbooking-other`: Identity for users who need read-only access.

All three ServiceAccounts are created in the `travel-booking` namespace.

Apply the configuration:

```bash
kubectl apply -f k8s/rbac/serviceaccounts.yaml
```

Verify:

```bash
kubectl get serviceaccounts -n travel-booking
```

## 5. Admin – Full Cluster-Wide Access

The Admin role is designed to provide full access to Kubernetes resources across the cluster.

It uses a ClusterRole and ClusterRoleBinding because the permissions must apply beyond a single namespace.

### 5.1 Create Admin ClusterRole

**File:** `k8s/rbac/admin-clusterrole.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: travelbooking-admin-clusterrole
rules:
  - apiGroups: ["*"]
    resources: ["*"]
    verbs: ["*"]
```

### Explanation

- `apiGroups: ["*"]`: Applies to all API groups.
- `resources: ["*"]`: Applies to all Kubernetes resources.
- `verbs: ["*"]`: Allows all supported actions, including get, list, create, update, patch, and delete.

This provides broad administrative permissions across the Kubernetes cluster.

### 5.2 Create Admin ClusterRoleBinding

**File:** `k8s/rbac/admin-clusterrolebinding.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: travelbooking-admin-clusterbinding
subjects:
  - kind: ServiceAccount
    name: travelbooking-admin
    namespace: travel-booking
roleRef:
  kind: ClusterRole
  name: travelbooking-admin-clusterrole
  apiGroup: rbac.authorization.k8s.io
```

### Explanation

- `subjects`: Identifies the ServiceAccount receiving permissions.
- `kind: ServiceAccount`: Indicates that the subject is a ServiceAccount.
- `name`: Identifies the Admin ServiceAccount.
- `namespace`: Specifies where the ServiceAccount exists.
- `roleRef`: Connects the ServiceAccount to the Admin ClusterRole.

The ClusterRoleBinding grants the Admin ServiceAccount the permissions defined in the ClusterRole across the cluster.

Apply both files:

```bash
kubectl apply -f k8s/rbac/admin-clusterrole.yaml
kubectl apply -f k8s/rbac/admin-clusterrolebinding.yaml
```

## 6. General – Operational Permissions

The General role provides operational access within the `travel-booking` namespace.

It allows users to inspect application resources, view logs, delete pods for recovery, update Deployments, and scale Deployments.

### 6.1 Create General Role

**File:** `k8s/rbac/general-role.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: travelbooking-general-role
  namespace: travel-booking

rules:
  # View Pods, logs, Services, Endpoints, Events and ConfigMaps
  - apiGroups: [""]
    resources: ["pods", "pods/log", "services", "endpoints", "events", "configmaps"]
    verbs: ["get", "list", "watch"]

  # Delete Pods for operational recovery
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["delete"]

  # View Deployments and ReplicaSets
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch"]

  # Update or restart Deployments
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["update", "patch"]

  # Scale Deployments
  - apiGroups: ["apps"]
    resources: ["deployments/scale"]
    verbs: ["get", "update", "patch"]
```

### Explanation

**Core API resources:**

Allows users to view:

- Pods
- Pod logs
- Services
- Endpoints
- Events
- ConfigMaps

**Pod deletion:**

Allows users to delete pods when operational recovery is required. Kubernetes Deployments can create replacement pods when their replica count requires them.

**Deployment and ReplicaSet access:**

Allows users to inspect Deployments and ReplicaSets.

**Deployment updates:**

Allows users to update or patch Deployments, including restarting them using an appropriate Deployment update.

**Deployment scaling:**

Allows users to update the scale subresource to increase or decrease the number of Deployment replicas.

### 6.2 Create General RoleBinding

**File:** `k8s/rbac/general-rolebinding.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: travelbooking-general-binding
  namespace: travel-booking
subjects:
  - kind: ServiceAccount
    name: travelbooking-general
    namespace: travel-booking
roleRef:
  kind: Role
  name: travelbooking-general-role
  apiGroup: rbac.authorization.k8s.io
```

### Explanation

The RoleBinding connects the `travelbooking-general` ServiceAccount to the `travelbooking-general-role`.

Because this is a RoleBinding in the `travel-booking` namespace, the permissions are limited to that namespace.

Apply both files:

```bash
kubectl apply -f k8s/rbac/general-role.yaml
kubectl apply -f k8s/rbac/general-rolebinding.yaml
```

## 7. Other – Read-Only Permissions

The Other role is designed for users who need to monitor and inspect application resources without modifying them.

It provides read-only access within the `travel-booking` namespace.

### 7.1 Create Other Role

**File:** `k8s/rbac/other-role.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: travelbooking-other-role
  namespace: travel-booking

rules:
  # Read Pods, logs, Services, Endpoints, Events and ConfigMaps
  - apiGroups: [""]
    resources: ["pods", "pods/log", "services", "endpoints", "events", "configmaps"]
    verbs: ["get", "list", "watch"]

  # Read Deployments and ReplicaSets
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch"]
```

### Explanation

The Other role allows users to:

- View application pods.
- Read pod logs.
- View Services and Endpoints.
- View Kubernetes Events.
- View ConfigMaps.
- View Deployments and ReplicaSets.

It does not grant permissions to create, update, patch, or delete these resources.

### 7.2 Create Other RoleBinding

**File:** `k8s/rbac/other-rolebinding.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: travelbooking-other-binding
  namespace: travel-booking
subjects:
  - kind: ServiceAccount
    name: travelbooking-other
    namespace: travel-booking
roleRef:
  kind: Role
  name: travelbooking-other-role
  apiGroup: rbac.authorization.k8s.io
```

### Explanation

The RoleBinding connects the `travelbooking-other` ServiceAccount to the `travelbooking-other-role`.

This ensures that the user receives only the read-only permissions defined in the Role within the `travel-booking` namespace.

Apply both files:

```bash
kubectl apply -f k8s/rbac/other-role.yaml
kubectl apply -f k8s/rbac/other-rolebinding.yaml
```

## 8. Apply All RBAC Manifests

After creating the YAML files, apply the complete RBAC directory.

```bash
kubectl apply -f k8s/rbac/
```

Verify ServiceAccounts:

```bash
kubectl get serviceaccounts -n travel-booking
```

Verify Roles:

```bash
kubectl get roles -n travel-booking
```

Verify ClusterRoles:

```bash
kubectl get clusterroles
```

Verify RoleBindings:

```bash
kubectl get rolebindings -n travel-booking
```

Verify ClusterRoleBindings:

```bash
kubectl get clusterrolebindings
```

## 9. Generate ServiceAccount Tokens

Kubernetes ServiceAccount tokens are used to authenticate the ServiceAccounts with the Kubernetes API server.

Generate a token for each ServiceAccount.

### 9.1 Generate Admin Token

```bash
kubectl create token travelbooking-admin -n travel-booking
```

### 9.2 Generate General Token

```bash
kubectl create token travelbooking-general -n travel-booking
```

### 9.3 Generate Other Token

```bash
kubectl create token travelbooking-other -n travel-booking
```

Each command returns a token that can be used for authentication.

**Important:** These tokens are time-limited by default. Do not assume that a generated token is permanent. Generate or renew credentials as required, and never commit actual token values to GitHub.

## 10. Create Separate Kubeconfig Files

Kubeconfig files allow users to connect to the Kubernetes API server using their assigned ServiceAccount credentials.

Three separate kubeconfig files are created:

```text
kubeconfig/
├── admin-kubeconfig.yaml
├── general-kubeconfig.yaml
└── other-kubeconfig.yaml
```

Each file contains:

- Kubernetes API server endpoint.
- Cluster certificate authority data.
- User identity.
- ServiceAccount token.
- Context connecting the cluster and user.

### 10.1 Get Existing Cluster Configuration

On a machine that already has access to the cluster, inspect the current kubeconfig:

```bash
cat ~/.kube/config
```

Identify the following values:

- `server`: Kubernetes API server endpoint.
- `certificate-authority-data`: Base64-encoded CA certificate data.

Use the correct values from the target cluster.

**Note:** The API server endpoint must be reachable from the machine where the kubeconfig will be used. Do not assume an EC2 private IP is accessible from an external workstation.

### 10.2 Admin Kubeconfig

**File:** `kubeconfig/admin-kubeconfig.yaml`

```yaml
apiVersion: v1
kind: Config
clusters:
  - name: kubernetes
    cluster:
      certificate-authority-data: <YOUR_BASE64_CA_CERTIFICATE>
      server: https://<YOUR_API_SERVER_ENDPOINT>:6443

users:
  - name: admin
    user:
      token: <ADMIN_TOKEN>

contexts:
  - name: admin-context
    context:
      cluster: kubernetes
      user: admin

current-context: admin-context
preferences: {}
```

Replace:

- `<YOUR_BASE64_CA_CERTIFICATE>` with the cluster CA data.
- `<YOUR_API_SERVER_ENDPOINT>` with the actual API server endpoint.
- `<ADMIN_TOKEN>` with the generated Admin ServiceAccount token.

### 10.3 General Kubeconfig

**File:** `kubeconfig/general-kubeconfig.yaml`

```yaml
apiVersion: v1
kind: Config
clusters:
  - name: kubernetes
    cluster:
      certificate-authority-data: <YOUR_BASE64_CA_CERTIFICATE>
      server: https://<YOUR_API_SERVER_ENDPOINT>:6443

users:
  - name: general
    user:
      token: <GENERAL_TOKEN>

contexts:
  - name: general-context
    context:
      cluster: kubernetes
      user: general

current-context: general-context
preferences: {}
```

Replace the placeholders with the cluster CA data, API server endpoint, and General ServiceAccount token.

### 10.4 Other Kubeconfig

**File:** `kubeconfig/other-kubeconfig.yaml`

```yaml
apiVersion: v1
kind: Config
clusters:
  - name: kubernetes
    cluster:
      certificate-authority-data: <YOUR_BASE64_CA_CERTIFICATE>
      server: https://<YOUR_API_SERVER_ENDPOINT>:6443

users:
  - name: other
    user:
      token: <OTHER_TOKEN>

contexts:
  - name: other-context
    context:
      cluster: kubernetes
      user: other

current-context: other-context
preferences: {}
```

Replace the placeholders with the cluster CA data, API server endpoint, and Other ServiceAccount token.

## 11. Access the Cluster Using Different Kubeconfig Files

Use the `KUBECONFIG` environment variable to select which kubeconfig file kubectl should use.

### Admin Access

```bash
export KUBECONFIG=./kubeconfig/admin-kubeconfig.yaml
```

Verify the current context:

```bash
kubectl config current-context
```

Check pods:

```bash
kubectl get pods -n travel-booking
```

### General Access

```bash
export KUBECONFIG=./kubeconfig/general-kubeconfig.yaml
```

Verify:

```bash
kubectl config current-context
kubectl get deployments -n travel-booking
```

### Other Access

```bash
export KUBECONFIG=./kubeconfig/other-kubeconfig.yaml
```

Verify:

```bash
kubectl config current-context
kubectl get pods -n travel-booking
```

For a single command without changing the environment variable, use:

```bash
kubectl --kubeconfig=./kubeconfig/other-kubeconfig.yaml get pods -n travel-booking
```

## 12. Verify RBAC Permissions

Use `kubectl auth can-i` to verify which actions each ServiceAccount is allowed to perform.

### 12.1 Admin Permissions

Check whether Admin can list pods:

```bash
kubectl auth can-i list pods \
  --all-namespaces \
  --as=system:serviceaccount:travel-booking:travelbooking-admin
```

Check whether Admin can create namespaces:

```bash
kubectl auth can-i create namespaces \
  --as=system:serviceaccount:travel-booking:travelbooking-admin
```

Expected result for both: `yes`.

### 12.2 General Permissions

Check whether General can view pods:

```bash
kubectl auth can-i get pods -n travel-booking \
  --as=system:serviceaccount:travel-booking:travelbooking-general
```

Check whether General can view pod logs:

```bash
kubectl auth can-i get pods/log -n travel-booking \
  --as=system:serviceaccount:travel-booking:travelbooking-general
```

Check whether General can delete pods:

```bash
kubectl auth can-i delete pods -n travel-booking \
  --as=system:serviceaccount:travel-booking:travelbooking-general
```

Check whether General can update Deployments:

```bash
kubectl auth can-i patch deployments -n travel-booking \
  --as=system:serviceaccount:travel-booking:travelbooking-general
```

Check whether General can create namespaces:

```bash
kubectl auth can-i create namespaces \
  --as=system:serviceaccount:travel-booking:travelbooking-general
```

Expected results:

- View pods: `yes`
- View pod logs: `yes`
- Delete pods: `yes`
- Patch Deployments: `yes`
- Create namespaces: `no`

### 12.3 Other Read-Only Permissions

Check whether Other can view pods:

```bash
kubectl auth can-i get pods -n travel-booking \
  --as=system:serviceaccount:travel-booking:travelbooking-other
```

Check whether Other can view pod logs:

```bash
kubectl auth can-i get pods/log -n travel-booking \
  --as=system:serviceaccount:travel-booking:travelbooking-other
```

Check whether Other can view Deployments:

```bash
kubectl auth can-i get deployments -n travel-booking \
  --as=system:serviceaccount:travel-booking:travelbooking-other
```

Check whether Other can delete pods:

```bash
kubectl auth can-i delete pods -n travel-booking \
  --as=system:serviceaccount:travel-booking:travelbooking-other
```

Check whether Other can update Deployments:

```bash
kubectl auth can-i patch deployments -n travel-booking \
  --as=system:serviceaccount:travel-booking:travelbooking-other
```

Expected results:

- View pods: `yes`
- View pod logs: `yes`
- View Deployments: `yes`
- Delete pods: `no`
- Patch Deployments: `no`

**Note:** `kubectl auth can-i --as` uses impersonation. The identity running the test must itself have permission to impersonate the specified ServiceAccount. Alternatively, run the tests using each actual kubeconfig file.

## 13. Permission Comparison

| Operation | Admin | General | Other |
|---|---|---|---|
| View Pods | Yes | Yes | Yes |
| View Pod Logs | Yes | Yes | Yes |
| View Services | Yes | Yes | Yes |
| View ConfigMaps | Yes | Yes | Yes |
| View Events | Yes | Yes | Yes |
| View Deployments | Yes | Yes | Yes |
| Delete Pods | Yes | Yes | No |
| Update Deployments | Yes | Yes | No |
| Scale Deployments | Yes | Yes | No |
| Create Namespaces | Yes | No | No |
| Cluster-wide access | Yes | No | No |

The comparison describes the permissions granted by these RBAC manifests. Other independently assigned permissions or cluster-level policies may affect the effective permissions.

## 14. Security Considerations

- Follow the principle of least privilege when assigning Kubernetes permissions.
- Avoid providing full cluster-wide access to regular operational users.
- Protect Admin tokens and kubeconfig files because they provide privileged access.
- Do not commit actual tokens, private credentials, or sensitive kubeconfig files to GitHub.
- Use short-lived ServiceAccount tokens and renew them when required.
- Restrict access to the machine or location where privileged kubeconfig files are stored.
- Use separate identities for different operational responsibilities.
- Regularly review Roles, ClusterRoles, RoleBindings, and ClusterRoleBindings.
- Avoid granting application pods unnecessary Kubernetes API permissions.
- Remember that a ServiceAccount created for human access is a Kubernetes identity; it does not automatically create an IAM user or an AWS EKS access entry.

## 15. Important Implementation Notes

### Admin permissions

The Admin ClusterRole shown here grants very broad permissions, including access to secrets and cluster-level resources. It is highly privileged and should be used only for trusted administrators.

### General permissions

The General Role allows users to update and patch Deployments. This can enable changes beyond simple restarts, so grant this access only to trusted operators.

### Namespace scope

General and Other permissions are limited to the `travel-booking` namespace because their permissions are defined through namespace-scoped Roles and RoleBindings.

### EKS authentication

If the Kubernetes cluster is accessed through AWS EKS, the API server endpoint, CA certificate, and network connectivity must be configured correctly. A manually constructed ServiceAccount kubeconfig authenticates using the ServiceAccount token; it does not use the normal AWS IAM `aws eks get-token` authentication flow.

## 16. Benefits

- Provides separate access levels for administrators and operational users.
- Restricts General users to required operational activities.
- Provides read-only access for users who only need to monitor application resources.
- Prevents regular users from receiving unnecessary cluster-wide privileges.
- Uses separate ServiceAccounts and kubeconfig files for each access level.
- Improves Kubernetes cluster security through controlled access permissions.
- Makes user access easier to manage and audit.

## 17. GitHub References

**Application Repository:**

[MicroService-TravelBooking](https://github.com/ChetanSingh673/MicroService-TravelBooking)

**Documentation Repository:**

[TravelBooking-Documentation](https://github.com/ChetanSingh673/TravelBooking-Documentation)

**RBAC YAML Manifests:**

[RBAC Configuration – k8s/rbac](https://github.com/ChetanSingh673/MicroService-TravelBooking/tree/main/k8s/rbac)

**Kubeconfig Files:**

Keep actual kubeconfig files and generated credentials private. If you want to publish examples, commit sanitized templates with placeholders instead.

---

## Summary

Implemented Kubernetes RBAC in the TravelBooking microservices project using three separate ServiceAccounts: Admin, General, and Other.

Admin receives full cluster-wide permissions, General receives operational permissions within the `travel-booking` namespace, and Other receives read-only permissions within the same namespace.

Separate Role and ClusterRole configurations, bindings, ServiceAccount tokens, and kubeconfig files provide controlled access to the Kubernetes cluster based on user responsibilities.