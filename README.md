# **Mapping Fire Aftermath in Python: Burn Scars and Environmental Justice**
<img width="2332" height="1555" alt="socalfires_amo_20250111_lrg" src="https://github.com/user-attachments/assets/ed090f81-3545-4e28-abca-9b5ec6bafc9a" />
[Source: NASA [https://science.nasa.gov/earth/earth-observatory/smoke-streams-from-palisades-and-eaton-fires-153813/]

#### Author: 

Karla Ramos [[GitHub Profile](https://github.com/Karlavramos)]

## General Summary
When a wildfire burns, the first question is where. The harder question is who. This repository houses this analysis in two notebooks:  

**fires_eji_analysis**: Using false-color satellite imagery, I map the burn scars of the Eaton and Palisades Fires. This lays the foundation by showing the physical footprint of each fire. I combine the fire perimeters with the CDC's Environmental Justice Index to look at who lives inside the impacted area, and how the communities are affected by each fire differ. Analysis was done to prepare for a blog post on my personal website: 

**la_fires_false_color_analysis**: The original false-color satellite imagery of the Eaton and Palisades Fires for MEDS EDS 220 course for homework assignment #4. This was used as the foundation for the blog post and final project. 

## Repository Contents

```{r}

eaton-palisades-fires-analysis
└───README.md
└───fires_eji_analysis.ipynb   
└───fire_scars_false_color_analysis.ipynb 
└───.gitignore
```

## Data
**Landsat Collection 2 Level-2 [Landsat 8 satellite]**

The first dataset was retrieved from the Microsoft Planetary Computer data catalog and clipped to an area surrounding the fire perimeters. This data should be used for visualization and educational purposes only and can be accessed as landsat8-2025-02-23-palisades-eaton.nc in the course shared data Google Drive.

**Fire Perimeters** 
The fire perimeters for the Eaton and Palisades fires was made available by Los Angeles county. This layer contains fire perimeters/boundaries for Eaton and Palisades fires sourced from CAL FIRE. The Eaton and Palisades fire perimeter were pulled from CAL FIRE's Historical Fire Perimeter Dataset. 

**Environmental Justice Index** 
The EJI ranks every census tract in the United States on 36 environmental, social and health factors, grouped into three modules:

- Social vulnerability: racial/ethnic minority status, socioeconomic status, household characteristics and housing type.
- Environmental burden: air pollution, potentially hazardous and toxic sites, built environment, transportation infrastructure and water pollution.
- Health vulnerability: pre-existing chronic disease burden.
  

## References
Davies, I. P., Haugo, R. D., Robertson, J. C., & Levin, P. S. (2018). The unequal vulnerability of communities of color to wildfire. PLOS ONE, 13(11), e0205825. https://doi.org/10.1371/journal.pone.0205825Microsoft planetary computer. (2024). 

Microsoft.Com. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2
 
County of Los Angeles. (2025). Palisades and Eaton Dissolved Fire Perimeters (2025)[Dataset]. County of Los Angeles. https://data.lacounty.gov/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about

Landsat Collection 2 Level-2. Landsat 8[Dataset]. Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2

## Acknowledgments

This analysis was completed as part of [EDS 220: Working with Environmental Datasets]([https://eds-223-geospatial.github.io/](https://meds-eds-220.github.io/MEDS-eds-220-course/)), Master of Environmental Data Science, UC Santa Barbara.


