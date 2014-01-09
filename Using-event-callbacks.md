This page describe how to handle and send callbacks on the native and web side

* [Introduction to Cobalt Events](Introduction-to-Cobalt-Events)
* [Receiving events from the other side](Receiving-events)
* [Sending events to the other side](Sending-events)

## On the web side

### defining a web callback that will be called by the native

Every time you send an event with the _sendEvent_ function, you can add a callback to treat the result sent by the native side.

The native side have to call it back (see below for native sides).

The [Sending events to the other side](Sending-events) page explains the basics of using it.

### sending back a callback defined by the native 

Each event handler is a function that receive two parameters : _data_ and _callback_

* _data_ is a JSON object of the data sent by the native side. it can be undefined.
* _callback_ is representing the native callback that should be called. it can be undefined too.

To call the callback, and warn the native side, use _**cobalt.sendCallback(callback)**_ with the received callback.

You can also add a _data_ parameter to send values back to the native side.

Here is an example :

    cobalt.addEventListener("multiply", function(data, callback){
        var result = data.a * data.b
        cobalt.sendCallback(callback, { result : result })
    });



## Receive Events from the web on iOS

TODO

## Receive Events from the web on Android

TODO