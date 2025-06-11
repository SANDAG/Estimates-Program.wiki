# Inputs

The Housing and Households module uses only one input from previous modules:

| Input                         | Module Source | Usage                                                                   |
|-------------------------------|---------------|-------------------------------------------------------------------------| 
| MGRA XREF (`[inputs].[mgra]`) | Startup       | Used to merge MGRA level housing stock with tract level occupancy rates |

Outside the MGRA XREF, the Hosuing and Households module creates additional input data for internal use only

## MGRA level housing stock

MGRA level housing stock is both an input and an output of this module, but is listed here due to its importance. MGRA housing stock is simply aggregated from SANDAG's LUDU from the LCKey level to the MGRA level. To ensure that housing stock is assigned to the correct MGRA even through LCKey and MGRA boundary changes, we use LCKey points, which are joined to MGRAs when the point is within the MGRA

Additionally, as LUDU has land use codes instead of structure types, a mapping between the two is used, which is copied below. Note that just because a land use is listed does not imply there are actual housing units on that land use. Most of the included land uses are as a just in case measure

| Land Use Code (inclusive) | Land Use Description                           | Structure Type                |
|---------------------------|------------------------------------------------|-------------------------------|
| 1000 to 1119              | Spaced and detached single family residential  | Single Family - Detached      |
| 1120 to 1199              | Single family multiple-units                   | Single Family - Multiple Unit |
| 1300                      | Mobile homes                                   | Mobile Home                   |
| 1400 to 1499              | Group quarters                                 | Multi-Family                  |
| 1500 to 1599              | Hotel                                          | Multi-Family                  |
| 2000 to 2199              | Heavy and light industry                       | Single Family - Multiple Unit |
| 2201 to 2399              | Extractive industry and junkyard/dump/landfill | Single Family - Detached      |
| 4100 to 4199              | Airports and other transportation              | Single Family - Detached      |
| 5000 to 6099              | Commercial and Office                          | Single Family - Multiple Unit |
| 6100 to 6199              | Public Services                                | Single Family - Detached      |
| 6500 to 6599              | Hospitals and other health care                | Single Family - Multiple Unit |
| 6700 to 6799              | Military                                       | Single Family - Detached      |
| 6800 to 6899              | Universities and other schools                 | Single Family - Multiple Unit |
| 7200 to 7299              | Commercial recreation                          | Single Family - Detached      |
| 7600 to 7699              | Parks and other open space                     | Single Family - Detached      |
| 8000 to 8099              | Agriculture                                    | Single Family - Detached      |
| 9100 to 9299              | Vacant and water                               | ???                           |
| 9300                      | Indian reservation                             | ???                           |
| 9400                      | Public/semi-public                             | ???                           |
| 9500 to 9599              | Under construction                             | ???                           |
| 9600                      | Specific plan area                             | ???                           |
| 9700 to 9799              | Mixed use                                      | Multi-Family                  |

## Tract level occupancy rate by structure type

Occupancy rates are derived from two ACS tables, [B25025 | UNITS IN STRUCTURE](https://data.census.gov/table/ACSDT5Y2020.B25024?q=B25024) and [B25032 | TENURE BY UNITS IN STRUCTURE](https://data.census.gov/table/ACSDT5Y2020.B25032?q=B25032). From the first table, we get ACS housing structures by structure type. From the second table, we get ACS households by structure type. Simply dividing the two gets us tract level occupancy rate by structure type

```math
\forall t \in \text{San Diego Tracts}, \forall st \in \text{Structure Types}; \text{Occupancy Rate}_{t,st} = \frac{\text{Households}_{t,st}}{\text{Housing Structures}_{t,st}}
```

To avoid any divide by zero errors, we set the occupancy rate to `NULL` if the housing structures is also zero. But here we actually run into a point of conflict between ACS and SANDAG. For some tracts, the ACS thinks there are no housing structures therefore there is `NULL` occupancy rate. But SANDAG thinks there are housing structures. Generally speaking, we trust our housing counts more than the ACS counts, so we still need to find some occupancy rate for these tracts. For simplicity, we just use the regional structure type specific occupancy rate.

```math
\forall st \in \text{Structure Types}; \text{Regional Occupancy Rate}_{st} = \frac{\sum \text{Households}_{st}}{\sum \text{Housing Structures}_{st}}
```

## City level occupancy controls

City level occupancy controls are directly pulled from the DOF. For years between 2010 and 2019, data is pulled from the most recent E-8. For years 2020+, data is pulled from the most recent E-5. As the DOF data actually lists the vacancy rate for each city and not the occupancy rate, we subtract

```math
\forall c \in \text{San Deigo Cities}; \text{Occupancy Rate}_c = 1 - \text{Vacancy Rate}_c
```

# Outputs

TODO: Transformations to get MGRA housing stock (none) and MGRA households (some)
