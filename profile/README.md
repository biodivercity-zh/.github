# Project Name

Description

## Main Repos

- [Logs](https://github.com/biodivercity-zh/Logs)
- [Meetings](https://github.com/biodivercity-zh/Meetings)
- Finance
- Legal

## Tech - Workflow

``` mermaid
flowchart LR
    A["1. DATA ACQUISITION<br/>Drone imagery"]
    A1["2. PHOTOGRAMMETRY<br/>WebODM<br/>→ 3D point cloud"]
    B["3. PRE-PROCESSING<br/>Automated cloud cleaning<br/>Manual cloud cleaning<br/>Spatial alignment<br/>Data preparation"]

    subgraph S4["4. ANNOTATION & SEGMENTATION"]
        direction TB
        C1["4a. MANUAL ANNOTATION<br/>Manual point cloud<br/>annotation & classification"]
        C2["4b.1 ML-BASED SEGMENTATION<br/>Model-based image segmentation<br/>Label prediction"]
        C3["4b.2 LABEL REPROJECTION<br/>Reproject predicted labels<br/>onto 3D point cloud"]
        C2 --> C3
    end

    D["5. POST-PROCESSING<br/>Segmentation refinement<br/>Gaussian Splatting<br/>Result refinement"]
    E["6. QUANTIFICATION & QUALIFICATION<br/>Area · Volume · Abundance<br/>Diversity · Class composition<br/>Invasive species assessment"]
    F["7. OUTPUT & VISUALIZATION<br/>Assessment report<br/>Maps & statistics<br/>3D model visualization"]

    A --> A1 --> B
    B --> C1
    B --> C2
    C1 --> D
    C3 --> D
    D --> E --> F
```

### 1.

## Team & Responsibilities

| Team Member | Role | Responsibilities |
|---|---|---|
| **Joel** | Research, Communications & Partnerships | **Research:** Biodiversity research and scientific background. **External Relations:** Client acquisition, stakeholder communication and external meetings. **Data Acquisition:** Coordination and collection of project data. **Documentation:** White paper development and project communication. |
| **Timo** | Data Science & Technical Development | **Pipeline Development:** Design and implementation of the end-to-end assessment workflow. **Machine Learning & Data Science:** Model development, segmentation and analytical methods. **3D & GIS Processing:** Point-cloud processing, spatial alignment and integration of GIS data. **Analysis & Outputs:** Gaussian Splatting, segmentation refinement, and practical implementation of quantitative and qualitative assessments. |
| **Noé** | Digital Infrastructure & User Experience | **Project Infrastructure:** GitHub organization setup, repository administration and access management. **Technical Infrastructure:** Potential cloud infrastructure management and support for technical development. **User Experience & Presentation:** Future development of user interfaces and client-facing presentation of assessment results. **Web Presence:** Website development and maintenance. |


#### Old Documentation on Notion
[Notion - Project](https://app.notion.com/p/Project-Green-ASSessment-3a72f20d527580e59c31d2513fc379ef)
