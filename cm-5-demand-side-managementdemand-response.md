---
title: "CM 5: Demand-side Management/Demand Response"
---

## Introduction

**[Go To Top](#top)**

The CoolLife Demand-side Management/Demand Response calculation module) provides users with quick and accurate impression of cooling demand response potential. The CM is designed to assess the DR potential of cooling demand for a user-defined region by utilizing pre-cooling strategies and the thermal properties of the region’s building stock to provide an analysis of PV self-consumption, where DR is used to shift cooling demand to match PV supply. 

## Inputs and Outputs

**[Go To Top](#top)**

Input:
User location

Output:
Chart displaying typical summer day with business as usual (BAU) cooling demand, cooling demand with demand response, and the PV supply curve.

## Method

**[Go To Top](#top)**

The CM utilizes a 5R1C model to calculate building cooling demand based on a new construction archetype (both for the BAU simulation as described in ISO 13790 [1] and for the optimization model described by Wilczynski et al. 2023 [2]) -- utilizing climate data from PVGIS [3]. The suggested PV system nominal power is computed at NUTS0 resolution based on pre-processed optimization results as described by Dallapiccola et al 2022 [4]. Finally, a linear optimization model matches cooling demand with PV supply utilizing the flexibility of the building envelope.

## Sample Run

**[Go To Top](#top)**

Write your content here

## References

**[Go To Top](#top)**

[1] International Organization for Standardization (2008). EN ISO 13790:2008 thermal performance of buildings - calculation of energy use for space heating and cooling. 

[2] Wilczynski et al. (2023). Assessment of the thermal energy flexibility of residential buildings with heat pumps under various electric tariff designs, Energy and Buildings. https://doi.org/10.1016/j.enbuild.2023.113257

[3] European Commission (2017). Photovoltaic Geographical Information System (PVGIS). http://re.jrc.ec.europa.eu/pvgis

[4] Dallapiccola et al. (2022). A Simple Guide for Designing a Photovoltaic and Battery System Coupled with a Heat Pump Across Europe, WCPEC-8 ; Milan ; 26.9.2022 - 30.9.2022. https://doi.org/10.4229/wcpec-82022-5co.10.2

## How To Cite

**[Go To Top](#top)**

Write your content here

## Authors And Reviewers

**[Go To Top](#top)**

Author: Eric Wilczynski - Eurac Research

## License

**[Go To Top](#top)**

CC BY 4.0

## Acknowledgement

**[Go To Top](#top)**

We would like to acknowledge the contribution of the LIFE21-CET-COOLING-CoolLIFE/101075405 in supporting the development of this calculation module.

**[Go To Top](#top)**
