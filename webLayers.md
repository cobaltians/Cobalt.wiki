webLayers are a convenient way of showing content behind content. It's another webview placed over the first one, with a transparent background.

You can use this to change a setting, add a comment, display tutorials... Having another webview for this simplifies a lot your html/css design.

</div>

## Using webLayer on the Web side

### _**cobalt.webLayer(action,page_or_data,fadeDuration)**_

you can open and dismiss a webLayer with this function.

_**action**_ : "show" / "dismiss"

* if action="**show**" : create and show a webLayer on top of the current page.
* if action="**dismiss**" : close the current webLayer (called from the webLayer page itself).

_**page_or_data**_ :

* if action="**show**" (required) :  page name of the html file to load in the webLayer. For example "myWebLayer.html"
* if action="**dismiss**" (optionnal)  : a JSON object to send back to the html page behind the layer. For example : { value :"toto"}. The page behind will receive it in the "onWebLayerDismissed" event (see below).

_**fadeDuration**_ (optionnal) : if action="**show**", set the fadeIn duration (in seconds) of the webLayer. default is 0.3. Set 0 to disable fadeIn.

things to note :
* you cannot open a webLayer in a webLayer.
* you cannot open multiple webLayer, webLayer is replaced.
* you cannot push/pop in a webLayer.

Examples :

    // open the "weblayer_content_1" html page in front of the current one.
    cobalt.webLayer("show","weblayer_content_1.html");

    // same thing with a fadeIn transition of 1.5 seconds
    cobalt.webLayer("show","weblayer_content_1.html", 1.5);

in the webLayer page itself :

    //close the current webLayer
    cobalt.webLayer("dismiss");
    
    //close the current webLayer and send something to the page below
    cobalt.webLayer("dismiss", { some : "thing" });

### be warned when a webLayer is closed

An event "onWebLayerDismissed" is fired on the page that was below the webLayer when a webLayer is dismissed.
This event receives two args :
* **page** : the filename that was loaded into the webLayer. "myLayer.html" for example.
* **data** : the data object that was set when calling _cobalt.webLayer('dismiss',data)_ in the webLayer.

Example :

    cobalt.init({
        debug: true,
        events : {
            "onWebLayerDismissed" : function( data, callback ){
                cobalt.toast( 'webLayer' + data.page + 'closed' );
                if ( data.data ){
                    cobalt.toast( 'webLayer result is ' + JSON.stringify( data.data ) );
                }
            }
        }
    });

## Handle webLayer events on the native side

webLayers events are not sent to the parent page. They are catched in another fragment/controller. You should create your own and inherit from cobalt to catch them.

### on Android

By default, you are only able to show / dismiss a Web layer and get back data.

If you want to catch events form this webLayer or send some, you will have to implement your own Web layer fragment inheriting from `CobaltWebLayerFragment`. But keep calm, it works exactly like a `CobaltFragment`, so you will not be disoriented ;-).

Then, you must override the `getWebLayerFragment` method of the `CobaltFragment` hosting the Web page which will show the Web layer, and return a new instance of your new Web layer fragment. So that the fragment used as the webLayer is your own, and not the default cobalt one.

    @Override
    protected CobaltWebLayerFragment getWebLayerFragment() {
        return new MyWebLayerFragment();
    }

Catch and send event to this fragment then work the same as usual.

### on iOS

#### catching events

webLayers events are sent directly to the controller that host the webLayer and the page below. Catch them in `onUnhandledEvent` as usual.

#### sending events

If you want to send an event to the webLayer, you will have to use the **sendEventToWebLayer** method which works exactly the same as **sendEvent**. (see [doc](Sending-events#sending-events-from-ios-to-the-web))

Example :

    NSDictionary *data = @{@"myKey" : @"my value of this key", @"mySecondKey" : @2};
    [self sendEventToWebLayer:@"myEventToTheWebLayer" withData:data andCallback:@"myCallbackFromTheWebLayer"];


There is also a **sendCallbackToWebLayer** counterpart for **sendCallback**, if you want to reply to an event sent from a webLayer.

Example :

	- (BOOL)onUnhandledEvent:(NSString *)event withData:(NSDictionary *)data andCallback:(NSString *)callback
	{
	    if ([event isEqualToString:@"webLayerAskingForSomething"]) {
	        //sending back some data to the webLayer
	        NSDictionary *data = @{@"myKey" : @"my value of this key", @"mySecondKey" : @2};
	        [self sendCallbackToWebLayer:callback withData:data];

	        return YES;
	    }
	    return NO;
	}

<!--
## Under the hood

These are the messages sent to native to show / dismiss a Web layer.

### Show a Web layer

    {
        type: "webLayer",
        action: "show",
        data: {
            page: "myPage.hmtl",
            fadeDuration: 0.3
        }
    }

`fadeDuration` field is optional with default value of 0.3.

### Dismiss a Web layer

    {
        type: "webLayer",
        action: "dismiss"
    }
-->