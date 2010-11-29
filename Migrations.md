Migrations are a convenient way for you to alter your database in a structured and organized manner. You could edit fragments of SQL by hand but you would then be responsible for telling other developers that they need to go and run them. You’d also have to keep track of which changes need to be run against the production machines next time you deploy.

The database table `migration` tracks which migrations have already been run so all you have to do is update your application files and call `Migrate::current()` to work out which migrations should be run. The current version is found in core/config/migration.php so like any other config file you should copy this to app/config to make changes.

**Anatomy of a Migration**

	<?php defined('COREPATH') OR exit('No direct script access allowed');

	class Migration_Example extends Migration {

		function up()
		{
			DB::query('CREATE TABLE `articles` (`id` INT(11), `title` VARCHAR(100), `body` TEXT);')->execute();
		}

		function down()
		{
			DB::query('DROP TABLE `articles`')->execute();
		}
	}

This file should be app/migrations/001_Example.php. The prefix should be an incremental count starting at 001, do not skip numbers and do not have two numbers that match.

**Running Migrations**

    Migrate::up(); // Go to the next migration in order
    Migrate::down(); // Rollback one migration
    Migrate::current(); // Use whichever version is specific in the config file
    Migrate::version(); // Go to a specific version

