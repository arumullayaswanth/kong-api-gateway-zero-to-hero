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
