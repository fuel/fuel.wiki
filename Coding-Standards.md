These standards for code formatting and documentation must be followed by anyone contributing to Fuel.  Any contributions that do not meet these guidelines will not be accepted.

##File Formatting

**Closing PHP Tag**

Files containing only PHP code should always omit the closing PHP tag (?>).  This prevents many of the elusive white screens of death.

**Indentation**

All indentation should be done using real tabs, NOT soft tabs.

**Line Endings**

Line endings should be Unix-style LF.

**File Naming**

All file names must be all lower case. No exceptions.

##Naming Conventions

**Classes**

Class names must start with "Fuel_" and use underscores to separate words.  You should never use CamelCase (except in very rare cases).  Each word in the class name should begin with a capital letter.

The underscores in the class names will be replaced by a directory separator during autoloading and that used as the file path.  Here is an example:

```php
class Fuel_Session {

}
```

This would result in the following file path:

```text
core/classes/fuel/session.php
```

**Methods**

Like class names, method names should use underscores to separate words, not CamelCase.  Method names should also be all lower case.

```php
class Fuel_Session {

    public static function get_flash($name, $data)
    {
        // Some code here
    }

}
```

