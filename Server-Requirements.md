# Server Requirements and Apache Modules

## Server Requirements

1. UNIX/Linux host
2. PHP 7.4+
3. Apache - See below for modules used

* No MySQL, No Database needed

## Apache & PHP: Required Modules

### Required Modules

[SimpleXML](https://www.php.net/manual/en/book.simplexml.php) is used by GetSimpleCMS for efficient XML document manipulation.
The extension is enabled by default in most distros. To be sure for local development, open a terminal and list all PHP modules by typing:

`php -m`

For remote servers, upload a file phpinfo.php with the following contents:

`<?php phpinfo(INFO_MODULES); ?>`

..navigate to it in the browser, and search for SimpleXML. If SimpleXML is not in the list, you need to [install it](https://www.php.net/manual/en/simplexml.installation.php).

### Important but not Absolutely Required Modules

* [ZipArchive](https://www.php.net/manual/en/zip.installation.php) - For making zip [backups](https://github.com/GetSimpleCMS-CE/GetSimpleCMS-CE/wiki/Backup) of your website. If you do not have this installed, GS will try to use the [zlib library](https://php.net/manual/en/book.zlib.php) to create .tar.gz files instead of .zip .
* [Apache mod_rewrite](https://httpd.apache.org/docs/current/mod/mod_rewrite.html) - This is only needed if you want to use [FancyURLs](https://github.com/GetSimpleCMS-CE/GetSimpleCMS-CE/wiki/Settings) (set within the control panel's 'settings' page). aka rewrite_module.
* [Curl](https://www.php.net/manual/en/curl.setup.php) - Curl is needed to connect to our API to check for GetSimple updates.
* [GD Library](https://www.php.net/manual/en/image.installation.php) - This module is needed in order to create thumbnails on uploaded images.
* [SQLite3](https://www.php.net/manual/en/book.sqlite3.php) - May be required by some newer or more advanced plugins.
