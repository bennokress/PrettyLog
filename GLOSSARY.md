# PrettyLog

A Swift package that formats log statements and hands them to log targets the app defines.

## Language

**Log Level**:
A severity with an emoji and a priority, defined by the app as one of a fixed set of levels. The priority identifies the level and orders the levels; within one app no two levels share a priority. The package gives levels no meaning of its own.
_Avoid_: Semantic log level, severity, log type

**Level Priority Filter**:
The set of log levels a log target accepts: all, none, only the given levels, or the levels whose priority is from a given level's upward, up to it, or between two levels'. A level outside the filter never reaches the target.
_Avoid_: Level filter, priority range, log range

**Log Category**:
A name that titles a log statement, defined by the app. The package gives categories no meaning and ships only one, the empty category for a statement without one.
_Avoid_: Custom category, tag, topic

**Log Target**:
A destination for log statements, defined by the app. It receives finished log statements, gives them their form and passes them on, for example to the console or a backend.
_Avoid_: Logger, sink

**Log Statement**:
One message with a log level, a log category and a text, on its way to the log targets.
_Avoid_: Log entry, log line, log event
