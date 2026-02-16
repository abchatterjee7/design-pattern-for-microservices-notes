# API Gateway Pattern Diagram

## Description
This diagram illustrates the API Gateway as a single entry point for all microservices.

## Visual Structure
```
┌────────────────────────────────────────────────────────────────┐
│                      API GATEWAY PATTERN                       │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│     Clients                                                    │
│     ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│     │   Mobile    │  │   Desktop   │  │   Tablet    │          │
│     │    App      │  │   Web App   │  │    App      │          │
│     └──────┬──────┘  └──────┬──────┘  └──────┬──────┘          │
│            │                │                │                 │
│            └────────────────┼────────────────┘                 │
│                             │                                  │
│                             ▼                                  │
│     ┌─────────────────────────────────────────────────────┐    │
│     │                    API GATEWAY                      │    │
│     │                                                     │    │
│     │  Responsibilities:                                  │    │
│     │  ┌───────────────────────────────────────────────┐  │    │
│     │  │ • Routing & Load Balancing                    │  │    │
│     │  │ • Authentication & Authorization              │  │    │
│     │  │ • Rate Limiting & Throttling                  │  │    │
│     │  │ • SSL Termination                             │  │    │
│     │  │ • Request/Response Transformation             │  │    │
│     │  │ • Protocol Translation (HTTP ↔ AMQP)          │  │    │
│     │  │ • Caching                                     │  │    │
│     │  │ • Logging & Monitoring                        │  │    │
│     │  └───────────────────────────────────────────────┘  │    │
│     └────────────────────────┬────────────────────────────┘    │
│                              │                                 │
│         ┌────────────────────┼────────────────────┐            │
│         │                    │                    │            │
│         ▼                    ▼                    ▼            │
│  ┌───────────────┐   ┌───────────────┐   ┌───────────────┐     │
│  │  User Service │   │  Order Service│   │ Product Svc   │     │
│  │               │   │               │   │               │     │
│  │  /users       │   │  /orders      │   │  /products    │     │
│  │  /auth        │   │  /checkout    │   │  /catalog     │     │
│  └───────────────┘   └───────────────┘   └───────────────┘     │
│                                                                │
│         ┌────────────────────┬────────────────────┐            │
│         │                    │                    │            │
│         ▼                    ▼                    ▼            │
│  ┌───────────────┐   ┌───────────────┐   ┌───────────────┐     │
│  │ Payment Svc   │   │ Inventory Svc │   │ Shipping Svc  │     │
│  │               │   │               │   │               │     │
│  │  /payments    │   │  /inventory   │   │  /shipping    │     │
│  │  /refunds     │   │  /stock       │   │  /tracking    │     │
│  └───────────────┘   └───────────────┘   └───────────────┘     │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

## Key Points
- Single entry point for all clients
- Cross-cutting concerns centralized
- Can create BFF (Backend for Frontend) per client type
- Supports canary and blue-green deployments

## Popular Tools
- Kong, Ambassador, NGINX
- AWS API Gateway, Azure API Management
- Spring Cloud Gateway

![](4.png)

## Use in Interview
Explain how API Gateway simplifies client interactions and handles cross-cutting concerns.