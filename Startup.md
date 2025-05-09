# Inputs

The Startup module has no inputs

# Outputs

# MGRA XREF (`[inputs].[mgra]`)

TODO

## Special MGRAs (`[inputs].[special_mgras]`)

Certain MGRAs contain special kinds of population or housing and so thus must be treated differently. There are three different situations which are labeled by this output table:
1. MGRAs with prison population, aka `Group Quarters - Institutional Correctional Facilities`
2. MGRAs with only active duty military population, aka `TODO`
2. MGRAs with senior only population, aka `TODO`. Note that most senior communities are age restricted to 55+, with a few exceptions for 45+ communities.

Each row of this table contains the following information (table metadata columns not included)

| Column         | Description                                                      |
|----------------|------------------------------------------------------------------|
| `[mgra15]`     | The MGRA15 number that these age/sex restrictions are applied to |
| `[start_year]` | The year inclusive that these restrictions start applying in     |
| `[end_year]`   | The year inclusive that these restrictions stop applying in      |
| `[pop_type]`   | The type of population the restrctions apply to                  |
| `[sex]`        | (Optional) The sex the population must be                        |
| `[min_age]`    | (Optional) The minimum age inclusive the population can be       |
| `[max_age]`    | (Optional) The maximum age inclusive the population can be       |

# Description

TODO