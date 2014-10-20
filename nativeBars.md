> Warning, this page talks about an in-developement feature. available in Cobalt 0.2.7-dev only

Cobalt offers, since version 0.2.7, a....




    {
        "controllers": {
            "default": {
                "ios": "SimpleController",
                "android": "fr.cobaltians.cobaltcatalog.activities.SimpleHybridActivity",
                "pullToRefresh": true,
                "infiniteScroll": true,
                "bars": {
                    "visible": {
                        top : true,
                        bottom : false,
                    },
                    "backgroundColor": "#RRGGBB",
                    "androidIcon": "com.example.app:icon",
                    // "androidTheme": "light/dark", // When we will support system icons ;)
                    "title": "page title",
                    "actions": [
                        {
                            "androidIcon": "com.example.app:icon",
                            "iosIcon": "img.png",
                            "name": "myIcon",
                            "title": "titre",
                            "visible": true/false,
                            "iosPosition": "topLeft/topRight/bottomLeft/bottomRight",
                            "androidPosition": "overflow/top/bottom"
                        }                        
                    ]
                }
            }
        },
        "plugins": {
            "location": {
                "ios": "CobaltLocationPlugin",
                "android": "fr.haploid.LocationPlugin.LocationPlugin"
            }
        }
    }



##Calls from javascript

cobalt.nativeBars.setVisibility()

change bar visibility

    { type : "ui", control : "bars", data : { action : "setVisibility", visibility : {
                        top : true,
                        bottom : false,
                    }}}


cobalt.nativeBars.showButton('name')

    { type : "ui", control : "bars", data : { action : "show", button : "myIconName" }}

cobalt.nativeBars.hideButton('name')

    { type : "ui", control : "bars", data : { action : "hide", button : "myIconName" }}

cobalt.nativeBars.setTexts({ title : "my new title", myIconName : "my new icon text"})

    { type : "ui", control : "bars", data : { action : "setTexts", texts : { title: "my new title", myIconName : "my new icon text" } }}



##Calls from the native side

When a bar item is tapped, web is notified with this kind of event :

    { type : "ui", control : "bars", data : { action : "buttonPressed", button : "myIconName" }}

And here is how web is catching them :

cobalt.nativeBars.onBarButtonPressed(handlers)

exemple :

    cobalt.nativeBars.onBarButtonPressed({
        "add":function(){
            //called when button with name "add" is pressed
        }
    });

You can also add them in the init method like this :

    cobalt.init({
        debug:true,
        
        onBarButtonPressed : {
            "add":function(){
                //called when button with name "add" is pressed
            }
        }
    });
