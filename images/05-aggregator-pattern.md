# Aggregator Pattern Diagram

## Description
This diagram shows how the Aggregator pattern combines data from multiple services.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                     AGGREGATOR PATTERN                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                        Client                                   │
│                          │                                      │
│                          │ GET /dashboard/user/123              │
│                          ▼                                      │
│     ┌─────────────────────────────────────────────────────┐     │
│     │              AGGREGATOR SERVICE                     │     │
│     │                 (Composite)                         │     │
│     │                                                     │     │
│     │  Responsibilities:                                  │     │
│     │  • Call multiple microservices                      │     │
│     │  • Aggregate responses                              │     │
│     │  • Apply business logic                             │     │
│     │  • Transform data                                   │     │
│     │  • Return unified response                          │     │
│     └────────────────────┬────────────────────────────────┘     │
│                          │                                      │
│         ┌────────────────┼────────────────┐                     │
│         │                │                │                     │
│         ▼                ▼                ▼                     │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐             │
│  │  User Svc    │ │  Order Svc   │ │  Payment Svc │             │
│  │              │ │              │ │              │             │
│  │  User Info   │ │  Order List  │ │  Payment     │             │
│  │  - Name      │ │  - Order #1  │ │  Methods     │             │
│  │  - Email     │ │  - Order #2  │ │  - Balance   │             │
│  │  - Profile   │ │  - Order #3  │ │  - History   │             │
│  └──────┬───────┘ └──────┬───────┘ └──────┬───────┘             │
│         │                │                │                     │
│         └────────────────┼────────────────┘                     │
│                          │                                      │
│                          ▼                                      │
│     ┌─────────────────────────────────────────────────────┐     │
│     │                    AGGREGATION                      │     │
│     │                                                     │     │
│     │  {                                                  │     │
│     │    "user": {                                        │     │
│     │      "name": "John Doe",                            │     │
│     │      "email": "john@example.com"                    │     │
│     │    },                                               │     │
│     │    "orders": [                                      │     │
│     │      {"id": 1, "total": 100},                       │     │
│     │      {"id": 2, "total": 250}                        │     │
│     │    ],                                               │     │
│     │    "paymentInfo": {                                 │     │
│     │      "methods": ["card", "paypal"],                 │     │
│     │      "balance": 500                                 │     │
│     │    }                                                │     │
│     │  }                                                  │     │
│     └────────────────────┬────────────────────────────────┘     │
│                          │                                      │
│                          ▼                                      │
│                        Client                                   │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  TWO APPROACHES:                                                │
│                                                                 │
│  1. Composite Microservice (shown above)                        │
│     - Dedicated service for aggregation                         │
│     - Can apply business logic                                  │
│     - Better for complex transformations                        │
│                                                                 │
│  2. API Gateway Aggregation                                     │
│     - Gateway aggregates simple responses                       │
│     - No business logic                                         │
│     - Better for simple aggregation                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Key Points
- Reduces chattiness between client and services
- Single call gets all needed data
- Can apply business logic during aggregation
- Trade-off: additional network hop

![](5.png)

## Use in Interview
Explain when to use Composite Service vs API Gateway for aggregation.