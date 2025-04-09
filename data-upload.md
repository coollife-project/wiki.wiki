---
title: "Data Upload Functionalities"
---

## Introduction
The platform allows you to upload custom data from your computer to your CoolLIFE user account. This part is closely linked to the export function as the final goal of those two functions is to export data, edit it and visualize it on the toolbox later by importing those data back. Please note that your uploaded data can be visualized and certain number of them can be used in the calculation modules.

This operation requires a user account. The registration and login processes are explained on thr page [User Interface & Navigation](user-interface-navigation.md#top-toolbar).

Uploaded data should respect the data formats and projection defined by the toolbox. To assure that you are uploading right data set, you can always download a sample data from the toolbox for a small area and subsequently, update and fill it with your own data. 

In case of CSV files, makes sure that you keep all the columns, column separator, and data types as of the downloaded sample. *We suggest to open CSV files in text editor rather than MS Excel in order to see all characters inside it*. 

Regarding the upload of raster files, following aspects should be considered:

* The raster should have the coordinate reference system of ETRS89-extended / LAEA Europe - EPSG:3035;
* The coordinate of the raster origin (top-left corner of the raster) should be a multiplicand of 100, e.g. (4334900, 3019700);
* The resolution of the raster map should be 100x100m;
* The raster should refer to a location in Europe.
* Pay attention to the units of the original data set shown on the toolbox. For example, the heat density map has the unit of MWh/ha and if your uploaded layer has another unit, you may encounter with difficulty in visualizing your data. Furthermore, you will not get a correct answer from the calculation modules.

**[Go To Top](#top)**

## How To Cite

Aadit Malla in CoolLIFE-Wiki, Data Upload Functionalities.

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

We would like to convey our deepest appreciation to the LIFE Programme [CoolLIFE Project](https://coollife.revolve.media/) (Grant Agreement number 101075405), which co-funded the present investigation.

**[Go To Top](#top)**

