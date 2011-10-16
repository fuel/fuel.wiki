These proposed coding standards would take effect in version 2.0.

File Format
===========

### File Extension

You should always use the '.php' file extension for all PHP files.  The only
exception is view files when using the Parser package.  In that case, you use
the designated extension for your selected parser driver.

### Encoding

All files should be UTF-8 encoded, *without* the BOM.

### Line Endings

Always use the LF character to end lines.  Do not use CRLF.

### Closing PHP Tag (?>)

When a file contains nothing but PHP code, the closing tag should be left off.
This reduces the chances of stray white-space causing output issues.

In lue of a closing tag, make sure that the file ends with a line break.  There
should be nothing contained on the last line of the file.

Whitespace
==========

### Trailing White Space

You should never have any trailing whitespace at the end of a line...ever.

### Indentation

Use 1 tab character per indentation level.

Alignment should be done using spaces.  So you would tab in to the current
indentation level, then use spaces to align everything.

Continuation lines should be aligned vertically with the parenthesis, braces or
brackets on the continued line, or using a hanging indent.  When using a
hanging indent there should be no parameters on the continued line, and you
should use more indentation to clearly define that the code belongs to the
previous line.

**Examples**

    // Correct
    function super_long_function_name($var_one, $var_two, $var_three
                                      $var_four, $var_five)
    {
        echo $var1;
    }

    // Correct
    function super_long_function_name(
        $var_one, $var_two, $var_three
        $var_four, $var_five)
    {
        echo $var1;
    }

    // Incorrect
    function super_long_function_name($var_one, $var_two, $var_three
        $var_four, $var_five)
    {
        echo $var1;
    }

    // Incorrect
    function super_long_function_name(
    $var_one, $var_two, $var_three
    $var_four, $var_five)
    {
        echo $var1;
    }

### Tabs or Spaces?

You should never mix tabs and spaces.  If you are modifing code that uses spaces,
then use spaces.  However, for new PHP documents, use tabs.

Basically, be consistent.  Consistency is more important than sticking to the
standards when modifying an existing project, file, class, or function.

### Maximum Line Length

Limit all lines to a maximum of 100 characters.

This helps with readability...no one likes scrolling left or right.  Sometimes
it is hard to avoid long lines.  However, you can often keep lines short by
simply wrapping expressions contained in parenthesis.  This includes (but not
limited to): control structures (for, while, etc), function/method calls,
ternary operators, etc.

When splitting any expression that has binary operators (==, !=, <, >, and, or, etc),
the line break should come *after* the operator.  Same is held true for the
ternary operators.

**Examples**

    // Correct
    if ($width == 0 and $height == 0 and
        $color_depth == 256 and $debug == false)
    {
        echo "Sure...";
    }
    
    // Incorrect
    if ($width == 0 and $height == 0
        and $color_depth == 256 and $debug == false)
    {
        echo "Sure...";
    }

### Blank Lines

A single blank line should be used to used to seperate functions, methods, and
classes.  There should also be a blank line before and after a namespace
declaration, and before and after a set of `use` calls.

You should always add a blank line before return statements, unless the return
statement is the only line in the code block.

### Spacing

The following rules apply when using spaces in control structures,
function calls and prototypes:

* Add a single space after each comma delimiter.
* Do not put spaces after an opening parenthesis or before a closing one.
* Add one space on both sides of all operators (and, or, &&, ||, =, ==, !=, !, etc.).
* Add one space before the opening parenthesis of a keyword or function prototype (if,
while, switch, etc.).

Braces
======

### Classes and Interfaces

Braces should always be on their own line.

**Examples**

    // Correct
    class Foo
    {
    
    }
    
    // Correct
    interface FooBar
    {
    
    }
    
    // Incorrect
    class Baz {
    
    }

### Namespaces

You should never use braces for namespaces.  There should never be more than one namespace
per file.

### Control Structures

You should *always* use braces for all control structures...even when they are optional.
This allows you to add lines to any control structure without worrying about the braces.  It
also helps you clearly see where they begin and end.

Braces should always be on their own line.

**Examples**

    // Correct
    if ($foo == $bar)
    {
        return $foo;
    }
    
    // Incorrect
    if ($foo == $bar) {
        return $foo;
    }
    
    // Incorrect
    if ($foo == $bar)
        return $foo;

Names
=====

### Files

* Class File: Should be the same case as the class name (e.g. class FooBar should be
FooBar.php)
* View File: Should be all lower case (e.g. list.php).
* Config File: Should be all lower case (e.g. config.php).

### Namespaces

Use PascalCase for namespace names.  Underscores are acceptable as well, but should be used
sparingly.

**Examples**

    // Correct
    namespace MongoDb;
    
    // Correct
    namespace FooBar\Baz;
    
    // Incorrect
    namespace foo\bar;

### Classes

Class names should use a combination of PascalCase and underscore separated words.
Underscores are turned into directory separators in the autoloader.

**Examples**

    // Correct
    class Database_Connection
    {
    }
    
    // Correct
    class ViewModel
    {
    }
    
    // Incorrect
    class foo
    {
    }

### Functions and Methods

Names should be as short as possible, while still being descriptive.  Be concise.

Use underscore separated method and function names.  camelCase is not allowed, unless it is
required by PHP (e.g. implementing the ArrayAccess interface).

You should rarely use a underscore at the beginning of a function or method name, unless
required by PHP or the framework.

**Examples**

    // Correct
    function foo_bar()
    {
    }
    
    // Incorrect
    function fooBar()
    {
    }

### Parameters and Variables

Parameters and variable names should be as concise as possible.  They should clearly state
what values they hold, without being overly descriptive.

They should follow the same naming convetions as Functions and methods.  No camelCase
allowed.

## Doc Blocks

All classes, methods and functions should have Doc Blocks, no exceptions.  If you are editing
a file and there is no Doc Block, add it.

The Doc Block should be descriptive and (if necessary) should include a code example.

All Doc Block Tags (@param, @return, etc) lines should have at least 2 spaces separating
columns when necessary.

All parameters should be listed, but only need to list the type and description of the parameter.


### File Doc Block

All files contained in Fuel should have a file level Doc Block as the top, before any
namespace or class declarations.  It should contain: the package (normally Fuel), the version
the file was created, the license, copyright, author, and the link to the documentation for
that file (if available).

**Example**

    /**
     * Part of the Fuel framework.
     *
     * @package    Fuel
     * @version    1.0
     * @author     Fuel Development Team
     * @license    MIT License
     * @copyright  2010 - 2011 Fuel Development Team
     * @link       http://fuelphp.com/docs/classes/arr.html
     */

### Class Doc Block

Class Doc Blocks should contain a description of the class, optionally, an example of usage, 
the Package (usually Fuel) and the Subpackage (Core, or similar).

**Example**

    /**
     * The Arr class provides a few nice functions for making
     * dealing with arrays easier
     *
     * @package     Fuel
     * @subpackage  Core
     */


**Full File Example**

    <?php
    /**
     * Part of the Fuel framework.
     *
     * @package    Fuel
     * @version    1.0
     * @author     Fuel Development Team
     * @license    MIT License
     * @copyright  2010 - 2011 Fuel Development Team
     * @link       http://fuelphp.com/docs/classes/arr.html
     */

    namespace Fuel\Core;

    /**
     * The Arr class provides a few nice functions for making
     * dealing with arrays easier
     *
     * @package     Fuel
     * @subpackage  Core
     */
    class Arr
    {

        /**
         * Gets a dot-notated key from an array, with a default value if it does
         * not exist.
         *
         * <code>
         * Arr::get('foo.bar', $data);
         * </code>
         *
         * @param   array   The search array
         * @param   mixed   The dot-notated key or array of keys
         * @param   string  The default value
         * @return  mixed
         */
        public static function get($array, $key, $default = null)
        {
            if ( ! is_array($array) or $array instanceof \ArrayAccess)
            {
                throw new \InvalidArgumentException('First parameter must be an array or ArrayAccess object.');
            }

            if (is_null($key))
            {
                return $array;
            }

            if (is_array($key))
            {
                $return = array();
                foreach ($key as $k)
                {
                    $return[$k] = static::get($array, $k, $default);
                }
                return $return;
            }

            foreach (explode('.', $key) as $key_part)
            {
                if ( ! is_array($array) or ! array_key_exists($key_part, $array))
                {
                    return \Fuel::value($default);
                }

                $array = $array[$key_part];
            }

            return $array;
        }
    }
