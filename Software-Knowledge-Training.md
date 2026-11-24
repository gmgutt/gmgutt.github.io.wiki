# Baseline App
```mermaid
flowchart LR

  a[App] --> b[(RDBMS)]
  a --> b
  a --> b
  a --> b
  a --> b

```
- something like razor pages
- backed by relational database
- 12 factor app
  - maybe hardcoding db connection instead of injecting

# API Design and API-First Development
```mermaid
flowchart LR

  a[App] --> api{{API}} --> b[(RDBMS)]
  api --> b
  api --> b
  api --> b
  api --> b
  a --> api
  a --> api
  a --> api
  a --> api

```
- split app
- separate deployables?
  - front-end UI
  - back-end API
- SPA framework?
- mobile?

# Automated Testing Patterns and Permutations
```mermaid
flowchart LR

  a[App] --> api{{API}} --> b[(RDBMS)]
  api --> b
  api --> b
  api --> b
  api --> b
  a --> api
  a --> api
  a --> api
  a --> api
  
  e2e((UI/E2E tests)) -.-> a
  apit((API tests)) -.-> api
  apit -.-> api
  apit -.-> api
  apit -.-> api

```
- UI/End-to-End tests
- fuzzing
- Contract tests
  - consumer-based, too, i guess
- volume testing
  - stress
  - performance
  - breakpoint
  - exhaustive scenario
- ephemeral environments

# Performance Optimization
```mermaid
flowchart LR

  a[App] --> lb[load balancer / <br/> reverse proxy / <br/> api gateway] --> api{{API}} --> b[(RDBMS)]
  api --> b

  apip{{API'}} --> b
  apip --> b

  lb --> apip

  a --> lb
  a --> lb
  
  e2e((UI/E2E tests)) -.-> a
  apit((API tests)) -.-> api
  apit -.-> api
  apit -.-> api

  api --> c[(redis?)]
  apip --> c

```
- profiling
- eliminate and minimize i/o
- load balancers/reverse proxies
- caches (redis?)

# Security and Hardening
- OWASP
- don't trust the client
- static analysis tools

# Advanced DevOps (including Containerization)
```mermaid
flowchart LR

  a[App] --> lb[load balancer / <br/> reverse proxy / <br/> api gateway] --> api{{API <br/> oci}} --> b[(RDBMS)]
  api --> b

  apip{{API' <br/> oci}} --> b
  apip --> b

  lb --> apip

  a --> lb
  a --> lb
  
  e2e((UI/E2E tests)) -.-> a
  apit((API tests)) -.-> api
  apit -.-> api
  apit -.-> api

  api --> c[(redis?)]
  apip --> c

  subgraph kubernetes
   api
   apip
   a
   lb
  end

```
- oci?
- injecting config?
- ci?
- cd?
- k8s?

# Observability and Go-Live Preparation
```mermaid
flowchart LR

  a[App] --> lb[load balancer / <br/> reverse proxy / <br/> api gateway] --> api{{API <br/> oci}} --> b[(RDBMS)]
  api --> b

  apip{{API' <br/> oci}} --> b
  apip --> b

  lb --> apip

  a --> lb
  a --> lb
  
  e2e((UI/E2E tests)) -.-> a
  apit((API tests)) -.-> api
  apit -.-> api
  apit -.-> api

  api --> c[(redis?)]
  apip --> c

  j[jaeger]
  j -.-> a
  j -.-> api
  j -.-> apip
  j -.-> lb

  subgraph kubernetes
   api
   apip
   a
   lb
   j
  end

```
- open telemetry
- jaeger, new relic, dynatrace

# Data Integration and Data Science/Reporting
```mermaid
flowchart LR

  a[App] --> lb[load balancer / <br/> reverse proxy / <br/> api gateway] --> api{{API <br/> oci}} --> b[(RDBMS)]
  api --> b

  apip{{API' <br/> oci}} --> b
  apip --> b

  lb --> apip

  a --> lb
  a --> lb
  
  e2e((UI/E2E tests)) -.-> a
  apit((API tests)) -.-> api
  apit -.-> api
  apit -.-> api

  api --> c[(redis?)]
  apip --> c

  j[jaeger]
  j -.-> a
  j -.-> api
  j -.-> apip
  j -.-> lb

  cdc -.-> ods[(copy)]
  cdc -.-> k[/kafka topic/]
  cdc -.-> b

  dl[(data lake)]
  fc[kafka reader] --> k
  fc --> dl

  subgraph kubernetes
   api
   apip
   a
   lb
   j
  end

```
- Log Shipping
- Clustering
- Read-only copies
- Operational data stores
- OLAP
- BI tooling

# AI/ML integration


# Cloud Native Development