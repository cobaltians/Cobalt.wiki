### Create a new Android Project.

TODO : minimum content here

Create a new Android in eclipse.

### Add Cobalt as a project Library

Once your project is created, import the Cobalt framework in your workspace too by cloning it from github.

From cobaltians/cobalt repo, click the clone in Desktop button.
![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/clone_img.png?raw=true)  

Then, import the *cobalt/*sources/Android/Cobalt** project to your workspace. There will be a compiled jar in cobalt/distribution/Android one day.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/Import_existing_code_android.png?raw=true)

Then right click on your Android project and choose properties.  

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/properties_android.png?raw=true)

You should get access to some settings, select Android and **click the add button in the library field**.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/library_android.png?raw=true)

Select cobalt and you are now ready to use the Cobalt framework !

### Okay, I'm ready, what next ?

To fullfill your first app setup you will now need to do thoses things :

* adding a www folder
* initialise the web side
* load your first html page

###Adding a www folder

This folder contains the web part of the application : web pages, styles, javascript libraries. As it is an essential part of the application, we let you define your own folders hierarchy.

Let's start by adding the www folder in the project assets folder as our web root folder and add some files.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/project_tree_android.png?raw=true) 

###Initialise the web side

Once the www folder is linked to the projet, it is time to make it yours, and initialise cobalt on the web side.

Jump to the [Web Setup](wiki/Web-Setup) page to do this. Don't forget to come back ;)

###Load your first html page

* Create a Cobalt activity and fragment 
* Enable debug
* Load the page you want in the onCreate

