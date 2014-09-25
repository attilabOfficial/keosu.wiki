All the cordova plugins are not compatible with phonegap build. We may need to install custom
plugins to your app (or create yours). To do that you need to install cordova on your local machine
and deploy your keosu project on it

1) Install Cordova on your local machine
http://cordova.apache.org/docs/en/3.5.0/guide_cli_index.md.html#The%20Command-Line%20Interface

2) Create an APP
cordova create hello com.example.hello HelloWorld

The package name and the app name must match with keosu info (in Configuration>Apps)

3) Add plateforms
cordova platform add ios
cordova platform add android


4)Download config.xml on Keosu

5) Install all the plugins as describe in required-cordova-plugins.txt (run cordova plugin add commands)

6) Dowload "Download app for Cordova" archive and unzip it in your www dir of your cordova project

7) Test it, compile it, emulate it, publish it (cf http://cordova.apache.org/docs/en/3.5.0/guide_cli_index.md.html#The%20Command-Line%20Interface)
