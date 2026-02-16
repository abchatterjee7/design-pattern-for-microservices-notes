# Health Check Pattern

## Description
Service health monitoring for load balancers and orchestrators.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                      HEALTH CHECK PATTERN                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Kubernetes Health Checks:                                      │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                      POD                                  │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │                 CONTAINER                           │  │  │
│  │  │                                                     │  │  │
│  │  │  ┌──────────────────────────────────────────────┐   │  │  │
│  │  │  │            HEALTH CHECK ENDPOINTS            │   │  │  │
│  │  │  │                                              │   │  │  │
│  │  │  │  Liveness Probe (/health/live)               │   │  │  │
│  │  │  │  ├── Is the application running?             │   │  │  │
│  │  │  │  ├── HTTP GET /health/live                   │   │  │  │
│  │  │  │  ├── If FAILS: Restart container             │   │  │  │
│  │  │  │  └── Used by: Kubernetes                     │   │  │  │
│  │  │  │                                              │   │  │  │
│  │  │  │  Readiness Probe (/health/ready)             │   │  │  │
│  │  │  │  ├── Is the application ready for traffic?   │   │  │  │
│  │  │  │  ├── HTTP GET /health/ready                  │   │  │  │
│  │  │  │  ├── Checks: DB connection, cache, ext svcs  │   │  │  │
│  │  │  │  ├── If FAILS: Remove from load balancer     │   │  │  │
│  │  │  │  └── Used by: Kubernetes, Load Balancer      │   │  │  │
│  │  │  │                                              │   │  │  │
│  │  │  │  Startup Probe (/health/startup)             │   │  │  │
│  │  │  │  ├── Has the application started?            │   │  │  │
│  │  │  │  ├── For slow-starting containers            │   │  │  │
│  │  │  │  └── Disables liveness/readiness temporarily │   │  │  │
│  │  │  │                                              │   │  │  │
│  │  │  └──────────────────────────────────────────────┘   │  │  │
│  │  │                                                     │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Example Response from /health:                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  {                                                        │  │
│  │    "status": "UP",                                        │  │
│  │    "checks": {                                            │  │
│  │      "diskSpace": {                                       │  │
│  │        "status": "UP",                                    │  │
│  │        "details": {                                       │  │
│  │          "total": 1000000000,                             │  │
│  │          "free": 500000000,                               │  │
│  │          "threshold": 10000000                            │  │
│  │        }                                                  │  │
│  │      },                                                   │  │
│  │      "database": {                                        │  │
│  │        "status": "UP",                                    │  │
│  │        "details": {                                       │  │
│  │          "database": "PostgreSQL",                        │  │
│  │          "validationQuery": "SELECT 1",                   │  │
│  │          "responseTime": "5ms"                            │  │
│  │        }                                                  │  │
│  │      },                                                   │  │
│  │      "redis": {                                           │  │
│  │        "status": "UP"                                     │  │
│  │      },                                                   │  │
│  │      "externalService": {                                 │  │
│  │        "status": "DOWN",                                  │  │
│  │        "details": {                                       │  │
│  │          "error": "Connection timeout"                    │  │
│  │        }                                                  │  │
│  │      }                                                    │  │
│  │    }                                                      │  │
│  │  }                                                        │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Tools:                                                         │
│  • Spring Boot Actuator (/actuator/health)                      │
│  • Kubernetes Probes                                            │
│  • Consul Health Checks                                         │
│  • AWS ELB Health Checks                                        │
│                                                                 │
│  Best Practices:                                                │
│  ✓ Include dependencies (DB, cache, external services)          │
│  ✓ Keep health checks lightweight                               │
│  ✓ Use appropriate timeouts                                     │
│  ✓ Cache health check results briefly                           │
│  ✓ Differentiate liveness vs readiness                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
![](images/14.png)
## Use in Interview
Explain the difference between liveness and readiness probes.