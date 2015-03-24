This page describes how to receive events from the web side or from the native side.

* [Introduction to Cobalt Events](Introduction-to-Cobalt-Events)
* [Sending events to the other side](Sending-events)
* [Advanced event usage](Advanced-event-usage)
* [Web Lifecycle Events](Cobalt-Web-Lifecycle-Events)

## Receiving Events on the web side

There are two ways to receive events on the web side :

* during the cobalt init step, with the [cobalt.init](cobalt.init) function,
* by attaching an event handler after it, whenever you like.

### _**cobalt.init(options)**_

When calling cobalt.init, you can add the _events_ option to automatically bind multiple events handlers.

_**options.events**_ is a key/value object where each key is the event name and each value should be the function to call when the event is received. This function takes two arguments : _data_ and _callback_

* _data_ is a JSON object of the data sent by the native side. It can be undefined.
* _callback_ is representing the native callback that should be called. It can be undefined too.

This example adds a handler to the "sayHello" event, and display the value sent in data :

    cobalt.init({
        debug:true,
        events:{
            "sayHello": function(data, callback){
                   body.innerHTML="Hello from ios : "+data.value;
            }
        }
    });

To send a result to the native side, use _**cobalt.sendCallback(callback)**_ with the received callback identifier.

This other example sends a result back to the native side when the event "multiply" is sent :

    cobalt.init({
        debug:true,
        events:{
            "sayHello": function(data, callback){
                   body.innerHTML="Hello from ios : "+data.value;
            },
            "multiply": function(data, callback){
                   var result = data.a * data.b
                   cobalt.sendCallback(callback, { result : data })
            }
        }
    });


### _**cobalt.addEventListener(eventName,handlerFunction)**_

You can attach an event handler to receive events sent by the native side with this function.

_**eventName**_ : this is the name of the event used to send the event on the native side.

_**handlerFunction**_ : This is a javascript function that will be called each time the event is received. It takes two arguments : _data_ and _callback_

* _data_ is a JSON object of the data sent by the native side. It can be undefined.
* _callback_ is representing the native callback that should be called. It can be undefined too.

To call back the callback, use _**cobalt.sendCallback(callback)**_ with the received callback.

Examples :

    // just send a "myEvent" event to the native side
    cobalt.addEventListener('myEvent', function( data , callback ){
        cobalt.log('data sent by native side is ' + JSON.stringify(data) )
    }); 

    //the same with a callback
    cobalt.addEventListener('myEvent', function( data , callback ){
        cobalt.log('data sent by native side is ' + JSON.stringify(data) )
        //do some stuff here and then
        cobalt.sendCallback(callback)
    }); 

**Warning** : This doesn't really "add" a handler, it sets it. If a handler already exists for the eventName you specified, it will be overwritten.

There is also a _**cobalt.removeEventHandler(eventName)**_ method if you need it. it should work the way you think it is.


### using callbacks

To use the callback and warn the native side, use _**cobalt.sendCallback(callback)**_ with the received callback.

You can also add an optional _data_ parameter to send values back to the native side.

Here is an example :

    cobalt.addEventListener("multiply", function(data, callback){
        var result = data.a * data.b
        cobalt.sendCallback(callback, { result : result })
    });


## Receive Events from the web on iOS

When you create your Fragment that extends HTMLFragment, you must override some methods that catch events sent by javascript.

* onUnhandledEvent
* onUnhandledCallback
* onUnhandledMessage

The first two are for common use. The last is explained in the [Advanced event usage](Advanced-event-usage) page.

### catching events

When the web is sending you an event, you will catch it in onUnhandledEvent.

onUnhandledEvent receives 3 parameters :
* _**name**_ (NSString): the name of the event sent by the web.
* _**data**_ (NSDictionary): the data passed in the event (can be null).
* _**callback**_ (NSString): the callback to send to the web (can be null).

Here is a simple event catching example :

    - (BOOL)onUnhandledEvent:(NSString *)event withData:(NSDictionary *)data andCallback:(NSString *)callback
    {
       if ([event isEqualToString:"doSomething"]) {
           //Do something
            return YES;
        }
        return NO;
    }

### catching callbacks

When you send an event to the web, you will sometimes want to know when the web has finished. In this case, you generally give a callback string to the event you send and catch it back in onUnhandledCallback.

onUnhandledCallback receives 2 parameters :
* _**name**_ (NSString): the name of the callback you defined,
* _**data**_ (NSDictionary): the data passed in the callback (can be null).

Example :

    //Catch a "myWorkIsOver" callback
    - (BOOL)onUnhandledCallback:(NSString *)callback withData:(NSDictionary *)data
    {
        if ([callback isEqualToString:"myWorkIsOver"]) {
            //Do something
            return YES;
        }    
        return NO;
    }

### sending a callback

When the web asks you to do something and calls a callback when it's over, you will have to use this function.

#### _**[self sendCallback:@"callback" withData:data];**_

_**callback**_ : this is the name of the callback the web gave you. 

_**data**_ (can be null) : Some JSON object to send. For example : { value :"toto"}

This example shows how to catch an event and call its callback :

    - (BOOL)onUnhandledEvent:(NSString *)event withData:(NSDictionary *)data andCallback:(NSString *)callback
    {
        if ([event isEqualToString:@"doSomething"]) {
            //Do something ...
            //sending back some data to the web
            NSDictionary *data = @{@"myKey" : @"my value of this key", @"mySecondKey" : @2};
            [self sendCallback:@callback withData:data];
            return YES;
        }
        return NO;
    }

## Receive Events from the web on Android

When you create your Fragment that extends CobaltFragment, you must override some methods that catch events sent by javascript.

* onUnhandledEvent
* onUnhandledCallback
* onUnhandledMessage

The first two are for common use. The last is explained in the [Advanced event usage](Advanced-event-usage) page.

### catching events

When the web is sending you an event, you will catch it in onUnhandledEvent.

onUnhandledEvent receives 3 parameters :
* _**name**_ (String): the name of the event sent by the web,
* _**data**_ (JSONObject): the data passed in the event (can be null),
* _**callback**_ (String): the callback to send to the web (can be null).

Here is a simple event catching example :

	@Override
	protected boolean onUnhandledEvent(String event, JSONObject data, String callback) {
	    if(event.equals("doSomething")) {
                doSomething();
                return true;
	     }
	     return false;	
	}

### catching callbacks

When you send an event to the web, you will sometimes want to know when the web has finished. In this case, you generally give a callback string to the event you send and catch it back in onUnhandledCallback

onUnhandledCallback receives 2 parameters :
* _**name**_ (String): the name of the callback you defined,
* _**data**_ (JSONObject): the data passed in the callback (can be null).

Example :

    //Catch a "myWorkIsOver" callback
    @Override
    protected boolean onUnhandledCallback(String callback, JSONObject data) {
        if(callback.equals("myWorkIsOver")) {
            doSomething();
            return true;
        }
        return false;
    }

    //Catch the same type with data which contains a key "BoolToCallback" and a boolean  
    @Override
    protected boolean onUnhandledCallback(String callback, JSONObject data) {
        if(callback.equals("myWorkIsOver")) {
            boolean boolInData;
            boolInData = data.getBoolean("boolToCallback");
            doSomethingWithBoolean(boolInData);
            return true;
        }
        return false;
    }


### sending a callback

When the web asks you to do something and call a callback once it's over, you will have to use this function.

#### _**CobaltFragment.sendCallback(String callback, JSONObject data)**_

_**callback**_ : this is the name of the callback the web gave to you. 

_**data**_ (can be null) : Some JSON object to send. For example : { value :"toto"}

This example shows how to catch an event and call its callback :

	@Override
	protected boolean onUnhandledEvent(String event, JSONObject data, String callback) {
	    if(event.equals("doSomething")) {
                String result = doSomething();

                // Reply with the result in key myResult
                JSONObject data = new JSONObject();
                data.put("myResult", result);
                sendCallback(callback, data);

                return true;
	     }
	     return false;	
	}