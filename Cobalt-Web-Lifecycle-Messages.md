
Cobalt automatically sends messages to the webpages to notice te web developper about the application state changes.

There is two category of messages which are explained below:

* Application state messages
* Page state messages

All those events are classic [PubSub messages](Introduction-to-Cobalt-PubSub-messages) sent to the web side only.

## Events workflow

Here is a workflow of all events.

![capture d ecran 2015-03-23 a 17 42 23](https://cloud.githubusercontent.com/assets/534697/6785112/090259aa-d184-11e4-8a19-5dec6ccc9639.png)

## Application State Events 

There are 3 events in this category :

* OnAppStarted
* OnAppBackground
* OnAppForeground

All of them are sent to the top/latest Cobalt view created.

### OnAppStarted

Occurs when application is started. It is not fired when app is sent to background and then foreground again.

### OnAppBackground

Occurs when the user leaves the application without killing it, by switching to an other app or pressing the device home button. 
* On iOS it is also fired when double-tapping on the main button (to switch app).
* On Android it is also fired when displaying currently running application list and switching to another app or removing the app from the list.

### OnAppForeground

Occurs when the user comes back to the application when it was previously in background mode. It can be when the user taps the app icon on the home screen or the application list or switching to it from the currently running application list.

## Page State Events

There is only 1 event in this category for now :

* OnPageShown

### OnPageShown

Occurs when the page is displayed to the user. It can be : 

* when the page is created
* when the user get back to it after he pops out from another view
* when switching app and coming back again

You can rely on it to create or update your view to latest changes.

When coming back from background mode, OnPageShown is fired **after** onAppForeground.

OnPageShown receive one parameter : **data**. This represent the data that was sent with [cobalt.navigate.push](Navigation_Push), replace and modal if defined.

