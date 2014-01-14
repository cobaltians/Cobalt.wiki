This page describe how to handle and send callbacks on the native and web side

* [Introduction to Cobalt Events](Introduction-to-Cobalt-Events)
* [Receiving events from the other side](Receiving-events)
* [Sending events to the other side](Sending-events)

## Using callbacks on the web side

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



## Using callbacks on iOS

TODO

## Using callbacks on Android

### _**HTMLFragment.sendCallback(String callback, JSONObject data)**_

you can send a callback to the web side using this function.

_**callback**_ : this is the name of the callback. Use it on the web side to catch him.

_**data**_ (can be null) : Some JSON object to send. For example : { value :"toto"}

The web side have to call it back (see below for web sides).

The [Sending events to the other side](Sending-events) page explains the basics of using it.
Examples :

    // Send a callback to the web
    HTMLFragment.sendCallback("callbackIsReturn", null);

    // Send the same with data { myParam = 21154 }
    JSONObject data = new JSONObject();
    data.put("myParam", 21154);
    HTMLFragment.sendCallback("callbackIsReturn", data);

The [Receiving events from the other side](Receiving-events) page explains the basics of using it.

After the treat side web and the back of your callback, you catch her with the override method onUnhandledCallback(String name, JSONObject data).

Examples :

    @Override
    protected boolean onUnhandledCallback(String name, JSONObject data) {
        if (name.equals("callbackIsReturn")) {
            int myParams = data.getInt("myParams");
            doSomething(myParams);
            return true;
        }
        return false;
    }

For more explains, see [Receiving events from the other side](Receiving-events)

## under the hood

### Principle 

If native sends to web this :

    { type : "event", name : "doSomething", data : { myParam : 21154 } , callback :"taskFinished"}

When web has finished, web is answering with this :

    { type : "callback", callback : "taskFinished", data : { myResult : 42 } }

It works exactly the same in the other way (from web to native)

### When using real functions as callback

The native and web sides are storing thoses functions in memory and send an identifier to the other side.

When receiving this identifier in a callback, it automatically calls the function in memory