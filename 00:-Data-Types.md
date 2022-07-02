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

### Duration Literals

Unit | Description
-- | --
`d` | Days
`h` | Hours
`m` | Minutes
`s` | Seconds
`ms` | Milliseconds

#### The prefix and duration units are not case sensitive. For example:
`T#12h15m is the same duration as TIME#12H15M.`

#### The underscore (_) character can be used to improve readability. For example:
`T#12h_15m`

#### Negative intervals are represented using the minus (-) character immediately after the duration prefix. For example:
`T#-250ms represents -250 milliseconds.`

#### Real numbers can be used for fractional duration values. For example:
`Time#1.5h represents 1 hour and 30 minutes.`

