TODO

## Using Web layers from the Web side

TODO

An event "onWebLayerDismissed" is fired on the page that was below the webLayer when a webLayer is dismissed.
This event receive two args :
* **page** : the filename that was loaded into the webLayer. "myLayer.html" for example.
* **data** : the data object that was set when calling _cobalt.webLayer('dismiss',data)_ in the webLayer.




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