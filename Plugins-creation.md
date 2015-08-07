In order to create your Cobalt plugin, you will have to create:

* a JavaScript plugin file
* an iOS plugin library
* an Android plugin project library


# Creating your JavaScript file

Here is what a javascript Cobalt plugin looks like :

    (function(cobalt){
        var plugin={
            name:"myPlugin",
            init:function(options){
                //create shortcuts
                cobalt.doSomething=this.doSomething.bind(this);
    
            },
            doSomething:function(foo, bar){
                this.send("doSomething", { foo : foo, bar : bar });
            },
            handleEvent:function(json){
                cobalt.log(this.name, ' plugin event received :', json)
            },
            send:function(action, data, callback){
                cobalt.send({ type : "plugin", name : this.name, action : action, data : data }, callback);
            }
        };
        cobalt.plugins.register(plugin);

    })(cobalt || {});
    
There is many things to note, that I'll explain below.

### A plugin has a name
This name is shared between web and native to identify the plugin.

### It must have a init function

This function is automatically called by Cobalt on page creation. 

You can use it to enhance the cobalt namespace with your own function. The example shows a shortcut creation for the `doSomething` function.

You can set plugins options in cobalt.init. In this case, the object set will be received by the plugin in the `options` parameter. Here is a sample of cobalt.init with options for the plugin

    cobalt.init({
        debug : true,
        plugins :{
            myPlugin :{
                some : "configuration"
            }
        }
    });

### It may have a handleEvent function.

If the native part sends a message to the web like this :

    { type : "plugin", name : "myPlugin", data : {some : "data"} }
    
Then, the `handleEvent ` of the web part of the plugin will receive data in this function.

### It works in both way

Just like the hanldeEvent function, the send function of the plugin makes sure to send messages with the format below :

    { type : "plugin", name : "myPlugin", action : "myAction", data : {some : "data"} }
    
This allows the native plugin to receive your data.

### It must register itself to cobalt

That is the purpose of the `cobalt.plugins.register(plugin);` line. If you forget this, your plugin will not be known by Cobalt, and won't work.

### That's it.

Put your plugin in a cobalt.myPlugin.js file and you are done with the web side.

# Creating your Android plugin project library

First, create your library by creating an Android project, but in the "Configure Project" page, select the "Mark this project as a library" option to flag the project as a library,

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

