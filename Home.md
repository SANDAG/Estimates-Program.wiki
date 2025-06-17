# SANDAG Estimates Program

TODO

# Modules

SANDAG's Estimates Program consists of multiple self-contained modules. Each module acts as a black box, with clearly defined inputs/outputs and a deterministic pathway between them. This makes debugging easier and outputs consistent

For the user of the Estimates Program, all you need to do to generate a new Estimates series is to run everything, see the main `README.md` for explicit instructions. Alternatively the modular nature allows users to easily run specific parts of the program in order to generate specific data. Instructions for running only part of the Estimates Program can also be found in the main `README.dm`. 

The following table contains a high-level overview of each module, including the inputs, outputs, and a quick description. For a more in depth description, including the actual algorithms used, follow the links to module specific pages under the `Module` column. Be aware that many inputs to individual modules are actually created by the modules themselves, such as "tract rates" in the "Housing and Households" module. 

| Module                                                                                                              | Input(s)                                                                                      | Output(s)                                             | Description                                                                                                                                          | 
|---------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|-------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Startup](https://github.com/SANDAG/Estimates-Program/wiki/Startup)                                                 | N/A                                                                                           | MGRA xref, special MGRAs                              | Create input data which is used by multiple different modules                                                                                        |
| [Housing and Households](https://github.com/SANDAG/Estimates-Program/wiki/Housing-and-Households)                   | Point geometry housing stock by land use, city occupancy rate controls, tract occupancy rates | Housing and households by structure type in each MGRA | Aggregate point geometry housing counts to the MGRA level, apply tract level occupancy rates to get households, control everything at the city level |
| [Population by Type](https://github.com/SANDAG/Estimates-Program/wiki/Population-by-Type)                           | GQ point geometry data, MGRA households, city GQ and HHP controls, tract household size       | Population by housing type in each MGRA               | Apply tract level household size to households to get household population. Group GQ point data to MGRA. Control everything to city controls         |
| [Population by Age/Sex/Ethnicity](https://github.com/SANDAG/Estimates-Program/wiki/Population-by-Age-Sex-Ethnicity) | TODO                                                                                          | TODO                                                  | TODO                                                                                                                                                 |
| [Household Characteristics](https://github.com/SANDAG/Estimates-Program/wiki/Household-Characteristics)             | TODO                                                                                          | TODO                                                  | TODO                                                                                                                                                 |
| [Staging](https://github.com/SANDAG/Estimates-Program/wiki/Staging)                                                 | TODO                                                                                          | N/A                                                   | TODO                                                                                                                                                 |

Additionally, all modules use shared functionality, which is stored in the [Utility](https://github.com/SANDAG/Estimates-Program/wiki/Utility) module. This module does not do any module I/O, instead containing helper functions for rounding/integerization, and a handler for reading ACS data from years which have not yet been released

In graph form, the web of dependencies is as follows (TODO: Update after all modules are complete):

![Module IO drawio](https://github.com/user-attachments/assets/7105a4af-c79d-47c6-a1e0-653988c468ec)

A hint for the aspiring programmer attempting to alter the above graph. You will need to clone this wiki locally in order to access the saved flowchart used for the above graph. The file name is `Module IO.drawio`. The program used to create and edit the flowchart is [drawio, specifically the desktop version](https://github.com/jgraph/drawio-desktop). Fear not the sharing of sensitive data, this is a fully free and offline flow-charting software. After making changes, export to `svg` then replace the image IN GITHUB, not in the local cloned repository. This is because certain links and references break in the cloned version, as the GitHub wiki requires very specific relative path linking between pages and for images. 

# A Note on ACS Tables

The Estimates Program uses a large number of ACS tables, typically by combining two or more tables together in order to get the distribution of some variable with a Census Tract. For example, to compute the distribution of households by household income for a tract, we combine the households by household income ACS table with the total households ACS table. This gives us highly granular and specific data for every year we are creating Estimates for with one exception.

SANDAG Estimates and the ACS have different release schedules. We release Estimates data in a roughly one year time lag, while the ACS releases data in a roughly two year time lag. For example, in the year 2025, SANDAG aims to release Estimates covering years up to 2024, but the ACS will only have data available up to 2023. As there is no alternative data source for all the variables we require, it was determined (TODO: When? How?) that any given year is likely very similar to the previous year, so the ACS data for 2023 will be duplicated and additionally used for the year 2024. 

This is done for every ACS table in the Estimates Program, so it will not be explicitly mentioned after this point
