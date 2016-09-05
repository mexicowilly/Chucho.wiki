These are the keys and values that are accepted in the Chucho configuration file. This document is not intended as a reference for the objects themselves. Please refer to the [Chucho API documentation](API Reference) for more information.

## Logger

**chucho::logger**

| Req | Key | Description |
| --- | --- | --- |
| X | name | The name of the logger |
| | level | The log level, one of trace, debug, info, warn, error, or off |
| | writes_to_ancestors | Whether to write to parent loggers. True or false. |
| X | Any number of objects from the writers group | |

## Writers
