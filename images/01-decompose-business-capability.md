# Decompose by Business Capability Diagram

## Description
This diagram shows an e-commerce application decomposed into microservices based on business capabilities.

## Visual Structure
```
┌─────────────────────────────────────────────────────────┐
│                    E-COMMERCE APPLICATION               │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │   User       │  │    Order     │  │  Inventory   │   │
│  │ Management   │  │ Management   │  │   Service    │   │
│  │              │  │              │  │              │   │
│  │ • Register   │  │ • Create     │  │ • Check Stock│   │
│  │ • Login      │  │ • Track      │  │ • Update     │   │
│  │ • Profile    │  │ • Cancel     │  │ • Reserve    │   │
│  └──────────────┘  └──────────────┘  └──────────────┘   │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │   Payment    │  │   Shipping   │  │ Notification │   │
│  │   Service    │  │   Service    │  │   Service    │   │
│  │              │  │              │  │              │   │
│  │ • Process    │  │ • Calculate  │  │ • Email      │   │
│  │ • Refund     │  │ • Track      │  │ • SMS        │   │
│  │ • Validate   │  │ • Deliver    │  │ • Push       │   │
│  └──────────────┘  └──────────────┘  └──────────────┘   │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │    Product   │  │    Search    │  │  Analytics   │   │
│  │   Catalog    │  │   Service    │  │   Service    │   │
│  │              │  │              │  │              │   │
│  │ • List       │  │ • Index      │  │ • Reports    │   │
│  │ • Categories │  │ • Query      │  │ • Insights   │   │
│  │ • Details    │  │ • Suggest    │  │ • Trends     │   │
│  └──────────────┘  └──────────────┘  └──────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## Key Points
- Each service represents a business capability
- Services are loosely coupled
- Independent deployment
- Technology agnostic (could be different languages/frameworks)

![](1.png)

## Use in Interview
Explain how you identified business capabilities through domain analysis and user journey mapping.