# **Silla.IO by Athlon**
***

## General information
MVC-L lightweight PHP framework for managing bespoke projects. The framework incorporates CMS application to enable building user defined content management systems. 

* Used to run projects for global brands
* 3 years in active development by a professional team
* Penetration tested
  * The framework has been penetration tested by industry leading experts.
  * Tested against: DoS, CSRF, Persistent and reflected XSS, Exposed download links, ClickJacking, Text injection, Order injection, Insecure HTTP methods as well as issues with password management, authentication and e-mail harvesting
  * To live up to standards of multinational blue chip clients and their data security needs 
* Responsive Design
* Uses best practices and system architecture similar to Ruby on Rails
* Complete development history available
* Complete code Documentation and available examples of CMS user documentation

## Architecture
Our technical approach is based on a few key concepts and best practices:
* Code architecture based on the MVC-L pattern
> Based on MVC extending multi-lingual support with a better more organised way to manage localised content
> http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller & http://docs.opencart.com/display/opencart/Introduction+to+MVC-L

* Following the Code reuse/DRY (don't repeat yourself) principle
> http://en.wikipedia.org/wiki/Don%27t_repeat_yourself

* Convention Over Configuration design
> http://en.wikipedia.org/wiki/Convention_over_configuration

* Internationalization and localisation support out of the box using 
i18n and IANA concepts
> http://en.wikipedia.org/wiki/Internationalization_and_localization

## Code patterns
* **Singleton**: `Core\Configuration, Core\Registry, Core\Router, Core\Session`
* **Bridge**: `Core\Modules\DB`
* **Facade**: `Core\Cache`
* **Adapter**: `Core\Modules\DB\Adapters, Core\Modules\Session\Adapters, Core\Modules\Cache\Adapters`
* **Decorator**: `Core\Modules\DB\Decorators`

## Core features
* **Configuration per environment**:
Support for unlimited number of setups (e.g. dev, staging, acceptance, production etc.)

* **Build-in responsive CMS based on Bootstrap 3**: Support for mobiles, tablets and desktops

* **ORM interface for persistent data**: Support for MySQL, MongoDB, Postgre SQL and potentially any other DB

* **ACL (Access Control List)**: Flexible user, roles and permissions management with custom defined publishing workflows

* **CRUD (Create / Read / Update / Delete)**: Create any kind of content and content hierarchy not limited by predefined content structure

* **Template engine for views using Smarty 3.1**: Decoupled application logic and visual presentation given complete freedom and flexibility in terms of UI design and layout, site map and structure

* **URL Routing**: Out of the box support for SEO friendly and custom Pretty/Clean URL’s

* **Base Resource inheritance for consolidation of CRUD operations**: e.g. Any created asset within a defined resource like an Article for example is inheriting the CRUD capabilities of the parent

* **Mailer API**: Multiple adapters supporting different email sending methods (e.g. Mailer, SMTP, Mandrill etc.).

> Tested sending batches to several hundred thousand emails at a time using Mandrill.

* **Cache API**: Simplified interface for key:value caching of data. Using cache adapters the API can persists the cache on the filesystem, memchache, redis and other options.

* **Session API**: Adapters for storing session data in Database, Server default or external e.g Memcache

* **Crypt API**: Interface for hashing/encryption/decryption of data using system or custom implementations

* **Handy back-office features**: Browse, Filter, Live Search and CVS/PDF Export for any back-office data.

## Application modes
* **APP**: Used for website and mobile browser applications
* **API**: Used to expose data to mobile applications or any kind of user client (e.g. desktop apps etc.)
* **CMS**: Used for Back-office systems and content management