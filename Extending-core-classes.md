##Extending the Core Classes

Create a file with the same name, and same class name for the core class you wish the extend and place it in the `app/classes` directory.

For example, to extend the View class, create this file: `fuel/app/classes/view.php`:

```php
class View extends \Fuel\View {
{
	//your code here
}
```

Your class will be loaded instead of the core class.  To utilize your new class call it as normal.

```php
	$data['partials']['body'] = View::factory('home/index', $data)->render();
	$this->output = View::factory('layouts/default', $data);
```