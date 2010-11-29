##What is a view?

Views are files that present data to the browser.  These files enable the separation of logic and presentation for your application.  Views are typically html, javascript, or css but can contain variables passed into them from the controller.  

##Creating a view

In Fuel, Views are located in the `fuel/app/views` directory.  Views can be located in subdirectories. Views are named by their directory path from the `fuel/app/views` and the file name.  So a view file located `fuel/app/views/user/join.php` would be named `user/join`.  

Example View:

```html+php
<html>
<head>
<?php echo $title; ?>
</head>
<body>
Welome, <?php echo $username; ?>.
</body>
</html>
```

##Using views

Views in the Fuel framework are very flexible.  You can create a single view and nest views within other views. This can be done multiple ways.

###Example View (fuel/app/views/home/index.php):

```html+php
<html>
<head>
<?php echo $title; ?>
</head>
<body>
Welcome, <?php echo $username; ?>.
</body>
</html>
```

###Method 1 (using example view above):

```php
namespace Fuel\Application;

class Controller_Home extends Controller\Base {
	
	$data = array(); //stores variables going to views
	
	$data['username'] = 'Joe14';
	$data['title'] = 'Home';

	//assign the view to browser output
	$this->output = new View('home/index', $data); 
}
```

###Method 2 (using example view above):

```php
namespace Fuel\Application;

class Controller_Home extends Controller\Base {
	//create the view
	$view = new View('home/index');
	
	//assign variables for the view
	$view->username = 'Joe14';
	$view->title = 'Home';
	
	//another way to assign variables for the view
	$view->set('username', 'Joe14');
	$view->set('title', 'Home');

	//assign the view to browser output
	$this->output = $view; 
}
```

###Method 3 (using example view above):
```php
namespace Fuel\Application;

class Controller_Home extends Controller\Base {
	$data = array(); //stores variables going to views
	
	$data['username'] = 'Joe14';
	$data['title'] = 'Home';

	//assign the view to browser output
	$this->output = View::factory('home/index', $data); 
}
```

##Nesting Views

Views can also be nested, meaning views can contain other views.  This can be done multiple ways.

###Example Views

fuel/app/views/layout.php

```html+php
<html>
<head>
<?php echo $head; ?>
</head>
<body>
<?php echo $header; ?>
<?php echo $content; ?>
<?php echo $footer; ?>
</body>
</html>
```

fuel/app/views/head.php

```html+php
<title><?php echo $title; ?></title>
```

fuel/app/views/header.php

```html+php
<div class="logo"></div>
<div class="logo_text"><?php echo $site_title; ?></div>
```

fuel/app/views/content.php

```html+php
<h1><?php echo $title; ?></title>
<div class="welcome_user">Welcome <?php echo $username; ?></div>
```

fuel/app/views/footer.php

```html+php
<div class="footer">
	&copy; Copyright <?php echo date('Y');?> <?php echo $site_title; ?>
</div>
```


###Method 1 (using example views above):

```php
namespace Fuel\Application;

class Controller_Home extends Controller\Base {
	//create the view
	$view = new View('layout');

	//assign variables
	$view->username = 'Joe14';
	$view->set('title', 'Home');
	$view->site_title = 'My Website';

	//assign views as variables
	$view->head = new View('head');
	$view->header = new View('header');
	$view->content = new View('content');
	$view->footer = new View('footer');

	//assign to browser output
	$this->output = $view;
}
```

###Method 2 (using example views above):

```php
namespace Fuel\Application;

class Controller_Home extends Controller\Base {
	//assign variables
	$data = array(); 
	$data['title'] = 'Home';
	$data['site_title'] = 'My Website';
	$data['username'] = 'Joe14';

	//assign views as variables
	$data['head'] = View::factory('head', $data)->render();
	$data['header'] = View::factory('header', $data)->render();
	$data['content'] = View::factory('content', $data)->render();
	$data['footer'] = View::factory('footer', $data)->render();

	//assign to browser output
	$this->output = new View('layout', $data);
}
```

##View Functions

###capture
###set_global
###bind_global
###set_filename
###set
###bind

###render
This method returns the output of the view as a string.

```php
$view->render();
View::factory('home', $data)->render();
```