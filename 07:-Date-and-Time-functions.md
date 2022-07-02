## Still not implemented

Date and Time functions perform calculations on these date types:
    TIME, 
    DATE, 
    TIME_OF_DAY, 
    DATE_AND_TIME

Function |Explanation
-- |  --
`_add_dt_time` | Adds an interval to a date and time value.
`_add_tod_time` | Adds an interval to a time of day value.
`_add_time` | Adds two interval values.
`_concat_date_tod` | Adds a time of day value to a date.
`_concat_date` | Constructs a DATE value from: Year, Month and Date values.
`_concat_dt` | Constructs a DATE_AND_TIME value from: Year, Month, Date, Hour, Minute, Second and Millisecond values.
`_concat_tod` | Constructs a TIME_OF_DAY value from: Hour, Minute, Second and Millisecond values.
`_day_of_week` | Returns the day of week of a DATE value.
`_divtime` | Divides an interval by a numeric value.
`_multime` | Multiplies an interval by a numeric value.
`_split_date` | Extracts the fields from a DATE value.
`_split_dt` | Extracts the fields from a DATE_AND_TIME value.
`_split_tod` | Extracts the fields from a TIME_OF_DAY value.
`_sub_date_date` | Subtracts two date values.
`_sub_dt_dt` | Subtracts two date and time values.
`_sub_dt_time` | Subtracts an interval from a date and time value.
`_sub_tod_tod` | Subtracts two time of day values.
`_sub_tod_time` | Subtracts an interval from a time of day value.
`_sub_time` | Subtracts two interval values.