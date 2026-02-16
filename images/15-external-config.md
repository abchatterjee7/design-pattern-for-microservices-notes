# External Configuration Pattern

## Description
Externalizing configuration from application code.

## Visual Structure
```
┌─────────────────────────────────────────────────────────────────┐
│                  EXTERNAL CONFIGURATION PATTERN                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Problem: Hardcoded configs require rebuild/redeploy            │
│                                                                 │
│  Solution: External Configuration Store                         │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                  CONFIGURATION SOURCES                    │  │
│  ├───────────────────────────────────────────────────────────┤  │
│  │                                                           │  │
│  │  ┌─────────────────┐      ┌──────────────────┐            │  │
│  │  │  Git Repository │      │  Config Server   │            │  │
│  │  │  (Config Repo)  │─────▶│  (Spring Cloud)  │            │  │
│  │  │                 │      │                  │            │  │
│  │  │ application.yml │      │  - Fetch configs │            │  │
│  │  │ service-dev.yml │      │  - Decrypt       │            │  │
│  │  │ service-prod.yml│      │  - Serve to apps │            │  │
│  │  └─────────────────┘      └────────┬─────────┘            │  │
│  │                                    │                      │  │
│  │  ┌─────────────────┐               │                      │  │
│  │  │ HashiCorp Vault │◄──────────────┤                      │  │
│  │  │                 │  (Secrets)    │                      │  │
│  │  │ - API Keys      │               │                      │  │
│  │  │ - Passwords     │               │                      │  │
│  │  │ - Certificates  │               │                      │  │
│  │  └─────────────────┘               │                      │  │
│  │                                    │                      │  │
│  └────────────────────────────────────┼──────────────────────┘  │
│                                       │                         │
│  ┌────────────────────────────────────┼──────────────────────┐  │
│  │              SERVICES              │                      │  │
│  │                                    ▼                      │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │  │
│  │  │  Service A   │  │  Service B   │  │  Service C   │     │  │
│  │  │              │  │              │  │              │     │  │
│  │  │ Bootstrap:   │  │ Bootstrap:   │  │ Bootstrap:   │     │  │
│  │  │ Connect to   │  │ Connect to   │  │ Connect to   │     │  │
│  │  │ Config       │  │ Config       │  │ Config       │     │  │
│  │  │ Server       │  │ Server       │  │ Server       │     │  │
│  │  │              │  │              │  │              │     │  │
│  │  │ Refresh:     │  │ Refresh:     │  │ Refresh:     │     │  │
│  │  │ On @Refresh  │  │ On @Refresh  │  │ On @Refresh  │     │  │
│  │  │ scope        │  │ scope        │  │ scope        │     │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘     │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Configuration Files Example:                                   │
│                                                                 │
│  application.yml (Common):                                      │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  server:                                                  │  │
│  │    port: 8080                                             │  │
│  │  spring:                                                  │  │
│  │    application:                                           │  │
│  │      name: order-service                                  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  application-dev.yml (Development):                             │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  database:                                                │  │
│  │    url: jdbc:postgresql://localhost:5432/orderdb          │  │
│  │    username: dev_user                                     │  │
│  │  features:                                                │  │
│  │    newCheckout: true                                      │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  application-prod.yml (Production):                             │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  database:                                                │  │
│  │    url: jdbc:postgresql://prod-db:5432/orderdb            │  │
│  │    username: ${DB_USER}  # From Vault                     │  │
│  │  features:                                                │  │
│  │    newCheckout: false                                     │  │
│  │  logging:                                                 │  │
│  │    level: WARN                                            │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Benefits:                                                      │
│  • Environment-specific configs without rebuild                 │
│  • Centralized configuration management                         │
│  • Dynamic configuration updates                                │
│  • Secrets management integration                               │
│                                                                 │
│  Tools:                                                         │
│  • Spring Cloud Config Server                                   │
│  • Kubernetes ConfigMaps & Secrets                              │
│  • Consul, etcd                                                 │
│  • AWS Parameter Store                                          │
│  • Azure App Configuration                                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
![](15.jpg)
## Use in Interview
Explain 12-Factor App configuration principle and benefits of externalizing config.