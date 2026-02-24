# Mermaid Style Guide

Extended styling options, theming, and advanced patterns.

## Table of Contents

1. [Themes](#themes)
2. [Node Styling](#node-styling)
3. [Link Styling](#link-styling)
4. [Subgraph Styling](#subgraph-styling)
5. [Status Indicators](#status-indicators)
6. [Legend Patterns](#legend-patterns)
7. [Advanced Features](#advanced-features)

---

## Themes

Mermaid supports built-in themes via `init` directive:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {
    'primaryColor': '#0066CC',
    'primaryTextColor': '#fff',
    'primaryBorderColor': '#0052a3',
    'lineColor': '#666',
    'secondaryColor': '#FFB800',
    'tertiaryColor': '#f0f4f8'
}}}%%
graph TD
    A[Themed Node] --> B[Another Node]
```

### Built-in Themes

| Theme | Description |
|-------|-------------|
| `default` | Standard Mermaid colors |
| `dark` | Dark background |
| `forest` | Green tones |
| `neutral` | Grayscale |
| `base` | Customisable base (use with `themeVariables`) |

### Common Theme Variables

```
primaryColor        — Main node fill
primaryTextColor    — Text on primary nodes
primaryBorderColor  — Primary node border
lineColor           — Arrow/line color
secondaryColor      — Secondary node fill
tertiaryColor       — Background/tertiary fill
fontFamily          — Font (e.g., 'Arial', 'monospace')
fontSize            — Base font size (e.g., '14px')
```

---

## Node Styling

### classDef (Recommended)

Define reusable styles and apply to nodes:

```mermaid
graph LR
    A[Node A]:::styleA --> B[Node B]:::styleB

    classDef styleA fill:#0066CC,stroke:#0052a3,color:#fff,stroke-width:2px
    classDef styleB fill:#FFB800,stroke:#cc9400,color:#333,stroke-width:2px,stroke-dasharray:5 5
```

### Available Style Properties

| Property | Example | Description |
|----------|---------|-------------|
| `fill` | `fill:#0066CC` | Background color |
| `stroke` | `stroke:#0052a3` | Border color |
| `color` | `color:#fff` | Text color |
| `stroke-width` | `stroke-width:2px` | Border thickness |
| `stroke-dasharray` | `stroke-dasharray:5 5` | Dashed border |
| `font-size` | `font-size:14px` | Text size |
| `font-weight` | `font-weight:bold` | Text weight |
| `rx` | `rx:10` | Border radius (rounded corners) |

### Applying Classes

```
# Inline (single node)
A[Label]:::className

# Separate statement (multiple nodes)
class A,B,C className

# Default class (all nodes)
classDef default fill:#f5f5f5,stroke:#666,color:#333
```

---

## Link Styling

### linkStyle by Index

Links are indexed in order of appearance (0-based):

```mermaid
graph LR
    A --> B --> C --> D

    linkStyle 0 stroke:#ff0000,stroke-width:3px
    linkStyle 1 stroke:#00ff00,stroke-width:2px,stroke-dasharray:5 5
    linkStyle 2 stroke:#0000ff,stroke-width:2px
```

### Arrow Labels with Styling

```mermaid
graph LR
    A -->|HTTPS| B
    B -->|gRPC| C
    C -.->|Async| D
    D ==>|Batch| E
```

---

## Subgraph Styling

### Inline Style

```mermaid
graph TD
    subgraph VPC["VPC"]
        style VPC fill:#E9F3E6,stroke:#7AA116,color:#333
        A[Service A]
        B[Service B]
    end
```

### Nested Subgraphs

```mermaid
graph TD
    subgraph Cloud["AWS Cloud"]
        style Cloud fill:none,stroke:#AAB7B8,stroke-dasharray:5 5
        subgraph Region["us-east-1"]
            style Region fill:none,stroke:#00A4A6,stroke-dasharray:5 5
            subgraph VPC["VPC"]
                style VPC fill:none,stroke:#8C4FFF
                A[EC2]
            end
        end
    end
```

---

## Status Indicators

### Using Emoji

```mermaid
graph LR
    A["🟢 Production (Active)"]:::active
    B["⚪ DR (Standby)"]:::standby
    C["🔴 Deprecated"]:::deprecated
    D["🟡 Maintenance"]:::warning

    classDef active fill:#d5e8d4,stroke:#82b366
    classDef standby fill:#f5f5f5,stroke:#999
    classDef deprecated fill:#f8cecc,stroke:#b85450
    classDef warning fill:#fff2cc,stroke:#d6b656
```

### Using Shapes as Indicators

```mermaid
graph LR
    subgraph Status
        S1(("🟢")):::green
        S2(("🔴")):::red
        S3(("🟡")):::yellow
    end

    classDef green fill:#00CC00,stroke:#009900,color:#fff
    classDef red fill:#FF0000,stroke:#cc0000,color:#fff
    classDef yellow fill:#FFCC00,stroke:#cc9900,color:#333
```

---

## Legend Patterns

### Flowchart Legend

Add a legend as a disconnected subgraph:

```mermaid
graph TD
    subgraph Legend
        direction LR
        L1[Compute]:::compute ~~~ L2[(Database)]:::db ~~~ L3[Network]:::net
    end

    classDef compute fill:#ED7100,stroke:#be5a00,color:#fff
    classDef db fill:#C925D1,stroke:#a01ea7,color:#fff
    classDef net fill:#8C4FFF,stroke:#6f3fcc,color:#fff
```

### Sequence Diagram Notes as Legend

```mermaid
sequenceDiagram
    Note over Client,DB: 🟢 Sync  🔵 Async  🔴 Error
    Client->>API: Request
    API->>DB: Query
    DB-->>API: Response
    API-->>Client: Result
```

---

## Advanced Features

### Click Events (Interactive)

```mermaid
graph LR
    A[AWS Console] --> B[Documentation]
    click A "https://console.aws.amazon.com" "Open AWS Console" _blank
    click B "https://docs.aws.amazon.com" "Open Docs" _blank
```

### Tooltips

```mermaid
graph LR
    A[Hover Me]
    B[And Me]
    A --> B
```

### Font Awesome Icons (if supported)

```mermaid
graph TD
    A["fa:fa-server Server"]
    B["fa:fa-database Database"]
    C["fa:fa-cloud Cloud"]
    A --> B --> C
```

Note: Font Awesome support depends on the renderer.

### Markdown in Labels (v10.9+)

```mermaid
graph TD
    A["`**Bold Title**
    _Subtitle_
    Details here`"]
```

---

## Rendering Size and Layout

### Controlling Diagram Width

Use the `init` directive:

```
%%{init: {'flowchart': {'width': '100%'}}}%%
```

### Controlling Curve Style

```
%%{init: {'flowchart': {'curve': 'basis'}}}%%
```

Options: `basis`, `linear`, `monotoneX`, `monotoneY`, `natural`, `step`, `stepAfter`, `stepBefore`

### Padding and Margins

```
%%{init: {'flowchart': {'padding': 20}}}%%
```

---

## Export Formats

Using `mermaid-cli` (`mmdc`):

```bash
# PNG
mmdc -i diagram.mmd -o diagram.png -w 1920

# SVG
mmdc -i diagram.mmd -o diagram.svg

# PDF
mmdc -i diagram.mmd -o diagram.pdf

# With custom theme
mmdc -i diagram.mmd -o diagram.png -t dark

# With custom CSS
mmdc -i diagram.mmd -o diagram.png -C custom.css
```
