# Client-Side UI Composition Diagram

## Description
This diagram illustrates Single Page Application (SPA) with micro-frontends composing data from multiple services.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│              CLIENT-SIDE UI COMPOSITION PATTERN                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    SINGLE PAGE APPLICATION                │  │
│  │                      (SPA - React/Angular)                │  │
│  ├───────────────────────────────────────────────────────────┤  │
│  │                                                           │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │              HEADER COMPONENT                       │  │  │
│  │  │  - Logo, Navigation, Search                         │  │  │
│  │  │  - Calls: Auth Service                              │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  │                                                           │  │
│  │  ┌──────────────┐  ┌──────────────────┐  ┌──────────────┐ │  │
│  │  │    USER      │  │    MAIN          │  │    CART      │ │  │
│  │  │   PROFILE    │  │    CONTENT       │  │   WIDGET     │ │  │
│  │  │              │  │                  │  │              │ │  │
│  │  │  [Avatar]    │  │  Product List    │  │  [3 items]   │ │  │
│  │  │  John Doe    │  │                  │  │  $250.00     │ │  │
│  │  │  Member      │  │  • Product A     │  │              │ │  │
│  │  │  since 2020  │  │  • Product B     │  │  Checkout    │ │  │
│  │  │              │  │  • Product C     │  │              │ │  │
│  │  │  Calls:      │  │                  │  │  Calls:      │ │  │
│  │  │  User Svc    │  │  Calls:          │  │  Cart Svc    │ │  │
│  │  │              │  │  Product Svc     │  │              │ │  │
│  │  └──────────────┘  └──────────────────┘  └──────────────┘ │  │
│  │                                                           │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │              RECOMMENDATIONS                        │  │  │
│  │  │  - Related Products                                 │  │  │
│  │  │  - Calls: Recommendation Service                    │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  │                                                           │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │              FOOTER COMPONENT                       │  │  │
│  │  │  - Static Content (No API call)                     │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Benefits:                                                      │
│  ✓ Each component independent                                   │
│  ✓ Can update individual sections                               │
│  ✓ Better performance (no full page reload)                     │
│  ✓ Parallel data fetching                                       │
│                                                                 │
│  Challenges:                                                    │
│  ⚠ Multiple API calls from client                               │
│  ⚠ Need to handle partial failures                              │
│  ⚠ Client-side complexity increases                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Key Points
- UI composed of multiple independent components
- Each component owns its data fetching
- Supports independent deployment of UI components
- Reduces backend coupling

![](6.png)

## Use in Interview
Explain how micro-frontends enable team autonomy and parallel development.