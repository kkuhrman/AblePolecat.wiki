Although it is possible to manually configure your Able Polecat project to use any directory structure you wish, it is simplest to follow the conventional practice, which is based on the UNIX file system.

The top level directory of your project, also called the project root directory, should contain index.php and the following sub-directories:
* etc - project configuration settings
* usr - project source code, class libraries, Able Polecat modules and user configuration settings
* var - log files and other files that can be written to by the web user group

### etc Directory

@todo: project/etc/polecat/conf/host.xml

### usr Directory

@todo: lib, mod, share

### var Directory

@todo: log

### Core Class Library

The Able Polecat core class library should be copied intact or cloned directly under your project's _usr/lib_ directory (e.g. if _./project_ is your project's root directory the core class library should reside in _./projects/usr/lib/AblePolecat/core_). For most projects, it is best practice to follow this convention.

There are cases where it is desirable to maintain one copy of the core library and share it across multiple projects. In these cases one need only define the core class library full path for the project in PHP in _./project/etc/polecat/conf/path.config_.

For example, put the following code in a file saved at _./project/etc/polecat/conf/path.config_, where ./project is the root directory of your Able Polecat project:

    /**
     * Location of Able Polecat core class library.
     */
    if (!defined('ABLE_POLECAT_CORE')) {
      $ABLE_POLECAT_CORE = '/full/path/to/AblePolecat/core';
      define('ABLE_POLECAT_CORE', $ABLE_POLECAT_CORE);
    }


***
Back: [System Requirements](https://github.com/kkuhrman/AblePolecat/wiki/System-Requirements)
Next: [Configuring the Environment](https://github.com/kkuhrman/AblePolecat/wiki/Environment-Configuration)