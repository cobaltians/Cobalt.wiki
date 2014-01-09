This page describe how to receive events from the web side or from the native side

* [Introduction to Cobalt Events](Introduction-to-Cobalt-Events)
* [Sending events to the other side](Sending-events)
* [Using event callbacks](Using-event-callbacks)

## Receiving Events on the web side

There is two way of receiving events on the web side :

* during the cobalt init step, with the init function
* by attaching an event handler after it, whenever you like

### _**cobalt.init(options)**_

TODO


### _**cobalt.addEventHandler(eventName,handlerFunction)**_

you can send attach an event handler to receive events sent by the native side with this function.

_**eventName**_ : this is the name of the event used to send the event on the native side.

_**handlerFunction**_ : A javascript function that will be called each time the event is received. It take two arguments : _data_ and _callback_

* _data_ is a JSON object of the data sent by the native side. it can be undefined.
* _callback_ is representing the native callback that should be called. it can be undefined too.

To call back the callback, use _**cobalt.sendCallback(callback)**_ with the received callback.

Examples :

    // just send a "myEvent" event to the native side
    cobalt.addEventHandler('myEvent', function( data ){
        cobalt.log('data sent by native side is ' + JSON.stringify(result) )
    }); 

    //the same with a callback
    cobalt.addEventHandler('myEvent', function( data , callback ){
        cobalt.log('data sent by native side is ' + JSON.stringify(result) )
        //do some stuff here and then
        cobalt.sendCobalt(callback)
    }); 


## Receive Events from the web on iOS

TODO

## Receive Events from the web on Android

TODO