# Saga Pattern - Orchestration Approach

## Description
Central coordinator manages distributed transaction workflow.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│            SAGA PATTERN - ORCHESTRATION (CENTRALIZED)           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Scenario: E-commerce Order Processing                          │
│                                                                 │
│                      ┌─────────────────┐                        │
│                      │  SAGA           │                        │
│                      │  ORCHESTRATOR   │                        │
│                      │                 │                        │
│                      │  • Coordinate   │                        │
│                      │    workflow     │                        │
│                      │  • Manage state │                        │
│                      │  • Handle errors│                        │
│                      └────────┬────────┘                        │
│                               │                                 │
│           ┌───────────────────┼───────────────────┐             │
│           │                   │                   │             │
│           ▼                   ▼                   ▼             │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │
│  │ Order Svc    │    │ Payment Svc  │    │ Inventory Svc│       │
│  │              │    │              │    │              │       │
│  │ 1. Create    │    │ 2. Process   │    │ 3. Reserve   │       │
│  │    Order     │    │    Payment   │    │    Stock     │       │
│  │              │    │              │    │              │       │
│  │ State:       │    │ State:       │    │ State:       │       │
│  │ PENDING      │    │ PROCESSING   │    │ RESERVED     │       │
│  └──────────────┘    └──────────────┘    └──────────────┘       │
│           │                   │                   │             │
│           └───────────────────┼───────────────────┘             │
│                               │                                 │
│                               ▼                                 │
│                      ┌──────────────┐                           │
│                      │ Shipping Svc │                           │
│                      │              │                           │
│                      │ 4. Ship      │                           │
│                      │ State:       │                           │
│                      │ SHIPPED      │                           │
│                      └──────────────┘                           │
│                                                                 │
│  Workflow:                                                      │
│  ┌──┐                                                           │
│  │  │ 1. Receive CreateOrder command                            │
│  │  │                                                           │
│  │  │ 2. Send ReserveOrder to Order Service                     │
│  │  │    ◄─ Success: Order RESERVED                             │
│  │  │                                                           │
│  │  │ 3. Send ProcessPayment to Payment Service                 │
│  │  │    ◄─ Success: Payment COMPLETED                          │
│  │  │    ◄─ Failure: Trigger compensation                       │
│  │  │                                                           │
│  │  │ 4. Send ReserveInventory to Inventory Service             │
│  │  │    ◄─ Success: Inventory RESERVED                         │
│  │  │    ◄─ Failure: Trigger payment refund                     │
│  │  │                                                           │
│  │  │ 5. Send CreateShipment to Shipping Service                │
│  │  │    ◄─ Success: Saga COMPLETED                             │
│  └──┘                                                           │
│                                                                 │
│  Compensation Flow:                                             │
│  ┌──┐                                                           │
│  │  │ If Step 3 Fails:                                          │
│  │  │ 1. Send RefundPayment to Payment Service                  │
│  │  │ 2. Send CancelOrder to Order Service                      │
│  └──┘                                                           │
│                                                                 │
│  Benefits:                                                      │
│  • Centralized coordination                                     │
│  • Easier to track saga state                                   │
│  • Better for complex workflows                                 │
│  • Clearer error handling                                       │
│                                                                 │
│  Challenges:                                                    │
│  • Single point of failure                                      │
│  • Additional complexity                                        │
│  • Services depend on orchestrator                              │
│                                                                 │
│  Tools:                                                         │
│  • Camunda, Netflix Conductor, Apache Airflow                   │
│  • Custom orchestration service                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Use in Interview
Compare with Choreography and explain trade-offs between the two approaches.