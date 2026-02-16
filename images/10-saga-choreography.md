# Saga Pattern - Choreography Approach

## Description
Event-driven coordination of distributed transactions without central orchestrator.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│           SAGA PATTERN - CHOREOGRAPHY (EVENT-DRIVEN)            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Scenario: E-commerce Order Processing                          │
│                                                                 │
│  Step 1: Order Created                                          │
│  ┌──────────────────┐                                           │
│  │  Order Service   │─────Event: OrderCreated {orderId, items   │
│  │  • Create Order  │                                           │
│  │  • Reserve Stock │                                           │
│  └──────────────────┘                                           │
│           │                                                     │
│           │ Publishes Event                                     │
│           ▼                                                     │
│  Step 2: Payment Processing                                     │
│  ┌──────────────────┐                                           │
│  │ Payment Service  │◄────OrderCreated Event                    │
│  │  • Process Pay   │                                           │
│  │  • Charge Card   │                                           │
│  └──────────────────┘                                           │
│           │                                                     │
│           │ Publishes Event                                     │
│           ▼                                                     │
│  Step 3: Inventory Reservation                                  │
│  ┌──────────────────┐                                           │
│  │ Inventory Svc    │◄────PaymentProcessed Event                │
│  │  • Reserve Items │                                           │
│  │  • Update Stock  │                                           │
│  └──────────────────┘                                           │
│           │                                                     │
│           │ Publishes Event                                     │
│           ▼                                                     │
│  Step 4: Shipping                                               │
│  ┌──────────────────┐                                           │
│  │ Shipping Service │◄────InventoryReserved Event               │
│  │  • Create Shipment│                                          │
│  │  • Send Notification                                         │
│  └──────────────────┘                                           │
│           │                                                     │
│           ▼                                                     │
│      [SAGA COMPLETED SUCCESSFULLY]                              │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  COMPENSATING TRANSACTIONS (When Failure Occurs)                │
│                                                                 │
│  If Payment Fails at Step 2:                                    │
│                                                                 │
│  Payment Service ──Event: PaymentFailed────▶ Order Service      │
│                                                    │            │
│                                                    ▼            │
│                                            Release Stock        │
│                                            Cancel Order         │
│                                                                 │
│  If Inventory Unavailable at Step 3:                            │
│                                                                 │
│  Inventory Svc ──Event: InventoryShortfall──▶ Payment Svc       │
│                                                      │          │
│                                                      ▼          │
│                                              Refund Payment     │
│                                              Cancel Order       │
│                                                                 │
│  Benefits:                                                      │
│  • No single point of failure (no orchestrator)                 │
│  • Loosely coupled services                                     │
│  • Easy to add new steps                                        │
│                                                                 │
│  Challenges:                                                    │
│  • Harder to track saga state                                   │
│  • Risk of cyclic dependencies                                  │
│  • Complex error handling                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

![](images/10.jpg)

## Use in Interview
Compare with Orchestration approach and explain when to use each.