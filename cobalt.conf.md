This file is required to specify the views of a cobalt application, if you don't want to use the default one everywhere.

This is a JSON file that contains one key per view in a 'controllers' array. A view is basically a controller and some options for the different platforms.

### Quick example

    {
        "controllers": {
            "default": {
                "ios": "ViewController",
                "iosNib": "ViewControllerNib",
                "android": ".MyActivity",
                "pullToRefresh" : true
            },
            "myVideoController": {
                "ios": "MyVideoViewController",
                "android": "com.example.myApplication.MyVideoActivity"
            }
        }
    }

It is also the good place to define or use [plugins](Using-plugins).

### Controllers

Each view, named here "controller" is defined by a few keys :

* _**android**_ (mandatory for Android apps): The name of the class to use. You can set the full package name like `com.example.myApp.myActivity` or use the `.` shortcut to start from your app package.

* _**ios**_ (mandatory for iOS apps): The name of the class to use

* _**pullToRefresh**_ (optional): If set to true, a pullToRefresh is added to the webview. Default is false. Read more about pull to refresh [here](pulToRefresh)

* **backgroundColor** (optional) : The background color of the native webview. This background is visible (quickly) when the webview is loading, and when the user does a [pulToRefresh](pulToRefresh) on iOS. Default depends on your app native styles. See supported colors at [Cobalt Colors](colors) page.

* _**infiniteScroll**_ (optional) : If set to true, a pullToRefresh is added to the webview. Default is false. Read more about infinite scroll [here](infiniteScroll)

* _**iosNib**_ (for iOs, optional): The name of the .xib file to use with the class name defined in _ios'_. Default is the same name as the ios

* _**iosScrollToTop**_ (for iOs, optional) : On iOS, you can tap on the status bar to scroll to the top of the webview. Setting this to false disable the feature. Default is true.



## the default key

The default key allows you to specify the controller and options to use if a _cobalt.navigate('push/modal')_ is made without specifying a controller name, or when the specified controller is not found.

### Plugins

Each plugin must be defined in the `plugins` array of cobalt.conf.

Each plugin is represented by an object whose key is used as the plugin identifier in plugin exchanges between web and native, and contains classes names that will be instantiated by the Cobalt plugins system for each platform.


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

Key detail is similar to the controllers section :

* _**ios**_ (mandatory for iOS apps): The name of the class to use
* _**android**_ (mandatory for Android apps): full package name of the plugin class to use.

If a plugin is not linked to the project, Cobalt plugin manager is built in a way that it doesn't block the project compilation.

You can find [here](Using-plugins) how to link plugins to your project.

## Where do I put this file?

This file have to be in the root directory of your "www" folder. It's a common file that you will use on every platforms.