## On Android

First of all, follow the steps to [create your Android project with Cobalt](Android-Setup) if you have not done yet.

Then [add all your Cobalt plugin projects as project libraries](Android-Setup#as-a-project-library) as you have done for the Cobalt library. Each plugin will have to be linked to the Cobalt library to work. You can find some plugins in our [Cobaltians Plugins Repository](https://github.com/cobaltians/plugins).

Enable the Manifest Merger by adding the following line to the end of the `project.properties` file of your Android project:

    manifestmerger.enabled=true

Then follow the steps in the [Web part](#web-part) section.

## On iOS

Make sure your project is already using Cobalt and works ([tutorial here](iOS-Setup)).

Then, drag&drop the plugin file classes (.h & .m) of your plugins to the 'CobaltPlugins' framework folder of your project. If there is no such folder, add it by a right click->"new group" on the frameworks folder.

You can find some plugins in our [Cobaltians Plugins Repository](https://github.com/cobaltians/plugins).

## Update the cobalt.conf file

Each plugin must be defined in the `plugins` array of [cobalt.conf](cobalt.conf#Plugins).

Here is a quick example :

    {
        "controllers": {
             ...
        },
        "plugins": {
            "myPluginName": {
                "ios": "MyPluginClass",
                "android": "com.example.MyPluginProject.MyPluginClass"
            },
            ...
        }
    }

## Create the web link

In order to use a plugin from a HTML page, you have to link its JavaScript file in the head of the HTML page using it, after the cobalt.min.js link.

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

## That's it !

Check out each plugin documentation for any further configuration.