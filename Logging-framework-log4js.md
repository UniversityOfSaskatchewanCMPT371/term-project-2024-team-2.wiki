# Why log4js:
* It is popular and well document logging framework.
* It has support for TypeScript.
* It could log at multiple levels and has the ability to categorize logs base on severity.
* It has flexible output and could write to many destination, concurrently.

# Documentation:
## Import log4js modules 
```js
import * as log4js from "log4js";
import { logConfig } from './path_to_log-config';
```

## Apply the log configuration
```js
log4js.configure(logConfig);
```

## Define and initialize a logger
```js
logger = log4js.getLogger();
let logger: log4js.Logger;
```

## Start logging
```js
logger.info('info message');
logger.warn('warn message');
logger.error('error message');
logger.fatal('fatal message'); 
```
