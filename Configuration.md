## Overview
Normally, Chucho will attempt to configure itself when the first logger in an application is requested. How Chucho finds its configuration settings is a four-step process, the parameters of which may be adjusted in the chucho::configuration class.

1. If chucho::configuration::get_environment_variable() is not empty, then check the environment variable for the name of a valid configuration file. If chucho::configuration::set_environment_variable() has not been called, then the default value is CHUCHO_CONFIG. If the variable's value is the name of a valid configuration file, then we're done.
2. Check for a configuration file named by chucho::configuration::get_file_name(). The default file name is ./chucho.yaml. If chucho::configuration::get_file_name() is empty, then file configuration is disabled. If the named file is a valid configuration file, then we're done.
3. If chucho::configuration::set_fallback() has been called, then try to load the fallback configuration. If this configuration can be loaded, then we're done. The fallback configuration should be formatted just as if its text would appear in a file.
4. If chucho::configuration::allow_default() is true, which is the default, then load the default configuration. The default configuration sets one writer on the root logger that writes to stdout. Its formatter uses the pattern "%d{%H:%M:%S.%q} %-5p %.36c - %m%n".

If you do not wish for automatic configuration to occur, then you may turn it off and set up all loggers using the Chucho API.

So, a basic usage of Chucho might entail the following. You have a program like this:

    #include <chucho/log.hpp>

    int main()
    {
        std::shared_ptr<chucho::logger> lgr = chucho::logger::get("my-log");
        CHUCHO_INFO_STR(lgr, "Hello, World!");
        return EXIT_SUCCESS;
    }

And you have a file in the same directory as that program called chucho.yaml:

    - chucho::logger:
        - name: my-log
        - chucho::cout_writer:
            - chucho::pattern_formatter:
                - pattern: '%p %c %m%n' # Quotes are needed to avoid YAML eating the % as directive indicators

When you execute the program, you will see:

    INFO my-log Hello, World!

## Configuration Formats

### YAML

Chucho configuration files can be in [YAML](www.yaml.org) format. Here is a simple example, which shows the default configuration that is used in the absence of a configuration file and only if chucho::configuration::allow_default() is true. Note that the name of the "root logger" is an empty piece of text.

    - chucho::logger:
        - name: '' # The root logger's name is empty
        - chucho::cout_writer:
            - chucho::pattern_formatter:
                - pattern: '%d{%H:%M:%S.%q} %-5p %.36c - %m%n'

Chucho's interpretation of the YAML file is very generous. You may freely use sequences or mappings, but sequences are preferred, since using mappings alone can lead to unexpected behavior when more than one object of the same name is involved, as in the case of chucho::logger.

**Variables**

Variable resolution in the configuration file is performed for YAML configurations. Variable references are indicated with "${<name>}" and "$ENV{<name>}". Non-environment variables must have already been declared in the configuration file using the top-level "variables" mapping. Here is an example:

    - variables:
        MY_WRITER_TYPE: cout

    - chucho::logger:
        - name: '$ENV{MY_LOG_NAME}' # Quotes are needed to avoid YAML eating the { and } as flow mapping
        - 'chucho::${MY_WRITER_TYPE}_writer':
            - chucho::pattern_formatter:
                - pattern: '%m%n'

You may place as many "variables" mappings as you wish, but just bear in mind that if you don't make the top-level collection a sequence, then only the last "variables" mapping encountered will be retained. This is a YAML feature, not a Chucho limitation. You are also free to use YAML's anchors-and-aliases mechanism for reuse of YAML-defined objects.

### Config File

In order for Chucho to be able to read config file format files, it must be built with the CONFIG_FILE_CONFIG=ON parameter in CMake (See the file BuildOptions.cmake). The config file format used by Chucho is very similar to many other configuration file formats: any line that has some non-whitespace token followed by an equals sign is considered as a key-value pair. Here is a simple example:

    chucho.logger = my-log
    chucho.logger.my-log.writer = stdout
    chucho.writer.stdout = chucho::cout_writer
    chucho.writer.stdout.formatter = pat
    chucho.formatter.pat = chucho::pattern_formatter
    chucho.formatter.pat.pattern = %p %c %m%n

