In order to create your Cobalt plugin, you will have to create:
* [a JavaScript plugin file](Creating-a-plugin-%3A-web-part),
* [an iOS plugin library](#creating-your-ios-plugin-library),
* [an Android plugin project library](#creating-your-android-plugin-project-library).

# Creating your Android plugin project library

First, follow the steps listed in [Android Setup](Android-Setup) to:
* [create your Android project](Android-Setup#creating-an-android-project), but in the "Configure Project" page, select the "Mark this project as a library" option to flag the project as a library,
* [add Cobalt as a project library](Android-Setup#as-a-project-library).

Then create your plugin class which must be `public` and extend from `CobaltAbstractPlugin`.
It should look like below at least:

    public class MyPlugin extends CobaltAbstractPlugin {

        @Override
        public void onMessage(CobaltPluginWebContainer webContainer, JSONObject message) { }
    }

## Add the singleton getter

Your plugin class is the unique entry point to your Cobalt plugin from the Web, so it must implement the singleton design pattern.
In order to fit this design pattern, you will have to add the following method with this minimal code: 

    public static CobaltAbstractPlugin getInstance(CobaltPluginWebContainer webContainer) {
        if (sInstance == null) {
            sInstance = new MyPlugin();
        }
        
        sInstance.addWebContainer(webContainer);
        
        return sInstance;
    }

The `CobaltPluginWebContainer` class contains a `CobaltFragment` & `Activity` pair to allow you to answer to Web messages and display your own plugin content.
The `addWebContainer` method updates the `mWebContainerVector` vector containing every `CobaltPluginWebContainer` which sent at least a message to your plugin.

## Override the onMessage method

Like the [`onUnhandledMessage`](Advanced-event-usage#catching-message) method for `CobaltFragment`, `onMessage` receives the raw `JSONObject` message from the Web but also the `CobaltPluginWebContainer` containing the `CobaltFragment` & `Activity` pair which hosts the `WebView`.

    @Override
    public void onMessage(CobaltPluginWebContainer webContainer, JSONObject message) { }

To reply to the Web, you just have to get the `CobaltFragment` hosting the `WebView` and call one of the `send` methods:

    CobaltFragment fragment = webContainer.getFragment();
    fragment.sendCallback(webCallback, data);

# Creating your iOS plugin library
You just have to create a class that extends from `CobaltAbstractPlugin`.

This class can override the init message and has to override the `onMessageFromCobaltController:andData:` message whose first parameter is the `CobaltViewController` that sends data to the plugin and second parameter is the raw `JSONObject` data.

To reply to the Web, you just have to use the `sendCallBack:withData` message on the viewController called as first parameter of `onMessageFromCobaltController:andData` message.

# Submit your Cobalt Plugins

You have done a great plugin and want to share it to the community for reviews, glory and enhancements?

Submit your plugins to the [Cobaltians Plugins Repository](https://github.com/cobaltians/plugins). As Cobalt is an Open Source framework under MIT license, keep in mind that your plugin must be in MIT Licence or compatible!