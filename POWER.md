---
name: "mermaid"
displayName: "Mermaid Diagrams"
description: "Create Mermaid diagram code (.mmd) for architecture diagrams, flowcharts, sequence diagrams, class diagrams, and more"
keywords: ["mermaid", "diagram", "architecture", "flowchart", "sequence", "class", "state", "gantt", "er", "pie", "mindmap"]
---

# Mermaid Diagram Power

Create professional diagrams using Mermaid's text-based syntax.

## Output Format

Mermaid files are plain text with `.mmd` or `.md` extension (inside a ```mermaid code block):

```mermaid
graph LR
    A[Start] --> B[Process] --> C[End]
```

## Core Diagram Types

### Flowchart (graph)

```mermaid
graph TD
    A[Rectangle] --> B(Rounded)
    B --> C{Decision}
    C -->|Yes| D[Result 1]
    C -->|No| E[Result 2]
```

**Direction keywords:**
- `TD` / `TB` — Top to Bottom
- `BT` — Bottom to Top
- `LR` — Left to Right
- `RL` — Right to Left

**Node shapes:**
```
A[Rectangle]
B(Rounded Rectangle)
C([Stadium])
D[[Subroutine]]
E[(Database / Cylinder)]
F((Circle))
G{Diamond / Decision}
H{{Hexagon}}
I[/Parallelogram/]
J[\Parallelogram Alt\]
K[/Trapezoid\]
L[\Trapezoid Alt/]
```

**Link/Arrow types:**
```
A --> B          Solid arrow
A --- B          Solid line (no arrow)
A -.-> B         Dotted arrow
A -.- B          Dotted line
A ==> B          Thick arrow
A === B          Thick line
A --text--> B    Arrow with label
A --|text|--- B  Line with label
A ~~~B           Invisible link (spacing)
```

### Sequence Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant API as API Gateway
    participant S as Service
    participant DB as Database

    U->>API: HTTP Request
    activate API
    API->>S: Forward Request
    activate S
    S->>DB: Query
    DB-->>S: Results
    S-->>API: Response
    deactivate S
    API-->>U: HTTP Response
    deactivate API
```

**Arrow types:**
```
->>    Solid with arrowhead
-->>   Dashed with arrowhead
-x     Solid with cross
--x    Dashed with cross
-)     Solid with open arrow (async)
--)    Dashed with open arrow (async)
```

**Features:**
```
activate Actor     Activation bar start
deactivate Actor   Activation bar end
Note over A,B: text   Note spanning actors
Note right of A: text Note to the right
loop Loop text         Loop block
    A->>B: message
end
alt Condition
    A->>B: message
else Other
    A->>C: message
end
opt Optional
    A->>B: message
end
par Parallel
    A->>B: message
and
    A->>C: message
end
rect rgb(200, 220, 255)   Colored background
    A->>B: message
end
```

### Class Diagram

```mermaid
classDiagram
    class Animal {
        +String name
        +int age
        +makeSound() void
    }
    class Dog {
        +fetch() void
    }
    class Cat {
        +purr() void
    }
    Animal <|-- Dog
    Animal <|-- Cat
```

**Relationships:**
```
A <|-- B    Inheritance
A *-- B     Composition
A o-- B     Aggregation
A --> B     Association
A -- B      Link (solid)
A ..> B     Dependency
A ..|> B    Realization
```

**Cardinality:**
```
A "1" --> "many" B
A "1..*" --> "0..1" B
```

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Processing : Start
    Processing --> Success : Complete
    Processing --> Error : Fail
    Success --> [*]
    Error --> Idle : Retry
```

**Features:**
```
state "Long name" as s1
state CompositeState {
    [*] --> inner1
    inner1 --> inner2
}
<<choice>> choiceNode
<<fork>> forkNode
<<join>> joinNode
```

### Entity Relationship (ER) Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE_ITEM : contains
    PRODUCT ||--o{ LINE_ITEM : "is in"
    CUSTOMER {
        int id PK
        string name
        string email
    }
    ORDER {
        int id PK
        date created
        int customer_id FK
    }
```

**Relationship types:**
```
||--||   One to one
||--o{   One to zero or more
||--|{   One to one or more
}o--o{   Zero or more to zero or more
```

### Gantt Chart

```mermaid
gantt
    title Project Timeline
    dateFormat YYYY-MM-DD
    section Planning
        Requirements  :a1, 2025-01-01, 14d
        Design        :a2, after a1, 10d
    section Development
        Backend       :b1, after a2, 21d
        Frontend      :b2, after a2, 21d
    section Testing
        QA            :c1, after b1, 14d
```

### Pie Chart

```mermaid
pie title Traffic Distribution
    "API Gateway" : 45
    "Direct" : 30
    "CDN" : 25
```

### Mindmap

```mermaid
mindmap
    root((System))
        Frontend
            React
            Next.js
        Backend
            Node.js
            Python
        Database
            PostgreSQL
            Redis
        Infrastructure
            AWS
            Docker
```

### C4 Diagram (Context)

```mermaid
C4Context
    title System Context Diagram

    Person(user, "User", "End user of the system")
    System(system, "Main System", "Core application")
    System_Ext(email, "Email Service", "Sends emails")
    SystemDb(db, "Database", "Stores data")

    Rel(user, system, "Uses", "HTTPS")
    Rel(system, email, "Sends emails", "SMTP")
    Rel(system, db, "Reads/Writes", "TCP")
```

## Subgraphs (Grouping)

```mermaid
graph LR
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph Public["Public Subnet"]
            ALB[Load Balancer]
        end
        subgraph Private["Private Subnet"]
            App[App Server]
            DB[(Database)]
        end
    end
    Internet((Internet)) --> ALB
    ALB --> App
    App --> DB
```

## Styling

### Inline Styles

```mermaid
graph LR
    A[Start]:::primary --> B[Process]:::secondary --> C[End]:::success

    classDef primary fill:#0066CC,stroke:#0052a3,color:#fff
    classDef secondary fill:#FFB800,stroke:#cc9400,color:#333
    classDef success fill:#00CC00,stroke:#009900,color:#fff
    classDef danger fill:#FF0000,stroke:#cc0000,color:#fff
    classDef grey fill:#f5f5f5,stroke:#666,color:#333
```

### Standard Color Palette

```
classDef blue fill:#dae8fc,stroke:#6c8ebf,color:#333
classDef green fill:#d5e8d4,stroke:#82b366,color:#333
classDef yellow fill:#fff2cc,stroke:#d6b656,color:#333
classDef orange fill:#ffe6cc,stroke:#d79b00,color:#333
classDef red fill:#f8cecc,stroke:#b85450,color:#333
classDef purple fill:#e1d5e7,stroke:#9673a6,color:#333
classDef grey fill:#f5f5f5,stroke:#666,color:#333
```

### Link Styling

```mermaid
graph LR
    A --> B --> C
    linkStyle 0 stroke:#ff0000,stroke-width:2px
    linkStyle 1 stroke:#00ff00,stroke-width:2px,stroke-dasharray:5 5
```

## Company Branding (Customisable)

Edit `steering/branding.md` to set your organisation's colours and styles.

**Default brand placeholders:**
```
classDef primary fill:#0066CC,stroke:#0052a3,color:#fff
classDef secondary fill:#FFB800,stroke:#cc9400,color:#333
classDef dark fill:#1a1a2e,stroke:#1a1a2e,color:#fff
classDef lightBg fill:#f0f4f8,stroke:#0066CC,color:#333
```

See `steering/branding.md` for full customisation instructions.

## Best Practices

1. **Unique IDs**: Every node needs a unique identifier
2. **Direction**: Choose LR for flows, TD for hierarchies
3. **Labels**: Keep node text concise; use notes for details
4. **Subgraphs**: Group related elements logically
5. **Styling**: Use classDef for consistent colors; max 5-6 classes
6. **Spacing**: Use invisible links (`~~~`) to control layout when needed
7. **Readability**: Break complex diagrams into multiple smaller ones

## Workflow

1. Determine diagram type (flowchart, sequence, class, etc.)
2. Define direction and layout
3. Create nodes with unique IDs and labels
4. Add connections/relationships
5. Group with subgraphs if needed
6. Apply styling with classDef
7. Save as `.mmd` file or embed in Markdown

## References

For advanced patterns and styling, see:
- `steering/architecture-patterns.md` — Common architecture diagram layouts
- `steering/style-guide.md` — Extended styling options and theming
- `steering/cloud-icons.md` — Cloud service naming conventions for labels
- `steering/branding.md` — Company branding customisation guide
