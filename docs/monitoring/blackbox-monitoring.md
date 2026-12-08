# Blackbox Exporter Monitoring – TravelBooking Project

## 1. Overview

Implemented Blackbox Exporter monitoring for the TravelBooking microservices application using Prometheus and Kubernetes.

The main objective is to monitor the availability and connectivity of application endpoints from outside and inside the Kubernetes cluster.

Blackbox Exporter performs active probes against configured targets and exposes the probe results to Prometheus. This helps identify endpoint availability and connectivity issues.

The implementation monitors:

- Public TravelBooking website using HTTPS.
- Jenkins and SonarQube HTTPS endpoints.
- All six Stable application endpoints.
- All six Canary application endpoints.
- DNS resolution for `cloudmella.store`.
- ICMP reachability of `cloudmella.store`.

## 2. Architecture

```text
                    Prometheus
                         |
                         | Scrapes Probe resources
                         |
                         v
              Blackbox Exporter
                (monitoring)
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      Public HTTPS   Stable Services  Canary Services
      Endpoints      (6 endpoints)    (6 endpoints)
          |              |              |
          |              |              |
          v              v              v
      TravelBooking   Frontend +      Frontend +
      Jenkins         5 Go Services   5 Go Services
      SonarQube
                         |
              +----------+----------+
              |                     |
              v                     v
          DNS Probe             ICMP Probe
       cloudmella.store       cloudmella.store
              |
              v
        Kubernetes DNS

                         |
                         v
                       Grafana
                 Monitoring Dashboard
```

## 3. Folder Structure

The Blackbox configuration files are maintained in the following directory:

```text
TravelBooking-Monitoring/
│
├── blackbox-values.yaml
├── travelbooking-probes.yaml
├── travelbooking-stable-probes.yaml
├── travelbooking-canary-probes.yaml
├── travelbooking-dns-probe.yaml
└── travelbooking-icmp-probe.yaml
```

### File responsibilities

| File | Purpose |
|---|---|
| `blackbox-values.yaml` | Configures Blackbox Exporter modules and deployment settings |
| `travelbooking-probes.yaml` | Monitors public HTTPS endpoints |
| `travelbooking-stable-probes.yaml` | Monitors six Stable application endpoints |
| `travelbooking-canary-probes.yaml` | Monitors six Canary application endpoints |
| `travelbooking-dns-probe.yaml` | Checks DNS resolution |
| `travelbooking-icmp-probe.yaml` | Checks ICMP reachability |

## 4. Blackbox Exporter Configuration

### File: `blackbox-values.yaml`

This file configures the Blackbox Exporter Helm deployment.

Five probe modules are configured:

1. HTTP
2. HTTPS
3. TCP
4. DNS
5. ICMP

### 4.1 HTTP module

```yaml
http_2xx:
  prober: http
  timeout: 5s
  http:
    method: GET
    preferred_ip_protocol: ip4
    valid_status_codes:
      - 200
    follow_redirects: true
```

**Explanation:**

- Uses HTTP as the probing protocol.
- Sends a GET request to the target endpoint.
- Uses IPv4 as the preferred IP protocol.
- Accepts HTTP status code `200` as successful.
- Follows HTTP redirects.
- Uses a timeout of 5 seconds.

### 4.2 HTTPS module

```yaml
https_2xx:
  prober: http
  timeout: 10s
  http:
    method: GET
    preferred_ip_protocol: ip4
    valid_status_codes:
      - 200
    follow_redirects: true
```

**Explanation:**

- Checks HTTPS endpoint availability.
- Sends a GET request.
- Uses IPv4 as the preferred IP protocol.
- Accepts HTTP status code `200` as successful.
- Follows redirects.
- Uses a timeout of 10 seconds.

This module is used for the public TravelBooking website, Jenkins, and SonarQube.

### 4.3 TCP module

```yaml
tcp_connect:
  prober: tcp
  timeout: 5s
```

**Explanation:**

- Configures TCP connectivity probing.
- Uses a timeout of 5 seconds.
- Can be used to check whether a TCP connection can be established with a target.

The TCP module is configured, but the supplied Probe resources do not define a TCP target.

### 4.4 DNS module

```yaml
dns_lookup:
  prober: dns
  timeout: 5s
  dns:
    preferred_ip_protocol: ip4
    transport_protocol: udp
    query_name: cloudmella.store
    query_type: A
    valid_rcodes:
      - NOERROR
```

**Explanation:**

- Uses DNS as the probing protocol.
- Queries the domain `cloudmella.store`.
- Requests an A record.
- Uses UDP for DNS communication.
- Prefers IPv4.
- Considers the DNS response successful when the response code is `NOERROR`.
- Uses a timeout of 5 seconds.

### 4.5 ICMP module

```yaml
icmp_ping:
  prober: icmp
  timeout: 5s
  icmp:
    preferred_ip_protocol: ip4
    ip_protocol_fallback: false
```

**Explanation:**

- Uses ICMP to check reachability.
- Prefers IPv4.
- Disables IP protocol fallback.
- Uses a timeout of 5 seconds.

The `NET_RAW` capability is configured because ICMP probing requires it in this deployment configuration.

### 4.6 Service configuration

```yaml
service:
  type: ClusterIP
```

**Explanation:**

Blackbox Exporter is exposed through a Kubernetes ClusterIP Service. It is accessible internally within the Kubernetes cluster.

The Probe resources use the following service address:

```text
blackbox-exporter-prometheus-blackbox-exporter.monitoring.svc.cluster.local:9115
```

### 4.7 Resource configuration

```yaml
resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 200m
    memory: 128Mi
```

**Explanation:**

- CPU request: `50m`
- Memory request: `64Mi`
- CPU limit: `200m`
- Memory limit: `128Mi`

These settings define the requested and maximum CPU and memory resources for the exporter container.

### 4.8 Security configuration

```yaml
securityContext:
  runAsUser: 1000
  runAsGroup: 1000
  runAsNonRoot: true
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
    add:
      - NET_RAW
```

**Explanation:**

- Runs the process as a non-root user.
- Uses user ID and group ID `1000`.
- Enables a read-only root filesystem.
- Prevents privilege escalation.
- Drops all Linux capabilities by default.
- Adds only `NET_RAW` for ICMP probing.

This applies security restrictions to the Blackbox Exporter container while allowing the capability needed for ICMP checks.

## 5. Public HTTPS Monitoring

### File: `travelbooking-probes.yaml`

This file defines three public HTTPS Probe resources.

All three use:

- Module: `https_2xx`
- Monitoring interval: `30s`
- Scrape timeout: `10s`
- Blackbox Exporter service in the `monitoring` namespace.
- Prometheus discovery label: `release: monitoring`

### 5.1 TravelBooking frontend

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: travelbooking-frontend
  namespace: monitoring
  labels:
    release: monitoring

spec:
  jobName: travelbooking-frontend
  interval: 30s
  scrapeTimeout: 10s
  module: https_2xx

  prober:
    url: blackbox-exporter-prometheus-blackbox-exporter.monitoring.svc.cluster.local:9115

  targets:
    staticConfig:
      labels:
        application: travelbooking
        environment: production
      static:
        - https://cloudmella.store/
```

This Probe checks whether the public TravelBooking website responds successfully over HTTPS.

### 5.2 Jenkins HTTPS monitoring

Target:

```text
https://jenkins.cloudmella.store/
```

Probe name:

```text
jenkins-https-probe
```

Labels:

```yaml
application: jenkins
environment: devops
```

This Probe checks the HTTPS availability of the Jenkins endpoint.

### 5.3 SonarQube HTTPS monitoring

Target:

```text
https://sonarqube.cloudmella.store/
```

Probe name:

```text
sonarqube-https-probe
```

Labels:

```yaml
application: sonarqube
environment: devops
```

This Probe checks the HTTPS availability of the SonarQube endpoint.

## 6. Stable Application Monitoring

### File: `travelbooking-stable-probes.yaml`

This file defines six Probe resources to monitor the Stable version of the TravelBooking application.

All six endpoints use:

```yaml
interval: 30s
scrapeTimeout: 10s
module: http_2xx
```

The Blackbox Exporter sends HTTP requests to the Kubernetes Stable Services using their internal DNS names.

### 6.1 Stable frontend

```text
http://frontend-stable-service.travel-booking.svc.cluster.local/
```

### 6.2 Stable User service

```text
http://user-service-stable-service.travel-booking.svc.cluster.local:3001/health
```

### 6.3 Stable Search service

```text
http://search-service-stable-service.travel-booking.svc.cluster.local:3002/health
```

### 6.4 Stable Booking service

```text
http://booking-service-stable-service.travel-booking.svc.cluster.local:3003/health
```

### 6.5 Stable Payment service

```text
http://payment-service-stable-service.travel-booking.svc.cluster.local:3004/health
```

### 6.6 Stable Notification service

```text
http://notification-service-stable-service.travel-booking.svc.cluster.local:3005/health
```

**Purpose:**

These probes check the availability of the Stable frontend and all five backend microservices.

The backend probes use the `/health` endpoint to check application health.

## 7. Canary Application Monitoring

### File: `travelbooking-canary-probes.yaml`

This file defines six Probe resources to monitor the Canary version of the TravelBooking application.

All six endpoints use:

```yaml
interval: 30s
scrapeTimeout: 10s
module: http_2xx
```

### 7.1 Canary frontend

```text
http://frontend-canary-service.travel-booking.svc.cluster.local/
```

### 7.2 Canary User service

```text
http://user-service-canary-service.travel-booking.svc.cluster.local:3001/health
```

### 7.3 Canary Search service

```text
http://search-service-canary-service.travel-booking.svc.cluster.local:3002/health
```

### 7.4 Canary Booking service

```text
http://booking-service-canary-service.travel-booking.svc.cluster.local:3003/health
```

### 7.5 Canary Payment service

```text
http://payment-service-canary-service.travel-booking.svc.cluster.local:3004/health
```

### 7.6 Canary Notification service

```text
http://notification-service-canary-service.travel-booking.svc.cluster.local:3005/health
```

**Purpose:**

These probes independently monitor the Canary frontend and five Canary backend microservices.

This helps check the availability of the Canary endpoints while the Stable version continues to be monitored separately.

The Probe resources also include the label:

```yaml
deployment: canary
```

The Stable Probe resources use:

```yaml
deployment: stable
```

These labels distinguish the two deployment versions.

## 8. DNS Monitoring

### File: `travelbooking-dns-probe.yaml`

This Probe checks DNS resolution for `cloudmella.store` using the Kubernetes DNS Service as the DNS server.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: travelbooking-dns
  namespace: monitoring
  labels:
    release: monitoring

spec:
  interval: 30s
  scrapeTimeout: 10s
  module: dns_lookup

  prober:
    url: blackbox-exporter-prometheus-blackbox-exporter.monitoring.svc.cluster.local:9115

  targets:
    staticConfig:
      static:
        - kube-dns.kube-system.svc.cluster.local:53
```

**Explanation:**

- Uses the `dns_lookup` module.
- Sends the probe to the Kubernetes DNS Service on port `53`.
- The configured DNS query is for `cloudmella.store`.
- Checks for a successful DNS response with the `NOERROR` response code.
- Runs every 30 seconds.

This helps monitor DNS resolution through the configured Kubernetes DNS service.

## 9. ICMP Monitoring

### File: `travelbooking-icmp-probe.yaml`

This Probe checks basic ICMP reachability of the public domain.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: travelbooking-icmp
  namespace: monitoring
  labels:
    release: monitoring

spec:
  interval: 30s
  scrapeTimeout: 10s
  module: icmp_ping

  prober:
    url: blackbox-exporter-prometheus-blackbox-exporter.monitoring.svc.cluster.local:9115

  targets:
    staticConfig:
      static:
        - cloudmella.store
```

**Explanation:**

- Uses the `icmp_ping` module.
- Checks ICMP reachability of `cloudmella.store`.
- Runs every 30 seconds.
- Uses the Blackbox Exporter service to perform the probe.

ICMP reachability is a separate check from HTTPS availability. A domain can respond successfully over HTTPS while ICMP traffic is blocked by network or firewall rules.

## 10. Prerequisites

Before applying the configuration, verify that the required Kubernetes Services and Probe CRD are available.

### Check application Services

```bash
kubectl get svc -n travel-booking
```

Verify that the Stable and Canary Service names in the Probe files match the actual Kubernetes Service names.

### Check Kubernetes DNS Service

```bash
kubectl get svc -n kube-system
```

Verify the DNS Service name and port used by the DNS Probe.

### Check monitoring Services

```bash
kubectl get svc -n monitoring
```

Verify that the Blackbox Exporter Service exists and is listening on port `9115`.

### Check Probe CRD

```bash
kubectl get crd probes.monitoring.coreos.com
```

The Probe custom resource definition must exist before applying the Probe YAML files.

### Verify Prometheus Operator selection

The Probe resources contain this label:

```yaml
labels:
  release: monitoring
```

Verify that the Prometheus Operator configuration selects Probe resources with this label and that its namespace selector includes the `monitoring` namespace.

If Prometheus does not select these Probe resources, they will not be scraped.

## 11. Installation and Deployment

### Step 1: Install Blackbox Exporter using Helm

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update
```

Install or upgrade Blackbox Exporter:

```bash
helm upgrade --install blackbox-exporter \
  prometheus-community/prometheus-blackbox-exporter \
  -n monitoring \
  -f blackbox-values.yaml
```

Run this command from the directory containing `blackbox-values.yaml`, or provide its correct path.

### Step 2: Verify Blackbox Exporter

```bash
kubectl get pods -n monitoring
```

Check the Service:

```bash
kubectl get svc -n monitoring
```

Confirm that the Blackbox Exporter Service is available on port `9115`.

### Step 3: Apply public HTTPS probes

```bash
kubectl apply -f travelbooking-probes.yaml
```

### Step 4: Apply Stable probes

```bash
kubectl apply -f travelbooking-stable-probes.yaml
```

### Step 5: Apply Canary probes

```bash
kubectl apply -f travelbooking-canary-probes.yaml
```

### Step 6: Apply DNS probe

```bash
kubectl apply -f travelbooking-dns-probe.yaml
```

### Step 7: Apply ICMP probe

```bash
kubectl apply -f travelbooking-icmp-probe.yaml
```

## 12. Verification

### Check all Probe resources

```bash
kubectl get probes -n monitoring
```

The configuration defines:

- 3 public HTTPS probes.
- 6 Stable application probes.
- 6 Canary application probes.
- 1 DNS probe.
- 1 ICMP probe.

That is 17 Probe resources in total.

### Check detailed Probe configuration

```bash
kubectl describe probes -n monitoring
```

### Check Blackbox Exporter pods

```bash
kubectl get pods -n monitoring
```

### Check Blackbox Exporter Service

```bash
kubectl get svc -n monitoring
```

### Check Prometheus configuration resources

```bash
kubectl get prometheusrules -n monitoring
```

This command lists PrometheusRule resources. It does not by itself confirm that the Blackbox Probe targets are being scraped successfully.

## 13. Monitoring Results

Prometheus can use the Blackbox Exporter probe metrics to evaluate endpoint availability and probe performance.

Important metrics include:

| Metric | Purpose |
|---|---|
| `probe_success` | Indicates whether the probe succeeded |
| `probe_duration_seconds` | Shows how long the probe took |
| `probe_http_status_code` | Reports the HTTP response status code for HTTP probes |
| `probe_dns_lookup_time_seconds` | Reports DNS lookup duration |

The `probe_success` metric is particularly useful for checking endpoint availability.

- `1` indicates a successful probe.
- `0` indicates a failed probe.

These metrics can be queried in Prometheus and used in Grafana dashboards.

## 14. Important Configuration Notes

### HTTP and HTTPS status codes

Both configured HTTP modules accept only status code `200`.

If Jenkins or another endpoint responds with `403 Forbidden`, the probe will be considered unsuccessful under this configuration.

A `403` response does not necessarily mean the application is down. It may indicate that authentication or authorization is required.

### ICMP permissions

The ICMP module requires the configured `NET_RAW` capability.

ICMP probes can also fail because of network or firewall restrictions, even when the website is accessible over HTTPS.

### Stable and Canary Service names

The Service DNS names in the Stable and Canary Probe files must match the actual Kubernetes Service names.

If the Service name is incorrect, the corresponding probe may fail because the target cannot be resolved or reached.

### Prometheus Probe discovery

The Prometheus Operator must select the Probe resources using their labels and namespace.

The `release: monitoring` label is present in the supplied Probe definitions. Verify that the Prometheus configuration selects it.

### TCP module

The `tcp_connect` module is configured in `blackbox-values.yaml`, but no TCP target is defined in the supplied Probe YAML files. Therefore, TCP endpoint monitoring is not included in the current Probe resources.

## 15. Benefits

- Monitors public application and DevOps tool HTTPS endpoints.
- Checks all six Stable application endpoints.
- Checks all six Canary application endpoints.
- Provides separate visibility into Stable and Canary availability.
- Checks DNS resolution through Kubernetes DNS.
- Checks ICMP reachability of the public domain.
- Uses configurable HTTP, HTTPS, TCP, DNS, and ICMP probe modules.
- Integrates with Prometheus for collecting probe metrics.
- Allows probe results to be used in Grafana dashboards.

## 16. Summary

Implemented Blackbox Exporter monitoring for the TravelBooking microservices application using Prometheus and Kubernetes.

Configured five probe modules: HTTP, HTTPS, TCP, DNS, and ICMP. Created Probe resources to monitor the public TravelBooking website, Jenkins, SonarQube, all six Stable endpoints, all six Canary endpoints, DNS resolution, and ICMP reachability.

This provides active endpoint availability and connectivity checks for the application and its supporting DevOps services.