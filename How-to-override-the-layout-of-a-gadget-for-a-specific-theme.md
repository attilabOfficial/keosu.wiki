## I. Context

The layout of a gadget can be set by means of the style.css file into the gadget's directory (app/Resources/packages/_the_gadget_directory_).
This is useful to describe the base style of a gadget, that will be the same regardless of the theme which is selected.

But when you want to define the style of a gadget to integrate it into a specific theme, that file should not be used, because these changes will be applied in all themes.
Therefore it is possible to override the style of a gadget by creating a file into the theme's directory.

## II. How to do it

The file that has to be added must carry the name of the package (you can found it in the package.json file of the gadget). It must also be in the following  directory :  
**the_theme**/style/packages/**the_package_name**.css  
For instance, for the theme base_keosu and the package keosu-last-article, it would be :  
_base_keosu/style/packages/keosu-last-article.css_

Please note that it will completely override the style.css file from the gadget's directory.
If you want to recover some parts of the default style's gadget, just copy-paste them in this new file.