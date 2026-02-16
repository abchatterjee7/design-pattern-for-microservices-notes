# Chained Microservice Pattern

## Description
Sequential synchronous processing through service chain.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                    CHAINED MICROSERVICES                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Pattern: Request flows through chain of services               │
│                                                                 │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐│
│  │  Client  │────▶│ Service  │────▶│ Service  │────▶│ Service  ││
│  │          │     │    A     │     │    B     │     │    C     ││
│  │          │     │          │     │          │     │          ││
│  │  Request │     │ Receive  │     │ Process  │     │ Finalize ││
│  │          │     │ Request  │     │  Data    │     │ Response ││
│  │          │     │          │     │          │     │          ││
│  │          │     │ Transform│     │ Transform│     │ Transform││
│  │          │     │ Request  │     │ Request  │     │ Request  ││
│  │          │     │ Add Data │     │ Add Data │     │ Add Data ││
│  │          │     │          │     │          │     │          ││
│  │          │◄────│          │◄────│          │◄────│          ││
│  │ Response │     │ Response │     │ Response │     │ Response ││
│  └──────────┘     └──────────┘     └──────────┘     └──────────┘│
│       ▲                                              │          │
│       │                                              │          │
│       └──────────────────────────────────────────────┘          │
│                        Sync/Blocking                            │
│                                                                 │
│  Example: Order Processing Chain                                │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐│
│  │  Client  │────▶│  Order   │────▶│ Payment  │────▶│ Inventory││
│  │          │     │  Service │     │  Service │     │  Service ││
│  │          │     │          │     │          │     │          ││
│  │  POST    │     │ Validate │     │ Process  │     │ Reserve  ││
│  │  /order  │     │ Order    │     │ Payment  │     │ Stock    ││
│  │          │     │ ┌──────┐ │     │ ┌──────┐ │     │ ┌──────┐ ││
│  │          │     │ │Order │ │     │ │Pay   │ │     │ │Stock │ ││
│  │          │     │ │Obj   │ │────▶│ │Info  │ │────▶│ │Status│ ││
│  │          │     │ └──────┘ │     │ └──────┘ │     │ └──────┘ ││
│  │          │◄────│          │◀────│          │◀────│          ││
│  │ Response │     │ Response │     │ Response │     │ Response ││
│  └──────────┘     └──────────┘     └──────────┘     └──────────┘│
│                                                                 │
│  Characteristics:                                               │
│  ✓ Synchronous (HTTP/gRPC)                                      │
│  ✓ Blocking - Client waits for complete chain                   │
│  ✓ Each service adds value/transforms data                      │
│  ✓ Request/Response may differ between services                 │
│                                                                 │
│  ⚠️  WARNING: Don't make chain too long                         │
│                                                                 │
│  Problems with Long Chains:                                     │
│  • Increased latency (sum of all service latencies)             │
│  • Single point of failure (any service fails = fail all)       │
│  • Harder to debug                                              │
│  • Resource exhaustion (threads blocked waiting)                │
│  • Timeout issues                                               │
│                                                                 │
│  Best Practices:                                                │
│  ✓ Max 3-4 services in chain                                    │
│  ✓ Use async messaging for longer workflows                     │
│  ✓ Implement circuit breakers                                   │
│  ✓ Set appropriate timeouts                                     │
│  ✓ Consider Saga pattern instead                                │
│                                                                 │
│  Variation: Singleton Chain                                     │
│  ┌──────────┐     ┌──────────┐                                  │
│  │  Client  │────▶│  Single  │────▶ [Future Expansion]          │
│  │          │     │  Service │                                  │
│  └──────────┘     └──────────┘                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
![](20.png)
## Use in Interview
Explain when to use chaining vs async messaging. Discuss timeout handling.