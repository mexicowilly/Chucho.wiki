These are the keys and values that are accepted in the Chucho configuration file. This document is not intended as a reference for the objects themselves. Please refer to the [Chucho API documentation](API Reference) for more information.

## Logger

### chucho::logger

| Req | Key | Description |
| :---: | --- | --- |
| X | name | The name of the logger |
| | level | The log level, one of trace, debug, info, warn, error, fatal or off |
| | writes_to_ancestors | Whether to write to parent loggers. True or false. |
| X | Any number of objects from the writers group | |

## Writers

### chucho::activemq_writer

| Req | Key | Description |
| :---: | --- | --- |
| X | broker | The ActiveMQ broker to which to connect |
| X | topic_or_queue | The topic or queue |
| X | consumer_type | Either topic or queue |
| X | Any object from the formatters group |
| X | Any object from the serializers group |
| | Any object from the compressors group |
| | Any number of objects from the filters group |

### chucho::async_writer

| Req | Key | Description |
| :---: | --- | --- |
| | discard_threshold | A level indicating at what point to discard events once the queue reaches 80% capacity. Can be one of trace, debug, info, warn, error or fatal. Default is info. |
| | flush_on_destruct | Whether to flush any queued elements when the writer is destroyed. True or false. |
| | queue_capacity | The number of events that can be queued at a time. Default is 256. |
| X | Any object from the writers group | |

### chucho::cerr_writer

| Req | Key | Description |
| :---: | --- | --- |
| X | Any object from the formatters group | |
| | Any number of objects from the filters group | |

### chucho::cout_writer

| Req | Key | Description |
| :---: | --- | --- |
| X | Any object from the formatters group | |
| | Any number of objects from the filters group | |

### chucho::db2_writer

| Req | Key | Description |
| :---: | --- | --- |
| X | database | The DB2 database |
| X | user | The user |
| X | password | The password |
| X | Any object from the formatters group | |
| | Any number of objects from the filters group | |

### chucho::email_writer

| Req | Key | Description |
| :---: | --- | --- |
| X | from | The email address of the sender |
| X | to | The email address of the recipient |
| X | host | The host from which to send the email |
| | port | The port to which to connect. Default is 25. |
| X | subject | The subject line of the email |
| | user | The user name for authentication |
| | password | The password |
| X | connection_type | The type of connection, clear, ssl or starttls |
| | buffer_size | The size of the maximum number of events to send. Default is 256. |


### chucho::file_writer

| Req | Key | Description |
| :---: | --- | --- |
| X | file_name | The name of the file |
| | flush | Whether to flush the file after every write. True or false. |
| | on_start | Append or truncate. Default is append. |
| X | Any object from the formatters group |
| | Any number of objects from the filters group | |

### chucho::mysql_writer

| Req | Key | Description |
| :---: | --- | --- |
| X | host | The host of the MySQL server |
| X | user | The user name |
| X | password | The password |
| X | database | The name of the database |
| | port | The port. Default is 3306. |
| | discard_threshold | A level indicating at what point to discard events once the queue reaches 80% capacity. Can be one of trace, debug, info, warn, error or fatal. Default is info. |
| | flush_on_destruct | Whether to flush any queued elements when the writer is destroyed. True or false. |
| | queue_capacity | The number of events that can be queued at a time. Default is 256. |
| X | Any object from the formatters group |
| | Any number of objects from the filters group | |

### chucho::named_pipe_writer

| Req | Key | Description |
| :---: | --- | --- |
| X | name | The name of the pipe |
| | flush | Whether to flush after every write. Default is true. |
| X | Any object from the formatters group |
| | Any number of objects from the filters group | |

### chucho::pipe_writer

| Req | Key | Description |
| :---: | --- | --- |
| | flush | Whether to flush after every write. Default is true. |
| X | Any object from the formatters group |
| | Any number of objects from the filters group | |

### chucho::postgres_writer

| Req | Key | Description |
| :---: | --- | --- |
| X | uri | The URI of the PostgresSQL database |
| X | Any object from the formatters group |
| | Any number of objects from the filters group | |

### chucho::remote_writer

| Req | Key | Description |
| :---: | --- | --- |
| X | host | The host running the chuchod server |
| | port | The port on which the host is listening. Default is 21012. |
| | unsent_cache_max | The number of unsent events to cache. Default is 1000. |

### chucho::rolling_file_writer

| Req | Key | Description |
| :---: | --- | --- |
| ? | file_name | The name of the file. If the file roller does not set the active file name, then this field is required. |
| | flush | Whether to flush the file after every write. Default is true. |
| | on_start | Append or truncate. Default is append. |
| X | Any object from the file rollers group |
| ? | Any object from the file roll triggers group. If the file roller is not also a file roll trigger, then this field is required. |
| X | Any object from the formatters group |
| | Any number of objects from the filters group | |

### chucho::sqlite_writer

| Req | Key | Description |
| :---: | --- | --- |
| X | file_name | The name of the database file |
| X | Any object from the formatters group |
| | Any number of objects from the filters group | |

### chucho::syslog_writer

| Req | Key | Description |
| :---: | --- | --- |
| X | facility | The syslog facility. Can be one of kern, user, mail, daemon, auth, syslog, lpr, news, uucp, cron, authpriv, ftp, local0, local1, local2, local3, local4, local5, local6, or local7. |
| | host | The host, which can be omitted if writing to the local host |
| | port | The port on which the server is listening |
| X | Any object from the formatters group |
| | Any number of objects from the filters group | |

### chucho::windows_event_log_writer

| Req | Key | Description |
| :---: | --- | --- |
| X | source | The name of the log source |
| | log | The name of the log, which need not be present if the Registry is prepared outside of Chucho |
| | host | The host to which to write events, which can be omitted for the local host |
| X | Any object from the formatters group |
| | Any number of objects from the filters group | |

### chucho::zeromq_writer

| Req | Key | Description |
| :---: | --- | --- |
| X | endpoint | The ZeroMQ endpoint |
| | prefix | A message prefix, which can be used as a queue topic |
| X | Any object from the formatters group |
| X | Any object from the serializers group |
| | Any object from the compressors group |
| | Any number of objects from the filters group |
