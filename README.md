# School Redistricting: How Much More Do Parents Pay For Quality Education, and How Can They Pay Less?


**Author:** Zixuan Zhou · University of Chicago  
**Contact:** <zixuanzhou@uchicago.edu>

---
Slides are available at: https://zixuanzhou.my.canva.site/shool-redistricting

## Project Overview
Proximity-based school‐assignment system creates large housing-price
premiums around high-performing schools. This ongoing project measures how historic attendance-boundary redraws reshape those
premiums using spatial difference-in-discontinuity design and Monte Carlo Simulations of alternative school boundary schemes to generate counterfactuals. 

Currently, the project is at the *proposal* stage. 

> **Preliminary findings:**  
> * We observe spatial co-location between "good" school districts (measured by test score percentile) and high housing prices, but good school districts are more randomly distributed, compared with tight clusters of high-value housing. 
> * Using cross-sectional data from 2019, we observe a significant premium for residential homes within "good" school districts (where the elementary school assigned to the district achieved the top 25% in test scores) compared with those in bottom-tier (bottom 25%) schools, holding other property characteristics constant. 
> * Several school districts in Chicago experience significant changes from 2014 to 2019, but the change did not happen at a large scale for elementary schools. 

![p1](images/OLS.png)

![p2](images/boundary.png)

---

## Repository Layout

```
.
├── README.md
├── images
├── initial-analysis
├── layout.txt
├── proposal
├── raw-data
│   ├── attendance-boundaries
│   ├── demographics
│   ├── housing-market
│   └── school-quality
└── temp-data
```

**Nagivating the repo:**
* Initial data analysis files can be found in `initial-analysis`
* Proposal files are located at `proposal`
* `raw-data` contains un-cleaned data used for this project. `temp-data` stores temporary data during data exploration and analysis. 


## Requirements
The following dependencies are required for this project.

```
geopandas==0.14.2
matplotlib==3.10.3
numpy==2.2.5
pandas==2.2.3
seaborn==0.13.2
Shapely==2.1.0
```

## Citing this Repo

Zhou, Z. (2025). *School Redistricting: How Much More Do Parents Pay For Quality Education, and How Can They Pay Less?*. GitHub. https://github.com/macs30200-s23/course-project-zixuanzzx01.git