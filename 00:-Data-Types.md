### Create types
(...)
### Date and Time of Day Literals


Type | Description
-- | --
`DATE` | Defines a gregorian calendar date.
`TOD` | Defines a time of day.
`DT` | Combines a DATE and TIME_OF_DAY to define a point in time.

The `DATE`, `TOD` and `DT` literals use these prefixes:

Type | Short Form | Long Form
-- | -- | --
`DATE` | `D#` | DATE#
`TOD` | `TOD#` | TIME_OF_DAY#
`DT` | `DT#` | DATE_AND_TIME#

#### Examples of DATE literals:
`D#2012-04-14 - 14th April 2012.`
#### Examples of TIME_OF_DAY literals:
`TOD#13:29:20.500 - 1:29 pm and 20.5 seconds.`
#### Examples of DATE_AND_TIME literals:<p>
`DT#2013-05-09-13:29:20.500 - 1:29 pm and 20.5 seconds on 9th May 2013.`

