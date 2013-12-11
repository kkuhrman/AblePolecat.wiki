## Installing the Able Polecat Core

The Able Polecat Core comprises everything necessary to deploy the following on a web server:
* The core class library - provides interface and some abstract base class definitions for developing EAI solutions
* The Able Polecat Server - manages error/exception handling, class registration and auto loading, logging, message and transaction management
* The Able Polecat Application Mode - manages registration and loading of third-party web services or pages, which implement one or more of the core class library interfaces
* The Able Polecat User Mode - manages the user session and concurrent access control to web services hosted by multiple providers using a variety of authentication methods and credentials

See [The Able Polecat Core](https://github.com/kkuhrman/AblePolecat/wiki/The-Able-Polecat-Core) for more information.

## Create the end point on your web server

Setup a virtual host or use a canonical URL to direct users to the Able Polecat point of entry, which is the index.php file in the top-level directory of the core project (hence ABLE_POLECAT_CORE).

If the URL for your end point is http://www.example.com and you define a virtual host for this URL on your web server to set the document root at /var/www/html, this becomes the top-level folder for your instance of Able Polecat installation as well.

It is possible to override the default project directory structure and instructions on how to go about this are provided later.

## Step One - Get the Project

The Able Polecat Project is available on GitHub: [Able Polecat](https://github.com/kkuhrman/AblePolecat)

If, you plan to maintain the default directory structure. either clone the project using Git or unzip the downloaded archive archive in your document root. Otherwise, clone the project extract the archive in whatever directory suits you.

