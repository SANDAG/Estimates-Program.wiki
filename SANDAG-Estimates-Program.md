# Overview

TODO

# Modules

SANDAG's Estimates Program consists multiple self-contained modules. Think of each module as a black box of sorts, with clearly defined inputs and outputs. To look inside the black box, click on the individual links to each module's sub-page.

| Module | Input(s) | Output(s) | Description | 
| --- | --- | --- | --- |
| Startup | N/A | Region/city controls, region/tract rates, GQ point data | Create various input data which is used by multiple different modules. Additionally copy data from other servers to the local | 
| Housing and Households | City controls, tract rates, small area housing counts | Housing and households by structure type in each MGRA | Aggregate small area housing counts to the MGRA level, apply tract level occupancy rates to get households, control everything at the city level |
| Population by Type | City controls, tract rates, MGRA households, GQ point data | Population by type in each MGRA | Apply tract level household size to households to get household population. Group GQ point data to MGRA. Control everything to city controls |
| Population by ASE | Region controls, region/tract rates, MGRA population by type | Population by type by ASE in each MGRA | Apply region/tract ASE rates to population by type data. Control everything to region controls |
| Household Characteristics | Region controls, tract rates, MGRA households, MGRA population by type by ASE | MGRA household characteristics including by household income, by household size, by number of workers in household, and by number of children in household | Apply tract level household characteristic rates to MGRA households. Control everything to the region |

## Estimates Program

| Module | Description | 
| --- | --- | 
| Housing Stock and Households | Combine small area housing, tract level housing characteristics, and city controls to create MGRA level housing and households by structure type | 
| Population by Type | Combine households, tract level population characteristics, and city controls to create MGRA level population by housing type | 
| Population by Type and ASE | Combine births/deaths, migration data, population, tract level characteristics and region level characteristics to create MGRA level population by type and ASE|
| Household Characteristics | Combine households, tract level characteristics, and population by ASE to create household characteristics |