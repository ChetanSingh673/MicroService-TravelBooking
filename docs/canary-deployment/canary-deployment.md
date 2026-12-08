# Canary Deployment Strategy – TravelBooking Microservices

## 1. Objective

Implemented Canary Deployment for the TravelBooking microservices project using Jenkins, Docker, Kubernetes (AWS EKS), and AWS Application Load Balancer (ALB).

The main objective is to deploy a new application version without directly replacing the existing Stable version. The new version is deployed separately as a Canary deployment, allowing it to be tested while the Stable deployment continues running.

Jenkins automates the complete deployment process, including Docker image building, pushing images to Docker Hub, and updating Kubernetes deployments.

After successful testing, the Canary version can be promoted to Stable using the same tested Docker image without rebuilding it.

## 2. Canary Deployment Architecture

The project uses separate Stable and Canary Deployments for the frontend and backend microservices.

**Main components:**

- **GitHub:** Stores application source code and Kubernetes manifests.
- **Jenkins:** Automates image building, scanning, and deployment.
- **Docker:** Packages the application into container images.
- **Docker Hub:** Stores application Docker images.
- **Kubernetes (AWS EKS):** Runs Stable and Canary deployments.
- **AWS ALB:** Distributes incoming application traffic.
- **Argo CD:** Synchronizes Kubernetes manifests from GitHub with the EKS cluster.

## 3. Deployment Strategy

The deployment process uses two Jenkins parameter values:

| Jenkins Parameter | Purpose |
|---|---|
| `canary` | Builds a new Docker image and deploys it as Canary. |
| `promote-to-stable` | Reuses the tested Canary image and updates the Stable Deployment. |

### Important Deployment Rules

**Rule 1: Canary**

- Build a new Docker image.
- Push the image to Docker Hub.
- Update the Canary Deployment with the new image.
- Keep the existing Stable Deployment running.
- Route traffic between Stable and Canary using the configured ALB traffic weights.

**Rule 2: Promote-to-Stable**

- Reuse the existing tested Canary Docker image.
- Do not build another Docker image.
- Update the Stable Deployment with the same Canary image.
- Kubernetes performs a rolling update of the Stable Deployment.

**Important:** Promotion must use the exact image tested in Canary. Do not rebuild the image during promotion.

## 4. Jenkins Deployment Workflow

The Jenkins pipeline uses the `DEPLOY_VERSION` parameter to decide which deployment operation to perform.

```text
                 Developer
                     |
                     ▼
               GitHub Main
                     |
                     ▼
              Jenkins Pipeline
                     |
                     ▼
            DEPLOY_VERSION Parameter
                     |
             ┌───────┴────────┐
             |                |
             ▼                ▼
          canary        promote-to-stable
             |                |
             ▼                ▼
       Build New Image    Reuse Tested
             |             Canary Image
             ▼                |
       Push to Docker Hub     |
             |                |
             ▼                ▼
       Update Canary      Update Stable
       Deployment         Deployment
             |                |
             ▼                ▼
       Test Canary       Rolling Update
             |                |
             ▼                ▼
       ALB Traffic       Stable Deployment
       Distribution          Updated
```

## 5. Initial Deployment

During the initial application deployment, the Stable version is deployed first.

**Example:**

```text
Frontend Stable Deployment  → v1-build-1
User Stable Deployment      → v1-build-1
Search Stable Deployment   → v1-build-1
Booking Stable Deployment  → v1-build-1
Payment Stable Deployment  → v1-build-1
Notification Stable        → v1-build-1
```

At this stage:

- Stable Deployments run the initial application version.
- Canary Deployments can be created when a new version is ready.
- Kubernetes Services select the appropriate Stable or Canary pods using labels.
- ALB routes traffic according to the configured Ingress rules.

## 6. Canary Deployment Process

When a new application version is ready, select `canary` in the Jenkins parameter.

### Step 1: Developer Pushes New Code

The developer makes application changes and pushes the code to the GitHub main branch.

Example frontend change:

**Previous UI:**

```jsx
<h1 className="text-3xl font-black text-slate-900">
  Welcome back
</h1>

<p className="text-slate-500 mt-1">
  Sign in to continue your journey
</p>
```

**New UI:**

```jsx
<h1 className="text-3xl font-black text-slate-900">
  Welcome to TravelBooking v2.0
</h1>

<p className="text-slate-500 mt-1">
  Your next adventure starts with a single sign-in!
</p>
```

### Step 2: Select Canary in Jenkins

Open the corresponding Jenkins microservice job and select:

```text
DEPLOY_VERSION = canary
```

Jenkins executes the Canary deployment pipeline.

### Step 3: Build and Push a New Docker Image

Jenkins performs the following operations:

1. Checks out the latest application code from GitHub.
2. Installs dependencies.
3. Executes unit tests.
4. Performs SonarQube code analysis.
5. Runs security scans using Gitleaks and Trivy, according to the configured pipeline.
6. Builds a new Docker image.
7. Pushes the image to Docker Hub.

Example image:

```text
chetansingh673/travel-frontend-service:v2-build-2
```

The image tag identifies the new Canary application version.

### Step 4: Deploy the New Image as Canary

Jenkins updates the Canary Deployment manifest with the newly built Docker image.

Example:

```yaml
spec:
  template:
    metadata:
      labels:
        app: frontend
        version: canary
    spec:
      containers:
        - name: frontend
          image: chetansingh673/travel-frontend-service:v2-build-2
```

The updated Canary Deployment is applied or synchronized to Kubernetes through the configured GitOps workflow.

The Stable Deployment continues running its existing image.

### Step 5: Verify Canary Deployment

Check the Stable and Canary Deployments:

```bash
kubectl get deployments -n travel-booking
```

Check the application pods:

```bash
kubectl get pods -n travel-booking -o wide
```

Check the deployed images:

```bash
kubectl get deployments -n travel-booking \
  -o custom-columns=NAME:.metadata.name,IMAGE:.spec.template.spec.containers[0].image
```

Check the Canary Service:

```bash
kubectl get services -n travel-booking
```

Verify that the Canary pods are healthy before increasing or directing traffic to them.

### Step 6: Route Traffic Through AWS ALB

AWS Application Load Balancer distributes incoming traffic between Stable and Canary versions using the configured Ingress traffic weights.

**Example traffic distribution:**

| Deployment | Traffic |
|---|---:|
| Stable | 60% |
| Canary | 40% |

This allows users to access both versions while the new Canary version is evaluated.

**Note:** The 60/40 split is an example of the configured strategy. Confirm the current Ingress annotations and ALB listener rules before describing it as the live traffic distribution.

### Step 7: Test the Canary Version

After routing traffic, validate the new version.

Check:

- Application accessibility.
- New UI or functionality.
- Backend API responses.
- Application logs.
- Pod readiness and health.
- Kubernetes events.
- Prometheus and Grafana metrics.
- ALB target health.

Useful commands:

```bash
kubectl get pods -n travel-booking
```

```bash
kubectl logs <canary-pod-name> -n travel-booking
```

```bash
kubectl describe pod <canary-pod-name> -n travel-booking
```

```bash
kubectl get events -n travel-booking --sort-by=.metadata.creationTimestamp
```

If the Canary version has issues, keep the Stable version available and stop or redirect Canary traffic according to the rollback procedure.

## 7. Promote Canary to Stable

After successful Canary testing, select `promote-to-stable` in Jenkins.

The promotion process reuses the exact Docker image that was deployed and tested as Canary.

### Step 1: Select Promote-to-Stable

Open the corresponding Jenkins microservice job and select:

```text
DEPLOY_VERSION = promote-to-stable
```

### Step 2: Reuse the Existing Canary Image

Jenkins retrieves or uses the existing Canary image tag.

Example:

```text
chetansingh673/travel-frontend-service:v2-build-2
```

**Important:**

- No new Docker image is built.
- No new image tag is generated.
- The previously tested Canary image is reused.

### Step 3: Update the Stable Deployment

Jenkins updates the Stable Deployment manifest with the same Docker image.

Example:

```yaml
spec:
  template:
    metadata:
      labels:
        app: frontend
        version: stable
    spec:
      containers:
        - name: frontend
          image: chetansingh673/travel-frontend-service:v2-build-2
```

The image tag is identical to the one used by the Canary Deployment.

### Step 4: Kubernetes Rolling Update

Kubernetes performs a rolling update of the Stable Deployment.

During the update:

1. Kubernetes creates new Stable pods using the promoted image.
2. The new pods must become Ready.
3. Kubernetes gradually terminates the old Stable pods according to the Deployment rolling update strategy.
4. The Stable Deployment now runs the promoted image.

Check the rollout:

```bash
kubectl rollout status deployment/<stable-deployment-name> \
  -n travel-booking
```

Check the Stable Deployment image:

```bash
kubectl get deployment <stable-deployment-name> \
  -n travel-booking \
  -o jsonpath='{.spec.template.spec.containers[0].image}'
```

### Step 5: Verify Promotion

Verify that the Stable Deployment is running the same image that was previously tested in Canary.

The Canary Deployment can remain available until the promotion and traffic transition are verified. Scale down or remove the old Canary version only after confirming the desired traffic routing and operational state.

## 8. Important Scenario: Stable and Canary Have Different Build Versions

Consider the following example:

| Deployment | Docker Image |
|---|---|
| Stable | `v1-build-2` |
| Canary | `v1-build-1` |

If you select `promote-to-stable`, the Stable Deployment is updated to use the existing Canary image.

**Result:**

```text
Before Promotion:

Stable  → v1-build-2
Canary  → v1-build-1

After Promotion:

Stable  → v1-build-1
Canary  → v1-build-1
```

The Stable Deployment does not automatically select the numerically higher build tag.

The Jenkins promotion logic explicitly uses the Canary image tag. Therefore, it is important to promote only the Canary image that has been tested and approved.

## 9. Stable and Canary Kubernetes Services

The project uses separate Kubernetes Services to select Stable and Canary pods.

Example Stable Service selector:

```yaml
selector:
  app: frontend
  version: stable
```

Example Canary Service selector:

```yaml
selector:
  app: frontend
  version: canary
```

The corresponding Deployments use matching labels:

```yaml
labels:
  app: frontend
  version: stable
```

```yaml
labels:
  app: frontend
  version: canary
```

This separation allows Kubernetes Services to send traffic to the correct Deployment version.

The same Stable/Canary selection approach is used for the backend microservices where configured.

## 10. Rollback Strategy

If the Canary version fails during testing, the existing Stable Deployment remains available.

The rollback process should:

1. Stop or redirect traffic away from the Canary version.
2. Keep the Stable version serving application traffic.
3. Investigate the Canary pod logs and application errors.
4. Fix the issue and deploy a corrected Canary image.
5. Test the corrected version before promoting it.

If a problem occurs after promotion, Kubernetes Deployment rollback can be used when the previous ReplicaSet is still available.

Check rollout history:

```bash
kubectl rollout history deployment/<stable-deployment-name> \
  -n travel-booking
```

Rollback to the previous revision:

```bash
kubectl rollout undo deployment/<stable-deployment-name> \
  -n travel-booking
```

Verify the rollback:

```bash
kubectl rollout status deployment/<stable-deployment-name> \
  -n travel-booking
```

**Important:** A Kubernetes rollback changes the Deployment's pod template to a previous revision. Verify the resulting image and ensure the GitOps repository is updated to the intended state. Otherwise, Argo CD may reconcile the cluster back to the image declared in Git.

## 11. Verification Commands

### Check Deployments

```bash
kubectl get deployments -n travel-booking
```

### Check Pods and Labels

```bash
kubectl get pods -n travel-booking --show-labels
```

### Check Stable and Canary Services

```bash
kubectl get services -n travel-booking
```

### Check Deployment Images

```bash
kubectl get deployments -n travel-booking \
  -o custom-columns=NAME:.metadata.name,IMAGE:.spec.template.spec.containers[0].image
```

### Check Ingress

```bash
kubectl get ingress -n travel-booking
```

### Describe Ingress

```bash
kubectl describe ingress <ingress-name> -n travel-booking
```

### Check Argo CD Applications

```bash
kubectl get applications -n argocd
```

### Check Rollout Status

```bash
kubectl rollout status deployment/<deployment-name> \
  -n travel-booking
```

## 12. Expected Benefits

- Deploys new application versions without immediately replacing Stable versions.
- Allows the new version to be tested before promotion.
- Keeps Stable and Canary deployments isolated through Kubernetes labels and Services.
- Automates deployment operations through Jenkins.
- Reuses the tested Docker image during promotion.
- Avoids unnecessary image rebuilding during promotion.
- Supports controlled traffic distribution through AWS ALB.
- Provides a rollback path if an application release causes problems.

## 13. Kubernetes YAML Manifests

All Stable and Canary Deployment and Service YAML manifests for the five microservices are available in the following directory:

[MicroService-TravelBooking – k8s/microservices](https://github.com/ChetanSingh673/MicroService-TravelBooking/tree/main/k8s/microservices)

## 14. Summary

Canary Deployment was implemented for the TravelBooking microservices project using Jenkins, Docker, Kubernetes (AWS EKS), and AWS Application Load Balancer.

The deployment process supports two operations:

- **Canary:** Builds a new Docker image, pushes it to Docker Hub, and deploys it as a separate Canary version while keeping Stable running.
- **Promote-to-Stable:** Reuses the tested Canary Docker image and updates the Stable Deployment through a Kubernetes rolling update.

This approach allows new application versions to be tested before promotion while reducing the risk of deploying an unverified release directly to production.