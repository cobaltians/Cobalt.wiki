## Creating an Android Project

We will not teach you how to create an Android project, Google does it better than us ;)

* [Creating an Android project | Android Developers](http://developer.android.com/training/basics/firstapp/creating-project.html)

Just keep in mind that Cobalt supports Android 2.2+ only.

## Adding Cobalt 

### As a project library

Once your Android project is created, import the Cobalt project into your workspace:
* Select **File > Import**.
* Select **Android > Existing Android Code Into Workspace** and click **Next**.
* Browse to the Cobalt directory and then to the Android sources folder `<cobalt>/sources/Android/Cobalt/`.
* Click **Finish** to import the project.

Then, add a reference to the Cobalt library project in your Android project by following these steps:

* [Referencing a Library Project | Android Developers](http://developer.android.com/tools/projects/projects-eclipse.html#ReferencingLibraryProject)

At this time, Cobalt uses a third-party library for the **Pull-to-refresh** feature: [Android-PullToRefresh](https://github.com/chrisbanes/Android-PullToRefresh) by [Chris Banes](https://github.com/chrisbanes).

So, you have to import the Android-PullToRefresh library project `<android-pulltorefresh>/library/` into your workspace and add a reference in the Cobalt project.

### As a private library

Unfortunately, we can't provide an easy-to-integrate private library yet as Android library projects can't be exported into a JAR with their resources and Cobalt relies on a third-party Android library project [(Source)](https://developer.android.com/tools/projects/index.html#considerations).

In a next dev session, we will emancipate Cobalt from this Android library project in order to provide a JAR.

## Adding the Web resources folder

This folder contains the Web side of your app: Web pages, styles, javascript libraries and so on. As it is an essential part of the app, we let you define your own folders hierarchy but keep in mind that all your **Web pages and the Cobalt configuration file must be at its root**!

By default, this folder is located at `<hello>/assets/www`, but you can override its path this way:
* Create an Application class inheriting from android.app.Application,
* Override the onCreate method and call `Cobalt.getInstance(this).setResourcePath("www/")`,
* Update the `android:name` attribute of the `application` element of your `AndroidManifest.xml` file to match your Application class name.

## Initializing the Web side

Once the Web resources folder is created and added to your project, it is time to make it yours.

Jump to the [Web Setup](Web-Setup) page and come back later ;-).

## Loading your first HTML page

Welcome back! Now that you have configured Cobalt and added your Web resources, you have to create all your Activity classes referenced in the `cobalt.conf` file. 

For each activity meant to be hybrid:
* Inherit it from `CobaltActivity`, 
* Create the attached Fragment class inheriting from `CobaltFragment`, 
* Update the overriden `getFragment()` method of the activity to return a new instance of the attached fragment (see below).

For common activities: 

    @Override
    protected CobaltFragment getFragment() {
        return new MainFragment();
    }

For the activity started at app launch:

    @Override
    protected CobaltFragment getFragment() {
        return Cobalt.getInstance(this).getFragmentForController(MainFragment.class, "default", "index.html");
    }

Then, you must declare these activities in your `AndroidManifest.xml` file in the `application` element (see below).

    <activity android:name="com.example.Hello.MainActivity" />

For the activity started at app launch, you must add these lines in the `activity` element:

    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>

## Enabling logging

If you want to enable logging, you just have to set `Cobalt.DEBUG` to `true` which is set to `false` by default. 