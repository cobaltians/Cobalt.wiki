### Creating an Android Project

We will not teach you how to create an Android project, Google does it better than us ;)

* [Creating an Android project | Android Developers](http://developer.android.com/training/basics/firstapp/creating-project.html)

Just keep in mind that Cobalt supports Android 2.2+ only.

### Adding Cobalt as a project library

Once your Android project is created, import the Cobalt project into your workspace:
* Select **File > Import**.
* Select **Android > Existing Android Code Into Workspace** and click **Next**.
* Browse to the Cobalt directory and then to the Android sources folder `<cobalt>/sources/Android/Cobalt/`.
* Click **Finish** to import the project.

Then, add a reference to the Cobalt library project in your Android project by following these steps:

* [Referencing a Library Project | Android Developers](http://developer.android.com/tools/projects/projects-eclipse.html#ReferencingLibraryProject)

At this time, Cobalt uses a third-party library for the **Pull-to-refresh** feature: [Android-PullToRefresh](https://github.com/chrisbanes/Android-PullToRefresh) by [Chris Banes](https://github.com/chrisbanes).

So, you have to import the Android-PullToRefresh library project `<android-pulltorefresh>/library/` into your workspace and add a reference to it in the Cobalt project.

**Note:** there will be a JAR in `<cobalt>/distribution/Android` one day.

### Adding the Web resources folder

This folder contains the Web side of your application: Web pages, styles, javascript libraries and so on. As it is an essential part of the application, we let you define your own folders hierarchy but keep in mind that all your **Web pages and the Cobalt configuration files must be at its root**!

By default, this folder is located at `<hello>/assets/www`, but you can override its path this way:
* Create an Application class inheriting from android.app.Application,
* Override the onCreate method and call `Cobalt.getInstance(this).setResourcePath("www/")`,
* Update the `android:name` attribute of the `application` element of your `AndroidManifest.xml` file to match your Application class name.

### Initializing the Web side

Once the www folder is linked to the projet, it is time to make it yours, and initialise cobalt on the web side.

Jump to the [Web Setup](Web-Setup) page to do this. Don't forget to come back ;)

### Loading your first HTML page

TODO

#### Creating a Cobalt activity and fragment

TODO

#### Loading the page you want in the onCreate

TODO