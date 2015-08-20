# Native Bars are coming !

## and that's great

### Oh yeah.




    {
        "controllers": {
            "default": {
                "ios": "SimpleController",
                "android": "fr.cobaltians.cobaltcatalog.activities.SimpleHybridActivity",
                "pullToRefresh": true,
                "infiniteScroll": true,
                "bars": {
                    "visible": {
                        "top" : true,
                        "bottom" : false,
                    },
                    "backgroundColor": "#RRGGBB",
                    "color" : "#RRGGBB",
                    "androidIcon": "com.example.app:icon",
                    "title": "page title",                    
                    "actions": [
                        {
                            "name": "myAction", // an identifier
                            
                            //action content
                            "androidIcon": "com.example.app:icon",
                            "iosIcon": "img.png",
                            "icon" : "fa fa-heart", //for custom fonts
                            "color" : "#RRGGBB",
                            "title": "titre", //accessibility & android overflow                       

                            "visible": true/false,
                            "enabled" : true/false
                            "badge" : "42" // or "" or undefined
                            "label" : "myLabel" // or "" or undefined

                            "iosPosition": "topLeft/topRight/bottomLeft/bottomRight",
                            "androidPosition": "overflow/top/bottom"
                        }                        
                    ]
                }
            }
        }        
    }


* colors and background colors : supported formats : (#)RGB, (#)RRGGBB(AA)
* icon content = platformIcon or icon, or title

## Custom fonts

You can use custom fonts in your native bars with the `icon` property of an action. For this, you must define the fonts you will use as icons.

In the example below, we define FontAwesome as a custom font. The `fa` key will be used to match the icon to the corresponding font. `fa xx-heart` will try to display the `xx-heart` icon of the font `fa`.


    {
        "fonts" : {
            "fa" : {
                "ios" : "FontAwesome",
                "android" : "com.myCompany.myApp.fonts.FontAwesome"
            }    
        }
    }
    

### How to create your custom font

**On iOS**, your custom font must inherit from `CobaltBarFont` and implement functions `setIcon(iconName)` and return a UIView that will be inserted in the UIButton.

**On Android**, TODO blablabla.

### Existing custom fonts

We already worked on some fonts to add the to Cobalt. You can find a list of them here :

* Cobalt [Fonts-list](fonts-list)


You must add your font class to the project


##Calls from javascript

###cobalt.nativeBars.setBarsVisible({ top : true, bottom: false})

change bar visibility

<!--
    { type : "ui", control : "bars", data : { action : "setBarsVisible", visibility : {
                        top : true,
                        bottom : false,
                    }}}
-->

###cobalt.nativeBars.setBarsContent(content)

content :

    {
        "backgroundColor": "#RRGGBB",
        "color" : "#RRGGBB",
        "androidIcon": "com.example.app:icon",
        "title": "page title",  
    }

<!--
    { type : "ui", control : "bars", data : { action : "setBarsContent", content : content }}
-->

###cobalt.nativeBars.setActionVisible(name,visible)

<!--
    { type : "ui", control : "bars", data : { action : "setActionVisible", name : name, visible : visible }}
-->

###cobalt.nativeBars.setActionEnabled(name,enabled)

<!--
    { type : "ui", control : "bars", data : { action : "setActionVisible", name : name, enabled : enabled }}
-->


###cobalt.nativeBars.setActionLabel(name,label)

<!--
    { type : "ui", control : "bars", data : { action : "setActionLabel", name : name, label : label }}
-->

###cobalt.nativeBars.setActionBadge(name,badge)

<!--
    { type : "ui", control : "bars", data : { action : "setActionBadge", name : name, badge : badge }}
-->

###cobalt.nativeBars.setActionContent(name,content)

content may contain this list of options :

    {
        "androidIcon": "com.example.app:icon",
        "iosIcon": "img.png",
        "icon" : "fa fa-heart", //for custom fonts
        "color" : "#RRGGBB",
        "title": "titre", //accessibility & android
    }


<!--
    { type : "ui", control : "bars", data : { action : "setActionBadge", name : name, content : content }}
-->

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
