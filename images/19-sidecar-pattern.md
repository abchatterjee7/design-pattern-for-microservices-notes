# Sidecar Pattern

## Description
Separate process handling cross-cutting concerns alongside main application.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                       SIDECAR PATTERN                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  WITHOUT SIDECAR:                                               │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                  MONOLITHIC APP                           │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │              Application Code                       │  │  │
│  │  │                                                     │  │  │
│  │  │  Business Logic (20%)                               │  │  │
│  │  │                                                     │  │  │
│  │  │  + Logging (10%)                                    │  │  │
│  │  │  + Monitoring (10%)                                 │  │  │
│  │  │  + Security/Auth (10%)                              │  │  │
│  │  │  + Circuit Breaker (10%)                            │  │  │
│  │  │  + Service Discovery (10%)                          │  │  │
│  │  │  + Load Balancing (10%)                             │  │  │
│  │  │  + Config Management (10%)                          │  │  │
│  │  │  + Retry Logic (10%)                                │  │  │
│  │  │                                                     │  │  │
│  │  │  Total: Complex, Hard to maintain                   │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  WITH SIDECAR (Service Mesh):                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    POD (Kubernetes)                       │  │
│  │  ┌───────────────────────┐  ┌───────────────────────┐     │  │
│  │  │   MAIN CONTAINER      │  │    SIDECAR CONTAINER  │     │  │
│  │  │                       │  │                       │     │  │
│  │  │   Application Code    │  │    Envoy Proxy        │     │  │
│  │  │   (Business Logic)    │  │                       │     │  │
│  │  │                       │  │  Handles:             │     │  │
│  │  │   100% Focus on       │  │  • Service Discovery  │     │  │
│  │  │   Business Value      │  │  • Load Balancing     │     │  │
│  │  │                       │  │  • TLS/Security       │     │  │
│  │  │   Traffic:            │  │  • Circuit Breaking   │     │  │
│  │  │   localhost:8080      │  │  • Retry/Timeout      │     │  │
│  │  │        ▲              │  │  • Observability      │     │  │
│  │  │        │              │  │  • Traffic Splitting  │     │  │
│  │  │        └──────────────┼──│                       │     │  │
│  │  │                       │  │   Traffic:            │     │  │
│  │  └───────────────────────┘  │   :15001 (inbound)    │     │  │
│  │                             │   :15003 (outbound)   │     │  │
│  │                             └───────────────────────┘     │  │
│  │  ┌──────────────────────────────────────────────────────┐ │  │
│  │  │                 Shared Volume (Optional)             │ │  │
│  │  │  • Shared configuration                              │ │  │
│  │  │  • Log files                                         │ │  │
│  │  └──────────────────────────────────────────────────────┘ │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Service Mesh Architecture (Istio):                             │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │                   CONTROL PLANE (Istiod)                  │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │  • Configuration Management                         │  │  │
│  │  │  • Certificate Management (mTLS)                    │  │  │
│  │  │  • Policy Enforcement                               │  │  │
│  │  │  • Telemetry Collection                             │  │  │
│  │  └──────────────────────┬──────────────────────────────┘  │  │
│  │                         │                                 │  │
│  │                         │ xDS API (Envoy Discovery)       │  │
│  │                         ▼                                 │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │                  DATA PLANE                         │  │  │
│  │  │                                                     │  │  │
│  │  │  ┌───────────────┐      ┌───────────────┐           │  │  │
│  │  │  │ Service A Pod │◄────►│ Service B Pod │           │  │  │
│  │  │  │ ┌───┐  ┌───┐  │      │ ┌───┐  ┌───┐  │           │  │  │
│  │  │  │ │App│  │Env│  │      │ │App│  │Env│  │           │  │  │
│  │  │  │ └───┘  │oy │  │      │ └───┘  │oy │  │           │  │  │
│  │  │  │        └───┘  │      │        └───┘  │           │  │  │
│  │  │  └───────────────┘      └───────────────┘           │  │  │
│  │  │                                                     │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Benefits:                                                      │
│  ✓ Language agnostic (works with any tech stack)                │
│  ✓ Zero code changes to application                             │
│  ✓ Centralized control and observability                        │
│  ✓ Consistent security policies                                 │
│                                                                 │
│  Trade-offs:                                                    │
│  ⚠ Additional resource overhead                                 │
│  ⚠ Increased latency (extra hop)                                │
│  ⚠ Complexity of service mesh                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
![](19.jpg)
## Use in Interview
Explain benefits of separating infrastructure concerns from business logic.