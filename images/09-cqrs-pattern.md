# CQRS Pattern (Command Query Responsibility Segregation)

## Description
Separates read and write operations for better scalability and performance.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                        CQRS PATTERN                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                      COMMAND SIDE                         │  │
│  │                     (Write Operations)                    │  │
│  │                                                           │  │
│  │   Commands:                                               │  │
│  │   • CreateOrder                                           │  │
│  │   • UpdateOrder                                           │  │
│  │   • CancelOrder                                           │  │
│  │   • DeleteOrder                                           │  │
│  │                                                           │  │
│  │   ┌──────────────┐                                        │  │
│  │   │   Command    │                                        │  │
│  │   │   Handler    │                                        │  │
│  │   └──────┬───────┘                                        │  │
│  │          │                                                │  │
│  │          ▼                                                │  │
│  │   ┌──────────────┐                                        │  │
│  │   │  Write Model │                                        │  │
│  │   │    (SQL)     │                                        │  │
│  │   │  Normalized  │                                        │  │
│  │   │    Schema    │                                        │  │
│  │   └──────┬───────┘                                        │  │
│  │          │                                                │  │
│  └──────────┼────────────────────────────────────────────────┘  │
│             │                                                   │
│             │ Domain Events                                     │
│             │ (OrderCreated, OrderUpdated)                      │
│             │                                                   │
│             ▼                                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    EVENT BUS / QUEUE                      │  │
│  │              (Kafka, RabbitMQ, EventStore)                │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              │                                  │
│                              │                                  │
│                              ▼                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                       QUERY SIDE                          │  │
│  │                      (Read Operations)                    │  │
│  │                                                           │  │
│  │   Queries:                                                │  │
│  │   • GetOrderById                                          │  │
│  │   • GetOrdersByCustomer                                   │  │
│  │   • GetOrderHistory                                       │  │
│  │   • GetOrderStatistics                                    │  │
│  │                                                           │  │
│  │   ┌──────────────┐                                        │  │
│  │   │    Query     │                                        │  │
│  │   │   Handler    │                                        │  │
│  │   └──────┬───────┘                                        │  │
│  │          │                                                │  │
│  │          ▼                                                │  │
│  │   ┌──────────────┐                                        │  │
│  │   │  Read Model  │                                        │  │
│  │   │   (NoSQL)    │                                        │  │
│  │   │ Denormalized │                                        │  │
│  │   │ Materialized │                                        │  │
│  │   │    Views     │                                        │  │
│  │   └──────────────┘                                        │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Benefits:                                                      │
│  • Optimized data models for reads vs writes                    │
│  • Independent scaling of read and write sides                  │
│  • Better performance for complex queries                       │
│  • Event sourcing can be used for audit trail                   │
│                                                                 │
│  Often Combined With:                                           │
│  • Event Sourcing - for maintaining read model                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

![](9.jpg)

## Use in Interview
Explain when CQRS is beneficial and the complexity it adds.