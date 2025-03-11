# Inputs

The Startup module has no inputs

# Outputs

## Special MGRAs

Certain MGRAs contain special kinds of population or housing and so thus must be treated differently. There are three different situations which are labeled by this output table:
1. MGRAs with prison population
2. MGRAs with senior only population. This is not referring to retirement home businesses, but rather to full neighborhoods which are restricted to seniors (TODO: Isn't it actually 55+?)
3. MGRAs with military dependent population (TODO: [#25](https://github.com/SANDAG/Estimates-Program/issues/25))

Thankfully, no MGRAs contain a mix of special populations + regular populations, so there is no additional complexity required to separate them out. What this means is that if an MGRA is labeled as being `male_adult_prison`, then MGRA contains only male adult prisoners. If an MGRA is labeled as being `senior`, then the MGRA contains only senior population

## ACS Derived Tables

Each of these ACS derived tables has similar methodology to each other, so the tables are included here in one large section. For the most part, the methodology involves combining two or more ACS tables to get tract level "rates", which can then be applied to other geographies. For example, if we compute the distribution of households by household income for a tract, we can assume that for every MGRA in the tract, the household income distribution will roughly match that of the parent tract.

Also note that Estimates and the ACS have different release schedules. This means that the most recent year of data we release is not based on the same year of ACS data. For example, in the 2023 Estimates, we released data for 2020-2023. The years 2020-2022 were directly derived from the respective year of ACS data. However, for 2023, we re-used 2022 data as the ACS had not yet released new data. This fact is reflected in all the below tables, as the final year of ACS data will be duplicated.

### Tract level occupancy rates by structure type

Occupancy rates are derived from two ACS tables, [B25025 | UNITS IN STRUCTURE](https://data.census.gov/table/ACSDT5Y2020.B25024?q=B25024) and [B25032 | TENURE BY UNITS IN STRUCTURE](https://data.census.gov/table/ACSDT5Y2020.B25032?q=B25032). From the first table, we get ACS housing structures by structure type. From the second table, we get ACS households by structure type. Simply dividing the two gets us tract level occupancy rate by structure type

```math
\forall t \in \text{San Diego Tracts}, \forall st \in \text{Structure Types}; \text{Occupancy Rate}_{t,st} = \frac{\text{Households}_{t,st}}{\text{Housing Structures}_{t,st}}
```

To avoid any divide by zero errors, we set the occupancy rate to `NULL` if the housing structures is also zero. But here we actually run into a point of conflict between ACS and SANDAG. For some tracts, the ACS thinks there are no housing structures therefore there is `NULL` occupancy rate. But SANDAG thinks there are housing structures. Generally speaking, we trust our housing counts more than the ACS counts, so we still need to find some occupancy rate for these tracts. For simplicity, we just use the regional structure type specific occupancy rate.

```math
\forall st \in \text{Structure Types}; \text{Regional Occupancy Rate}_{st} = \frac{\sum \text{Households}_{st}}{\sum \text{Housing Structures}_{st}}
```

Finally, the most recent year of data is duplicated due to differing release schedules between SANDAG and the ACS

### Tract level average household size 

Average household size is derived from two ACS tables, [B25032 | TENURE BY UNITS IN STRUCTURE](https://data.census.gov/table/ACSDT5Y2020.B25032?q=B25032), and [B09019 | HOUSEHOLD TYPE (INCLUDING LIVING ALONE) BY RELATIONSHIP](https://data.census.gov/table/ACSDT5Y2020.B09019?q=B09019). From the first table, we get ACS households. From the second table, we get ACS household population. Simply dividing the two gets us tract level household size

```math
\forall t \in \text{San Diego Tracts}; \text{Household Size}_t = \frac{\text{Household Population}_t}{\text{Households}_t}
```

To avoid any divide by zero errors, we set the household size to `NULL` if the households is also zero. But here we actually run into a point of conflict between ACS and SANDAG. For some tracts, the ACS thinks there are no housing structures, therefore there are no households, and therefore household size is `NULL`. But SANDAG thinks there are housing structures and therefore households, so we need the household size. Generally speaking, we trust our housing counts more than the ACS counts, so we still need to find some household size for these tracts. For simplicity, we just use the regional household size.

```math
\text{Regional Household Size} = \frac{\sum \text{Household Population}}{\sum \text{Households}}
```

Finally, the most recent year of data is duplicated due to differing release schedules between SANDAG and the ACS

### Tract level household income distribution

The household income distribution is derived from two ACS tables, [B25032 | TENURE BY UNITS IN STRUCTURE](https://data.census.gov/table/ACSDT5Y2020.B25032?q=B25032) and [B19001 | HOUSEHOLD INCOME IN THE PAST 12 MONTHS](https://data.census.gov/table/ACSDT5Y2020.B19001?q=B19001). From the first table, we get total households in each Census Tract. From the second table, we get households by household income in each Census Tract. Simplify dividing the two gets us tract level household income distribution

```math
\forall t \in \text{San Diego Tracts}, \forall hhi \in \text{Household Income Category}; \text{Distribution}_{t,hhi} = \frac{\text{Households in Income Category}_{t,hhi}}{\text{Households}_t}
```

To avoid any divide by zero errors, we set the household income distribution to `NULL` if the households are also zero. But here we actually run into a point of conflict between ACS and SANDAG. For some tracts, the ACS thinks there are no housing structures, therefore there are no households, and therefore the income distribution is `NULL`. But SANDAG thinks there are housing structures and therefore households, so we need an income distribution. Generally speaking, we trust our housing counts more than the ACS counts, so we still need to find some household income distribution for these tracts. For simplicity, we just use the regional household income distribution

```math
\forall hhi \in \text{Household Income Category}; \text{Regional Household Income Distribution}_{hhi} = \frac{\sum \text{Households in Income Category}_{st}}{\sum \text{Households}_{st}}
```

### Tract level single year of age/sex/ethnicity distribution

This is by far the most complicated piece input data, given how the ACS doesn't exactly provide the data we need and so some cursed table manipulation must be done. At a high level, this data is created by doing:
1. Get our initial ASE estimates from the ACS tables `B01001*`, where the `*` takes the values of [`A`](https://data.census.gov/table?q=B01001A), [`B`](https://data.census.gov/table?q=B01001B), [`C`](https://data.census.gov/table?q=B01001C), [`D`](https://data.census.gov/table?q=B01001D), [`E`](https://data.census.gov/table?q=B01001E), [`F`](https://data.census.gov/table?q=B01001F), [`G`](https://data.census.gov/table?q=B01001G), and [`I`](https://data.census.gov/table?q=B01001I)
2. The `B01001*` has two issues, the first of which is that the age categories are larger than we want. For example, the data is grouped to the age group of "55 to 64", instead of being split into "55 to 59", "60 and 61", and "62 to 64". In order to split the age groups, we use the table of [`B01001`](https://data.census.gov/table?q=B01001).
3. The second issue with `B01001*` is that technically, the race categories they use are not exactly what we use. For example, the table [B01001 | Sex by Age (White Alone)](https://data.census.gov/table?q=B01001A) seems to match our race category of "Non-Hispanic White", but the table actually includes the both "Hispanic White" and "Non-Hispanic White". In order to filter out this population, we use the table [B03002 | Hispanic or Latino Origin by Race](https://data.census.gov/table?q=B03002)

## City Controls for Population, Housing, and Households

The exact variables contained in our city controls are population by housing type (household, military group quarters, college group quarters, prison group quarters, and all other group quarters) and housing/households by structure type (single family detached, single family multiple units, multiple family, and mobile homes). A large number of these variables are directly copied from or derived from data provided by the California Department of Finance's E-5 product (DOF E-5). We always use the most recent vintage of the DOF E-5 data product.

The only other data source used for our city controls is our official count of dwelling units from the `LUDU` (Land Use and Dwelling Units) tables. These tables are created directly from San Diego County Tax Assessor data, with some minor corrections regarding exact unit counts and land use codes. We consider our `LUDU` housing unit counts to be more accurate than what is provided to us by the Census Bureau and from the CA DOF.

The following table explicitly gives the data source of every variable or variables and any relevant transformations

| Variable(s)        | Data Source | Description                                                                                                                                                                                    | 
|--------------------|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Population by type | CA DOF E-5  | Population by type for each city. Data is a direct copy of CA DOF E-5                                                                                                                          | 
| Housing by type    | LUDU        | Housing structures by type for each city. Data is a aggregated to the city level from LUDU, but is otherwise a direct copy                                                                     | 
| Households by type | Derived     | Households by type for each city. CA DOF E-5 additionally provides a generic occupancy rate for each city. The occupancy rate is applied to the city housing by type to get households by type |

Yes, this does mean that we apply a generic occupancy rate, which is for all housing structures of any type, to housing stock by type. We definitely lose some granularity in the data as a result, we may change this methodology. For discussion of the issue, see [#28](https://github.com/SANDAG/Estimates-Program/issues/28)

## Regional Group Quarters Age/Sex/Ethnicity Distribution

The regional group quarters age/sex/ethnicity distribution is split by the standard sex/eth categories, but also uses single year of age as opposed to our standard age groups. Additionally, the data is split by every kind of group quarters population, including college, military, prison, and all other group quarters. 

With respect to military, the distribution is further split by:
* Military group quarters, as in those who are actively living in group quarters facilities on military bases
* Military dependent population, as in the families of active duty military who do not live in group quarters facilities. This is not a group quarters distribution, but it is included here anyway do to the similarity of processing

The reason we require military dependent population is that in a few military bases, such as Camp Pendleton and Miramar (TODO: Verify), families of active duty military live on base. The military dependent age/sex/ethnicity distribution is very different from the general household population distribution. 

With respect to prison, the distribution is further split by prison type, including distributions for juvenile male, mixed gender juvenile, male adult, and female adult. In the case that a prison contains both juvenile and adult population, such as in the East Mesa Facilities, the distributions will be mixed according to the population in each separate facility. Also note that there are no juvenile female facilities, which is why there is a mixed gender juvenile distribution.

With respect to all other group quarters, this distribution includes facilities such as orphanages, nursing/convalescent homes, hospitals (TODO: not sure about this one), monasteries, etc. Unfortunately, our group quarters data lacks the level of detail needed to distinguish these different facilities from each other, so they are grouped together. This does mean that an orphanage will have a bunch of very old people in it, since the distributions are mixed together, but that's just a limitation of our data

As to the actual datasource, all distributions are derived from a large set of ACS PUMS person level data, specifically the 2011-2015 and the 2016-2020. We do not use data later than 2020 due to the effect of the COVID-19 pandemic. The distributions are also held constant for all years of the Estimates program. Note that many of these points are currently under discussion, please see [#16](https://github.com/SANDAG/Estimates-Program/issues/16). 

For each person, the age/sex/ethnicity is encoded using the variables of `[AGEP]`, `[SEX]`, `[HISP]`, and `[RAC1P]`. Group quarters population is determined using `[RELP] IN (16, 17)` for the 2011-2015 data, and using `[RELSHIPP] IN (37, 38)` for the 2016-2022 data. Then, further filtering is done to get the specific GQ types:
* Military group quarters is determined using `[ESR] IN (4, 5)`
* College group quarters is determined using `[SCHG] IN (15, 16)`
* For lack of better variables in PUMS data to make this determination, prison group quarters are determined by taking the non-disabled (`[DIS] = 2`) institutionalized (`[RELP] = 16` for 2011-2015, `[RELSHIPP] = 37` for 2016-2020) population
* Also for lack of better variables, all other group quarters are determined by taking the disabled (`[DIS] = 1`) institutionalized (`[RELP] = 16` for 2011-2015, `[RELSHIPP] = 37` for 2016-2020) population

Additional work is done on the prison distribution, where it is further split based on age/sex thresholds. For example, the male juvenile distribution is determined by filtering out female population and any population over the age of 18. As another example, the female adult distribution is determined by filtering out male population and any population aged 18 or younger. 

Age filtering is additionally done on all group quarters distributions. For example, the military group quarters has a cap on the age which can be found in (TODO: link). This is not saying that once you are over the age of (TODO), you are fired from the military. Remember that this is specifically about the military living in group quarters, or in dorms. Above a certain age, most military either live outside the dorms or have left the military. To see all age restrictions, see the code at (TODO. My thought here is that these numbers may be updated, so better to refer directly to the code)

Finally, distributions are actually calculated from the population weight variable `[PWGTP]`. Although not the exact meaning of the variable, you can think of it as being the number of people who have the listed characteristics. For every population type, the total `[PWGTP]` is computed and used to compute the distribution of `[PWGTP]` across the different age/sex/ethnicity categories. 

## Region Controls

There are two regional control tables which each contain different sets of variables. The first regional control table contains population data split by population type, age, sex, and race/ethnicity. The second regional control table contains household characteristics data, with columns for households by household size, by presence of children, and by number of workers.

### Regional population by type, age, sex, and race/ethnicity controls

TODO

### Regional household characteristics controls

TODO

# Description

TODO