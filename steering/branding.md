# Company Branding Configuration (Mermaid)

This file defines organisation-specific colours and styles for Mermaid diagrams. Customise these values to match your company's brand guidelines.

## How to Customise

1. Replace the placeholder hex codes with your company colours
2. Copy the `classDef` lines into your diagrams
3. Apply classes to nodes with `:::className` or `class NodeId className`

---

## Brand Color Definitions

### Primary Brand Colors

Replace these with your organisation's colours:

```
# Primary (main brand color — headers, key elements)
classDef primary fill:#0066CC,stroke:#0052a3,color:#fff

# Secondary (accent color — highlights, call-to-action elements)
classDef secondary fill:#FFB800,stroke:#cc9400,color:#333

# Dark (footers, dark backgrounds)
classDef dark fill:#1a1a2e,stroke:#1a1a2e,color:#fff

# Light Background (containers, zones)
classDef lightBg fill:#f0f4f8,stroke:#0066CC,color:#333
```

### Calculating Stroke Colors

Stroke colors should be ~20% darker than fill colors:

| Fill Color | Stroke Calculation | Result |
|------------|-------------------|--------|
| `#0066CC` | Multiply each RGB by 0.8 | `#0052a3` |
| `#FFB800` | Multiply each RGB by 0.8 | `#cc9400` |

---

## Standard Brand Applications

### Branded Flowchart Example

```mermaid
graph LR
    A[Source System]:::lightBg --> B[Your Platform]:::primary --> C[Target System]:::lightBg
    B --> D[Analytics]:::secondary

    classDef primary fill:#0066CC,stroke:#0052a3,color:#fff
    classDef secondary fill:#FFB800,stroke:#cc9400,color:#333
    classDef lightBg fill:#f0f4f8,stroke:#0066CC,color:#333
```

### Branded Sequence Diagram

Sequence diagrams use `rect` for colored backgrounds:

```mermaid
sequenceDiagram
    rect rgb(0, 102, 204)
        Note over Client,Server: Your Platform
        Client->>Server: Request
        Server-->>Client: Response
    end
```

### Subgraph Styling

Subgraphs can be styled to match brand:

```mermaid
graph TD
    subgraph Platform["Your Platform"]
        style Platform fill:#0066CC,stroke:#0052a3,color:#fff
        A[Service A]
        B[Service B]
    end
```

---

## Example Brand Configurations

### Tech Company (Blue/Orange)

```
classDef primary fill:#0066CC,stroke:#0052a3,color:#fff
classDef secondary fill:#FF6B00,stroke:#cc5500,color:#fff
classDef dark fill:#1a1a2e,stroke:#1a1a2e,color:#fff
classDef lightBg fill:#e8f4fc,stroke:#0066CC,color:#333
```

### Healthcare (Teal/Green)

```
classDef primary fill:#008B8B,stroke:#006f6f,color:#fff
classDef secondary fill:#90EE90,stroke:#73be73,color:#333
classDef dark fill:#2F4F4F,stroke:#2F4F4F,color:#fff
classDef lightBg fill:#E0FFFF,stroke:#008B8B,color:#333
```

### Finance (Navy/Gold)

```
classDef primary fill:#1B365D,stroke:#162b4a,color:#fff
classDef secondary fill:#C5A572,stroke:#9e845b,color:#333
classDef dark fill:#0D1B2A,stroke:#0D1B2A,color:#fff
classDef lightBg fill:#F5F5F0,stroke:#1B365D,color:#333
```

### Government/Public Sector (Dark Blue/Red)

```
classDef primary fill:#003366,stroke:#002952,color:#fff
classDef secondary fill:#CC0000,stroke:#a30000,color:#fff
classDef dark fill:#1C1C1C,stroke:#1C1C1C,color:#fff
classDef lightBg fill:#F0F0F0,stroke:#003366,color:#333
```

---

## Color Accessibility Notes

1. **Contrast ratio**: Ensure text has sufficient contrast against fill (WCAG AA minimum 4.5:1)
2. **Color blindness**: Don't rely solely on color — use labels and shapes
3. **Print-friendly**: Test diagrams in grayscale
4. **Consistent meaning**: Same colors = same concepts across all diagrams

---

## Quick Reference: classDef Snippets

Copy-paste ready:

```
# Brand classes
classDef primary fill:#0066CC,stroke:#0052a3,color:#fff
classDef secondary fill:#FFB800,stroke:#cc9400,color:#333
classDef dark fill:#1a1a2e,stroke:#1a1a2e,color:#fff
classDef lightBg fill:#f0f4f8,stroke:#0066CC,color:#333

# Standard palette
classDef blue fill:#dae8fc,stroke:#6c8ebf,color:#333
classDef green fill:#d5e8d4,stroke:#82b366,color:#333
classDef yellow fill:#fff2cc,stroke:#d6b656,color:#333
classDef orange fill:#ffe6cc,stroke:#d79b00,color:#333
classDef red fill:#f8cecc,stroke:#b85450,color:#333
classDef purple fill:#e1d5e7,stroke:#9673a6,color:#333
classDef grey fill:#f5f5f5,stroke:#666,color:#333
```
