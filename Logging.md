In order to get info about the system at runtime or after a certain incident you'll need some logs where all necessary data about the status of the application is provided. 
For this purpose EZ-shopping uses Logback.
In order to configure Logback we need to create a xml file and name it:
* logback.xml <br>
or
* logback-spring.xml 

This file will be found at runtime and all configurations from it will be applied.

### Logback configuration
Inside this config file, we can define:
* the path where all the logs will be saved
<img src="img/log_path.png">

* appenders that define the name of the log-file, the pattern for the log itself, and the rolling policy
<img src="img/appender.png">

* loggers which define from which classes or packages the logs will be shown 
<img src="img/logger.png">

* also define the log level: TRACE, DEBUG, INFO, WARN, ERROR, OFF