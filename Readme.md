# 🚀 Kong API Gateway — Zero to Hero

Welcome to the **Kong API Gateway Zero to Hero** series.

This repository contains all the **concepts, configurations, hands-on demos, Kubernetes manifests, plugins, security configurations, observability setup, and real-world projects** covered throughout the YouTube series.

The goal is simple:

> **Start with zero knowledge of Kong and finish with the ability to design, deploy, secure, observe, and operate Kong API Gateway in a production-style environment.**

---

## 📺 YouTube Series

🎥 **YouTube Channel:** Yashacademy0

This repository is designed to accompany the complete Kong API Gateway YouTube series.

### Series Roadmap

| #  | Episode                         | Topics                                                               | Status |
| -- | ------------------------------- | -------------------------------------------------------------------- | ------ |
| 01 | API Gateway Fundamentals        | API Gateway, reverse proxy, Kong architecture, use cases             | ⬜      |
| 02 | Kong Installation & Setup       | Docker, Kong Gateway, Admin API, Kong Manager, DB-less               | ⬜      |
| 03 | Services, Routes & Upstreams    | Services, Routes, Upstreams, Targets, request flow                   | ⬜      |
| 04 | Kong Plugins                    | Plugin architecture, scopes, configuration, common plugins           | ⬜      |
| 05 | Authentication & Authorization  | Key Auth, JWT, OAuth/OIDC, Consumers, credentials                    | ⬜      |
| 06 | Rate Limiting & Traffic Control | Rate limiting, ACL, IP restriction, transformations                  | ⬜      |
| 07 | Kong Security                   | TLS, mTLS, CORS, secrets, security policies                          | ⬜      |
| 08 | Observability                   | Logging, metrics, Prometheus, Grafana, tracing, OpenTelemetry        | ⬜      |
| 09 | Kong + Kubernetes               | Kong Ingress Controller, Gateway API, Ingress, CRDs, Helm            | ⬜      |
| 10 | Kong Production Architecture    | HA, PostgreSQL, DB-less, Hybrid Mode, scaling, upgrades              | ⬜      |
| 11 | Advanced Kong                   | Custom plugins, Kong Konnect, advanced routing, enterprise concepts  | ⬜      |
| 12 | Real-World End-to-End Project   | Microservices + Kong + Security + Observability + Kubernetes + CI/CD | ⬜      |

---

# 🧭 What You Will Learn

By the end of this series, you will understand how to:

* Understand API Gateway architecture
* Understand Kong Gateway architecture
* Install and configure Kong
* Work with the Kong Admin API
* Configure Kong declaratively
* Create Services
* Create Routes
* Configure Upstreams
* Configure Targets
* Understand Kong request flow
* Configure plugins
* Configure authentication
* Manage Consumers
* Configure API Keys
* Configure JWT authentication
* Understand OAuth 2.0 / OpenID Connect
* Implement rate limiting
* Configure ACL
* Restrict access by IP
* Transform requests and responses
* Configure TLS
* Understand mTLS
* Configure CORS
* Manage secrets
* Implement logging
* Implement metrics
* Integrate Prometheus
* Integrate Grafana
* Implement distributed tracing
* Work with OpenTelemetry
* Deploy Kong on Kubernetes
* Understand Kong Ingress Controller
* Work with Kubernetes Gateway API
* Use Kong CRDs
* Deploy Kong using Helm
* Design highly available Kong deployments
* Understand DB-backed vs DB-less Kong
* Understand Kong Hybrid Mode
* Scale Kong
* Perform production-style configuration
* Build custom Kong plugins
* Integrate Kong into CI/CD
* Build a complete API Gateway architecture

---

# 🏗️ Repository Structure

```text
kong-api-gateway-zero-to-hero/
│
├── README.md
│
├── 01-api-gateway-fundamentals/
│   ├── architecture/
│   └── notes/
│
├── 02-kong-installation/
│   ├── docker/
│   ├── docker-compose/
│   └── configuration/
│
├── 03-services-routes-upstreams/
│   ├── services/
│   ├── routes/
│   ├── upstreams/
│   └── targets/
│
├── 04-plugins/
│   ├── rate-limiting/
│   ├── request-transformer/
│   ├── response-transformer/
│   └── cors/
│
├── 05-authentication/
│   ├── key-auth/
│   ├── jwt/
│   ├── oauth/
│   └── consumers/
│
├── 06-rate-limiting/
│   ├── configurations/
│   └── examples/
│
├── 07-security/
│   ├── tls/
│   ├── mtls/
│   ├── cors/
│   └── secrets/
│
├── 08-observability/
│   ├── logging/
│   ├── prometheus/
│   ├── grafana/
│   └── opentelemetry/
│
├── 09-kubernetes/
│   ├── ingress/
│   ├── gateway-api/
│   ├── crds/
│   └── helm/
│
├── 10-production/
│   ├── high-availability/
│   ├── postgresql/
│   ├── db-less/
│   ├── hybrid-mode/
│   └── scaling/
│
├── 11-advanced/
│   ├── custom-plugins/
│   ├── advanced-routing/
│   └── konnect/
│
└── 12-real-world-project/
    ├── application/
    ├── kong/
    ├── kubernetes/
    ├── observability/
    └── cicd/
```

---

# 🧩 Prerequisites

You don't need to be a Kong expert before starting this series.

Basic knowledge of the following will help:

* HTTP / HTTPS
* REST APIs
* JSON
* Docker
* Docker Compose
* Linux basics
* Git & GitHub
* Kubernetes basics
* YAML

Don't worry if you don't know everything. The series is designed to build the concepts step by step.

---

# 🛠️ Tools Used

Throughout the series, we will work with technologies such as:

* Kong Gateway
* Kong Ingress Controller
* Kong Konnect
* Docker
* Docker Compose
* PostgreSQL
* Kubernetes
* Helm
* Kubernetes Gateway API
* Prometheus
* Grafana
* OpenTelemetry
* GitHub
* CI/CD

---

# 🌐 Architecture

The basic architecture we will start with looks like this:

```text
                         Client
                           │
                           ▼
                    ┌──────────────┐
                    │     Kong     │
                    │ API Gateway  │
                    └──────┬───────┘
                           │
             ┌─────────────┼─────────────┐
             │             │             │
             ▼             ▼             ▼
        ┌─────────┐   ┌─────────┐   ┌─────────┐
        │ User API│   │Order API│   │Payment  │
        │         │   │         │   │ API     │
        └─────────┘   └─────────┘   └─────────┘
```

As we progress through the series, this architecture will evolve into a production-style architecture involving:

```text
                         Clients
                            │
                            ▼
                    ┌───────────────┐
                    │ Kong Gateway  │
                    └───────┬───────┘
                            │
             ┌──────────────┼──────────────┐
             │              │              │
             ▼              ▼              ▼
          Auth           Routing       Rate Limit
             │              │              │
             └──────────────┼──────────────┘
                            │
                            ▼
                     Kubernetes
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
          User API       Order API     Payment API
              │             │             │
              └─────────────┼─────────────┘
                            │
                            ▼
                    Observability
                 ┌──────────┼──────────┐
                 ▼          ▼          ▼
             Prometheus   Grafana   OpenTelemetry
```

---

# 📚 Episode Details

## 01 — API Gateway Fundamentals

We start from the basics.

Topics:

* What is an API?
* What happens when a client calls an API?
* Problems with direct microservice communication
* What is an API Gateway?
* Why do we need an API Gateway?
* Reverse proxy vs API Gateway
* API Gateway vs Load Balancer
* Kong overview
* Kong architecture
* Kong request lifecycle
* Kong use cases

---

## 02 — Kong Installation & Setup

Topics:

* Kong Gateway installation
* Docker
* Docker Compose
* PostgreSQL
* DB-less mode
* Kong Admin API
* Kong Manager
* Declarative configuration
* Kong configuration files
* Ports and listeners
* Basic health checks

---

## 03 — Services, Routes & Upstreams

Core Kong concepts:

```text
Client
  │
  ▼
Route
  │
  ▼
Service
  │
  ▼
Upstream
  │
  ▼
Target
```

Topics:

* Services
* Routes
* Upstreams
* Targets
* Host-based routing
* Path-based routing
* HTTP methods
* Route priorities
* Load balancing
* Health checks
* Request flow

---

## 04 — Kong Plugins

Topics:

* What are Kong plugins?
* Plugin lifecycle
* Global plugins
* Route plugins
* Service plugins
* Consumer plugins
* Plugin configuration
* Plugin precedence
* Request transformation
* Response transformation
* CORS
* Rate limiting
* Logging

---

## 05 — Authentication & Authorization

Topics:

* Authentication vs authorization
* Consumers
* Key Authentication
* JWT
* OAuth 2.0
* OpenID Connect
* Credentials
* Anonymous consumers
* Authentication plugins
* Securing APIs

---

## 06 — Rate Limiting & Traffic Control

Topics:

* Why rate limiting?
* Requests per second
* Requests per minute
* Consumer-based limits
* Route-based limits
* Service-based limits
* Rate limiting strategies
* ACL
* IP restriction
* Request size limiting
* Traffic control

---

## 07 — Security

Topics:

* HTTPS
* TLS certificates
* TLS termination
* Mutual TLS
* CORS
* IP restrictions
* Authentication policies
* Authorization
* Secrets management
* Security best practices

---

## 08 — Observability

Topics:

* Why API Gateway observability matters
* Access logs
* Error logs
* Metrics
* Prometheus
* Grafana
* Request IDs
* Correlation IDs
* Distributed tracing
* OpenTelemetry
* Troubleshooting Kong

---

## 09 — Kong + Kubernetes

Topics:

* Kong Ingress Controller
* Kubernetes Ingress
* Kubernetes Gateway API
* Kong CRDs
* GatewayClass
* Gateway
* HTTPRoute
* KongPlugin
* KongConsumer
* Helm
* Kubernetes services
* Kubernetes networking
* TLS on Kubernetes

---

## 10 — Kong in Production

Topics:

* Production architecture
* PostgreSQL
* DB-less mode
* High availability
* Control Plane
* Data Plane
* Hybrid Mode
* Scaling
* Load balancing
* Health checks
* Configuration management
* Disaster recovery
* Upgrades
* Production best practices

---

## 11 — Advanced Kong

Topics:

* Custom plugins
* Plugin development
* Advanced routing
* Plugin execution
* Kong Konnect
* Control plane concepts
* Multi-environment architecture
* Enterprise features
* Advanced API management

---

# 🚀 12 — Real-World End-to-End Project

The final project brings everything together.

We will build a microservices-based application and place Kong in front of the services.

```text
                         Internet
                            │
                            ▼
                    ┌──────────────┐
                    │ Kong Gateway │
                    └──────┬───────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
      User API         Order API       Payment API
          │                │                │
          └────────────────┼────────────────┘
                           │
                           ▼
                      Kubernetes
                           │
                  ┌────────┴────────┐
                  │                 │
                  ▼                 ▼
             PostgreSQL       Observability
                              │
                    ┌─────────┼─────────┐
                    ▼         ▼         ▼
                Prometheus  Grafana  OpenTelemetry
```

The project will include:

* Microservices
* Kong Gateway
* Routing
* Authentication
* Authorization
* Rate limiting
* TLS
* CORS
* Request transformation
* Logging
* Metrics
* Distributed tracing
* Kubernetes
* Helm
* CI/CD
* Production-style architecture

---

# 🎯 Final Goal

By completing this repository and the YouTube series, you should be able to answer:

> **"How would you design, deploy, secure, monitor, and operate Kong API Gateway for a real-world application?"**

And more importantly, you should be able to build it yourself.

---

# ⭐ Support the Series

If this repository helps you learn Kong:

⭐ Star this repository
🍴 Fork it
📺 Subscribe to **Yashacademy0**
💬 Share your feedback and questions

Happy Learning! 🚀
