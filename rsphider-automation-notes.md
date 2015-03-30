## Things that need to be automated
* table creation
  * Looks like this is done in `admin/install_tables.php`
    * Automatic creation of tables: `cd rsphider/admin/ ; echo "" | php5 -R 'include("install_tables.php");' -B 'parse_str($argv[1], $_GET);' 'f=1&db_num=0'`
    * c.f. http://php.net/manual/en/features.commandline.php#116023

