### Problematic
If you want to publish an application on the stores, you've got to look after one particular point:

Most of the time, gadgets that have been created and added into your app will request your server on which Keosu has been installed.
Thus, if you put an app into production, and then modifiy the app via the Keosu's interface, changes will likely impact users and trigger unwanted behaviors. 
For instance, if you remove a gadget from the panel, this gadget probably won't be functional afterwards, even though you don't export the app and make an update on the stores.

### Solution
When you want to set up an application into production while preparing a new version, you need to create a copy of your app to continue developpement, in the same way you would create a new app.

This is a temporary way of setting up an app into production, an "export into production" feature is on the roadmap, in order to do this automatically.