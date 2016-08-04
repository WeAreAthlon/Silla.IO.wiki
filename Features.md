### Configuration per Environment
> Support for unlimited number of configuration environment setups
* `development`
* `staging`
* `acceptance`
* `production` 
* `...`

### Template Rendering Engines
>  Decoupled application logic and visual presentation given complete freedom and flexibility in terms of UI design and layout, site map and structure
Template engine rendering adapters support for:
* `Smarty 3` - used by the CMS application (`default`)
* `...` - expandable to support other engines like `Mustache`, `Twig`, `Blade`.

### Assets Pipeline
> Asset manager is provided for organizing assets. The tool is based on [Assetic](https://github.com/kriswallsmith/assetic). There is support for:
* `CSS`, `SASS`, `LESS`
* `JavaScript`, `CoffeeScript`

The assets can be `optimised`(_minified_) and `combined`(_all assets in a single file_) by a single configuration setting.

### Custom URL Routing
> Out of the box support for SEO friendly and custom Pretty/Clean URL patterns
> Configurable URL separator and URL patterns:
* `controller`/`action`/`id`
* `controller`:`action`:`id`
* `action`-`controller`-`id`
* `...` - any valid URL character

### ORM interface for Data Persistence
> Database engines adapter support for:
* `MySQL` via `mysql` native php extension for back compatibility
* `MySQL` via `mysql_pdo` native php extension (`default`)
* `SQLite` via `SQLite3` native php extension
* `...` expandable to cover other database engines.

### Base Resource for consolidation of CRUD operations
> Any created asset within a defined resource like an `Article` for example is inheriting the `CRUD` capabilities of the parent.
> CMS Support for Resource Ownership - restriction for a user to manage only self-created resources. 

### Mailer API
> Multiple adapters supporting different email sending methods (e.g. `Mailer`, `SMTP`, `Mandrill` etc.).
* Tested sending batches to several hundred thousand emails at a time using Mandrill.

### Cache API
> Simplified interface for `key`:`value` caching of data.
Using cache adapters the API can persists the cache on the:
* `filesystem`
* `Memcache`
* `redis`
* `...` expandable to cover other storage engines.

### Session API
> Adapters for storing session data in:
* `Server default`
* `Database`
* `Memcache`

### Crypt API 
> Interface for strong `hashing`/`encryption`/`decryption` of data using system or custom implementations.

### Build-in dynamic CMS application
> * Based on `Bootstrap 3` 
* `ACL` (_Access Control List_) - Flexible user, roles and permissions management with custom defined publishing workflows 
* `CRUD` (_Create / Read / Update / Delete_) - Create any kind of content and content hierarchy not limited by predefined content structure
* Handy back-office features for managing user defined resources:
  * `Browse`
  * `Filter`
  * `Live Search`
  * `CVS/PDF Export`