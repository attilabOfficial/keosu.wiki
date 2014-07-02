
# I.	Concept
A theme is an element of a graphical user interface that can be changed to alter the look of the interface without affecting its functionality. Keosu provides you a basic theme to start creating. You can also create you own theme.

# II.	Development 
A Keosu theme is a set of files which you can edit in order to change the look of your web app.
You must follow some rules to get a theme which corresponds to our structure. Firslty you need to create your own theme folder with the name you want.

There are 3 main folders:
 - header/ : this is where you can add scripts and styles, like bootstrap. In this folder you can find a file named “header.html”, It contains calls to scripts and styles you put on the folder header.
 - res/ : this is where the Android and IOS ressources are located. You need to complete them with your own logo or name app and care about the icon and screen size. Refer to the already existing files in base_keosu theme.
 - style/: the folder style is composed of a folder “img” where you can put images that you need for your own theme. You can also find the folder “polices” which corresponds to the location where you put your font-style (You can find a lot of font on http://www.fontsquirrel.com). The file “main.css” contains imports of other styles, like “style.css” that you can find in the same folder. In folder “style” you should put your own css files. 

The last rule to follow for having a theme completed is to add a screen shot of your own theme. Help you with the preview on the interface Keosu to have a similar screen shot of “base_keosu” theme. The screen shot must have the same name of the theme folder.

You can have a look at [Base Keosu Theme](https://github.com/keosuofficial/keosu/tree/master/web/keosu/themes/base_keosu)  to  find exemple.

# III.  Deployment
## a - Automatic
This part explain you all steps to follow for deployment.

Firstly you need to create a folder named “themes”. After that you have to put inside your theme folder. You need to create a zip archive file of the “themes” folder.

To use your theme you need to go in the Keosu interface on the configuration page. Go on “Manage Themes” part, after that you just have to click on “Add new themes”, next click on “Upload new Theme”, choose your theme archive file and submit.
To see your new theme on your web app, you need to make an export and refresh the preview.

## b - Manual
Just copy your theme folder in /web/keosu/themes

# IV.  Frequent errors

The main error is that you can have is on your folder rights, principally on font-style if you use font-squirel fonts.
