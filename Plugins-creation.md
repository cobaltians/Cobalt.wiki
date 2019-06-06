In order to create your Cobalt plugin, you will have to create:

* a JavaScript plugin file
* an iOS plugin library
* an Android plugin project library


# Creating your JavaScript file

Here is what a javascript Cobalt plugin looks like :

    (function(cobalt){
        var plugin={
            name:"myPlugin",
            classe: {
                android : "com.example.myPlugin",
                ios: "MyPluginController"
            }
            init:function(options){
                //create shortcuts
                cobalt.doSomething=this.doSomething.bind(this);    
            },
            doSomething:function(foo, bar){
                cobalt.plugins.send(this, "doSomething", { foo : foo, bar : bar });
            },
            handleEvent:function(json){
                cobalt.log(this.name, ' plugin event received :', json)
            }
        };
        cobalt.plugins.register(plugin);

    })(cobalt || {});
    
There is many things to note, that I'll explain below.

#### param : name (mandatory)

This name must be unique and shared between web and native to identify the plugin.

#### method : init (mandatory)

This function is automatically called by Cobalt on page creation. 

Use it to complete the cobalt namespace with your own functions. 
The example shows a shortcut creation for the `doSomething` function.


#### method :handleEvent (optionnal)

If the native part sends a message to the web like this :

    { type : "plugin", name : "myPlugin", data : {some : "data"} }
    
Then, the `handleEvent ` of the web part of the plugin will receive data in this function.

#### Sending something to the native side

To send events to the native code, you can use `cobalt.plugins.send(this, action, data, callback)`

In this method, `this` and `action` are mandatory. `data` is the eventual data you want to send. 

`callback` is a function you may want to call once native side is done. On the native side you will receive this as a `callbackChannel` : a pubsub chanel in which you will send your result for the web.


### That's it.

Put your plugin in a cobalt.myPlugin.js file and you are done with the web side.

# Creating your Android plugin project library

First, create your library by creating an Android project, but in the "Configure Project" page, select the "Mark this project as a library" option to flag the project as a library,

* [add Cobalt as a project library](Android-Setup#as-a-project-library).

Then create your plugin class which must be `public` and extend from `CobaltAbstractPlugin`.
It should look like below at least:

    public class MyPlugin extends CobaltAbstractPlugin {

        @Override
        public void onMessage(@NonNull CobaltPluginWebContainer webContainer, @NonNull String action,
        		@Nullable JSONObject data, @Nullable String callbackChannel)
        {
        }
    }

## Override the onMessage method

`onMessage` receives : 

- `webContainer` : contains a `CobaltFragment` & `Activity` pair to allow you to send Web messages and display your own plugin content. can't be null.
- `action` : the action string sent by web. can't be null.
- `data` : a JSONObject of data sent by the web. can be empty.
- `callbackChannel` : a Cobalt PubSub channel name string that you may user to send your results to the web.. can be null.

Example of answer using the Cobalt callbackChannel : 

```
import org.cobaltians.cobalt.Cobalt;

...

JSONObject data = new JSONObject();
data.put("value", 42);
Cobalt.publishMessage(data, callbackChannel);
```


# Creating your iOS plugin library

You just have to create a class that extends from `CobaltAbstractPlugin`.

This class has to override at least this method : 

```
- (void)onMessageFromWebView:(WebViewType)webView
          inCobaltController:(nonnull CobaltViewController *)viewController
                  withAction:(nonnull NSString *)action
                        data:(nullable NSDictionary *)data
          andCallbackChannel:(nullable NSString *)callbackChannel{
          
          }
```

- `viewController` : the `ViewController` that sent the message that you can use to send back events or to display your plugin. can't be null.
- `action` : the action string sent by web. can't be null.
- `data` : a JSONObject of data sent by the web. can be empty.
- `callbackChannel` : a Cobalt PubSub channel name string that you may user to send your results to the web. can be null.

Example of answer using the Cobalt callbackChannel :

```
#import <Cobalt/PubSub.h>

...

NSDictionary * data = @{@"result": @42};
[[PubSub sharedInstance] publishMessage:data
                                      toChannel:callbackChannel];
```