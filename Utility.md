This module contains shared functionality between all other modules, which consists of two different rounding/integerization functions and a helper function for dealing with un-released years of ACS data.

## One-dimensional rounding/integerization (`integerize_1d`)

The input to this function is any one-dimensional list of data, and an optional control value. The output to this function is one-dimensional data of the same shape, that has been rounded and integerized such that the sum of the output data exactly matches either the sum of the input data (must sum to an integer) or the optional control value. Additionally, the following conditions hold on the final data:
* The function is deterministic, with no random allocation, so output data is guaranteed to always be the same and always make sense
* Because all input parameters must be non-negative, the output data is guaranteed to also contain only non-negative values
* Data which was initially non-zero will tend to stay non-zero, even if that means values are rounded from a tiny value like `.001` all the way up to `1`

The one-dimensional rounding/integerization code goes through the following steps:
1. If a control value was provided, scale data to the control value. If no control value was provided, set the control value as the sum of the input data
2. Round every value up to the nearest integer
3. Compute the difference between the sum of the post-rounding values and the control value
4. Find the n largest post-rounding values and decrease them by one, where n is equal to the difference from step 3

Because of how rounding up works on decimal data, it is guaranteed that the difference computed in step 3 is less than the number of positive values, which means that values could go down to zero, but it is mathematically impossible for any values to be negative. For example, take the following sample input data which sums to 11: $[1.1, 2.2, 3.3, 4.4]$. When the ceiling function is applied, we get $[1.1 \rightarrow 2, 2.2 \rightarrow 3, 3.3 \rightarrow 4, 4.4 \rightarrow 5]$, which means that the new sum is increased by $(2 - 1.1) + (3 - 2.2) + (4 - 3.3) + (5 - 4.4) = 3$, which is less than the number of positive values in the data. So in other words, since zero always rounds to zero and all input data is non-negative, rounding up can never result in a difference which is greater than the number of positive values

Do note, in order to maintain deterministic outputs, this function uses order of appearance as a tie-breaker between identical values when searching for the n largest post-rounding values (see step 4). So when there are ties, the function will prefer to adjust values which come later rather than earlier, which may result in un-desired adjustments. For example, in the following sample input data which sums to 39: $[10.1, 10.9, 10, 7]$, this rounds to $[11, 11, 10, 7]$, which requires a downward adjustment of 1. As the two values of `11` are tied, we decrease the later value which results in $[11, 10, 10, 7]$. However, under some logic, we really should have decreased the first cell, as the original value of `10.1` is closer to 10 than `10.9`. An alternative, also deterministic methodology, would be to take only the decimal point, so $[0.1, 0.9, 0.0, 0.0]$, then take the smallest non-zero values as the post-rounding values to adjust. That would enable the decrease to be as small an impact as possible

## Two-dimensional rounding/integerization (`integerize_2d`)

TOOD: For Gregor to fill out

## Dealing with non-released years of ACS data (`read_sql_query_acs`)

This function is more or less an exact copy of `pd.read_sql_query` with an extension built on that can handle a request for ACS data which is currently not released. Essentially, all SQL scripts which deal with ACS data have an `IF/ELSE` statement at the top which checks for the existence of data. If the data for the specified table/year could not be found, as ACS releases data on a 1-2 year lag, then an error message is returned. This function detects the presence of the error message and re-runs the query using the previous year instead. 