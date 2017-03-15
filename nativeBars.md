# Cobalt nativeBars 

## what is this ?

nativeBars is the ability to define top bar and bottom bar of your views without coding anything on the native side.

There is lots of options like bar colors, badges, icon positions and you can also use font icons.

If you are on the rush or if you don't know how to code for Android or iOS, that's for you. :)

![](pictures/nativeBars.png)


## Setting bars on navigation calls.

You can send native bars as described bellow in every navigation calls that create a view : push, modal and replace.

Quick exemple :

    var myBars = {
        "visible": { "top" : true },
        "title": "page title",                    
        "actions": [
            {
                "name": "love",
                "icon" : "fa fa-heart",
                "title" : "Love love",
                "backgroundColor": "#FF4444",
                "color": "FFF",
                "iosPosition": "topRight",
                "androidPosition": "top"
            }
        ]
    }
    cobalt.navigate.push({ page : "next.html", controller : "whatever", bars : myBars });
    
In this exemple, the next page will have a top bar with a font-awesome heart icon on the right.


## Setting bars in cobalt.conf

You can also configure bars in the cobalt.conf file. Here is the same exemple :

    {
        "controllers": {
            "default": {
                "ios": "SimpleController",
                "android": "fr.cobaltians.cobaltcatalog.activities.SimpleHybridActivity",
                "bars": {
                    "visible": {
                        "top" : true
                    },
                    "title": "page title",
                    "backgroundColor": "#FF4444",
                    "color": "FFF",                 
                    "actions": [
                        {
                            "name": "love",
                            "icon" : "fa fa-heart",
                            "color" : "#FF69B4",
                            "iosPosition": "topRight",
                            "androidPosition": "top"
                        }
                    ]
                }
            }
        }        
    }

In this exemple, the default controller will have a top bar with a font-awesome heart icon on the right.


## Available bars and actions properties

### Bars properties

| property | type | default value | description |
| -------- | ---- | ------------- | ----------- |
| visible  | JSON | `{ top : true, bottom : false }` | Bars visibility |
| backgroundColor  | String | App default | The hex color code of the background color of both bars. |
| color  | String | App default | The hex color code of the text of titles and font icons. |
| title  | String | `""` (empty string) | The title of the current page. Appears in the top bar |
| androidIcon  | String | App default | The icon to show on the left of the bar. If a androidNavigationIncon is defined, the icon is shown just at the right of it. It can be something like `"icon"`, `"com.example.app:icon"` or `"fa fa-heart"` with custom font icons (see below).  |
| androidNavigationIcon  | JSON | { enabled : true, icon : *appDefault* } | The icon of the UP carret to show on the left of the bar. `icon` can be something like `"icon"`, `"com.example.app:icon"` or `"fa fa-heart"` with custom font icons (see below).  |
| actions  | Array | `undefined` | An array of action icons and text as described in the table below. |



### Action items properties

Bars `actions` property is an array of objects. Here is the properties you can use in each of them.

| property | type | default value | description |
| -------- | ---- | ------------- | ----------- |
| name  | String |  **this property is mandatory** | The name of the action. An identifier that will be sent back to the web when the action is tapped by the user. |
| title  | String | **this property is mandatory** | Used for accessibility |
| iosPosition  | String | **this property is mandatory** | It can be `topLeft`, `topRight`, `bottom`. OS is stacking them in the order you gave them. See "action count limits" below for more informations. |
| androidPosition  | String | **this property is mandatory** | It can be `top`, `bottom` or `overflow`. OS is stacking them in the order you gave them. See "action count limits" below for more informations.  |
| icon  | String | `undefined` | The font icon you want to use. See below how to use font icons. |
| androidIcon  | String | `undefined` | The Android icon ressource to use. For example `"icon"` or `"com.example.app:icon"`. |
| iosIcon  | String | `undefined` | The iOS icon to use. For example `"img.png"`. |
| color  | String | Same as bar color | The  hex color code of the icon or text. |                         
| visible  | Boolean | `true` | The button default visibility |
| enabled  | Boolean | `true ` | Enable or disable the button. Disabled button is slightly transparent and does not fire any event when tapped. |
| badge  | String | `undefined` | An optionnal red badge on the icon to set a number of unread messages or anything else. Keep it small, for big numbers set something like "100+". If you want to set it after page load, it must have been inited with at least an empty string (`badge : ""`).  |

### Colors 

Supported formats are : `(#)RGB` or `(#)RRGGBB(AA)`.

Valid exemples : `#FF00BB`, `00FFEE`, `#666`, `1A3`, `#FF00BBAA` , `FF00BBAA`

`AA` represents the opacity of the color. Maximum opacity (`FF`) is opaque. `00` is transparent.


### Icons priority

* If `androidIcon` or `iosIcon` are set, `icon` will be ignored.
* If no platform icon (`androidIcon`, `iosIcon`) and no `icon` are set, `title` is used as a label button.

### Icon tints

If you use a regular asset for your icons using `androidIcon` and `iosIcon` you can change its tint with the `color` attribute. Image should be white or black for better results. There is a sample in the Catalog app.

![](pictures/nativeBarsTint.png)

### Action count limit and Android overflow menu

On Android, there is room for 3 or 4 icons in the top bar. It depends on the device. When there is no more room in the top bar, Android adds an overflow dropdown menu and put your actions in it. The icons in this menu are ignored, it can only contains text entries. 

With Cobalt nativeBars you can decide which action will be in the overlow menu and which won't. But if the OS decides that there is no more room in the bar, your icon will be in the overflow menu, no matter what.

An icon priority depends of its order in the actions array. 

On iOS, overflow menu is not coded in Cobalt. There is no hard-coded limit of the icon count. You are responsible and you decide. Apple advice is that you should limit to 2 icons per side on the top bar and 5 icons in the bottom bar.

## Changing and setting bars from JavaScript

You can set bars on page load, hide or show button, change icons, colors and texts directly from JavaScript.

### cobalt.nativeBars.setBarsVisible({ top : true, bottom: false})

Change bar visibility. You can change one bar visibility or both at the same time.

exemple :

    cobalt.nativeBars.setBarsVisible({ top : true, bottom: true})

<!--
    { type : "ui", control : "bars", data : { action : "setBarsVisible", visible : {
                        top : true,
                        bottom : false,
                    }}}
-->

### cobalt.nativeBars.setBarContent(content)

Change one of the property of the bar. You can only change `backgroundColor`, `color`,`androidIcon`, `androidNavigationIcon` and `title`.

Exemple :

    cobalt.nativeBars.setBarContent({
        "backgroundColor": "#FF69B4",
        "color" : "#FFFFFF",
        "androidIcon": "fa fa-heart",
        "title": "page title"
    });

<!--
    { type : "ui", control : "bars", data : { action : "setBarContent", content : content }}
-->

### cobalt.nativeBars.setActionVisible(name,visible)

Change a specified action visibility.

* name (String) : The action name.
* visible (Boolean) : The new visible value.

Exemple :

    cobalt.nativeBars.setActionVisible("myAction", false);


<!--
    { type : "ui", control : "bars", data : { action : "setActionVisible", name : name, visible : visible }}
-->

### cobalt.nativeBars.setActionEnabled(name,enabled)

Disable or enable a specified action.

* name (String) : The action name.
* enabled (Boolean) : The new enabled value.

Exemple :

    cobalt.nativeBars.setActionEnabled("myAction", false);

<!--
    { type : "ui", control : "bars", data : { action : "setActionEnabled", name : name, enabled : enabled }}
-->


### cobalt.nativeBars.setActionBadge(name,badge)

Change the badge value of an action. A badge is a red number in the top-right corner of the icon. 

* name (String) : The action name.
* badge (String) : The new action badge. If badge value is empty string, the red badge is hidden.

**warning** : You can only change a badge value on an action that previously had a badge value (at least `""`) at bar creation time (cobalt.conf or setBars).


Exemple :

    cobalt.nativeBars.setActionBadge('myAction', '100+');
    
<!--
    { type : "ui", control : "bars", data : { action : "setActionBadge", name : name, badge : badge }}
-->

### cobalt.nativeBars.setActionContent(name,content)


Change one of the properties of an action. You can only change `androidIcon`, `iosIcon` `icon`, `color`, and `title`.

* name (String) : The action name.
* content (JSON) : An object of properties to set.

Exemple :

    cobalt.nativeBars.setActionContent('myAction',{
        "icon": "fa fa-heart",
        "color" : "#FF6600",
        "title": "new action title"
    }


<!--
    { type : "ui", control : "bars", data : { action : "setActionContent", name : name, content : content }}
-->

### cobalt.nativeBars.setBars(barsObject)

Set or reset the whole bars configuration. Be conscious that this method redraws the whole bars and may cause the top or bottom bars to blink when refreshed. If you just need to change a color or a text, use previous methods.

Exemple :

    cobalt.nativeBars.setBars({
      "visible": {
        "top" : true
      },
      "title": "page title",
      "actions": [
        {
          "name": "love",
          "icon" : "fa fa-heart",
          "color" : "#FF69B4",
          "iosPosition": "topRight",
          "androidPosition": "top"
        }
      ]
    });


<!--
    { type : "ui", control : "bars", data : { action : "setBars", bars : barsObject }}
-->



## Catching bars events in JavaScript

When an action is tapped, the web side is notified. Here is how to catch this event :

### With cobalt.nativeBars.setEventListener(handler)

exemple :

    cobalt.nativeBars.setEventListener(function(itemName,event){
        switch (itemName){
            case "add":
            //called when action with name "add" is pressed
            break;
        }
    });
    
    
The only event catched at the moment is `actionPressed` which occurs when the user is tapping an item.

The Android UP button is a special case : You can catch it with a  `androidUp` case.
 
   
<!--
received data is :

    { type : "ui", control : "bars", data : { action : "actionPressed", name : "myAction" }}
--> 

### To debug in the browser

Once your handler is set you can use this to test you clicks on an item : 

```
cobalt.nativeBars.handler('create'); // to simulate a click on the item named "create"
```

## Custom fonts

You can use icon fonts in your native bars with the `icon` property of an action. For this, you must define in cobalt.conf the fonts that your app may use as icons.

In the example below, we define FontAwesome as a custom font. The `fa` key will be used to match the icon to the corresponding font. `fa fa-heart` will try to display the `fa-heart` glyph of the font `fa`.


    {
        "fonts" : {
            "fa" : {
                "ios" : "FontAwesome",
                "android" : "org.cobaltians.fonts.FontAwesome"
            }    
        }
    }
    

### Existing custom fonts

We already worked on some fonts and added them to Cobalt. You can find a list of them here :

* Cobalt [Fonts-list](Fonts-list)


### How to create your custom font

The best way is to use a tool like [Fontastic](http://fontastic.me/) or [Icomoon.io](https://icomoon.io/) to generate your font.

Once you have it, use our script [here](https://github.com/Cobaltians-Fonts/fontToCobalt) to generate an Android and iOS package for your new cobalt font. If you put it in a public repository, tell us, we will add it to the Cobalt [Fonts-list](Fonts-list).

If you want to use your own pre-existing TTF font, have a look on the other font packages from [Cobaltians-Fonts](https://github.com/Cobaltians-Fonts). A Cobalt font package is quite simple to create.

