# Project Name



## Main Repos

- [Logs](https://github.com/biodivercity-zh/Logs)
- [Meetings](https://github.com/biodivercity-zh/Meetings)
- Finance
- Legal

## Workflow

``` mermaid
flowchart LR
    A["1. DATA ACQUISITION<br/>Drone imagery"]

    A1["2. PHOTOGRAMMETRY<br/>WebODM<br/>→ 3D point cloud"]

    B["3. PRE-PROCESSING<br/>Automated cloud cleaning<br/>Manual cloud cleaning<br/>Spatial alignment<br/>Data preparation"]

    C1["4a. MANUAL ANNOTATION<br/>Manual point cloud<br/>annotation & classification"]

    C2["4b. ML-BASED SEGMENTATION<br/>Model-based segmentation<br/>Annotation & classification"]

    D["5. POST-PROCESSING<br/>Segmentation refinement<br/>Gaussian Splatting<br/>Result refinement"]

    E["6. QUANTIFICATION & QUALIFICATION<br/>Area · Volume · Abundance<br/>Diversity · Class composition<br/>Invasive species assessment"]

    F["7. OUTPUT & VISUALIZATION<br/>Assessment report<br/>Maps & statistics<br/>3D model visualization"]

    A --> A1 --> B
    B --> C1
    B --> C2
    C1 --> D
    C2 --> D
    D --> E --> F
```
## Team

#### Old Documentation on Notion
[Notion - Project](https://app.notion.com/p/Project-Green-ASSessment-3a72f20d527580e59c31d2513fc379ef)
