### Example of package.json
<pre><code>
{
    "name" : "name-of-your-package",
    "description" : "Put the description of your package here",
    "version" : "0.1",
    "type" : "[gadget|lib|plugin|base]",
    "param" : [
        { "name" : "pages", "type" : "collection" }
    ],
    "require" : [
        { "name" : "angularJs" , "version" : ">=1.2" },
        { "name" : "jQuery", "version" : ">=2"}
    ],
    "configCordova" : [
        { "gap:plugin" : [
            { "@attributes" : {"name" : "com.phonegap.plugins.facebookconnect" , "version":"0.4.0"} },
            { "@text" : "This is my text" },
            { "param" : [ 
                {"@attributes" : {"name" : "test","value":"@@test2@@"} }
            ]},
            { "param" : [
                {"@attributes" : {"name" : "test2","value":"@@test@@"}}
            ]}
    ]}],
    "pluginToInstall" : [
	"cordova plugin add https://github.com/phonegap-build/PushPlugin.git"
    ],
    "libJs" : ["jQuery.js","otherLib.js"],
    "appParam" : [
        {"name" : "test" , "type" : "text", "backOfficeOnly": 1 },
        {"name" : "test2", "type" : "checkbox", "options" : {
                "required" : 0
        }}
    ]
}
</code></pre>

### name
This field is required. You can't put space in the name. By conversion, the lib type are written like libJs. For the plugin type and gadget type, it's name-of-gadget-or-plugin.

### description
This field is required. It's a small text with describe your package.

### version
This field is required. It's the version of your package

### type
This field is required. The possible value are gadget,lib and plugin :
 * gadget, your package will appear in the list of addable gadget in keosu
 * lib, it's a list of javascript lib
 * plugin, it's a tag with can be used by other gadgets
 * base, it's a global package for all your gadgets

### param
This field is required if you use the type gadget or plugin. This field is used in type gadget and plugin to declare the parameters required. If your package is in type gadget, a back office will be generated.
It's an array, each row is like this :
 * name : name of your field
 * type : see symfony documentation [here](http://symfony.com/doc/current/reference/forms/types.html)
 * options (optional) : see symfony documentation for each type
 * backOfficeOnly (optional) : the value of this field will not be transmitted to your clients (application web)

### require
This field is optional. This field is used to load the packages what you use in your package.
It's an array, each row is like this :
 * name : name of the package
 * version : package version, you can use >=, =, <= and joker *
 * condition TODO

### configCordova
This field is optional. This field allow you to add xml value to the Apache Cordova config.xml file.
This code :
<pre><code>
{ "example" : [
    { "@attributes" : {"attribute1" : "v1" , "attribute2" : "v2"} },
    { "@text" : "This is my text" },
    { "example2" : [ 
        {"@attributes" : {"name" : "test", "value":"@@test2@@"} }
    ]},
    { "example2" : [
        {"@attributes" : {"name" : "test2","value":"@@test@@"}}
    ]}
]}
</code></pre>
will add :
<pre><code>
&lt;example attribute1="v1" attribute2="v2"&gt;
   This is my text
   &lt;example2 name="test" value="@@test2@@" /&gt;
   &lt;example2 name="test2" value="@@test@@" /&gt;
&lt;/example&gt;
</code></pre>
Note : if you have a @@value@@, the framework will take a look in appParam and app, if he find "value" in the name of field, he will copy the current value in the xml

### pluginToInstall
List of the command to install plugins in a local cordova project

### libJs
This field is optional. It's an array, the order matters. The framework will include your javascript library located in your js folder.

### appParam
This field is optional. This field is used to have a global configuration for all the instance of your package. The syntax is similar to param.