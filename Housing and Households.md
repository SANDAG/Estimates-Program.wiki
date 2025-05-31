# Inputs

The Housing and Households module uses only one input from previous modules:

| Input                         | Module Source | Usage                                                                   |
|-------------------------------|---------------|-------------------------------------------------------------------------| 
| MGRA XREF (`[inputs].[mgra]`) | Startup       | Used to merge MGRA level housing stock with tract level occupancy rates |

# Outputs

## MGRA level housing stock

TODO: Integration of LUDU overrides

## Tract level occupancy rate by structure type

Occupancy rates are derived from two ACS tables, [B25025 | UNITS IN STRUCTURE](https://data.census.gov/table/ACSDT5Y2020.B25024?q=B25024) and [B25032 | TENURE BY UNITS IN STRUCTURE](https://data.census.gov/table/ACSDT5Y2020.B25032?q=B25032). From the first table, we get ACS housing structures by structure type. From the second table, we get ACS households by structure type. Simply dividing the two gets us tract level occupancy rate by structure type

```math
\forall t \in \text{San Diego Tracts}, \forall st \in \text{Structure Types}; \text{Occupancy Rate}_{t,st} = \frac{\text{Households}_{t,st}}{\text{Housing Structures}_{t,st}}
```

To avoid any divide by zero errors, we set the occupancy rate to `NULL` if the housing structures is also zero. But here we actually run into a point of conflict between ACS and SANDAG. For some tracts, the ACS thinks there are no housing structures therefore there is `NULL` occupancy rate. But SANDAG thinks there are housing structures. Generally speaking, we trust our housing counts more than the ACS counts, so we still need to find some occupancy rate for these tracts. For simplicity, we just use the regional structure type specific occupancy rate.

```math
\forall st \in \text{Structure Types}; \text{Regional Occupancy Rate}_{st} = \frac{\sum \text{Households}_{st}}{\sum \text{Housing Structures}_{st}}
```