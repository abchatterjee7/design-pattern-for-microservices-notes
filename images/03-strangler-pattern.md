# Strangler Pattern Diagram

## Description
This diagram shows the incremental migration from monolith to microservices using the Strangler pattern.

## Visual Structure - Phase 1: Initial State
```
┌────────────────────────────────────────────────────────────┐
│                   PHASE 1: MONOLITH ONLY                   │
├────────────────────────────────────────────────────────────┤
│                                                            │
│     ┌─────────────────────────────────────────────────┐    │
│     │                  MONOLITH                       │    │
│     │  ┌─────────┬─────────┬─────────┬─────────┐      │    │
│     │  │  User   │  Order  │ Payment │Inventory│      │    │
│     │  │ Mgmt    │ Mgmt    │ Proc    │ Mgmt    │      │    │
│     │  └─────────┴─────────┴─────────┴─────────┘      │    │
│     │                                                 │    │
│     │  Single Database: MySQL                         │    │
│     │  Single Codebase                                │    │
│     └─────────────────────────────────────────────────┘    │
│                          │                                 │
│                          ▼                                 │
│                      Clients                               │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

## Visual Structure - Phase 2: Migration in Progress
```
┌────────────────────────────────────────────────────────────┐
│               PHASE 2: PARTIAL MIGRATION                   │
├────────────────────────────────────────────────────────────┤
│                                                            │
│                      API Gateway                           │
│                          │                                 │
│              ┌───────────┴───────────┐                     │
│              │                       │                     │
│              ▼                       ▼                     │
│     ┌──────────────┐        ┌──────────────────────────┐   │
│     │ NEW SERVICE  │        │       MONOLITH           │   │
│     │              │        │  ┌─────────┬─────────┐   │   │
│     │ User Service │        │  │  Order  │ Payment │   │   │
│     │              │        │  │ Mgmt    │ Proc    │   │   │
│     │ Own Database │        │  └─────────┴─────────┘   │   │
│     └──────────────┘        │                          │   │
│                             │  Remaining Modules       │   │
│                             └──────────────────────────┘   │
│                                                            │
│     Strangler Vine: User Mgmt extracted                    │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

## Visual Structure - Phase 3: Complete Migration
```
┌───────────────────────────────────────────────────────────┐
│              PHASE 3: FULLY MIGRATED                      │
├───────────────────────────────────────────────────────────┤
│                                                           │
│                      API Gateway                          │
│                          │                                │
│     ┌──────────┬─────────┼──────────┬──────────┐          │
│     │          │         │          │          │          │
│     ▼          ▼         ▼          ▼          ▼          │
│  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐        │
│  │ User  │ │ Order │ │Payment│ │Invntry│ │Product│        │
│  │ Svc   │ │ Svc   │ │ Svc   │ │ Svc   │ │ Svc   │        │
│  └───┬───┘ └───┬───┘ └───┬───┘ └───┬───┘ └───┬───┘        │
│      │         │         │         │         │            │
│      ▼         ▼         ▼         ▼         ▼            │
│  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐        │
│  │UserDB │ │OrderDB│ │PayDB  │ │InvDB  │ │ProdDB │        │
│  └───────┘ └───────┘ └───────┘ └───────┘ └───────┘        │
│                                                           │
│  [MONOLITH DECOMMISSIONED] ✓                              │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

## Key Points
- Incremental migration reduces risk
- Allows gradual testing and validation
- API Gateway routes traffic appropriately
- Old and new systems coexist during transition

![](3.png)

## Use in Interview
Explain how you'd migrate a legacy system without big-bang deployment and downtime.