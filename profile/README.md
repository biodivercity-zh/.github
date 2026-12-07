# Project Name

## Workflow

``` mermaid
flowchart TB
    subgraph ROW1[" "]
        direction LR
        A["1. DATA ACQUISITION<br/>Drone imagery"]
        B["2. PHOTOGRAMMETRY<br/>WebODM<br/>3D point cloud"]
        C["3. PRE-PROCESSING<br/>Automated & manual cloud cleaning<br/>Spatial alignment<br/>Data preparation"]
        D["4. ANNOTATION & SEGMENTATION<br/>Manual annotation<br/>ML-based segmentation"]
        A --> B --> C --> D
    end

    subgraph ROW2[" "]
        direction LR
        E["5. POST-PROCESSING<br/>Segmentation refinement<br/>Gaussian Splatting"]
        F["6. QUANTIFICATION & QUALIFICATION<br/>Area · Volume · Abundance<br/>Diversity · Class composition<br/>Invasive species assessment"]
        G["7. OUTPUT & VISUALIZATION<br/>Assessment report<br/>Maps & statistics<br/>3D model visualization"]
        E --> F --> G
    end

    D --> E

    style ROW1 fill:none,stroke:none
    style ROW2 fill:none,stroke:none
```

## Main Repos

- [Logs](https://github.com/biodivercity-zh/Logs)
- [Meetings](https://github.com/biodivercity-zh/Meetings)
- Finance
- Legal

## Team

## Old Documentation on Notion
[Notion - Project](https://app.notion.com/p/Project-Green-ASSessment-3a72f20d527580e59c31d2513fc379ef)
