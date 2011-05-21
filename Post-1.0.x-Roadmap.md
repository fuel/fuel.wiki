With 1.0.0 coming up for release very soon, I want to begin planning out the roadmap for after this first stable release.  This is not meant to imply that the NEXT version should have these features, but somethings we should consider for future versions.

This document is broken up into sections, which are either separate classes or parts of the framework.  If you edit this, please make sure to mark your edits/comments with your name.

## Configuration

*Earliest inclusion: 1.x*  
*By: @dhorrigan*

(Dan) Currently we have a LOT of configuration options...which is good.  However, they are a little confusing in some areas.  I would like to clean this up a bit by doing the following (in no particular order):

* Refactor the class to allow multiple Config "Drivers".  This would allow you to not only use different file formats (PHP, YAML, XML, etc.) but also allow you to store your config in a database, redis, where ever you want.
* Allow automatic environmental variable usage.  This would be like Symfony2 allows.  You would use something like this as your config value: %db.pass%  This would then be replaced with the value of $_SERVER['FUEL_DB_PASS'] which would be set in .htaccess or your servers config.

## Autoloader

*Earliest inclusion: 2.0*  
*By: @dhorrigan*

These would be some major changes, but I think it would benefit the framework:

* Become compliant with PSR-0.  This basically means that file names are the same case as Class names.  See here <http://groups.google.com/group/php-standards/web/psr-0-final-proposal>
* Provide backwards compatibility (but throw deprecated warning in development) for 2 versions.
* Use this for the "cascading file system" for classes...no longer dependent on Fuel::find_file().
* Rename class to Fuel\\Core\\ClassLoader.

## Namespaces (eventually)

*Earliest inclusion: 2.0*  
*By: @dhorrigan*

* Go fully namespaced (people will just need to learn).
* Cascading Class System (new) will be dependent on the namespaces.
* Use new namespaces: Fuel\\Core, Fuel\\Core\\Http, Fuel\\Core\\Session, etc.

## Cascading Class System

*Earliest inclusion: (unknown)*  
*By: @dhorrigan*

This is pure theory right now.  Not 100% on how to implement it.

Would like classes to be able to cascade through namespaces, while having the "final" class (i.e. the core class) use the extended/overridden class when making cross-class calls.  I know this probably doesn't make much sense, I will expand on this.

## Router

*Earliest inclusion: 2.0*  
*By: @dhorrigan*

Completely re-vamp the router.  Make it more powerful by having defaults for parameters and such.  Make this more OOP based instead of just arrays.  This will allow a lot more flexibility.  Here is an example...not functional obviously:

`config/routes.php`
```php
<?php
Fuel\Core\Routing\Router::init(function ($router) {
    $router->add('base', '/', 'welcome#index');
    $router->add('contact', '/about/contact', 'contact#index');

    // Slightly advanced
    $router->add('post', '/blog/post/:slug')->defaults(array(
        'controller' => 'blog',
        'action'     => 'view',
        'slug'       => null
    ));
});
```

This would allow us to do things like awesome reverse routing.

## Package Management

*Earliest release: post 1.0*  
*By: @philsturgeon*

We'll be making some big improvements to Oil that mainly revolve around Packages. Right now to install a package you have to list the source in the packages config file or hope we have forked it on our GitHub profile. 

A new package manager "Cells" (Fuel Cells? Geddit?) has been developed which will allow any users to sign up (or login with their forum username/password) and add a package via an interface which associates itself with a Git/Mercurial repository and a version. Then these packages are all searchable and installable via Oil:

    $ oil cells search simp
    simplepie 1.1 - A simple pie library

## Replace the ORM activerecord implementation with a DataMapper one

*Earliest inclusion: 2.0*  
*By: @jschreuder*

The reason is that the DataMapper pattern works with actual models instead of "fake" ones and separates logic & data. Which has a couple of advantages:

* Saves all the magic method calls to `__set()` & `__get()`
* Cleaner code (your model is just a model, doesn't deal with saving/deleting)
* Far better suited to work with non-SQL storage engines

The downsides are:

* More verbose code (`Orm::save($model)` instead of `$model->save()`)
* More complex (needs 2 classes, one with the properties/data-methods & one with the config/data-access)

But I don't think the downsides outweigh the advantages.

(Jelmer starts running & hides)

## More to come...
