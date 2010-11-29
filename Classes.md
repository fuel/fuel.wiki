# Classes

## What is a class?
A class is just a normal PHP class. It doesn't need to extend anything or follow any conventions other than the naming convention which is the same as all other classes in Fuel.

    class Session

That will be loaded from app/classes/session.php.

### Loading Classes

Unlike some other frameworks classes do not need to be loaded manually. They will be auto-loaded when you refer to them in your code (Controllers, Models, etc).

### Classes in a sub-directory

Just like  [[Controllers]], classes mush be lower-case with first-letter upper case, while underscores will put the class into a sub-directory.

    Class Session_Driver

That will be loaded from app/classes/session/driver.php

## Related
* [[Controllers]]
* [[Application Modules]]
* [[Extending and Replacing Core Classes]]