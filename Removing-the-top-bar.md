If you want to remove the top bar from your view, you dont have to write native code anymore.

Change the bars with the Cobalt [nativeBars](nativeBars) feature straight from the [cobalt.conf](cobalt.conf) file.

Sample configuration bellow.

```
{
    "controllers": {
        "default": {
            "ios": "ViewController",
            "android": ".activities.MainActivity",
            "pullToRefresh": true,
            "bars":{
                "visible" : {
                    "top": false
                }
            }
        }
    }
}
```