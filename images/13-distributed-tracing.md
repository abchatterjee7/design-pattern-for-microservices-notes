# Distributed Tracing Pattern

## Description
End-to-end request tracking across multiple services.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                    DISTRIBUTED TRACING                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Request Flow with Trace Context:                               │
│                                                                 │
│  Client Request:                                                │
│  Headers: {                                                     │
│    "traceId": "abc123def456",                                   │
│    "spanId": "span001",                                         │
│    "parentSpanId": null                                         │
│  }                                                              │
│       │                                                         │
│       ▼                                                         │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                   API GATEWAY                             │  │
│  │  Span: gateway-receive (Duration: 5ms)                    │  │
│  │  Tags: http.method=GET, http.url=/api/orders/123          │  │
│  └───────────────────────────┬───────────────────────────────┘  │
│                              │                                  │
│                              │ Propagate Headers                │
│          ┌───────────────────┼───────────────────┐              │
│          │                   │                   │              │
│          ▼                   ▼                   ▼              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │
│  │ Order Svc    │    │ Payment Svc  │    │ Inventory Svc│       │
│  │ :8081        │    │ :8082        │    │ :8083        │       │
│  │              │    │              │    │              │       │
│  │ Span:        │    │ Span:        │    │ Span:        │       │
│  │ order-get    │    │ payment-auth │    │ stock-check  │       │
│  │ (20ms)       │    │ (15ms)       │    │ (10ms)       │       │
│  │              │    │              │    │              │       │
│  │ Parent:      │    │ Parent:      │    │ Parent:      │       │
│  │ gateway      │    │ order        │    │ order        │       │
│  └──────────────┘    └──────────────┘    └──────────────┘       │
│          │                   │                   │              │
│          │    ┌──────────────┘                   │              │
│          │    │                                  │              │
│          ▼    ▼                                  ▼              │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    DATABASE LAYER                         │  │
│  │  Spans: db-query (2ms each)                               │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Trace Visualization in Zipkin/Jaeger:                          │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Trace: abc123def456 - GET /api/orders/123 (50ms)         │  │
│  │  ═══════════════════════════════════════════════════      │  │
│  │                                                           │  │
│  │  ├─ gateway-receive [0ms ─────────────── 5ms]             │  │
│  │  │                                                        │  │
│  │  ├─ order-get [5ms ──────────────────── 25ms]             │  │
│  │  │   ├─ db-query [8ms ──────── 10ms]                      │  │
│  │  │                                                        │  │
│  │  ├─ payment-auth [25ms ──────────────── 40ms] (async)     │  │
│  │  │                                                        │  │
│  │  └─ stock-check [10ms ───────────────── 20ms]             │  │
│  │      └─ db-query [12ms ────── 14ms]                       │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Components:                                                    │
│  • Trace: End-to-end request flow                               │
│  • Span: Single operation within trace                          │
│  • Span Context: Trace ID, Span ID, Parent Span ID              │
│  • Baggage: Additional context propagation                      │
│                                                                 │
│  Tools:                                                         │
│  • Zipkin, Jaeger, Tempo                                        │
│  • Spring Cloud Sleuth, OpenTelemetry                           │
│  • AWS X-Ray, Google Cloud Trace                                │
│                                                                 │
│  Benefits:                                                      │
│  ✓ Identify bottlenecks                                         │
│  ✓ Debug latency issues                                         │
│  ✓ Understand service dependencies                              │
│  ✓ Root cause analysis                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
![](13.png)
## Use in Interview
Explain the importance of context propagation and trace IDs in microservices.