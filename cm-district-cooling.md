---
title: "CM: District Cooling"
---

## Introduction

This calculation module assesses the feasibility of district cooling (DC) networks by identifying areas where DC implementation is economically viable. Designed as a planning tool, the module helps policymakers and energy planners determine where DC could be a cost-effective alternative to conventional cooling methods.

By integrating techno-economic analysis with spatial planning, the module provides insights into potential DC zones, supporting preliminary design and investment decisions. It considers economic factors, cooling demand distribution, and infrastructure requirements while maintaining a simplified approach that does not delve into detailed engineering design.

This module is particularly valuable for high-demand zones—such as hospitals, office buildings, and grocery stores—where DC networks can leverage economies of scale. By comparing levelized cooling costs between DC grids and individual cooling systems, the module identifies areas where DC can offer financial and operational advantages.

Additionally, the module incorporates pipe sizing estimates, network cost assessments, and feasibility evaluations, offering a comprehensive yet streamlined approach to DC planning. The tool is open-source and accessible via GitHub, encouraging transparency and community involvement in cooling infrastructure development.

**[Go To Top](#top)**

## Method
### Overview

The module operates at a 100 × 100 meter resolution, allowing for a detailed spatial analysis of DC feasibility across a selected region. The analysis focuses on economic viability while avoiding in-depth design specifics, ensuring it remains a practical tool for early-stage planning and policy guidance.

### Key Features

- Techno-economic Feasibility: Identifies potential DC zones based on cost-effectiveness.
- Pipe Sizing: Estimates necessary pipe diameters using simplified physical calculations adapted to specific cell layouts.
- Open Source: Available on GitHub to promote transparency and community collaboration.

### Module Assumptions

The analysis is based on several simplifying assumptions to maintain computational efficiency:

- Cooling Supply Options: The module considers a limited selection of cooling sources for DC supply.
- Infrastructure Exclusion: Existing infrastructure is not factored in to simplify cost estimates.
- DC Connection Rate: Assumed to be equal to the cooling technology diffusion rate in the region.
- Standardized Economic Assumptions: DC is treated as a single technology, with uniform cost assumptions for different network components.

### Granularity and Technical Details

- Fine Spatial Resolution: The module evaluates feasibility at a high geographic granularity to enhance planning accuracy.
- Annual Peak Demand Consideration: The module only considers annual peak cooling demand, simplifying the overall energy demand profile.

### Cost and Network Design Considerations

- Pipe Diameter Estimation: Uses a combination of empirical data and theoretical calculations to determine appropriate pipe sizes.
- Network Costing: Estimates costs based on average pipe diameter and total projected network length within each cell.
- Feasibility Assessment: Uses the levelized cost of cooling (LCOC) to determine economically viable areas for DC implementation.

Further methodological details will be published in an upcoming peer-reviewed journal paper.

Key Features:

- Techno-economic Feasibility: Identifies potential zones for district cooling based on cost-effectiveness.
- Pipe Sizing: Estimates necessary pipe sizes using simplified physical calculations adapted to specific cell layouts.
- Open Source: Accessible on GitHub for transparency and community involvement.

Module Assumptions:

- Considers a limited selection of cooling supply sources for the potential supply of district cooling.
- Excludes existing infrastructure to simplify cost calculations.
- The connection rate of DC is taken to be the same as the cooling technology diffusion rate in a region. 
- Assumes a DC as a single technology and the economic assumptions taken for different components of the grid are the same.

Granularity and Technical Details:

- Operates with a fine spatial resolution to improve planning accuracy.
- Considers only annual peak demand, simplifying the energy demand profile.

Cost and Network Design:

- Pipe Diameter Estimation: Combines empirical data with theoretical calculations to determine suitable pipe sizes.
- Network Costing: Estimates costs based on the average pipe diameter and projected network length within each cell.
- Feasibility Assessments: Utilizes the levelized cost of cooling to identify economically viable areas for DC implementation.

Specific details on the methodology will soon be made available in a peer-reviewed journal paper. GitHub repository of this calculation module is provided [here](https://vlhtuleap.hevs.ch/plugins/git/git-eranet/district_cooling).

**[Go To Top](#top)**

## Input

- **Average Electricity Price**: This refers to the typical retail electricity prices, which are essential for estimating the operational costs of individual cooling systems. For district cooling (DC), these prices are adjusted downward to reflect the more favorable rates often available to larger-scale, industrial operations.
- **Estimated Cooling Days in a year**: Enter the average number of days in your region that require cooling. Based on this, the model calculates the peak load from the annual total space cooling demand. 
- **COP District Cooling Supply Technology**: The average coefficient of performance of large-scale district cooling supply units. The default value is based on literature that represents the average values of such large systems. 
- **Network Delta T**: The difference in the supply and return temperatures of the district cooling grid
- COP Individual Cooling Supply Technology: The average coefficient of performance of individual/conventional space cooling units like air-conditioners. 
- **Discount Rate**: Based on present market values
- **Lifetime-District Cooling**: Total average lifetime of the overall district cooling system.
- **Lifetime-Individual Supply Technology**: Total average lifetime of the individual supply system.
- **Select the cold demand density layer**: Select default layers or external layers if available.
- **Select the gross floor area density layer**: Select default layers or external layers if available.
- **Select the gross floor area density layer non-residential**: Select default layers or external layers if available.

## Output
### Indicators

- Total theoretical cooling demand in TWh within the selected zone: Total demand in the region under evaluation.
- Estimated actual cooling demand in TWh within the selected zone: Considering the diffusion of space cooling technologies, the total demand that is actually ready to be connected to the district cooling network. 
- DC cooling potential in TWh within the selected zone: Based on the model results, the locations that are techno-economically feasible for further assessment of district cooling under pre-defined assumptions. 
- Potential share of district cooling from total actual demand in the selected zone: Percentage of the total demand in the region that has potential of DC supply. 

### Layers

- District Cooling Areas- Raster: Identified areas in terms of demand covered in MWh.
- Levelized Cost of Grid in DC Areas -Raster: Identified areas in terms of levelized cost of grid in EUR/MWh.
- Network Length in DC Areas - Raster: Identified areas in terms of network length per cell in m.
- Investment costs in DC Areas - Raster: Identified areas in terms of total investment in DC per cell in EUR.
- Average Pipe Diameter in DC Areas - Raster: Identified areas in terms of in terms of average pipe diameter in m.
- District Cooling areas and their Potential -Shapefile: Identified areas with all aggregated above parameters per DC area. 

**[Go To Top](#top)**

## Sample Run

**[Go To Top](#top)**

## References

**[Go To Top](#top)**

## How To Cite

Aadit Malla, in CoolLIFE-Wiki, CM District Cooling

**[Go To Top](#top)**

## Authors And Reviewers

This page was written by Aadit Malla [EEG-TU WIEN](https://eeg.tuwien.ac.at/).

This page was reviewed by Ardak Akhatova [e-think](https://www.e-think.ac.at/).



**[Go To Top](#top)**

## License
Copyright © 2024-2025: Aadit Malla

Creative Commons Attribution 4.0 International License

This work is licensed under a Creative Commons CC BY 4.0 International License.

SPDX-License-Identifier: CC-BY-4.0

License-Text: https://spdx.org/licenses/CC-BY-4.0.html

**[Go To Top](#top)**

## Acknowledgement

**[Go To Top](#top)**

**[Go To Top](#top)**

