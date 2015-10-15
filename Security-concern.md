Since the Filemanager is able to manipulate files on your server, it is necessary to secure safely your application.

# Grant privileges to wanted users only.

By default, everyone is able to use the Filemanager. This is because you want you to be able to fix your **own rules** with your **own authentication mechanism**.

Deploying the Filemanager in a production environment, copy/paste the [/connectors/php/default.config.php](https://github.com/simogeo/Filemanager/blob/master/connectors/php/default.config.php) file to **/connectors/php/user.config.php** and implement your own `auth()` function  to be sure only wanted users can use it.

If **/connectors/php/user.config.php** exists, the default configuration file will simply be ignored.

The **user.config.php** file should at least :

1. declare the `auth()` function
2. instantiate the Filemanager, named as follow : `$fm = new Filemanager();`



Here comes an example of a user defined config file :

```php

<?php
function auth() {
  session_start();
  if(isset($_SESSION['authenticated']) && $_SESSION['user_type'] ==  'admin') return true;
  else return false;
}

$fm = new Filemanager();
?>
```

# Configuration - security options

Please refer to the [security section on the configuration page](https://github.com/simogeo/Filemanager/wiki/Filemanager-configuration-file#the-security-section).

We encourage you to use the default _uploadPolicy_ (`DISALLOW_ALL`) and specify the allowed files extension.

# Server scripts execution disabled

By default, all server scripts execution are disabled in the default `userfiles` folder. See [.htaccess](https://github.com/simogeo/Filemanager/blob/master/userfiles/.htaccess) and [IIS](https://github.com/simogeo/Filemanager/blob/master/userfiles/web.config) files content.