# Database per Service Pattern

## Description
Each microservice has its own private database.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                    DATABASE PER SERVICE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                      SERVICE TIER                         │  │
│  ├───────────────────────────────────────────────────────────┤  │
│  │                                                           │  │
│  │   ┌───────────┐    ┌───────────┐    ┌───────────┐         │  │
│  │   │  Order    │    │  Payment  │    │ Inventory │         │  │
│  │   │  Service  │    │  Service  │    │  Service  │         │  │
│  │   │  :8081    │    │  :8082    │    │  :8083    │         │  │
│  │   └─────┬─────┘    └─────┬─────┘    └─────┬─────┘         │  │
│  │         │                │                │               │  │
│  │         │    API ONLY    │    API ONLY    │    API ONLY   │  │
│  │         │    (No Direct  │    (No Direct  │    (No Direct │  │
│  │         │     DB Access) │     DB Access) │     DB Access)│  │
│  │         │                │                │               │  │
│  └─────────┼────────────────┼────────────────┼───────────────┘  │
│            │                │                │                  │
│  ┌─────────┼────────────────┼────────────────┼───────────────┐  │
│  │         ▼                ▼                ▼               │  │
│  │                    DATABASE TIER                          │  │
│  │                                                           │  │
│  │   ┌───────────┐    ┌───────────┐    ┌───────────┐         │  │
│  │   │  Order    │    │  Payment  │    │ Inventory │         │  │
│  │   │   DB      │    │    DB     │    │    DB     │         │  │
│  │   │ (MySQL)   │    │ (Postgre) │    │ (MongoDB) │         │  │
│  │   │           │    │           │    │           │         │  │
│  │   │ Private   │    │ Private   │    │ Private   │         │  │
│  │   │ Schema    │    │ Schema    │    │ Schema    │         │  │
│  │   └───────────┘    └───────────┘    └───────────┘         │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Key Principles:                                                │
│  ✓ Database is private to service                               │
│  ✓ Access only via service API                                  │
│  ✓ Different services can use different database technologies   │
│  ✓ Services are loosely coupled                                 │
│                                                                 │
│  Implementation Options:                                        │
│  • Private Tables per Service (shared schema)                   │
│  • Schema per Service (same database)                           │
│  • Database Server per Service (complete isolation)             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Benefits
- Technology diversity (polyglot persistence)
- Loose coupling between services
- Independent scaling
- Failure isolation

## Challenges
- Data consistency across services
- Joining data requires API calls
- Transaction management (use Saga pattern)

![](7.jpg)

## Use in Interview
Explain trade-offs and when to use shared database vs separate databases.