# Inputs

| Input                                                 | Module Source          | Usage                                                             |
|-------------------------------------------------------|------------------------|-------------------------------------------------------------------| 
| MGRA cross-reference (`[inputs].[mgra]`)              | Startup                | Used to merge MGRA level values with tract rates                  |
| Households in each MGRA (`[outputs].[hh]`)            | Housing and Households | Used to generate household characteristics                        |
| Household population in each MGRA (`[outputs].[hhp]`) | Housing and Households | Used to balance household size implied household population       |
| Census tract household income distribution            | External (ACS)         | Apply to households to create household population                |
| Census tract households by size distribution          | External (ACS)         | Adjust household population to match household population by city |

## MGRA cross-reference (`[inputs].[mgra]`)
See [Startup](https://github.com/SANDAG/Estimates-Program/wiki/Startup)

## Households in each MGRA (`[outputs].[hh]`)
See [Housing and Households](https://github.com/SANDAG/Estimates-Program/wiki/Housing-and-Households)

## Household population in each MGRA (`[outputs].[hhp]`)
See [Housing and Households](https://github.com/SANDAG/Estimates-Program/wiki/Housing-and-Households)

## Census tract household income distribution

The household size distribution is derived from ACS table [B19001 | HOUSEHOLD INCOME IN THE PAST 12 MONTHS](https://data.census.gov/table/ACSDT5Y2020.B19001?q=B19001). The table provides households by household income. Dividing each category by total households provides census tract household income distributions.

```math
\forall t \in \text{San Diego Tracts}, \forall hhi \in \text{Household Income Category}; \text{Distribution}_{t,hhi} = \frac{\text{Households in Income Category}_{t,hhi}}{\text{Households}_t}
```

To avoid divide by zero errors, the household income distribution is set to NULL if the households are zero within a census tract. This can lead to conflict between ACS data and SANDAG's LUDU. Within a census tract, the ACS may have no housing units, no households, and a `NULL` household income distribution while SANDAG's LUDU contains housing units. In this situation, the regional household income distribution is used.

```math
\forall hhi \in \text{Household Income Category}; \text{Regional Household Income Distribution}_{hhi} = \frac{\sum \text{Households in Income Category}_{hhi}}{\sum \text{Households}}
```

## Census tract households by size distribution

The households by size distribution is derived from ACS table [B11016 | HOUSEHOLD TYPE BY HOUSEHOLD SIZE](https://data.census.gov/table/ACSDT5Y2020.B11016?q=B11016). The table provides households by household size category. Dividing each category by total households provides census tract households by size distributions.

```math
\forall t \in \text{San Diego Tracts}, \forall hhs \in \text{Household Size Category}; \text{Distribution}_{t,hhs} = \frac{\text{Households in Size Category}_{t,hhs}}{\text{Households}_t}
```

To avoid divide by zero errors, the households by size distribution is set to NULL if the households are zero within a census tract. This can lead to conflict between ACS data and SANDAG's LUDU. Within a census tract, the ACS may have no housing units, no households, and a `NULL` household by size distribution while SANDAG's LUDU contains housing units. In this situation, the regional households by size distribution is used.

```math
\forall hhs \in \text{Household Size Category}; \text{Regional Household Size Distribution}_{hhs} = \frac{\sum \text{Households in Size Category}_{hhs}}{\sum \text{Households}}
```