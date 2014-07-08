In order to debug your app on your phone, you can use [Weinre](https://people.apache.org/~pmuellr/weinre/docs/latest/Home.html)

First, you have to install Weinre on your computer :
<pre><code>sudo npm -g install weinre</code></pre>

Next you have to enable debug on your application :
* Connect to Keosu.
* Go to configuration.
* Click on apps.
* Edit your app.
* Check the parameter debug mode.
* Export your app to your phone.

Now you have to start Weinre :
<pre><code>weinre --boundHost [domain or ip address of your keosu serveur]</code></pre>

Then go to http://[domain or ip address of your keosu serveur]:8080/client/#anonymous
Launch your app on your phone, you will see your phone connection in green and then you can use the other tabs of Weinre.