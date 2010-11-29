These standards for code formatting and documentation must be followed by anyone contributing to Fuel.  Any contributions that do not meet these guidelines will not be accepted.

##File Formatting

###Closing PHP Tag

Files containing only PHP code should always omit the closing PHP tag (?>).  This prevents many of the elusive white screens of death.

###Indentation

All indentation should be done using real tabs, NOT soft tabs.

###Line Endings

Line endings should be Unix-style LF.

###File Naming

All file names must be all lower case. No exceptions.

###Encoding

Files should be saved with UTF-8 encoding and the BOM should not be used.

##Naming Conventions

###Namespaces

All core classes must be under the Fuel namespace.  You can use sub-namespaces, but they must fall under the Fuel namespace:

These standards for code formatting and documentation must be followed by anyone contributing to Fuel.  Any contributions that do not meet these guidelines will not be accepted.

##File Formatting

###Closing PHP Tag

Files containing only PHP code should always omit the closing PHP tag (?>).  This prevents many of the elusive white screens of death.

###Indentation

All indentation should be done using real tabs, NOT soft tabs.

###Line Endings

Line endings should be Unix-style LF.

###File Naming

All file names must be all lower case. No exceptions.

###Encoding

Files should be saved with UTF-8 encoding and the BOM should not be used.

##Naming Conventions

###Namespaces

All core classes must be under the Fuel namespace.  You can use sub-namespaces, but they must fall under the Fuel namespace:

These standards for code formatting and documentation must be followed by anyone contributing to Fuel.  Any contributions that do not meet these guidelines will not be accepted.

##File Formatting

###Closing PHP Tag

Files containing only PHP code should always omit the closing PHP tag (?>).  This prevents many of the elusive white screens of death.

###Indentation

All indentation should be done using real tabs, NOT soft tabs.

###Line Endings

Line endings should be Unix-style LF.

###File Naming

All file names must be all lower case. No exceptions.

###Encoding

Files should be saved with UTF-8 encoding and the BOM should not be used.

##Naming Conventions

###Namespaces

All core classes must be under the Fuel namespace.  You can use sub-namespaces, but they must fall under the Fuel namespace:

```php
namespace Fuel;
namespace Fuel\Controller;
namespace Fuel\Session;

```

If for some reason you need to include multiple namespaces in the same file, you must use curly braces around the entire namespace:

```php
namespace Fuel;
{
    class Foo {
        // Code here
    }
}

namespace Fuel\Bar
{
    class Hello {
        // Code here
    }
}

```

###Classes

Class names must underscores to separate words.  You should never use CamelCase (except in very rare cases).  Each word in the class name should begin with a capital letter.

The underscores in the class names will be replaced by a directory separator during autoloading and that used as the file path.  Here is an example:

```php
namespace Fuel;

// ------------------------------------------------------------------------

class Session {

}
```

```php
namespace Fuel;

// --------------------------------------------------------------------

class Session_Cookie extends Session_Driver {

}
```

This would result in the following file path:

```text
core/classes/fuel/session.php
core/classes/fuel/session/cookie.php
```

###Methods

Like class names, method names should use underscores to separate words, not CamelCase.  Method names should also be all lower case.  Protected and private methods should be prefixed with an underscore to enhance code readability.

```php
class Session {

    public static function get_flash($name, $data)
    {
        // Some code here
    }

}
```

```php
class View {

    // Array of global view data
    protected static $_global_data = array();

   protected static function capture($view_filename, array $view_data)
    {
        // Some code here
    }

}
```

###Variables

Variable names should be concise, and contain only lower case letters and underscores.  Loop iterators should be short, preferably a single character.

```php
$first_name
$buffer
for ($i = 0; $i < $max; $i++)
```

###Constants

Constants follow the same guide lines as variables, with the exception that constants should be all upper case.

```php
MY_CONSTANT
TEMPLATE_PATH
TEXT_DEFAULT
```

##Keywords

Keywords such as true, false, null, as, etc should be all lower case, as upper case is reserved for constants.

```php
$var = true;
$var = false;
$var = null;
foreach ($array as $key => $value)
public function my_function(array $array)
function my_function($arg = null)
```
##Control Structures

The structure keywords such as if, for, foreach, while, switch should be followed by a space as should parameter/argument lists and values.  Braces should be placed on a new line, and break should have the same tab as its case.

```php
if ($arg === true )
{
    //do something here
}
elseif ($arg === null)
{
    //do something else here
}
else
{
  //catch all do something here
}
foreach ($array as $key => $value)
{
    //loop here
}
for ($i = 0; $i < $max; $i++)
{
    //loop here
}
while ($i < $max)
{
    //loop here
}
switch ($var) 
{
    case 'value1':
         //do something here
    break;
    default :
         //do something here 
    break;
}
```

##Comparisons, Logical operators

Comparing function/method returns and variables should be type aware, for example some functions may return false, and when comparing this return the type sensitive operators such as === or !==.   Additionally, use of *and* or *or* is preferred over && or || for readability.  In some cases this cannot be avoided and the use of && or || as its required may be used.

```php
if ($var === false and $other_var == 'some_value')
if ($var === false or false === my_function())
```

##White Space

###Indentation

Tab (not soft tabs) indentation is required.  

###Class/Interface Declarations

Class/interface declarations have the opening brace on the same line:

```php
class Session {

}
```

###Function/Method Declarations

The function/method opening brace must always begin on a new line and have the same indentation as its structure.

```php
class Session {

    public static function get_flash($name, $data)
    {
        // Some code here
    }

}
```

###Variables

When initializing variables do not do them on a single line.  To enhance code readability these should each be on a separate line.

```php
$var = ''; //do each on its own line
$other_var = ''; //do each on its own line
```

###Brackets and Parenthesis

No space should come before or after the initial bracket/parenthesis.  There should not be a space before closing bracket/parenthesis.

```php
$array = array(1, 2, 3, 4);
$array['my_index'] = 'something';
for ($i = 0; $i < $max; $i++)
```

###Control Structures

Control structures such as if, for, foreach, and etc must have braces on a new line and have the same indentation as its structure.

```php
if ($arg === true)
{
    //do something here
}
elseif ($arg === null)
{
    //do something else here
}
else
{
  //catch all do something here
}
foreach ($array as $key => $value)
{
    //loop here
}
for ($i = 0; $i < $max; $i++)
{
    //loop here
}
while ($i < $max)
{
    //loop here
}
switch ($var) 
{
    case 'value1':
         //do something here
    break;
    default :
         //do something here 
    break;
}
```

###Concatenation

String concatenation should not contain spaces around the joined parts

```php
//yes
$string = 'my string '.$var.' the rest of my string';

//no
$string = 'my string ' . $var . ' the rest of my string';
```

###Operators

```php
$var = 'something';
if ($var == 'something') //space before and after operator
$var++; // no space before
++$var; //no space after
$var = $some_var + $other_var; //space before and after operator
```




