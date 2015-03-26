### Installing files
***
Chose one of the listed methods:
* **_Bundle_ Install**
  * Download *Silla.IO* release from the [Official Releases](https://github.com/WeAreAthlon/silla.io/releases) page.
  * Extract and place the contents under your web server document root.
* **Installation via _Composer_**
  * _Silla.IO_ utilizes [Composer](https://getcomposer.org) for managed installation and dependency management. If you haven't already installed _Composer_, start by [installing Composer](https://getcomposer.org/doc/00-intro.md). Having _Composer_ installed you can install `Silla.IO` by running the following command from your terminal:
```Shell
$ composer create-project WeAreAthlon/silla.io your-project-name --no-dev --prefer-dist
```
* **Advanced installation via _Composer_**
  * Export latest stable code from the `master` branch from GitHub [here] (https://github.com/WeAreAthlon/silla.io/archive/master.zip).
  * Extract and place files on your web server document root.
  * Run `composer install --no-dev` command.
  * Run `bower install` command in `/app` and `/cms` directories.

### Configuration
***
Edit the configuration files:
* Amend `configurations/<environment>/configuration.php` file and configure your app settings.
* Amend `configurations/<environment>/environment.php` file and configure your environment settings.

### Database setup
***
Import the database schema and user credentials - _use the databased dump for your database engine_:
* _MySQL_
  * [vendor/athlon/db/mysql/dump.mysql.sql](https://github.com/WeAreAthlon/silla.io/blob/master/vendor/athlon/db/mysql/dump.mysql.sql)
* _SQLite3_
  * [vendor/athlon/db/sqlite3/dump.sqlite3.sql](https://github.com/WeAreAthlon/silla.io/blob/master/vendor/athlon/db/sqlite3/dump.sqlite3.sql)
    * You can use directly the `SQLite3` database file located under [vendor/athlon/db/sqlite3/silla.db3](https://github.com/WeAreAthlon/silla.io/blob/master/vendor/athlon/db/sqlite3/silla.db3)

### Running
***
To run the _Silla.IO_ application on your web server:  
#### _Apache_
  * Choose `Silla.IO` run environment by amending the `.htaccess` file.
  * Navigate to your server - e.g `localhost/your-project-name/`
  * To start the `CMS Application`
    * Navigate to `localhost/your-project-name/cms` - in case you have configured `$ROUTER['rewrite'] = true` and you have `RewriteEngine On`(_requires `mod_rewrite` apache module enabled_)
    * Navigate to `localhost/your-project-name/?_path=cms` - in other cases.

#### _PHP built-in web server_
  * Start your development server by executing in your terminal
```Shell
$ cd ~/your-project-name
$ php -S localhost:8000
```
  * Navigate your browser to `localhost:8000`
  * To start the `CMS Application`
    * Navigate to `localhost:8000/?_path=cms