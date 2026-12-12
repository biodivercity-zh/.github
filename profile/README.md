> **Note:** This GitHub page is currently a draft and work in progress. Its structure and content are preliminary and subject to change as the project evolves and team members contribute.

# Project Name

Description

## Main Repos

- [Logs](https://github.com/biodivercity-zh/Logs)
- [Meetings](https://github.com/biodivercity-zh/Meetings)
- Finance
- Legal
  
## External Links
Whitepaper: https://www.overleaf.com/project/6b13bea929f1a4a3123140dc

## Project Development Framework

The project is built around three interconnected pillars: **Research & Methodology**, **Technical Development**, and **Digital Product & Infrastructure**. Scientific knowledge informs the technical pipeline, while digital infrastructure and user-facing tools turn the results into a practical, integrated Green Assessment solution.

``` mermaid
flowchart TB
%%{init: {"flowchart": {"nodeSpacing": 15, "rankSpacing": 25}}}%%
    A["GREEN ASSESSMENT<br/>PROJECT DEVELOPMENT"]

    subgraph P1["1. RESEARCH & METHODOLOGY"]
        direction TB
        B1["Literature Review & Biodiversity Research"]
        B2["Identification of Relevant Indicators"]
        B3["Quantification Methods & Assessment Framework"]
        B1 --> B2 --> B3
    end

    subgraph P2["2. TECHNICAL DEVELOPMENT"]
        direction TB
        C1["Pipeline Architecture & Workflow Design"]
        C2["Data Processing, GIS & Machine Learning"]
        C3["Automation & Pipeline Integration"]
        C4["Testing, Validation & Refinement"]
        C1 --> C2 --> C3 --> C4
    end

    subgraph P3["3. DIGITAL PRODUCT & INFRASTRUCTURE"]
        direction TB
        D1["IT Infrastructure & Data Management"]
        D2["Cloud Infrastructure & Deployment"]
        D3["User Interface & Experience"]
        D4["Website & Client-Facing Visualization"]
        D1 --> D2 --> D3 --> D4
    end

    E["INTEGRATION & COLLABORATION<br/>Combining scientific knowledge, technical implementation<br/>and digital product development"]

    F["GREEN ASSESSMENT SOLUTION<br/>Automated assessment pipeline · Biodiversity metrics<br/>Visualizations · Client-ready outputs"]

    A --> B1
    A --> C1
    A --> D1

    B3 --> E
    C4 --> E
    D4 --> E
    E --> F

    B3 -. "Scientific requirements" .-> C2
    C4 -. "Technical outputs & requirements" .-> D3
```

## Technical Workflow

Overview of the end-to-end assessment pipeline, from drone data acquisition and 3D processing to automated segmentation, biodiversity quantification and final outputs. Serves as a guide for pipeline development and integration.

``` mermaid
flowchart LR
    A["1. DATA ACQUISITION<br/>Drone imagery"]
    A1["2. 3D POINT CLOUD<br/>Photogrammetry · WebODM"]
    B["3. PRE-PROCESSING<br/>Automated cloud cleaning<br/>Manual cloud cleaning<br/>Spatial alignment<br/>Data preparation"]

    subgraph S[" "]
        direction TB
        C1["4a. MANUAL ANNOTATION<br/>Manual point cloud<br/>annotation & classification"]
        C2["4b.1 ML-BASED ANNOTATION<br/>Model-based image segmentation<br/>Label prediction"]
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

    style S fill:none,stroke:none
```

### 1. Data Acquisition
Description
### 2. 3D Point Cloud
Description
### 3. Pre-Processing
Description
### 4. Annotation & Segmentation
Description
#### 4.a Manual Annotation
Description
#### 4.b.1 ML-based Annotation
Description
#### 4.b.2 Label Reprojection
Description
### 5. Post-Processing
Description
### 6. Quantification & Qualification
Description
### 7. Output & Visualization
Description

## Team & Responsibilities

The project is developed collaboratively, with each team member contributing across different areas. The responsibilities below highlight each member's primary focus and are not exclusive.

| Team Member | Role | Responsibilities |
|---|---|---|
| **Joel** | Literature Review, Communications & Partnerships | - Biodiversity research and scientific background<br>- Client acquisition and external relations<br>- Stakeholder communication and external meetings<br>- Data acquisition and coordination<br>- White paper development and documentation |
| **Timo** | Technical Development & Analysis | - End-to-end assessment pipeline development<br>- Workflow design and implementation<br>- Machine learning and data science<br>- 3D point-cloud processing<br>- Integration of relevant GIS related information<br>- Integration of quantitative and qualitative assessment|
| **Noé** | Digital Infrastructure & User Experience | - GitHub organization setup and access management<br>- Technical and cloud infrastructure<br>- Support for technical development<br>- User interface and experience development<br>- Client-facing presentation of results<br>- Website development and maintenance |

**Collaboration:** Data acquisition, research, external meetings, technical development and other project activities may involve multiple team members. Responsibilities are flexible and evolve with the project.


#### Old Documentation on Notion
[Notion - Project](https://app.notion.com/p/Project-Green-ASSessment-3a72f20d527580e59c31d2513fc379ef)
