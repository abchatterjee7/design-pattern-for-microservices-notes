# Decompose by Sub-domain (DDD) Diagram

## Description
This diagram illustrates Domain-Driven Design (DDD) concepts for decomposing microservices using bounded contexts.

## Visual Structure
```
┌───────────────────────────────────────────────────────────────┐
│                  DOMAIN-DRIVEN DESIGN                         │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌───────────────────────────────────────────────────────┐    │
│  │                  ENTERPRISE DOMAIN                    │    │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐      │    │
│  │  │  Core       │ │ Supporting  │ │   Generic   │      │    │
│  │  │  Domain     │ │  Domain     │ │   Domain    │      │    │
│  │  │             │ │             │ │             │      │    │
│  │  │ Order       │ │ Payment     │ │ User Auth   │      │    │
│  │  │ Management  │ │ Processing  │ │ Notification│      │    │
│  │  └──────┬──────┘ └──────┬──────┘ └──────┬──────┘      │    │
│  └─────────┼──────────────┼──────────────┼───────────────┘    │
│            │              │              │                    │
│            ▼              ▼              ▼                    │
│  ┌──────────────────────────────────────────────────────┐     │
│  │                    SUB-DOMAINS                       │     │
│  │                                                      │     │
│  │   ┌──────────────────┐    ┌──────────────────┐       │     │
│  │   │  Order Domain    │    │  Payment Domain  │       │     │
│  │   ├──────────────────┤    ├──────────────────┤       │     │
│  │   │                  │    │                  │       │     │
│  │   │  Bounded         │    │  Bounded         │       │     │
│  │   │  Context:        │    │  Context:        │       │     │
│  │   │  OrderService    │    │  PaymentService  │       │     │
│  │   │                  │    │                  │       │     │
│  │   │  Entities:       │    │  Entities:       │       │     │
│  │   │  - Order         │    │  - Payment       │       │     │
│  │   │  - OrderItem     │    │  - Transaction   │       │     │
│  │   │  - ShippingAddr  │    │  - Refund        │       │     │
│  │   │                  │    │                  │       │     │
│  │   │  Aggregates:     │    │  Aggregates:     │       │     │
│  │   │  - Order         │    │  - Payment       │       │     │
│  │   │                  │    │                  │       │     │
│  │   └──────────────────┘    └──────────────────┘       │     │
│  │                                                      │     │
│  └──────────────────────────────────────────────────────┘     │
│                                                               │
│  Key DDD Terms:                                               │
│  • Entity: Object with identity (Order, Customer)             │
│  • Value Object: Immutable without identity (Money, Address)  │
│  • Aggregate: Cluster of entities and value objects           │
│  • Bounded Context: Boundary within which domain model applies│
│  • Domain Event: Something that happened in the domain        │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

## Key Points
- Solves "God Class" problem
- Each bounded context has its own ubiquitous language
- Context mapping defines relationships between contexts
- Aligns services with business domains

![](2.png)

## Use in Interview
Explain how DDD helps identify service boundaries and avoid shared models across services.