# statusBars 

## what is this ?



## Setting bars on navigation calls.

You can set the status bar visibility straight from the [cobalt.conf](cobalt.conf)

Quick exemple :

    statusBar : {
        visible : true,
        lightText : true
    }
    

### statusBar properties

| property | type | default value | description |
| -------- | ---- | ------------- | ----------- |
| visible  | Boolean | `true` | status bar visibility |
| lightText  | Boolean | `false` on iOS. `true` on Android | text color can be dark or light. |

## status bar color

On android status bar color is black by default. It will automatically be **darker** than the color you specified in [native bars](nativeBars) or than the color you specified as `backgroundColor`  for your controller in [cobalt.conf](cobalt.conf). You can still change this color manually in your native app android styles by setting the `[COMPLETE THIS]` style.

On iOS status bar color is light by default (TRANSPARENT??). Its background color will be **the same** as the color you specified in [native bars](nativeBars) or the one you specified in [cobalt.conf](cobalt.conf). 

