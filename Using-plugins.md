## On Android

First of all, follow the steps to [create your Android project with Cobalt](Android-Setup) if you have not done yet.

Then [add all your Cobalt plugin projects as project libraries](Android-Setup#as-a-project-library) as you have done for the Cobalt library. Each plugin will have to be linked to the Cobalt library to work. You can find some plugins in our [Cobaltians Plugins Repository](https://github.com/cobaltians/plugins).

Enable the Manifest Merger by adding the following line to the end of the `project.properties` file of your Android project:

    manifestmerger.enabled=true

Then follow the steps in the [Web part](#web-part) section.

## On iOS
Just add the plugins file class (.h & .m) to the project using Cobalt.

You can find some of them in our [Cobaltians Plugins Repository](https://github.com/cobaltians/plugins).

Note: We are still thinking of an automated or better integrated method to use plugins on iOS.

## Web part

Complete your [`cobalt.conf`](navigation#the-cobaltconf-file) file for each plugin as follows: 

    {
        "plugins": {
            "myPluginName": {
                "ios": "MyPluginClass",
                "android": "com.example.MyPluginProject.MyPluginClass"
            },
            ...
        }
    }

`plugins` is a new object in the `cobalt.conf` root object containing all plugins used by your project.
Each plugin is represented by an object whose key is used as the plugin identifier in plugin type messages and contains classes that will be instantiated by the Cobalt plugins system to receive plugin specific messages for each platform.

In order to use a plugin from a HTML page, you have to link its JavaScript file in the head of the HTML page using it, after the cobalt.min.js include.

    <head>
        ...
        <script type="text/javascript" src="../platform/cobalt.min.js"></script>
        <script type="text/javascript" src="js/cobalt.myplugin.js"></script>
        ...
    </head>

You can pass options to each plugin in the `cobalt.init` call in a `plugins` key as follows: 

    cobalt.init({
        plugins: {
            myPlugin: {
                foo: "bar"
            }
        }
    });

This `cobalt.init` call will call `myPlugin.init({foo: "bar"})`.

Check out each plugin documentation for any further configuration.