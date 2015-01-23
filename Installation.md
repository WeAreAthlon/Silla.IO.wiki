### Bundle Install
***
* Download *Silla.IO* release from the [Official Releases] (https://github.com/WeAreAthlon/silla.io/releases) page.
* Extract and place the contents on the virtual host document root directory.
* Amend `configurations/<environment>/configuration.php` file and configure your app settings. 
* Amend `configurations/<environment>/environment.php` file and configure your environment settings.
* Choose `Silla.IO` run environment by amending the `.htaccess` file.
* To run the `CMS Application`:
    * Import the database schema and user credentials from *`vendor/athlon/db/schema.sql`*
    * Navigate to *`/cms`*

### Via Composer
***
**Silla.IO** utilizes [Composer](https://getcomposer.org) for managed installation and dependency management. If you haven't already installed _Composer_, start by [installing Composer](https://getcomposer.org/doc/00-intro.md).

Having _Composer_ installed you can install `Silla.IO` by running the following command from your terminal:

```Shell
composer create-project WeAreAthlon/silla.io your-project-name --no-dev --prefer-dist
```

#### Installing the CMS Application

**Silla.IO** utilizes [Bower](http://bower.io) for front-end code dependency management. If you haven't already installed _Bower_, start by [installing Bower](http://bower.io/#install-bower).

Having `Bower` installed you can install the `CMS Application` by navigating to `/cms` directory and running the following command from your terminal: 

```Shell
bower install
```

In case you prefer using only PHP tools, there is pure `PHP` implementation of `Bower`, you can examine it here http://bowerphp.org. Using it the terminal command would be:

```Shell
bowerphp install
```