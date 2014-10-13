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

cobalt.nativeBars.show()

    { type : "ui", control : "bars", data : { action : "show" }}

cobalt.nativeBars.hide()

    { type : "ui", control : "bars", data : { action : "hide" }}


cobalt.nativeBars.showButton('name')

    { type : "ui", control : "bars", data : { action : "show", button : "myIconName" }}

cobalt.nativeBars.hideButton('name')

    { type : "ui", control : "bars", data : { action : "hide", button : "myIconName" }}

cobalt.nativeBars.setTexts({ title : "my new title", myIconName : "my new icon text"})

    { type : "ui", control : "bars", data : { action : "setTexts", texts : { title: "my new title", myIconName : "my new icon text" } }}



##Calls from the native side

Sur un click sur un item de la barre native, le web reçoit du natif :

    { type : "ui", control : "bars", data : { action : "buttonPressed", button : "myIconName" }}

Le web défini ses handlers comme ça :

cobalt.nativeBars.onBarButtonPressed(handlers)

exemple :

    cobalt.nativeBars.onBarButtonPressed({
        "add":function(){
            //called when button with name "add" is pressed
        }
    });