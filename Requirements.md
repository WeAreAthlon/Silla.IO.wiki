### Server Software Requirements
***
* **Operating system**
  * *Type*: `*nix`, `Windows`
* **Web server**
  * *Type:* `Apache`, `nginx` or compatible
  * *Modules:* (*below are `Apache` module names. Each of them has equivalent for `nginx`*)
    * `mod_rewrite` - *in order to have custom(pretty) URLs*
    * `mod_env` - *in order to easily switch configuration environments*
* **PHP**
  * *Type:* Standard (*SAPI - Apache Handler or FCGI*)
  * *Version:* `5.3.7` (*or newer*)
  * *Configuration:*
    * Runtime change enabeled via `ini_set()`
    * *Extensions*
      * `PDO`, `PDO_mysql`, `mysql`, `SQLite` (*depends on on the configured database driver*)
      * `GD` - *in order to work with media*
* **Database**
  * *Type:* `MySQL` (*depends on on the configured database driver*)
  * *Version:* `5` (*or newer, recommended `5.5+`*)
* **File system**
  * *Type:* Standard file system(*all `PHP` file functions should work as expected*)
  * *Permissions:* `Writable` directories:
    * *`/temp`*
    * *`/public`*
* **Package managers**
  * *`Composer`* - PHP package manager
  * *`Bower`* - Front-end Assets package manager