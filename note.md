## 1. JWT – JSON Web Token
JWT verifies the identity of a user or application using a signed token.

Banking application example

A customer logs into your banking application with their username and password.
1. The authentication service validates the credentials.
2. It generates a JWT token.
3. The customer sends an API request with that token.
4. Kong validates the token's signature, expiration and configured claims.
5. If valid, Kong allows the request to continue to the backend.
Example:
GET /api/account/balance
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...


Remember:

JWT answers: "Is this token valid, and which identity does it represent?"

## 2. OpenID Connect (OIDC)
OIDC authenticates users through an identity provider (IdP).

Banking application example

Your company uses Keycloak or Okta for employee login.
1. Employee opens the banking admin portal.
2. The portal redirects the employee to Keycloak.
3. Employee logs in using corporate credentials.
4. Keycloak authenticates the employee and issues tokens.
5. Kong validates the OIDC authentication and allows access based on the configured identity and authorization rules.
Remember:

OIDC answers: "Has this user successfully authenticated through our identity provider?"

## 3. OAuth 2.0 Authentication
OAuth 2.0 allows applications to access APIs using access tokens without sharing user passwords.

Banking application example

A third-party payment application needs access to your bank's payment API.
1. The third-party application requests authorization.
2. Your authorization server verifies its client credentials and permissions.
3. It issues an access token.
4. The application sends that token to Kong.
5. Kong validates the token or uses the configured OAuth integration to authorize access.
Example:
POST /api/payments
Authorization: Bearer ACCESS_TOKEN


Remember:

OAuth 2.0 answers: "Does this application have permission to access this resource?"

4. Key Authentication
Key Authentication verifies requests using an API key.

Banking application example

Your bank provides a payment API to a merchant.
1. The bank creates an API key for the merchant.
2. The merchant stores the API key securely.
3. Every API request includes the key.
4. Kong checks whether the key belongs to a valid Consumer.
5. If valid, Kong allows the request.
Example:
GET /api/payments
apikey: merchant-12345


Remember:

Key Authentication answers: "Does this application have a valid API key?"

5. ACL – Access Control List
ACL controls which Consumers or Consumer groups can access specific APIs.

Banking application example

Your bank has two groups:
- employees
- admins
API	Allowed group	Employee	Admin
/reports	employees, admins	Allowed	Allowed
/admin/delete-user	admins	403 Forbidden	Allowed

1. Both users authenticate successfully.
2. Kong identifies their Consumers.
3. ACL checks their assigned groups.
4. Only authorized groups can access the protected API.
Remember:

ACL answers: "Is this Consumer allowed to access this API?"

6. HMAC Authentication
HMAC Authentication verifies requests using a cryptographic signature generated with a shared secret.

Banking application example

A payment partner sends a transaction request to your bank.
1. Your bank and payment partner share a secret key.
2. The partner creates a signature using the request details.
3. The signature is sent with the API request.
4. Kong recalculates and verifies the signature.
5. If the signature is valid, the request is accepted.
Example:
POST /api/payment
X-Authorization-Signature: generated-signature


Remember:

HMAC answers: "Has this request been signed using the expected secret, and has its signed content remained intact?"

7. Mutual TLS Authentication (mTLS)
mTLS verifies both the server and client using TLS certificates.

Banking application example

Your bank communicates with another bank to process payments.
1. Your bank presents its server certificate.
2. The partner verifies your bank's certificate.
3. Your bank requests the partner's client certificate.
4. The partner presents its certificate and proves possession of its private key.
5. Kong verifies the certificate against its configured trust requirements.
6. If valid, Kong identifies the partner and allows the request to continue.
Remember:
- Normal TLS: Client verifies the server.
- Mutual TLS: Client and server verify each other.
Simple rule:

Valid certificate + private-key proof + authorization = access.

2. Security Plugins
8. IP Restriction
IP Restriction allows or blocks API requests based on the client's IP address.

Banking application example

Your bank's admin API should only be accessible from the office network.
- Office IP: 203.0.113.0/24
- Employee connected through office/VPN → Allowed.
- Request from an external IP → Blocked.
Example configuration:
plugins:
  - name: ip-restriction
    route: admin-api
    config:
      allow:
        - 203.0.113.0/24


Remember:

IP Restriction answers: "From which IP addresses can users access this API?"

9. CORS – Cross-Origin Resource Sharing
CORS controls which websites are allowed to make browser-based requests to your APIs.

Banking application example

Your banking frontend runs at:

https://bank.example.com

Your backend API runs at:

https://api.example.com
1. The frontend sends an API request.
2. The browser checks the CORS policy.
3. Kong adds the configured CORS response headers.
4. If the frontend origin is allowed, the browser permits access to the response.
5. If not, the browser blocks frontend JavaScript from accessing it.
Example:
plugins:
  - name: cors
    config:
      origins:
        - https://bank.example.com
      methods:
        - GET
        - POST
      credentials: true


Remember:

CORS answers: "Which browser-based origins are allowed to access my API?"

Note: CORS is not authentication or a replacement for API security.

10. Bot Detection
Bot Detection identifies requests that appear to come from automated bots rather than normal users.

Banking application example

An attacker creates a bot that continuously tries to access your banking APIs.
1. The bot sends automated requests.
2. Kong checks requests against the configured bot-detection rules.
3. Suspicious requests are identified.
4. Kong blocks requests matching configured detection rules.
Remember:

Bot Detection answers: "Does this request appear to come from an unwanted automated bot?"

11. Request Size Limiting
Request Size Limiting restricts the maximum size of incoming API requests.

Banking application example

Your bank's payment API accepts JSON requests with a maximum configured size of 1 MB.
1. A customer submits a payment request.
2. Kong checks the request body size.
3. If it is within the configured limit, the request continues.
4. If it exceeds the limit, Kong rejects it.
Remember:

Request Size Limiting answers: "How much data can a client send to my API?"

12. Rate Limiting Advanced
Rate Limiting Advanced controls how many API requests a client can make within a specified period.

Banking application example

Your bank allows each customer to make 100 API requests per minute.
1. Customer sends API requests.
2. Kong tracks the request count using the configured identifier and policy.
3. The first 100 requests are allowed.
4. The 101st request is rejected until the limit resets.
Example:
plugins:
  - name: rate-limiting-advanced
    config:
      limit:
        - 100
      window_size:
        - 60
      identifier: consumer
      strategy: redis


Remember:

Rate Limiting answers: "How many requests can a client make within a given time?"

13. Request Validator
Request Validator checks whether incoming API requests follow the expected structure and validation rules.

Banking application example

Your payment API expects:
{
  "account_id": "ACC123",
  "amount": 5000,
  "currency": "INR"
}


1. Customer sends a payment request.
2. Kong validates the request against the configured schema.
3. If required fields are missing or the data types are incorrect, Kong rejects it.
4. Valid requests continue to the backend.
Remember:

Request Validator answers: "Is the incoming request structured correctly?"

3. Traffic Management Plugins
14. Proxy Caching
Proxy Caching stores API responses temporarily so repeated requests can be served without calling the backend every time.

Banking application example

Your banking application provides a list of supported currencies.
1. Customer requests /api/currencies.
2. Kong forwards the request to the backend.
3. Kong caches the response.
4. Another customer requests the same resource.
5. Kong serves the cached response if it is still valid.
Remember:

Proxy Caching answers: "Can I serve this response from cache instead of calling the backend?"

Important: Avoid caching sensitive customer balances or payment information unless the caching policy is explicitly designed to protect user-specific data.

15. Upstream Timeout
Upstream Timeout defines how long Kong waits for the backend service to respond.

Banking application example

Your payment service normally responds within 3 seconds.
1. Customer submits a payment.
2. Kong forwards the request to the payment service.
3. The backend becomes slow.
4. Kong waits for the configured timeout.
5. If the backend does not respond within that period, Kong returns a timeout error.
Example:
upstream:
  name: payment-service
  targets:
    - target: payment-service:8080

  slots: 100


Configure connection, write and read timeouts on the Kong Service.

Remember:

Upstream Timeout answers: "How long should Kong wait for the backend?"

16. Canary Release
Canary Release gradually sends a percentage of traffic to a new application version.

Banking application example

Your payment service currently runs version 1.0. You want to deploy version 2.0.
1. Version 1.0 receives 90% of traffic.
2. Version 2.0 receives 10% of traffic.
3. You monitor errors, latency and performance.
4. If everything works, increase version 2.0 traffic.
5. If issues occur, route traffic back to version 1.0.
Canary traffic distribution
Version 1.0
90%



Version 2.0
10%




Remember:

Canary Release answers: "How can I safely introduce a new application version without moving all traffic at once?"

Note: Kong can implement this using traffic-splitting capabilities and plugins such as Proxying and traffic-routing configurations. Canary is not necessarily a single standalone plugin.

17. Request Termination
Request Termination immediately stops a request and returns a configured response without forwarding it to the backend.

Banking application example

Your bank temporarily disables money transfers for maintenance.
1. Customer calls /api/transfers.
2. Kong receives the request.
3. Request Termination responds with HTTP 503.
4. The backend payment service never receives the request.
Example:
plugins:
  - name: request-termination
    config:
      status_code: 503
      message: "Payment service temporarily unavailable"


Remember:

Request Termination answers: "Can I stop this request at the API Gateway itself?"

4. Transformation Plugins
18. Request Transformer
Request Transformer modifies incoming API requests before forwarding them to the backend.

Banking application example

Your backend requires an additional internal header called X-Source-System.
1. Client sends a payment request.
2. Kong receives the request.
3. Request Transformer adds the required header.
4. Kong forwards the modified request to the backend.
Example:
plugins:
  - name: request-transformer
    config:
      add:
        headers:
          - "X-Source-System:Kong-Gateway"


Remember:

Request Transformer answers: "How can I modify the incoming request before it reaches my backend?"

19. Response Transformer
Response Transformer modifies backend responses before returning them to the client.

Banking application example

Your backend returns internal debugging headers that should not be exposed to customers.
1. Customer requests account details.
2. Backend sends its response to Kong.
3. Response Transformer removes internal headers.
4. Kong returns the modified response to the customer.
Example:
plugins:
  - name: response-transformer
    config:
      remove:
        headers:
          - "X-Internal-Server"
          - "X-Debug-Info"


Remember:

Response Transformer answers: "How can I modify the backend response before sending it to the client?"

5. Logging Plugins
20. HTTP Log
HTTP Log sends API request and response information to an external HTTP logging endpoint.

Banking application example

Your bank wants to send API Gateway logs to a centralized logging service.
1. Customer calls a payment API.
2. Kong processes the request.
3. HTTP Log collects configured request/response metadata.
4. Kong sends the log to your logging endpoint.
5. Your logging system stores and analyzes it.
Remember:

HTTP Log answers: "How can I send API logs to an external HTTP endpoint?"

21. Kafka Log
Kafka Log sends API Gateway logs to an Apache Kafka topic.

Banking application example

Your bank uses Kafka for centralized event processing.
1. Customer makes a payment API request.
2. Kong processes the request.
3. Kafka Log publishes the configured log information to Kafka.
4. Kafka consumers read the events.
5. Your monitoring or analytics systems process the information.
Example architecture:
Client → Kong API Gateway

Kafka Log Plugin

Apache Kafka Topic

ELK
Log analysis

Analytics
Event processing



Remember:

Kafka Log answers: "How can I publish API logs into Kafka for further processing?"

6. Monitoring Plugins
22. Prometheus
Prometheus exposes Kong metrics so Prometheus can scrape and monitor API Gateway performance.

Banking application example

Your bank wants to monitor API traffic and errors.
1. Customers make API requests.
2. Kong generates metrics.
3. Prometheus collects metrics from Kong's metrics endpoint.
4. Grafana displays dashboards.
5. Your team monitors request rates, latency and errors.
Example architecture:
Kong Gateway
     |
     v
Prometheus Plugin
     |
     v
Prometheus Server
     |
     v
Grafana Dashboard


Remember:

Prometheus answers: "How can I collect and monitor Kong performance metrics?"

23. OpenTelemetry
OpenTelemetry helps generate and export telemetry data such as traces and metrics to observability platforms.

Banking application example

Your payment request travels through multiple microservices.
1. Customer calls the payment API.
2. Kong receives the request.
3. The request goes through the payment service.
4. The payment service calls the database and other services.
5. OpenTelemetry helps correlate the request across these components using trace context.
6. Your observability platform displays the distributed trace.
Example architecture:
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
Jaeger / Grafana Tempo


Remember:

OpenTelemetry answers: "Where is my request spending time, and which service is causing the delay or failure?"

24. Datadog
Datadog integration sends Kong metrics and monitoring information to the Datadog observability platform.

Banking application example

Your DevOps team wants to monitor Kong in a centralized Datadog dashboard.
1. Kong processes customer API requests.
2. Kong exposes metrics.
3. Datadog Agent or the configured integration collects them.
4. Datadog displays request rates, latency and errors.
5. Your team configures alerts for unusual behavior.
Example:
Kong Gateway
     |
     v
Datadog Agent / Integration
     |
     v
Datadog Platform
     |
     v
Dashboard + Alerts


Remember:

Datadog answers: "How can I monitor Kong and troubleshoot API performance using Datadog?"
