# Inputs - Regional age/sex/ethnicity controls by housing type

| Input                                                   | Module Source          | Usage                                                             |
|---------------------------------------------------------|------------------------|-------------------------------------------------------------------| 
| Regional population by housing type (`[outputs].[gq]` and `[outputs].[hhp]`) | Population by Type | Used to calculate household population age/sex/ethnicity as remainder. |
| Regional age/sex/ethnicity distributions for group quarters by type | External (ACS) | Applied to group quarters population by type to get group quarters age/sex/ethnicity by type |
| Regional age/sex/ethnicity controls for total population | External (DOF) | Used to calculate household population age/sex/ethnicity as remainder. |

## Regional population by housing type (`[outputs].[gq]` and `[outputs].[hhp]`)
See [Population by Type](https://github.com/SANDAG/Estimates-Program/wiki/Population-by-Type).

## Regional age/sex/ethnicity distributions for group quarters by type
The regional age/sex/ethnicity distributions for group quarters by type are calculated using the 5-year ACS PUMS for the given estimates year (e.g. 2020 uses the 2016-2020 PUMS, 2021 the 2017-2021 PUMS, ...). For documentation, including field definitions, see the [PUMS Documentation](https://www.census.gov/programs-surveys/acs/microdata/documentation.html).

Age/sex/ethnicity is encoded using the fields `[AGEP]`, `[SEX]`, `[HISP]`, and `[RAC1P]`.

Group quarters population is identified as follows:
| Estimates year(s) | Definition                  |
|:-----------------:|-----------------------------|
| 2010              | `[RELP] IN ('14','15')`     |
| 2011              | `[RELP] IN ('13',14')`      |
| 2012-2018         | `[RELP] IN ('16','17')`     |
| 2016-2023         | `[RELSHIPP] IN ('37','38')` |

Further filtering is done to identify specific GQ types:
| Estimates year(s) | Group Quarters Type                   | Definition                                           |
| :----------------:|---------------------------------------|------------------------------------------------------|
| 2010              | College                               | `[SCHG] IN ('6', '7')`                               |
|                   | Military                              | `[ESR] IN ('4','5')`                                 |
|                   | Institutional Correctional Facilities | `[RELP] = '14' AND [AGEP] >= 10`                     |
|                   | Other                                 | all other group quarters persons                     |
|                   |                                       |                                                      |
| 2011              | College                               | `[SCHG] IN ('6', '7')`                               |
|                   | Military                              | `[ESR] IN ('4','5')`                                 |
|                   | Institutional Correctional Facilities | `[RELP] = '13' AND [AGEP] >= 10`                     |
|                   | Other                                 | all other group quarters persons                     |
|                   |                                       |                                                      |
| 2012-2018         | College                               | `[SCHG] IN ('15', '16')`                             |
|                   | Military                              | `[ESR] IN ('4','5')`                                 |
|                   | Institutional Correctional Facilities | `[RELP] = '16' AND [DIS] = '2' AND [AGEP] >= 10`     |
|                   | Other                                 | all other group quarters persons                     |
|                   |                                       |                                                      |
| 2019-2023         | College                               | `[SCHG] IN ('15', '16')`                             |
|                   | Military                              | `[ESR] IN ('4','5')`                                 |
|                   | Institutional Correctional Facilities | `[RELSHIPP] = '37' AND [DIS] = '2' AND [AGEP] >= 10` |
|                   | Other                                 | all other group quarters persons                     |

## Regional age/sex/ethnicity controls for total population
The regional age/sex/ethnicity controls for total population are derived from the most recent [California Department of Finance Projections](https://dof.ca.gov/forecasting/demographics/projections/) P-3 product available at the time. 

# Outputs - Regional age/sex/ethnicity controls by housing type
The regional age/sex/ethnicity controls for total population from the DOF are scaled to match the total population, derived from the estimates output of regional population by housing type. Subsequently, regional group quarters age/sex/ethnicity population by type is calculated by applying the distributions from the 5-year ACS PUMS to the regional population by housing type. Finally, regional household age/sex/ethnicity population is calculated as the remainder of the scaled regional age/sex/ethnicity controls for total population and the regional group quarters age/sex/ethnicity population by type.

While not an official output of the module, the regional age/sex/ethnicity controls by housing type are stored in the `[inputs].[controls_ase]` table for review and debugging purposes.


## Tract level single year of age/sex/ethnicity distribution

This is by far the most complicated piece input data, given how the ACS doesn't exactly provide the data we need and so some cursed table manipulation must be done. At a high level, this data is created by doing:
1. Get our initial ASE estimates from the ACS tables `B01001*`, where the `*` takes the values of [`A`](https://data.census.gov/table?q=B01001A), [`B`](https://data.census.gov/table?q=B01001B), [`C`](https://data.census.gov/table?q=B01001C), [`D`](https://data.census.gov/table?q=B01001D), [`E`](https://data.census.gov/table?q=B01001E), [`F`](https://data.census.gov/table?q=B01001F), [`G`](https://data.census.gov/table?q=B01001G), and [`I`](https://data.census.gov/table?q=B01001I)
2. The `B01001*` has two issues, the first of which is that the age categories are larger than we want. For example, the data is grouped to the age group of "55 to 64", instead of being split into "55 to 59", "60 and 61", and "62 to 64". In order to split the age groups, we use the table of [`B01001`](https://data.census.gov/table?q=B01001).
3. The second issue with `B01001*` is that technically, the race categories they use are not exactly what we use. For example, the table [B01001 | Sex by Age (White Alone)](https://data.census.gov/table?q=B01001A) seems to match our race category of "Non-Hispanic White", but the table actually includes the both "Hispanic White" and "Non-Hispanic White". In order to filter out this population, we use the table [B03002 | Hispanic or Latino Origin by Race](https://data.census.gov/table?q=B03002)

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

# Description

TODO