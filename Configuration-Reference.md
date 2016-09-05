These are the keys and values that are accepted in the Chucho configuration file. This document is not intended as a reference for the objects themselves. Please refer to the [Chucho API documentation](API Reference) for more information.

## Logger

**chucho::logger**

| Req | Key | Description |
| :---: | --- | --- |
| X | name | The name of the logger |
| | level | The log level, one of trace, debug, info, warn, error, fatal or off |
| | writes_to_ancestors | Whether to write to parent loggers. True or false. |
| X | Any number of objects from the writers group | |

## Writers

**chucho::activemq_writer**

| Req | Key | Description |
| :---: | --- | --- |
| X | broker | The ActiveMQ broker to which to connect |
| X | topic_or_queue | The topic or queue |
| X | consumer_type | Either topic or queue |
| X | Any object from the formatters group |
| X | Any object from the serializers group |
| | Any object from the compressors group |
| | Any number of objects from the filters group |

**chucho::async_writer**

| Req | Key | Description |
| :---: | --- | --- |
| | discard_threshold | A level indicating at what point to discard events once the queue reaches 80% capacity. Can be one of trace, debug, info, warn, error or fatal. Default is info. |
| | flush_on_destruct | Whether to flush any queued elements when the writer is destroyed. True or false. |
| | queue_capacity | The number of events that can be queued at a time. Default is 256. |
| X | Any object from the writers group | |

**chucho::cerr_writer**

| Req | Key | Description |
| :---: | --- | --- |
| X | Any object from the formatters group | |
| | Any number of objects from the filters group | |

**chucho::cout_writer**

| Req | Key | Description |
| :---: | --- | --- |
| X | Any object from the formatters group | |
| | Any number of objects from the filters group | |

**chucho::file_writer**

| Req | Key | Description |
| :---: | --- | --- |
| X | file_name | The name of the file |
| | flush | Whether to flush the file after every write. True or false. |
| | on_start | Append or truncate. Default is append. |
| X | Any object from the formatters group |
| | Any number of objects from the filters group | |
