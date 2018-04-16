## Overview
Normally, Chucho will attempt to configure itself when the first logger in an application is requested. How Chucho finds its configuration settings is a four-step process, the parameters of which may be adjusted in the chucho::configuration class.

1. If `chucho::configuration::get_environment_variable()` is not empty, then check the environment variable for the name of a valid configuration file. If `chucho::configuration::set_environment_variable()` has not been called, then the default value is `CHUCHO_CONFIG`. If the variable's value is the name of a valid configuration file, then we're done.
2. Check for a configuration file named by `chucho::configuration::get_file_name()`. The default file name is `./chucho.yaml`. If `chucho::configuration::get_file_name()` is empty, then file configuration is disabled. If the named file is a valid configuration file, then we're done.
3. If `chucho::configuration::set_fallback()` has been called, then try to load the fallback configuration. If this configuration can be loaded, then we're done. The fallback configuration should be formatted just as if its text would appear in a file.
4. If `chucho::configuration::allow_default()` is true, which is the default, then load the default configuration. The default configuration sets one writer on the root logger that writes to stdout. Its formatter uses the pattern `%d{%H:%M:%S.%q} %-5p %.36c - %m%n`.

If you do not wish for automatic configuration to occur, then you may turn it off and set up all loggers using the Chucho API.

So, a basic usage of Chucho might entail the following. You have a program like this:

```C++
#include <chucho/log.hpp>

int main()
{
    std::shared_ptr<chucho::logger> lgr = chucho::logger::get("my-log");
    CHUCHO_INFO_STR(lgr, "Hello, World!");
    return EXIT_SUCCESS;
}
```

And you have a file in the same directory as that program called chucho.yaml:

```YAML
- chucho::logger:
    - name: my-log
    - chucho::cout_writer:
        - chucho::pattern_formatter:
            - pattern: '%p %c %m%n' # Quotes are needed to avoid YAML eating the % as directive indicators
```

When you execute the program, you will see:

    INFO my-log Hello, World!

## Configuration Formats

### YAML

Chucho configuration files can be in [YAML](http://www.yaml.org) format. Here is a simple example, which shows the default configuration that is used in the absence of a configuration file and only if `chucho::configuration::allow_default()` is true. Note that the name of the "root logger" is an empty piece of text or the alias `<root>`.

```YAML
- chucho::logger:
    - name: '<root>' # The root logger's name is empty
    - chucho::cout_writer:
        - chucho::pattern_formatter:
            - pattern: '%d{%H:%M:%S.%q} %-5p %.36c - %m%n'
```

Chucho's interpretation of the YAML file is very generous. You may freely use sequences or mappings, but sequences are preferred, since using mappings alone can lead to unexpected behavior when more than one object of the same name is involved, as in the case of `chucho::logger`.

**Variables**

Variable resolution in the configuration file is performed for YAML configurations. Variable references are indicated with `${<name>}` and `$ENV{<name>}`. Non-environment variables must have already been declared in the configuration file using the top-level `variables` mapping. Here is an example:

```YAML
- variables:
    MY_WRITER_TYPE: cout

- chucho::logger:
    - name: '$ENV{MY_LOG_NAME}' # Quotes are needed to avoid YAML eating the { and } as flow mapping
    - 'chucho::${MY_WRITER_TYPE}_writer':
        - chucho::pattern_formatter:
            - pattern: '%m%n'
```

You may place as many `variables` mappings as you wish, but just bear in mind that if you don't make the top-level collection a sequence, then only the last `variables` mapping encountered will be retained. This is a YAML feature, not a Chucho limitation.

You are also free to use YAML's anchors-and-aliases mechanism for reuse of YAML-defined objects.

### JSON

To use JSON configuration files, Chucho must be built with the option `JSON_CONFIG=ON`. The JSON uses the key `chucho_loggers` to hold a collection of loggers that have the logger names as the keys. Here is a simple example, which shows the default configuration that is used in the absence of a configuration file and only if `chucho::configuration::allow_default()` is true.

```JSON
{
  "chucho_loggers": {
    "<root>": {
      "writers": [{
        "chucho::cout_writer": {
          "chucho::pattern_formatter": {
            "pattern": "%d{%H:%M:%S.%q} %-5p %.36c - %m%n"
          }
        }
      }]
    }
  }
}
```

### Config File

In order for Chucho to be able to read config file format files, it must be built with the `CONFIG_FILE_CONFIG=ON` parameter in CMake (See the file `cmake/BuildOptions.cmake`). The config file format used by Chucho is very similar to many other configuration file formats: any line that has some non-whitespace token followed by an equals sign is considered as a key-value pair. Here is a simple example:

```
chucho.logger = my-log
chucho.logger.my-log.writer = stdout
chucho.writer.stdout = chucho::cout_writer
chucho.writer.stdout.formatter = pat
chucho.formatter.pat = chucho::pattern_formatter
chucho.formatter.pat.pattern = %p %c %m%n
```

### Log4cplus

Chucho can be built with the ability to read log4cplus configuration files by passing LOG4CPLUS_CONFIG=ON on the CMake command line (See the file BuildOptions.cmake). Support for log4cplus files is intended to aid in migration. So, if you already have code reading log4cplus configuration files, you may painlessly switch to Chucho without having to rewrite the configurations.

## User-defined Types

User-defined types may appear in the configuration file. In order to create a type that you can configure, you have to do a few things. First, the type that will appear in the configuration file must inherit from chucho::configurable. If you are creating a custom writer, for example, it will already inherit from chucho::writer, so it will be set to be configurable already. Next, you must create two accompanying types to go along with your new configurable: a memento and a factory, which are inherited from chucho::memento and chucho::configurable_factory respectively.

The factory does two things: it creates the memento and it creates the configurable. The job of the memento is to build up information about the object as the configuration is read. Then, the factory uses the information in the memento to create the actual object when its section of the configuration file is done being read. Please refer to the existing Chucho mementos and factories for examples of how this is actually done.

If you are creating a custom writer, please have your factory inherit from chucho::writer_factory and your memento inherit from chucho::writer_memento. The writer_memento already has code for handling the formatter and the filters, as does the factory.

Finally, at run time, you must call chucho::configurator::add_configurable_factory() before configuration occurs. This makes your classes available to the configuration mechanism.

Please don't give your configurable a name that is already in use. The names of all predefined Chucho configurables begin with the prefix "chucho::". Thank you.