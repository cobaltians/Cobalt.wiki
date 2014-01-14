TODO

## Show a native alert from the Web side

TODO

Examples

    cobalt.alert("Texte");
    cobalt.alert("Title", "Texte", ["Ok"], { callback:function(data){ cobalt.log('popup dismissed' +data.index) }});
    cobalt.alert("Title", "Texte", ["Ok"], { callback:"app.popupDismissed", cancelable : true });


## Under the hood

This is the message sent to native side to show an alert.

    {
        type: "ui",
        control: "alert",
        data: {
            title: "myTitle",
            message: "myMessage",
            buttons: [
                "myFirstButtonText",
                "mySecondOptionalButtonText",
                ...
            ],
            cancelable: true | false
        },
        callback: "myOptionalCallback"
    }
