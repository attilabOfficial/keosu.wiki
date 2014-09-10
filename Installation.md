#Installation video on windows
[https://www.youtube.com/watch?v=ZEfEap8Z_Ww](https://www.youtube.com/watch?v=ZEfEap8Z_Ww)

# Requirement

    PHP (Min 5.3)
    Apache (Min 2.2)
    Mysql

You can donwload Wamp, Mamp or Xamp to do it easilly.
There is a lot of documentation on the web that explains how to do it.

Check that date.timezone is set in your php.ini file. For example:

date.timezone = "Europe/Paris"

Tips you can use php -info command to locate your php.ini

# Installation
## With packaged version (easy way)

Go to release page ([here](https://github.com/keosuofficial/keosu/releases)) and download the last ralease zip file.

Unzip it in your apache webdir

Move to your **keosu/web/install/check.php** with your navigator (ie http://localhost/keosu/web/install/check.php)

Login : admin

Password: youChooseItDuringConfiguration

## From sources (nerd only)

Clone project in your apache webspace Download composer.phar


    curl -s https://getcomposer.org/installer | php

or for windows users


    php -r "eval('?>'.file_get_contents('https://getcomposer.org/installer'));"

run


    php composer.phar update
    php app/console assetic:dump

# Test it

Move to your web/app.php with your navigator (ie http://localhost/keosu/web/app.php)
Login : admin
Password: lagoutte