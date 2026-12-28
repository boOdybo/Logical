# Logic Gates — Arabic Educational Website

**Digital logic · collaborative teaching resource**

Arabic material introducing digital logic gates, truth tables and examples for a team project.

## 01 · Presentation learning flow

Conceptual learning sequence for the team teaching site. The adjacent simulator is a separate bundled reference and is not attributed as original work.

```mermaid
flowchart LR
    S0["Binary logic inputs"]:::input
    S1["AND / OR / NOT"]:::logic
    S2["Truth-table explanations"]:::logic
    S3["NAND, NOR, XOR, XNOR"]:::logic
    S4["Practical logic examples"]:::output
    S0 --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    classDef input fill:#123E43,stroke:#2DD4BF,color:#E6FFFB,stroke-width:2px
    classDef logic fill:#173C62,stroke:#60A5FA,color:#EFF6FF,stroke-width:2px
    classDef data fill:#553E20,stroke:#F59E0B,color:#FFF7DB,stroke-width:2px
    classDef output fill:#184A36,stroke:#4ADE80,color:#ECFDF5,stroke-width:2px
    classDef guard fill:#334155,stroke:#94A3B8,color:#F1F5F9,stroke-width:2px
```

**Color key:** Teal = input · Blue = processing / learning · Amber = reference / storage · Green = output · Slate = review / constraints

## 02 · Presentation coverage

- AND, OR and NOT logic gates.
- NAND, NOR, XOR and XNOR truth-table concepts.
- An adjacent simulator directory for reference; it is a separate bundled component.

## 03 · View the existing presentation

[Open the published site](https://boodybo.github.io/Logical/) or open [`index.html`](index.html) locally in a modern browser. Keep the adjacent asset structure intact.

## 04 · Project scope and attribution

The source identifies a team project; preserve team attribution and verify the bundled simulator's license and existing media rights before reuse. Do not represent the simulator itself as original work.
