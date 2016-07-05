# statusBars 

## what is this ?



## Setting bars on navigation calls.

You can set the status bar visibility straight from the [cobalt.conf](cobalt.conf)

Quick exemple :

    statusBar : {
        visible : true,
        iosLightText : true,
        androidBackgroundColor : '#008FD6'
    }
    

### statusBar properties

| property | type | default value | description |
| -------- | ---- | ------------- | ----------- |
| visible  | Boolean | `true` | status bar visibility |
| iosLightText  | Boolean | `false` | iOS text color can be dark or light. default is dark. |
| androidBackgroundColor  | String | App default | The hex color code of the background color of status bar. |


### Colors 

See supported colors at [Cobalt Colors](colors) page.


