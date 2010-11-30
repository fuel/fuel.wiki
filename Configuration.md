Fuel keeps all the configuration options inside the `fuel/app/config/` directory. Currently the following configuration files are available: 

* always_load.php
* config.php
* db.php
* routes.php


## Always Load

The always load configuration file does just as the name implies. Allows you to set classes, configs, and language files that are loaded and always available through out the script.

## Config

The `config.php` file contains the majority of the config options and below is a summary of each: 

* index_file = The name of your index file. By default it is set as index.php but you can set it to false and use mod_rewrite. 
* environment = The name of your environment. Can be set to any of the following: 
	 * Env::DEVELOPMENT
	 * Env::TEST
	 * Env::QA
	 * Env::PRODUCTION
* show_notices = Some helper functions return false instead of an expected return type on invalid input, do you want Fuel to show notices explaining why false was returned? Even when true, only shows when environment is not PRODUCTION
