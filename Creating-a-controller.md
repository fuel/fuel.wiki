# Controllers

## What is a controller?
Controllers are classes that can be reached through the URL and take care of handling the request. A controller calls models and other classes to fetch the information and finally will pass everything to a view for output. If a URL like `www.yoursite.com/example/index` is requested, the first segment will be which controller is called ("example") and the second which method of that controller is called ("index").

## Creating a controller
In Fuel Controllers are put in the `fuel/classes/controller` directory. They should (but don't have to) extend the Controller\Base class and are prefixed by default by "Controller_". Below is an example of the controller "example":
```php
class Controller_Example extends Controller\Base {

	public function action_index()
	{
		$data['css'] = Asset::css(array('reset.css','960.css','main.css'));
		$this->output = View::factory('test/index', $data);
	}
}
```

Methods that can be requested through the URL are prefixed with "action_", this means that you're not limited by PHP's constructs on which name you might use (example: method "list" isn't allowed, "action_list" is no problem). But this also means you can give your controller public methods that can be used from other classes but are not routable.

## Special controller methods

### index()
This method will be callend if the controller is called without a second parameter. In the above example `www.yoursite.com/example/index` will be the same as  `www.yoursite.com/example`.

### before()
This method will be executed **before** the method from the URL is called on your controller, even if that method turns out not to exist.

### after()
This method will be executed **after** the method from the URL was called succesfully, this will not be called if the method turns out not to exist.

### router($method, $params)
This method will take over the internal routing of the controller. Once the controller is loaded the router() method will be called and given the `$method` that would have been called without the router() method and the `$params` in an array that would have been given to that method.
before() and after() will work as expected.

## Special controller properties

### $request
This property holds the Request object and may not be overwritten, it can be used though to get information about the current request.

### $output
This property holds the output that will be given to the browser, if you want to output anything don't `echo` it just add it to the $this->output property.