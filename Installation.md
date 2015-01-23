#### Bundle Install
***
* Download *Silla.IO* release from the [Official Releases] (https://github.com/WeAreAthlon/silla.io/releases) page.
* Extract and place the contents on the virtual host document root directory.
* Amend `configurations/<environment>/configuration.php` file and configure your app settings. 
* Amend `configurations/<environment>/environment.php` file and configure your environment settings.
* Choose `Silla.IO` run environment by amending the `.htaccess` file.
* To run the `CMS Application`:
    * Import the database schema and user credentials from *`vendor/athlon/db/schema.sql`*
    * Navigate to *`/cms`*

#### Installation via Composer
***
**Silla.IO** utilizes [Composer](https://getcomposer.org) for managed installation and dependency management. If you haven't already installed _Composer_, start by [installing Composer](https://getcomposer.org/doc/00-intro.md).

Having _Composer_ installed you can install `Silla.IO` by running the following command from your terminal:
```Shell
composer create-project WeAreAthlon/silla.io your-project-name --no-dev --prefer-dist
```

#### Advanced installation via Composer
***
* Export latest stable code from the `master` branch from GitHub here https://github.com/WeAreAthlon/silla.io/archive/master.zip
* Extract and place files on the virtual host document root.
* Run `composer install --no-dev` command.
* Run `bower install` command in `/app` and `/cms` directories.
* Amend `configurations/<environment>/configuration.php` file.
* Amend `configurations/<environment>/environment.php` file.
* Choose `Silla.IO` run environment by amending the `.htaccess` file.