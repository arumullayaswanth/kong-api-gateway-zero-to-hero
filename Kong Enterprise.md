**FinTech application using Kong Enterprise**

## **1. Essential Kong plugins for a FinTech application**

| Category           | Kong plugin                   | Why it is important in FinTech                                  |
| ------------------ | ----------------------------- | --------------------------------------------------------------- |
| Authentication     | **JWT**                       | Validate JWT tokens for API access                              |
| Authentication     | **OpenID Connect**            | Integrate with identity providers and enterprise authentication |
| Authentication     | **OAuth 2.0 Authentication**  | Secure customer and application access                          |
| Authentication     | **Key Authentication**        | Authenticate partner and internal applications                  |
| Authentication     | **ACL**                       | Restrict API access based on consumer groups                    |
| Authentication     | **HMAC Auth**                 | Verify signed requests from trusted payment partners            |
| Authentication     | **Mutual TLS Authentication** | Authenticate trusted services using client certificates         |
| Security           | **IP Restriction**            | Allow or deny traffic based on IP addresses                     |
| Security           | **CORS**                      | Control browser-based cross-origin API access                   |
| Security           | **Bot Detection**             | Protect APIs against automated abuse                            |
| Security           | **Request Size Limiting**     | Prevent oversized request attacks                               |
| Security           | **Rate Limiting Advanced**    | Control API requests across consumers and applications          |
| Security           | **Request Validator**         | Validate incoming API request structure                         |
| Traffic Management | **Proxy Caching**             | Cache suitable non-sensitive API responses                      |
| Traffic Management | **Upstream Timeout**          | Control backend connection and response timeouts                |
| Traffic Management | **Canary Release**            | Gradually release new payment API versions                      |
| Traffic Management | **Request Termination**       | Block requests during maintenance or emergency situations       |
| Transformation     | **Request Transformer**       | Modify headers, query parameters, and request bodies            |
| Transformation     | **Response Transformer**      | Modify backend responses before returning them                  |
| Logging            | **HTTP Log**                  | Send API logs to an external logging platform                   |
| Logging            | **Kafka Log**                 | Stream API events to Kafka                                      |
| Monitoring         | **Prometheus**                | Collect API gateway metrics                                     |
| Monitoring         | **OpenTelemetry**             | Export distributed traces and telemetry                         |
| Monitoring         | **Datadog**                   | Monitor gateway performance and API health                      |

## **2. FinTech-specific security and protection**

| Requirement                    | Recommended plugin / capability                          | Real-world purpose                                 |
| ------------------------------ | -------------------------------------------------------- | -------------------------------------------------- |
| Payment API authentication     | JWT / OAuth 2.0                                          | Authenticate payment requests                      |
| Banking partner authentication | Mutual TLS / HMAC Auth                                   | Verify trusted financial institutions              |
| Customer access control        | ACL                                                      | Separate customer, merchant, and admin permissions |
| Payment API throttling         | Rate Limiting Advanced                                   | Prevent payment API abuse                          |
| Fraud-related traffic controls | Bot Detection / IP Restriction                           | Reduce automated abuse and suspicious traffic      |
| Input validation               | Request Validator                                        | Validate payment request formats                   |
| Sensitive data protection      | AI PII Sanitizer or external data-protection integration | Help detect or mask sensitive information          |
| API audit trail                | HTTP Log / Kafka Log                                     | Send API activity to audit and security systems    |
| Distributed tracing            | OpenTelemetry                                            | Trace payment requests across microservices        |

## **3. My recommended implementation priority**

| Priority                  | Plugins / capabilities                                                                                            |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| P0 – Must implement       | JWT, OAuth 2.0 or OIDC, ACL, Rate Limiting Advanced, Request Validator, IP Restriction, Mutual TLS where required |
| P1 – Production readiness | Prometheus, OpenTelemetry, HTTP Log, Upstream Timeout, Request Size Limiting                                      |
| P2 – Advanced protection  | HMAC Auth, Bot Detection, CORS, Kafka Log, Canary Release                                                         |
| P3 – Optional             | Proxy Caching, Request Transformer, Response Transformer, AI PII Sanitizer                                        |


| Production layer | Plugins to use | How I’d use them in this fintech app |
|---|---|---|
| **User authentication** | **OIDC/JWT**, OAuth2 Introspection | Validate customer/admin access tokens. Use introspection only where immediate token revocation is required. |
| **Partner authentication** | **mTLS + Key Auth/HMAC** | Validate banking-partner certificates and signed requests. |
| **Authorization** | **ACL + OPA** | ACL for broad Consumer/group access; OPA for tenant, role, and operation-level policies. Services must still verify tenant ownership. |
| **Request protection** | **OAS Validation/Request Validator, JSON Threat Protection, Request Size Limiting** | Reject invalid payment requests, malicious JSON, and oversized bodies before they reach services. |
| **Edge security** | **CORS, IP Restriction, Bot Detection** | Restrict production browser origins, protect admin/partner endpoints, and block abusive clients. |
| **Traffic protection** | **Rate Limiting Advanced + Service Protection** | Per-consumer/tenant limits using shared Redis, plus an absolute backend traffic ceiling. |
| **Backend integration** | **Request/Response Transformer, Upstream OAuth, TLS Metadata Headers** | Strip spoofed identity headers, pass verified identity, and authenticate Kong to protected upstreams. |
| **Deployment** | **Canary Release** | Send 5% traffic to a new version, monitor it, then increase traffic or roll back. |
| **Caching** | **Proxy Caching Advanced** | Cache only reference data such as currencies. Never cache balances, transactions, PII, or authorization responses. |
| **Observability** | **Prometheus, OpenTelemetry, HTTP/Kafka Log** | Metrics, distributed traces, and centralized logs with credentials and PII redacted. |

### Production request flow

**Client → CloudFront/WAF → Kong → Authentication → Authorization → Payload/Schema Validation → Rate Limiting → Microservice → Logs/Metrics/Traces**

## Kong Fintech Scenario Q&A

**1. A client sends a valid JWT but changes `X-Tenant-Id` to access another tenant. How do you prevent this?**  
**A:** I’d never trust identity headers directly from the client. Kong should validate the token and pass verified claims to the backend, which must also confirm that the requested resource belongs to that tenant. Critical authorization cannot rely on Kong alone.

**2. You run three Kong replicas, but each user can exceed the intended rate limit. Why?**  
**A:** With `policy: local`, every replica keeps separate counters. I’d use Rate Limiting Advanced with shared Redis and an appropriate limit key, such as Consumer or tenant ID, so all replicas enforce the same limit.

**3. Redis becomes unavailable during payment traffic. What should happen?**  
**A:** I’d first check the gateway’s configured failure behavior and alert on the Redis failure. For normal traffic, a controlled fail-open policy may preserve availability, but sensitive operations may require fail-closed behavior. The decision must be based on business risk and load-tested—not left as an accidental default.

**4. A partner sends valid credentials but requests an operation outside its contract. How do you handle it?**  
**A:** Authentication proves the partner’s identity; ACL or OPA then checks whether that identity can perform the operation. I’d reject unauthorized requests with **403**, while invalid or missing credentials return **401**.

**5. A payment API receives invalid JSON and unexpected fields. Do you let the backend handle it?**  
**A:** I’d use request-size limiting, JSON threat protection, and OAS/request validation at Kong to reject malformed traffic early. The backend still performs business validation, such as amount limits, account status, and duplicate-payment checks.

**6. A bank requires mTLS and short-lived OAuth tokens for core-banking APIs. How do you design this?**  
**A:** Kong can authenticate the partner using mTLS and validate its request credentials. For the outbound connection, Upstream OAuth can obtain or reuse the required OAuth token before calling the bank. Certificates and secrets must come from managed secret storage with a rotation plan.

**7. You deploy payment-service v2 and errors increase. How do you limit the impact?**  
**A:** I’d use canary routing to send a small percentage of traffic to v2 while monitoring error rate, latency, and business failures. If the health criteria fail, I’d shift traffic back to v1 immediately rather than waiting for a full deployment rollback.

**8. The business asks to cache every GET response to improve performance. What do you say?**  
**A:** I’d reject caching for balances, transactions, tokens, PII, and tenant-specific authorization responses because of leakage and stale-data risks. I’d cache only approved public or reference data with explicit cache keys, TTLs, and invalidation rules.

**9. Logs contain authorization tokens and customer account details. What would you change?**  
**A:** I’d stop logging sensitive headers and bodies, redact PII, restrict log access, and define retention. Correlation IDs should connect Kong and service logs without exposing credentials or financial data.

**10. Users report random payment failures, but Kong returns mostly 200 responses. How do you investigate?**  
**A:** I’d trace requests using the correlation ID and inspect upstream status, latency, retries, and business-level failures—not just the response returned to the client. A request can be HTTP 200 at the edge while the downstream workflow is delayed or has failed.

1. **Q: A downstream microservice is unavailable. What do you do?**  
   **A:** I’d use a timeout, circuit breaker, and limited retries with backoff for safe operations. If the call still fails, I’d return a controlled error or process it asynchronously instead of blocking the whole system.

2. **Q: A client retries a payment request. How do you prevent duplicate processing?**  
   **A:** I’d use an idempotency key with a unique database constraint. If the same key arrives again, I’d return the original result without repeating the payment.

3. **Q: A transaction spans multiple microservices. How do you maintain consistency?**  
   **A:** I’d use the Saga pattern, where each service completes a local transaction. If a later step fails, compensating actions undo the earlier steps.

4. **Q: The database update succeeds, but publishing the Kafka event fails. How do you fix it?**  
   **A:** I’d use the transactional outbox pattern: save the business data and event in one database transaction. A separate relay publishes the event reliably.

5. **Q: An operation takes several minutes. Should the API wait?**  
   **A:** No. I’d accept the request, publish an event, and return **202 Accepted** with a tracking ID. The client can check the status later.

6. **Q: Kafka delivers the same event twice. How do you handle it?**  
   **A:** I’d make the consumer idempotent by storing and checking the event ID. Repeated events would be ignored, while poison messages would go to a DLQ after limited retries.

7. **Q: A new API version breaks existing consumers. How do you prevent this?**  
   **A:** I’d prefer backward-compatible, additive changes and use consumer contract tests. For breaking changes, I’d introduce a new version and deprecate the old one gradually.

8. **Q: One service needs data owned by another service. Can it query that service’s database?**  
   **A:** No, that creates tight coupling. I’d use an API or events, and build a separate read model if a query needs data from multiple services.

9. **Q: APIs are slow only during peak traffic. What would you check?**  
   **A:** I’d check p95/p99 latency, saturation, slow queries, connection pools, and downstream calls. Then I’d apply rate limiting, caching, pagination, or scaling based on the actual bottleneck.

10. **Q: A request fails across Kong and several services. How do you debug it?**  
    **A:** I’d use the correlation ID to follow logs, metrics, and distributed traces. Then I’d determine whether the failure came from Kong, authentication, a service, Kafka, or a downstream dependency.

