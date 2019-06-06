webLayers are a convenient way of showing content behind content. It's another webview placed over the first one, with a transparent background.

You can use this to change a setting, add a comment, display tutorials... Having another webview for this simplifies a lot your html/css design.

</div>

## Using webLayer on the Web side

### cobalt.webLayer.show(page,fadeDuration)

this method create a weblayer and move it foreground, on top of the main webview.

- **page** (required) is the name of the html file to load in the webLayer. For example "myWebLayer.html"

- **fadeDuration** (optional) : set the fadeIn duration (in seconds) of the webLayer. default is 0.3. Set 0 to disable fadeIn.

Things to know :

* you cannot open a webLayer in a webLayer.
* you cannot open multiple webLayer, webLayer is replaced.
* you cannot push/pop in a webLayer.


### cobalt.webLayer.dismiss(data)

this method destroy a weblayer.

- **data** (optional)  : a JSON object to send back to the html page behind the layer. For example : { value :"toto"}. The page behind will receive it in the "onWebLayerDismissed" event (see below).

This can be called from both main and weblayer webviews.

### cobalt.webLayer.sendToBack()

this method moves the current weblayer to the background, just behind the main webview.

This can be called from both main and weblayer webviews.

### cobalt.webLayer.bringToFront()

this method moves the current weblayer to the forground, on top of the main webview.

This can be called from both main and weblayer webviews.

### Examples 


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

### Events sent to the main webview

#### cobalt:onWebLayerDismissed

An event "cobalt:onWebLayerDismissed" is fired on the page that was below the webLayer when a webLayer is dismissed.
This event receives two args :
* **page** : the filename that was loaded into the webLayer. "myLayer.html" for example.
* **data** : the data object that was set when calling _cobalt.webLayer('dismiss',data)_ in the webLayer.

Example :

    cobalt.init({
        debug: true,
        events : {
            "onWebLayerDismissed" : function( weblayer ){
                cobalt.toast( 'webLayer' + weblayer.page + 'closed' );
                if ( weblayer.data ){
                    cobalt.toast( 'webLayer result is ' + JSON.stringify( weblayer.data ) );
                }
            }
        }
    });


#### cobalt:onWebLayerLoading

While the weblayer is loading


#### cobalt:onWebLayerLoaded

Once the weblayer is loaded

#### cobalt:onWebLayerLoadFailed

If loading the weblayer failed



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

## What about nativeBars ?

nativeBars are shared between the main webview and the weblayer webview. Both can set and change it, but touch events on buttons will always be sent to the main webview.