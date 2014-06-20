**I can't lauch Keosu, an page display an error 500 message **

_Try to access to Keosu with app_dev.php in your url instead of app.php _


**An error appear, "can't write cache" **
_ Usually this error appear on linux and macosx. You have to chown you keosu/app/cache folder ans keosu/app/logs folder. Your apache user must be the owner. You can identify your apache user with ps command,  _