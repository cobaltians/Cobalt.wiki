To use a plugin in your project you will have to download and add it in your iOS project, your Android project and your web folder. Then update the `cobalt.conf` and you are done.

## Adding the Android plugin

* Git clone the repository `Plugins-[myPluginName]-Android` in a folder in your Android project.
* Import the plugin module into your project:
  * Select **File > Import Module...**,
  * Browse to the plugin directory and click **Choose**,
  * Click **Finish** to import the module.


## Adding the iOS plugin

* Git clone the repository `Plugins-[myPluginName]-iOS ` in a folder of your iOS project folder.
* Add it to your XCode project
  * Drag&drop the plugin folder containing the plugins classes (.h & .m) to the framework folder of your project and select "create groups".


## Adding the Web plugin

* Git clone the repository `Plugins-[myPluginName]-Web ` in a folder of your web folder.
* Include the plugin after the cobalt include.

like this :

    <script type="text/javascript" src="../platform/cobalt.min.js"></script>
    <script type="text/javascript" src="js/plugins/cobalt.[myPluginName].js"></script>

* Use or init as described in the plugin documentation.


## Updating the cobalt.conf file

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

## That's it !

Check out each plugin documentation for any further configuration.

## Can I do this with cobaltians CLI ?

No, not yet, but we hope to add the feature to the CLI soon.