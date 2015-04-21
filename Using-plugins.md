## On Android

First of all, follow the steps to [create your Android project with Cobalt](Android-Setup) if you have not done yet.

Then [add all your Cobalt plugin modules](Android-Setup#adding-cobalt) as you have done for the Cobalt one. You can find some plugins in our [Cobaltians Plugins Repository](https://github.com/cobaltians/plugins).

Then follow the steps in the [Web part](#create-the-web-link) section.

## On iOS

Make sure your project is already using Cobalt and works ([tutorial here](iOS-Setup)).

Then, drag&drop the plugin file classes (.h & .m) of your plugins to the framework folder of your project.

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