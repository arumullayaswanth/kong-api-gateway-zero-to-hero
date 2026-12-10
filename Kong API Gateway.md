# Kong API Gateway – Interview Questions & Answers

### 1. What is Kong API Gateway?

Kong is a reverse proxy built on NGINX/OpenResty that handles routing, authentication, rate limiting, request transformations, logging, and tracing before requests reach backend services.

### 2. What is the difference between a Service and a Route?

A **Service** represents the upstream API. A **Route** defines how incoming requests match it using host, path, method, headers, or protocol. One Service can have multiple Routes.

### 3. What are Upstreams and Targets?

An **Upstream** is a load-balancing pool with health-check settings. **Targets** are the actual backend instances, specified as `host:port`. Weights can distribute traffic between versions.

### 4. What is a Consumer?

A Consumer represents an application, user, or tenant. Credentials, ACLs, and consumer-specific plugins, such as different rate limits, can be attached to it.

### 5. How does a request flow through Kong?

Client → Route matching → Applicable plugins such as authentication and rate limiting → Upstream load balancing and health checks → Backend Target → Response logging and tracing.

### 6. What is the difference between DB-less and DB-backed Kong?

**DB-less:** Loads declarative YAML configuration and has no runtime database dependency.

**DB-backed:** Stores configuration in PostgreSQL and manages it through the Admin API.

**Hybrid mode:** Separates Control Plane and Data Plane nodes.

### 7. How do you secure APIs using Kong?

We terminate TLS, enforce Key Authentication/JWT/OIDC, configure ACLs or scopes, apply rate limits, restrict Admin API access, and use mTLS where required. Authentication should also be validated appropriately by upstream services when needed.

### 8. What is the difference between HTTP 401 and 403?

**401 Unauthorized:** Authentication is missing or invalid.

**403 Forbidden:** The caller is authenticated but not permitted, or another security policy rejected the request.

### 9. How does Kong rate limiting work?

Kong counts requests against a configured limit and returns **429 Too Many Requests** when the limit is exceeded. With multiple Kong nodes, we use a shared Redis policy for consistent counters. Local counters are maintained separately on each node.

### 10. How would you troubleshoot 502, 503, and 504 errors?

- **502:** Bad upstream connection or response.
- **503:** No available or healthy upstream, or a plugin rejected the request.
- **504:** Upstream connection, read, or write timeout.

I check Kong error logs, DNS resolution, Kubernetes endpoints, health checks, backend health, and timeout settings.

### 11. How do you make Kong highly available?

We run multiple stateless Kong replicas across Availability Zones behind a load balancer, configure health probes and Pod Disruption Budgets, externalize configuration, and use shared rate-limit storage where required.

### 12. How can Kong support canary deployments?

We configure Upstream Targets for old and new application versions and assign weights, such as 95% to the old version and 5% to the new version. We monitor errors and latency, gradually shift traffic, and roll back by restoring the previous weights.

### 13. What is the Kong Ingress Controller?

Kong Ingress Controller watches Kubernetes resources and automatically programs Kong Gateway. Standard Kubernetes Ingress handles routing, while Kong CRDs configure plugins, Consumers, and other gateway features.

### 14. How do you deploy Kong configuration safely?

We maintain configuration in Git, validate it in CI, test it in staging, deploy through GitOps or a controlled pipeline, monitor gateway and upstream metrics, and maintain a known-good configuration for rollback.

### 15. Why use Redis for rate limiting?

Without shared storage, each Kong replica maintains separate counters. A Consumer could exceed the intended limit by spreading requests across replicas. Redis provides shared counters for consistent rate limiting.

## Additional Topics to Prepare

For real-world DevOps interviews, I also prepare:

- DB-less declarative configuration
- Per-tenant rate limiting
- TLS termination
- Protected Kong Manager access
- OpenTelemetry distributed tracing
- Kong deployment using Helm on AWS EKS
- Kubernetes health checks and autoscaling
- Kong Gateway CI/CD and GitOps

This version is ready for interview preparation and quick revision.
