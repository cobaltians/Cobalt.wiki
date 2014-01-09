Cobalt Events allow you to build real **hybrid** app. hybrid meaning using both web and native technologies together.

It is a solid communication layer between the web page hosted in the cobalt webview and the native controller that hosts it.

Each side can send event to the other, and be warned of the result with a callback system.

This other pages detail how to use them :

* [sending events to the other side](Sending-events)
* [receiving events from the other side](Receiving-events)
* [Using event callbacks](Using-event-callbacks)

## JSON powered

Cobalt uses [JSON](http://www.json.org/) to communicate between native and web.
You can pass any combination of Objects, Arrays, Strings, Booleans and Numbers that you like.

On the native side Cobalt Events are translated to the nearest type possible to JSON : "dict"  type on iOS, JSONObject in Java.

Every events can define a callback : a function that will be called once the other side has executed the task. This is very useful to get an asynchronous result from the other side !

## How fast is it ?

Our tests shows that an events goes from the web to the native side in approximatively 20ms. It goes down to the web side in 40ms.

On iOS, when events are sent from the web to the native, they are stacked and sent one after the other with an acquittement system. This is due to the underneath url systemn and slows down the system a bit to one event every 60ms.

The events speed depends ont the JSON size too.

## How big can it be ?

On iOS, the underneath system use an URL trick to send events from the web to the native side, so JSON object is limited to the GET url max length. It is usually around 2000 chars. We never hit this but you may.
From native to web, there shouldn't be any limit on iOS, except the string length limit.

On Android, the native function receive a String type. The string max length should be enough for most uses.



