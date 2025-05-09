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

# Description

TODO