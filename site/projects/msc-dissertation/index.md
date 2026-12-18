---
date: 2026-08-21
title: "MSc Dissertation – Pairing Carers for Home Healthcare Routing and Scheduling"
meta_description: My MSc dissertation involved creating a preliminary step that paired a subset of a home healthcare provider's available caregivers according to daily demand for paired and unpaired visits to simplify downstream routing and scheduling.
post_image: 
image_alt: 
sub_heading: 
layout: proj
pinned: true
tags:
    - projects
    - integer programming
    - healthcare
---

## Overview
Home Healthcare is a service that provides certain health-related services such as administration of medicines, measurement of vitals, and sanitation to patients in their home. The industry is of increasing societal relevance due to a generally aging population and the trend of greater geographical distance between patients, hospitals, and their family members. The logistics of home healthcare operations are complex: visits may need to occur within specific time windows and be serviced by one or more caregivers with specific qualifications and patient preferences. As with many complex operations, Operations Research can play a crucial role in improving home healthcare operations.

The Home Healthcare Routing and Scheduling Problem is a problem in Operations Research literature with the aim of optimizing the assignment of caregivers to visits (scheduling) and the sequencing of each caregivers' visits (routing). It can primarily be seen as an extension of the Vehicle Routing Problem including time windows, synchronization, heterogenous fleets, multiple depots, and specific healthcare-related constraints. The HHRSP can further contain aspects of the Traveling Salesman and Matching Problems, and solution techniques involve everything from universal MIP formulations to decomposed systems of heuristics. My dissertation focused on introducing a preliminary step to an existing Routing and Scheduling heuristic developed by my supervisor. My model pairs a subset of available caregivers on a daily basis, allowing them to be treated as a single entity in the downstream routing and scheduling process and consequently simplifying the process by which caregivers are assigned to visits that require two caregivers to be present. I did this by formulating a multi-objective Mixed-Integer Linear Program with considerations for the geospatial distribution of caregiver assignments relative to that of demand and the shift pattern of caregivers. I also developed a whammy of a data processing script that cleaned some rather unruly data to extract parameters relating to visit demand and caregiver availability, and then implemented the model and generated feasible caregiver assignments for the provided data. These assignments were then implemented in the downstream heuristic for evaluation. 

## Personal Reflection
I wish I had done more with this to be quite honest. My conclusion included a laundry list of limitations and suggestions for further work which I had hoped to be able to at least partially explore myself. Instead I spent a significant amount of time in python development hell reworking an initial model and data processing script that did not make the report (though in retrospect documenting the preliminary model in the report may have been worthwhile, if not to the literature then at least to my final marks) to abandon an initial assumption that caregivers all worked full-time shifts. 

## Further Explorations
**Written Report (PDF)**

<a href="/images/projects/dissertation/writtenreport.pdf" target="_blank" rel="noopener">Report PDF
</a>

**Github**

You can also take a peek at the GitHub repository where all of my madness lived <a href="https://github.com/mpannenkoeken/msc-hhrsp" target="_blank" rel="noopener">here</a>