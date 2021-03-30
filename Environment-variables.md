## What, how & why:
Papi comes with a DotEnv component. It loads specified .env files on application startup, so that they can be accessed via getenv($variableName) method anywhere in the app. Loading .env files can be configured in papi.php file - to load variables from file simply call DotEnv::load($fileName) method. 
### Examples:
* DotEnv::load('.env.local');
* DotEnv::load();
