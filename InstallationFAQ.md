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