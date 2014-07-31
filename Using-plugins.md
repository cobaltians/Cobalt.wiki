# On Android

First of all, follow the steps to create your [Android project with Cobalt](Android-Setup) if you have not done yet.

Then add all your Cobalt plugin projects as project libraries as you done for [Cobalt project](Android-Setup#as-a-project-library). You can find some of them in our [Cobaltians Plugins Repository](https://github.com/cobaltians/plugins).

Enable the Manifest Merger by adding the following line to the end of the `project.properties` file of your Android project:

    manifestmerger.enabled=true

Then follow the steps in the [Web part](#web-part) section

# Web part

Complete your [`cobalt.conf`](navigation#the-cobaltconf-file) file for each plugin as follows: 

    {
        "plugins": {
            "myPlugin": {
                "ios": "MyPlugin",
                "android": "fr.haploid.MyPlugin.MyPlugin"
            },
            ...
        }
    }

`plugins` is a new object