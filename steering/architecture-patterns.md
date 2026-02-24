# Architecture Diagram Patterns (Mermaid)

Common layouts for technical architecture diagrams using Mermaid syntax.

## Table of Contents

1. [Cloud Architecture](#cloud-architecture)
2. [DRaaS / Replication](#draas--replication)
3. [Microservices](#microservices)
4. [Network Topology](#network-topology)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Data Flow](#data-flow)

---

## Cloud Architecture

### Three-Tier Web Application (Left to Right)

```mermaid
graph LR
    subgraph Users
        U((Internet))
    end
    subgraph Presentation["Presentation Tier"]
        CDN[CloudFront / CDN]
        ALB[Load Balancer]
    end
    subgraph Application["Application Tier"]
        App1[App Server 1]
        App2[App Server 2]
    end
    subgraph Data["Data Tier"]
        DB[(Primary DB)]
        Cache[(Cache)]
    end

    U --> CDN --> ALB
    ALB --> App1 & App2
    App1 & App2 --> DB
    App1 & App2 --> Cache

    classDef net fill:#8C4FFF,stroke:#6f3fcc,color:#fff
    classDef app fill:#ED7100,stroke:#be5a00,color:#fff
    classDef data fill:#C925D1,stroke:#a01ea7,color:#fff
    class CDN,ALB net
    class App1,App2 app
    class DB,Cache data
```

### Layered Stack (Top to Bottom)

```mermaid
graph TD
    subgraph Presentation["Presentation Layer"]
        Web[Web App]
        Mobile[Mobile App]
    end
    subgraph API["API Layer"]
        GW[API Gateway]
        Auth[Auth Service]
    end
    subgraph Services["Service Layer"]
        Svc1[Service A]
        Svc2[Service B]
        Svc3[Service C]
    end
    subgraph Data["Data Layer"]
        DB[(Database)]
        Queue[Message Queue]
        Store[(Object Storage)]
    end

    Web & Mobile --> GW
    GW --> Auth
    GW --> Svc1 & Svc2 & Svc3
    Svc1 & Svc2 & Svc3 --> DB
    Svc1 --> Queue
    Svc2 --> Store
```

### Multi-AZ / Multi-Region

```mermaid
graph TD
    subgraph Region1["Region: us-east-1"]
        subgraph AZ1a["AZ 1a"]
            App1a[App Server]
            DB1a[(DB Primary)]
        end
        subgraph AZ1b["AZ 1b"]
            App1b[App Server]
            DB1b[(DB Replica)]
        end
    end
    subgraph Region2["Region: eu-west-1 (DR)"]
        subgraph AZ2a["AZ 2a"]
            App2a[App Server]
            DB2a[(DB Replica)]
        end
    end

    DB1a -->|Sync| DB1b
    DB1a -.->|Async Replication| DB2a

    classDef active fill:#d5e8d4,stroke:#82b366
    classDef standby fill:#f5f5f5,stroke:#666
    class App1a,App1b,DB1a,DB1b active
    class App2a,DB2a standby
```

---

## DRaaS / Replication

### DR Flow Pattern

```mermaid
graph LR
    subgraph Prod["Production (Active 🟢)"]
        PApp[App Servers]
        PDB[(Database)]
    end
    subgraph Platform["Orchestrator"]
        Orch[DR Platform]
        Mon[Monitoring]
    end
    subgraph DR["DR Site (Standby ⚪)"]
        DApp[App Servers]
        DDB[(Database)]
    end

    PDB ==>|Replication| DDB
    PApp -.->|Failover| DApp
    Orch --> Prod & DR
    Mon --> Orch

    classDef active fill:#d5e8d4,stroke:#82b366
    classDef standby fill:#f5f5f5,stroke:#999
    classDef platform fill:#0066CC,stroke:#0052a3,color:#fff
    class PApp,PDB active
    class DApp,DDB standby
    class Orch,Mon platform
```

---

## Microservices

### Service Mesh Pattern

```mermaid
graph TD
    GW[API Gateway]:::gateway
    GW --> SvcA & SvcB & SvcC

    subgraph Services
        SvcA[User Service]:::service
        SvcB[Order Service]:::service
        SvcC[Payment Service]:::service
    end

    SvcA --> MQ[Message Queue]:::queue
    SvcB --> MQ
    SvcC --> MQ
    MQ --> Worker[Worker Service]:::service
    SvcA --> DB_A[(Users DB)]:::db
    SvcB --> DB_B[(Orders DB)]:::db
    SvcC --> DB_C[(Payments DB)]:::db

    classDef gateway fill:#fff2cc,stroke:#d6b656
    classDef service fill:#dae8fc,stroke:#6c8ebf
    classDef queue fill:#ffe6cc,stroke:#d79b00
    classDef db fill:#f8cecc,stroke:#b85450
```

### Event-Driven Architecture

```mermaid
graph LR
    Producer1[Service A] -->|Publish| Bus[Event Bus]
    Producer2[Service B] -->|Publish| Bus
    Bus -->|Subscribe| Consumer1[Service C]
    Bus -->|Subscribe| Consumer2[Service D]
    Bus -->|Subscribe| Consumer3[Lambda]
    Consumer1 --> DB1[(DB)]
    Consumer3 --> S3[(S3)]
```

---

## Network Topology

### Hub and Spoke

```mermaid
graph TD
    Hub[Hub VPC]:::hub
    Hub --- Spoke1[Spoke VPC 1]:::spoke
    Hub --- Spoke2[Spoke VPC 2]:::spoke
    Hub --- Spoke3[Spoke VPC 3]:::spoke
    Hub --- OnPrem[On-Premises]:::onprem

    classDef hub fill:#0066CC,stroke:#0052a3,color:#fff
    classDef spoke fill:#dae8fc,stroke:#6c8ebf
    classDef onprem fill:#f5f5f5,stroke:#666
```

### VPC / Subnet Layout

```mermaid
graph TD
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph Public["Public Subnet 10.0.1.0/24"]
            NAT[NAT Gateway]
            ALB[ALB]
        end
        subgraph Private["Private Subnet 10.0.2.0/24"]
            App[App Servers]
            DB[(RDS)]
        end
    end
    IGW[Internet Gateway] --> ALB
    ALB --> App
    App --> DB
    App --> NAT

    classDef pub fill:#E9F3E6,stroke:#7AA116
    classDef priv fill:#E6F6F7,stroke:#00A4A6
    class NAT,ALB pub
    class App,DB priv
```

---

## CI/CD Pipeline

### Linear Pipeline

```mermaid
graph LR
    Code[📝 Code]:::code --> Build[🔨 Build]:::build --> Test[🧪 Test]:::test --> Deploy[🚀 Deploy]:::deploy --> Monitor[📊 Monitor]:::monitor

    classDef code fill:#dae8fc,stroke:#6c8ebf
    classDef build fill:#fff2cc,stroke:#d6b656
    classDef test fill:#ffe6cc,stroke:#d79b00
    classDef deploy fill:#d5e8d4,stroke:#82b366
    classDef monitor fill:#e1d5e7,stroke:#9673a6
```

### Pipeline with Environments

```mermaid
graph LR
    Code[Code] --> Build[Build]
    Build --> Dev[Dev]
    Dev --> UAT[UAT]
    UAT --> Approval{Approve?}
    Approval -->|Yes| Prod[Production]
    Approval -->|No| Dev

    classDef env fill:#d5e8d4,stroke:#82b366
    classDef gate fill:#fff2cc,stroke:#d6b656
    class Dev,UAT,Prod env
    class Approval gate
```

---

## Data Flow

### ETL Pipeline

```mermaid
graph LR
    subgraph Sources["Data Sources"]
        S1[(MySQL)]
        S2[(API)]
        S3[(Files)]
    end
    subgraph Transform["Processing"]
        ETL[ETL Engine]
    end
    subgraph Targets["Destinations"]
        DW[(Data Warehouse)]
        Lake[(Data Lake)]
        BI[BI Dashboard]
    end

    S1 & S2 & S3 --> ETL
    ETL --> DW & Lake
    DW --> BI
```

---

## Tips for Complex Diagrams

1. **Use subgraphs** for logical grouping (VPCs, environments, layers)
2. **Consistent direction** — Pick LR or TD and stick with it
3. **classDef for colors** — Max 5-6 classes with a clear meaning
4. **Labels on arrows** — Use `-->|label|` for protocol/action descriptions
5. **Split large diagrams** — Break into multiple focused diagrams rather than one massive one
6. **Emoji in labels** — Use sparingly for visual cues (🟢 active, ⚪ standby, 🔒 secure)
