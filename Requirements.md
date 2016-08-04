### Server Software Requirements
* **Operating System**
  * *Type*: `*nix`, `Windows`
* **Web Server**
  * *Type:* `Apache`, `nginx` or compatible(`PHP built-in web server`)
  * *Modules:* (*below are `Apache` module names. Each of them has equivalent for `nginx`*)
    * `mod_rewrite` - *in order to have custom(pretty) URLs*
    * `mod_env` - *in order to easily switch configuration environments*
* **PHP**
  * *Type:* Standard (*SAPI - Apache Handler or CLI/CGI/FCGI*)
  * *Version:* `5.3.7` (*or newer*)
  * *Configuration:*
    * Runtime change enabled via `ini_set()`
    * *Extensions*
      * `mbstring` - *Provides multibyte specific string functions that help dealing with multibyte encodings.*
      * `PDO`, `PDO_mysql`, `mysqli`, `SQLite3` (*depends on on the configured database adapter*)
      * `GD` - *in order to work with media*
* **Database**
  * *Type:* `MySQL` (*depends on on the configured database adapter*)
  * *Version:* `5` (*or newer, recommended `5.5+`*)
* **File System**
  * *Type:* Standard file system(*all `PHP` file functions should work as expected*)
  * *Permissions:* `Writable` directories:
    * *`/temp`*
    * *`/public`*
* **Package Managers**
  * *`Composer`* - PHP package manager
  * *`Bower`* - Front-end Assets package manager
    * *`BowerPHP` - can be also used