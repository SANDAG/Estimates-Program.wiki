# Inputs

TODO

# Outputs

## Tract level household income distribution

The household income distribution is derived from two ACS tables, [B25032 | TENURE BY UNITS IN STRUCTURE](https://data.census.gov/table/ACSDT5Y2020.B25032?q=B25032) and [B19001 | HOUSEHOLD INCOME IN THE PAST 12 MONTHS](https://data.census.gov/table/ACSDT5Y2020.B19001?q=B19001). From the first table, we get total households in each Census Tract. From the second table, we get households by household income in each Census Tract. Simplify dividing the two gets us tract level household income distribution

```math
\forall t \in \text{San Diego Tracts}, \forall hhi \in \text{Household Income Category}; \text{Distribution}_{t,hhi} = \frac{\text{Households in Income Category}_{t,hhi}}{\text{Households}_t}
```

To avoid any divide by zero errors, we set the household income distribution to `NULL` if the households are also zero. But here we actually run into a point of conflict between ACS and SANDAG. For some tracts, the ACS thinks there are no housing structures, therefore there are no households, and therefore the income distribution is `NULL`. But SANDAG thinks there are housing structures and therefore households, so we need an income distribution. Generally speaking, we trust our housing counts more than the ACS counts, so we still need to find some household income distribution for these tracts. For simplicity, we just use the regional household income distribution

```math
\forall hhi \in \text{Household Income Category}; \text{Regional Household Income Distribution}_{hhi} = \frac{\sum \text{Households in Income Category}_{hhi}}{\sum \text{Households}}
```

# Description

TODO