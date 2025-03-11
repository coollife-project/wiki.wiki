---
title: "CM: Comfort, Lifestyle, And User Behaviour"
---

## Introduction

This calculation module provides information for the user on typical **summer thermal comfort requirements and expectations**, **typical lifestyle and user behavioural patterns that influence space cooling (SC) demand** within buildings through the member states of the EU27 area. 
Additionally, **active behavioural SC interventions and adaptive routine practices** that have proven to be **successful in reducing SC demand** in Europe and globally are displayed. 

As part of human adaptation to hot temperatures (mainly in regions in a warmer climatic zone), traditional practices passed down through generations have been mainly focused on features of the building design that helped people to live comfortably in the hot periods of the year. In the context of climate change, learning from other countries that have already adapted successful strategies can help face the new challenges in sustainable space cooling.

The information displayed in the calculation module supports sustainable space cooling strategies through the following:


- **raise awareness** on the passive and occupant behavioural measures which are applied successfully in a particular location,
- **provide examples** of successful behavioural interventions that can be implemented on a wider scale,
- **provide comparison** of thermal comfort expectations in different regions.


By learning from the CM results, policymakers can make more informed decisions when setting up new strategies and programs. 

The module works at **NUTS1 level**. 

**[Go To Top](#top)**


## Method
After selecting a location, the tool filters and displays the following types of information:

- traditional behavioural patterns and lifestyle choices that are adopted in the country specific climatic context, confirmed by empirical studies, 
- summer thermal comfort expectations of the building occupants, demonstrated through legislative and standard based setpoints or overheating limits, 
- summer thermal comfort expectations reported in empirical studies, 
- successful intervention strategies that have proven to lead to increased acceptance of the thermal environment, or reduction of space cooling demand. 

The CM is available on multiple scales. The user can select one or more territorial areas from the map using the selection tool. The calculation module is available on the NUTS1 - NUTS3, LAU and Hectare levels. The result provided correspond to the country level. 

When selecting locations in multiple countries, the tool will display results for all of these. The user can compare different country specific lifestyle and user behaviour approaches towards the provision of comfortable thermal environment in summer, which helps policy makers in finding appropriate strategies. 

The passive and lifestyle measures for coping with summer weather and high temperatures have been compiled during the CoolLIFE project. The geographical distribution of traditional behavioural practices and passive solutions is incorporated into this module from the literature. Please see [D3.1](https://coollife.revolve.media/wp-content/uploads/2023/07/D3.1_Knowledgebase-of-occupant-centric-space-cooling.pdf) section 4.4 in more detail.

The data used for thermal expectations on the national level was collected and summarized during the CoolLIFE project, published in deliverables [D3.1](https://coollife.revolve.media/wp-content/uploads/2023/07/D3.1_Knowledgebase-of-occupant-centric-space-cooling.pdf) and [D3.2](https://coollife.revolve.media/wp-content/uploads/2023/07/D3.2_Analysis-of-Behavioral-Interventions-Across-Europe.pdf) and [D4.1](https://coollife.revolve.media/resources/).
Where relevant, EN standard values are diplayed in lack of country specific data. 

Behavioural interventions collected and presented in the [D3.2 deliverable](https://coollife.revolve.media/wp-content/uploads/2023/07/D3.2_Analysis-of-Behavioral-Interventions-Across-Europe.pdf) can be displayed, filtered and presented in the results field as indicators. 

**[Go To Top](#top)**

## Input

### Traditional behavioural patterns and lifestyle choices 

The user can select whether these should be displayed or not. 

### Thermal expectations

The user can select whether these should be displayed or not. 

### Behavioural interventions

The user can select whether these should be displayed or not. If yes is selected, further inputs are needed under the '**BASIC INPUTS**' section

**Figure CM - Comfort lifestyle and user behaviour, Inputs**

<a name="fig-cm_comfort_input"></a>
<img src="https://github.com/user-attachments/assets/232a1c21-531b-496e-a50e-f9192a643ad8">


Under the 'BASIC INPUTS' section, first, the users can determine whether they would like to restrain the search for interventions that have been proven to be successful in published case studies within the country of interest, or they would like to see all case studies regardless of the geographical context.

Then, the user can filter the interventions based on *type of behaviour*, the *type of building* and the *type of intervention*. Users can select a specific option from the dropdown menu, or can select to display all of the interventions.

The *type of behaviour* explains what behaviour was the subject of the intervention. This can be selected from the following list:

- thermostat setpoints,
- shading and lighting,
- adaptation,
- electricity-powered space cooling appliances,
- electricity use,
- space use.  

The *building type* categories have been aligned with the available case studies, and can be selected from:

- residential,
- office,
- public,
- educational,
- unspecified non-residential,
- unspecified.

The *intervention type* categories have been aligned with the literature review done within the project, and can be selected from:

- feedback and information,
- monetary incentives,
- nudges,
- policy.

Based on the selected combination, information regarding the successful interventions will be displayed on the indicator tab. 

***Figure CM - Comfort lifestyle and user behaviour, Basic inputs - First part***

<a name="fig-cm_comfort_basic_input1"></a>
<img src="https://github.com/user-attachments/assets/d9966aef-63aa-4d44-bfc1-7a9804705121">

***Figure CM - Comfort lifestyle and user behaviour, Basic inputs - Second part***

<a name="fig-cm_comfort_basic_input2"></a>
<img src="https://github.com/user-attachments/assets/1fada50a-d4e5-4291-b15f-5c5024ece0e0">

Finally, the layer used for the relating the NUTS ID of a particular location to the database is displayed.

***Figure CM - Comfort lifestyle and user behaviour, Layer inputs***

<a name="fig-cm_comfort_layer_input"></a>
<img src="https://github.com/user-attachments/assets/e80d2b90-07f8-419c-82dc-716e2fb250cb">

**[Go To Top](#top)**

## Output

Outputs are provided in the Results tab, as _Indicators_ and _Charts_. _Layer_ results are not provided.

Information for thermal expectations represented by legislative and standard values are displayed as indicators. Custom indicators are displayed for each country, aligned with the country specific legislative environment, for example, legislative setpoints values for areas with space cooling, or overheating limits for specific building types. Indicator values are stored and retrieved from the database on NUTS0 level. 

Additionally, preferred indoor temperatures in summer for residential buildings, where available, are displayed in the Charts tab. The current version of the tool includes these values for Germany, France, Spain and Hungary, aligned with the availability of results from representative surveys.

For the interventions, the displayed data contains a more detailed description of the intervention, diplayed as four rows in the indicator tab: 

- more detailed desciption of the successful intervention strategy,
- details on the results of the behavioural change, 
- the geographical context of the case studies, 
- and a link to the scientific publication of the case study results.

## Sample Run
A sample run for Germany can be done as the following:

**Step 1 - Select a region in Germany.**

**Step 2 - Go to Calculation Module Tab and select _"CM: Comfort, Lifestyle, And User Behaviour"_.**

**Step 3 - Select the types of outputs you would like to see.**

In the sample run the inputs are set to show all types of outputs available:

- _Would you like to see how the traditional lifestyles help reduce space cooling demand?_ **Yes**
- _Would you like to see country specific summer thermal comfort requirements and expectations?_ **Yes**
- _Would you like to see interventions that have proven to reduce space cooling demand or improve thermal comfort? If yes, please select the types of interventions within the Basic Inputs?_ **Yes**

Since the intervention that have proven to reduce space cooling demand or improve thermal comfort within Germany have also been selected, the BASIC INPUTS menu needs to be opened to add the specific search requirements. The user in this case wants to display intervention case studies in Germany, where monetary incentives were provided in order to reduce electricity use in the residential building sector. 

**Step 4 - Select the detailed inputs for the intervention types.**

Open the _BASIC INPUTS_ field and select the requested intervention types.

In the sample run, the following inputs are selected:

- _Would you like to see the interventions where case studies were found specifically in the selected NUTS0 area only?_: **Country specific only**
- _Please select a type of behaviour_: **Electricity use**
- _Please select a type of building for which interventions should be displayed_: **Residential**
- _Please select the type of behavioural intervention_: **Monetary incentives**

**Step 5 - Run the CM**

CM is run with these inputs. 

**Step 6 - Check the results**

Indicators are shown in the Indicators tab.

For the traditional practices two types of practices were found. 

***Figure CM - Comfort lifestyle and user behaviour, Outputs - Traditional practices***

<a name="fig-cm_comfort_output_traditional_practices"></a>
<img src="https://github.com/user-attachments/assets/aa16a021-38de-442b-a984-aac18f3b8d0a">


For the country specific thermal expectations the user can see, that in new residential buildings, no space cooling is considered as a baseline. The recommended indoor temperatures are between 25 °C-27 °C.

***Figure CM - Comfort lifestyle and user behaviour, Outputs: Indicators - Thermal expectations - legislative***

<a name="fig-cm_comfort_output_thermal_expect_legislative"></a>
<img src="https://github.com/user-attachments/assets/229c2209-a104-4116-b385-67e23b2d7300">

The preferred temperatures within the dwellings are provided in the Charts tab. The pie chart shows the percentage of households within the residential sector of the selected country, who prefer a certain indoor temperature within their home.

***Figure CM - Comfort lifestyle and user behaviour, Outputs: Indicators - Thermal expectations - empirical***

<a name="fig-cm_comfort_output_thermal_expect_empirical"></a>
<img src="https://github.com/user-attachments/assets/b1f1ad17-2982-494e-ba3e-87f4ef21b4fb">

***Figure CM - Comfort lifestyle and user behaviour, Outputs: Charts - Thermal expectations - empirical, pie chart***

<a name="fig-cm_comfort_output_thermal_expect_empirical_pie_chart"></a>
<img src="https://github.com/user-attachments/assets/8fbf3add-6cf3-4182-bb34-9ebd0beadd8d">

Two behavioural interventions are displayed within the Indicators tab for the given inputs, each with four rows. 

***Figure CM - Comfort lifestyle and user behaviour, Outputs: Indicators - Interventions***

<a name="fig-cm_comfort_output_interventions"></a>
<img src="https://github.com/user-attachments/assets/ededfb17-322d-493a-98b1-79345baae11a">

### Multiple countries

When multiple countries are selected, the results are displayed in a consecutive way:

***Figure CM - Comfort lifestyle and user behaviour, Outputs: Indicators - Multiple countries***

<img src="https://github.com/user-attachments/assets/14b7abfc-5f9d-442e-9cf2-3fb88abd9f6b">

## How To Cite

Adrienn Gelesz, in CoolLIFE-Wiki, CM Comfort lifestyle and user behaviour

**[Go To Top](#top)**

## Authors And Reviewers

This page was written by Adrienn Gelesz [ABUD](https://abud.hu/).

This page was reviewed by Ardak Akhatova [e-think](http://www.e-think.ac.at).

**[Go To Top](#top)**

## License

Copyright © 2024-2025: Adrienn Gelesz

Creative Commons Attribution 4.0 International License

This work is licensed under a Creative Commons CC BY 4.0 International License.

SPDX-License-Identifier: CC-BY-4.0

License-Text: https://spdx.org/licenses/CC-BY-4.0.html

**[Go To Top](#top)**

## Acknowledgement

**[Go To Top](#top)**

We would like to convey our deepest appreciation to the LIFE Programme [CoolLIFE Project](https://coollife.revolve.media/) (Grant Agreement number 101075405), which co-funded the present investigation.

**[Go To Top](#top)**