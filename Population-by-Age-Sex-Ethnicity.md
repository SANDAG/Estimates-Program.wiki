# Inputs
The population by age/sex/ethnicity by housing type module is the most complex module in SANDAG's Estimates Program. As such, it is broken down into three separate components, the first two feeding into the final calculation. The first two components are briefly mentioned on this page, with their sub-pages linked in this section.

| Input                                      | Module Source          | Usage                                                               |
|--------------------------------------------|------------------------|---------------------------------------------------------------------| 
| Regional age/sex/ethnicity controls by housing type | Population by Age/Sex/Ethnicity | Regional controls used in IPF process to generate MGRA level population by age/sex/ethnicity by housing type |
| Census tract age/sex/ethnicity seed data | Population by Age/Sex/Ethnicity | Census tract age/sex/ethnicity distributions used as seed data in IPF process to generate MGRA level population by age/sex/ethnicity by housing type |
| MGRA cross-reference (`[inputs].[mgra]`)   | Startup                | Used to merge MGRA level values with census tract seed data |
| Special MGRAs (`[inputs].[special_mgras]`) | Startup                | Used to restrict age/sex categories in identified housing types |
| Households in each MGRA (`[outputs].[hh]`) | Housing and Households | Used to balance the number of householders (age 15+) in each MGRA |
| Population by housing type in each MGRA (`[outputs].[gq]` and `[outputs].[hhp]`) | Population by Type | MGRA controls used in IPF process to generate MGRA level population by age/sex/ethnicity by housing type |

## Regional age/sex/ethnicity controls by housing type
See the sub-page [Regional age/sex/ethnicity controls by housing type](https://github.com/SANDAG/Estimates-Program/wiki/Regional-age-sex-ethnicity-controls-by-housing-type).

## Census tract age/sex/ethnicity seed data
See the sub-page [Census tract age/sex/ethnicity seed data](https://github.com/SANDAG/Estimates-Program/wiki/Census-tract-age-sex-ethnicity-seed-data).

## MGRA cross-reference (`[inputs].[mgra]`)
See [Startup](https://github.com/SANDAG/Estimates-Program/wiki/Startup).

## Special MGRAs (`[inputs].[special_mgras]`)
See [Startup](https://github.com/SANDAG/Estimates-Program/wiki/Startup).

## Households in each MGRA (`[outputs].[hh]`)
See [Housing and Households](https://github.com/SANDAG/Estimates-Program/wiki/Housing-and-Households).

## Population by housing type in each MGRA (`[outputs].[gq]` and `[outputs].[hhp]`)
See [Population by Type](https://github.com/SANDAG/Estimates-Program/wiki/Population-by-Type).

# Outputs
## Population by Age/Sex/Ethnicity by Housing Type (`[outputs].[ase]`)

Each row of this table contains the following information:

| Column             | Description                                                      |
|--------------------|------------------------------------------------------------------|
| `[run_id]`         | Estimates run identifier                                         |
| `[year]`           | Year within estimates run                                        |
| `[mgra]`           | The Master Geographic Reference Area (MGRA)                      |
| `[pop_type]`       | Housing type                                                     |
| `[age_group]`      | Age group                                                        |
| `[sex]`            | Sex                                                              |
| `[ethnicity]`      | Ethnicity                                                        |
| `[value]`          | Number of persons                                                |