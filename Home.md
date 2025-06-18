# SANDAG Estimates Program

SANDAG has produced annual population and housing estimates since 1974. These estimates provide both internal and external customers with sub-jurisdiction-level information about population, housing, demographic, and household characteristics from a composite of data sources. They supplement the decennial census and American Community Survey datasets for the San Diego region.

As new input data used to calculate the estimates—such as new releases from the Census Bureau, SANDAG’s Land Use and Dwelling Unit Inventory, or the California Department of Finance—are made available each year, we provide new editions of our estimates. It is a best practices to use the most recent release available.

Find SANDAG’s estimates products on the [Open Data Portal](https://opendata.sandag.org/stories/s/g7b3-cqbq).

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

In graph form, the web of dependencies is as follows:

![Module IO drawio](https://github.com/user-attachments/assets/ce95bf0f-c55a-4fe9-b818-98a91559421f)

Additionally, all modules use shared functionality, which is stored in the [Utility](https://github.com/SANDAG/Estimates-Program/wiki/Utility) module. This module does not do any module I/O, instead containing helper functions for rounding/integerization, and a handler for reading ACS data from years which have not yet been released

# A Note on ACS Tables

The Estimates Program uses a large number of ACS tables, typically by combining two or more tables together in order to get the distribution of some variable with a Census Tract. For example, to compute the distribution of households by household income for a tract, we combine the households by household income ACS table with the total households ACS table. This gives us highly granular and specific data for every year we are creating Estimates for with one exception.

SANDAG Estimates and the ACS have different release schedules. We release Estimates data in a roughly one year time lag, while the ACS releases data in a roughly two year time lag. For example, in the year 2025, SANDAG aims to release Estimates covering years up to 2024, but the ACS will only have data available up to 2023. As there is no alternative data source for all the variables we require, it was determined (TODO: When? How?) that any given year is likely very similar to the previous year, so the ACS data for 2023 will be duplicated and additionally used for the year 2024. 

This is done for every ACS table in the Estimates Program, so it will not be explicitly mentioned after this point
