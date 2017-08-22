# Debugging on device

When you create an hybrid app, you probably won't test every line of code on a real device. Cobalt has a [debugging-in-the-browser mode](Debugging-in-the-browser) that you should use for faster development of the web side of your app.

But sometimes you need to track down what happens on real devices. There is multiple tools for this purpose.

## cobalt.log is the new console.log

The usual `console.log` command that you use on web sites does not work on every devices in an embedded webview.

So we created `cobalt.log`.

This function take one or many parameters and log them in the native IDE console. Arguments are concatened on a single line and JSON.stringifyed if they are not strings

It is only executed if `cobalt.debug` has been set in `cobalt.init` function to avoid unneaded works for production builds. 

If you [debug your app in your browser](Debugging-in-the-browser) this is forwarded to `console.log` so you can use this everywhere.

A few examples :

```
cobalt.log('Hello') // will log 'Hello'
cobalt.log({foo : "bar"}}) // will log '{"foo" : "bar"}'
cobalt.log('Hello', {foo : "bar"}}) // will log 'Hello {"foo" : "bar"}'
```

### A small performances warning

You should disable `cobalt.debug` for production because each `cobalt.log` is a call to the native side. On mobile, every little thing counts. Use it wisely.


<!--
## Under the Hood

This is the message sent to native side for logging

    {
        "type": "log", 
        "value": "myMessage"
    }

-->

### For hard times, there is more

There is also a **debugInDiv** boolean to track down more things. Read more about it in [cobalt.init](cobalt.init).

## Advanced debugging on devices

You can deploy your app on your devices and use the full-featured developer tools from Chrome (for Android) and Safari (for iOS) to debug your webviews, add breakpoints and run performance analysis.

**On Android**, once your device is in developer mode and your app started, you can inspect your opened WebViews by opening a new Chrome tab with this url: `chrome://inspect/#devices`.

Then, select the page of your app you want to debug and go ahead fix this shit out of here ;) Even if you have navigated through multiple pages in your app, you will be able to debug every WebView in the current history stack.

**On iOS**, enable the develop menu on Safari on your Mac and enable the Web inspector on your device.

Then, select the page in the "Develop -> Device -> myPage.html" menu of Safari.
