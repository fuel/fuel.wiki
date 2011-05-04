All specific terminology used by Fuel should be explained in short here.

### Always load
Used to be called "autoload" in other frameworks, changed the name to differentiate from class autoloading. Is meant to load classes, config and language files without them needing to be called specifically.

### Application modules
A way of separating application code into modules. While they can be portable between applications they can also be tied to a specific application. Read more at [[Application modules]].

### Cascading Filesystem (CFS)
An approach to directory structure from the view that you should be able to copy-paste all system, packages and application classes into the same directory without overwriting any class that should be usable (thus any class overwriting something in the core will also disable the core class, which is why all core libs were namespaced and put in a subdirectory). Read more at [[Cascading Filesystem]]

### Packages
Extending the package of Core classes. These consist mostly of a "package" of classes for specific functionality (for example: Active Record). Read more at [[Packages]].