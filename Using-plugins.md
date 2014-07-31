## On Android

First of all, follow the steps to [create your Android project with Cobalt](Android-Setup) if you have not done yet.

Then [add all your Cobalt plugin projects as project libraries](Android-Setup#as-a-project-library) as you done for Cobalt project. You can find some of them in our [Cobaltians Plugins Repository](https://github.com/cobaltians/plugins).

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
            "myPlugin": {
                "ios": "MyPlugin",
                "android": "fr.haploid.MyPlugin.MyPlugin"
            },
            ...
        }
    }
