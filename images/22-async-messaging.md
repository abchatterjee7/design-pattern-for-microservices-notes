# Asynchronous Messaging Pattern

## Description
Non-blocking communication using message queues.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                ASYNCHRONOUS MESSAGING PATTERN                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SYNC vs ASYNC Comparison:                                      │
│                                                                 │
│  SYNCHRONOUS (REST/gRPC)              ASYNCHRONOUS (Messaging)  │
│  ┌──────────┐                        ┌──────────┐               │
│  │ Service A│────Request────────────▶│ Service B│               │
│  │          │◄───Response────────────│          │               │
│  │          │  [Blocking Wait]       │          │               │
│  └──────────┘                        └──────────┘               │
│       │                                    │                    │
│       │ Coupled in time                    │ Decoupled in time  │
│       │ Tight coupling                     │ Loose coupling     │
│       │ Immediate response needed          │ Fire and forget    │
│       ▼                                    ▼                    │
│  Latency = Sum of all calls          Latency = Queue time only  │
│                                                                 │
│  ASYNC Architecture:                                            │
│                                                                 │
│  ┌──────────┐                                                   │
│  │ Producer │──Event: OrderCreated {orderId, items}             │
│  │ Service  │                                                   │
│  └────┬─────┘                                                   │
│       │                                                         │
│       │ Publish                                                 │
│       ▼                                                         │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                   MESSAGE BROKER                          │  │
│  │              (Kafka / RabbitMQ / AWS SQS)                 │  │
│  │                                                           │  │
│  │  Topics/Queues:                                           │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │ Topic: order-events                                 │  │  │
│  │  │  Partition 0: [Order1] [Order2] [Order3]            │  │  │
│  │  │  Partition 1: [Order4] [Order5] [Order6]            │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  │                                                           │  │
│  │  Features:                                                │  │
│  │  • Durability (persist to disk)                           │  │
│  │  • Replication (multiple brokers)                         │  │
│  │  • Retention (keep for X days)                            │  │
│  │  • Ordering (per partition)                               │  │
│  │                                                           │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              │                                  │
│          ┌───────────────────┼───────────────────┐              │
│          │                   │                   │              │
│          │ Subscribe         │ Subscribe         │ Subscribe    │
│          ▼                   ▼                   ▼              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │
│  │  Consumer 1  │    │  Consumer 2  │    │  Consumer 3  │       │
│  │  (Inventory) │    │  (Payment)   │    │(Notification)│       │
│  │              │    │              │    │              │       │
│  │ Reserve      │    │ Process      │    │ Send Email   │       │
│  │ Stock        │    │ Payment      │    │              │       │
│  └──────────────┘    └──────────────┘    └──────────────┘       │
│                                                                 │
│  Communication Patterns:                                        │
│                                                                 │
│  1. POINT-TO-POINT (Queue):                                     │
│  ┌──────────┐     ┌──────┐     ┌──────────┐                     │
│  │ Producer │────▶│ Queue│────▶│ Consumer │                     │
│  └──────────┘     └──────┘     └──────────┘                     │
│  • One message → One consumer                                   │
│  • Load balancing across consumers                              │
│                                                                 │
│  2. PUBLISH-SUBSCRIBE (Topic):                                  │
│  ┌──────────┐     ┌───────┐     ┌──────────┐                    │
│  │ Producer │────▶│ Topic │────▶│ Consumer │                    │
│  └──────────┘     └───┬───┘     └──────────┘                    │
│                       │───────▶ Consumer 2                      │
│                       │───────▶ Consumer 3                      │
│  • One message → Multiple consumers                             │
│  • Broadcast / Event-driven                                     │
│                                                                 │
│  3. REQUEST-REPLY (Async RPC):                                  │
│  ┌──────────┐     ┌────────┐     ┌──────────┐                   │
│  │ Client   │────▶│ Request│     │          │                   │
│  │          │     │ Queue  │────▶│ Service  │                   │
│  │          │◄────│Response│◄────│          │                   │
│  └──────────┘     │ Queue  │     └──────────┘                   │
│                   └────────┘                                    │
│  • Async request-response pattern                               │
│                                                                 │
│  Benefits:                                                      │
│  ✓ Decoupling (services independent)                            │
│  ✓ Scalability (add consumers)                                  │
│  ✓ Resilience (retry, DLQ)                                      │
│  ✓ Load leveling (buffer spikes)                                │
│                                                                 │
│  Challenges:                                                    │
│  ⚠ Eventual consistency                                         │
│  ⚠ Message ordering                                             │
│  ⚠ Duplicate handling                                           │
│  ⚠ Message schema evolution                                     │
│                                                                 │
│  Tools:                                                         │
│  • Apache Kafka (high throughput)                               │
│  • RabbitMQ (flexible routing)                                  │
│  • AWS SQS/SNS, Azure Event Hubs, Google Pub/Sub                │
│  • NATS, Pulsar                                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
![](22.png)
![](22a.png)
## Use in Interview
Explain when to use sync vs async and message broker selection criteria.