# Required Third-Party Components
In order to compile some parts of the server, you will need to have these tools and libraries on your system:

## Services / Software
* [MySQL](http://www.mysql.com/) (Database Server for storing all Rhynn data)
* [Apache Server Software](http://httpd.apache.org/) (only required for WorldBuilder)
* [PHP](http://www.php.net) (only required for WorldBuilder)

Install MySQL with default settings or as you see fit. Just make sure you install MySQL with include files and libraries when asked. For setting up Apache and PHP, see any of the many tutorials out there - you only need Apache + PHP for the WorldBuilder, "Rhynn's level editor".

## Libraries
* [Boost C++ Library](http://www.boost.org/)
* [MySQL](http://www.mysql.com/) (library files)
* [mysql++](http://tangentsoft.net/mysql++/)
* [Qt](http://qt.nokia.com/) (only required for the MessageGenerator and DBMapper)

### Boost Setup
Most boost functionality resides in header files. However some modules need to be built before use. The server makes use of the regex module which requires building.

Download: http://sourceforge.net/projects/boost/files/boost

* extract downloaded archive
* in the boost root dir run `bootstrap.bat` / `bootstrap.sh` to build bjam
* build boost itself by invoking `bjam` on the console in the boost directory: 
`bjam --with-regex --toolset=msvc-10.0 --variant=release stage`

