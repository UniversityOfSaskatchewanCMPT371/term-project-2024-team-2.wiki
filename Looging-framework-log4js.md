# Why log4js:
* It is popular and well document logging framework.
* It has support for TypeScript.
* It could log at multiple levels and has the ability to categorize logs base on severity.
* It has flexible output and could write to many destination, concurrently.

# Documentation:
## // import log4js modules 
import * as log4js from "log4js";
import { logConfig } from './path_to_log-config';

## // apply the log configuration
log4js.configure(logConfig);

## // define and initialize a logger
logger = log4js.getLogger();
let logger: log4js.Logger;

// start logging
logger.info('info message');
logger.warn('warn message');
logger.error('error message');
logger.fatal('fatal message'); 
