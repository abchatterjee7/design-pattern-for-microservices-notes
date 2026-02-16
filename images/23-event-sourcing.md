# Event Sourcing Pattern

## Description
Storing state changes as sequence of events.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                    EVENT SOURCING PATTERN                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Traditional CRUD:                  Event Sourcing:             │
│  ┌──────────────┐                   ┌──────────────┐            │
│  │ Current State│                   │ Event Store  │            │
│  │              │                   │ (Append-Only)│            │
│  │  ┌────────┐  │                   │              │            │
│  │  │ Order  │  │                   │  Event 1:    │            │
│  │  │ Status │  │                   │  OrderCreated│            │
│  │  │ PAID   │  │                   │              │            │
│  │  │ Total  │  │                   │  Event 2:    │            │
│  │  │ $100   │  │                   │  ItemAdded   │            │
│  │  └────────┘  │                   │              │            │
│  │              │                   │  Event 3:    │            │
│  │  [Update]───┐│                   │  PaymentMade │            │
│  │  Overwrites ││                   │              │            │
│  │  Old State  ││                   │  Event 4:    │            │
│  └──────────────┘│                   │  OrderShipped│           │
│                  │                   │              │           │
│  History Lost    │                   │  All events  │           │
│                  │                   │  preserved!  │           │
│                  │                   └──────────────┘           │
│                                                                 │
│  Event Sourcing Architecture:                                   │
│                                                                 │
│  ┌──────────┐                                                   │
│  │ Command  │  "Create Order"                                   │
│  │  Handler │                                                   │
│  └────┬─────┘                                                   │
│       │                                                         │
│       ▼                                                         │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    DOMAIN MODEL                           │  │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    │  │
│  │  │   Order     │    │   Order     │    │   Order     │    │  │
│  │  │  Aggregate  │───▶│   State     │───▶│   Events    │    │  │
│  │  │             │    │  (in-memory)│    │  (new)      │    │  │
│  │  └─────────────┘    └─────────────┘    └──────┬──────┘    │  │
│  └────────────────────────────────────────────────┼──────────┘  │
│                                                   │             │
│                                                   │Store Events │
│                                                   ▼             │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    EVENT STORE                            │  │
│  │              (EventStoreDB / Kafka / PostgreSQL)          │  │
│  │                                                           │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │ Aggregate: Order-123                                │  │  │
│  │  ├─────────┬────────────────────────┬────────┬─────────┤  │  │
│  │  │ Version │ Event                  │ Data   │Timestamp│  │  │
│  │  ├─────────┼────────────────────────┼────────┼─────────┤  │  │
│  │  │    1    │ OrderCreated           │ {...}  │ T1      │  │  │
│  │  │    2    │ ItemAdded              │ {...}  │ T2      │  │  │
│  │  │    3    │ PaymentProcessed       │ {...}  │ T3      │  │  │
│  │  │    4    │ OrderShipped           │ {...}  │ T4      │  │  │
│  │  └─────────┴────────────────────────┴────────┴─────────┘  │  │
│  │                                                           │  │
│  │  Current State = Replay all events                        │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              │                                  │
│                              │ Publish Events                   │
│                              ▼                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                   PROJECTION HANDLERS                     │  │
│  │                                                           │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │  │
│  │  │ Read Model 1 │  │ Read Model 2 │  │ Read Model 3 │     │  │
│  │  │ (Order View) │  │(Report View) │  │ (Audit Log)  │     │  │
│  │  │              │  │              │  │              │     │  │
│  │  │ MongoDB      │  │ Elasticsearch│  │ PostgreSQL   │     │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘     │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Benefits:                                                      │
│  ✓ Complete audit trail (who changed what when)                 │
│  ✓ Temporal queries (state at any point in time)                │
│  ✓ Replay events for debugging/testing                          │
│  ✓ Rebuild read models from events                              │
│  ✓ Natural integration with CQRS                                │
│                                                                 │
│  Challenges:                                                    │
│  ⚠ Event schema evolution                                       │
│  ⚠ Complexity (learning curve)                                  │
│  ⚠ Event store becomes critical component                       │
│  ⚠ Not suitable for all domains                                 │
│                                                                 │
│  When to Use:                                                   │
│  • Financial systems (audit requirements)                       │
│  • Collaborative domains (avoid conflicts)                      │
│  • Complex business processes                                   │
│                                                                 │
│  When NOT to Use:                                               │
│  • Simple CRUD applications                                     │
│  • Read-heavy with simple models                                │
│  • Real-time consistency required                               │
│                                                                 │
│  Tools:                                                         │
│  • EventStoreDB (purpose-built)                                 │
│  • Apache Kafka (event streaming)                               │
│  • PostgreSQL/MongoDB (simple cases)                            │
│  • Axon Framework (Java)                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
![](23.jpg)
## Use in Interview
Explain benefits of audit trail and when event sourcing adds value.