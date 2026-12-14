# Kong Gateway Plugins

## 1. Authentication and Authorization

### 1. JWT -- JSON Web Token

**What it does:** JWT validates a signed token presented by a client.
Kong can verify the token and identify the associated Consumer,
depending on the configured JWT credentials and claims.

**example**

A customer logs into your banking application.

1.  The authentication service validates the customer's username and
    password.
2.  It issues a signed JWT.
3.  The customer calls the account-balance API and sends the token.
4.  Kong validates the token's signature and configured claims,
    including expiration where applicable.
5.  If validation succeeds, Kong allows the request to continue to the
    backend.

Example request:

``` http
GET /api/account/balance
Authorization: Bearer <JWT_TOKEN>
```

**Remember:** JWT answers: **"Is this token valid, and which identity
does it represent?"**

------------------------------------------------------------------------

### 2. OpenID Connect (OIDC) / What is OpenID Connect (OIDC), and how is it used with Kong?

OIDC is an authentication layer built on top of **OAuth 2.0**. OAuth 2.0 handles authorization, while OIDC standardizes user login and identity using an **ID token**.

The Kong OIDC plugin integrates with identity providers such as Keycloak, Okta, Azure AD, or Auth0. Depending on configuration, Kong validates tokens, checks the issuer, audience, signature, and expiry, and then allows access to the backend.

### Bank application example

1. A customer opens the banking application.
2. The application redirects the customer to the identity provider.
3. The customer completes login and MFA.
4. The identity provider returns an ID token and access token.
5. Kong validates the required token before allowing API access.

### OIDC vs JWT

- **OIDC:** Authentication protocol and login flow.
- **JWT:** Token format often used by OIDC.
- **ID token:** Describes who the user is.
- **Access token:** Used to access protected APIs.

**Interview answer:**  
“OIDC provides standards-based authentication and SSO through an external identity provider. It avoids storing user passwords in Kong or the application. Kong validates the identity and token claims before forwarding authorized requests.”

In our current repository, **OIDC is not configured**; we currently use Kong’s JWT authentication plugin.

**A:** OIDC is an authentication layer built on top of **OAuth 2.0**. OAuth 2.0 handles authorization, while OIDC standardizes user login and identity using an **ID token**.

The Kong OIDC plugin integrates with identity providers such as Keycloak, Okta, Azure AD, or Auth0. Depending on configuration, Kong validates tokens, checks the issuer, audience, signature, and expiry, and then allows access to the backend.

### Bank application example

1. A customer opens the banking application.
2. The application redirects the customer to the identity provider.
3. The customer completes login and MFA.
4. The identity provider returns an ID token and access token.
5. Kong validates the required token before allowing API access.

### OIDC vs JWT

- **OIDC:** Authentication protocol and login flow.
- **JWT:** Token format often used by OIDC.
- **ID token:** Describes who the user is.
- **Access token:** Used to access protected APIs.
  
“OIDC provides standards-based authentication and SSO through an external identity provider. It avoids storing user passwords in Kong or the application. Kong validates the identity and token claims before forwarding authorized requests.”

In our current repository, **OIDC is not configured**; we currently use Kong’s JWT authentication plugin.

------------------------------------------------------------------------

### 3. OAuth 2.0 Authentication

**What it does:** OAuth 2.0 enables an application to obtain an access
token and access APIs within the permissions granted to it. OAuth 2.0 is
an authorization framework; it is not, by itself, a user-authentication
protocol.

**example**

A third-party payment application needs access to your bank's payment
API.

1.  The application requests authorization from the bank's authorization
    server.
2.  The authorization server verifies the client and requested
    permissions.
3.  It issues an access token.
4.  The application sends the token with its API request.
5.  Kong validates the token using the configured authentication
    integration or policy.

Example request:

``` http
POST /api/payments
Authorization: Bearer <ACCESS_TOKEN>
```

**Remember:** OAuth 2.0 answers: **"Does this application have
permission to access this resource?"**

------------------------------------------------------------------------

### 4. Key Authentication

**What it does:** Key Authentication checks an API key supplied by a
client and associates it with a configured Kong Consumer.

**example**

Your bank provides a payment API to a merchant.

1.  The bank creates a Consumer and API key for the merchant.
2.  The merchant stores the key securely.
3.  Each API request includes the key.
4.  Kong checks whether the key belongs to a valid Consumer.
5.  If the key is valid, the request can continue, subject to other
    policies.

Example request:

``` http
GET /api/payments
apikey: <MERCHANT_API_KEY>
```

**Remember:** Key Authentication answers: **"Does this application have
a valid API key?"**

------------------------------------------------------------------------

### 5. ACL -- Access Control List

**What it does:** ACL controls which Consumer groups can access a
protected Service or Route.


Your bank has two Consumer groups: `employees` and `admins`.

| API | Allowed group | Ravi | Priya |
|---|---|---|---|
| `/reports` | `employees`, `admins` | Allowed | Allowed |
| `/admin/delete-user` | `admins` only | **403 Forbidden** | Allowed |

1.  Both users authenticate successfully.
2.  Kong identifies their Consumers.
3.  The ACL plugin checks the Consumer's group.
4.  Only Consumers in an allowed group can access the protected API.

**Remember:** - Authentication answers: **"Who are you?"** - ACL
answers: **"Are you allowed to access this API?"**

In Kong, we add users/applications as **Consumers**, assign them to groups, and configure the ACL plugin on a Service or Route. For example, the delete-user Route allows only `admins`.

------------------------------------------------------------------------

### 6. HMAC Authentication

**What it does:** HMAC authentication verifies a request signature
generated using a shared secret. It can help establish that the request
was signed by a party possessing the secret and that signed request
components have not changed.

**example**

A payment partner sends a transaction request to your bank.

1.  Your bank and the payment partner share a secret.
2.  The partner calculates a signature from the configured request
    components.
3.  The partner sends the request with the signature and required
    authentication headers.
4.  Kong recalculates and verifies the signature.
5.  If verification succeeds, the request can continue.

Example header (illustrative):

``` http
POST /api/payment
Authorization: <HMAC_AUTHORIZATION_VALUE>
```

**Remember:** HMAC answers: **"Was this request signed using the
expected shared secret, and do the signed components match?"**

------------------------------------------------------------------------

### 7. Mutual TLS Authentication (mTLS)

**What it does:** Mutual TLS verifies both sides of a TLS connection
using certificates.

### Example

1. **Client makes an HTTPS request:**
   - Your server sends its server certificate, and the client verifies your identity.
   - Your server asks for the client certificate.
   - The client sends its certificate and uses its private key to prove ownership during the TLS handshake.

2. **Your side verifies:**
   - Is the certificate trusted?
   - Is it expired or revoked?
   - Did the client prove possession of the private key?
   - Which partner identity does it represent?

3. **Access:** If verification succeeds, Kong maps the identity to a Consumer and applies ACL/OPA and other checks. Only then can the request reach the backend.

**Simple rule:**  
**Valid certificate + private-key proof + authorization = access.**


------------------------------------------------------------------------

## 2. Security Plugins

### 8. IP Restriction

**What it does:** IP Restriction allows or blocks requests based on the
source IP address Kong sees.

**example**

Your bank's admin API should only be accessible from the office network.

-   Office IP range: `203.0.113.0/24`
-   Employee connected through the approved office/VPN egress IP:
    allowed.
-   Request from an unapproved IP: blocked.

Illustrative configuration:

``` yaml
plugins:
  - name: ip-restriction
    route: admin-api
    config:
      allow:
        - 203.0.113.0/24
```

You can also configure denied IP addresses or ranges. Ensure Kong is
correctly configured to identify the real client IP when traffic passes
through a load balancer or reverse proxy.

**Remember:** IP Restriction answers: **"From which IP addresses can
clients access this API?"**

------------------------------------------------------------------------

### 9. CORS -- Cross-Origin Resource Sharing

**What it does:** CORS controls which browser origins are permitted to
make cross-origin requests to an API.

**example**

Your banking frontend runs at `https://bank.example.com`, while your API
runs at `https://api.example.com`.

1.  The frontend sends an API request.
2.  The browser applies the CORS rules and may send a preflight request.
3.  Kong returns the configured CORS headers.
4.  If the origin and requested method/headers are allowed, browser
    JavaScript can access the response.
5.  Otherwise, the browser blocks the frontend from accessing the
    response.

Illustrative configuration:

``` yaml
plugins:
  - name: cors
    config:
      origins:
        - https://bank.example.com
      methods:
        - GET
        - POST
      credentials: true
```

**Remember:** CORS answers: **"Which browser-based origins may access my
API?"**

CORS is not authentication and does not replace API security controls.

------------------------------------------------------------------------

### 10. Bot Detection

**What it does:** Bot Detection identifies requests that match
configured patterns associated with automated clients or unwanted bots.
Exact detection behavior depends on the plugin and its configuration.

**example**

An attacker runs automated scripts against your banking APIs.

1.  Automated clients send repeated requests.
2.  Kong evaluates requests using the configured bot-detection rules.
3.  Requests matching unwanted bot patterns are identified.
4.  Kong applies the configured action, such as blocking or allowing the
    request.

**Remember:** Bot Detection answers: **"Does this request match patterns
associated with an unwanted automated bot?"**

------------------------------------------------------------------------

### 11. Request Size Limiting

**What it does:** Request Size Limiting restricts the maximum size of
incoming request bodies.

**example**

Your payment API accepts JSON requests up to a configured size.

1.  A customer submits a payment request.
2.  Kong checks the request body size.
3.  If the body is within the configured limit, the request continues.
4.  If it exceeds the limit, Kong rejects it.

**Remember:** Request Size Limiting answers: **"How much data can a
client send to my API?"**

------------------------------------------------------------------------

### 12. Rate Limiting Advanced

**What it does:** Rate Limiting Advanced controls how many requests a
client can make during a configured time window. It supports
configurable identifiers and policies.

**example**

Your bank allows a Consumer to make 100 requests per minute to a
particular API.

1.  A customer sends API requests.
2.  Kong tracks the request count using the configured identifier and
    policy.
3.  Requests within the limit are allowed.
4.  Requests beyond the limit are rejected until the applicable window
    allows more requests.

Illustrative configuration (verify fields against your Kong version):

``` yaml
plugins:
  - name: rate-limiting-advanced
    config:
      limit:
        - 100
      window_size:
        - 60
      identifier: consumer
      strategy: redis
```

**Remember:** Rate Limiting answers: **"How many requests can a client
make within a given time?"**

------------------------------------------------------------------------

### 13. Request Validator

**What it does:** Request Validator checks incoming requests against
configured validation rules, such as expected body structure and fields.

**example**

Your payment API expects a request like this:

``` json
{
  "account_id": "ACC123",
  "amount": 5000,
  "currency": "INR"
}
```

1.  The customer sends a payment request.
2.  Kong validates it against the configured schema or rules.
3.  If required fields are missing or values have invalid types, Kong
    rejects the request.
4.  Valid requests continue to the backend.

**Remember:** Request Validator answers: **"Does the incoming request
follow the expected structure and validation rules?"**

------------------------------------------------------------------------

## 3. Traffic Management

### 14. Proxy Caching

**What it does:** Proxy Caching stores eligible API responses
temporarily so repeated requests can be served from cache instead of
calling the backend every time.

**example**

Your banking application provides a list of supported currencies.

1.  A customer requests `/api/currencies`.
2.  Kong forwards the request to the backend.
3.  Kong caches the eligible response according to the configured cache
    policy.
4.  Another customer requests the same resource.
5.  Kong can serve the cached response while it remains valid.

**Remember:** Proxy Caching answers: **"Can I serve this response from
cache instead of calling the backend?"**

Avoid caching sensitive customer balances, personal information, or
payment responses unless the caching design explicitly protects
user-specific data and has been security-reviewed.

------------------------------------------------------------------------

### 15. Upstream Timeout

**What it does:** Upstream timeout settings define how long Kong waits
for the upstream service during connection, sending, and reading
operations.

**example**

Your payment service normally responds within three seconds.

1.  A customer submits a payment.
2.  Kong forwards the request to the payment service.
3.  The backend becomes slow.
4.  Kong waits according to the configured timeout.
5.  If the relevant timeout is exceeded, Kong returns a timeout error.

Illustrative Service configuration:

``` yaml
services:
  - name: payment-service
    url: http://payment-service:8080
    connect_timeout: 5000
    write_timeout: 10000
    read_timeout: 10000
```

**Remember:** Upstream Timeout answers: **"How long should Kong wait for
the backend?"**

------------------------------------------------------------------------

### 16. Canary Release

**What it does:** Canary deployment gradually shifts a portion of
traffic to a new application version so the team can evaluate it before
sending all traffic to it.

**example**

Your payment service currently runs version 1.0, and you want to deploy
version 2.0.

1.  Version 1.0 receives 90% of traffic.
2.  Version 2.0 receives 10% of traffic.
3.  Your team monitors errors, latency, and business metrics.
4.  If the new version performs well, increase its traffic gradually.
5.  If problems occur, shift traffic back to version 1.0.

Example traffic split:

  Version         Traffic
  ------------- ---------
  Version 1.0         90%
  Version 2.0         10%

**Remember:** Canary Release answers: **"How can I introduce a new
application version gradually instead of moving all traffic at once?"**

A canary release is a deployment strategy, not necessarily one
standalone Kong plugin. It can be implemented using suitable upstreams,
load-balancing/traffic-splitting capabilities, routes, or deployment
tooling.

------------------------------------------------------------------------

### 17. Request Termination

**What it does:** Request Termination stops a request at Kong and
returns a configured response without forwarding it to the upstream
service.

**example**

Your bank temporarily disables money transfers for maintenance.

1.  A customer calls `/api/transfers`.
2.  Kong receives the request.
3.  Request Termination returns an HTTP 503 response.
4.  The payment backend does not receive the request.

Illustrative configuration:

``` yaml
plugins:
  - name: request-termination
    config:
      status_code: 503
      message: "Payment service temporarily unavailable"
```

**Remember:** Request Termination answers: **"Can I stop this request at
the API Gateway itself?"**

------------------------------------------------------------------------

## 4. Transformation Plugins

### 18. Request Transformer

**What it does:** Request Transformer modifies an incoming request
before Kong forwards it to the backend. It can add, remove, or replace
configured headers, query parameters, and other supported request
components.

**example**

Your backend requires an internal header called `X-Source-System`.

1.  The client sends a payment request.
2.  Kong receives the request.
3.  Request Transformer adds the required header.
4.  Kong forwards the modified request to the backend.

Illustrative configuration:

``` yaml
plugins:
  - name: request-transformer
    config:
      add:
        headers:
          - "X-Source-System:Kong-Gateway"
```

**Remember:** Request Transformer answers: **"How can I modify the
incoming request before it reaches my backend?"**

------------------------------------------------------------------------

### 19. Response Transformer

**What it does:** Response Transformer modifies the backend response
before Kong returns it to the client.

**example**

Your backend returns internal debugging headers that should not be
exposed to customers.

1.  A customer requests account details.
2.  The backend sends its response to Kong.
3.  Response Transformer removes configured internal headers.
4.  Kong returns the modified response to the customer.

Illustrative configuration:

``` yaml
plugins:
  - name: response-transformer
    config:
      remove:
        headers:
          - "X-Internal-Server"
          - "X-Debug-Info"
```

**Remember:** Response Transformer answers: **"How can I modify the
backend response before sending it to the client?"**

------------------------------------------------------------------------

## 5. Logging Plugins

### 20. HTTP Log

**What it does:** HTTP Log sends configured API request/response log
information to an external HTTP endpoint.

**example**

Your bank sends API Gateway logs to a centralized logging service.

1.  A customer calls a payment API.
2.  Kong processes the request.
3.  HTTP Log prepares the configured log information.
4.  Kong sends the log to the external HTTP endpoint.
5.  Your logging system stores and analyzes it.

**Remember:** HTTP Log answers: **"How can I send API logs to an
external HTTP endpoint?"**

Be careful not to log credentials, access tokens, card data, or other
sensitive information.

------------------------------------------------------------------------

### 21. Kafka Log

**What it does:** Kafka Log publishes configured API Gateway log
information to an Apache Kafka topic.

**example**

Your bank uses Kafka for centralized event processing.

1.  A customer makes a payment API request.
2.  Kong processes the request.
3.  Kafka Log publishes the configured log information to Kafka.
4.  Kafka consumers read the events.
5.  Your monitoring or analytics systems process the information.

Example architecture:

``` text
Client
  |
  v
Kong API Gateway
  |
  v
Kafka Log
  |
  v
Apache Kafka Topic
  |
  +--> Log processing
  |
  +--> Analytics
```

**Remember:** Kafka Log answers: **"How can I publish API logs into
Kafka for further processing?"**

------------------------------------------------------------------------

## 6. Monitoring and Observability

### 22. Prometheus

**What it does:** Kong's Prometheus integration exposes metrics that a
Prometheus server can scrape and monitor.

**example**

Your bank wants to monitor API traffic and errors.

1.  Customers make API requests.
2.  Kong exposes supported metrics.
3.  Prometheus scrapes the metrics endpoint.
4.  Grafana displays dashboards using the collected metrics.
5.  Your team monitors request rates, latency, and errors.

Example architecture:

``` text
Kong Gateway
     |
     v
Prometheus Metrics Endpoint
     |
     v
Prometheus Server
     |
     v
Grafana Dashboard
```

**Remember:** Prometheus answers: **"How can I collect and monitor Kong
performance metrics?"**

------------------------------------------------------------------------

### 23. OpenTelemetry

**What it does:** OpenTelemetry provides a standard way to generate and
export telemetry, including traces, metrics, and logs. Kong's supported
OpenTelemetry integration can export configured telemetry to an
observability pipeline.

**example**

Your payment request travels through multiple microservices.

1.  A customer calls the payment API.
2.  Kong receives the request and propagates or creates trace context as
    configured.
3.  The request travels through the payment service and account service.
4.  Telemetry data is exported through the configured OpenTelemetry
    pipeline.
5.  Your observability platform displays the distributed trace.
6.  Your team can investigate which component contributed to latency or
    failure.

Example architecture:

``` text
Customer
   |
   v
Kong API Gateway
   |
   v
Payment Service
   |
   v
Account Service
   |
   v
Database

Telemetry
   |
   v
OpenTelemetry Collector
   |
   v
Jaeger / Grafana Tempo / Other Backend
```

**Remember:** OpenTelemetry answers: **"Where is my request spending
time, and which service is causing the delay or failure?"**

------------------------------------------------------------------------

### 24. Datadog

**What it does:** Datadog integration allows Kong metrics and monitoring
information to be collected by the Datadog observability platform. The
exact setup may use an Agent, integration, or supported exporter.

**example**

Your DevOps team wants to monitor Kong in a centralized Datadog
dashboard.

1.  Kong processes customer API requests.
2.  Kong exposes metrics or telemetry.
3.  The configured Datadog Agent or integration collects the data.
4.  Datadog displays request rates, latency, and errors.
5.  Your team configures dashboards and alerts for unusual behavior.

Example architecture:

``` text
Kong Gateway
     |
     v
Datadog Agent / Integration
     |
     v
Datadog Platform
     |
     v
Dashboards + Alerts
```

**Remember:** Datadog answers: **"How can I monitor Kong and
troubleshoot API performance using Datadog?"**

------------------------------------------------------------------------

