# Service Discovery Pattern

## Description
Dynamic service location and load balancing.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                    SERVICE DISCOVERY PATTERN                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Problem: Services have dynamic IPs in containerized env        │
│                                                                 │
│  SOLUTION 1: CLIENT-SIDE DISCOVERY                              │
│                                                                 │
│  ┌──────────┐                                                   │
│  │  Client  │                                                   │
│  └────┬─────┘                                                   │
│       │ 1. Query Registry                                       │
│       │ "Where is order-service?"                               │
│       ▼                                                         │
│  ┌─────────────────────────────────────────┐                    │
│  │        SERVICE REGISTRY                 │                    │
│  │         (Eureka/Consul)                 │                    │
│  │  ┌─────────────────────────────────┐    │                    │
│  │  │ Service Registry Table          │    │                    │
│  │  ├─────────────┬────────┬─────────┤     │                    │
│  │  │ Service     │ IP     │ Status  │     │                    │
│  │  ├─────────────┼────────┼─────────┤     │                    │
│  │  │order-service│10.0.1.5│  UP     │     │                    │
│  │  │order-service│10.0.1.6│  UP     │     │                    │
│  │  │payment-svc  │10.0.2.3│  UP     │     │                    │
│  │  └─────────────┴────────┴─────────┘     │                    │
│  │                                         │                    │
│  │  Health Check: Every 30s                │                    │
│  │  Registration: On startup               │                    │
│  │  Deregistration: On shutdown            │                    │
│  └──────────────────┬──────────────────────┘                    │
│                     │ 2. Return Instances                       │
│                     │ [10.0.1.5, 10.0.1.6]                      │
│                     ▼                                           │
│  ┌──────────┐      ┌──────────┐      ┌──────────┐               │
│  │  Client  │──3──▶│  Load    │──4──▶│ Service  │               │
│  │          │Select│Balancer  │Route │ Instance │               │
│  └──────────┘      └──────────┘      └──────────┘               │
│                                                                 │
│  SOLUTION 2: SERVER-SIDE DISCOVERY                              │
│                                                                 │
│  ┌──────────┐                                                   │
│  │  Client  │                                                   │
│  └────┬─────┘                                                   │
│       │ Request to load balancer                                │
│       │ http://order-service/api/orders                         │
│       ▼                                                         │
│  ┌─────────────────────────────────────────┐                    │
│  │      LOAD BALANCER (AWS ALB/K8s)        │                    │
│  │            ┌──────────┐                 │                    │
│  │            │  Router  │                 │                    │
│  │            └────┬─────┘                 │                    │
│  │                 │                       │                    │
│  │  ┌──────────────┼────────────────┐      │                    │
│  │  │              │                │      │                    │
│  │  ▼              ▼                ▼      │                    │
│  │  ┌────────┐  ┌────────┐  ┌────────┐     │                    │
│  │  │Service │  │Service │  │Service │     │                    │
│  │  │Inst 1  │  │Inst 2  │  │Inst 3  │     │                    │
│  │  │10.0.1.5│  │10.0.1.6│  │10.0.1.7│     │                    │
│  │  └────────┘  └────────┘  └────────┘     │                    │
│  │                                         │                    │
│  │  LB queries registry internally         │                    │
│  └─────────────────────────────────────────┘                    │
│                                                                 │
│  SOLUTION 3: KUBERNETES DNS                                     │
│                                                                 │
│  ┌──────────┐                                                   │
│  │   Pod    │                                                   │
│  └────┬─────┘                                                   │
│       │ curl http://order-service:8080                          │
│       ▼                                                         │
│  ┌─────────────────────────────────────────┐                    │
│  │     KUBERNETES DNS (kube-dns)           │                    │
│  │  ┌─────────────────────────────────┐    │                    │
│  │  │ DNS Entry: order-service        │    │                    │
│  │  │ → ClusterIP: 10.96.123.45       │    │                    │
│  │  │ → Endpoints:                    │    │                    │
│  │  │   - 10.244.1.10:8080            │    │                    │
│  │  │   - 10.244.1.11:8080            │    │                    │
│  │  │   - 10.244.2.5:8080             │    │                    │
│  │  └─────────────────────────────────┘    │                    │
│  └─────────────────────────────────────────┘                    │
│                                                                 │
│  Comparison:                                                    │
│  ┌─────────────────┬─────────────────┬─────────────────┐        │
│  │   Aspect        │ Client-Side     │ Server-Side     │        │
│  ├─────────────────┼─────────────────┼─────────────────┤        │
│  │Complexity       │ Higher          │ Lower           │        │
│  │Coupling         │ To registry     │ To LB           │        │
│  │Language support │ Client library  │ Any language    │        │
│  │Examples         │Eureka, Consul   │AWS ALB, K8s     │        │
│  └─────────────────┴─────────────────┴─────────────────┘        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
![](16.png)
## Use in Interview
Explain when to use each approach and benefits of service discovery.