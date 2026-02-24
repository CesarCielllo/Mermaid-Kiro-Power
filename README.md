# Mermaid Diagram Power for Kiro

A Kiro Power that enables AI-assisted creation of professional Mermaid diagrams. This Power teaches Kiro how to generate valid Mermaid syntax for architecture diagrams, flowcharts, sequence diagrams, class diagrams, and more.

## What is a Kiro Power?

Kiro Powers are structured prompts and reference materials that extend Kiro's capabilities in specific domains. When this Power is loaded into Kiro's context, it gains the ability to produce valid Mermaid code that can be rendered in any Mermaid-compatible tool.

## Features

- **Native Mermaid syntax** — Output renders in GitHub, VS Code, Notion, and any Mermaid viewer
- **Multiple diagram types** — Flowcharts, sequence, class, state, ER, Gantt, pie, mindmap, C4
- **Architecture patterns** — Pre-built layouts for common diagram types
- **Customisable branding** — Easily adapt colours to match your organisation
- **Cloud service labels** — AWS, Azure, GCP naming conventions for architecture diagrams

## Quick Start

### For Kiro Users

1. Add the Mermaid Kiro Power:
   - Go to Powers > Add Custom Power > import from url, folder or build your own
   - Select git url or your local folder where you have cloned this Power

2. Select the Mermaid Diagrams Power, click on Try Power
3. In Kiro Chat Window, ask Kiro to create diagrams:

```
Create a Mermaid sequence diagram showing user authentication flow
with login, token validation, and session management.
```

## Hints & Tips

Provide detailed context to Kiro in the chat window. Discuss the architecture requirements first, iterate until it fits your needs, then ask Kiro to generate the Mermaid diagram.

## Repository Structure

```
Mermaid-Kiro-Power/
├── POWER.md                           # Main Power (required)
├── README.md                          # This file
└── steering/
    ├── architecture-patterns.md       # Common diagram layouts
    ├── branding.md                    # Company colour customisation
    ├── cloud-icons.md                 # Cloud service label conventions
    └── style-guide.md                 # Themes, styling, and advanced options
```

## Example Outputs

The Power can generate diagrams for:

- **Cloud architecture** — Multi-region deployments with subgraphs
- **Sequence flows** — API calls, authentication, microservice communication
- **Class diagrams** — Domain models, design patterns
- **State machines** — Workflow states, order lifecycles
- **ER diagrams** — Database schemas and relationships
- **CI/CD pipelines** — Build, test, deploy stages
- **Gantt charts** — Project timelines and milestones
- **Mindmaps** — Technology stacks, feature breakdowns

## Customising for Your Organisation

### Adding Your Brand Colours

Edit `steering/branding.md` to define your organisation's colours:

```
classDef primary fill:#YOUR_PRIMARY,stroke:#YOUR_DARKER,color:#fff
classDef secondary fill:#YOUR_ACCENT,stroke:#YOUR_DARKER,color:#333
```

See `steering/branding.md` for full instructions and industry examples.

## Rendering Mermaid Diagrams

Mermaid diagrams can be rendered in:

- **GitHub** — Natively in `.md` files inside ```mermaid code blocks
- **VS Code** — With [Markdown Preview Mermaid Support](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid) extension
- **Mermaid Live Editor** — [mermaid.live](https://mermaid.live/)
- **Notion** — Native support in code blocks
- **Confluence** — With Mermaid plugin
- **CLI** — [mermaid-cli](https://github.com/mermaid-js/mermaid-cli) (`mmdc`) for PNG/SVG export

## Tips for Best Results

1. **Be specific about diagram type** — "flowchart", "sequence diagram", "class diagram"
2. **Specify direction** — "left to right", "top to bottom"
3. **Name your components** — Give specific service/entity names
4. **Specify cloud provider** — For correct service naming in architecture diagrams
5. **Request styling** — "Use color coding for different layers"
6. **Mention grouping** — "Group services by VPC/subnet/environment"

## Contributing

Contributions welcome! Areas for expansion:

- Additional diagram type patterns
- Industry-specific templates
- Theme presets
- Integration examples

## Licence

MIT — Use freely, attribution appreciated.

## Acknowledgements

- Inspired by [Drawio-Kiro-Power](https://github.com/) and [scarr05/claude-skills-pub](https://github.com/scarr05/claude-skills-pub)
- [Mermaid.js](https://mermaid.js.org/) — Excellent open-source diagramming tool
- [Mermaid Live Editor](https://mermaid.live/) — Online editor and renderer
