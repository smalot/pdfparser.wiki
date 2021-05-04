# Composer
Add PDFParser to your composer.json file :
```json
{
    "require": {
        "smalot/pdfparser": "*"
    }
}
```
Now ask for composer to download the bundle by running the command:
```
$ composer update smalot/pdfparser
```
## As standalone library
First of all, download the library from Github by choosing a [specific release](https://github.com/smalot/pdfparser/releases) or directly the [master](https://github.com/smalot/pdfparser/archive/master.zip).

Once done, unzip it and run the following command line using [composer](http://getcomposer.org/download/).

```
$ composer update
```

This command will download any dependencies (Atoum library) and create the 'autoload.php' file.

Now create a new file with this content, in the same folder :
```php
<?php
 
// Include 'Composer' autoloader.
include 'vendor/autoload.php';
 
// Your code
// ...
 
?>
```

# Without Composer
In case you can't use Composer, you can include `alt_autoload.php-dist` into your project. It will load all required files at once. Afterwards you can use `PDFParser` class and others.
```php
<?php
 
require __DIR__.'/../alt_autoload.php-dist';
 
// Your code
// ...
 
?>
```