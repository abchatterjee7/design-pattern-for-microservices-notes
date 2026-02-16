# Shared Database Pattern (Anti-pattern)

## Description
Multiple services sharing a single database (use with caution).

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│              SHARED DATABASE PATTERN (ANTI-PATTERN)             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ⚠️  USE ONLY FOR BROWN-FIELD MIGRATION - MAX 2-3 SERVICES      │
│                                                                 │
│       ┌─────────────────────────────────────────┐               │
│       │           SHARED DATABASE               │               │
│       │         (Legacy Database)               │               │
│       │  ┌─────────────────────────────────┐    │               │
│       │  │  users  │ orders │ payments │ ...   │                │
│       │  └─────────────────────────────────┘    │               │
│       │                                         │               │
│       │  Technology: MySQL/PostgreSQL           │               │
│       └──────────────────┬──────────────────────┘               │
│                          │                                      │
│         ┌────────────────┼────────────────┐                     │
│         │                │                │                     │
│         ▼                ▼                ▼                     │
│  ┌───────────────┐ ┌──────────────┐ ┌──────────────┐            │
│  │ Order Svc     │ │  User Svc    │ │ Payment Svc  │            │
│  │               │ │              │ │              │            │
│  │  Tables:      │ │  Tables:     │ │  Tables:     │            │
│  │  • orders     │ │  • users     │ │  • payments  │            │
│  │  • order_items│ │  • profiles  │ │  • refunds   │            │
│  │               │ │              │ │              │            │
│  │  Can access   │ │  Can access  │ │  Can access  │            │
│  │  user data!   │ │  order data! │ │  all data!   │            │
│  └───────────────┘ └──────────────┘ └──────────────┘            │
│                                                                 │
│  DANGER ZONE:                                                   │
│  ✗ Tight coupling between services                              │
│  ✗ Changes in one service affect others                         │
│  ✗ Hard to scale independently                                  │
│  ✗ Schema changes become complex                                │
│  ✗ Data ownership unclear                                       │
│                                                                 │
│  When to Use:                                                   │
│  • Migrating from monolith (temporary)                          │
│  • Brown-field applications                                     │
│  • Gradual decomposition strategy                               │
│                                                                 │
│  Migration Strategy:                                            │
│  1. Identify service boundaries                                 │
│  2. Create separate databases                                   │
│  3. Use Strangler pattern to migrate                            │
│  4. Synchronize data temporarily                                │
│  5. Eventually decommission shared DB                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

![](8.png)

## Use in Interview
Explain why this is an anti-pattern and how to migrate away from it.