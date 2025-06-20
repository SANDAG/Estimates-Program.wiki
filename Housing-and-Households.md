# Inputs

| Input                                          | Module Source  | Usage                                                                              |
|------------------------------------------------|----------------|------------------------------------------------------------------------------------| 
| MGRA cross-reference (`[inputs].[mgra]`)       | Startup        | Used to merge MGRA level housing stock with tract level occupancy rates            |
| Point geometry housing stock by land use       | External (LUDU)| Generate counts of housing units by structure type within each MGRA                |
| Census tract occupancy rates by structure type | External (ACS) | Apply to housing units to create households by structure type within each MGRA     |
| City total occupancy rate controls             | External (DOF) | Adjust households to match overall occupancy rate by city                          |

## Point geometry housing stock by land use

MGRA housing stock by structure type is aggregated from SANDAG's point geometry Land Use and Dwelling Unit (LUDU) dataset to the MGRA level. To ensure that housing stock is assigned to the correct MGRA, a spatial join is used to match LUDU point geometries to MGRA polygons. As LUDU contains land use codes instead of structure types, a mapping between the two is used and shown below. Note that just because a land use is listed does not imply there are housing units for that land use in a given year. Land use code definitions are maintained by SANDAG's Geographic Information Systems team with the most recent definitions [available here](https://www.sandag.org/regional-plan/sustainable-growth-and-development/land-use).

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

## Census tract occupancy rates by structure type

Occupancy rates are derived from two ACS tables, [B25025 | UNITS IN STRUCTURE](https://data.census.gov/table/ACSDT5Y2020.B25024?q=B25024) and [B25032 | TENURE BY UNITS IN STRUCTURE](https://data.census.gov/table/ACSDT5Y2020.B25032?q=B25032). The first table provides housing structures by structure type. The second table provides households by structure type. Dividing the two provides census tract occupancy rates by structure type.

```math
\forall t \in \text{San Diego Tracts}, \forall st \in \text{Structure Types}; \text{Occupancy Rate}_{t,st} = \frac{\text{Households}_{t,st}}{\text{Housing Structures}_{t,st}}
```

To avoid divide by zero errors, the occupancy rate is set to `NULL` if housing structures are zero within a census tract and structure type. This can lead to conflict between ACS data and SANDAG's LUDU. Within a census tract and structure type, the ACS may have no housing units and a `NULL` occupancy rate while SANDAG's LUDU contains housing units. In this situation, the regional occupancy rate by structure is used.

```math
\forall st \in \text{Structure Types}; \text{Regional Occupancy Rate}_{st} = \frac{\sum \text{Households}_{st}}{\sum \text{Housing Structures}_{st}}
```

## City total occupancy rate controls

City level total occupancy controls are directly pulled from the [California Department of Finance (DOF) Estimates](https://dof.ca.gov/forecasting/demographics/estimates/). For years 2010-2019, data is pulled from the most recent E-8 product at the time. For years 2020+, data is pulled from the most recent E-5 product at the time. Note the DOF provides vacancy rates, so occupancy rates are derived by simple subtraction.

```math
\forall c \in \text{San Deigo Cities}; \text{Occupancy Rate}_c = 1 - \text{Vacancy Rate}_c
```

# Outputs

TODO: Transformations to get MGRA housing stock (none) and MGRA households (some)
