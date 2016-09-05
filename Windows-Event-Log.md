In order to use the windows_event_log_writer, you must set up your environment properly. To provide some context, writing to the Windows Event Log involves more that just sending a piece of text to it. Really, what you send is a message identifier and some format parameters. Event Viewer then uses this information to find your message in a module and then calls FormatMessage() with your provided parameters in order to get the actual message for display.

## The Message File

Since you may only create messages in Windows Event Log by message identifier, the file that has a resource with that identifier must be available. This file is part of Chucho and is installed at ${CMAKE_INSTALL_PREFIX}/lib/event_log.dll. You must ship this DLL with your application. In order for Chucho to become aware of your installation location for this DLL, you must set the environment variable CHUCHO_EVENT_LOG_DLL in your application to the location of the DLL before your windows_event_log_writer is instantiated. If this environment variable is not set, then Chucho will try to find the DLL at ${CMAKE_INSTALL_PREFIX}/lib/event_log.dll and probably fail.

## Registry

Event Viewer finds the location of the message file by looking in the registry. Chucho will try to set the registry keys when windows_event_log_writer is instantiated, but this requires administrator privileges. If your application is not running with administrator privileges, then you will have to set the registry keys yourself manually. The keys are identified by the name of the event log to which you are writing and the name of your event source, both of which are set in the constructor of the windows_event_log_writer. The keys that must be set are:

**SYSTEM\CurrentControlSet\Services\EventLog\<log name>\<source name>\EventMessageFile**: This must be the fully qualified path to the aforementioned event_log.dll.

**SYSTEM\CurrentControlSet\Services\EventLog\<log name>\<source name>\TypesSupported**: This must be the number 7.