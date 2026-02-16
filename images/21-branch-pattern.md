# Branch Microservice Pattern

## Description
Parallel processing paths based on conditions or business logic.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                      BRANCH PATTERN                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Pattern: Conditional routing to different service chains       │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    Entry Point                            │  │
│  │                   (API Gateway /                          │  │
│  │                    Composite Service)                     │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              │                                  │
│                    ┌─────────┴─────────┐                        │
│                    │   ROUTING LOGIC   │                        │
│                    │                   │                        │
│                    │ Based on:         │                        │
│                    │ • Request type    │                        │
│                    │ • Customer tier   │                        │
│                    │ • Geographic      │                        │
│                    │ • Business rules  │                        │
│                    └─────────┬─────────┘                        │
│                              │                                  │
│          ┌───────────────────┼───────────────────┐              │
│          │                   │                   │              │
│          ▼                   ▼                   ▼              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │
│  │   BRANCH A   │    │   BRANCH B   │    │   BRANCH C   │       │
│  │              │    │              │    │              │       │
│  │ Premium      │    │ Standard     │    │ Enterprise   │       │
│  │ Processing   │    │ Processing   │    │ Processing   │       │
│  │              │    │              │    │              │       │
│  │ ┌──────────┐ │    │ ┌──────────┐ │    │ ┌──────────┐ │       │
│  │ │Service A1│ │    │ │Service B1│ │    │ │Service C1│ │       │
│  │ └────┬─────┘ │    │ └────┬─────┘ │    │ └────┬─────┘ │       │
│  │      │       │    │      │       │    │      │       │       │
│  │      ▼       │    │      ▼       │    │      ▼       │       │
│  │ ┌──────────┐ │    │ ┌──────────┐ │    │ ┌──────────┐ │       │
│  │ │Service A2│ │    │ │Service B2│ │    │ │Service C2│ │       │
│  │ └────┬─────┘ │    │ └────┬─────┘ │    │ └────┬─────┘ │       │
│  │      │       │    │      │       │    │      │       │       │
│  │      ▼       │    │      ▼       │    │      ▼       │       │
│  │ ┌──────────┐ │    │              │    │ ┌──────────┐ │       │
│  │ │Service A3│ │    │              │    │ │Service C3│ │       │
│  │ └──────────┘ │    │              │    │ └──────────┘ │       │
│  └──────────────┘    └──────────────┘    └──────────────┘       │
│          │                   │                   │              │
│          └───────────────────┼───────────────────┘              │
│                              │                                  │
│                              ▼                                  │
│                    ┌─────────────────┐                          │
│                    │  Aggregator     │                          │
│                    │  (Combine       │                          │
│                    │   Results)      │                          │
│                    └─────────────────┘                          │
│                              │                                  │
│                              ▼                                  │
│                           Client                                │
│                                                                 │
│  Example: Payment Processing                                    │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  Request: /api/payment/process                            │  │
│  │                                                           │  │
│  │  Routing Logic:                                           │  │
│  │  IF paymentMethod == "CREDIT_CARD" ──▶ Branch A           │  │
│  │     ├── Validate Card                                     │  │
│  │     ├── Check Fraud                                       │  │
│  │     └── Process Payment                                   │  │
│  │                                                           │  │
│  │  IF paymentMethod == "PAYPAL" ───────▶ Branch B           │  │
│  │     ├── Authenticate PayPal                               │  │
│  │     └── Process Payment                                   │  │
│  │                                                           │  │
│  │  IF paymentMethod == "CRYPTO" ───────▶ Branch C           │  │
│  │     ├── Validate Wallet                                   │  │
│  │     ├── Check Blockchain                                  │  │
│  │     └── Process Payment                                   │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Implementation:                                                │
│  • Apache Camel for routing                                     │
│  • JAX-RS with dynamic routing                                  │
│  • API Gateway path-based routing                               │
│  • Service mesh traffic rules                                   │
│                                                                 │
│  Benefits:                                                      │
│  ✓ Different processing for different scenarios                 │
│  ✓ Specialized handling per use case                            │
│  ✓ Easier to maintain separate paths                            │
│  ✓ Can run branches in parallel (Aggregator)                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
![](21.png)
## Use in Interview
Explain dynamic routing and when to use different branches vs unified processing.