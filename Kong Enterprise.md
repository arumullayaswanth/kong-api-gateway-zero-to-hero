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

1. **Phase 1 — Foundation:** OIDC/JWT, ACL, CORS, request validation, shared Redis rate limiting, correlation ID, and observability.
2. **Phase 2 — Partner and policy security:** mTLS, Key Auth/HMAC, OPA, IP Restriction, Upstream OAuth, and Backend Transformers.
3. **Phase 3 — Traffic control:** Service Protection, Bot Detection, Canary Release, and carefully scoped caching.
4. **Phase 4 — Hardening:** Failure testing, credential rotation, log-redaction verification, load testing, alerts, and rollback runbooks.

---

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


---

## Kong & Microservices Fintech Scenario Q&A

### **1. A client sends a valid JWT but changes `X-Tenant-Id` to access another tenant. How do you prevent this?**  
- I’d never trust identity headers directly from the client. Kong validates the token and passes verified identity to the backend, and the backend must confirm that the requested resource belongs to that tenant. Critical authorization cannot rely on Kong alone.

### **2. You run three Kong replicas, but each user can exceed the intended rate limit. Why?**  
- sWith `policy: local`, every replica keeps separate counters. I’d use Rate Limiting Advanced with shared Redis and an appropriate limit key, such as Consumer or tenant ID, so all replicas enforce the same limit.

**3. Redis becomes unavailable during payment traffic. What should happen?**  
**A:** I’d check the configured failure behavior and alert on the Redis failure. Normal traffic may fail open to preserve availability, while sensitive operations may require fail-closed behavior. The decision should be based on business risk and load-tested.

**4. A partner sends valid credentials but requests an operation outside its contract. How do you handle it?**  
**A:** Authentication proves the partner’s identity, while ACL or OPA checks whether it can perform that operation. Invalid or missing credentials return **401**; valid credentials without permission return **403**.

**5. A payment API receives invalid JSON and unexpected fields. Do you let the backend handle it?**  
**A:** I’d use request-size limiting, JSON threat protection, and OAS/request validation at Kong to reject malformed traffic early. The backend still performs business validation such as amount limits, account status, and duplicate-payment checks.

**6. A bank requires mTLS and short-lived OAuth tokens for core-banking APIs. How do you design this?**  
**A:** Kong authenticates the partner using mTLS and validates its request credentials. For outbound calls, Upstream OAuth obtains or reuses the required token before calling the bank. Certificates and secrets must be stored securely with a rotation plan.

**7. You deploy payment-service v2 and errors increase. How do you limit the impact?**  
**A:** I’d use canary routing to send a small percentage of traffic to v2 while monitoring error rate, latency, and business failures. If health checks fail, I’d immediately shift traffic back to v1.

**8. The business asks to cache every GET response to improve performance. What do you say?**  
**A:** I’d reject caching for balances, transactions, tokens, PII, and tenant-specific authorization responses because of data-leakage and stale-data risks. I’d cache only approved public or reference data with explicit cache keys, TTLs, and invalidation rules.

**9. Logs contain authorization tokens and customer account details. What would you change?**  
**A:** I’d stop logging sensitive headers and bodies, redact PII, restrict log access, and define retention policies. Correlation IDs should connect Kong and service logs without exposing credentials or financial data.

**10. Users report intermittent payment failures, but Kong mostly returns HTTP 200. How do you investigate?**  
**A:** I’d use correlation IDs to follow logs, metrics, and traces across Kong and the services. I’d check upstream status, latency, retries, Kafka/DLQ, and business transaction status. HTTP 200 at the edge does not guarantee that the downstream workflow completed successfully.

**11. A downstream microservice is unavailable. What do you do?**  
**A:** I’d use a timeout, circuit breaker, and limited retries with backoff for safe operations. If the call still fails, I’d return a controlled error or process it asynchronously instead of blocking the entire system.

**12. A client retries a payment request. How do you prevent duplicate processing?**  
**A:** I’d use an idempotency key with a unique database constraint. If the same key arrives again, I’d return the original result without repeating the payment.

**13. A transaction spans multiple microservices. How do you maintain consistency?**  
**A:** I’d use the Saga pattern, where each service completes a local transaction. If a later step fails, compensating actions undo the earlier steps.

**14. The database update succeeds, but publishing the Kafka event fails. How do you fix it?**  
**A:** I’d use the transactional outbox pattern: save the business data and event in one database transaction. A separate relay publishes the event reliably.

**15. An operation takes several minutes. Should the API wait?**  
**A:** No. I’d accept the request, publish an event, and return **202 Accepted** with a tracking ID. The client can check the status later.

**16. Kafka delivers the same event twice. How do you handle it?**  
**A:** I’d make the consumer idempotent by storing and checking the event ID. Repeated events would be ignored, while poison messages would go to a DLQ after limited retries.

**17. A new API version breaks existing consumers. How do you prevent this?**  
**A:** I’d prefer backward-compatible, additive changes and use consumer contract tests. For breaking changes, I’d introduce a new version and deprecate the old one gradually.

**18. One service needs data owned by another service. Can it query that service’s database?**  
**A:** No, that creates tight coupling. I’d use an API or events, and build a separate read model if a query needs data from multiple services.

**19. APIs are slow only during peak traffic. What would you check?**  
**A:** I’d check p95/p99 latency, saturation, slow queries, connection pools, and downstream calls. Then I’d apply rate limiting, caching, pagination, or scaling based on the actual bottleneck.

---

## Supposed mTLS Traffic Flow — Banking Partner API

1. **Client certificate:** The banking partner calls the API over HTTPS and presents its client certificate. The partner securely holds the matching private key.

2. **TLS reaches ALB:** ALB terminates the external HTTPS connection. We must configure client-certificate forwarding or verification correctly so Kong receives a cryptographically verified certificate identity—not a header anyone can spoof.

3. **Kong verifies identity:** The **Mutual TLS Authentication** plugin validates the certificate against a trusted CA and configured trust/revocation policy, then maps it to a partner **Consumer**.

4. **Application authentication:** Kong can additionally validate JWT, Key Auth, or HMAC. A valid certificate alone does not authorize every operation.

5. **Authorization and protection:** ACL/OPA checks partner permissions and tenant scope, followed by rate limiting and request validation.

6. **Backend call:** Kong forwards securely to the payment service. The backend still verifies tenant ownership, amount, account status, and idempotency.

7. **Response:** Invalid or missing client certificates normally fail the TLS handshake. An authenticated partner without permission receives **403**.

**Yes, you understood the main idea.** One correction: it is usually **not just comparing two certificate files**. The client must also prove it owns the certificate’s **private key**.

### Example

1. **Client setup:** Your banking partner creates a private key and client certificate.  
   - Private key stays secret on the client side.
   - The certificate is signed by a trusted CA, or you register that specific certificate on your side.

2. **Your setup:** You configure Kong/ALB to trust that **CA or registered client certificate**. You never need the client’s private key.

3. **Client makes an HTTPS request:**
   - Your server sends its server certificate, and the client verifies your identity.
   - Your server asks for the client certificate.
   - The client sends its certificate and uses its private key to prove ownership during the TLS handshake.

4. **Your side verifies:**
   - Is the certificate trusted?
   - Is it expired or revoked?
   - Did the client prove possession of the private key?
   - Which partner identity does it represent?

5. **Access:** If verification succeeds, Kong maps the identity to a Consumer and applies ACL/OPA and other checks. Only then can the request reach the backend.

**Simple rule:**  
**Valid certificate + private-key proof + authorization = access.**

---
