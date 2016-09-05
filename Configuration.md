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