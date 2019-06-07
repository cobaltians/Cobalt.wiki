You may need to know if you are on Android or iOS. The `cobalt.platform` Javascript object contains some useful properties which can help you with this.

## Properties

### `cobalt.platform.isAndroid`

This boolean property equals `true` if the application is running on an Android device.

### `cobalt.platform.isIOS`

Just like the previous one, this property equals `true` on iOS devices.

### `cobalt.platform.name`

This string contains either `"iOS"` or `"Android"`, depending on the platform the application is running on.

All these properties are hard coded and do not trigger any native call, so you can call them as much as you want without degrading performances.

## Use cases

Typically, add a "android" or "ios" CSS class via Javascript to your `body` on page load. You can then create specific styles for each platforms.

## Need more?

The [AppInfos plugin](https://github.com/cobaltians/plugins/tree/master/AppInfos) can give you more informations about the operating system, but induces the overhead of a native call.
