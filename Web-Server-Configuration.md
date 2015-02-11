## General

It is believed that the most efficient web server configuration can be made in the _httpd.conf_ file. Some service providers restrict access to this file but allow users direct or indirect access to _httpd.include_. Otherwise, it may be possible to make configuration changes in .htaccess.

### Index file

Make sure that your website is configured to look for index.php in the root directory. For example:

`DirectoryIndex index.php`

### Options

The following option settings should be made in the `<directory>` section for your virtual host in httpd.conf or httpd.include or in an .htaccess file added to the root directory of your web site.
- Options -Indexes
- Options +FollowSymLinks
- Options +MultiViews

### Rewrite Rule

The following directives should provide for clean urls and ensure that all web requests are processed through the index file:

     <IfModule mod_rewrite.c>
         RewriteEngine On
         RewriteRule "(^|/)\." - [F]
         RewriteCond %{REQUEST_FILENAME} !-f
         RewriteCond %{REQUEST_FILENAME} !-d
         RewriteCond %{REQUEST_URI} !=/.(js|ico|gif|jpg|png|css|html)$
         RewriteRule ^ /index.php [L]
     </IfModule>

If your project will be in your web servers web root (e.g. _/var/www/htdocs_)or  a directory associated with a virtual host, no additional rules should be needed. If you intend to use an alias, as is common with many local development environments, the following directive will likely also be needed:

     <IfModule mod_rewrite.c>
         RewriteBase /polecat
     </IfModule>

In the example above, polecat will be the name of your alias (e.g. http://localhost/polecat).

### Index File

@todo: project/index.php

### Overriding Web Server Configuration for a Project

@todo: project/.htaccess

### Overriding PHP Configuration for a Project

@todo: ./project/etc/polecat/conf/php.config


***
[Project Directory Structure](https://github.com/kkuhrman/AblePolecat/wiki/Able-Polecat-Project-Directory-Structure)