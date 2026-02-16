# Design Patterns for Microservices - Complete Interview Guide

> **Version:** 2024-2025 Edition | **Last Updated:** February 2026  
> **Target Audience:** Software Engineers, Architects, DevOps Engineers preparing for technical interviews
> <br/>**Initially Posted On:** https://medium.com/@abchatterjee7/design-patterns-for-microservices-e40b0d51e213

---

## 📑 Table of Contents

1. [Introduction to Microservices](#introduction-to-microservices)
2. [Advantages & Disadvantages](#advantages--disadvantages)
3. [Decomposition Patterns](#decomposition-patterns)
4. [Integration Patterns](#integration-patterns)
5. [Database Patterns](#database-patterns)
6. [Observability Patterns](#observability-patterns)
7. [Cross-Cutting Concern Patterns](#cross-cutting-concern-patterns)
8. [Other Important Patterns](#other-important-patterns)
9. [Latest Trends (2024-2025)](#latest-trends-2024-2025)
10. [Interview Preparation Tips](#interview-preparation-tips)
11. [Quick Reference Cheat Sheet](#quick-reference-cheat-sheet)

---

## Introduction to Microservices

### What is a Design Pattern?

A **Design Pattern** is a general reusable solution to a commonly occurring problem within a given context in software design. It provides a template or guideline for structuring code to solve a particular problem efficiently. Design patterns are not specific implementations or algorithms; rather, they are higher-level concepts that can be applied to various situations.


![MindMap](./images/MindMap.png)

### What are Microservices?

**Microservices** — also known as the microservice architecture — is an architectural style that structures an application as a collection of services that are:

- **Highly maintainable and testable**
- **Loosely coupled**
- **Independently deployable**
- **Organized around business capabilities**

Microservice architecture is a variant of the service-oriented architecture (SOA) structural style. While SOA was coarse-grained and monolithic, microservices architecture services are **fine-grained** and protocols are **lightweight**.

> 💡 **Microservices Philosophy:** "Do one thing and do it well"

### Quote from Martin Fowler

> "Almost all the successful microservices stories have started with a monolith that got too big and was broken up" — **Martin Fowler** (Father of Microservices)

![Img](./images/img.png)

---

## Advantages & Disadvantages

### ✅ Advantages of Microservices

| # | Advantage | Description |
|---|-----------|-------------|
| a | **Fine Granularity** | Start business with minimal organic requirement, later develop according to market needs |
| b | **Point Agility & Scalability** | Scale individual services; vertical & horizontal scaling of technologies (e.g., scale multiple MongoDBs horizontally) |
| c | **Availability & Resiliency** | Multiple instances available; K8s auto-fixes downtime; Resilience4j monitoring ensures 100% availability |
| d | **Specialized** | Single responsibility business function; domain experts can develop modules; increased accountability |
| e | **Independent, Autonomous** | Loosely coupled, easy to modify/upgrade/test |
| f | **Decentralized Governance** | No dependency on one main class; reduces single point of failure |
| g | **Failure Isolation** | Memory leaks in one component don't affect entire application (unlike monoliths) |
| h | **Auto-Provisioning** | Manages load automatically using API gateway & Load-balancer |
| i | **Technology-Agnostic** | Use multiple languages, DBs, protocols, libraries in same project (Python vs Java, HTTP/1.1 vs HTTP/2, RabbitMQ vs Kafka) |
| j | **API Oriented Outsourcing** | Outsource best services to others |
| k | **Continuous Delivery** | CI/CD pipeline enables fast build & deploy |
| l | **IDE Performance** | Unlike monoliths, IDEs don't get slow due to huge project load |

### ❌ Disadvantages of Microservices

| # | Disadvantage | Description |
|---|--------------|-------------|
| a | **Complex Management** | Distributed system complexity; may require team restructuring |
| b | **Constant Monitoring** | Compulsory due to numerous services; difficult to manage large systems |
| c | **Communication Failures** | Higher chance of failure during inter-service communication |
| d | **Complex Testing** | Testing over distributed environment is challenging |
| e | **Cross-Skill Requirements** | Need to solve network latency, load balancing; requires cross-skill developers |

---

## Decomposition Patterns

### 1. Decompose by Business Capability

#### Problem
Microservices is all about making services loosely coupled, applying the single responsibility principle. However, breaking an application into smaller pieces has to be done logically. **How do we decompose an application into small services?**

#### Solution
One strategy is to **decompose by business capability**. A business capability is what a business does to generate value. The set of capabilities depends on the business type.

**Example - Insurance Company:**
- Sales
- Marketing
- Underwriting
- Claims Processing
- Billing
- Compliance

Each business capability can be thought of as a service, but business-oriented rather than technical.

#### Example: E-commerce Decomposition
```
┌─────────────────────────────────────────────────────────────┐
│                     E-COMMERCE APPLICATION                  │
├─────────────────────────────────────────────────────────────┤
│  User Management  │  Order Management  │  Inventory Service │
├─────────────────────────────────────────────────────────────┤
│  Payment Service  │  Shipping Service  │  Notification      │
├─────────────────────────────────────────────────────────────┤
│  Product Catalog  │  Search Service    │  Analytics         │
└─────────────────────────────────────────────────────────────┘
```

![](images/1.png)

---

### 2. Decompose by Sub-domain

#### Problem
Decomposing using business capabilities is a good start, but you'll encounter **"God Classes"** that are common among multiple services. For example, the `Order` class is used in:
- Order Management
- Order Taking
- Order Delivery

**How do we decompose them?**

#### Solution
**Domain-Driven Design (DDD)** comes to the rescue. It uses:
- **Sub-domains**
- **Bounded Contexts**

DDD breaks the whole domain model into sub-domains. Each sub-domain has a model, and the scope of that model is called the **bounded context**. Each microservice is developed around the bounded context.

#### DDD Concepts
```
┌──────────────────────────────────────────────────────────┐
│                  DOMAIN-DRIVEN DESIGN                    │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ┌────────────────┐       ┌─────────────────┐            │
│  │  Sub-Domain    │ ───▶  │ Bounded Context │            │
│  │  (Core Domain) │       │   (Service)     │            │
│  └────────────────┘       └─────────────────┘            │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │                    MICROSERVICE                    │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐          │  │
│  │  │ Entities │  │Value Obj │  │Aggregates│          │  │
│  │  └──────────┘  └──────────┘  └──────────┘          │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐          │  │
│  │  │ Repos    │  │ Services │  │   DTOs   │          │  │
│  │  └──────────┘  └──────────┘  └──────────┘          │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

> ⚠️ **Note:** Identifying sub-domains is not easy. It requires understanding the business and analyzing organizational structure.

![](images/2.png)
---

### 3. Strangler Pattern

#### Problem
Previous patterns were for **green-field** applications. But 80% of work is with **brown-field** applications — big, monolithic apps. Breaking them into smaller pieces while live is challenging.

#### Solution
The **Strangler pattern** is based on an analogy to a vine that strangles a tree it's wrapped around.

**How it works:**
1. Works well with web applications
2. For each URI call, break service into different domains
3. Host as separate services
4. Do it one domain at a time
5. Two applications live side by side in same URI space
6. New refactored application "strangles" the original
7. Eventually shut off the monolithic application

#### Strangler Pattern Flow
```
Phase 1: Identify              Phase 2: Implement New
┌────────────────┐             ┌─────────────────────┐
│   Monolith     │             │  ┌──────────────┐   │
│ ┌────────────┐ │             │  │ New Service  │   │
│ │ Feature A  │ │◄────────────│  │ (Service X)  │   │
│ ├────────────┤ │   Route     │  └──────────────┘   │
│ │ Feature B  │ │             │        ▲            │
│ ├────────────┤ │             └────────┼────────────┘
│ │ Feature C  │ │                      │
│ └────────────┘ │              Traffic routed to
└────────────────┘              new service for Feature A

Phase 3: Complete Migration
┌──────────────────────────────────────────────────┐
│  ┌─────────┐  ┌─────────┐  ┌─────────┐           │
│  │Service A│  │Service B│  │Service C│           │
│  │(Former  │  │(Former  │  │(Former  │           │
│  │Monolith │  │Monolith │  │Monolith │           │
│  │Feature) │  │Feature) │  │Feature) │           │
│  └─────────┘  └─────────┘  └─────────┘           │
│                                                  │
│           [MONOLITH SHUT DOWN]                   │
└──────────────────────────────────────────────────┘
```
![](images/3.png)
---

## Integration Patterns

### 4. API Gateway Pattern

#### Problem
When breaking applications into microservices:
- How to call multiple microservices abstracting producer information?
- Different channels (desktop, mobile, tablets) need different data
- Different consumers need different response formats
- How to handle different protocols?

#### Solution
An **API Gateway** is the single point of entry for any microservices call.

**Capabilities:**
- ✅ Acts as proxy service to route requests
- ✅ Fans out requests to multiple services and aggregates results
- ✅ Creates fine-grained APIs for each client type
- ✅ Converts protocols (AMQP ↔ HTTP)
- ✅ Offloads authentication/authorization

#### API Gateway Architecture
```
                        ┌─────────────────┐
                        │   API Gateway   │
                        │                 │
                        │ ┌─────────────┐ │
      Mobile ───────────┤ │   Routing   │ │
                        │ └─────────────┘ │
                        │ ┌─────────────┐ │
      Desktop ──────────┤ │   Auth/     │ │
                        │ │   AuthZ     │ │
                        │ └─────────────┘ │
                        │ ┌─────────────┐ │
      Tablet ───────────┤ │   Rate      │ │
                        │ │   Limiting  │ │
                        │ └─────────────┘ │
                        └────────┬────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
        ┌─────▼─────┐      ┌─────▼─────┐      ┌─────▼─────┐
        │Service A  │      │Service B  │      │Service C  │
        └───────────┘      └───────────┘      └───────────┘
```

> 💡 **Note:** Also supports **Canary Deployment** (partial load) and **Blue/Green Deployment** via Load Balancer.

![](images/4.png)
---

### 5. Aggregator Pattern

#### Problem
When breaking functionality into smaller pieces, how to collaborate data returned by each service? This responsibility cannot be left with the consumer.

#### Solution
The **Aggregator pattern** aggregates data from different services and sends final response to consumer.

**Two Approaches:**

1. **Composite Microservice:** Makes calls to all required microservices, consolidates and transforms data
2. **API Gateway:** Partitions request to multiple microservices and aggregates data

#### Recommendation
- Use **composite microservice** if business logic needs to be applied
- Use **API Gateway** for simple aggregation

#### Aggregator Pattern Flow
```
┌──────────────────────────────────────────────────────────────┐
│                       AGGREGATOR PATTERN                     │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│    Client ──────▶ Aggregator (Composite Service)             │
│                      │                                       │
│         ┌────────────┼────────────┐                          │
│         ▼            ▼            ▼                          │
│    ┌────────┐   ┌────────┐   ┌────────┐                      │
│    │User Svc│   │Order   │   │Product │                      │
│    │        │   │Svc     │   │Svc     │                      │
│    └────────┘   └────────┘   └────────┘                      │
│         │            │            │                          │
│         └────────────┼────────────┘                          │
│                      ▼                                       │
│              [Consolidate Data]                              │
│                      │                                       │
│                      ▼                                       │
│                  Response                                    │
│                 (to Client)                                  │
└──────────────────────────────────────────────────────────────┘
```
![](images/5.png)
---

### 6. Client-Side UI Composition Pattern

#### Problem
When services are developed by decomposing business capabilities, UI needs to pull data from several microservices. In monolithic world, one call retrieved all data.

#### Solution
Design UI as a **skeleton** with multiple sections/regions. Each section makes a call to individual backend microservice.

**Implementation:**
- **Single Page Applications (SPA)** using Angular, ReactJS
- Each component fetches its own data
- Refresh specific regions instead of whole page

#### SPA Architecture
```
┌────────────────────────────────────────────────────────────┐
│                    SINGLE PAGE APPLICATION                 │
├────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Header     │  │  User Info   │  │   Cart       │      │
│  │  Component   │  │  Component   │  │  Component   │      │
│  │              │  │              │  │              │      │
│  │ Calls:       │  │ Calls:       │  │ Calls:       │      │
│  │ Auth Service │  │ User Service │  │ Cart Service │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
├────────────────────────────────────────────────────────────┤
│  ┌────────────────────────────────────────────────────┐    │
│  │              Product List Component                │    │
│  │                  (Main Content)                    │    │
│  │              Calls: Product Service                │    │
│  └────────────────────────────────────────────────────┘    │
├────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Reviews     │  │   Related    │  │   Footer     │      │
│  │  Component   │  │   Products   │  │  Component   │      │
│  │              │  │  Component   │  │              │      │
│  │ Calls:       │  │ Calls:       │  │ Static       │      │
│  │Review Service│  │Product Svc   │  │              │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└────────────────────────────────────────────────────────────┘
```
![](images/6.png)
---

## Database Patterns

### 7. Database per Service

#### Problem
How to define database architecture for microservices?

**Concerns:**
1. Services must be loosely coupled (develop, deploy, scale independently)
2. Business transactions span multiple services
3. Some transactions need data from multiple services
4. Databases need replication and sharding for scale
5. Different services have different storage requirements

#### Solution
**One database per microservice** — private to that service only.

**Access Rules:**
- Accessed only by microservice API
- Cannot be accessed directly by other services

**Implementation Options:**
- Private-tables-per-service
- Schema-per-service
- Database-server-per-service

Each microservice should have a separate database ID for access control.

#### Database per Service Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                   DATABASE PER SERVICE                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐         ┌──────────────┐                  │
│  │   Service A  │         │   Service B  │                  │
│  │ ┌──────────┐ │         │ ┌──────────┐ │                  │
│  │ │   API    │ │         │ │   API    │ │                  │
│  │ └──────────┘ │         │ └──────────┘ │                  │
│  │      │       │         │      │       │                  │
│  │ ┌────▼──────┐│         │ ┌────▼──────┐│                  │
│  │ │Database A ││         │ │Database B ││                  │
│  │ │(Private)  ││         │ │(Private)  ││                  │
│  │ └───────────┘│         │ └───────────┘│                  │
│  └──────────────┘         └──────────────┘                  │
│                                                             │
│  ┌──────────────┐         ┌──────────────┐                  │
│  │   Service C  │         │   Service D  │                  │
│  │ ┌──────────┐ │         │ ┌──────────┐ │                  │
│  │ │   API    │ │         │ │   API    │ │                  │
│  │ └──────────┘ │         │ └──────────┘ │                  │
│  │      │       │         │      │       │                  │
│  │ ┌────▼──────┐│         │ ┌────▼──────┐│                  │
│  │ │Database C ││         │ │Database D ││                  │
│  │ │(Private)  ││         │ │(Private)  ││                  │
│  │ └───────────┘│         │ └───────────┘│                  │
│  └──────────────┘         └──────────────┘                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```
![](images/7.jpg)
---

### 8. Shared Database per Service

#### Problem
Database-per-service is ideal for green-field applications with DDD. But for monoliths breaking into microservices, denormalization is not easy.

#### Solution
**Shared database per service** — not ideal but practical for brown-field applications.

**Important Notes:**
- Considered an anti-pattern for green-field applications
- One database can align with 2-3 microservices maximum
- More than that makes scaling, autonomy, and independence challenging

#### Shared Database Pattern
```
┌─────────────────────────────────────────────────────────────┐
│                  SHARED DATABASE PATTERN                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                    ┌──────────────────┐                     │
│                    │  Shared Database │                     │
│                    │    (Legacy)      │                     │
│                    └────────┬─────────┘                     │
│                             │                               │
│           ┌─────────────────┼─────────────────┐             │
│           │                 │                 │             │
│    ┌──────▼──────┐   ┌──────▼──────┐   ┌──────▼──────┐      │
│    │  Service A  │   │  Service B  │   │  Service C  │      │
│    │             │   │             │   │             │      │
│    │  Tables:    │   │  Tables:    │   │  Tables:    │      │
│    │  - users    │   │  - orders   │   │  - products │      │
│    │  - auth     │   │  - payments │   │  - inventory│      │
│    └─────────────┘   └─────────────┘   └─────────────┘      │
│                                                             │
│  ⚠️  MAXIMUM 2-3 SERVICES PER DATABASE                      │
└─────────────────────────────────────────────────────────────┘
```

![](images/8.png)

---

### 9. Command Query Responsibility Segregation (CQRS)

#### Problem
With database-per-service, querying joint data from multiple services is not possible. **How to implement queries in microservices?**

#### Solution
**CQRS** splits application into two parts:
- **Command Side:** Handles Create, Update, Delete (CUD)
- **Query Side:** Handles queries using materialized views

**Implementation:**
- Event sourcing pattern used alongside
- Materialized views kept updated by subscribing to event stream

#### CQRS Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                        CQRS PATTERN                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌──────────────────┐        ┌──────────────────┐          │
│   │   COMMAND SIDE   │        │    QUERY SIDE    │          │
│   ├──────────────────┤        ├──────────────────┤          │
│   │                  │        │                  │          │
│   │  Create Order    │        │  ┌────────────┐  │          │
│   │  Update Order    │───────▶│  │Materialized│  │          │
│   │  Delete Order    │Events  │  │   Views    │  │          │
│   │                  │        │  └────────────┘  │          │
│   │  ┌────────────┐  │        │        ▲         │          │
│   │  │   Write    │  │        │        │         │          │
│   │  │   Model    │  │        │  ┌─────┴─────┐   │          │
│   │  │   (DB)     │  │        │  │  Query    │   │          │
│   │  └────────────┘  │        │  │  Service  │   │          │
│   └──────────────────┘        │  └───────────┘   │          │
│                               └──────────────────┘          │
│                                                             │
│   Benefits:                                                 │
│   ✓ Optimized data models for reads and writes              │
│   ✓ Scalability (scale read and write independently)        │
│   ✓ Performance (materialized views for complex queries)    │
└─────────────────────────────────────────────────────────────┘
```

![](images/9.jpg)

---

### 10. Saga Pattern

#### Problem
When each service has its own database and a business transaction spans multiple services, **how to ensure data consistency?**

**Example:** E-commerce with customer credit limit. Orders and Customers in different databases. Cannot use local ACID transaction.

#### Solution
A **Saga** represents a high-level business process with several sub-requests, each updating data within a single service.

**Compensating Transactions:**
Each request has a compensating request executed when the request fails.

**Two Implementation Approaches:**

1. **Choreography:** No central coordination. Each service produces and listens to other services' events and decides actions.

2. **Orchestration:** An orchestrator (object) takes responsibility for saga's decision making and sequencing business logic.

#### Saga Pattern Flow

**Choreography Approach:**
```
┌───────────────────────────────────────────────────────────────┐
│              SAGA PATTERN - CHOREOGRAPHY                      │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│   Order Service          Payment Service        Inventory     │
│        │                      │                  Service      │
│        │                      │                      │        │
│        │  Order Created       │                      │        │
│        │─────────────────────▶│                      │        │
│        │                      │                      │        │
│        │                      │  Payment Processed   │        │
│        │                      │─────────────────────▶│        │
│        │                      │                      │        │
│        │                      │                      │Stock   │
│        │                      │                      │Reserved│
│        │◀─────────────────────│◀─────────────────────│        │
│        │                      │                      │        │
│        │  [SUCCESS]           │                      │        │
│                                                               │
│   If Failure:                                                 │
│   ┌─────────────────────────────────────────────────────┐     │
│   │ Compensating Transactions:                          │     │
│   │ - Release Inventory                                 │     │
│   │ - Refund Payment                                    │     │
│   │ - Cancel Order                                      │     │
│   └─────────────────────────────────────────────────────┘     │
└───────────────────────────────────────────────────────────────┘
```

**Orchestration Approach:**
```
┌─────────────────────────────────────────────────────────────┐
│              SAGA PATTERN - ORCHESTRATION                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                    ┌─────────────────┐                      │
│                    │   Orchestrator  │                      │
│                    │    (Saga Mgr)   │                      │
│                    └────────┬────────┘                      │
│                             │                               │
│         ┌───────────────────┼───────────────────┐           │
│         │                   │                   │           │
│    ┌────▼────┐        ┌────▼────┐        ┌────▼────┐        │
│    │ Order   │        │ Payment │        │Inventory│        │
│    │ Service │        │ Service │        │ Service │        │
│    └─────────┘        └─────────┘        └─────────┘        │
│                                                             │
│   Orchestrator coordinates the entire transaction flow      │
└─────────────────────────────────────────────────────────────┘
```
![](images/10.jpg)
---

## Observability Patterns

### 11. Log Aggregation

#### Problem
Application with multiple service instances running on multiple machines. Requests span multiple services. Each generates log files. **How to understand application behavior for a particular request?**

#### Solution
**Centralized logging service** that aggregates logs from each service instance.

**Features:**
- Search and analyze logs
- Configure alerts for specific messages

**Tools:**
- **Loki Stack:** Promtail (agent) → Loki (server) → Grafana (visualization)
- **ELK Stack:** Elasticsearch + Logstash + Kibana
- **Cloud:** AWS CloudWatch, PCF Loggregator

#### Log Aggregation Architecture
```
┌────────────────────────────────────────────────────────────┐
│                    LOG AGGREGATION                         │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │
│  │Service 1│  │Service 2│  │Service 3│  │Service 4│        │
│  │  Logs   │  │  Logs   │  │  Logs   │  │  Logs   │        │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘        │
│       │            │            │            │             │
│       └────────────┴────────────┴────────────┘             │
│                    │                                       │
│                    ▼                                       │
│           ┌──────────────┐                                 │
│           │  Log Agents  │                                 │
│           │  (Promtail)  │                                 │
│           └──────┬───────┘                                 │
│                  │                                         │
│                  ▼                                         │
│           ┌──────────────┐                                 │
│           │    Loki      │                                 │
│           │  (Log Store) │                                 │
│           └──────┬───────┘                                 │
│                  │                                         │
│                  ▼                                         │
│           ┌───────────────┐                                │
│           │   Grafana     │                                │
│           │(Visualization)│                                │
│           └───────────────┘                                │
│                                                            │
└────────────────────────────────────────────────────────────┘
```
![](images/11.png)
---
![](images/11a.png)
---

### 12. Performance Metrics

#### Problem
With increased service portfolio, critical to monitor transactions, identify patterns, and send alerts when issues occur.

#### Solution
**Metrics service** gathers statistics about individual operations.

**Two Models:**

1. **Push Model:** Services push metrics to metrics service
   - Tools: NewRelic, AppDynamics, Datadog

2. **Pull Model:** Metrics service pulls metrics from services
   - Tools: Prometheus, VictoriaMetrics

#### Metrics Collection
```
┌─────────────────────────────────────────────────────────────┐
│                   PERFORMANCE METRICS                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   PUSH MODEL                     PULL MODEL                 │
│   ────────────                   ──────────                 │
│                                                             │
│   Service ────────▶             Prometheus ────▶ Service    │
│   pushes                           pulls                    │
│   metrics                                                   │
│       │                           ┌──────┐                  │
│       │                           │Target│                  │
│       ▼                           └──────┘                  │
│   ┌──────────┐                                              │
│   │NewRelic  │                                              │
│   │Datadog   │                                              │
│   └──────────┘                                              │
│                                                             │
│   Key Metrics to Track:                                     │
│   - Response time (p50, p95, p99)                           │
│   - Throughput (requests/sec)                               │
│   - Error rates                                             │
│   - Resource utilization (CPU, memory)                      │
│   - JVM metrics (GC, heap, threads)                         │
└─────────────────────────────────────────────────────────────┘
```
![](images/12.png)
---

### 13. Distributed Tracing

#### Problem
In microservices, requests span multiple services. Each service performs operations. **How to trace a request end-to-end?**

#### Solution
Service must:
1. Assign unique external request ID
2. Pass request ID to all services
3. Include request ID in all log messages
4. Record timing information in centralized service

**Tools:**
- Spring Cloud Sleuth + Zipkin
- Grafana Tempo, Jaeger
- Datadog, NewRelic, Honeycomb
- OpenTelemetry (standard)

#### Distributed Tracing Flow
```
┌─────────────────────────────────────────────────────────────┐
│                   DISTRIBUTED TRACING                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Request ID: abc-123-xyz                                    │
│                                                             │
│  Client ───────▶ API Gateway ────▶ Service A               │
│       │              │                │                     │
│       │              │                │                     │
│       │              │                ▼                     │
│       │              │           Service B ────▶ Service C │
│       │              │                │                     │
│       │              │                ▼                     │
│       │              │           Service D                  │
│       │              │                                      │
│       └──────────────┴─────────────────────────────────────▶│
│                           │                                 │
│                    ┌──────▼──────┐                          │
│                    │   Zipkin    │                          │
│                    │   Server    │                          │
│                    │             │                          │
│                    │  Trace View │                          │
│                    │  ┌─────┐    │                          │
│                    │  │ A   │    │                          │
│                    │  │ ├───┤    │                          │
│                    │  │ B C │    │                          │
│                    │  │ └─┐ │    │                          │
│                    │  │   D │    │                          │
│                    │  └─────┘    │                          │
│                    └─────────────┘                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```
![](images/13.png)
---

### 14. Health Check

#### Problem
Service might be up but not able to handle transactions. **How to ensure requests don't go to failed instances?**

#### Solution
Each service needs a **/health** endpoint to check application health.

**Checks:**
- Host status
- Connection to other services/infrastructure
- Specific business logic

**Tools:**
- Spring Boot Actuator (/health endpoint)
- Prometheus + Grafana
- Kubernetes Liveness/Readiness probes

#### Health Check Implementation
```
┌─────────────────────────────────────────────────────────────┐
│                    HEALTH CHECK PATTERN                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   GET /health                                               │
│                                                             │
│   Response:                                                 │
│   {                                                         │
│     "status": "UP",                                         │
│     "components": {                                         │
│       "diskSpace": {                                        │
│         "status": "UP"                                      │
│       },                                                    │
│       "db": {                                               │
│         "status": "UP",                                     │
│         "details": {                                        │
│           "database": "MySQL",                              │
│           "validationQuery": "SELECT 1"                     │
│         }                                                   │
│       },                                                    │
│       "redis": {                                            │
│         "status": "UP"                                      │
│       },                                                    │
│       "externalService": {                                  │
│         "status": "UP"                                      │
│       }                                                     │
│     }                                                       │
│   }                                                         │
│                                                             │
│   K8s Integration:                                          │
│   - Liveness Probe: Restart if fails                        │
│   - Readiness Probe: Remove from LB if fails                │
│   - Startup Probe: Wait for slow-starting containers        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```
![](images/14.png)
---

## Cross-Cutting Concern Patterns

### 15. External Configuration

#### Problem
Service calls other services and databases. Endpoint URLs and config properties differ per environment (dev, QA, UAT, prod). Changes require re-build and re-deploy.

#### Solution
**Externalize all configuration:**
- Endpoint URLs
- Credentials
- Feature flags

**Loading:**
- At startup
- On the fly (hot reload)

**Tools:**
- Spring Cloud Config Server
- Kubernetes ConfigMaps/Secrets
- HashiCorp Vault
- AWS Parameter Store

#### External Configuration Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                 EXTERNAL CONFIGURATION                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────────┐                                       │
│   │  Git Repository │                                       │
│   │  (Config Repo)  │                                       │
│   │                 │                                       │
│   │ ├── application.yml                                     │
│   │ ├── application-dev.yml                                 │
│   │ ├── application-prod.yml                                │
│   │ └── service-specific.yml                                │
│   └────────┬────────┘                                       │
│            │                                                │
│            ▼                                                │
│   ┌─────────────────┐         ┌──────────────────────────┐  │
│   │  Config Server  │◄────────│  Services (Clients)      │  │
│   │                 │         │                          │  │
│   │ - Spring Cloud  │         │ Service A ──▶ Config     │  │
│   │   Config        │         │ Service B ──▶ Refresh    │  │
│   │ - Consul        │         │ Service C ──▶ On Change  │  │
│   └─────────────────┘         └──────────────────────────┘  │
│                                                             │
│   Kubernetes Alternative:                                   │
│   ┌─────────────────┐                                       │
│   │  ConfigMap      │◄─────── Environment Variables         │
│   │  Secrets        │◄─────── Sensitive Data                │
│   └─────────────────┘                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```
![](images/15.jpg)
---

### 16. Service Discovery Pattern

#### Problem
With container technology:
- IP addresses are dynamically allocated
- Every IP change breaks consumer service
- Consumer must remember all service URLs
- Tight coupling

**How does consumer/router know available service instances and locations?**

#### Solution
**Service Registry** keeps metadata of each producer service.

**Lifecycle:**
1. Service instance registers on startup
2. Service de-registers on shutdown
3. Consumer queries registry for service location
4. Registry performs health checks

**Two Types:**
1. **Client-Side Discovery:** Client queries registry, selects instance
   - Example: Netflix Eureka

2. **Server-Side Discovery:** Client sends request to load balancer, which queries registry
   - Example: AWS ALB, Kubernetes

#### Service Discovery Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                 SERVICE DISCOVERY                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   CLIENT-SIDE DISCOVERY                                     │
│   ┌──────────────┐         ┌──────────────┐                 │
│   │   Client     │────────▶│   Eureka     │                 │
│   │              │◄────────│   Registry   │                 │
│   └──────┬───────┘         └──────────────┘                 │
│          │                                                  │
│          ▼                                                  │
│   ┌──────────────┐                                          │
│   │  Service     │                                          │
│   │  Instance    │                                          │
│   └──────────────┘                                          │
│                                                             │
│   SERVER-SIDE DISCOVERY                                     │
│   ┌──────────────┐         ┌──────────────┐                 │
│   │   Client     │────────▶│   Load       │                 │
│   │              │         │   Balancer   │                 │
│   └──────────────┘         │     (ALB)    │                 │
│                            └──────┬───────┘                 │
│                                   │                         │
│                            ┌──────▼───────┐                 │
│                            │   Registry   │                 │
│                            └──────────────┘                 │
│                                                             │
│   Tools: Eureka, Consul, Kubernetes DNS, Zookeeper          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

> 💡 **2024 Update:** Kubernetes built-in service discovery often replaces Eureka in cloud-native deployments.

![](images/16.png)


---

### 17. Circuit Breaker Pattern

#### Problem
Service calls other services. If downstream service is down:
1. Requests keep going to down service, exhausting network resources
2. Bad user experience

**How to avoid cascading failures?**

#### Solution
Consumer invokes remote service via a **proxy** that behaves like an electrical circuit breaker.

**States:**
1. **CLOSED:** Everything works fine
2. **OPEN:** Remote service down, all requests short-circuited
3. **HALF_OPEN:** Timeout expired, testing if service is back

**Behavior:**
- When consecutive failures cross threshold → circuit trips
- During timeout period → all attempts fail immediately
- After timeout → limited test requests allowed
- If tests succeed → resume normal operation
- If tests fail → timeout period begins again

#### Implementation with Resilience4j

**Dependencies (pom.xml):**
```xml
<dependency>
   <groupId>io.github.resilience4j</groupId>
   <artifactId>resilience4j-circuitbreaker</artifactId>
   <version>2.1.0</version>
</dependency>
```

**Basic Configuration:**
```java
CircuitBreakerConfig config = CircuitBreakerConfig.custom()
    .failureRateThreshold(50)              // Percentage
    .waitDurationInOpenState(Duration.ofMillis(1000))
    .permittedNumberOfCallsInHalfOpenState(3)
    .slidingWindowSize(10)
    .build();

CircuitBreakerRegistry registry = CircuitBreakerRegistry.of(config);
CircuitBreaker circuitBreaker = registry.circuitBreaker("paymentService");
```

**Usage with Spring Boot:**
```java
@Service
public class PaymentService {
    
    @CircuitBreaker(name = "paymentService", fallbackMethod = "fallback")
    public Payment processPayment(Order order) {
        return paymentClient.charge(order);
    }
    
    private Payment fallback(Order order, Exception ex) {
        // Return cached response or default value
        return Payment.failed("Service temporarily unavailable");
    }
}
```

**Configuration (application.yml):**
```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 3
        slidingWindowSize: 10
        slowCallRateThreshold: 80
        slowCallDurationThreshold: 2s
```

#### Circuit Breaker Flow
```
┌─────────────────────────────────────────────────────────────┐
│                 CIRCUIT BREAKER STATES                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                    ┌───────────────┐                        │
│         ┌─────────│    CLOSED     │─────────┐               │
│         │         │   (Normal)    │         │               │
│         │         └───────┬───────┘         │               │
│   Success│                 │Failures         │              │
│         │         Failure threshold         │               │
│         │                 │ exceeded        │               │
│         │                 ▼                 │               │
│         │         ┌───────────────┐         │               │
│         │         │     OPEN      │─────────┘               │ 
│         │         │(Blocked/      │   Timeout               │
│         │         │Fallback)      │   expired               │
│         │         └───────┬───────┘                         │
│         │                 │                                 │
│         │                 ▼                                 │
│         │         ┌───────────────┐                         │
│         └────────▶│   HALF_OPEN   │                         │
│           Success │(Testing if    │                         │
│                   │ service back) │                         │
│                   └───────────────┘                         │
│                                                             │
│   States:                                                   │
│   • CLOSED: All requests pass through                       │
│   • OPEN: All requests fail immediately (fallback)          │
│   • HALF_OPEN: Limited requests allowed to test             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### Resilience4j Additional Patterns

**i) Rate Limiter:**
```java
RateLimiterConfig config = RateLimiterConfig.custom()
    .limitForPeriod(10)           // 10 requests
    .limitRefreshPeriod(Duration.ofSeconds(1))
    .timeoutDuration(Duration.ofMillis(100))
    .build();
```

**ii) Bulkhead (Isolation):**
```java
BulkheadConfig config = BulkheadConfig.custom()
    .maxConcurrentCalls(10)
    .maxWaitDuration(Duration.ofMillis(500))
    .build();
```

**iii) Retry:**
```java
RetryConfig config = RetryConfig.custom()
    .maxAttempts(3)
    .waitDuration(Duration.ofMillis(1000))
    .retryExceptions(IOException.class)
    .ignoreExceptions(IllegalArgumentException.class)
    .build();
```

**iv) Time Limiter:**
```java
TimeLimiterConfig config = TimeLimiterConfig.custom()
    .timeoutDuration(Duration.ofSeconds(2))
    .cancelRunningFuture(true)
    .build();
```
![](images/17.jpg)
---

### 18. Blue-Green Deployment Pattern

#### Problem
With microservices, stopping all services to deploy enhanced version causes huge downtime. Rollback is difficult.

#### Solution
**Blue-Green Deployment** runs two identical production environments:
- **Green:** Existing live instance
- **Blue:** New version of application

**Process:**
1. Only one environment is live at any time
2. Live environment serves all production traffic
3. Deploy to non-live environment
4. Test thoroughly
5. Switch traffic (instant switch)
6. Keep old environment for quick rollback

#### Blue-Green Deployment Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                 BLUE-GREEN DEPLOYMENT                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Phase 1: Green Live                                       │
│   ┌───────────────────────────────────────────────┐         │
│   │              Load Balancer                    │         │
│   │                    │                          │         │
│   │         ┌──────────▼──────────┐               │         │
│   │         │                     │               │         │
│   │         ▼                     │               │         │
│   │   ┌──────────┐           ┌──────────┐         │         │
│   │   │  GREEN   │◄──────────┤  BLUE    │         │         │
│   │   │ (Live)   │  Traffic  │ (Idle)   │         │         │
│   │   │ v1.0     │           │ v1.1     │         │         │
│   │   └──────────┘           └──────────┘         │         │
│   └───────────────────────────────────────────────┘         │
│                                                             │
│   Phase 2: Switch Traffic                                   │
│   ┌───────────────────────────────────────────────┐         │
│   │              Load Balancer                    │         │
│   │                    │                          │         │
│   │                    │                          │         │
│   │                    ▼                          │         │
│   │   ┌──────────┐           ┌──────────┐         │         │
│   │   │  GREEN   │           │  BLUE    │         │         │
│   │   │ (Idle)   │           │ (Live)   │◄────────│         │
│   │   │ v1.0     │           │ v1.1     │ Traffic │         │
│   │   └──────────┘           └──────────┘         │         │
│   └───────────────────────────────────────────────┘         │
│                                                             │
│   Benefits:                                                 │
│   ✓ Zero downtime deployment                                │
│   ✓ Instant rollback capability                             │
│   ✓ Easy A/B testing                                        │
│                                                             │
│   Tools: Kubernetes, AWS CodeDeploy, Spinnaker, Argo CD     │
└─────────────────────────────────────────────────────────────┘
```
![](images/18.png)
---

## Other Important Patterns

### 19. Sidecar Pattern

Segregating functionalities into a separate process. A sidecar is attached to a parent application and extends/enhances its functionalities.

**Benefits:**
- Reduces complexity in microservice code
- Reduces code duplication
- Provides loose coupling between application and platform
- Language-agnostic

**Implementation:**
- **Service Mesh:** Istio, Linkerd with Envoy proxy
- **Data Plane:** Handles service-to-service communication
- **Control Plane:** Manages and configures proxies

**In Kubernetes:**
- Sidecars injected as additional containers in pod
- All traffic flows through sidecar proxy

#### Sidecar Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                     SIDECAR PATTERN                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Without Sidecar:              With Sidecar:               │
│   ────────────────              ────────────                │
│                                                             │
│   ┌──────────────┐              ┌────────────────────────┐  │
│   │  Application │              │    Pod                 │  │
│   │  - Business  │              │  ┌──────────────────┐  │  │
│   │    Logic     │              │  │   Application    │  │  │
│   │  - Logging   │              │  │   Container      │  │  │
│   │  - Config    │              │  │  (Business Logic)│  │  │
│   │  - Security  │              │  └────────┬─────────┘  │  │
│   │  - Metrics   │              │           │            │  │
│   └──────────────┘              │  ┌────────▼─────────┐  │  │
│                                 │  │  Sidecar         │  │  │
│                                 │  │  Container       │  │  │
│                                 │  │  (Envoy Proxy)   │  │  │
│                                 │  │                  │  │  │
│                                 │  │  - Logging       │  │  │
│                                 │  │  - Monitoring    │  │  │
│                                 │  │  - Security      │  │  │
│                                 │  │  - Load Balancing│  │  │
│                                 │  └────────┬─────────┘  │  │
│                                 └───────────┼────────────┘  │
│                                             │               │
│                              Traffic flows through sidecar  │
│                                                             │
│   Service Mesh Components:                                  │
│   • Data Plane: Envoy proxies (handle traffic)              │
│   • Control Plane: Istiod (manages configuration)           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```
![](images/19.jpg)
---

### 20. Chained Microservice Design Pattern

Produces a single consolidated response. Request received by Service A communicates with Service B, which may communicate with Service C.

**Key Points:**
- Synchronous HTTP request/response
- Client blocked until complete chain finishes
- Different services add their business value
- **Warning:** Don't make chain too long (blocking)
- **Singleton Chain:** Chain with single microservice (allows future expansion)

#### Chained Pattern Flow
```
┌─────────────────────────────────────────────────────────────┐
│                  CHAINED MICROSERVICES                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Client ──▶ Service A ──▶ Service B ──▶ Service C          │
│                │              │              │              │
│                │              │              │              │
│              Enrich       Transform       Finalize          │
│              User Data    Order Data      Calculate         │
│                                          Total              │
│                                                             │
│   Response Flow:                                            │
│   Client ◀── Service A ◀── Service B ◀── Service C          │
│                                                             │
│   ⚠️  DO NOT make chain too long:                           │
│   - Increases latency                                       │
│   - Single point of failure                                 │
│   - Harder to debug                                         │
│                                                             │
│   Max recommended chain length: 3-4 services                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```
![](images/20.png)
---

### 21. Branch Microservice Design Pattern

Extends Aggregator pattern. Allows simultaneous response processing from two (likely mutually exclusive) chains of microservices.

**Usage:**
- Invoke two different chains concurrently (like Aggregator)
- Or invoke one chain based on request

**Configuration:**
- JAX-RS routing
- Apache Camel endpoints
- Must be dynamically configurable

#### Branch Pattern Architecture
```
┌──────────────────────────────────────────────────────────────┐
│                   BRANCH PATTERN                             │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│                       Service A                              │
│                    (Entry Point)                             │
│                         │                                    │
│           ┌─────────────┼─────────────┐                      │
│           │             │             │                      │
│    Condition A    Condition B    Condition C                 │
│           │             │             │                      │
│           ▼             ▼             ▼                      │
│    ┌──────────┐   ┌──────────┐   ┌──────────┐                │
│    │ Chain 1  │   │ Chain 2  │   │ Chain 3  │                │
│    │          │   │          │   │          │                │
│    │ Service  │   │ Service  │   │ Service  │                │
│    │    B     │   │    E     │   │    H     │                │
│    │    │     │   │    │     │   │          │                │
│    │    ▼     │   │    ▼     │   │          │                │
│    │ Service  │   │ Service  │   │          │                │
│    │    C     │   │    F     │   │          │                │
│    │    │     │   │          │   │          │                │
│    │    ▼     │   │          │   │          │                │
│    │ Service  │   │          │   │          │                │
│    │    D     │   │          │   │          │                │
│    └──────────┘   └──────────┘   └──────────┘                │
│           │             │             │                      │
│           └─────────────┼─────────────┘                      │
│                         ▼                                    │
│                    Aggregated                                │
│                     Response                                 │
│                                                              │
│   Use Case: Different processing paths based on request type │
│   Example: Payment methods (Credit Card, PayPal, Crypto)     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```
![](images/21.png)
---

### 22. Asynchronous Messaging Design Pattern

REST is synchronous and blocking. Some architectures use **message queues** instead.

**Implementation:**
- Service A calls Service C synchronously
- Service C communicates with B and D asynchronously using shared message queue
- Service A ↔ Service C may use WebSockets for async communication

**Combination:**
- REST request/response + pub/sub messaging

#### Asynchronous Messaging Flow
```
┌──────────────────────────────────────────────────────────────┐
│                ASYNCHRONOUS MESSAGING                        │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│   Synchronous vs Asynchronous:                               │
│                                                              │
│   SYNC:                         ASYNC:                       │
│   Client ──▶ A ──▶ B ──▶ C     Client ──▶ A ──┐              │
│      ◀────── Response              │          │              │
│                                    │          ▼              │
│                               ┌────┴────────────────┐        │
│                               │    Message Queue    │        │
│                               │  (RabbitMQ/Kafka)   │        │
│                               └────┬────────┬───────┘        │
│                                    │        │                │
│                                    ▼        ▼                │
│                                    B        C                │
│                                                              │
│   Event-Driven Architecture:                                 │
│   ┌──────────┐      ┌──────────────┐      ┌──────────┐       │
│   │ Producer │─────▶│    Topic     │─────▶│ Consumer │       │
│   │          │Event │  (Kafka)     │      │          │       │
│   └──────────┘      └──────────────┘      └──────────┘       │  
│                                                              │
│   Benefits:                                                  │
│   ✓ Decoupling                                               │
│   ✓ Scalability                                              │
│   ✓ Resilience (retry, dead letter queues)                   │
│   ✓ Load balancing                                           │
│                                                              │
│   Tools: Apache Kafka, RabbitMQ, AWS SQS, Azure Event Hubs   │
└──────────────────────────────────────────────────────────────┘
```
![](images/22.png)
![](images/22a.png)
---

### 23. Event Sourcing Pattern

#### Problem
Traditional CRUD approach limitations:
- Direct updates slow performance
- Data update conflicts with concurrent users
- History is lost without separate audit mechanism

#### Solution
**Event Sourcing** handles operations driven by sequence of events, each recorded in append-only store.

**How it works:**
1. Application sends events describing actions
2. Events persisted in event store (system of record)
3. Event store publishes events to consumers
4. Consumers maintain materialized views
5. Can replay events to reconstruct state

#### Event Sourcing Architecture
```
┌──────────────────────────────────────────────────────────────┐
│                   EVENT SOURCING                             │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│   Traditional CRUD:           Event Sourcing:                │
│   ────────────────            ─────────────                  │
│                                                              │
│   Read ──▶ Modify ──▶ Save    Command ──▶ Event Store        │
│                                        │                     │
│                                        ▼                     │
│                                   ┌──────────┐               │
│                                   │  Event   │               │
│                                   │  Store   │               │
│                                   │(Append   │               │
│                                   │  Only)   │               │
│                                   └────┬─────┘               │
│                                        │                     │
│                    ┌───────────────────┼─────────────────┐   │
│                    │                   │                 │   │
│                    ▼                   ▼                 ▼   │
│              Materialized       External             Replay/ │
│                 Views          Systems                Debug  │
│                                                              │
│   Example: Order Service                                     │
│   Events:                                                    │
│   1. OrderCreated {orderId, customerId, items}               │
│   2. PaymentProcessed {orderId, amount, status}              │
│   3. OrderShipped {orderId, trackingNumber}                  │
│   4. OrderDelivered {orderId, timestamp}                     │
│                                                              │
│   Current State = Replay all events for orderId              │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**Advantages:**
- Events are immutable (append-only)
- Simple objects with domain meaning
- Audit trail (complete history)
- Can replay events for debugging
- Decoupled from event handlers

**When NOT to use:**
- Small or simple domains
- Real-time consistency required
- No audit trail needed
- Low occurrence of conflicting updates

---

![](images/23.jpg)

---

### 24. Continuous Delivery Pattern (CI/CD Pipeline)

**Continuous Delivery (CD)** continuously delivers new versions to production by automating: build, deployment, test, and release.

**CD Components:**
- Configuration management
- Automated testing
- Continuous integration and deployment
- Data management
- Environment management
- Release management

**Tools:** Jenkins, Maven, GitHub, Docker, Kubernetes

**CI/CD Stages:**
1. **Continuous Integration:** Automated testing on commits
2. **Continuous Delivery:** Automated release process (manual deploy)
3. **Continuous Deployment:** Automatic deployment to production (all tests must pass)

#### CI/CD Pipeline Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                    CI/CD PIPELINE                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Developer                                                 │
│      │                                                      │
│      ▼                                                      │
│   ┌────────────┐                                            │
│   │    Code    │                                            │
│   │  Commit    │                                            │
│   └─────┬──────┘                                            │
│         │                                                   │
│         ▼                                                   │
│   ┌────────────────────────────────────────────────────┐    │
│   │              CONTINUOUS INTEGRATION                │    │
│   │  ┌──────────┐  ┌──────────┐  ┌──────────┐          │    │
│   │  │  Build   │─▶│   Test   │─▶│  Package │          │    │
│   │  │  (Maven) │  │  (JUnit) │  │ (Docker) │          │    │
│   │  └──────────┘  └──────────┘  └──────────┘          │    │
│   └──────────────────────┬─────────────────────────────┘    │
│                          │                                  │
│                          ▼                                  │
│   ┌────────────────────────────────────────────────────┐    │
│   │              CONTINUOUS DELIVERY                   │    │
│   │  ┌──────────┐  ┌──────────┐  ┌──────────┐          │    │
│   │  │   Push   │─▶│  Deploy  │─▶│  Verify  │          │    │
│   │  │ Registry │  │   (K8s)  │  │   (Test) │          │    │
│   │  └──────────┘  └──────────┘  └──────────┘          │    │
│   └──────────────────────┬─────────────────────────────┘    │
│                          │                                  │
│                          ▼                                  │
│   ┌────────────────────────────────────────────────────┐    │
│   │           CONTINUOUS DEPLOYMENT                    │    │
│   │  ┌──────────┐  ┌──────────┐  ┌──────────┐          │    │
│   │  │ Canary   │─▶│ Monitor  │─▶│ Rollout  │          │    │
│   │  │ Deploy   │  │  Metrics │  │  100%    │          │    │
│   │  └──────────┘  └──────────┘  └──────────┘          │    │
│   └────────────────────────────────────────────────────┘    │
│                          │                                  │
│                          ▼                                  │
│                      Production                             │
│                                                             │
│   Tools:                                                    │
│   • CI: Jenkins, GitLab CI, GitHub Actions, CircleCI        │
│   • CD: ArgoCD, Spinnaker, FluxCD                           │
│   • Container: Docker, Kubernetes                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

![](images/24.png)

---

## Latest Trends (2024-2025)

### 🔥 Modern Patterns and Technologies

#### 1. **Service Mesh Evolution**
- **eBPF-based Service Mesh:** Cilium, Istio with eBPF for better performance
- **Sidecar-less Service Mesh:** Istio Ambient Mesh, reduced resource overhead

#### 2. **Kubernetes-Native Patterns**
- **Operators:** Custom controllers for complex stateful applications
- **GitOps:** ArgoCD, Flux for declarative deployments
- **KEDA:** Kubernetes Event-driven Autoscaling

#### 3. **Observability 2.0**
- **OpenTelemetry:** Unified standard for traces, metrics, logs
- **eBPF-based Observability:** Falco, Pixie for kernel-level visibility
- **Cost Observability:** Kubecost, OpenCost for cloud cost monitoring

#### 4. **API Patterns**
- **GraphQL Federation:** Multiple GraphQL services as single schema
- **gRPC:** High-performance RPC framework
- **AsyncAPI:** Standard for event-driven APIs

#### 5. **Security Patterns**
- **Zero Trust Architecture:** Never trust, always verify
- **OPA (Open Policy Agent):** Policy-as-code
- **SPIFFE/SPIRE:** Secure identity framework

#### 6. **Data Patterns**
- **Change Data Capture (CDC):** Debezium for real-time data streaming
- **Data Mesh:** Domain-oriented decentralized data ownership
- **Polyglot Persistence:** Using right database for right job

#### 7. **Resilience Patterns**
- **Chaos Engineering:** Gremlin, Chaos Mesh for testing resilience
- **Auto-scaling:** Horizontal Pod Autoscaler (HPA), Vertical Pod Autoscaler (VPA)
- **Multi-cluster:** Federation for high availability

---

## Interview Preparation Tips

### 🎯 Key Interview Questions

**Q1: When should you use microservices over monolith?**
- Team size > 10-15 developers
- Different scalability requirements
- Technology diversity needed
- Independent deployment cycles

**Q2: How do you handle distributed transactions?**
- Saga pattern (Choreography vs Orchestration)
- Event sourcing
- CQRS with eventual consistency
- Avoid distributed transactions when possible

**Q3: How do you ensure data consistency?**
- Eventual consistency in most cases
- Saga pattern for long-running transactions
- Compensating transactions
- Conflict resolution strategies

**Q4: Service discovery approaches?**
- Client-side (Eureka, Consul)
- Server-side (Load Balancer, Kubernetes)
- Trade-offs: coupling vs complexity

**Q5: API Gateway responsibilities?**
- Routing and load balancing
- Authentication/Authorization
- Rate limiting
- Protocol translation
- Request/Response transformation

**Q6: Circuit Breaker states?**
- CLOSED, OPEN, HALF_OPEN
- When to use, configuration parameters
- Fallback strategies

**Q7: Handling failures in microservices?**
- Circuit breaker
- Retry with backoff
- Bulkhead pattern
- Timeout management
- Fallback mechanisms

**Q8: Communication patterns?**
- Sync (REST, gRPC)
- Async (Message queues, Event streaming)
- Trade-offs: consistency vs availability

### 📚 Study Checklist

- [ ] Understand all patterns with examples
- [ ] Know when to use and when NOT to use each pattern
- [ ] Be ready to draw architecture diagrams
- [ ] Know trade-offs for each decision
- [ ] Practice explaining with real-world examples
- [ ] Learn latest tools and frameworks
- [ ] Understand cloud-native principles
- [ ] Know Kubernetes basics
- [ ] Understand 12-Factor App methodology
- [ ] CAP theorem and PACELC

---

## Quick Reference Cheat Sheet

### Pattern Summary

| Pattern | Problem | Solution |
|---------|---------|----------|
| **Decompose by Business Capability** | How to split services | By business functions |
| **Decompose by Sub-domain** | God classes across services | DDD bounded contexts |
| **Strangler** | Migrate monolith incrementally | Side-by-side replacement |
| **API Gateway** | Multiple service endpoints | Single entry point |
| **Aggregator** | Combining data from services | Composite service or gateway |
| **Client-Side UI Composition** | UI from multiple services | SPA with multiple components |
| **Database per Service** | Data coupling | Private database per service |
| **Shared Database** | Brown-field migration | Shared DB for 2-3 services |
| **CQRS** | Query across services | Separate read/write models |
| **Saga** | Distributed transactions | Compensating transactions |
| **Log Aggregation** | Distributed logs | Centralized logging |
| **Performance Metrics** | Monitoring distributed services | Metrics collection |
| **Distributed Tracing** | End-to-end request tracking | Trace IDs across services |
| **Health Check** | Identify unhealthy instances | /health endpoints |
| **External Configuration** | Environment-specific configs | External config server |
| **Service Discovery** | Dynamic service location | Service registry |
| **Circuit Breaker** | Cascading failures | Fail-fast proxy |
| **Blue-Green Deployment** | Zero-downtime deployment | Parallel environments |
| **Sidecar** | Cross-cutting concerns | Separate process per service |
| **Chained** | Sequential processing | Synchronous chain |
| **Branch** | Parallel processing paths | Conditional routing |
| **Async Messaging** | Blocking communication | Message queues |
| **Event Sourcing** | CRUD limitations | Event append-only store |
| **CI/CD Pipeline** | Manual deployment | Automated delivery |

### Technology Matrix

| Category | Options |
|----------|---------|
| **API Gateway** | Kong, Ambassador, NGINX, AWS API Gateway, Azure APIM |
| **Service Discovery** | Eureka, Consul, Kubernetes DNS, Zookeeper |
| **Circuit Breaker** | Resilience4j, Hystrix (deprecated), Sentinel |
| **Service Mesh** | Istio, Linkerd, Consul Connect, Cilium |
| **Message Queue** | Kafka, RabbitMQ, AWS SQS, Azure Service Bus |
| **Tracing** | Zipkin, Jaeger, Tempo, Datadog, NewRelic |
| **Metrics** | Prometheus, Grafana, NewRelic, Datadog |
| **Logging** | ELK Stack, Loki, Splunk, CloudWatch |
| **CI/CD** | Jenkins, GitLab CI, GitHub Actions, ArgoCD |
| **Container Orchestration** | Kubernetes, Docker Swarm, OpenShift |

---

## Image References

The following diagrams should be created and placed in the `images/` folder:

1. **decompose-business-capability.png** - E-commerce services by business capability
2. **decompose-subdomain.png** - DDD bounded context diagram
3. **strangler-pattern.png** - Monolith to microservices migration
4. **api-gateway.png** - API Gateway architecture with multiple clients
5. **aggregator-pattern.png** - Composite service aggregating data
6. **client-side-composition.png** - SPA with multiple micro-frontends
7. **database-per-service.png** - Each service with private database
8. **shared-database.png** - Multiple services sharing database (anti-pattern)
9. **cqrs-pattern.png** - Separate command and query paths
10. **saga-choreography.png** - Event-driven saga flow
11. **saga-orchestration.png** - Orchestrator-based saga flow
12. **log-aggregation.png** - Centralized logging with ELK/Loki
13. **distributed-tracing.png** - Zipkin/Jaeger trace visualization
14. **health-check.png** - Kubernetes health probe integration
15. **external-config.png** - Spring Cloud Config architecture
16. **service-discovery.png** - Eureka/Consul service registry
17. **circuit-breaker-states.png** - State machine diagram
18. **resilience4j-flow.png** - Circuit breaker implementation
19. **blue-green-deployment.png** - Parallel environment switching
20. **sidecar-pattern.png** - Service mesh with Envoy proxy
21. **chained-microservices.png** - Sequential service calls
22. **branch-pattern.png** - Conditional routing diagram
23. **async-messaging.png** - Message queue architecture
24. **event-sourcing.png** - Event store with materialized views
25. **cicd-pipeline.png** - Complete CI/CD workflow

---

## Additional Resources

### Must-Read Books
1. **"Building Microservices"** by Sam Newman
2. **"The Phoenix Project"** by Gene Kim
3. **"Domain-Driven Design"** by Eric Evans
4. **"Cloud Native Patterns"** by Cornelia Davis
5. **"Kubernetes in Action"** by Marko Lukša

### Online Resources
- [Microservices.io](https://microservices.io/) - Chris Richardson's patterns
- [Martin Fowler's Blog](https://martinfowler.com/microservices/)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [CNCF Landscape](https://landscape.cncf.io/)

### Certification Paths
- **Certified Kubernetes Application Developer (CKAD)**
- **AWS Certified Solutions Architect**

---

## Conclusion

This guide covers 24+ essential microservices design patterns organized by category. For interviews:

1. **Understand the WHY** - Why this pattern exists
2. **Know the WHEN** - When to use and when not to
3. **Explain with EXAMPLES** - Real-world scenarios
4. **Discuss TRADE-OFFS** - Every pattern has pros and cons
5. **Know MODERN TOOLS** - Latest frameworks and implementations

Remember: **"Microservices are not a goal, but a means to an end."**

---

*Maintained for Interview Preparation* by [Aaditya B Chatterjee](https://github.com/abchatterjee7)