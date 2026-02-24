# Cloud Service Label Conventions (Mermaid)

Since Mermaid is text-based and doesn't use icon libraries like draw.io, this reference provides standard naming and emoji conventions for cloud services in architecture diagrams.

## Table of Contents

1. [AWS Services](#aws-services)
2. [Azure Services](#azure-services)
3. [GCP Services](#gcp-services)
4. [Color Coding by Category](#color-coding-by-category)
5. [Usage Tips](#usage-tips)

---

## AWS Services

### Recommended Node Labels and Shapes

| Category | Service | Label | Node Shape |
|----------|---------|-------|------------|
| Compute | EC2 | `EC2 Instance` | `[EC2 Instance]` |
| Compute | Lambda | `Lambda` | `[/Lambda\]` |
| Compute | ECS | `ECS` | `[ECS Cluster]` |
| Compute | EKS | `EKS` | `[EKS Cluster]` |
| Compute | Fargate | `Fargate` | `[Fargate]` |
| Storage | S3 | `S3` | `[(S3 Bucket)]` |
| Storage | EBS | `EBS` | `[(EBS)]` |
| Storage | EFS | `EFS` | `[(EFS)]` |
| Database | RDS | `RDS` | `[(RDS)]` |
| Database | DynamoDB | `DynamoDB` | `[(DynamoDB)]` |
| Database | Aurora | `Aurora` | `[(Aurora)]` |
| Database | ElastiCache | `ElastiCache` | `[(ElastiCache)]` |
| Database | Redshift | `Redshift` | `[(Redshift)]` |
| Networking | VPC | `VPC` | subgraph |
| Networking | CloudFront | `CloudFront` | `((CloudFront))` |
| Networking | Route 53 | `Route 53` | `((Route 53))` |
| Networking | API Gateway | `API Gateway` | `[API Gateway]` |
| Networking | ALB/ELB | `ALB` | `[ALB]` |
| Networking | Transit GW | `Transit Gateway` | `{Transit GW}` |
| Security | IAM | `IAM` | `[[IAM]]` |
| Security | Cognito | `Cognito` | `[Cognito]` |
| Security | KMS | `KMS` | `[KMS]` |
| Security | WAF | `WAF` | `[WAF]` |
| Integration | SNS | `SNS` | `[SNS]` |
| Integration | SQS | `SQS` | `[SQS]` |
| Integration | EventBridge | `EventBridge` | `[EventBridge]` |
| Integration | Step Functions | `Step Functions` | `[Step Functions]` |
| Monitoring | CloudWatch | `CloudWatch` | `[CloudWatch]` |

### AWS Architecture Example

```mermaid
graph TD
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph Public["Public Subnet"]
            ALB[ALB]:::net
        end
        subgraph Private["Private Subnet"]
            ECS[ECS Fargate]:::compute
            RDS[(RDS Aurora)]:::db
            Cache[(ElastiCache)]:::db
        end
    end

    R53((Route 53)):::net --> CF((CloudFront)):::net --> ALB
    ALB --> ECS
    ECS --> RDS & Cache

    classDef compute fill:#ED7100,stroke:#be5a00,color:#fff
    classDef net fill:#8C4FFF,stroke:#6f3fcc,color:#fff
    classDef db fill:#C925D1,stroke:#a01ea7,color:#fff
```

---

## Azure Services

### Recommended Node Labels

| Category | Service | Label | Node Shape |
|----------|---------|-------|------------|
| Compute | Virtual Machine | `VM` | `[VM]` |
| Compute | App Service | `App Service` | `[App Service]` |
| Compute | Function App | `Function App` | `[/Function App\]` |
| Compute | AKS | `AKS` | `[AKS Cluster]` |
| Storage | Storage Account | `Storage` | `[(Storage)]` |
| Storage | Blob Storage | `Blob` | `[(Blob Storage)]` |
| Database | SQL Database | `SQL DB` | `[(SQL Database)]` |
| Database | Cosmos DB | `Cosmos DB` | `[(Cosmos DB)]` |
| Database | Redis Cache | `Redis` | `[(Redis Cache)]` |
| Networking | VNet | `VNet` | subgraph |
| Networking | App Gateway | `App Gateway` | `[App Gateway]` |
| Networking | Load Balancer | `LB` | `[Load Balancer]` |
| Networking | Front Door | `Front Door` | `((Front Door))` |
| Security | Key Vault | `Key Vault` | `[[Key Vault]]` |
| Security | Azure AD | `Azure AD` | `[[Azure AD]]` |
| Integration | Service Bus | `Service Bus` | `[Service Bus]` |
| Integration | Event Grid | `Event Grid` | `[Event Grid]` |
| Integration | API Management | `APIM` | `[API Management]` |

---

## GCP Services

### Recommended Node Labels

| Category | Service | Label | Node Shape |
|----------|---------|-------|------------|
| Compute | Compute Engine | `GCE` | `[Compute Engine]` |
| Compute | Cloud Functions | `Cloud Fn` | `[/Cloud Functions\]` |
| Compute | GKE | `GKE` | `[GKE Cluster]` |
| Compute | Cloud Run | `Cloud Run` | `[Cloud Run]` |
| Storage | Cloud Storage | `GCS` | `[(Cloud Storage)]` |
| Database | Cloud SQL | `Cloud SQL` | `[(Cloud SQL)]` |
| Database | Firestore | `Firestore` | `[(Firestore)]` |
| Database | BigQuery | `BigQuery` | `[(BigQuery)]` |
| Database | Memorystore | `Memorystore` | `[(Memorystore)]` |
| Networking | VPC | `VPC` | subgraph |
| Networking | Cloud LB | `Cloud LB` | `[Cloud Load Balancer]` |
| Networking | Cloud CDN | `Cloud CDN` | `((Cloud CDN))` |
| Networking | Cloud DNS | `Cloud DNS` | `((Cloud DNS))` |
| Security | IAM | `IAM` | `[[IAM]]` |
| Security | Secret Manager | `Secrets` | `[[Secret Manager]]` |
| Integration | Pub/Sub | `Pub/Sub` | `[Pub/Sub]` |
| Integration | Cloud Tasks | `Tasks` | `[Cloud Tasks]` |

---

## Color Coding by Category

Use consistent colors across cloud providers for the same service category:

```
# AWS Category Colors (as classDef)
classDef compute fill:#ED7100,stroke:#be5a00,color:#fff
classDef storage fill:#7AA116,stroke:#628112,color:#fff
classDef database fill:#C925D1,stroke:#a01ea7,color:#fff
classDef networking fill:#8C4FFF,stroke:#6f3fcc,color:#fff
classDef security fill:#DD344C,stroke:#b12a3d,color:#fff
classDef management fill:#E7157B,stroke:#b91163,color:#fff
classDef integration fill:#E7157B,stroke:#b91163,color:#fff
```

These colors match the official AWS icon category colors and work well for any cloud provider.

---

## Usage Tips

### Shape Conventions

Use Mermaid node shapes to convey service type:

| Shape | Syntax | Use For |
|-------|--------|---------|
| Rectangle | `[Label]` | Compute, general services |
| Rounded | `(Label)` | Processes, middleware |
| Stadium | `([Label])` | Entry points, endpoints |
| Cylinder | `[(Label)]` | Databases, storage |
| Circle | `((Label))` | Global/edge services (CDN, DNS) |
| Diamond | `{Label}` | Decisions, routing |
| Subroutine | `[[Label]]` | Security, identity services |
| Trapezoid | `[/Label\]` | Serverless, functions |
| Hexagon | `{{Label}}` | Orchestrators, hubs |

### Subgraph Conventions

Use subgraphs for infrastructure boundaries:

```mermaid
graph TD
    subgraph AWS["AWS Cloud"]
        subgraph VPC["VPC"]
            subgraph PubSub["Public Subnet"]
                ALB[ALB]
            end
            subgraph PrivSub["Private Subnet"]
                App[ECS]
            end
        end
    end
```

### Multi-Cloud Diagrams

Group each provider in its own subgraph with distinct styling:

```mermaid
graph LR
    subgraph AWS["AWS"]
        style AWS fill:#FF9900,stroke:#cc7a00,color:#fff
        S3[(S3)]
    end
    subgraph Azure["Azure"]
        style Azure fill:#0078D4,stroke:#0060aa,color:#fff
        Blob[(Blob)]
    end
    subgraph GCP["GCP"]
        style GCP fill:#4285F4,stroke:#3568c3,color:#fff
        GCS[(GCS)]
    end

    S3 -.->|Sync| Blob
    S3 -.->|Sync| GCS
```
