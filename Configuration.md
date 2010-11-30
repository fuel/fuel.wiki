Fuel keeps all the configuration options inside the `fuel/app/config/` directory. Currently the following configuration files are available: 

* always_load.php
* config.php
* db.php
* routes.php


## Always Load

The always load configuration file does just as the name implies. Allows you to set classes, configs, and language files that are always loaded and available through out the script.

## Config

The `config.php` file contains the majority of the config options and below is a summary of each: 

* index_file = The name of your index file. By default it is set as index.php but you can set it to false and use mod_rewrite. 
* environment = The name of your environment. Can be set to any of the following: 
	 * Env::DEVELOPMENT
	 * Env::TEST
	 * Env::QA
	 * Env::PRODUCTION
* show_notices = Some helper functions return false instead of an expected return type on invalid input, do you want Fuel to show notices explaining why false was returned? Even when true, only shows when environment is not PRODUCTION
* error_throttling = Limits the number of errors that recieve full reporting and/or logging to prevent out-of-memory crashes.
* language = Your default language. Language files are stored in `fuel/app/lang/` then inside another folder for each language. Example: `fuel/app/lang/en` for english
* locale = Your default locale.
* server_gmt_offset = in seconds the server offset from gmt timestamp when time() is used 
* default_timezone **optional**, if you want to change the server's default timezone
* log_threshold = Logging Threshold.  Can be set to any of the following:
	 * Log::NONE
	 * Log::ERROR
	 * Log::DEBUG
	 * Log::INFO
	 * Log::ALL
* log_path = The path to your logs folder. The default is `APPPATH.'logs/'`
* security = Allows you to setup csrf protection
* packages = These packages are loaded on Fuel's startup.  You can specify them in the following manner:
```php¬
 ..array('auth'); // This will assume the packages are in PKGPATH
```
Use this format to specify the path to the package explicitly
```php
array(
 ...array('auth'	=> PKGPATH.'auth/')
);
```