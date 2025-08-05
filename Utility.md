This module contains shared functionality between all other modules, which consists of two different rounding/integerization functions and a helper function for dealing with un-released years of 5-year American Community Survey (ACS) datasets.

## One-dimensional rounding/integerization (`integerize_1d`)

The input to this function is any one-dimensional list of data, and an optional integer control value. The output to this function is one-dimensional data of the same shape, that has been rounded and integerized such that the sum of the output data exactly matches either the sum of the input data (must sum to an integer) or the optional control value. Additionally, the following conditions hold on the final data:
* The function is deterministic, with no random allocation, so given the same input data, output data is guaranteed to always be the same and always make sense
* Because all input parameters must be non-negative, the output data is guaranteed to also contain only non-negative values

The one-dimensional rounding/integerization code goes through the following steps:
1. If a control value was provided, scale data to the control value. If no control value was provided, set the control value as the sum of the input data
2. Round every value up to the nearest integer
3. Compute the difference between the sum of the post-rounding values and the control value
4. Compute the difference between the original values and the rounded up values
5. Using Step 4, find the `n` data points which had the largest change in value when rounding up, where `n` is equal to the difference from Step 3. Decrease those `n` data points by one

Because of how rounding up works on decimal data, it is guaranteed that the difference computed in step 3 is less than the number of positive values, which means that when correcting for rounding error, values could go down to zero, but it is mathematically impossible for any values to be negative. For example, take the following sample input data which sums to 11: $[1.1, 2.2, 3.3, 4.4]$. When the ceiling function is applied, we get $[1.1 \rightarrow 2, 2.2 \rightarrow 3, 3.3 \rightarrow 4, 4.4 \rightarrow 5]$, which means that the new sum is increased by $(2 - 1.1) + (3 - 2.2) + (4 - 3.3) + (5 - 4.4) = 3$, which is less than the number of positive values in the data. So in other words, since zero always rounds to zero and all input data is non-negative, rounding up can never result in a difference which is greater than the number of positive values.

Do note, in order to maintain deterministic output, this function uses order of appearance as a tie-breaker between identical differences (see Step 4). This means assuming differences are equal, the value which is decreased will be the value which occurs later on in the original data. But of course, this tie-breaker is rarely used as the chances of data being identical after applying ACS Tract rates is fairly small

## Two-dimensional rounding/integerization (`integerize_2d`)

The input to this function is any two-dimensional array of data, a one-dimensional list of row controls, a one-dimensional list of column controls, an optional "condition" parameter, and an optional list of integer "nearest_neighbors" to use for the "Nearest Neighbor" allocation strategy.

After some basic input data validation, column data is rounded preserving column control totals using the `integerize_1d` function, then rounding error is corrected to match the row controls.

Preserving column control totals while correcting rounding error for row controls is done using an integer reallocation process. Rows with positive deviations have their smallest non-zero column decreased in increments of -1. Rows with negative deviations have their largest non-zero column that was previously decreased for rows with positive deviations increased in increments of +1. This is repeated until all rows are either equal to or less than their row control total, depending on the "condition" parameter.

For rows with negative deviations, is not always possible to find non-zero columns that were decreased for rows with positive deviations. Subsequently, the non-zero requirement is relaxed to a "Nearest Neighbors" strategy, a more flexible alternative. Under this strategy, zero-valued columns with non-zero columns in a "neighborhood" around them are eligible for increase. Multiple values for the "neighborhood" are explored as each fail, provided by the "nearest_neighbors" input parameter. If all "neighborhood" values fail, the non-zero requirement is completely abandoned and all columns that were decreased for rows with positive deviations are allowed. As the "Nearest Neighbors" strategy looks in a neighborhood of nearby columns, column ordering in the array is a critical component to the strategy.

Both the "Nearest Neighbors" and abandonment of the non-zero requirement can lead to values being increased in columns that are implausible for the row. For example, in the "Population by Age Sex Ethnicity" module, a row defined as a MGRA containing male-only adult persons may have female or juvenile values increased if the function cannot reallocate to non-zero columns. This necessitates the use of an additional "balancer" in the "Population by Age Sex Ethnicity" module for special MGRAs.

## Dealing with un-released ACS 5-year Detailed Tables (`read_sql_query_acs`)

This function is a wrapper for `pd.read_sql_query` with an extension built in that handles requests for ACS 5-year Detailed Tables data that are currently not released. Essentially, all SQL scripts dealing with ACS data have an `IF/ELSE` statement at the top which checks for the existence of data. If the data for the specified table/year could not be found, then an error message is returned. This function detects the presence of the error message and re-runs the query using the previous year instead. 

### A Note on ACS 5-year Detailed Tables

The Estimates Program uses a large number of ACS 5-year Detailed Tables, typically by combining two or more tables together in order to get the distribution of some variable within a census tract. For example, to compute the distribution of households by household income for a census tract, the households by household income table is combined with the total households table. This provides highly granular and specific data for each estimate year of the Estimates Program.

The year of the estimate determines the ACS 5-year release to use. An estimate made for 2020 will use the 2016-2020 ACS 5-year, an estimate made for 2021 will use the 2017-2021 ACS 5-year, and so on and so forth. SANDAG's Estimates Program and the Census Bureau have different release schedules. SANDAG typically releases estimates data at a roughly six-month time lag from year end, while the Census Bureau typically releases ACS 5-year Detailed Tables at a roughly one-year time lag from year end ([see the ACS data release schedule](https://www.census.gov/programs-surveys/acs/news/data-releases.html)).

For example, in the summer of 2025, SANDAG aims to release estimates years up to 2024, but the Census Bureau plans to release the ACS 5-year 2020-2024 Detailed Tables in December 2025. With no alternative data source, SANDAG's Estimates Program reverts to using the ACS 5-year 2019-2023 release for estimate year 2024.