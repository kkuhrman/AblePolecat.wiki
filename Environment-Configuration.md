## Web Server Configuration

It is believed that the most efficient web server configuration can be made in the _httpd.conf_ file. Some service providers restrict access to this file but allow users direct or indirect access to _httpd.include_. Otherwise, it may be possible to make configuration changes in .htaccess.

### Options

The following option settings should be made in the `<directory>` section for your virtual host in httpd.conf or httpd.include or in an .htaccess file added to the root directory of your web site.
- Options -Indexes
- Options +FollowSymLinks
- Options +MultiViews