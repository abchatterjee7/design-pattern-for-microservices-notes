# Circuit Breaker Pattern

## Description
Fail-fast mechanism to prevent cascading failures.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                    CIRCUIT BREAKER PATTERN                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Problem: Downstream service failure causes cascade             │
│                                                                 │
│  Solution: Circuit Breaker Proxy                                │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Client Application                                       │  │
│  │                                                           │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │            CIRCUIT BREAKER PROXY                    │  │  │
│  │  │           (Resilience4j/Hystrix)                    │  │  │
│  │  │                                                     │  │  │
│  │  │  ┌───────────────┐    ┌───────────────┐             │  │  │
│  │  │  │  SUCCESS      │    │   FAILURE     │             │  │  │
│  │  │  │  Counter      │    │   Counter     │             │  │  │
│  │  │  │               │    │               │             │  │  │
│  │  │  │  Threshold:   │    │  Threshold:   │             │  │  │
│  │  │  │  50% to OPEN  │    │  50% to OPEN  │             │  │  │
│  │  │  └───────────────┘    └───────────────┘             │  │  │
│  │  │                                                     │  │  │
│  │  │  ┌─────────────────────────────────────────────┐    │  │  │
│  │  │  │           STATE MACHINE                     │    │  │  │
│  │  │  │                                             │    │  │  │
│  │  │  │   ┌──────────────────┐                      │    │  │  │
│  │  │  │   │    CLOSED        │                      │    │  │  │
│  │  │  │   │  ┌────────────┐  │                      │    │  │  │
│  │  │  │   │  │ Requests   │  │◄── Normal Operation  │    │  │  │
│  │  │  │   │  │ Pass thru  │  │    Everything OK     │    │  │  │
│  │  │  │   │  └────────────┘  │                      │    │  │  │
│  │  │  │   └────────┬─────────┘                      │    │  │  │
│  │  │  │            │ Failure Rate > 50%             │    │  │  │
│  │  │  │            ▼                                │    │  │  │
│  │  │  │   ┌──────────────────┐                      │    │  │  │
│  │  │  │   │     OPEN         │                      │    │  │  │
│  │  │  │   │  ┌────────────┐  │                      │    │  │  │
│  │  │  │   │  │ Requests   │  │◄── Fail Fast         │    │  │  │
│  │  │  │   │  │ Rejected   │  │    Return Fallback   │    │  │  │
│  │  │  │   │  └────────────┘  │                      │    │  │  │
│  │  │  │   └────────┬─────────┘                      │    │  │  │
│  │  │  │            │ After Timeout (30s)            │    │  │  │
│  │  │  │            ▼                                │    │  │  │
│  │  │  │   ┌──────────────────┐                      │    │  │  │
│  │  │  │   │   HALF_OPEN      │                      │    │  │  │
│  │  │  │   │  ┌────────────┐  │                      │    │  │  │
│  │  │  │   │  │ Limited    │  │◄── Test Requests     │    │  │  │
│  │  │  │   │  │ Requests   │  │    Check if recovered│    │  │  │
│  │  │  │   │  └────────────┘  │                      │    │  │  │
│  │  │  │   └────────┬─────────┘                      │    │  │  │
│  │  │  │            │                                │    │  │  │
│  │  │  │   Success ─┴─▶ CLOSED                       │    │  │  │
│  │  │  │   Failure ───▶ OPEN                         │    │  │  │
│  │  │  │                                             │    │  │  │
│  │  │  └─────────────────────────────────────────────┘    │  │  │
│  │  │                                                     │  │  │
│  │  └────────────────────────┬────────────────────────────┘  │  │
│  │                           │                               │  │
│  └───────────────────────────┼───────────────────────────────┘  │
│                              │                                  │
│                   Request    │   Circuit Open: Fallback         │
│                   Passed     │   ┌──────────────────┐           │
│                   Thru       └──▶│ Return cached    │           │
│                                  │ value or default │           │
│                                  └──────────────────┘           │
│                              │                                  │
│                              ▼                                  │
│                       ┌──────────────┐                          │
│                       │Downstream Svc│                          │
│                       │ (Potentially │                          │
│                       │   Down)      │                          │
│                       └──────────────┘                          │
│                                                                 │
│  Configuration (Resilience4j):                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  circuitbreaker:                                          │  │
│  │    instances:                                             │  │
│  │      paymentService:                                      │  │
│  │        failureRateThreshold: 50                           │  │
│  │        waitDurationInOpenState: 30s                       │  │
│  │        permittedNumberOfCallsInHalfOpenState: 3           │  │
│  │        slidingWindowSize: 10                              │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
![](17.jpg)
## Use in Interview
Explain the three states and configuration parameters. Discuss fallback strategies.