## Still not implemented

Date and Time functions perform calculations on these date types:
    TIME, 
    DATE, 
    TIME_OF_DAY, 
    DATE_AND_TIME

Function |Explanation
-- |  --
`add_dt_time` | Adds an interval to a date and time value.
`add_tod_time` | Adds an interval to a time of day value.
`add_time` | Adds two interval values.
`concat_date_tod` | Adds a time of day value to a date.
`concat_date` | Constructs a DATE value from: Year, Month and Date values.
`concat_dt` | Constructs a DATE_AND_TIME value from: Year, Month, Date, Hour, Minute, Second and Millisecond values.
`concat_tod` | Constructs a TIME_OF_DAY value from: Hour, Minute, Second and Millisecond values.
`day_of_week` | Returns the day of week of a DATE value.
`divtime` | Divides an interval by a numeric value.
`multime` | Multiplies an interval by a numeric value.
`split_date` | Extracts the fields from a DATE value.
`split_dt` | Extracts the fields from a DATE_AND_TIME value.
`split_tod` | Extracts the fields from a TIME_OF_DAY value.
`sub_date_date` | Subtracts two date values.
`sub_dt_dt` | Subtracts two date and time values.
`sub_dt_time` | Subtracts an interval from a date and time value.
`sub_tod_tod` | Subtracts two time of day values.
`sub_tod_time` | Subtracts an interval from a time of day value.
`sub_time` | Subtracts two interval values.