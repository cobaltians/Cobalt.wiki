Ajax is working great on every platform.

In most of the case, just use your regular $.ajax() stuff, or the other method used in your favourite javascript framework and it will work as if it was on your browser.

**but**, there is a "but"...

## Android security tip

Add a permission in your manifest.xml :
```
<uses-permission android:name="android.permission.INTERNET" />
```
On Android, there is a domain whitelist to avoid webviews to do cross-domain ajax without your permission; more precisely without the app permission.

In Cobalt, we used a wildcard and all the scripts of your Cobalt webviews can cross-domain as they want. We will provide a way to customise this later, [I promise](https://github.com/cobaltians/cobalt/issues/2).

## BlackBerry 10 hack

**BlackBerry10 webviews don't allow cross-domain AJAX. At All.** And there is no whitelist system yet. That's a shame.

But on the native side, using javascript, we **can** do cross-domain ajax without any problem. Where is the logic here? I don't know.

So we've built a bridge and used Cobalt to bind jQuery style ajax calls ($.ajax) to a native one and fetched the result, and sent back the result to the javascript.

This should be totally transparent for the user but we may have forgotten special cases if you do some weird ajax stuff in your app (adding headers, cheating with HTTP, etc).

Most of the common usage of $.ajax are handled : Ajax success and error, type POST and GET, json results... 

$.ajax timeout option, for example, has not been tested.

And finally, if you don't use $.ajax but another method for XMLHTTPRequest, you will definitively have troubles on BlackBerry10. Drop us a line if you are stuck with this.
