
### Logging strategy

## Configurable Log level
Supports custom log levels. Custom log levels can be defined in configuration file

## Configurable Log file location
Supports custom file location. log file local can be defined in configuration file

## Separate files for different areas of interest


## Timestamps
Logs must contain timestamps,  "rolling log files"
Each log file is rolled out every day, and the file without date in its name is the current log file.
Suppose today is 2015-07-09, and at midnight, log4j will back up the controller.log file into controller.log.2015-07-10, and the controller.log file become logging for the new day


## Every class must contain logger


## Exception handling
The code use structured exception handlers (try {} catch {} etc) or function-based error handling.
all error information was catch by log4j 

e.g
try{

}catch(Exception e){
	logger.error(e);
}
