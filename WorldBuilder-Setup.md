The WorldBuilder is Rhynn's "Level Editor". It is web-based, meaning it runs in the browser and needs a web server run locally if you want to use it on your machine.

## Required Programs
* [Apache Server Software](http://httpd.apache.org/) (only required for WorldBuilder)
* [PHP](http://www.php.net) (only required for WorldBuilder)

For setting up Apache and PHP, see any of the many tutorials out there. Make sure you install PHP with MySQL support.

## WorldBuilder Configuration
Adjust worldbuilder/modules/DBC.php: Inside function `connect()` replace the db username and password with your MySQL credentials (access to the fw_core tables).
Make sure the worldbuilder directory is accessible using Apache/PHP and browse the directory with your web browser. The worldbuilder should show in your browser.

Note that this assumes you have initialized the database (see server build guide).

![WorldBuilder](http://www.rhynn.com/wiki/worldbuilder.png)

