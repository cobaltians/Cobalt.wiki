Cobalt messages allow you to build real **hybrid** app; hybrid meaning using both web and native technologies together.

It is a solid communication layer between web pages and the native controllers that host them.

Communication is based on the publish-subscribe pattern ([Wikipedia](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern)).

Each web page or native controller or class can publish messages to a channel and receive them if they subscribed to the channel.

The pages below detail how to use them :

* [Publish/Subscribe on the Web side](Publish-Subscribe-on-the-Web-side)
* [Publish/Subscribe on Android](Publish-Subscribe-on-Android)
* [Publish/Subscribe on iOS](Publish-Subscribe-on-the-iOS)

There is a few special messages sent from cobalt to the web side to monitor page lifecycle.
* [Web Lifecycle messages](Cobalt-Web-Lifecycle-Messages)


## JSON powered

Cobalt uses [JSON](http://www.json.org/) to communicate between native and web.
You can pass any combination of Objects, Arrays, Strings, Booleans and Numbers that you like.

On the native side, Cobalt messages are translated to the nearest type possible to JSON : "dict"  type on iOS, JSONObject in Java. You can't send classes that can't be translated into JSON to the web side.

## How fast is it ?

Our tests show that a message goes from the web to the native side in approximatively 20ms. It goes down to the web side in 40ms.

The message speed depends on the message JSON size too.


