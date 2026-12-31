# Kranialux · Visual Capture

**Public taxonomy preview · In development**

Experimental photography, spatial capture and analytical visual studies. This page presents the planned creative workflow and taxonomy. Taxonomy and workflow design are being validated; the generative application is not publicly released. No model checkpoints, weights or inference access are distributed here.

## Taxonomy map

```mermaid
%%{init: {"themeCSS":""}}%%
flowchart TD
  subgraph BlackCanvas[" "]
  P["Kranialux · Visual Capture"]
  P --> F0["Experimental Photography"]
  P --> F1["Spatial Capture & Reconstruction"]
  P --> F2["Forensic Studies"]
  P --> F3["Experimental Recomposition"]
  P --> F4["Research Documentation"]
  F0 --> V1["Visible-Light Photography"]
  F0 --> V2["Infrared Photography"]
  classDef default fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef hub fill:transparent,stroke:#FFFFFF,color:#FFFFFF,stroke-width:2px;
  classDef agent fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef project fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef capability fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef department fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef tool fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef process fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef result fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef system fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  linkStyle default stroke:#FF6A00,stroke-width:2px;
  end
  style BlackCanvas fill:#000000,stroke:#000000,filter:none;
```

The branches show creative families. The two leaves illustrate variants of the first family, not the complete catalog.

## How the planned workflow is organized

```mermaid
%%{init: {"themeCSS":""}}%%
flowchart LR
  subgraph BlackCanvas[" "]
  A[Project] --> B[Family & variant]
  B --> C[View & style]
  R[Optional reference image] --> D[Reference roles]
  C --> E[Prompt composition]
  D --> E
  E --> F[Text-to-image or image-to-image plan]
  classDef default fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef hub fill:transparent,stroke:#FFFFFF,color:#FFFFFF,stroke-width:2px;
  classDef agent fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef project fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef capability fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef department fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef tool fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef process fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef result fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  classDef system fill:transparent,stroke:#FF6A00,color:#FF6A00,stroke-width:2px;
  linkStyle default stroke:#FF6A00,stroke-width:2px;
  end
  style BlackCanvas fill:#000000,stroke:#000000,filter:none;
```

- **Text-to-image:** describe the creative intent and choose a family, variant, view and style.
- **Image-to-image:** add an explicitly scoped reference and specify what to preserve or adapt.
- **Project priorities:** Optical evidence, perspective, surface detail and documented capture methods.
- **Prompt plan:** combine the selected intent with preservation and exclusion constraints; compatibility depends on the eventual executor.

## Status

This is a documentation-only preview. The taxonomy is subject to revision during validation. No downloadable checkpoints, model weights, generation service or released application are included. A public release may follow after qualification.

## Graph color convention

Project accent: `#FF6A00`. Graph nodes use a neutral dark surface, with the project accent on outlines, labels and arrows. Arrow labels and direction carry the relationship meaning. White is reserved for exceptional critical highlights; it is not a project color.
