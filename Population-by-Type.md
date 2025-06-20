# Inputs

| Input                                      | Module Source          | Usage                                                              |
|--------------------------------------------|------------------------|--------------------------------------------------------------------| 
| MGRA cross-reference (`[inputs].[mgra]`)   | Startup                | Used to merge MGRA level values with tract rates and city controls |
| Point geometry group quarters by type      | External (LUDU)        | Generate counts of group quarters by type within each MGRA         |
| City total group quarters controls         | External (DOF)         | Apply to group quarters to match total group quarters by city      |
| Households in each MGRA (`[outputs].[hh]`) | Housing and Households | Used to generate household population                              |
| Census tract average household size        | External (ACS)         | Apply to households to create household population                 |
| City household population controls         | External (DOF)         | Adjust household population to match household population by city  |

# Outputs 

## Tract level average household size 

Average household size is derived from two ACS tables, [B25032 | TENURE BY UNITS IN STRUCTURE](https://data.census.gov/table/ACSDT5Y2020.B25032?q=B25032), and [B09019 | HOUSEHOLD TYPE (INCLUDING LIVING ALONE) BY RELATIONSHIP](https://data.census.gov/table/ACSDT5Y2020.B09019?q=B09019). From the first table, we get ACS households. From the second table, we get ACS household population. Simply dividing the two gets us tract level household size

```math
\forall t \in \text{San Diego Tracts}; \text{Household Size}_t = \frac{\text{Household Population}_t}{\text{Households}_t}
```

To avoid any divide by zero errors, we set the household size to `NULL` if the households is also zero. But here we actually run into a point of conflict between ACS and SANDAG. For some tracts, the ACS thinks there are no housing structures, therefore there are no households, and therefore household size is `NULL`. But SANDAG thinks there are housing structures and therefore households, so we need the household size. Generally speaking, we trust our housing counts more than the ACS counts, so we still need to find some household size for these tracts. For simplicity, we just use the regional household size.

```math
\text{Regional Household Size} = \frac{\sum \text{Household Population}}{\sum \text{Households}}
```

# Description