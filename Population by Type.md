# Inputs

TODO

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

Finally, the most recent year of data is duplicated due to differing release schedules between SANDAG and the ACS

# Description