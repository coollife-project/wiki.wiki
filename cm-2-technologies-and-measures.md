---
title: "CM 2: Technologies And Measures"
---

## Introduction

**[Go To Top](#top)**

This calculation module provides information on the energy consumption of the technologies that are installed to supply the cooling needs in EU-27 area. The information is available for either the residential or non-residential sector (or both simultaneously). 
The residential sector comprises single family houses, multifamily houses and appartment blocks. The non-residential sector comprises buildings of offices, trades, education, health, hotels and restaurants sectors as well as other non-residential buildings.

The calculation module also offers the possibility to observe the impacts of measures uptake to mitigate the cooling needs in both sectors.
Finally, the user can also access the cooling capacity that is needed to supply the considered cooling needs.

## Inputs and outputs

**[Go To Top](#top)**

### Inputs layers
The calculation module relies on the 3 following layers:

* _Cooling degree days_, showing the Cooling Degree Days for the reference period 2002-2012 in EU28 on hectare (ha) level (noticed `CDD`)

> Information on the layer can be found here - https://gitlab.com/hotmaps/climate/CDD_ha_curr/blob/master/README.md

* _Gross floor area residential_, showing the residential gross floor area in EU28 on hectare (ha) level. `res_area`

> Information on the layer can be found here: https://gitlab.com/hotmaps/gfa_res_curr_density/blob/master/README.md

* _Gross floor area non-residential_, showing the residential gross floor area in EU28 on hectare (ha) level. `non_res_area`

> Information on the layer can be found here: https://gitlab.com/hotmaps/gfa_nonres_curr_density/blob/master/README.md

### User inputs
The user shall also give the following inputs (defauts value are also suggested):
* _Building sector selection_, indicates the building sector selected in the current calculation. There are 3 options: residential, non-residential and both sectors
> Default value: _residential_

* _Space cooling diffusion rate [%]_, indicates the share (in %) of the cooled area among the total floor area of the selected sector
> Default value: _7,5 %_ in the residential sector and _23,5 %_ in the non-residential sector (average values of cooled area in EU27) 

* _Average SEER of SC technologies [-]_, indicates the average (in installed capacity) performance of the stock of space cooling technologies. 
> Default value: _4,7_ in the residential sector and _4,4_ in the non-residential sector (average values of installed cooling capacities in EU27) 

* _Measures uptake scenario_, represents the level of adoption by the buildings' occupants of measures that reduce the space cooling needs.

_No measure:_ the buildings' occupants take no action to reduce the cooling needs

_Low adoption:_ the buildings' occupants moderatly use a mix of measures to reduce the cooling needs. 40% of occupants use systematically windows opening strategies for reducing the cooling needs and 20% among us also use both fans and shading.

_High adoption:_ the buildings' occupants widely use a mix of measures to reduce the cooling needs. 80% of occupants use systematically windows opening strategies for reducing the cooling needs and 40% among us also use both fans and shading.

> Default value: _no measure_

### Outputs
The calculation module shows the following indicators:
* _Residential_ or _non-residential cooled area_ [m2]: gives the residential and/or non-residential sectors area which is equipped with space cooling technologies.
`cooling`
* _Cooling demand_ [MWh/year]: 
* _Cooling demand with measures_ [MWh/year]:
* _Space cooling final energy consumption_ [MWh/year]:
* _Cooling capacity_ [MW]:
* _Cooling power capacity_ [MW]:


## How To Cite

**[Go To Top](#top)**

Write your content here

## Authors And Reviewers

**[Go To Top](#top)**
 
Write your content here

## License

**[Go To Top](#top)**

Write your content here

## Acknowledgement

**[Go To Top](#top)**

Write your content here

**[Go To Top](#top)**
