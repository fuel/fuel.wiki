##Installation

This will create the default installation of the Fuel framework on your web server.

* [[Download the Fuel Framework|Download]]
* Unzip/Extract the download
* Move the files to your server
  * Note the public directory in the source equals your web server's public document directory i.e. public_html, public, htdocs, etc.
  * Placing the fuel directory outside of the public document directory is encouraged.
```text
/
  fuel/
    app/
    core/
    packages/
  public/
    .htaccess
    assets/
    index.php
```

## Configuration

The main configuration can be found at `fuel/app/config/config.php`. Edit it to your liking.

##Next Steps
* [[Controller Basics|Controllers]]
  
