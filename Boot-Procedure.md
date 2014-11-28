## Command Targets

Able Polecat implements the [Chain of Responsibility](http://www.oodesign.com/chain-of-responsibility-pattern.html) (CoR) design pattern for processing internal commands. Each delegate in the in CoR is called a _Command Target_.

The `AblePolecat_Mode_Server` class anchors the CoR. Although some classes in the Able Polecat core class library can be instantiated at will (with no requirement including the class definition in the script), most depend on the Able Polecat framework being properly 'booted' in order to function correctly.

A call to the static method `AblePolecat_Mode_Server::wakeup()` initializes the core requirements for any project built on the Able Polecat framework:

1. Default error and exception handling

2. Default event logging

3. Initialization of include path(s)

4. Initialization of class registry

5. Establish connection to core database
