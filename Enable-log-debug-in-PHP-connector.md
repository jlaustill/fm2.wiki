If you have any problem using filemanager you may want to see what's happening on the server-side.

It's now possible to log actions. To do so, there is two ways.

## The JSON config file way

Edit your config.filemanager.js file, set `logger` value to _true_ and if you want to change the default path file ('/tmp/filemanager.log') add the key `logfile` with the desired value - see example below :
```javascript
        "logger": true,
        "logfile": "C:/filemanager_log.txt",
``` 
## The connector way

just edit the [filemanager.php](https://github.com/simogeo/Filemanager/blob/master/connectors/php/filemanager.php) file and add the following instructions just after creating the Filemanager obejct :

```php
$fm = new Filemanager(); // object creation
$fm->enableLog('/path/to/the/desired/file');
```

Notice that, by default, logs are located into `/tmp/filemanager.log` file.