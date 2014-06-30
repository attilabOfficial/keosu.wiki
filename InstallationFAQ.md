For any question, please use our [google group page](https://groups.google.com/forum/#!forum/keosu)
# I can't lauch Keosu, an page display an error 500 message

Try to access to Keosu with app_dev.php in your url instead of app.php. It can help to find your problem


# An error appear, "can't write cache"
Usually this error appear on linux and macosx. You have to chown you keosu/app/cache folder ans keosu/app/logs folder. Your apache user must be the owner of the folder. You can identify your apache user with "ps u" command. [This link explain how to use the chown command](http://www.cyberciti.biz/faq/how-to-use-chmod-and-chown-command/)


# You can't log in
* Check your database is started
* Your database configuration in app/config/parameter_custom.yml

If everthing is ok, try to import manually your database.
1. Create your database by hand
2. Import in your database the sql file (you can find it in https://github.com/keosuofficial/keosu/releases)

# A "date.timezone is not set" occured
1. Locate your php.ini file with "php info (be carreful you can have multiple php.ini file)
2. Find the date.timezone line
3. Edit the line, it must look like date.timezone = "Europe/Paris"

# My Keosu is slow !
Symfony is slower on Windows than on Linux. For Windows it's recommended to use Keosu in production mode for test your application (/web/app.php) and in developper mode for debug your application (/web/app_dev.php). 

For more information: http://stackoverflow.com/questions/7741043/php5-performance-comparison-windows-and-linux