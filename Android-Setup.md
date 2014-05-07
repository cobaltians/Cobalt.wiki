### Creating an Android Project

We will not teach you how to create an Android project, Google does it better than us ;)

[Creating an Android project | Android Developers](http://developer.android.com/training/basics/firstapp/creating-project.html)

Just keep in mind that Cobalt supports Android 2.2+ only.

### Adding Cobalt as a project library

Once your Android project is created, import the Cobalt project into your workspace:
* Select **File > Import**.
* Select **Android > Existing Android Code Into Workspace** and click **Next**.
* Browse to the Cobalt repository clone directory and then to the Android sources folder `<cobalt>/sources/Android/Cobalt/`.
* Click **Finish** to import the project.

Then, add a reference to the Cobalt library project in your Android project by following these steps:

[Referencing a Library Project | Android Developers](http://developer.android.com/tools/projects/projects-eclipse.html#ReferencingLibraryProject)

At this time, Cobalt uses a third-party library for the **Pull-to-refresh** feature: [Android-PullToRefresh](https://github.com/chrisbanes/Android-PullToRefresh) by [Chris Banes](https://github.com/chrisbanes).

So, you have to import the Android-PullToRefresh library project `<android-pulltorefresh>/library/` into your workspace and add a reference to it in the Cobalt project.


**Note:** there will be a JAR in `<cobalt>/distribution/Android` one day.

### Adding a www folder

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