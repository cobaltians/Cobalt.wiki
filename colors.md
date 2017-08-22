# Cobalt Colors

## Where can I use them ?

Cobalt Colors can be used in :

* [cobalt.conf](cobalt.conf) for webview backgrounds
* [nativeBars](nativeBars) for bars and icon colors or background

## What color format can I use ?

Supported formats are : `(#)RGB` or `(#)RRGGBB(AA)`.

Valid exemples : `#FF00BB`, `00FFEE`, `#666`, `1A3`, `#FF00BBAA` , `FF00BBAA`

`AA` represents the opacity of the color. Maximum opacity (`FF`) is opaque. `00` is transparent.


## Can I use the Cobalt Colors formating functions in my native plugins ?

Yes of course. Methods are `Cobalt.parseColor(String)` on Android and `[Cobalt colorFromHexString:(NSString *)]` on iOS.