# Blue-Green Deployment Pattern

## Description
Zero-downtime deployment using parallel environments.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                  BLUE-GREEN DEPLOYMENT                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Problem: Deployment downtime affects users                     │
│                                                                 │
│  Solution: Two identical production environments                │
│                                                                 │
│  PHASE 1: Green is Live, Blue is Idle                           │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │                      Load Balancer                        │  │
│  │                           │                               │  │
│  │              ┌────────────┴────────────┐                  │  │
│  │              │                         │                  │  │
│  │              ▼                         │                  │  │
│  │  ┌─────────────────────┐               │                  │  │
│  │  │      GREEN          │               │                  │  │
│  │  │   (ACTIVE/LIVE)     │               │                  │  │
│  │  │                     │               │                  │  │
│  │  │  Version: v1.0      │               │                  │  │
│  │  │  Status: ● LIVE     │               │                  │  │
│  │  │  Traffic: 100%      │               │                  │  │
│  │  │                     │               │                  │  │
│  │  │  ┌───────────┐      │               │                  │  │
│  │  │  │ Pod 1     │      │               │                  │  │
│  │  │  │ Pod 2     │      │               │                  │  │
│  │  │  │ Pod 3     │      │               │                  │  │
│  │  │  └───────────┘      │               │                  │  │
│  │  └─────────────────────┘               │                  │  │
│  │                                        │                  │  │
│  │  ┌─────────────────────┐               │                  │  │
│  │  │       BLUE          │               │                  │  │
│  │  │    (IDLE/STANDBY)   │               │                  │  │
│  │  │                     │               │                  │  │
│  │  │  Version: v1.1      │               │                  │  │
│  │  │  Status: ○ IDLE     │               │                  │  │
│  │  │  Traffic: 0%        │               │                  │  │
│  │  │                     │               │                  │  │
│  │  │  ┌───────────┐      │               │                  │  │
│  │  │  │ Pod 1     │      │               │                  │  │
│  │  │  │ Pod 2     │      │               │                  │  │
│  │  │  │ Pod 3     │      │               │                  │  │
│  │  │  └───────────┘      │               │                  │  │
│  │  └─────────────────────┘               │                  │  │
│  │                                                           │  │
│  │  Actions: Deploy v1.1 to Blue                             │  │
│  │           Run smoke tests on Blue                         │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  PHASE 2: Switch Traffic (Instant)                              │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │                      Load Balancer                        │  │
│  │                           │                               │  │
│  │                           │                               │  │
│  │                           ▼                               │  │
│  │  ┌─────────────────────┐                                  │  │
│  │  │      GREEN          │                                  │  │
│  │  │    (STANDBY)        │                                  │  │
│  │  │                     │                                  │  │
│  │  │  Version: v1.0      │                                  │  │
│  │  │  Status: ○ IDLE     │                                  │  │
│  │  │  Traffic: 0%        │                                  │  │
│  │  │                     │                                  │  │
│  │  │  [Keep for rollback]│                                  │  │
│  │  └─────────────────────┘                                  │  │
│  │                                                           │  │
│  │  ┌─────────────────────┐                                  │  │
│  │  │       BLUE          │                                  │  │
│  │  │    (ACTIVE/LIVE)    │                                  │  │
│  │  │                     │                                  │  │
│  │  │  Version: v1.1      │◄─────────────────────────────    │  │
│  │  │  Status: ● LIVE     │         Traffic: 100%            │  │
│  │  │  Traffic: 100%      │                                  │  │
│  │  │                     │                                  │  │
│  │  └─────────────────────┘                                  │  │
│  │                                                           │  │
│  │  ✓ Zero downtime deployment                               │  │
│  │  ✓ Instant rollback capability                            │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Variations:                                                    │
│  • Canary: Route 5% traffic to new version first                │
│  • A/B Testing: Route based on user segment                     │
│  • Feature Flags: Enable features gradually                     │
│                                                                 │
│  Tools:                                                         │
│  • Kubernetes: Services + Ingress                               │
│  • Spinnaker: Advanced deployment strategies                    │
│  • ArgoCD: GitOps-based deployments                             │
│  • Istio: Traffic management                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
![](18.png)
## Use in Interview
Explain zero-downtime deployment strategies and rollback procedures.