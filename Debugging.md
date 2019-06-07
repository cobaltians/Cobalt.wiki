


# Debugging in the browser

When you work on hybrid apps, you probably won't test every line of code on a real device. 
Most of your Cobalt apps can be debugged straight from your browser.

#### Use a webserver if you need asynchronous HTTP calls

Cobalt pages can be loaded directly in your browser except if they contain some ajax calls because of crossdomain issues.
If your app uses Ajax, use a web server serve and preview your local files.

#### Testing messages reception

Let say you subscribed to a cobalt message in your web page and you want to test it.

    cobalt.init();
    cobalt.subscribe("helloChannel", function( message ){
      cobalt.log('received message =', message)
    });

To test it, just publish to the channel in the javascript console

     cobalt.publish("helloChannel", {some : "values" })


#### Navigation

Navigation is disabled in the browser. You have to open the file in another browser tab to mimic the page push.
But if you press the 'alt' key of your keyboard while doing a cobalt.navigate command, we try to open or close the page in your browser. 
Give it a try, you may need to disable popup blocking to make it work.

#### Alerts

Alerts are shown in a rought window.prompt. This will help you check if your callbacks are ok. Reply with your choice index.

#### Some things won't work

All cobalt page lifecycle messages (cobalt:onPageShown, cobalt:onAppStarted, etc) are not simulated. 
You have to fire them yourself to try your handlers.

     cobalt.publish("cobalt:onPageShown", {some : "values" })


# Displaying logs in Android/iOS IDE


When you need to track down what happens on real devices, first step is probably to use `cobalt.log`

When using `cobalt.log()` in your javascript file, everything will be logged in the AndroidStudio or XCode IDE console. They will be sent to console.log if you test in your browser, for convenience. 

Arguments are concatened on a single line and JSON.stringifyed if they are not strings

A few examples :

```
cobalt.log('Hello') // will log 'Hello'
cobalt.log({foo : "bar"}}) // will log '{"foo" : "bar"}'
cobalt.log('Hello', {foo : "bar"}}) // will log 'Hello {"foo" : "bar"}'
```

Tip : You can filter cobalt logs by searching for "Cobalt" in the IDE log tab.


**Performance warning about logs:**

You should disable `cobalt.debug` for production because each `cobalt.log` is a call to the native side. On mobile, every little thing counts. Use it wisely.

```
cobalt.init({ debug: false});
```


# Debugging webviews on devices

You can deploy your app on your devices and use the developer tools from Chrome (for Android) and Safari (for iOS) to debug your webviews on your device. You can even add breakpoints and run performance analysis.

**On Android**, once your device is in developer mode and your app started, you can inspect your opened WebViews by opening a new Chrome tab with this url: `chrome://inspect/#devices`.

Then, select the page of your app you want to debug and go ahead fix this shit out of here ;) Even if you have navigated through multiple pages in your app, you will be able to debug every WebView in the current history stack.

**On iOS**, enable the develop menu on Safari on your Mac and enable the Web inspector on your device.

Then, select the page in the "Develop -> Device -> myPage.html" menu of Safari.
