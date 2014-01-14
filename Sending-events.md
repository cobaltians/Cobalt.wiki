This page describe how to send events from the web side to the native side and from the differents native sides to the web side.

* [Introduction to Cobalt Events](Introduction-to-Cobalt-Events)
* [receiving events from the other side](Receiving-events)
* [Using event callbacks](Using-event-callbacks)

## Sending Events from web to native

### _**cobalt.sendEvent(eventName,data,callback)**_

you can send an Event to the native side using this function.

_**eventName**_ : this is the name of the event. use it on the native side to catch him.

_**data**_ (optionnal) : Some JSON object to send. For example : { value :"toto"}

_**callback**_ (optionnal) : A javascript function that will be called once the task have been done on the other side. It can be a javascript function or a function name that will be evaluated later.

Examples :

    // just send a "myEvent" event to the native side
    cobalt.sendEvent('myEvent'); 

    //send something with the myEvent event
    cobalt.sendEvent('myEvent',{ something : 2 }); 

    //ask for a calculation and log the result
    cobalt.sendEvent('calculate', { a : 2, b : 1, c : 345 }, function( result ){
        cobalt.log('result is ' + result )
    }); 
    //the same with a callback string
    cobalt.sendEvent('calculate', { a : 2, b : 1, c : 345 }, "myApp.showResult");

[Read more about callbacks](Using-event-callbacks)


### _**cobalt.send(data,callback)**_

**Warning** : This function is a function that can be used to send anything as JSON to the native side.
You can use this if you want tot create your own Cobalt plugin

For common needs, use _cobalt.sendEvent()_ instead !

If you use it, the only required JSON key is "type"

If you send this ...

    { type : "myCustomType", some :"stuff" }

The nativeSide will catch this in the "onUnhandledMessage function (see [receiving events from the other side](Receiving-events) for details)


## Sending Events from iOS to the web

TODO

## Sending Events from Android to the web

### _**HTMLFragment.sendEvent(String name, JSONObject data,String callback)**_

you can send an Event to the web side using this function.

_**name**_ : this is the name of the event. use it on the web side to catch him.

_**data**_ (can be null) : Some JSON object to send. For example : { "key" = "value"}

_**callback**_ (can be null) : This is the name of the callback.

Examples :

    // just send a "myEvent" event to the web side
    HTMLFragment.sendEvent("myEvent", null, null); 

    //send something with the myEvent event with a JSON Object who contains 2 values ("myKeyForData" = "my value for this key" and "secondKey" = 2)
    JSONObject data = new JSONObject();
    data.put("myKeyFInData","my value for this key");
    data.put("secondKey", 2); 
    HTMLFragment.sendEvent("myEvent",data, null); 

    //the same with a callback string
    HTMLFragment.sendEvent("myEvent", data, "taskFinished");


If you add a callback, you will have to catch it in your HTMLFragment overiden method onUnhandledCallback(String name, JSONObject data).

For Example :

    @Override
    protected boolean onUnhandledCallback(String name, JSONObject data) {
        if (name.equals("taskFinished")) {
            //Do something once your task is finished
            int myParam = data.getInt("myParam");
            doSomething(myParam);
            return true;
        }
        return false;
    }

## Under the hood

### Callback Principle 

If native sends to web this :

    { type : "event", name : "doSomething", data : { myParam : 21154 } , callback :"taskFinished"}

When web has finished, web is answering with this :

    { type : "callback", callback : "taskFinished", data : { myResult : 42 } }

It works exactly the same in the other way (from web to native)

### When using real functions as callback

The native and web sides are storing thoses functions in memory and send an identifier to the other side.

When receiving this identifier in a callback, it automatically calls the function in memory