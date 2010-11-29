##Extending Core Classes

Create a file with the same name, and same class name for the core class you wish the extend and place it in the `app/classes` directory.

For example, to extend the View class, create this file: `fuel/app/classes/view.php`:

```php
namespace Fuel\Application;

class View extends Fuel\View {
	//your code here
}
```

Your class will be loaded in addition to & extending the core class.  To utilize your new class, call it as usual.

```php
	$data['partials']['body'] = View::factory('home/index', $data)->render();
	$this->output = View::factory('layouts/default', $data);
```

You can still use the original class using `Fuel\View` after extending or replacing it. Be aware that the classes will not share property values.

##Replacing Core Classes

Follow the same procedure as extending core classes with the exception of using the extends keyword.

```php
namespace Fuel\Application;

class View {
	//your code here
}
```