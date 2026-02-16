# Log Aggregation Pattern

## Description
Centralized collection and analysis of logs from all services.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                    LOG AGGREGATION PATTERN                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                     SERVICES LAYER                        │  │
│  │                                                           │  │
│  │  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐  │  │
│  │  │ Service 1 │ │ Service 2 │ │ Service 3 │ │ Service N │  │  │
│  │  │   :8081   │ │   :8082   │ │   :8083   │ │   :808N   │  │  │
│  │  └─────┬─────┘ └─────┬─────┘ └─────┬─────┘ └─────┬─────┘  │  │
│  │        │             │             │             │        │  │
│  │        │   Logs      │   Logs      │   Logs      │        │  │
│  └────────┼─────────────┼─────────────┼─────────────┼────────┘  │
│           │             │             │             │           │
│           └─────────────┴─────────────┴─────────────┘           │
│                         │                                       │
│                         ▼                                       │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    LOG AGENTS                            │   │
│  │              (Fluentd, Promtail, Filebeat)               │   │
│  │                                                          │   │
│  │  • Collect logs from stdout/files                        │   │
│  │  • Parse and enrich                                      │   │
│  │  • Add metadata (service, timestamp, traceId)            │   │
│  └───────────────────────────┬──────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    LOG STORAGE                           │   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │                                                          │   │
│  │    Option 1: ELK Stack             Option 2: PLG Stack   │   │
│  │    (Elasticsearch)                  (Loki)               │   │
│  │                                                          │   │
│  │    ┌─────────────┐                  ┌─────────────┐      │   │
│  │    │Logstash     │                  │   Loki      │      │   │
│  │    │  Parse      │                  │   Store     │      │   │
│  │    │  Filter     │                  │   Index     │      │   │
│  │    └──────┬──────┘                  └──────┬──────┘      │   │
│  │           │                                │             │   │
│  │           ▼                                │             │   │
│  │    ┌─────────────┐                         │             │   │
│  │    │Elasticsearch│◄────────────────────────┘             │   │
│  │    │  Index      │  (Both options lead here)             │   │
│  │    │  Search     │                                       │   │
│  │    └──────┬──────┘                                       │   │
│  │           │                                              │   │
│  └───────────┼──────────────────────────────────────────────┘   │
│              │                                                  │
│              ▼                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                  VISUALIZATION                           │   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │                                                          │   │
│  │    ┌─────────────┐              ┌─────────────┐          │   │
│  │    │   Kibana    │              │   Grafana   │          │   │
│  │    │             │              │             │          │   │
│  │    │ • Search    │              │ • Dashboards│          │   │
│  │    │ • Dashboards│              │ • Alerts    │          │   │
│  │    │ • Alerts    │              │ • Explore   │          │   │
│  │    └─────────────┘              └─────────────┘          │   │
│  │                                                          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Key Features:                                                  │
│  • Centralized log search                                       │
│  • Correlation with Trace IDs                                   │
│  • Structured logging (JSON)                                    │
│  • Log levels (ERROR, WARN, INFO, DEBUG)                        │
│  • Retention policies                                           │
│                                                                 │
│  Example Log Entry:                                             │
│  {                                                              │
│    "timestamp": "2024-01-15T10:30:00Z",                         │
│    "level": "ERROR",                                            │
│    "service": "order-service",                                  │
│    "traceId": "abc-123-xyz",                                    │
│    "message": "Payment failed",                                 │
│    "exception": "..."                                           │
│  }                                                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
![](images/11.png)
![](images/11a.png)
## Use in Interview
Explain the importance of distributed tracing IDs in logs for debugging.