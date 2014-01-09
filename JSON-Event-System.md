Cobalt uses [JSON](http://www.json.org/) to communicate between native and web.
You can pass any combination of Objects, Arrays, Strings, Booleans and Numbers that you like.

On the native side Cobalt Events take as arguments the nearest type possible to JSON : "dict"  type on iOS, JSONObject in Java.

Every events can define a callback : a function that will be called once the other side has executed the task. This is very useful to get an asynchronous result from the other side !

## How do I use events in my web pages ?

### sending events

#### _**cobalt.sendEvent(eventName,data,callback)**_

you can send an Event to the native side using this function.

_**eventName**_ : this is the name of the event. use it on the native side to catch him.

_**data**_ (optionnal) : Some JSON object to transmit. For example : { value :"toto"}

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

### receiving events

There is two way to add an event handler on the web side : during the initialisation of cobalt or using _bind_ after that.

