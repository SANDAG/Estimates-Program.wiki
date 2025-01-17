# Overview

TODO

# Modules

SANDAG's Estimates Program consists of two main sections, input data, the main estimates loop, and various utility functions. Detailed methodology for each module are listed in their relevant sub-sections. 

## Input Data

| Module | Description | 
| --- | --- | 
| Vitals | Aggregate various known birth and death facts local geography | 
| City Controls | Create population and housing controls for each city | 
| Tract Level Characteristics | Create tract level population and housing characteristics, primarily from ACS |
| Region Level Characteristics | Create regional level population and housing characteristics, primarily from PUMS | 
| Region ASE Controls | Create ASE population controls for the region |
| Overrides | Create various tables which alter the behavior of the Estimates Program for very unique areas of the county |

## Estimates Program

| Module | Description | 
| --- | --- | 
| Housing Stock and Households | Combine small area housing, tract level housing characteristics, and city controls to create MGRA level housing and households by structure type | 
| Population by Type | Combine households, tract level population characteristics, and city controls to create MGRA level population by housing type | 
| Population by Type and ASE | Combine births/deaths, migration data, population, tract level characteristics and region level characteristics to create MGRA level population by type and ASE|
| Household Characteristics | Combine households, tract level characteristics, and population by ASE to create household characteristics |