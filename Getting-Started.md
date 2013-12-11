## Installing the Able Polecat Core

The Able Polecat Core comprises everything necessary to deploy the following on a web server:
* The core class library - provides interface and some abstract base class definitions for developing EAI solutions
* The Able Polecat Server - manages error/exception handling, class registration and auto loading, logging, message and transaction management
* The Able Polecat Application Mode - manages registration and loading of third-party web services or pages, which implement one or more of the core class library interfaces
* The Able Polecat User Mode - manages the user session and concurrent access control to web services hosted by multiple providers using a variety of authentication methods and credentials

See [The Able Polecat Core](https://github.com/kkuhrman/AblePolecat/wiki/The-Able-Polecat-Core) for more information.

## Create the end point on your web server

Setup a virtual host or use a canonical URL to direct users to the Able Polecat point of entry, which is the index.php file in the top-level directory of the core project (hence ABLE_POLECAT_ROOT).

If the URL for your end point is http://www.example.com and you define a virtual host for this URL on your web server to set the document root at /var/www/html, this becomes the top-level folder for your instance of Able Polecat installation as well.

It is possible to override the default project directory structure and instructions on how to go about this are provided later.

## Get the Project

The Able Polecat Project is available on GitHub: [Able Polecat](https://github.com/kkuhrman/AblePolecat)

If, you plan to maintain the default directory structure, either clone the project using Git or unzip the downloaded archive archive in your document root. Otherwise, clone the project extract the archive in whatever directory suits you.

## Setup your project directory structure

The default Able Polecat core project directory structure comprises several sub-directories and files. The 'core' sub-directory contains the core class library and should not be modified in any way as this could adversely effect proper functioning of the framework. The rest serve as a template for how to configure your own project directory structure.

### Document Root and Able Polecat Root

Your project's document root (e.g. the top-level directory in a virtual host) may be the same as the top-level directory of the Able Polecat core project. But chances are this is not the case.

As mentioned above, the main point of entry for your Able Polecat project is considered the "Able Polecat Root" and is defined by the constant **ABLE_POLECAT_ROOT** in the project. By default, this constant is defined at the beginning of index.php in the top-level directory of the core project, but the only hard and fast rule is that it be defined as the full path to the parent directory of the script which defines the main point of entry to your Able Polecat project, be that a web service, a web page or a script which handles URL rewrites based on request parameters.

Overriding the default constant values can be as simple as including this line of code in your script prior to calling the main bootstrap routine:
`define('ABLE_POLECAT_ROOT', __DIR__);`

If you expect any of your scripts to be included in others, which may also serve as point of entry for an Able Polecat service, page, etc, this code is a better practice so as to avoid errors triggered by attempting to redefine a constant:

`if (!defined('ABLE_POLECAT_ROOT')) {
  define('ABLE_POLECAT_ROOT', dirname(__DIR__));
}`

This pattern should be repeated for any of the path constants which follow.

### core

The constant **ABLE_POLECAT_CORE** defines the full path to the top-level directory of the Able Polecat core class library. If you plan to locate the core class library anywhere other than the default project 
directory - for example, you wish to share the class library across more than one project - you should override this definition in the same manner as described above.

### etc

The constant **ABLE_POLECAT_ETC** defines the full path to the directory containing host-specific system-wide configuration files directory. This constant is used to locate the server configuration file and must define the full path of the parent of the conf directory if other than ABLE_POLECAT_ROOT/etc/conf.

### files

The constant **ABLE_POLECAT_FILES** defines the full path to the directory Variable files directory. This constant is used to locate files with content expected to continually change during normal operation of the system, such as logs. It must define the full path to a directory, for which the web agent has read and write privileges if other than ABLE_POLECAT_ROOT/files.

In any event, whether you use the default directory structure or not, you should change ownership and access rights to this directory to allow read/write by the web server and anonymous users. For example:

`chown -R apache:apache /var/www/html/polecat/files`

`chmod -R a+w /var/www/html/polecat/files`

### usr

The constant **ABLE_POLECAT_USR** defines the full path to the top-level directory of the secondary project directory hierarchy; the one, which contains third-party class libraries and modules, and other code. As with the other essential directories above, this one can be defined at the beginning of your script.

## Create and configure the application database

@todo

