---
title: "CM 1: Space Cooling Demand"
---

## Introduction
This CM allows visualization of space cooling demand for the whole territory of the EU27 on a resolution of 100 x 100 m for the base year as well as for scenarios up to 2050. It is based on the data based on building stock distribution and climate data. With the CM, the user will be able to visualize and scale up demand to identify cold spots in cities, which could be priorities of cooling planning. 

This module scales the default layer with a given factor. Often cold demands are reported in an aggregated manner in energy balances. Using this calculation module, it is possible to use the spatial distribution of cold demand density maps to disaggregate such values. This is done by scaling the default cool density maps up or to reach the desired value. The calculation module provides a new raster by scaling a raster density map by a user-chosen factor. It generates a new raster by multiplying each cell of the input raster by the given factor.

**[Go To Top](#top)**

## Inputs and Outputs
The input parameters and layers, as well as output layers and parameters, are as follows.

### Input layers and parameters are:

- Multiplication factor [-]: a real value between 0 and 1000
   - if the multiplication factor is > 1, the output raster is greater than the input.
   - if the multiplication factor is < 1, the output raster is smaller than the input.
- The layer to be scaled:
   - Heat or Cool density map in raster format (*.tif): It is possible to scale personal heat and cool density maps up or down as well.

### Output layers and parameters are:
- An output raster (*.tif), corresponding to the input scaled by the multiplication factor.


Write your content here

## Sections

**[Go To Top](#top)**

Write your content here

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
