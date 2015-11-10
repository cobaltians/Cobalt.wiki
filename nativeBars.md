# Cobalt nativeBars

## what is this ?

nativeBars is the ability to define top bar and bottom bar of your views without coding anything on the native side.

There is lots of options like bar colors, badges, icon positions and you can also use font icons.

If you are on the rush or if you don't know how to code for Android or iOS, that's for you. :)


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
                "color" : "#FF69B4",
                "iosPosition": "topRight",
                "androidPosition": "top"
            }
        ]
    }
    cobalt.navigate.push({ page : "next.html", controller : "whatever", bars : myBars });
    
In this exemple, the next page will have a top bar with a font-awesome heart icon on the right.


## Setting bars in cobalt.conf

Or, you can also configure bars in the cobalt.conf file. Here is the same exemple :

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
| **actions**  | Array | `undefined` | An array of action icons and text as described in the table below. |



### Action items properties

| property | type | default value | description |
| -------- | ---- | ------------- | ----------- |
| name  | String |  **that property is mandatory** | The name of the action. An identifier that will be sent back to the web when the action is tapped by the user. |
| title  | String | **that property is mandatory** | Used for accessibility |
| iosPosition  | String | **that property is mandatory** | It can be `topLeft`, `topRight`, `bottom`. OS is stacking them in the order you gave them. See "action count limits" below for more informations. |
| androidPosition  | String | **that property is mandatory** | It can be `top`, `bottom` or `overflow`. OS is stacking them in the order you gave them. See "action count limits" below for more informations.  |
| icon  | String | `undefined` | The font icon you want to use. See below how to use font icons. |
| androidIcon  | String | `undefined` | The Android icon ressource to use. For example `"icon"` or `"com.example.app:icon"`. |
| iosIcon  | String | `undefined` | The iOS icon to use. For example `"img.png"`. |
| color  | String | Same as bar color | The  hex color code of the icon or text. |                         
| visible  | Boolean | `true` | The button default visibility |
| enabled  | Boolean | `true ` | Enable or disable the button. Disabled button is slightly transparent and does not fire any event when tapped. |
| badge  | String | `undefined` | An optionnal red badge on the icon to set a number of unread messages or anything else. Keep it small, for big numbers set something like "100+". If you want to set it after page load, it must have been inited with at least an empty string (`badge : ""`).  |

### actions groups

Sometimes, you will have to show two or more actions with an insecable space between them, like this:

<img src="pictures/bar_icon_and_label.png" alt="Drawing" style="width: 70px;"/>

In this case, you will have to define a `group`. A `group` is a set of actions. Like actions, you will need to define its position with `androidPosition` and `iosPosition`. Obviously, you don't need to define position for any action in the group. These values will be ignored if specified.

So if you want to define a group for these two actions, write this :

```
actions:[
    { 
        iosPosition : 'topRight', 
        androidPosition : 'top', 
        actions : [
            {title : 'comments', name : 'comments', icon : 'comments'},
            {title : '211', name : 'commentsCount'}
        ]
    }
]

```


### Colors 

Supported formats are : `(#)RGB` or `(#)RRGGBB(AA)`.

Valid exemples : `#FF00BB`, `00FFEE`, `#666`, `1A3`, `#FF00BBAA` , `FF00BBAA`

`AA` represents the opacity of the color. Maximum opacity (`FF`) is opaque. `00` is transparent.

### Icons priority

* If `androidIcon` or `iosIcon` are set, `icon` will be ignored.
* If no platform icon (`androidIcon`, `iosIcon`) and no `icon` are set, `title` is used as a label button.


### Action count limit and Android overflow menu

On Android, there is room for 3 or 4 icons in the top bar. It depends on the device. When there is no more room in the top bar, Android adds an overflow dropdown menu and put your actions in it. The icons in this menu are dropped, it can only contains text entries. 

With Cobalt nativeBars you can decide which action will be in the overlow menu and which won't. But if the OS decides that there is no more room in the bar, your icon will be in the overflow menu, no matter what.

An icon priority depends of its order in the actions array. 

On iOS, overflow menu is not coded in Cobalt. There is no hard-coded limit of the icon count. You are responsible and you decide. Apple advice is that you should limit to 2 icons per side on the top bar and 5 icons in the bottom bar.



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
    

### Existing custom fonts

We already worked on some fonts to add the to Cobalt. You can find a list of them here :

* Cobalt [Fonts-list](fonts-list)


### How to create your custom font

**On iOS**, your custom font must inherit from `CobaltFont` and implement functions `setIcon(iconName)` and return a UIView that will be inserted in the UIButton.

**On Android**, TODO blablabla.

Then, you must add your font class to the project. TODO


##Calls from javascript

You can change things once the page has been shown. hide or show button, change icons, colors and texts.

###cobalt.nativeBars.setBarsVisible({ top : true, bottom: false})

Change bar visibility. Both bars are hidden by default. You can change one bar visibility or both at the same time.

exemple :

    cobalt.nativeBars.setBarsVisible({ top : true, bottom: true})

<!--
    { type : "ui", control : "bars", data : { action : "setBarsVisible", visible : {
                        top : true,
                        bottom : false,
                    }}}
-->

###cobalt.nativeBars.setBarContent(content)

Set one of the property of the bar. You can only change `backgroundColor`, `color`,`androidIcon`, `androidNavigationIcon` and `title`.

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

###cobalt.nativeBars.setActionVisible(name,visible)

Set a specified action visible or not.

* name (String) : The action name.
* visible (Boolean) : The new visible value.

Exemple :

    cobalt.nativeBars.setActionVisible("myAction", false);


<!--
    { type : "ui", control : "bars", data : { action : "setActionVisible", name : name, visible : visible }}
-->

###cobalt.nativeBars.setActionEnabled(name,enabled)

Set a specified action enabled or not.

* name (String) : The action name.
* label (Boolean) : The new enabled value.

Exemple :

    cobalt.nativeBars.setActionVisible("myAction", false);

<!--
    { type : "ui", control : "bars", data : { action : "setActionVisible", name : name, enabled : enabled }}
-->


###cobalt.nativeBars.setActionBadge(name,badge)

Set a specified action label text. 

* name (String) : The action name.
* badge (String) : The new action badge.

**warning** : badge must have been specified (at least with `""`) on bar creation.

Exemple :

    cobalt.nativeBars.setActionBadge('myAction', '100+');
    
<!--
    { type : "ui", control : "bars", data : { action : "setActionBadge", name : name, badge : badge }}
-->

###cobalt.nativeBars.setActionContent(name,content)


Set one of the property of an action. You can only change `androidIcon`, `iosIcon` `icon`, `color`, and `title`.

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

###cobalt.nativeBars.setBars(barsObject)

Set or reset the whole bars configuration. You should avoid this function as much as possible because it redraws the whole bars and may cause the top or bottom bars to blink when refreshed. If you just need to change a color or a text, use previous functions.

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





##Event from the native side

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

<!--
TODO
### In the init method

You can also add them in the init method like this :

    cobalt.init({
        debug:true,
        
        onBarActionPressed : {
            "add":function(){
                //called when action with name "add" is pressed
            }
        }
    });
-->
