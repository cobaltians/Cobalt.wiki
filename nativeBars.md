> Warning, this page talks about an in-developement feature. available in Cobalt 0.2.7-dev only

Cobalt offers, since version 0.2.7, blablabla....




    {
        "controllers": {
            "default": {
                "ios": "SimpleController",
                "android": "fr.cobaltians.cobaltcatalog.activities.SimpleHybridActivity",
                "pullToRefresh": true,
                "infiniteScroll": true,
                "bars": {
                    "visible": true/false,
                    "backgroundColor": "#RRGGBB",
                    "androidIcon": "icon.png",
                    "androidTheme": "light/dark",
                    "title": "page title",
                    "actions": [
                        {
                            "icon": "img.png",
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

cobalt.nativeBars.show()

    { type : "bars", action : "show" }

cobalt.nativeBars.hide()

    { type : "bars", action : "hide" }


cobalt.nativeBars.showButton('name')

    { type : "bars", action : "show", button : "myIconName" }

cobalt.nativeBars.hideButton('name')

    { type : "bars", action : "hide", button : "myIconName" }


##Calls from the native side

cobalt.nativeBars.onBarButtonPressed(handlers)

le web reçoit du natif :

    { type : "bars", event : "buttonPressed", button : "myIconName" }

exemple :

    cobalt.nativeBars.onBarButtonPressed({
        "add":function(){
            //called when button with name "add" is pressed
        }
    });