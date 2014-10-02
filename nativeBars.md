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
                    "display": "true/false",
                    "color": "#RRGGBB",
                    "androidIcon": "icon.png",
                    "androidTheme": "light/dark",
                    "title": "page title",
                    "actions": [
                        {
                            "icon": "img.png",
                            "name": "myIcon",
                            "title": "titre",
                            "status": "visible/hidden",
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



##functions available from javascript

cobalt.nativeBars.show()

    { type : "nativeBars", name : "" }

cobalt.nativeBars.hide()


TO BE COMPLETED