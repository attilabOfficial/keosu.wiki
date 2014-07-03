# The gadgets

A gadget is a basic functionality that you can add in your application. Gadgets can display content (like articles, location, etc...) or services (like chronometer)

# How to create a new gadget

Open a console and move to the root of your Keosu project.

Execute the following command with the name of your new gadget :
<pre><code>php app/console generate:bundle --namespace=Keosu/Gadget/[name of your gadget]GadgetBundle --dir=src --format=yml --no-interaction
</code></pre>

Then in the file /src/Pockeit/CoreBundle/KeosuExtension, add the following line to the var gadgetList :
<pre><code>'[name of your gadget]_gadget'=>'[name of your gadget]_gadget',
</code></pre>

By convention, a gadget must contain two controller :
* _EditController_ who must extends GadgetEditController and implement iGadgetController. This controller is in charge of the parameters of the gadget.
* _ServiceController_ is a REST service who exchange data between your gadget and Keosu's server

Next you have to create a class in /src/Keosu/Gadget/[name of your gadget]GadgetBundle/[name of your gadget]Gadget.php implement igadget and extends gadgetParent. This class contains your gadget's parameters.

Then you have to add the following route to your gadget :
<pre><code>keosu_it_gadget_[name of your gadget]_gadget_add:
    pattern:  /views/layout/gadget/[name of your gadget]gadget/add/{page}/{zone}
    defaults: { _controller: KeosuGadget[name of your gadget]GadgetBundle:Edit:add }
    
keosu_it_gadget_[name of your gadget]_gadget_edit:
    pattern:  /views/layout/gadget/[name of your gadget]gadget/edit/{page}/{zone}
    defaults: { _controller: KeosuGadget[name of your gadget]GadgetBundle:Edit:edit }
</code></pre>

And the final step is to add a folder [name of your gadget]_gadget in web/keosu/templates/gadget/. This folder must contains :
* [name of your gadget]_gadgetController.js
<pre><code>app.controller('[name of your gadget]_gadgetController', function () {
    // Your angular code
});
</pre></code>
* [name of our template]-gadget-template.html
<pre><code>&lt;div ng-controller="[name of your gadget]_gadgetController"&gt;
    <!-- body of your template -->
&lt;/div&gt;
</pre></code>
