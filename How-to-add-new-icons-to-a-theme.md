In order to use more icons than those already predefined into a theme, it is possible to add his own icons and use them, for instance in the menu-gadget.

**Procedure :**  

To do so, you just need to put them at the right place into your theme directory :  
Example, for base_keosu theme : **web/keosu/themes/base_keosu/style/icons**

What you also got to do is to put the same icons into the active sub-directory, but with a different color.
This is used by the menu gadget to underscore which page is active.

**Note :**
- 64x64 icons have to be preferred, but there's no specific restrictions about size and format.
- Don't forget to include a license file if needed, and name it LICENSE.

**Result :**  

At this point, your icons directory should look like as following :  
- your_theme/style/icons/
  - active/
    - your_icon.png  
    - ...
  - your_icon.png
  - ...
  - LICENSE (optional)