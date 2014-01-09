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

## Sending Events from iOS to the web

TODO

## Sending Events from Android to the web

TODO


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
