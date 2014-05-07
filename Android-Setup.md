### Creating an Android Project

We will not teach you how to create an Android project, Google does it better than us ;)

[Creating an Android project | Android Developers](http://developer.android.com/training/basics/firstapp/creating-project.html)

Just keep in mind that Cobalt supports Android 2.2+ only.

### Add Cobalt as a project Library

Once your project is created, import the Cobalt framework in your workspace too by cloning it from github.

Then, import the **cobalt/sources/Android/Cobalt** project to your workspace. There will be a compiled jar in cobalt/distribution/Android one day.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/Import_existing_code_android.png?raw=true)

Then right click on your Android project and choose properties.  

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/properties_android.png?raw=true)

You should get access to some settings, select Android and **click the add button in the library field**. Select cobalt and you should be ready to go.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/library_android.png?raw=true)

###Adding a www folder

This folder contains the web part of the application : web pages, styles, javascript libraries. As it is an essential part of the application, we let you define your own folders hierarchy.

Let's start by adding the www folder in the project assets folder as our web root folder and add some files.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/project_tree_android.png?raw=true) 

###Initialise the web side

Once the www folder is linked to the projet, it is time to make it yours, and initialise cobalt on the web side.

Jump to the [Web Setup](wiki/Web-Setup) page to do this. Don't forget to come back ;)

###Load your first html page



####Create a Cobalt activity and fragment

TODO

####Load the page you want in the onCreate

TODO

####Enable debug

TODO

