---
title: "CM: Space Cooling Demand"
---

## Introduction

This Calculation Module (CM) enables the visualization of space cooling (SC) demand across the EU-27 at a high spatial resolution of 100 x 100 meters. It provides demand estimates for both the base year and future scenarios up to 2050, leveraging data on building stock distribution and climate conditions. By using this module, users can analyze and scale demand, identifying cold spots in urban areas that could be prioritized for cooling planning.

The module allows users to adjust cooling demand estimates by applying a scaling factor to the default cooling density maps. Since cooling demand is often reported in aggregated energy balances, this module helps spatially disaggregate such values by refining demand estimates at a granular level. The tool multiplies each cell in the input raster by the user-defined scaling factor, generating an updated cooling density map that reflects adjusted demand scenarios. 

This functionality supports urban planners, policymakers, and researchers in developing localized cooling strategies, optimizing energy planning, and ensuring efficient resource allocation for future cooling infrastructure.

**[Go To Top](#top)**


## Method 

Each cell's value of the input raster is multiplied by the multiplication factor. 

**[Go To Top](#top)**


## Inputs

The following **input parameters** should be defined prior to the run:

- Multiplication factor [-]: a real value between 0 and 1000
    - if the multiplication factor is > 1, the output raster is greater than the input.
    - if the multiplication factor is < 1, the output raster is smaller than the input.

An **input layer** has to be selected from a dropdown menu. This input layer will be scaled up or down, depending on the multiplication factor. It is a map in raster format (*.tif). The following input layers are available at the monent: 

    - Cooling density total

It is possible to scale up or down personal heating and cooling density maps.


## Outputs 

Output layers and parameters are:
- An output raster (*.tif), corresponding to the input scaled by the multiplication factor.

**[Go To Top](#top)**


## Sample Run

Here, the calculation module is run for the case study of Vienna, Austria. First, use the "Go To Place" bar to navigate to Vienna and select the city. Click on the "Layers" button to open the "Layers" window and then click on the "CALCULATION MODULE" tab. In the list of calculation modules, select "CM - Space Cooling Demand".

Once you are in the CM, select the value by the amount you want to scale up or down in the Multiplication Factor input. By default, the scaling factor is 1. Press "RUN CM". Once the calculation is completed, the scaled-up demand density map will be visible on the map, and the newly calculated demand will be available in the result section. If you want to download this layer, go to the "Layers" tab, scroll to the bottom under the "Calculation module" section, and you will find the layer generated from the CM run as "Layers of Cold_density"


![CM1_sample_run1](https://github.com/user-attachments/assets/c68b616a-be29-41a3-a749-0d6f8723b94e)
![CM1_sample_run2](https://github.com/user-attachments/assets/f89f4aad-003c-46ee-8e4c-7f6e0c4c90ea)
![CM1_sample_run3](https://github.com/user-attachments/assets/95d44f1e-c2f3-468d-88ca-01b1c6082ac1)

**[Go To Top](#top)**

## How To Cite
Aadit Malla, Mostafa Fallahnejad, in CoolLIFE-Wiki, CM Space Cooling Demand

**[Go To Top](#top)**

## Authors And Reviewers
This page was written by Aadit Malla [EEG-TU WIEN](https://eeg.tuwien.ac.at/)

This page was reviewed by Simon Pezzuto [EURAC Research](https://www.eurac.edu/en)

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

We would like to convey our deepest appreciation to the LIFE Programme [CoolLIFE Project](https://www.hotmaps-project.eu/) (Grant Agreement number 101075405), which co-funded the present investigation.

**[Go To Top](#top)**
